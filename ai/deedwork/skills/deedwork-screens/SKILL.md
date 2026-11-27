---
name: "deedwork-screens"
description: "Use when a Deedwork command or query needs a screen; screens are generated from the request records, not written by hand. Covers entity pages, main lists, tabs, action buttons, create buttons, forms, pickers, multi-step tasks, edit forms filled with current values, views, menu lists and user flows, built by naming rules and attributes ([Page], [Action], [Creates], [Task], [Pick], [Prefill], [Label], [Hidden]). Hiding a button is never authorization."
when_to_use: "Adding or changing screen attributes, a When condition, a custom .razor screen, or the host's AddDeedworkScreens / MapDeedworkScreens setup."
metadata:
  author: "Deedwork"
  tags: "screens, razor, htmx, forms, deedwork"
---

# Deedwork screens: generated from commands and queries

You do not write pages. The screen model is built at startup from the request records (htmx + server-side Razor), and every button, form,
picker and tab runs a command or query through the same gate as the API. A screen-specific `.razor` file replaces one generated part only
when the default is not enough.

## Prerequisites

- Package `Deedwork.Core.Web` in the host.
- Host: `builder.Services.AddDeedworkScreens(featuresAssembly)` (a stylesheet is required: `DeedworkScreenOptions.Stylesheet`), then
  `UseStaticFiles` → `UseRouting` → `UseAntiforgery` → `app.MapDeedworkScreens()`. Another module adds its screens with its own `AddDeedworkScreens(assembly)`.

## Naming rules (no attribute needed)

- A field whose type is an id (`BookId : IId<BookId, Guid>`) is that entity's id; the entity key comes from the type name (`BookId` → `book`).
- A command with a `BookId` field (and no `[Creates]`) is an **action** on the book page; the id comes from the page.
- A list query whose only required parameter is a `BookId` is a **tab** on the book page.
- A command field holding another entity's id is a **picker** filled from that entity's main list (`[Pick(typeof(List))]` narrows it).
- A list query parameter named `Search` gives the list and the picker a search box; other parameters are filters.
- Ids are never shown: the first readable column links to the record, the page title is the detail's first readable field.

## Attributes (all in `Deedwork.Core`)

| Attribute | On | Effect |
|---|---|---|
| `[Page("Book", "Books", List = typeof(ListBooks))]` | single-id query `IQuery<T?>` | Defines the entity, its detail card and main list (rows must contain the id) |
| `[Label("…")]` | record, parameter, field, enum member | Visible name (default language; translations in `texts.{lang}.json`) |
| `[Creates("book")]` | command `ICommand<BookId>` | "New" button on the main list; must not take the id and must return it |
| `[Action("Lend", On = "book", When = "OnLoan == false", Confirm = "…")]` | command | Button on the page; `When` is evaluated on the detail on the server |
| `[Task("…")]` | command | Menu entry: one step per id field, one form step, confirmation |
| `[Prefill(typeof(GetBook))]` | command | Edit form opens with the record's current values and seen version |
| `[Hidden]` | field, list, enum member, command | Not shown (`long Version` on details and rows: seen version, stale screens get 409) |
| `[Min]` `[Max]` `[MinLength]` `[MaxLength]` `[Pattern]` `[Email]` `[Check]` | parameters / command | Static checks: HTML attributes in the browser, same check in the gate |
| `[Trim]` `[Digits]` | text parameter of a command | Normalise the value before checks |
| `[Secret]`, `[Multiline]`, `[Radio]`, `[SearchFirst]` | parameters / list | Password box, textarea, radio buttons, "search first" hint |
| `[View("…", "Status=Requested")]`, `[MenuList]` | list query | Preset filtered menu entries; separate menu list |
| `[SystemOnly]` | command | No screen at all (only the system runs it) |

`When` syntax: `Field op Value` joined by `&&`; ops `== != < <= > >=`; value is an enum member, a number, `true` or `false`; fields come
from the page's detail record. Checked at build time (`DW026`, `DW029`).

## Examples

The entity page (detail with a hidden version, cached query):

```csharp
[Page("Book", "Books", List = typeof(ListBooks))]
[Cached]
public record GetBook([Label("Book")] BookId BookId) : IQuery<BookDetails?>;

public record BookDetails(
    [Label("Title")] string Title,
    [Label("Borrower")] string? Borrower,
    [Label("On loan")] bool OnLoan,
    [Label("Withdrawn")] bool Withdrawn,
    [Hidden] long Version);

public sealed class GetBookHandler(LibraryDbContext db) : IQueryHandler<GetBook, BookDetails?>
{
    public Task<BookDetails?> Handle(GetBook query, CancellationToken ct = default) =>
        db.Books.AsNoTracking()
            .Where(b => b.BookId == query.BookId)
            .Select(b => new BookDetails(b.Title, b.Borrower, b.Borrower != null, b.WithdrawnAt != null, b.Version))
            .SingleOrDefaultAsync(ct);
}
```

An edit action whose form opens filled (same-named fields match; `[Prefill(nameof(Details.Other))]` maps a differently named one):

```csharp
[Action("Rename", On = "book")]
[Prefill(typeof(GetBook))]
public record RenameBook(
    [Label("Book")] BookId BookId,
    [Label("Title"), MaxLength(200)] string Title) : ICommand;

public record BookRenamed(BookId BookId, string Title) : IEvent
{
    public void Apply(Book book) => book.Title = Title;
}

public static class RenameBookRule
{
    public static readonly Rule Exists = new("The book does not exist");

    public static Decision Decide(RenameBook cmd, Book? book) =>
        book is null ? Decision.Reject(Exists) : Decision.Emit(new BookRenamed(cmd.BookId, cmd.Title));
}

public sealed class RenameBookHandler(CommandPipeline<LibraryDbContext> pipeline) : ICommandHandler<RenameBook>
{
    public Task<Outcome> Handle(RenameBook cmd, CancellationToken ct = default) => pipeline.Execute(async db =>
        RenameBookRule.Decide(cmd, await db.Books.FindAsync([cmd.BookId], ct)), ct);
}
```

## Do

- **Hide only what the rule would refuse.** When `When` is false the rule must reject the command; prove it with `HiddenActionContract<TDb>`
  (skill `deedwork-testing`). The reverse is not promised: a visible button may still be rejected.
- **Reference other records by id type, never by text** (`ShelfId`, not `string ShelfName`): the form draws a picker; codes and emails are
  what the picker searches and shows.
- **Give every visible field a `[Label]`**; missing labels and commands with no place on screen are warnings at startup and errors in the
  screen-model test (`ScreenModel.Build(types).Warnings` must be empty).
- **Custom screen:** a `.razor` component named by convention replaces one slot (`{Entity}Page`, `{Command}Form`, `{List}View`, or app-wide
  `AppEntityPage`, `AppShell` …), same parameters as the generic one. See ui-standard section 9. A custom `AppShell` gets the phone layout only
  if it wraps its menu in `ResponsiveMenu` (once per page) and shows the content in `MainArea` (ui-standard 9.4).
- **Several commands with branches** (shop: basket → address → payment) are a user flow (`[UserFlow]` class, experimental), not a task.

## Don't

| Don't | Why | Instead |
|---|---|---|
| Treat a hidden button as permission | Anyone can post the form address | Access policy in the gate (`IAccessPolicy`); hiding is convenience |
| Return 403 or check roles in a screen, controller or endpoint | Surfaces drift; the gate decides | Policy by request name |
| Show or ask for an id in a text box | Users never type ids | Id-typed field → picker; `[Hidden]` if internal |
| Put state checks into `When` only | `When` is display; the gate does not evaluate it | Same condition in the rule |
| Add JavaScript validation by hand | Duplicates the static checks | Attributes; `[Check]` for multi-field |

## Read more

- [3. Naming rules](https://deedwork.github.io/ui-standard#3-naming-rules), [4. Attributes](https://deedwork.github.io/ui-standard#4-attributes),
  [4.1 Visibility condition (`When`)](https://deedwork.github.io/ui-standard#41-visibility-condition-when), [4.2 Static checks](https://deedwork.github.io/ui-standard#42-static-checks)
- [5. How results appear on screen](https://deedwork.github.io/ui-standard#5-how-results-appear-on-screen) (status codes, seen version, `[Prefill]`)
- [6.1 User flows (experimental)](https://deedwork.github.io/ui-standard#61-user-flows-experimental), [9. Server-side structure](https://deedwork.github.io/ui-standard#9-server-side-structure) (custom screens)
