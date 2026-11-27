# Common mistakes and good practices

This page describes the mistakes people make most often when writing work with the framework, and the right way to do it. The first topic is the
one asked about most: how to write large or slow work. The second is caching (Deedwork.Caching): what to cache and what never to cache. The
third is authorization: where it is checked and where it never is.

## 1. Large or slow work: record the event first, then do the work piece by piece with follow-up work

**In short:** If the effect of a command grows with stored data (for example "archive the course" removes every student enrolled in the course),
the command records only its own decision as an event and requests **follow-up work**. The steps of the follow-up work do the work itself,
each step being a small piece.

### Example: archiving a course with 20 students

The user presses the "Archive" button. The course has 20 students. An archived course must not use up a student's "at most 10 courses" limit, so
every student must be removed from the course: 20 `StudentUnsubscribedFromCourse` events.

**The wrong way:** write 1 archive event + 20 removal events in a single command. Today this command does not even run: the command pipeline refuses a
decision that writes more than 10 events, writes nothing and fails with an error (see "Why" below).

**The right way:**

1. The user's command (`ArchiveCourse`) writes only `CourseArchived` and requests the follow-up work. It touches no student.
2. The follow-up work (`UnsubscribeStudentsWork`) runs step by step. Each step reads the **current** student list of the course and removes at
   most 9 students. If work remains, it requests itself again.
3. When no student is left, the step writes `CourseArchivalCompleted` ("archival completed") and the chain ends.

For 20 students: the command + 3 steps (9 + 9 + 2 and "completed").

### Why

- **Lock table.** On PostgreSQL, the framework's guard takes an "advisory lock" for every id tag it writes. These locks live in a fixed-size table
  shared by all sessions of the server (about 6400 slots by default). Archiving a course with 5000 students in a single command needs about
  5,000 locks (one per student, plus one for the course), most of the table on its own. A larger course, or a few such commands at the same time, fills it, and
  those commands, as well as the commands of other users who request a lock at that moment, get an error.
- **Long transaction.** A large transaction holds its locks until the end. Every command that touches those students waits. On SQLite, the writes
  of the whole module wait. On a conflict (409), the whole job is done again from the start.
- **Event limit per command.** For this reason the framework limits the number of events a command can write: 10 by default
  (`Deedwork:MaxEventsPerCommand`, at most 100). A decision that exceeds the limit writes nothing, and the error message suggests follow-up work.
  Raising the limit does nothing more than postpone the problem; for work that comes from data, the right tool is follow-up work. For work with many
  items that comes from the input (importing a list: each item is an independent command that is written or rejected by its own rule), the
  tool is the batch (`Deedwork.Batch`, `Decision.Batch`; README "Batch jobs").

### How: the code, step by step

```csharp
// 1. The user's command and event (unchanged)
public record ArchiveCourse(CourseId CourseId) : ICommand;
public record CourseArchived(CourseId CourseId) : IEvent
{
    public static void Apply(Course course) => course.Status = CourseStatus.Archived;   // does not use the event's data: static
}

// 2. Follow-up work: only the system runs it, its name ends with "...Work"
[SystemOnly]
public record UnsubscribeStudentsWork(CourseId CourseId) : ICommand;

// 3. The "completed" event: changes no record, writes the finishing moment into the course's history
public record CourseArchivalCompleted(CourseId CourseId) : IEvent;

public static class ArchiveCourseRule
{
    public const int Step = Decision.MaxEvents - 1;   // 9 removals + 1 "completed" = 10: within the limit
    public static readonly Rule CourseActive = new("Course is not active");   // a named rule (README "Rules are named")

    // The user's command: only its own event + the follow-up work request
    public static Decision Decide(ArchiveCourse cmd, Course? course)
    {
        if (course?.Status != CourseStatus.Existent) return Decision.Reject(CourseActive);
        return course.SubscribedStudentIds.Count == 0
            ? Decision.Emit(new CourseArchived(cmd.CourseId), new CourseArchivalCompleted(cmd.CourseId))   // no work: no follow-up work either
            : Decision.Emit(new CourseArchived(cmd.CourseId)).FollowUp(new UnsubscribeStudentsWork(cmd.CourseId));
    }

    // One step of the follow-up work: at most 9 students from the current list; never rejects
    public static Decision Decide(UnsubscribeStudentsWork work, Course? course)
    {
        var remaining = course?.SubscribedStudentIds ?? [];
        var now = remaining.Take(Step).ToList();
        var done = now.Count == remaining.Count;
        var decision = Decision.Emit([
            .. now.Select(student => new StudentUnsubscribedFromCourse(work.CourseId, student)),
            .. done ? new IEvent[] { new CourseArchivalCompleted(work.CourseId) } : [],
        ]);
        return done ? decision : decision.FollowUp(work);   // if work remains, it requests itself again
    }
}

// The follow-up work's handler is an ordinary handler: it loads the record and gives it to the rule
public class UnsubscribeStudentsWorkHandler(CommandPipeline<EnrolmentDbContext> pipeline) : ICommandHandler<UnsubscribeStudentsWork>
{
    public Task<Outcome> Handle(UnsubscribeStudentsWork cmd, CancellationToken ct = default) => pipeline.Execute(async db =>
        ArchiveCourseRule.Decide(cmd, await db.Courses.FindAsync([cmd.CourseId], ct)), ct);
}
```

Setup: the module's messaging inbox must be set up (`services.AddDeedworkInbox<EnrolmentDbContext>()`, `UseDeedworkMessaging` in the model). If it is
not set up, the application does not start and tells you which command requests follow-up work.

### What happens while it runs

1. **The user's command:** `CourseArchived` is written in a single transaction, and in the same transaction a "follow-up work" row is added to the
   module's inbox. Either both are written or neither: if the event was not written, there is no request either.
2. **After the commit** the inbox loop is woken up; the steps run back to back without waiting for the polling interval (5 s).
3. **Each step** is a separate, short transaction. It runs with the module's system identity (`system:enrolment`, channel `deedwork.follow-up`).
   The user's authorization was checked with the user in the first command.
4. **The trace of the work:** the whole chain is part of the same work (the same correlation id). Who started it is visible on the first event; in
   the events of the steps, the "who" is the system. The transaction chain page (`/_deedwork/chain`) shows the steps in order under the archive
   event.
5. **If something goes wrong:**
   - Conflict (409): the step is retried with the inbox's attempt budget (10). It reads the current state again.
   - If the process dies in the middle of a step: the transaction is rolled back and the step runs again later. Because the step reads from the
     current state, no student is removed twice.
   - If the step rejects or the budget runs out: the row appears in the "stuck work" list (for a rejection, the reason starts with "follow-up chain broken").
   - The framework's safety limit: a chain has at most 10,000 steps (`Decision.MaxFollowUpSteps`). A step beyond that does not run and appears in stuck work.

**How many steps (one step per 9 students, rounded up; it follows from `Step`):**

| Students | Steps |
|---|---|
| 20 | 3 |
| 500 | 56 |
| 5,000 | 556 |

The user's command stays short whatever the number of students; the total time grows with the number of steps. At most about 10 written tags at a time in the lock table.

### What a reader sees in between

While archiving runs (the longer, the more students the course has):

- The course is **archived**: new enrollment closes immediately (this happens in the first transaction).
- The course's student list may not be empty yet; in the meantime the course page shows an "Archiving" badge (read from the state: archived and
  has students).
- A student's "at most 10 courses" limit is not filled up unfairly in between: the enroll-in-course rule counts only active courses. (The screens'
  "remaining course allowance" and "enroll in course" button count the list as it is for those few seconds: for a student at the limit, the button
  may not appear until archiving finishes; the command is still accepted.)
- The end is on record: `CourseArchivalCompleted`.

This is deliberate: for work that comes from data, the framework does not promise "the whole effect in a single transaction". Each step is a single
transaction by itself (all or nothing), and the rule protections (append condition, duplicate protection, authorization) apply in every step unchanged.

### Follow-up work never rejects; when nothing is left it writes "completed"

If the last step of a chain that has finished its work rejected with "no work to do", every normal ending would be a false alarm in stuck work. The right way:

- when no work is left, write only the "completed" event (`Decision.Emit(new CourseArchivalCompleted(id))`);
- skip a problematic item (if needed, write the skip as an event);
- if the record changed in between by another route (for example the student left the course on their own), continue with only the remaining ones.

The user's command, however, may reject: for example "the course is already archived". Rejection is forbidden only in a step of follow-up work that has no set time; timed work is the exception: its rejection means "no longer needed" (see "In tests" below).

### Common mistakes

| Mistake | What happens | The right way |
|---|---|---|
| **Rejecting in follow-up work** (`Decision.Reject` because "no student is left") | The chain stops; the row appears in stuck work as "follow-up chain broken", and the operator has to deal with it | Write "completed" when no work is left |
| **Keeping a separate cursor counter** (for example an `ArchivedSoFar` field on the course, or giving the follow-up work `Skip = 9`) | When a step is retried or the record changes in between, the counter drifts from reality: an item is processed twice or skipped | The cursor is the state itself: each step takes from the current list (`remaining.Take(Step)`) |
| **Putting items in the first command** (`Emit(new CourseArchived(id), ..first9)`) | The user's command gets heavier as data grows, and the rule is repeated in two places | The user's command writes only its own event; all items go in the follow-up work |
| **Forgetting `[SystemOnly]`** | The framework rejects it: the `FollowUp` call and the startup check give an error (otherwise a user could run a step of the chain themselves) | Mark the follow-up work command `[SystemOnly]` and end its name with `...Work` |
| **Choosing a step size larger than the limit** | The step gives an error (event limit) and after a few attempts stays in stuck work as "failed" | Step + "completed" ≤ the event limit (`Deedwork:MaxEventsPerCommand`); if you lower the limit, lower the step too |
| **Giving the follow-up work to another module's command** | Startup error: follow-up work runs in the inbox of the module that requests it | Keep the follow-up work in the same module; a notice to another module goes through messaging (`[Published]`) |
| **Two follow-up works in one decision** | Error: at most one follow-up work without a set time per decision (timed work is counted separately, at most 4) | A chain requests a single work; if work remains, the step requests itself again |

### In tests

The background loop does not run in tests. After the command, drain the follow-up work deterministically:

```csharp
await t.Do(new ArchiveCourse(course));
Assert.Equal(3, await t.RunFollowUps());   // how many steps ran (including the next step requested by a step)
```

The module's inbox is added in the setup (`s.AddDeedworkInbox<EnrolmentDbContext>()`). The time of a step that hit a conflict is in the future: advance
the clock (`TimeProvider`) and call `RunFollowUps` again.

**Timed work** (`FollowUp(work, at: time)`) is tested with the same helper: `RunFollowUps` does not run it until the clock is advanced.

```csharp
var clock = new FakeTimeProvider(start);                 // in the setup: s.AddSingleton<TimeProvider>(clock)
await t.Do(new PlaceTestOrder("glucose"));
Assert.Equal(0, await t.RunFollowUps());                 // its time has not come
clock.Advance(TimeSpan.FromMinutes(10));
Assert.Equal(1, await t.RunFollowUps());                 // its time has come: the request is "unanswered" (if an answer came, the work is skipped)
```

The rule of timed work says "no longer needed" by rejecting (the row closes as `skipped`); for work whose time may change (an appointment time), the work
carries the time it was set up for and the rule compares it with the current record (there is no cancellation). Details: [Messaging between modules (Deedwork.Messaging)](/messaging) "Follow-up work".

### When follow-up work is not needed

- Work whose count comes from the **command's input** and is small ("enroll these 3 students in the course"): a single command is enough. The build-time check
  (DW012) warns about more than 10 events that come from the input.
- If there is no work: write "completed" in the same command, as in the sample, and do not request follow-up work.

## 2. Caching: cache the result, never the rule

**In short:** The result of a query that is read a lot and changes rarely can be cached with `[Cached]` (the `Deedwork.Caching` add-on, details in
[Caching (Deedwork.Caching)](/caching)). A rule's input never comes from the cache; a result that varies by person says so in the key with a typed value.

### Common mistakes

| Mistake | What happens | The right way |
|---|---|---|
| **A cached query inside a rule** (a command handler, a subscriber or a slice, the function that reads and decides inside a command, calls `app.Query(new GetCourse(…))`; it suppresses DW014 and decides on the result) | The append condition's guard does not see the value from the cache: two commands grab the same last free place and the capacity is exceeded | Read the value from the database in the slice. If reading before the transaction is legitimate (an expensive pre-computation), use a narrow `#pragma warning disable DW014` and read again in the slice |
| **Leaving the key incomplete** (a query that filters by visibility without `VaryBy`; the handler takes `ICurrentUser`) | Organization A's list goes to B: data leaks. The build stops (DW013) | `[Cached(VaryBy = typeof(Resolver))]`; the handler takes the resolver's typed value from the constructor, not the person |
| **An ordinary collection in the key** (`record Key(IReadOnlyCollection<OrganizationId> Organizations)`) | The record's equality compares the collection by reference: the same set becomes two different keys, no hits (DW016) | `KeySet<T>` (sorted, equal by value) |
| **Sorting or filtering by a person-specific value** (sorting "cheapest to most expensive" by the price from the personalizer, the class that applies a person-specific value to a cached row) | The database sorts by list price, and the discounted price reaches the screen: the order, the page boundaries and the total are wrong (DW018) | What changes the order goes into the key (`VaryBy`: the handler sorts by the group's price), or serve that view from a read model |
| **Seeing the person in the personalizer's input** (`Input(ClaimsPrincipal person)`) | The input stored under the group key carries person-specific data (Alice's discount) to the whole group | `Input(TKey key)`: the interface enforces it; if the key also includes the person (`PriceKey(Group, Customer)`), the input is per person |
| **Caching a table that does not change through events** (a history list reads the event log) | Only the lifetime clears the entry: a new event is not visible (DW015) | Do not cache it |
| **A hidden table in a helper** (an extension method called by the handler goes to another table) | The analyzer does not see it; when that table changes, the entry is not invalidated | `[Cached(DependsOn = [typeof(Table)])]` |
| **Registering the handler of a cached query by hand outside `AddDeedworkCore`** | The handler is not wrapped (the cache would silently be off): startup error | Let `AddDeedworkCore` find the handler (the order of `AddDeedworkCaching` does not matter) |
| **Turning on the in-memory mode while several replicas run** | Outside development the in-memory mode does not start unless the application declares that it runs as a single replica. If that declaration is made while several replicas run, one replica's command cannot invalidate the others' memory: a request that lands on another replica sees the old result until `Ttl` runs out ("I saved it, it is not in the list") | With several replicas, use the shared store: `AddDeedworkCaching(o => o.UseRedis(connection, prefix))` (the feature code does not change) |
| **Mixing prefixes in the shared store** (different prefixes for replicas of the same database; the same prefix for two environments) | Replicas with different prefixes do not see each other's commands (old result); two environments with the same prefix read each other's results | The prefix is the name of "this database": same database → same prefix, another environment → another prefix |
| **A field that does not go into JSON in the shared store** (`[JsonIgnore]` on the key or result type, a non-public property) | Two different queries would fall on the same name, or the field would be lost on a hit: startup error | A public property (a positional parameter in a record) |

### In tests

`TestApp.Start(s => s.AddDeedworkCaching())` (`AddDeedworkCore` registers the resolvers on its own). The freshness
contract is tested with "query → command → query: is it fresh"; trips to the database are counted from `TestApp.Sql`. With the shared store: two service providers connect to the same
database and the same store (in the test, for example Garnet inside the process), "write on A → read on B: is it fresh".

## 3. Authorization: in the core, at the single gate; never in the presentation layer

**In short:** Only the core makes the authorization decision: the single gate (`IApp`) asks `IAccessPolicy` by request name for every command and query,
before the handler, the static checks, the rule and the cache. The screen, the API and every interface that comes later (gRPC, GraphQL, MCP)
pass the operation through the same gate; behind the gate it is not known which interface the operation came from, so all of them work with the same
authorization automatically. To change authorization, you change the policy, not the interface.

**The order (the same in every interface):** authorization → static checks → rule → save. For a query: authorization → cache → handler. The only thing an interface can
do before the gate is read the input: input that cannot be read (broken JSON, text instead of a number) cannot reach the gate and is a 400, on the screen and in the API alike.
Every request that can be read goes to the gate; an unauthorized user gets a 403, not a static check error.

**What an interface can do:** not show the button and the menu to someone without authorization (`ScreenAccess`). This is a convenience and still reads the decision
from the policy; it is not what blocks, the gate is. Authorization belongs to operations and is evaluated when the operation is called: opening a
form, a workflow page and an intermediate step are not operations and do not give their own 403. If a form's address is opened directly, the form opens; the list of the picker inside it
(an operation) gets a 403 from the gate and the picker shows this in place, and when the command is sent the gate decides.

**Documented exception: the intermediate step check of a multi-step form.** On "Next", the static checks of the fields up to that step run on the screen and the error
is shown at that step: nothing is written, the decision is at the gate on the final submit. Condition: the screen does not structurally block what the API would accept.
The checks come from the same code as the gate (`StaticChecks`) and only errors that depend on the fields of completed steps are shown (`TaskSteps`; with a property test: every input
the gate accepts passes through every intermediate step). If the feature developer wants more on their own screen, they build it themselves; the framework does not do it for them.

### Common mistakes

| Mistake | What happens | The right way |
|---|---|---|
| **Writing authorization in an endpoint, a controller or screen code** (`if (!User.IsInRole("Admin")) return Forbid();`) | Interfaces drift apart: an operation closed on the screen stays open in the API (or the reverse); when a new interface is added, the check is forgotten | Write authorization in the policy (`IAccessPolicy`, by request name; role → request names). The single gate asks the same way in every interface |
| **Doing a "pre-check" in the presentation layer before the gate** (asking for permission before reading the body, returning its own 403) | The decision has two copies; the order differs from interface to interface (one says 400, the other 403); when the policy changes, one stays old | The interface only reads the input and gives it to the gate; the 403 is decided by the gate's result (`Outcome.Forbidden`, `AccessDeniedException` for a query) |
| **Authorization inside the handler** (`if (user.Branch != course.Branch) return Decision.Reject("Not authorized")`) | In a cached query, an unauthorized user can get the cached result (the cache returns before the handler); the rejection looks like a business rule, and telemetry and the screen do not count it as authorization | Record-level authorization in the policy: after the gate, the command pipeline asks the policy again with the records the command touches, before saving (`AccessStage.Records`); in a query, the visibility filter goes into the cache key (`VaryBy`) |
| **Calling a cached query before authorization** (calling `IQueryHandler` directly in your own code, skipping the gate) | The cached data goes to an unauthorized user | Always run the query through the gate (`app.Query(…)`): authorization is asked before the cache, and for an unauthorized user the cache is not even searched. Using the handler or `CommandPipeline<>` outside the gate is a build error (DW061) |
| **Counting hiding on the screen as authorization** (no button, so they cannot run it) | Someone who knows the address submits directly; hiding does not block | Hiding is a convenience; the gate is what blocks. If the policy does not allow it, the gate rejects |
| **Going to production with the default policy** (`AllowAll`: open to everyone) | Everyone can do everything on the screen and in the API (including an anonymous user). The web application and the process that sets up the batch package do not start with this default outside development | Register your own policy (in the sample, the Auth module maps roles to request names and allows nothing for anonymous users); if the application is deliberately open to everyone (for example a storefront without login), set `Deedwork:AllowAnonymousEverything=true` in the settings |

### In tests

Test authorization at the gate, not in the interface: when the same operation is run from the screen and from the API, the same decision comes out.
Also test that an unauthorized request never reaches the cache: the cache's lookup counter does not change.

## 4. Growing tables: what you clean up, what you keep

The framework's tables do not shrink on their own. Three of them are handled separately:

| Table | What you do | Where |
|---|---|---|
| Messaging records (inbox, outbox, delivery) | Write a retention period; records older than the period and with finished work are deleted. The inbox period is the duplicate protection period | [Messaging between modules (Deedwork.Messaging)](/messaging) "Retention and cleanup" |
| Read trail | Write a retention period (the time the evidence must be kept) | [Read trail (Deedwork.Audit)](/read-trail) "Retention period" |
| Event log | **Do not touch it.** It is the permanent record; the framework neither deletes nor moves it | below |

**Why the event log is not cleaned up:** it is the single record of writes ("who, what, when"); the data of published messages and the transaction chain are read from it. Its growth
does not slow transactions: a command does not scan the event log (the consistency check looks at a single row per record, the state the rule reads is in the module's own
tables), and a new event is appended to the end of the table. For example, in one measurement on a development machine: from 1 million to 5 million events,
command and read times did not change.

**The cost is disk. The size calculation:** for example, in the same measurement (event data ~120 bytes, one tag per event), per event on PostgreSQL ~0.87 KB
(event ~0.45, tag ~0.34, the tag's position row ~0.07), on SQLite ~0.54 KB. Your own estimate:

```
yearly disk ≈ events per day × 365 × (average size of your event data + ~0.75 KB)
```

Example: 100,000 events a day, 120 bytes of data on average → ~32 GB a year (PostgreSQL). As event data grows and as tags per event increase, the
size grows linearly: put into the event only the data that the rule and the reader need (the id of a large document or file content, not the content itself).

**What was not measured (account for it when planning):** above 5 million, concurrent load, backup and maintenance times, an index that does not fit in memory. On a large
table the main operating load may be backup and restore time. If disk or backup becomes a real problem, the options are partitioning by time on PostgreSQL and
archiving; today the framework provides neither.
