---
name: "deedwork-long-work"
description: "Use when a Deedwork command would write many events, do slow or data-sized work, or must act later. Covers follow-up work (Decision.Emit(...).FollowUp(work)), timed follow-up (FollowUp(work, at: time)), and batches of independent commands (Decision.Batch, Deedwork.Batch). Explains which one to pick, the 10-events-per-command limit, and why a follow-up step never rejects."
when_to_use: "Archive/close something with many children, import a list, expire a request after N minutes, a reminder, or a DW012 warning / 'too many events' error."
metadata:
  author: "Deedwork"
  tags: "follow-up work, batches, timed work, dotnet, deedwork"
---

# Deedwork long work: follow-up work, timed work, batches

A command writes at most 10 events (`Decision.MaxEvents`; `Deedwork:MaxEventsPerCommand`, ceiling 100). Big transactions hold locks and, on
PostgreSQL, fill the shared lock table. So the user's command writes **its own decision** and the rest runs in small steps.

## Which tool

| Situation | Tool |
|---|---|
| Size comes from **stored data** (every book on a shelf, every student of a course) | Follow-up work: `Decision.Emit(e).FollowUp(new XWork(...))` |
| Must happen **at a time** ("expire if still waiting in 10 minutes") | Timed follow-up: `.FollowUp(new XWork(...), at: now + delay)` |
| Size comes from the **input** and each item is an independent command (import 1,200 students) | Batch: `Decision.Emit(e).Batch(batchId, items)` (`Deedwork.Batch`) |
| Few items from the input ("subscribe these 3 students") | One command (≤ 10 events; `DW012` warns above) |
| Nothing left to do | Write the "done" event in the same command, no follow-up |

## Follow-up work

The user's command writes its event and asks for the work; each step reads the **current** state, does at most a step's worth, asks for
itself again while work remains and writes a "done" event at the end:

```csharp
[Action("Retire", On = "shelf", When = "Retired == false", Confirm = "Every book on the shelf will be withdrawn.")]
public record RetireShelf([Label("Shelf")] ShelfId ShelfId) : ICommand;

public record ShelfRetired(ShelfId ShelfId, DateTimeOffset At) : IEvent
{
    public void Apply(Shelf shelf) => shelf.RetiredAt = At;
}

/// <summary>Follow-up work: system only, name ends with "Work".</summary>
[SystemOnly]
public record WithdrawShelfWork(ShelfId ShelfId, DateTimeOffset At) : ICommand;

public record BookWithdrawn(BookId BookId, ShelfId ShelfId, DateTimeOffset At) : IEvent
{
    public void Apply(Book book) => book.WithdrawnAt = At;
}

/// <summary>"Done" event: changes no record, records when the work finished.</summary>
public record ShelfCleared(ShelfId ShelfId) : IEvent;

public static class RetireShelfRule
{
    public const int Step = Decision.MaxEvents - 1;   // 9 withdrawals + 1 "done" = 10, within the per-command event limit
    public static readonly Rule Active = new("The shelf does not exist or is already retired");

    // the user's command: only its own event + the follow-up request; it touches no book
    public static Decision Decide(RetireShelf cmd, Shelf? shelf, DateTimeOffset now) =>
        shelf is null || shelf.RetiredAt is not null ? Decision.Reject(Active)
        : Decision.Emit(new ShelfRetired(cmd.ShelfId, now)).FollowUp(new WithdrawShelfWork(cmd.ShelfId, now));

    // one step: at most Step books from the current state; never rejects; asks for itself again while work remains
    public static Decision Decide(WithdrawShelfWork work, IReadOnlyList<Book> remaining)
    {
        var done = remaining.Count <= Step;
        var decision = Decision.Emit([
            .. remaining.Take(Step).Select(book => new BookWithdrawn(book.BookId, work.ShelfId, work.At)),
            .. done ? new IEvent[] { new ShelfCleared(work.ShelfId) } : [],
        ]);
        return done ? decision : decision.FollowUp(work);
    }
}

// time is an input of the rule: the handler reads the app's clock (tests register a FakeTimeProvider)
public sealed class RetireShelfHandler(CommandPipeline<LibraryDbContext> pipeline, TimeProvider? clock = null) : ICommandHandler<RetireShelf>
{
    public Task<Outcome> Handle(RetireShelf cmd, CancellationToken ct = default) => pipeline.Execute(async db =>
        RetireShelfRule.Decide(cmd, await db.Shelves.FindAsync([cmd.ShelfId], ct), (clock ?? TimeProvider.System).GetUtcNow()), ct);
}

public sealed class WithdrawShelfWorkHandler(CommandPipeline<LibraryDbContext> pipeline) : ICommandHandler<WithdrawShelfWork>
{
    public Task<Outcome> Handle(WithdrawShelfWork work, CancellationToken ct = default) => pipeline.Execute(async db =>
    {
        await db.DependsOn(work.ShelfId, ct);   // "no book left" rests on absence: guard the shelf's tag
        var remaining = await db.Books
            .Where(b => b.ShelfId == work.ShelfId && b.WithdrawnAt == null)
            .OrderBy(b => b.BookId)
            .Take(RetireShelfRule.Step + 1)
            .ToListAsync(ct);
        return RetireShelfRule.Decide(work, remaining);
    }, ct);
}
```

- The work is a `[SystemOnly]` command named `...Work`, in the **same module**; the module needs its inbox (`AddDeedworkInbox<TDb>()`,
  `modelBuilder.UseDeedworkMessaging()`), otherwise the app does not start.
- The request is stored in the inbox in the same transaction as the events; steps run with the module's system identity, retried on conflict.
- **A step never rejects**: a rejection breaks the chain (stuck work: "follow-up chain broken"). Nothing left → write "done"; a record changed
  meanwhile → continue with what remains.
- **The cursor is the state itself** (`remaining.Take(Step)` from a fresh query), not a counter in the record or in the work.
- Step size + "done" ≤ the event limit. At most one untimed follow-up per decision; a chain stops at 10,000 steps.
- A step that decides on absence ("no book left") guards it: `await db.DependsOn(id, ct)`.

## Timed follow-up

`Decision.Emit(new TestOrderPlaced(id, ...)).FollowUp(new ExpireTestOrder(id), at: now + answerWithin)`. Time is a rule input (handler reads
`TimeProvider`). At its time the work's rule decides; **here a rejection means "no longer needed"** (row closes as skipped, no alarm).
No cancel or reschedule: the rule compares with the current record. At most 4 timed follow-ups per decision (`Decision.MaxTimedFollowUps`).

## Batch (`Deedwork.Batch`)

- Starting command returns the batch id (`ICommand<BatchId>`, id from `IIdProvider<BatchId>`), parses the input into a list of one concrete
  command type and returns `Decision.Emit(started).Batch(newBatch, items)` (≤ `Decision.MaxBatchItems` = 10,000).
- Each item runs through the gate in its own transaction, with its own rule and the starter's permissions; items succeed or are rejected
  independently. Order is not guaranteed; an item must honour the `CancellationToken`; external calls send `BatchItemContext.IdempotencyKey`.
- Setup per module: `services.AddDeedworkBatch<TDb>()`, `modelBuilder.UseDeedworkBatch()`; screens: host adds `AddDeedworkScreens(typeof(BatchRequests).Assembly)`.
- A process that installs the package needs an access policy outside Development (items run on behalf of a person), even with `RunInBackground = false`: register `IAccessPolicy`, or set `Deedwork:AllowAnonymousEverything=true` if it is open on purpose. Otherwise startup stops.

## In the application's book

The book (`/_deedwork/book`) draws follow-up work and batches from the tables generated at build time; nothing extra is declared. After the
command that asks for it comes a slice "SYSTEM · FOLLOW-UP" ("after the operation ends", plus "piece by piece until done" when the work asks for
itself again) or "SYSTEM · BATCH" ("separately for each item, on behalf of the item's person", ×N) with the work's or item's command and its
events. The work command needs no chapter line of its own when the command that asks for it is in a chapter (`DW063` counts it as covered),
but it needs a display name (`[Label]`, `DW067`). Its rules are (command, rule) pairs like any other: write their scenarios (skill
`deedwork-testing`, section 5).

## Don't

| Don't | Why | Instead |
|---|---|---|
| Emit one event per child in the user's command | Over the limit: the decision writes nothing | Follow-up work |
| Raise `Deedwork:MaxEventsPerCommand` to fit | Only postpones lock-table exhaustion | Follow-up work or batch |
| Reject in an untimed step ("nothing left") | Chain shows as broken stuck work | Write the "done" event |
| Keep a progress counter (`ProcessedSoFar`, `Skip = 9`) | Retries make it drift: items processed twice or skipped | Read remaining items from current state |
| Give follow-up work to another module's command | Startup error | Same module; tell other modules by publishing |
| Batch items that depend on order | Items run shuffled and in parallel | One command, or follow-up work |

## Read more

- [1. Large or slow work: record the event first, then do the work piece by piece with follow-up work](https://deedwork.github.io/best-practices#1-large-or-slow-work-record-the-event-first-then-do-the-work-piece-by-piece-with-follow-up-work) (worked example, failure table, tests)
- [Follow-up work](https://deedwork.github.io/messaging#follow-up-work) (storage, retries, timed work)
- [Batch jobs (optional: Deedwork.Batch)](https://deedwork.github.io/reference#batch-jobs-optional-deedworkbatch) (batch settings, security, cost)
- Tests: `t.RunFollowUps()`, `t.RunBatches()` (skill `deedwork-testing`).
- [The application's book](https://deedwork.github.io/book) (how the book tells chapters, follow-up work and batches)
