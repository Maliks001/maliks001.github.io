# Getting started

Deedwork is an event-based application framework for .NET 10, inspired by the DCB (dynamic consistency boundary) pattern: every change is made
by a command, passes through a rule, and is stored as an event; records are updated from events. Commands and queries run through a single gate
(`IApp`); screens and the API call that gate, and messaging and the cache plug in behind it, so every interface behaves the same. This page builds the smallest
working application and tells you what to read where. The README is the detailed reference.

## 1. The project (from the packages)

The framework comes as NuGet packages (`Deedwork.*`, nuget.org; version 0.99.0). The analyzers and code generators (id members, the interceptor for `FindAsync`
calls, generated command tables, build-time checks) come with the `Deedwork.Core` package and attach themselves to every project that reaches `Deedwork.Core`
directly or through another package or project; you add nothing to the project file for them. The project file:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Deedwork.Core" Version="0.99.0" />
    <PackageReference Include="Deedwork.Core.Sqlite" Version="0.99.0" />
    <!-- Deedwork.Core.Sqlite does not bring EF's SQLite provider: the application chooses it (see the Providers page) -->
    <PackageReference Include="Microsoft.EntityFrameworkCore.Sqlite" Version="10.0.*" />
  </ItemGroup>
</Project>
```

Deedwork packages depend on each other with the exact version: use all of them at the same version. If the analyzer is turned off in a project
(`<DeedworkAnalyzers>false</DeedworkAnalyzers>`, README paragraph "**No line is written to the project**"), the generators do not run either, and the first build fails like this:
`CS0535: 'BookId' does not implement interface member 'IId<BookId, Guid>.From(Guid)'`.

**Styles for screens** (`Deedwork.Core.Web`; screens are written with Tailwind + Basecoat classes, styling is the application's job). The package carries the framework's
style layer (`deedwork.css`: it imports Basecoat and adds the screens' visual standard on top; [screen standard](/ui-standard#94-visual-standard)),
Basecoat and the list of classes its components use; before the build they are copied into the project's `obj/deedwork/styles/` folder
(the `DeedworkStyles` target). The application's Tailwind entry file (`Styles/app.css`) points at this fixed path:

```css
@import "tailwindcss";
@import "../obj/deedwork/styles/deedwork.css";
@source "../obj/deedwork/styles/deedwork-classes.txt";
/* If Deedwork.Messaging.Web is used: */
@source "../obj/deedwork/styles/deedwork-messaging-classes.txt";
```

The framework does not package Tailwind: the application runs its own compiler, the standalone Tailwind CLI 4.x (`tailwindcss`) or, with Node,
`npx @tailwindcss/cli`. The step that produces the CSS before the build (add it to the web project; it depends on the target that copies the styles):

```xml
<Target Name="BuildCss" BeforeTargets="BeforeBuild" DependsOnTargets="DeedworkStyles">
  <!-- With Node: npx @tailwindcss/cli -i Styles/app.css -o wwwroot/app.css --minify -->
  <Exec Command="tailwindcss -i Styles/app.css -o wwwroot/app.css --minify" WorkingDirectory="$(MSBuildProjectDirectory)" />
  <ItemGroup>
    <Content Remove="wwwroot/app.css" />
    <Content Include="wwwroot/app.css" />
  </ItemGroup>
</Target>
```

`wwwroot/app.css` is regenerated on every build; if the file is missing, a warning is written at startup in development (log 1006) and the screens appear unstyled.

## 2. First module: id, record, context, two commands

`Library.cs`:

```csharp
using Deedwork.Core;
using Microsoft.EntityFrameworkCore;

namespace App;

// id: one line; the framework's generator writes the From, ToString, and ordering members
public readonly partial record struct BookId(Guid Value) : IId<BookId, Guid>;

// record: its key is the id type, its version is the long Version (so a concurrent change is not lost silently)
public sealed class Book
{
    public BookId BookId { get; init; }
    public string Title { get; set; } = "";
    public string? Borrower { get; set; }
    public long Version { get; set; }
}

// the module's context: maps the event log, turns on the framework's model rules
public sealed class LibraryDb(DbContextOptions<LibraryDb> options) : VersionedDbContext(options)
{
    public DbSet<Book> Books => Set<Book>();
    public DbSet<EventLogRow> EventLog => Set<EventLogRow>();

    protected override void ConfigureConventions(ModelConfigurationBuilder configurationBuilder) =>
        configurationBuilder.UseDeedworkConventions(typeof(LibraryDb).Assembly);

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Book>().HasKey(b => b.BookId);
        modelBuilder.UseDeedworkModel(typeof(LibraryDb).Assembly);
    }
}

// rules: named (the screen, the API, and the catalog know the rejection code)
public static class BookRules
{
    public static readonly Rule Exists = new("Book not found");
    public static readonly Rule Available = new("Book is already on loan");
}

// command 1: add a book; the system generates the new id, the event's Create() builds the record
[Label("Add book")]
public record AddBook(string Title) : ICommand<BookId>;

[Label("Book added")]
public record BookAdded(BookId BookId, string Title) : IEvent
{
    public Book Create() => new() { BookId = BookId, Title = Title };
}

public sealed class AddBookHandler(CommandPipeline<LibraryDb> pipeline, IIdProvider<BookId> ids) : ICommandHandler<AddBook, BookId>
{
    public Task<Outcome<BookId>> Handle(AddBook cmd, CancellationToken ct = default) => pipeline.Execute(async db =>
        Decision.Emit(new BookAdded(await ids.Next(db, ct), cmd.Title)),
        events => events.OfType<BookAdded>().Single().BookId, ct);
}

// command 2: lend; the rule loads and decides, the change comes from the event's Apply
[Label("Lend book")]
public record LendBook(BookId BookId, string Borrower) : ICommand;

[Label("Book lent")]
public record BookLent(BookId BookId, string Borrower) : IEvent
{
    public void Apply(Book book) => book.Borrower = Borrower;
}

public sealed class LendBookHandler(CommandPipeline<LibraryDb> pipeline) : ICommandHandler<LendBook>
{
    public Task<Outcome> Handle(LendBook cmd, CancellationToken ct = default) => pipeline.Execute(async db =>
        await db.Books.FindAsync([cmd.BookId], ct) is not { } book ? Decision.Reject(BookRules.Exists)
        : book.Borrower is not null ? Decision.Reject(BookRules.Available)
        : Decision.Emit(new BookLent(cmd.BookId, cmd.Borrower)), ct);
}

// book: the requests' place in the story (read in the developer tools; does nothing at run time)
[Chapter("Lending books")]
public sealed class LibraryChapter : Chapter
{
    protected override void Define(ChapterBuilder c)
    {
        c.Step<AddBook>();
        c.Step<LendBook>();
    }
}
```

Things to watch for:

- A record is written only from an event: a new record from the event's `Create()`, a change from `Apply`. The rule itself does not add or change anything; if it does, the command fails when it runs, and the error text says what to do.
- A rule only reads and decides; it runs outside the transaction. If a record it read was changed by another command in the meantime, the command is not written, and the result is a conflict.
- Reject with a named rule (`Decision.Reject(BookRules.Available)`): the screen, the API, and the catalog (the application's description of its commands, queries, and events, shown in the developer tools) then know the rejection code (`Available`). A rejection without a named rule (`Decision.Reject("…")`) has no code, so the book and the scenario coverage check cannot see it; it is a build error by default (DW019).
- A chapter (`[Chapter]`) puts the requests in story order in the application's book; it does nothing at run time. If a request is in no chapter, the build warns (DW063; on in the sample, an application turns it on in `.editorconfig`).
- A display name (`[Label]`): the book tells requests and events by this name. In an assembly with chapters a request or event without a name makes the build warn (DW067); a request with a button on a screen takes its name from the button and needs no `[Label]`.

## 3. Running it

`Program.cs`:

```csharp
using App;
using Deedwork.Core;
using Deedwork.Core.Sqlite;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;

foreach (var line in await Demo.Run("Data Source=library.db")) Console.WriteLine(line);

namespace App
{
public static class Demo
{
    public static async Task<string[]> Run(string connection)
    {
        var services = new ServiceCollection()
            .AddDbContextFactory<LibraryDb>(o => o.UseSqlite(connection))
            .AddDeedworkCore(typeof(LibraryDb).Assembly)
            .AddDeedworkSqlite();
        await using var sp = services.BuildServiceProvider();
        await using (var db = await sp.GetRequiredService<IDbContextFactory<LibraryDb>>().CreateDbContextAsync())
            await db.EnsureReady(SchemaUpdate.Apply);   // sets up the schema (an application with a migration set applies the migrations)

        var app = sp.GetRequiredService<IApp>();
        var added = (Outcome<BookId>.Ok)await app.Execute(new AddBook("Dune"));
        var first = await app.Execute(new LendBook(added.Value, "Alice"));
        var second = await app.Execute(new LendBook(added.Value, "Bob"));
        return [$"{first.Kind}", second is Outcome.Rejected r ? $"{r.Kind}: {r.Message} ({r.Code})" : $"{second.Kind}"];
    }
}
}
```

```
$ dotnet run
Ok
Rejected: Book is already on loan (Available)
```

These two files are also kept as a small separate sample project in the framework's repository; it is built and run in a test (`GettingStartedTests`: if the document and the code drift apart, the test fails).

## 4. Next: what, where

| Need | Read |
|---|---|
| All parts of a slice (rule, static check, list query, the parts of a record) | README "Anatomy of a slice", "Running a command", "Running a query" |
| Screens (server-side, htmx) | the UI standard page (the screen standard); full example: the Host web project in the sample application. Styles: section 1 of this page, "Styles for screens" (Tailwind + Basecoat; if the style file is missing, a warning at startup in development, 1006) |
| The edit form opens with the record's current values (`[Prefill]`; action form, task, flow) | the UI standard page, section 5, "**The edit form opens with current values**" |
| Run a task at a later time ("mark as unanswered if still waiting after 10 minutes", a missed appointment): `Decision.Emit(…).FollowUp(work, at: time)` | the Messaging page, "Follow-up work" (timed follow-up work) |
| Talk to an external system (HL7, SOAP, a provider's webhook): incoming `IExternalInbox` / `MapDeedworkWebhook`, outgoing `IExternalTransport` / `AddDeedworkWebhookRecipient`; a screen that waits for the answer `[Page(RefreshWhile = …)]` | the Messaging page, "Receiving notices (announce)", "Sending: recipients and transport", "External operations that need an immediate answer (the screen waits)" |
| API | README "API (optional: Deedwork.Api)" |
| Authorization | README paragraph "**User and authorization**" (`IAccessPolicy`, `IAccessPolicyNames`) |
| SQLite or PostgreSQL | the Database providers page |
| Messaging between modules | the Messaging page |
| Cache | the Caching page |
| Read trail (who ran which query) | the Read trail page |
| External data sources | the External data sources page |
| Telemetry, log, health | the Telemetry page, README paragraph "**Health check (optional)**" |
| Testing | `Deedwork.Core.Testing` (`TestApp.Start`, temporary SQLite or PostgreSQL), for messaging `Deedwork.Messaging.Testing`; example: the Enrolment sample's tests |
| The application's book (chapters, scenarios, static copy) | [The application's book](/book) |
| What changed, what it broke | `CHANGELOG.md` |
| Full sample application | the sample application (Enrolment, Auth, Host: screen, API, messaging, authorization; Showcase: user flows) |
| Writing with an AI coding tool (Claude Code plugin `deedwork`, for other tools `ai/deedwork/AGENTS.md`) | README "AI tools" |
