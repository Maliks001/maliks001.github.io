---
name: "deedwork-testing"
description: "Use when writing tests for a Deedwork app: rules, end-to-end through the gate, follow-up work, messaging, screens and scenarios. Covers pure rule tests, end-to-end tests through the gate with TestApp (generic over the module's DbContext; temporary SQLite or PostgreSQL database), follow-up work and batches (RunFollowUps, RunBatches), messaging (RunMessagingUntilIdle), time (FakeTimeProvider), users (TestUsers), the hidden-action contract, screen model and schema checks, web and browser tests, scenarios (the book's verified examples: Scenarios, ReceiveScenarios, ScenarioTests, the record file, DW064-DW066). xUnit v3 conventions of this framework included."
when_to_use: "A new feature needs tests, a test is flaky or waits with Task.Delay, a test must run on PostgreSQL, a screen/API test is needed, or DW064/DW065/DW066 asks for a scenario."
metadata:
  author: "Deedwork"
  tags: "testing, xunit, scenarios, postgresql, deedwork"
---

# Deedwork testing

## Test project

xUnit v3 (`xunit.v3`, executable test project), references `Deedwork.Core.Testing` (and `Deedwork.Messaging.Testing`, `Deedwork.Core.Web.Testing` as needed),
and binds the helpers to the module's context once:

```csharp
global using TestApp = Deedwork.Core.Testing.TestApp<Library.LibraryDbContext>;
```

Pass `TestContext.Current.CancellationToken` to every call that takes a token (analyzer xUnit1051).

## 1. The rule alone (no database)

The rule is a pure function: build the loaded state, call `Decide`, compare decisions (`Decision` has value equality, follow-ups included).

```csharp
[Fact(DisplayName = "a book on loan cannot be lent again (the rule is a pure function: no database)")]
public void LentBookIsNotLentAgain()
{
    var book = new Book { BookId = Book1, Title = "Dune", Borrower = "Ada" };

    var decision = LendBookRule.Decide(new LendBook(Book1, "Mehmet"), book);

    Assert.Equal(Decision.Reject(LendBookRule.Available), decision);
}
```

## 2. Through the gate

`TestApp.Start(configure)` builds the real app on a fresh temporary database (SQLite; PostgreSQL when `DEEDWORK_TEST_POSTGRES` is set) and
deletes it on dispose. `t.Do(cmd)` runs a setup command and fails the test with the reason if it is not accepted; `t.App.Execute` returns
the `Outcome` to assert on.

```csharp
[Fact(DisplayName = "through the gate: the second loan is rejected with the rule's code")]
public async Task SecondLoanRejected()
{
    await using var t = await TestApp.Start(s => s.AddDeedworkMessaging("com.example").AddLibrary());
    var shelf = await t.Do(new AddShelf("Novels"));
    var book = await t.Do(new AddBook(shelf, "Dune"));
    await t.Do(new LendBook(book, "Ada"));

    var second = await t.App.Execute(new LendBook(book, "Mehmet"), Ct);

    Assert.Equal(nameof(LendBookRule.Available), Assert.IsType<Outcome.Rejected>(second).Code);
}
```

## 3. Follow-up work, batches, messaging, time

No background loop runs in tests; drain the work deterministically:

```csharp
[Fact(DisplayName = "retiring a shelf of 12 books: the command touches no book, two follow-up steps withdraw them all")]
public async Task RetireShelfInSteps()
{
    await using var t = await TestApp.Start(s => s.AddDeedworkMessaging("com.example").AddLibrary());
    var shelf = await t.Do(new AddShelf("Old"));
    for (var i = 0; i < 12; i++) await t.Do(new AddBook(shelf, $"Book {i}"));

    await t.Do(new RetireShelf(shelf));
    Assert.Equal(2, await t.RunFollowUps(Ct));   // 9 + 3 books and "cleared"; the background loop does not run in tests

    await using var db = await t.Db();
    Assert.True(await db.Books.AllAsync(b => b.WithdrawnAt != null, Ct));
}
```

- `t.RunFollowUps()` returns the number of steps run; a timed one runs only after the clock passes its time: register
  `s.AddSingleton<TimeProvider>(clock)` with `var clock = new FakeTimeProvider(start)`, then `clock.Advance(…)`.
- `t.RunBatches()` runs batch items. `services.RunMessagingUntilIdle()` (`Deedwork.Messaging.Testing`) runs every module's delivery and inbox.
- Another module in the same test: `TestApp.Start(configure, modules: TestModule.Of<OtherDbContext>())`, its context via `t.Db<OtherDbContext>()`.
- A signed-in user: `s.AddSingleton<ICurrentUser>(TestUsers.SignedIn("user-1", claims))`.
- Waiting for real background work: `await Eventually.Until(ct => condition, timeout, "because …")`, never `Task.Delay`.

## 4. Contracts the framework gives you

- **Hidden actions:** whenever a screen hides an action, the rule refuses it. Seed records where each `When` is true and false:

```csharp
// the contract: whenever a screen hides an action (its When is false), the rule really refuses it
public sealed class LibraryHiddenActions : HiddenActionContract<LibraryDbContext>
{
    protected override void Configure(IServiceCollection services) => services.AddDeedworkMessaging("com.example").AddLibrary();

    protected override async Task<HiddenActionSeed> Seed(TestApp<LibraryDbContext> app)
    {
        var shelf = await app.Do(new AddShelf("Novels"));
        var old = await app.Do(new AddShelf("Old"));
        var free = await app.Do(new AddBook(shelf, "Dune"));
        var lent = await app.Do(new AddBook(shelf, "Emma"));
        var withdrawn = await app.Do(new AddBook(old, "Ulysses"));
        await app.Do(new LendBook(lent, "Ada"));
        await app.Do(new RetireShelf(old));
        await app.RunFollowUps();

        return new HiddenActionSeed(
            new Dictionary<string, object[]> { ["book"] = [free, lent, withdrawn], ["shelf"] = [shelf, old] },
            new Dictionary<string, object>());
    }
}
```

- **Screen model:** `Assert.Empty(ScreenModel.Build(featuresAssembly.GetTypes()).Warnings)` (labels, placement).
- **Schema:** `StoreGenerated.In(db.Model)` must be empty (no database-generated values); `ForeignKeyIndexes.Uncovered(db.Model)` empty.
- **Web (in process):** `WebApp<Program, TDb>` (`Deedwork.Core.Web.Testing`) sends htmx-like requests and parses HTML; same decisions as the API.
- **Browser:** `BrowserFixture<TDb>` + `BrowserTest<TDb>` (`Deedwork.Core.Web.BrowserTesting`, installed Chrome via Playwright).

## 5. Scenarios: the book's verified examples

A module with named rules also has **scenarios** (`Deedwork.Core.Testing`): examples declared as data that run through the gate and become the
examples of the application's book (`/_deedwork/book`). They do not replace the pure rule test (section 1): the rule test is fast and
detailed, a scenario is one example per rule and outcome, told to a reader who does not read code.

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

- **People and values:** `s.Person(name, id, claims…)`, `s.System(name)`, `s.SignedOut()`; `s.New<TId>(n)` is the nth id generated in the
  scenario (deterministic), `s.Known(value, name)` names a fixed value; the clock starts fixed, `Given(s.Wait(span))` moves it.
- **Given** is commands only, through the gate; **one outcome:** `Then(events…)`, `Rejected(rule)`, `Invalid(fields…)`, `Forbidden()` (only
  with a `Checked` runner), `Rows(rows…)` for a query. A rejection with values (`Decision.Reject(rule, ("max", 3))`) is declared with them,
  as the rejection gives them: `Rejected(rule, ("max", 3))` (`TranslatableText.Of(…)` / `TranslatableText.CheckMessage(…)` for translated
  values); undeclared or different values fail the scenario, and the book shows the filled message.
- **One runner per test assembly:** `public sealed class AppScenarios() : ScenarioTests<AppDb>(host: "../../src/App.Web", access: ScenarioAccess.Unchecked)`
  overriding `Start(Action<IServiceCollection> scenario)` to start the setup with `scenario` applied last. `host` is the app's folder relative to
  the test project; `access` is `Checked` only when the setup registers the app's real access policy (`AccessDeclarationHolds` checks it).
- **Subscribers:** `ReceiveScenarios` (`Deedwork.Messaging.Testing`): `.When(notice).Runs(command)`, `.Skips("reason {x}", ("x", value))`,
  `.Defers(…)`; the same runner runs them.
- **Record file:** `{host}/deedwork-scenarios/{test project}.json`, committed; the book reads it. `RecordIsCurrent` fails when it is stale;
  update with `DEEDWORK_SCENARIOS_UPDATE=1 dotnet test --filter "FullyQualifiedName~RecordIsCurrent"` (writes only if every scenario passes).
  Never put real personal data in a scenario: the file is committed and shown in the book; `[Secret]` values are not written.
- **Coverage at build time:** `DW064` (no scenarios), `DW065` (a (command, named rule) pair or a subscriber branch without its scenario),
  `DW066` (inconsistent declaration). Close a `DW065` by writing the scenario. A rule whose example is on another command:
  `[assembly: ScenarioWaiver(typeof(Command), typeof(RuleClass), nameof(RuleClass.Rule), exampleOn: typeof(Other))]`.
  `[assembly: NoScenarioCoverage("reason")]` waives the whole test project: not for a module's test project.

## Don't

| Don't | Instead |
|---|---|
| `Task.Delay` / `Thread.Sleep` to wait | `RunFollowUps`, `RunMessagingUntilIdle`, `Eventually.Until`, `FakeTimeProvider` |
| Mock `IApp`, the pipeline or EF | Real app on `TestApp` (temporary database) |
| Insert rows with `db.Add` for setup | Run the commands (`t.Do`), or `OutsideEvents("test setup")` when no command exists |
| Call a handler or rule class from a test to cover authorization | Execute through `t.App` (authorization is in the gate) |
| Skip or silence a failing test (`Skip =`, `#pragma`) | Fix it |
| Write events directly to set up a scenario, or silence `DW065` | `Given` commands through the gate; write the missing scenario |

## Read more

- [Getting started](https://deedwork.github.io/getting-started) (which test package to use: `Deedwork.Core.Testing`, `Deedwork.Messaging.Testing`)
- Common mistakes, the "In tests" parts: [follow-up work](https://deedwork.github.io/best-practices#in-tests), [caching](https://deedwork.github.io/best-practices#in-tests-1), [authorization](https://deedwork.github.io/best-practices#in-tests-2)
- [The application's book](https://deedwork.github.io/book) (scenarios, subscriber scenarios, the record file, the coverage check and its waivers)
