# The application's book

The book describes the application so you don't have to read its code: which operation comes in which order, who can do it, when each rule rejects, what
happens by itself after an operation. It is not written by hand: it rests on the catalog and on the tables generated at build time; its examples
come from scenarios verified by tests. It does nothing at run time: chapters and scenarios do not change the application's behaviour and cost
nothing on the hot path.

You can read it in two places:

- **In the developer tools** (`Deedwork.Core.Web.DevTools`, `app.MapDeedworkDevTools()`): `/_deedwork/book`. Like the catalog and the
  architecture page it is mapped only in the development environment and answers only requests from this machine.
- **In the static copy:** `dotnet build -t:DeedworkBook` writes the book as files (section 8); it opens from disk in a browser, without the
  running application.

## 1. What the book shows

- **Chapters**, in the order they are written. Each chapter is a board: the columns are operations; the rows are "Who can do it", "Person or
  software", "Operation or list" and "Event (permanent record)". In a chapter with a record's process the order of the columns is found from
  the code (section 2).
- **Rules:** the operation's named rules, marked "has an example" or "no example". An unnamed rejection (`Decision.Reject("…")`) is invisible
  to the book; that is why it is a build error (`DW019`).
- **Examples:** each example starts with its scenario's title (a bold line, as written in the test), then the "Given · When · Then" lines
  (section 3). Every example is a test. An accepted example with no event says "accepted, nothing is recorded"; a rejection with values shows the
  message the person gets, with the scenario's values. When a list has two to-do lists with ready filters, an example shows only under the one
  whose filter its request's values match; an example no column takes (another value, or the request lacks the filter's field) shows once, in the
  list's first column on the page.
- **What happens by itself:** the subscriber's branches (run, skip, defer, with the reason), follow-up work ("after the operation ends", and
  "piece by piece until done" when it continues) and batches ("separately for each item, on behalf of the item's person"); the steps of a
  multi-step task.
- **"Who can do it":** the access policy's declaration (section 7).
- **Warnings** (at the top, when there are any): a build without the analyzers (the chains are incomplete), an operation whose place could not
  be found in the code and why, an out-of-date or unreadable scenario record.
- **"Requests in no chapter":** the requests that are in no chapter, by module. The book of an application without chapters is only this block.
- **Readable listing:** the board as text ("Show as a list"); screen readers and print read it, and on a narrow screen it is open instead of
  the board.

## 2. Chapters

A chapter is a class that puts existing requests in story order: `[Chapter("…")]` and deriving from `Chapter`. `Define` holds only what the
code does not know: which record and which requests belong to this story.

```csharp
[Chapter("Course applications", After = typeof(SubscriptionChapter),
    Summary = "A student applies, an instructor evaluates, a manager approves; on approval the student is subscribed to the course.")]
public sealed class CourseApplicationChapter : Chapter
{
    protected override void Define(ChapterBuilder c)
    {
        c.Record<CourseApplication>();
    }
}
```

- `c.Record<TEntity>()`: the record's process. Its steps and their order are found from the code: the events that assign a constant member to
  the record's status field, and the conditions of the actions on the record's page (`[Action(When = "Status == Submitted")]`). The record's
  page, its list and the to-do lists (`[View]`) come from there as well.
- `c.Step<TRequest>()`: a command or query without a process, in the written order.
- `c.Flow<TUserFlow>()`: a user flow as one step (experimental, `DWEXP002`).
- `After`: the previous chapter; without it the chapter comes first. Chapters after the same chapter are ordered by the class's full name.
  `Summary`: the sentence that introduces the chapter (written in the default language, translated).
- Follow-up work and a batch's item need no line of their own when the command that asks for them is in a chapter.

Checked at build time:

- `DW062` (error): the chapter's shape (only these three calls in `Define`, with a block body; a step is a request, once; `After` without a
  loop; `Record<T>`'s record has a process the code tells; `Step<X>` is not already covered by the same chapter's `Record<>`).
- `DW063` (warning, off by default): a request the assembly handles is in no chapter. A project that wants "every operation in a story" turns
  it on: `dotnet_diagnostic.DW063.severity = warning` in `.editorconfig`.
- `DW067` (warning): in an assembly with chapters, a request or event without a display name; the book would tell it by its code name. A
  request takes its name from `[Page]`, `[Label]`, `[Task]` or a single `[Action]`, an event from `[Label]`.

An operation whose place in the record's process cannot be found in the code is not invented: the book's warnings name it with the reason
("no button on the record's page", "its button's condition does not look at the status", "no status satisfies its button's condition",
"the event's assignment of the status cannot be read from the code").

## 3. Scenarios

A scenario is a verified example for the book: "given" these commands were accepted, "when" this request, "then" this outcome. It is declared
**as data**, not as a test method (`Deedwork.Core.Testing`): the record the book reads is produced from the declarations and does not depend on
the order the tests run in; the coverage check reads the declarations at build time (section 5).

```csharp
public sealed class LibraryScenarios : Scenarios
{
    protected override void Define(ScenarioBuilder s)
    {
        var librarian = s.Person("Librarian", "00000000-0000-7000-8000-000000000801");
        var dune = s.New<BookId>(1);

        s.Scenario("A book is added to the library")
            .When(librarian, new AddBook("Dune"))
            .Then(new BookAdded(dune, "Dune"));

        s.Scenario("A book on the shelf is lent")
            .Given(librarian, new AddBook("Dune"))
            .When(librarian, new LendBook(dune, "Alice"))
            .Then(new BookLent(dune, "Alice"));

        s.Scenario("A book that is not in the library is not lent")
            .When(librarian, new LendBook(dune, "Alice"))
            .Rejected(BookRules.Exists);

        s.Scenario("A book already on loan is not lent again")
            .Given(librarian, new AddBook("Dune"))
            .Given(librarian, new LendBook(dune, "Alice"))
            .When(librarian, new LendBook(dune, "Bob"))
            .Rejected(BookRules.Available);
    }
}
```

These scenarios are for the library on [Getting started](/getting-started); they compile and run in every
test run.

- **Who:** `s.Person(display name, id, claims…)` a signed-in person, `s.System(name)` the system identity, `s.SignedOut()` a signed-out person.
- **Values:** `s.New<TId>(n)` the nth id generated in the scenario (the runner replaces the generator of Guid-based ids with a deterministic one
  that counts from zero in each scenario; a generator the test registers itself stays), `s.Known(value, name)` a readable name for a fixed
  value (for example the organization the setup creates). The clock starts at a fixed moment (2026-01-05 09:00 UTC);
  `Given(s.Wait(TimeSpan.FromMinutes(11)))` moves it forward.
- **Given:** commands only, through the single gate (`IApp`), as the step's person. If one is not accepted the scenario fails with the reason.
  No event is written directly: a path around the rule and the access check could build a state that cannot happen.
- **Outcome** (exactly one): `Then(events…)` (accepted, the events in order and by value), `Rejected(rule)` (rejected by that named rule; when the rule's message is a
  template with values, with the rejection's values: `Rejected(rule, ("max", 3))`, named and ordered as the rejection gives them; an application
  text as `TranslatableText.Of(…)`, a static check's message as `TranslatableText.CheckMessage(…)`, and the book shows them in the page's
  language; values not declared or different fail the scenario),
  `Invalid(fields…)` (the static checks failed on exactly these fields), `Forbidden()` (the person may not run it; only with a `Checked`
  runner), `Rows(rows…)` (a query's first page or its single record, hidden columns included).
- **Database:** each scenario gets its own test application and temporary database (SQLite; PostgreSQL with `DEEDWORK_TEST_POSTGRES`);
  scenarios do not see each other.

### The runner

Each test assembly has exactly one runner: it runs every scenario of the assembly (each one a test row, "{the operation's label} ·
{title}") and writes one record file.

```csharp
public sealed class LibraryScenarioTests() : ScenarioTests<LibraryDb>(host: "../../src/Library.Web", access: ScenarioAccess.Unchecked)
{
    protected override Task<TestApp<LibraryDb>> Start(Action<IServiceCollection> scenario) => TestApp<LibraryDb>.Start(scenario);
}
```

- `host`: the application's (host project's) folder, relative to the test project's folder; the record is written to
  `{host}/deedwork-scenarios/{the test project's name}.json`.
- `access`: whether the test setup has the application's real access policy (`Checked`) or not (`Unchecked`). There is no default.
  The `AccessDeclarationHolds` test compares the declaration with the setup (with `Checked` the policy cannot be `AllowAll`, which lets everyone
  through).
- `Start`: sets up the test application; `scenario` holds the runner's registrations (ids, clock, person) and is applied **after** the setup's
  own registrations.

A scenario does not replace the pure rule test (`XRule.Decide`, no database): the rule test is fast and detailed, the scenario is the example
for the book.

## 4. Subscriber scenarios

A subscriber's branches (`Reaction.Run`, `Skip`, `Defer`) are shown with `ReceiveScenarios` from `Deedwork.Messaging.Testing`. The notice goes
through the real inbox path; the preconditions are commands again. The same runner runs them.

```csharp
public sealed class LoanReceiveScenarios : ReceiveScenarios
{
    protected override void Define(ReceiveScenarioBuilder s)
    {
        s.Scenario("A loan from the shop is recorded")
            .When(new LoanStarted("Dune", "Ada"))
            .Runs(new RecordLoan("Dune", "Ada"));

        s.Scenario("A loan without a borrower is skipped")
            .When(new LoanStarted("Dune", ""))
            .Skips("loan without a borrower");
    }
}
```

`Skips` and `Defers` take the reason's constant template and its values (`Skips("role {role}: …", ("role", "Teacher"))`). The book reads the
subscriber's branches from the code; a branch whose reason is not a constant string shows as "the reason is produced at run time" and cannot be
shown by a scenario: write the reason as a constant template with values ([Messaging between modules](/messaging)).

## 5. The coverage check (DW064-DW066)

Checked at build time in a test project that references `Deedwork.Core.Testing`:

| Code | Severity | What it asks for |
|---|---|---|
| `DW064` | Warning | A test project that sets up a test application (`TestApp<TDb>.Start`) and references an assembly with named rules has scenarios. |
| `DW065` | Warning | Every (command, named rule) pair of a covered application (a scenario runs one of its commands or receives one of its subscribers' notices) has a scenario rejected with that rule, or a waiver; every branch of a subscriber has a subscriber scenario that shows it. |
| `DW066` | Error | The declarations are consistent: the rule is the command's, the waiver's pair and example exist, one runner, no scenario without a runner, no `Forbidden` with an `Unchecked` runner, a readable shape, a subscriber scenario's outcome is one of the notice's branches. |

A missing scenario is closed by writing it, not by silencing the check. The check runs in full only in a command-line build (and in CI):
the IDE's project reference carries no rule or branch attributes.

### Waiver

When a rule's example is on another command (for example an approval that uses the shipping's rules):

```csharp
[assembly: ScenarioWaiver(typeof(ApproveOrder), typeof(ShipOrderRule), nameof(ShipOrderRule.InStock), exampleOn: typeof(ShipOrder))]
```

The reason is structural, not free text: the `exampleOn` command must have a scenario rejected with that rule (otherwise `DW066`). The book
writes "example: in …" next to the rule.

**Waiving a whole project** is only for a framework's own test projects (their test applications make no book): the reason is required and no
scenario may stand beside it.

```csharp
[assembly: NoScenarioCoverage("tests the framework with its test applications; their rules test the framework and make no book")]
```

## 6. The record file

The book reads the scenarios from the record file: `{host}/deedwork-scenarios/{the test project's name}.json`. Several test projects write
several files to the same host; the book merges every `*.json` in the folder.

- **Only the `RecordIsCurrent` test writes it**, and normally it does not write but compares: if the file is not the declarations byte for byte
  it fails and names the first difference. To update it: `DEEDWORK_SCENARIOS_UPDATE=1 dotnet test --filter "FullyQualifiedName~RecordIsCurrent"`.
  In this mode every scenario runs first; **only if all pass** is the whole file written again (temporary file, then move); if one fails
  nothing is written and the failing ones are listed.
- The file goes into the repository (it is the book's source) and not into the published output (it is removed from `Content` and `None`).
- If the file is out of date (an operation or rule the catalog does not know) or unreadable, the book shows no examples and says so in the
  warnings.

Format 1 (UTF-8, LF, two-space indentation; scenarios by class name, then by index). Not written: time stamps, commits, machine paths,
durations. The head and the last scenario of the library's record:

```json
{
  "format": 1,
  "project": "GettingStarted.Tests",
  "access": "unchecked",
  "scenarios": [
    {
      "source": "GettingStarted.Tests.LibraryScenarios",
      "index": 4,
      "title": "A book already on loan is not lent again",
      "kind": "command",
      "given": [
        { "who": "Librarian", "request": { "type": "App.AddBook", "fields": [ { "name": "Title", "value": "Dune" } ] } },
        { "who": "Librarian", "request": { "type": "App.LendBook", "fields": [
          { "name": "BookId", "value": { "new": "App.BookId", "n": 1 } },
          { "name": "Borrower", "value": "Alice" } ] } }
      ],
      "when": { "who": "Librarian", "request": { "type": "App.LendBook", "fields": [
        { "name": "BookId", "value": { "new": "App.BookId", "n": 1 } },
        { "name": "Borrower", "value": "Bob" } ] } },
      "then": { "kind": "rejected", "rule": "Available" }
    }
  ]
}
```

- `access`: the runner's declaration, `checked` or `unchecked`.
- A scenario: `source` (the scenario class's full name) and `index` (its place in the declaration, from 1) are its identity; `title` is only
  shown. `kind`: `command`, `query` or `receive`.
- A step: `who` (the person's display name or the system's name), `system: true` (the system identity), `signedOut: true` (a signed-out
  person; no `who`), `request` (the type's full name and its fields, in declaration order), or only `wait` (how far the clock moves,
  `"00:11:00"`). A subscriber scenario's `when` is the notice and has no person.
- A value: invariant text, `null`, an array, `{"new": type, "n": 1}` (an id generated in the scenario) or `{"known": name}` (a named value or
  a person).
- **A secret field** (`[Secret]`, or a nested record that carries one): `{"name": "Password", "value": null, "secret": true}`; the value is
  never written, the comparison uses the real value in memory.
- The outcome (`then.kind`): `events` (`events`), `rejected` (`rule`: the rule's code; `values`: the rejection's values, only for a rejection
  with values), `invalid` (`fields`), `forbidden`, `rows` (`rows`), for a subscriber `runs` (`command`), `skips` and `defers` (`reason`: the
  constant template, `values`: its values).
- A rejection's value (in `values`): `{"name": "max", "value": "3"}`; an application text has `"translatable": true` (the book shows its
  translation), a static check's message `"check": "<the request's full name>"` (the book shows that check's message in the page's language). A
  value that carries the value of a secret field of one of the scenario's requests is written like a secret field (`"value": null,
  "secret": true`; "••••" in the book). For an older record without values the book shows the rule's template as it is (still format 1: the
  fields are additive, an older reader ignores them).
- `waivers`: the test assembly's waivers (`command`, `rules`, `rule`, `exampleOn`); not written in an assembly without waivers.

If the format changes, `format` goes up; a book that reads a version it does not know shows no examples ("Update the framework").

## 7. The access declaration

The "Who can do it" row is the access policy's **declaration, not its decision**: the book never asks the policy (the decision is made only
in the single gate). The module that knows the policy gives its declaration through the developer tools' contract:
`ICatalogContributor.Access(services, requests, mode, ct)` returns lines per request (`CatalogAccess`: who, the source `code` or `data`, a note;
with `Request` `null` the line holds for every request and is written once at the top of the page).

- `AccessDescription.Live` (the developer page): what is read from data as well (for example the role table, "now"; it can change).
- `AccessDescription.Static` (the static copy): only the rules written in code; no database is opened, the same input gives the same output.
- In an application without a policy the row says "everyone (the application has no access rule)", with a policy that declares nothing
  "unknown", for a `[SystemOnly]` command and a subscriber's reaction "system only".
- **Verified lines:** only the scenarios of a `Checked` runner give "Verified: {person} can run it / cannot run it" lines (a successful outcome
  and `Forbidden()`). If an example contradicts the declaration the book writes the contradiction ("Fix the access rule or the declaration").

The book is built only when the page is requested; nothing runs on the path of the application's requests.

## 8. The static copy

```bash
dotnet build -t:DeedworkBook
dotnet build -t:DeedworkBook -p:DeedworkBookPath=../book-out
```

- **Only when asked:** it never runs in an ordinary build. Debug and Release alike; skipped when its inputs (the application, the references
  copied to its output, `appsettings*.json`, the scenario records, the tool) did not change.
- **Who:** an executable project that references `Deedwork.Core` and `Deedwork.Core.Web.DevTools`; not a test project, a framework project or a
  build without the analyzers (`DeedworkAnalyzers=false`). Otherwise the target stops and says why.
- **Where:** `DeedworkBookPath` (default `deedwork-book` in the project folder; a relative path is relative to the project folder). It does not
  write under the application's web root (`wwwroot`) and fails instead: that folder is served, and publishing the book must be a deliberate
  decision.
- **What:** a folder per language (`tr/index.html`, `en/index.html`), a language chooser `index.html` at the root, a shared `book.css` and
  `icon.svg`. No script and no external resource, relative links: it opens from disk or is copied into a subfolder of a site. The copy's title
  is "Book · {the assembly's name}", with "generated: version X" under it (no time stamp: the same input gives the same files). Access is
  `Static`; there are no links to the developer tools.
- **The examples** are read from the project folder's `deedwork-scenarios/` records (the tool is given the project folder as the content root).
- **Never published:** `deedwork-book/**` and `deedwork-scenarios/**` (and a custom `DeedworkBookPath`) are removed from `Content` and `None`.
- **No file is deleted:** the tool writes only its own files. Written again into the same folder with fewer languages, an old language folder
  stays (the root does not link to it); for a clean copy, empty the folder yourself. The tool works this way so that no data is lost if you give it the wrong folder.

### An example

[The sample application's book](/sample-book/en/) is the static copy of the framework's sample
application (course enrolment with its user and organization module), in English, made with the command under "One language" below.

### One language

The target writes every language of the application. For one language, run the tool directly with the application's
`deps.json` and `runtimeconfig.json` (the tool is `tools/model/Deedwork.Tools.dll` in the `Deedwork.Core` package):

```bash
dotnet exec --depsfile bin/Debug/net10.0/Shop.Web.deps.json --runtimeconfig bin/Debug/net10.0/Shop.Web.runtimeconfig.json \
  ~/.nuget/packages/deedwork.core/<version>/tools/model/Deedwork.Tools.dll \
  book bin/Debug/net10.0/Shop.Web.dll ../shop-book --language en --content-root .
```

- `--language <code>` (you can give it more than once): only these languages; a language the application does not have fails and names the
  application's languages.
- `--content-root <folder>`: the application folder the scenario records are read from; without it the working folder. The first output line
  names the root and the number of record files (`deedwork book: content root: …, record files: 2`): if the number is 0, the examples are being
  looked for in the wrong folder.
- `--timeout <seconds>` (default 300), and the application's own arguments after `--`.
- The application runs up to `Build()`; no server starts and no database is opened (code in `Program.cs` before `Build()` does run).

## 9. Personal data

The catalog carries only types and names. Scenario values are test values and **go into the repository with the record file and show in the
static copy**: do not put real personal data (a real name, e-mail or identity number) in a scenario; use made-up people. Secret fields
(`[Secret]`) are never written to the file.
