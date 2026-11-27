---
name: "deedwork-feature"
description: "Use when adding or changing a command, query or feature (vertical slice) in an app built on the Deedwork framework. Covers the request record, named rule, event with Create/Apply, handler on CommandPipeline, query and list handlers. Gives the do/don't list that keeps every write event-only, rules pure and the single gate (IApp) in charge."
when_to_use: "New command or query, a new business rule or rejection, a value a command returns, a list with paging, or any code that writes data in a Deedwork module."
metadata:
  author: "Deedwork"
  tags: "vertical slices, commands, queries, business rules, deedwork"
---

# Deedwork feature: one vertical slice

A Deedwork app changes data only through **commands**. A command runs through the single gate (`IApp.Execute`), its **rule** reads state and
returns a `Decision`, accepted decisions are **events**, and the pipeline (`CommandPipeline<TDb>`) applies the events to records, writes the
event log and saves, all in one transaction. Queries (`IApp.Query`) only read. Screens, API, messaging and cache sit behind the same gate, so
a feature written this way behaves the same on every surface.

## The parts of a slice

| Part | Shape | Rule of thumb |
|---|---|---|
| Command | `record X(...) : ICommand` or `: ICommand<TId>` (creation returns the new id) | Never takes the id of the record it creates. Single-field checks are attributes (`[Min]`, `[MaxLength]`, `[Pattern]`, `[Email]`), multi-field `[Check("End > Start", "...")]` |
| Event | `record Xed(...) : IEvent` with `Create()` (new record) or `Apply(Entity e, ...)` (change) | Carries the non-nullable id of every record it creates or changes. `Create`/`Apply` only copy event fields: no computation |
| Rule | `static class XRule` with `public static readonly Rule Name = new("message");` and a pure `static Decision Decide(...)` | Reads only its arguments; returns `Decision.Emit(...)` or `Decision.Reject(Rule)`. Ids and time arrive as values |
| Handler | `ICommandHandler<X>` / `ICommandHandler<X, TId>` over `CommandPipeline<TDb>` | Loads, gets a new id from `IIdProvider<TId>`, calls the rule, returns the decision. Never writes |
| Query | `IQuery<T?>` + `IQueryHandler`; list `IListQuery<TRow>` + `IListQueryHandler` returning `Listing.Of(...)` | `AsNoTracking()`, project to an immutable record; caller picks page or cursor |

No registration: `AddDeedworkCore(assembly)` finds handlers, id providers and rules. One handler per request; request names are unique in the app.

## Example: create, change, list

A command that creates a record and returns its id:

```csharp
[Creates("book"), Label("Add book")]
public record AddBook(
    [Label("Shelf")] ShelfId ShelfId,
    [Label("Title"), MaxLength(200)] string Title) : ICommand<BookId>;

public record BookAdded(BookId BookId, ShelfId ShelfId, string Title) : IEvent
{
    public Book Create() => new() { BookId = BookId, ShelfId = ShelfId, Title = Title };
}

public static class AddBookRule
{
    public static readonly Rule ShelfOpen = new("The shelf does not exist or is retired");

    public static Decision Decide(AddBook cmd, Shelf? shelf, BookId newId) =>
        shelf is null || shelf.RetiredAt is not null ? Decision.Reject(ShelfOpen)
        : Decision.Emit(new BookAdded(newId, cmd.ShelfId, cmd.Title));
}

public sealed class AddBookHandler(CommandPipeline<LibraryDbContext> pipeline, IIdProvider<BookId> ids) : ICommandHandler<AddBook, BookId>
{
    public Task<Outcome<BookId>> Handle(AddBook cmd, CancellationToken ct = default) => pipeline.Execute(async db =>
    {
        var shelf = await db.Shelves.FindAsync([cmd.ShelfId], ct);
        var newId = await ids.Next(db, ct);
        return AddBookRule.Decide(cmd, shelf, newId);
    }, events => events.OfType<BookAdded>().Single().BookId, ct);
}
```

A command that changes a record, with named rules (the event is also published to other modules: see `deedwork-messaging`):

```csharp
[Action("Lend", On = "book", When = "OnLoan == false && Withdrawn == false")]
public record LendBook(
    [Label("Book")] BookId BookId,
    [Label("Borrower"), MaxLength(100)] string Borrower) : ICommand;

[Published("BookLent", Subject = nameof(BookId))]
public record BookLent(BookId BookId, string Borrower) : IEvent
{
    public void Apply(Book book) => book.Borrower = Borrower;
}

public static class LendBookRule
{
    public static readonly Rule Exists = new("The book does not exist");
    public static readonly Rule InStock = new("The book was withdrawn");
    public static readonly Rule Available = new("The book is already on loan");

    public static Decision Decide(LendBook cmd, Book? book) =>
        book is null ? Decision.Reject(Exists)
        : book.WithdrawnAt is not null ? Decision.Reject(InStock)
        : book.Borrower is not null ? Decision.Reject(Available)
        : Decision.Emit(new BookLent(cmd.BookId, cmd.Borrower));
}

public sealed class LendBookHandler(CommandPipeline<LibraryDbContext> pipeline) : ICommandHandler<LendBook>
{
    public Task<Outcome> Handle(LendBook cmd, CancellationToken ct = default) => pipeline.Execute(async db =>
        LendBookRule.Decide(cmd, await db.Books.FindAsync([cmd.BookId], ct)), ct);
}
```

A list query: sort keys together unique (last key the id), paging chosen by the caller (`.Page(n, size)` or `.After(cursor, size)`):

```csharp
[Label("Books")]
public record ListBooks([Label("Search")] string? Search = null) : IListQuery<BookRow>;

public record BookRow(
    [Label("Book")] BookId BookId,
    [Label("Title")] string Title,
    [Label("Borrower")] string? Borrower,
    [Hidden] long Version);

public sealed class ListBooksHandler(LibraryDbContext db) : IListQueryHandler<ListBooks, BookRow>
{
    public IListing<BookRow> Handle(ListBooks query)
    {
        var books = db.Books.AsNoTracking();
        if (query.Search is { Length: > 0 } search)
            books = books.Where(b => b.Title.Contains(search));

        return Listing.Of(books)
            .OrderBy(b => b.Title)
            .ThenBy(b => b.BookId)   // last key unique: the cursor never skips or repeats a row
            .Select(b => new BookRow(b.BookId, b.Title, b.Borrower, b.Version));
    }
}
```

Running it: `await app.Execute(new LendBook(id, "Ada"))` returns an `Outcome` (`Ok`, `Invalid` field errors, `Rejected` with `Code` = rule
name, `Conflict`, `Forbidden`); `ICommand<T>` returns `Outcome<T>.Ok` with `Value`. `await app.Query(new GetBook(id))` returns the result directly.

## Do

- **Write only through events.** New record: the event's `Create()`. Change: the event's `Apply(record)`; the pipeline loads `Apply`'s
  parameters from the ids in the event (two of one type: by parameter name, `Apply(Book from, Book to)` ↔ `FromBookId`, `ToBookId`).
  `Apply`/`Create` may be `static` when they use none of the event's fields (`public static void Apply(Course c) => c.Status = Archived;`):
  follow CA1822, never suppress it.
- **Compute in the rule, carry the result in the event.** Counters, thresholds, order keys, `At + Lifetime`: the rule computes, the event
  has a field, `Apply` assigns it. The event log then shows what happened without replaying logic.
- **Name every rejection.** `public static readonly Rule HasSeat = new("Course is full");` then `Decision.Reject(HasSeat)`; the code is the
  field name (`"HasSeat"`), screen and API branch on it. A value in the message: template `new("At most {max} characters")` and
  `Decision.Reject(rule, ("max", 500))`.
- **Put the new command or query in the book.** Add it to the chapter whose story it belongs to (`c.Step<NewCommand>()` in a `Chapter`'s
  `Define`; a record with a status field is one `c.Record<TEntity>()`, its steps come from the code), give it a display name (`[Label]`, or its
  `[Page]`/`[Action]`; `DW067`), and write a scenario per outcome the book should show: one rejected scenario per named rule, one accepted
  (skill `deedwork-testing`, section 5). The build asks for each missing (command, rule) pair (`DW065`).
- **Several events:** `Decision.Emit(a, b)`; at most 10 per command (`Decision.MaxEvents`). Work whose size comes from stored data
  (every student of a course) goes to follow-up work, a list from the input goes to a batch: see `deedwork-long-work`.
- **Guard decisions on absence or counts.** The rule runs outside the transaction; records it loads with tracking are protected, but a count,
  a projection or "no such row" is not. Before such a read: `await db.DependsOn(id, ct)` (the tag of the id). `FindAsync` that finds nothing is
  guarded by the framework.
- **New ids and time are inputs.** `await ids.Next(db, ct)` from `IIdProvider<TId>` (default Guid v7), time from `TimeProvider`
  (`TimeProvider? clock = null`, then `(clock ?? TimeProvider.System).GetUtcNow()`), both passed to `Decide`.
- **Who may run it** is the access policy's job (`IAccessPolicy`, asked by the gate with the request name), not the handler's.
- **Grant every new command or query to the roles that run it**, where the app keeps its permissions (role seed, policy list; names written
  in code are declared with `IAccessPolicyNames`, so a typo stops startup). The default `AllowAll` hides a missing grant; under a real policy
  the new request is refused (403) for everyone not granted.
- **Commands only the system runs** (follow-up work, a subscriber processing another system's statement): `[SystemOnly]`.

## Don't

| Don't | Why | Instead |
|---|---|---|
| `db.Add`, `db.Update`, `SaveChanges`, `ExecuteUpdate` in a handler or rule | The context refuses writes outside the pipeline's save (definition error) | Return a decision; the event's `Create`/`Apply` writes |
| Service layer, repository, `IXService` around the handler | Hides loads from the pipeline's guard and the analyzers | Handler loads, static rule decides |
| State checks in the screen, controller or API | Surfaces drift; the gate never sees them | Rule (`Decide`) |
| Static checks inside the rule (`if (cmd.Capacity < 1)`) | Duplicated, not shown in the form | `[Min(1, "…")]` on the parameter |
| `Decision.Reject("text")` | Build error by default (`DW019`): no code for screen, API and catalog; the scenario check and the book cannot see it | `Decision.Reject(Rule)` with a named `Rule` field |
| Logic in `Apply`/`Create` (`++`, `if`, `DateTime.UtcNow`) | Event no longer records the decision (`DW008`) | Compute in the rule, add an event field |
| `db.Books.Find(id)` or passing `FindAsync` as a method group | Not intercepted (`DW006`) | `await db.Books.FindAsync([id], ct)` |
| `FirstOrDefaultAsync(b => b.Number == n)` to prove absence | "Not found" is unguarded (`DW051`) | `DependsOn` first, or a unique index (then a narrow, justified `#pragma`) |
| Calling a cached query from a handler or rule | The guard cannot see cached input (`DW014`) | Read from `db` in the slice |
| Calling another handler or pipeline from a handler | Nested commands are refused (`NestedCommandException`) | One command per transaction; chain with follow-up work or messaging |
| Database defaults, identity columns, sequences, `now()` | The app generates every value (Deedwork rule) | `IIdProvider<TId>`, `TimeProvider`, values in events |

## Read more

- [Anatomy of a slice](https://deedwork.github.io/reference#anatomy-of-a-slice) (slice parts, named rules, `Apply`/`Create` only map, parts
  of a record, the `[OutsideEvents]` rule and the full diagnostics table)
- [Running a command](https://deedwork.github.io/reference#running-a-command) and [Running a query](https://deedwork.github.io/reference#running-a-query)
- [Concurrency](https://deedwork.github.io/reference#concurrency) (what is guarded, `DependsOn`, event limit)
- [Getting started](https://deedwork.github.io/getting-started) (smallest working app)
- [The application's book](https://deedwork.github.io/book) (chapters, scenarios, what the build checks: DW062-DW067)
- [3. Authorization: in the core, at the single gate; never in the presentation layer](https://deedwork.github.io/best-practices#3-authorization-in-the-core-at-the-single-gate-never-in-the-presentation-layer) (authorization in the gate, never in a surface)
- Ids, entities, context, migrations: skill `deedwork-data`. Screens: `deedwork-screens`. Tests: `deedwork-testing`. A DW diagnostic: `deedwork-diagnostics`.
