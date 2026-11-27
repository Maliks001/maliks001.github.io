# Changelog

Release notes for the framework, newest first. Each release has: **Changed** (visible to consumers; breaking changes are marked), **New**, **Fixed**,
**Schema** (changes to the framework's tables that need a migration, and a data step where needed), **Internal**. All packages are released with a single version.

- **After 0.99 (unreleased; the packages are unchanged, the public site and the Claude Code plugin):**
  - **Fixed (setup):** the plugin's setup is given everywhere as two commands: first `claude plugin marketplace add deedwork/deedwork.github.io`,
    then `claude plugin install deedwork@deedwork` (the home page's questions gave only the second one, which fails on its own). The home page's
    menu has "AI tools", Getting started has a short Claude Code step, and the overview links to it.
  - **New (versions):** the plugin's version is `0.99.0+skills.1`: corrected skills for the same framework version add `+skills.N` (Claude Code
    replaces an installed copy only when the version changes). Pinning the skills of one framework release (`…#v0.99.0`), updating by hand
    (`claude plugin update deedwork@deedwork`) and team setup (`--scope project`) are documented.
  - **Fixed (other tools):** for tools such as Cursor and Codex, the full address of `AGENTS.md` and how to copy the folder into a project are
    documented; the public repository has a root README.
  - **Fixed (skills):** the skills link straight to the site's English pages and no longer refer to places a reader of the public repository
    cannot see. The site's pages say "Reference" instead of "README".
  - **Fixed (site facts):** the home page's rule counts match the analyzers (69 rules, DW001 to DW069: 55 errors, 10 warnings, the other 4
    information or off by default), and the Reference's list of errors names DW054. The Overview says what is signed and what is not, in the
    words of the home page's questions (no strong names; nuget.org adds its repository signature). The screen standard's section 4 is in order.
  - **Fixed (site texts):** Reference, Getting started and Messaging have headings for their long paragraphs, and the names of sections that
    other pages quoted are links. The pages describe what the sample application does instead of pointing at its source files, tests or
    projects, and no longer carry internal review codes, decision dates or the history of earlier versions. Repeated text (the introduction,
    the caching warning about several replicas) stands in one place, with links from the others.
  - **Fixed (rule pages):** DW001 links to the id type in the Reference instead of naming a skill; DW012's right fix reads as one sentence.
  - **Fixed (skills' front matter):** the skills' descriptions carry no angle brackets (type parameters such as `ICacheVary<TKey>` and
    `TestApp<TDb>` showed as `&lt;`/`&gt;` in Claude Code's skill list, and Agent Skills validators rejected them as XML tags); each
    description opens with a short "Use when …" summary, followed by the detailed list of triggers. Every skill's front matter has `metadata`
    (`author`, `tags`). The caching and screens skills put their setup lines under "Prerequisites"; the screens skill's two examples are under
    "Examples".
  - **Fixed (site texts, second step):** the pages no longer name the framework's own test classes; they still say what a test covers
    ("tested", "pinned by a test"). The screen standard, Caching, the book, Telemetry, Common mistakes, External data sources, Database
    providers and the Reference have headings for their long paragraphs (existing links keep working). More sentences say who acts ("you" for what the
    developer does, the framework or the build for what happens by itself), and the screen standard's decision table says why each earlier
    choice changed.

- **v0.99 — the framework is named Deedwork (released):**
  - **Changed (screen behaviour, UI rule book):** `[Action(Confirm = "…")]` and the forms' `Confirm` parameter (`AppForm`, `CommandForm`,
    `DialogForm`, `FormSlot`, `CommandButton`) keep their name but their meaning changed: the text is no longer asked with the browser's
    confirmation window; it is written inside the form above the buttons (`p[data-confirm]`); a form-less `CommandButton` with a confirmation text
    opens a popover ([Cancel] focused, the action button sends; no extra request). A changed dialog does not close on a click outside, Esc,
    "Cancel" or the browser's Back; the line "You have unsaved changes." appears inside the dialog with [Discard changes and close] and [Back to
    the form] (an unchanged dialog closes as before). An empty table keeps its column headings, "No records." is inside the table
    (`td[data-empty]`); empty messages that are not tables carry `data-empty-frame="none"`. A refusal says who grants access ("… The
    application's administrator grants access."); the not-found page tells an undefined address from a missing record and carries a home link
    (the `NotFoundRecord` and `EntityNotFound` texts changed). A flow's leave confirmation is "Leave this flow?" + [Back to the flow] (focused) +
    [Leave the flow], in the middle of the window.
  - **New (screens):** `DeedworkScreenOptions.SignInPath` and `RegisterPath` (optional): the 403 page of a visitor who has not signed in carries
    sign-in and registration links that return to the page asked for (the `{return}` placeholder or `return=`; only a local path).
    `ForbiddenPage.SignInHref`, `RegisterHref` (a custom 403 screen gets them if it defines them). A hint line after a scrolling table container,
    shown only while it overflows (`[data-scroll-hint]`). New texts: `UnsavedChanges`, `DiscardAndClose`, `BackToForm`, `TableScrolls`,
    `LeaveFlowQuestion`, `StayInFlow`, `LeaveFlow`, `ForbiddenGrant`, `SignInRequired`, `SignIn`, `Register`. The entity page's header wraps on a
    narrow screen (the action buttons are not cut off); long picker options wrap (the box does not scroll sideways).
  - **Internal (sample Auth):** sets `SignInPath`/`RegisterPath`; the registration page reads `return` and goes back there.
  - **Changed (developer tools, UI rule book):** the catalog, the architecture diagram, the operation chain and the book page do not overflow
    sideways on a narrow screen (390 and 320 px): the catalog's tab bar and cards wrap, the plugins' tables scroll in their own box; the
    architecture diagram's flow list is one column on a narrow screen. Text is at least 13 px (the diagram's drawing is 15.5 px: 13 px on screen
    at the first fit's 0.85 floor). The focus ring is above 3:1 in both themes; in the flow drawing, text on a coloured box is in a darker tone
    (4.5:1). A scrolling box carries a hint: the catalog's table and the book's board show "Scrolls sideways →" only while they scroll (CSS
    container query, no script), the architecture canvas "{n} nodes are out of view; scroll or press Fit." (updated with the window, the zoom
    and scrolling). On the book page each chapter's columns are also an ordered list: open instead of the board on a narrow screen (below 48rem),
    folded under "Show as a list" on a wide one. New texts: `DevToolsTexts.NodesOutOfView`, `ScrollHint`, `BookAsList`.
  - **Changed (screen behaviour, UI rule book, R4):** the selected tab is in the page's address (`?tab=EventHistory`): pressing a tab writes the
    address, reload and Back return to the same tab, the tab stays after an action; an unknown name opens the first allowed tab. An empty table's
    message names the list ("Students: no records."; new text `NoRowsOf`). A task step's button names the next step ("Next: Choose course";
    `ForwardTo`); in a flow a screen with one way on says "Next: {target}", one whose next screen depends on a condition stays "Next" and carries
    `data-next="branch"`. Forms have a larger gap between fields (`gap-6`; in the filter form `gap-y-6` between rows). While a request runs the
    submit button shows an indicator after its label and the form is `aria-busy` (the button is not `disabled`, the focus stays; with reduced
    motion the indicator does not turn). A long menu entry wraps inside its own box.
  - **New (screens, R4):** `EntityPage.TabDenied` and `TabBar.TabDenied`: when a linked tab's query is refused at record level the page opens and
    the refusal shows only in the tab area (a custom entity page gets it if it defines it; one that does not stays the 403 page as before).
    `MenuPage.SignInHref`, `RegisterHref` (a custom `AppMenu` gets them if it defines them): a home page without any entry says what is going on
    (to a visitor who has not signed in "Sign in to get started." with sign-in and register links, otherwise "No page is open to you. Ask your
    administrator."). New texts: `NoRowsOf`, `ForwardTo`, `NoEntries`, `SignInToStart`.
  - **Changed (developer tools, R4):** the architecture diagram's flow list names each command by the name the user sees, the technical name on a
    muted second line; the operation chain's "Show data" button is `aria-disabled`, not `disabled`, while its request runs (the focus stays, a
    second press is ignored).
  - **Internal (sample Auth, R4):** on the role page two permissions with the same name are told apart by their place on screen, not by the
    technical name ("Students (Course tab)", "Students (list)"); `Permissions.Of` takes the screen model and the texts.
  - **New (screens, R5):** the `[Title]` attribute: makes a field of a detail result or a list row the record's title (the page title, the table's
    link column, the picker's option, the task's confirmation step); without it, today's rule (the first readable field). The field chosen with
    `[Title]` is not repeated on the detail card. Analyzer: DW068 (error; more than one `[Title]` in a record, or on an id, `[Hidden]`, `[Secret]` or
    list field), DW069 (information; a record without `[Title]` whose first readable field ends in `Number`/`No`/`Code`/`Kod` while another text field
    exists). A custom screen takes the title with `ScreenModel.TitleOf(…)`. New text: `RequiredNote`. `EntityPage` and `PickOptions` override
    `OnParametersSet` (they build the title once when the parameters arrive): a custom component deriving from them calls
    `base.OnParametersSet()` in its own `OnParametersSet`.
  - **Changed (screen behaviour, UI rule book, R5):** a required field's label carries `*`, and "Fields marked * are required." is written once at the
    top of the form (only when the form shows a required field). In a picker's option the name stands alone on the first line, the extra columns'
    values under it on a second line ("value · value"; a yes/no field stays "Label: Yes"); the picker's search box has no placeholder. A table row and
    a tab button change at once in every motion setting (Basecoat's row colour transition is off); other buttons keep their press transition.
  - **Changed (screen behaviour, R5, user decision):** while a tab or a list page loads, the pressed tab is selected at once and the area is
    `aria-busy`; when the answer takes more than ~300 ms the old content dims under "Loading…" (a fast answer shows nothing). The raw body of a 4xx/5xx
    answer other than 503 and a refusal drawn in place is no longer put into the area: "This section couldn't be loaded. Please try again shortly." +
    [Try again]. Client only (`app.js`, `deedwork.css`); new texts `SectionLoadFailed`, `TryAgain`.
  - **Changed (screen behaviour, R6, main-session decision):** when a tab's or a list's request gets no answer at all (the server is down, no
    connection) or something other than us aborts it (htmx's 60 s timeout), the area shows the same alert and [Try again] (before, the area just kept
    its old content without a message). The area's latest request wins: when a new request for the same area starts, the older one still running is
    aborted (silently; the server does not work in vain), and the older one's answer, error or failed connection never touches the area, the
    selected tab or the address. **Fix:** after a second tab was pressed, a late answer of the first tab drew the first tab under the second tab's
    address (`?tab=`; a reload opened the other tab); a late 500 put the alert over the second tab. Client only (`app.js`); the server output is
    the same.
  - **Changed (developer tools, R5):** on the book page a reference to another chapter starts with its column number ("→ column 5 · “Organizations and
    people” chapter"; the text of `DevToolsTexts.BookChapterColumn`); the board's lanes are told apart by two alternating grounds (the person or
    software lane and the event lane in the new `--band` colour; in the row headings and across the whole board, in both themes).
  - **New (documentation, book K10):** the application's book has its page, [the application's book](/book) (chapters, scenarios,
    subscriber scenarios, the coverage check and its waivers, the record file's format, the access declaration, the static copy, a
    personal-data warning); the reference has a book paragraph, `/_deedwork/book` in the developer tools line and rows DW062-DW067 in the analyzer
    table; "Getting started" says that an unnamed rejection is now a build error. AI skills: `deedwork-testing` (scenarios), `deedwork-feature`
    (put a new operation in a chapter, write its scenarios), `deedwork-messaging` (a constant reason template, subscriber scenarios),
    `deedwork-long-work` (follow-up work and batches in the book), `deedwork-model`
    (`reactions` of `flows`, `chapters`, `processes`, `chains`, `views`), `deedwork-diagnostics`.
  - **Changed (scenario API and book, K11b; the reading trial's findings):** a rejection with values (`Decision.Reject(rule, ("max", 3))`) is
    declared with its values in the scenario: `Rejected(rule, ("max", 3))` (named and ordered as the rejection gives them; an application text as
    `TranslatableText.Of(…)`, a static check's message as `TranslatableText.CheckMessage(…)`). **Breaking (tests):** a scenario of a rejection with
    values fails when it does not declare them or declares others; write every `Rejected(rule)` whose message is a template with its values, then
    renew the record with `DEEDWORK_SCENARIOS_UPDATE=1`. The record file carries the rejection's values (`values`; format 1, additive; a value that
    carries a secret field's value is masked; the new `ScenarioField.Translatable` and `ScenarioField.Check` mark a value that is an application
    text or a static check's message). The book: a rejection example shows the message the person gets, with its values and in the page's
    language (the template for an older record without values); every example starts with its scenario's title (a bold line); an accepted example
    with no event says "accepted, nothing is recorded"; the to-do lists of one query with ready filters show only the examples their filter matches.
    The sample application's scenario titles are English (so are the test names).
  - **Changed (sample application, book K11c; second reading trial):** the import's malformed-line message says the e-mail is optional:
    "Line {line}: number;given name;family name;e-mail expected (e-mail is optional)" (`ImportStudentsRule.LineShape`; the parser already accepted
    three or four parts). The two access examples of Add member name what tells them apart: "Ada (organization administrator; her role has this
    permission)" can run it, "… lacks this permission" cannot. A book test fails when an operation's access lines show the same label with both ✓
    and ✗. The framework's packages did not change.
  - **Changed (sample application, book K10b):** the sample's role names, Turkish until now, are English: `Administrator`
    (`OpenOrganizationRule.AdminRole`), `Instructor` (the new `AuthSeed.InstructorRole`), `Student` (`AuthSeed.StudentRole`); the scenarios' values
    are English too (people, organizations, notes, reasons, passwords). Turkish screens show the English role name. **The local sample data needs one
    reset:** the seed does not rename the old roles, it adds new roles with the new names; delete the sample host's local `deedwork.db` and
    `deedwork.auth.db` set up by an earlier version (startup builds them again from the migrations and the seed; demo data comes with `Demo:Seed`).
    The framework's packages did not change.
  - **New (public site, book K10b):** the English static copy of the sample application's book is in the repository (`docs/site/sample-book`) and on
    the site (`/sample-book/en/`); the book page's "The static copy" section links to it. The site's publishing script scans the copy without
    exemption; a test checks that it is current (written again with `DEEDWORK_BOOK_UPDATE=1`).
  - **New (developer tools and analyzer, book K1-K3):** the application's book. A chapter: a class deriving `Chapter` that carries
    `[Chapter("…", After = …, Summary = …)]`; its `Define(ChapterBuilder c)` holds only `c.Record<TEntity>()` (the record's process: the steps and
    their order from the code, the events that assign the status field a constant and the `When` of the actions on the record's page), `c.Step<TRequest>()`
    and the experimental `c.Flow<TUserFlow>()` (`DWEXP002`).
    A chapter does nothing at run time; its table is generated at build time. A chapter's label
    and `Summary` are application texts (translated in the language's texts file). Analyzer: DW062 (error; the chapter's shape), DW063 (warning, off by
    default; a request in no chapter, on in the samples), DW067 (warning; a request or event without a display name in an assembly with
    chapters). The book page `/_deedwork/book` (developer tools; drawn on the server, no script): a board per chapter (who can do it, person or
    software, operation, event), rules, what happens by itself (subscriber branches and their reasons, follow-up work, batches, the steps of a
    multi-step task), warnings, the "Requests in no chapter" block and the readable listing. New lists in `DevCatalog` (and in `catalog.json` and
    the model file): `Chapters`, `Processes`, `Chains`, `Views`; `CatalogFlow.Reactions` (a new `init` property, the subscriber's branches:
    `CatalogReaction`). The samples carry their chapters.
  - **New (developer tools, book K4):** the book page's "Who can do it" row shows what the access policy declares.
    `ICatalogContributor.Access` (new, empty by default, asynchronous; `CatalogAccess`, `AccessDescription.Static`/`Live`): the module that knows
    the policy gives "who" lines per request (`Request` `null`: every request, written once at the top of the page; `Role`: a role line;
    `Origin`: where the data comes from). The book does not ask the policy (`Load`/`IsAllowed` are not called); it runs only when the book page is
    requested (live), nothing on the hot path. The box shows "who (note)"; with more than two roles the first two by name and "+N"; the whole list
    and its source ("code", "data: …") in the box's title and the readable listing; a request without a declaration is still "unknown". The Auth
    sample gives its own declaration (`AuthCatalog`): the anonymous and own-account rules, for a request that needs a role the role table when
    live (one query), only "Permission: …" in `Static` mode (no database is opened). New texts: `DevToolsTexts.BookCode`, `BookData`,
    `BookDataFrom`, `BookDeclared`.
  - **New (testing, book K5):** the scenario API (`Deedwork.Core.Testing`): scenarios are declared as data (`Scenarios.Define`: `s.Person`, `s.System`,
    `s.Known`, `s.New<TId>(n)`, `s.Wait`, `s.Scenario(…).Given(…).When(…)` and exactly one outcome: `Then(…)`, `Rejected(…)`,
    `Invalid(…)`, `Forbidden()`, `Rows(…)`); given steps are commands, through the single gate. The single runner of a test assembly,
    `ScenarioTests<TDb>(host, access)` (abstract: the derived class builds the test application in `Start(Action<IServiceCollection>)`), runs each scenario as its own test row on its own application and temporary database; identifiers (a
    generator counting per scenario, only in place of the default Guid v7), the clock (a manual clock starting at 2026-01-05T09:00Z) and the person
    are deterministic. `RecordIsCurrent` compares the record file produced from the declarations (`{host}/deedwork-scenarios/{test project}.json`;
    the format is `ScenarioFile`, in `Deedwork.DevTools.Abstractions`); with `DEEDWORK_SCENARIOS_UPDATE=1` it first runs every scenario and writes
    only if all pass. `AccessDeclarationHolds` checks the runner's `ScenarioAccess` declaration against the setup's access policy.
    `Deedwork.Core.Testing` now references `Deedwork.DevTools.Abstractions`.
  - **New (developer tools, book K5):** the book page shows examples verified by tests, from the scenario record files: "rules: 6 · examples: 3" on
    an operation box's count line, "has an example" / "no example" on every rule, each example in three lines in the readable listing (Given / When /
    Then; a query's result with the screen table's columns), a warning for an out-of-date, unreadable or unknown-format record. The files are read
    from the content root, again when they change. In the sample, the 12 scenarios of the "Applying to a course" chapter (in Enrolment's test project).
  - **New (testing, book K6):** subscriber scenarios (`Deedwork.Messaging.Testing`): `ReceiveScenarios` are declared with the same `Define` pattern
    (`s.Scenario(…).Given(…).When(notice)` and exactly one outcome: `Runs(command)`, `Skips(reason)`, `Defers(reason)`; with the reason's template). The same
    single runner runs them: the notice is handed to the notice gate from the one sender the test setup permits for it, the inbox is processed, and the
    reaction is read from the inbox row (`Runs` also checks that the command is accepted and equal by value; the command is the reaction the real path
    returned). In the record file `kind: "receive"`, the outcome `runs` (`ScenarioOutcome.Command`), `skips` or `defers` (`ScenarioOutcome.Reason`).
    `Deedwork.Messaging.Testing` now refers to `Deedwork.Core.Testing`; `Deedwork.Core.Testing` opens its internal surface to it. New
    `ScenarioWaiverAttribute` (`Deedwork.Core.Testing`): the waiver of a (command, rule) pair whose example is on another command, with the
    `exampleOn` command (DW066 checks it at build time, K8).
  - **New (samples, book K6):** scenarios for every (operation, rule) pair of Enrolment: 36 of the 43 pairs have their own rejection scenario, the
    example of the 7 rules approving an application takes from subscribing to a course is on "Subscribe to course" (waiver); 9 scenarios of the
    membership notices' subscriber (the run and skip branches). The book page does not count a record file with subscriber scenarios as out of date;
    subscriber examples are drawn since K7b.
  - **New (samples, book K7):** scenarios for Auth, the showcase and the "Getting started" sample. Auth's runner is set up with the real access
    policy (`ScenarioAccess.Checked`): 24 of the 27 pairs have a rejection scenario, with examples that verify who can and cannot do an operation
    (`Forbidden()`: a person without a membership cannot open an organization, a manager whose role lacks the permission cannot add a member, an
    organization's manager cannot define a role); the other three pairs do not show as a rejection through the single gate (the password's "changed
    in the meantime" rule returns a conflict; signing in with an unknown account returns an empty result without a reason). Every one of the
    showcase's 28 pairs and of "Getting started"'s 2 pairs has a rejection scenario; a new test project for the "Getting started" sample (its record
    in the sample's own folder). The showcase's seed records now have fixed identifiers (`Seed.Id<TId>(n)`): scenarios name the
    product, slot, order, branch and shipping company by identifier; the showcase's record file is in its own host. Since K7c forbidden examples
    (`Forbidden`) show in the access lane as "✗ Verified" lines.
  - **Fix (testing, book K7):** a scenario's value comparison and record file ignore a decimal's trailing zeros and a `DateTime`'s kind (`Kind`): `25.0`
    or `25.00` read from the database equals the declared `25`, a time the provider returns as `Unspecified` equals the declared UTC time, by value
    (as equality in C#). A `DateTime` is written in the record without its kind (`2026-01-06T09:00:00.0000000`).
  - **New (developer tools, book K9):** the book's static copy: `dotnet build -t:DeedworkBook` (only when asked; Debug and Release; skipped when the
    inputs did not change) writes a folder per language (`tr/index.html`, `en/index.html`), a language chooser at the root (`index.html`) and the
    shared `book.css` to the project's `deedwork-book/` folder (`DeedworkBookPath`); the tool does the same with `Deedwork.Tools book <App.dll> <folder>
    [--language <code>]… [--content-root <folder>]`. The content comes from the same generator as `/_deedwork/book`: the header names the app and
    "generated: version X" (no time stamp, the version without its "+commit" part: the same input gives the same files), access comes from the code
    only (the role table is not read, no database is opened), the examples from the project's `deedwork-scenarios/` records; no script and no outside
    resource, relative links (it opens with `file://`). The tool does not write under the app's web root (`wwwroot`: that folder is served, publishing
    the book must be a deliberate decision). Six new developer tools texts (`BookCopyIntro`, `BookCopyIntroRoles`, `BookGenerated`, `BookLanguages`,
    `BookLanguage`, `BookOfApp`; with the book page 119 new `DevToolsTexts.Book…` texts in all): a host that declares a language the framework does not translate translates these too.
  - **Fixed (build, book K9):** the scenario records (`deedwork-scenarios/`) and the book's copy (`deedwork-book/`) no longer reach the output or the
    publish folder (`dotnet publish`): a web project counted their `.json` files as content (the samples' hosts `Host.Web` and `Showcase.Web`
    published their record files).
  - **Changed (analyzer, book K8c):** when the generator cannot be sure a subscriber's branch list for a notice is complete (the reaction is built in a
    method of another assembly that can build reactions, in an abstract, virtual or interface member, in a field or property, in a constructor parameter, beyond the scan's depth limit,
    or `Receive` is inherited), that notice's "outcome not one of the branches" DW066 is a **warning**, not an error (user decision 2026-11-25): a correct
    receive scenario does not fail the build; the message names the member that was not followed and why. With a complete list it stays an error. The
    generator writes this with the new `unfollowed` kind of `SubscriberBranchAttribute` (in the attribute only; not in the book's branch table). General
    methods that cannot build a reaction, such as `ValueTask.FromResult<Reaction>(…)`, do not count.
  - **New (analyzer, book K8b):** a subscriber's branches are checked at build time too (user decision 2026-11-25). Every subscriber branch (run a
    command, skip or defer with a reason) of a covered application (a scenario runs one of its commands or sends one of its subscribers' notices) needs a
    receive scenario that shows it (`ReceiveScenarios`: `When(notice).Runs(command)` / `.Skips("template", …)` / `.Defers(…)`), otherwise DW065 (it names
    the subscriber, the notice and the branch); the matching is the book's (the same notice, the same command or the same reason template). A scenario
    whose outcome is not one of the notice's branches, or whose form cannot be read (a notice or command not of a concrete type, a reason that is not a
    constant, an outcome not directly on `When`), gives DW066. A branch a scenario cannot show (a command known only as an interface, a reason made at run
    time or no reason) is not asked for. The generator also writes every row of the book's branch table as a module attribute: new
    `SubscriberBranchAttribute` (`Deedwork.Core`, `EditorBrowsable(Never)`; not written by hand, not read at run time; in the command-line build only).
    The DW065 and DW066 rows of the `deedwork-diagnostics` skill mention branches too.
  - **Changed, breaking (analyzer, book K8):** an unnamed rejection (`Decision.Reject("…")`, DW019) is now a **build error** by default (it was a
    warning that was off by default): the scenario coverage check and the book cannot see an unnamed rejection. Name the rule
    (`public static readonly Rule X = new("…");` → `Decision.Reject(X)`), or, in a project that writes unnamed rejections on purpose, turn it off in
    `.editorconfig` (`dotnet_diagnostic.DW019.severity = none`) or use a `#pragma` with its reason in place.
  - **New (analyzer and testing, book K8):** scenario coverage is checked at build time (in a test project that references `Deedwork.Core.Testing`):
    DW064 (warning: a test project that sets up a test application and references an assembly with named rules has no scenarios), DW065 (warning: a
    (command, rule) pair of a covered application has neither a rejected scenario nor a waiver; the message also says when the rule's field is not
    accessible from the test project), DW066 (error: the scenario's rule is not one of the command's, the waiver's pair does not exist or the
    `exampleOn` command has no scenario rejected with that rule, `NoScenarioCoverage` without a reason or with scenarios beside it, a second runner or
    scenarios without a runner, `Forbidden()` with an `Unchecked` runner, an unreadable form). New `NoScenarioCoverageAttribute`
    (`Deedwork.Core.Testing`; a project-level waiver, only for the framework's own test projects, with its reason). The generator also writes every
    (command, rule) pair as a module attribute: new `CommandRuleAttribute` (`Deedwork.Core`, `EditorBrowsable(Never)`; not written by hand, not read at
    run time, not among the assembly attributes EF Core scans each time it creates a context). Like the tables it is written at build time only: the IDE
    has no attributes, so DW065 and "not one of the command's rules" appear only in the command-line build (and in CI). Subscriber branches are counted since book K8b.
  - **Internal (test applications, book K8):** the three unnamed rejections of `Deedwork.Core.TestApp.Rates` became named rules
    (`AskRateRule.TeamFound`, `RateFound`, `Quoted`; the rejection messages are the same); the framework's seven test projects carry
    `NoScenarioCoverage`, and `Deedwork.Core.Tests` turns DW019 and DW066 off in `.editorconfig` (it tests the unnamed rejection and the runner itself). The `deedwork-diagnostics` skill has rows for DW064-DW066, and DW019 is an error there.
  - **New (developer tools, book K7c):** verified lines in the book's access lane: only from records run with the real access policy
    (`access: Checked`), an accepted example reads "✓ Verified: {person} can run it", a forbidden one "✗ Verified: {person} cannot run it" (in the
    readable listing under "who can do it" and in the box's title; each line is a test). The access box's last line is "verified by examples: N" (the
    declaration shrinks to two lines; with more than two roles the first role and "+N"); the narrow screen's list also reads "· verified by examples: N". When the declaration and a test disagree (by the audience the
    declaration states: everyone, or everyone signed in) the page's warning box says "Conflict: the declaration says "…", but the test shows "…" can run it
    / cannot run it." and the box takes the warning colour. New `CatalogAccess.Audience` (`CatalogAccess.Everyone`, `CatalogAccess.SignedIn`; optional:
    a declaration without it is not compared). New texts: `BookVerifiedCan`, `BookVerifiedCannot`, `BookVerifiedCount`, `BookSignedOut`,
    `BookConflictCan`, `BookConflictCannot`.
  - **New (testing, book K7c):** a signed-out person in scenarios: `ScenarioBuilder.SignedOut()` (the step runs with no user and without the system
    identity); the record marks the step `"signedOut": true` (`ScenarioStep.SignedOut`; the format stays 1), the book says "Signed-out person".
  - **Changed (core, book K7c):** when a command's slice throws `TransactionConflictException` (what it read before the pipeline changed meanwhile) the
    command returns a conflict: after the record-level authorization, nothing is written, not counted as an error (before, the exception reached the
    caller).
  - **Changed (samples, book K7c):** Auth's two rules that never showed as a rejection through the single gate became plain code, same behaviour: the
    password changing meanwhile (`PasswordCheck.Changed`) is a conflict signal in the slice, an unknown or closed account's sign-in
    (`SignInRule.WrongCredentials`) returns the empty result without running the pipeline (a conflict if the account was opened during the check); the
    message is the sign-in screen's text (`AuthWebTexts.WrongCredentials`). Auth has 23 named rules, 24 pairs, all with scenarios; public requests run as a
    signed-out person, three new forbidden examples; the declaration states its audience. Enrolment's `MembershipEvents` opens the student record
    directly for a member whose role became student (the unreachable "no student record is opened" branch left the book; same behaviour).
  - **New (developer tools, book K7b):** the book shows subscribers' verified examples: in the readable listing, under the subscriber, notice by
    notice (headed by the notice's display name, `[Label]`; otherwise its type in the envelope), every branch with a "has an example / no example" mark,
    each example in three lines (Given / When / Reaction: "→ runs: …", "→ skipped: …", "→ deferred: …"; the reason filled in with its values, the sender
    not written). The subscriber's box and the narrow screen's list say "notices: {n} · examples: {m}". A waived rule shows, instead of "no example", a
    link to the rule line of the operation that has its example ("example: in Subscribe to course"; not counted as an example). A secret (`[Secret]`)
    field reads "Label: ••••" in examples. In the catalog `CatalogNotice.Contract` (the contract type's full name) and `CatalogNotice.Label` (its
    display name; in catalog.json too).
  - **Changed (testing, book K7b):** `ReceiveThen.Skips` and `Defers` also take the reason's values (`Skips("role {role}: …", ("role", "Instructor"))`) and
    compare them with the inbox row's; the record has `values`. The record file does not write a secret (`[Secret]`) field's value (`"value": null,
    "secret": true`; nor of a nested record that holds one); the scenario still compares the real value in memory. The test assembly's waivers
    (`ScenarioWaiver`) are written to the record (`waivers`: command, the rule's type and code, the command with the example; no list without
    waivers). New `ScenarioOutcome.Values`, `ScenarioField.Secret`, `ScenarioFile.Waivers`, `ScenarioWaiverRecord`. The format number stays 1: an
    older reader ignores the new fields and reads a secret field as an empty value.
  - **Changed (samples, book K7b):** Enrolment's "The list has no students" rule (`ImportStudentsRule.LinesEmpty`) is gone: only a text with U+0085
    reached it, and the required field's static check already finds an empty list invalid; a line of a character .NET trims but the browser does not
    count as blank is now a malformed line ("Line n: number;given name;family name;e-mail expected"; a list without students starts no batch).
    Enrolment has 35 named rules and 42 (operation, rule) pairs (instead of K6's 36 and 43), its record 50 scenarios. Enrolment's six membership
    notices have display names. Auth: a scenario that an organization is not opened when its manager-to-be has a closed account (the earlier
    example only had a person with no account).
  - **Fix (developer tools, book):** on Linux a box's text on the book's board left its box by 2 px (the text width estimate followed macOS's
    narrower font). The character width estimate follows Linux's wider fallback font (8.0 regular, 8.9 bold px) and a box is 228 px instead of
    208: it holds as much text as before.
  - **Internal (samples, R5):** in Enrolment a student's title is the full name (`[Title] FullName`; the page title "Student" and the full name, the table's
    link column "Full name", given and family name not shown again in the table); in the showcase an order's title is deliberately its number
    (`[Title] Number`); Auth's sign-in, register and permission forms mark required fields; the course page's occupancy bar sits inside the card's
    padding.
  - **Internal (allocation; UI rule book 11.5):** a list query's sort method (`Queryable.OrderBy`, `ThenBy` …) is built once per key type; before,
    it was looked up by name on every query, copying every method of `Queryable` (~10 KB per list query). An action button's form address is
    written into one buffer, and `Flash` is not created when there is no message. The entity page allocates ~13 KB less per request, the flow's
    choose screen ~6.6 KB and the filter submission ~13.4 KB less; the output is the same. The entity page and flow allocation budgets were
    tightened to keep the saving.
  - **Changed (breaking, name):** the framework was inspired by the DCB (Dynamic Consistency Boundary) pattern but is not the same thing; "DCB" packages on nuget.org
    owned by someone else prevented reserving the `Dcb.*` prefix. The rename comes before the first published package, so no consumer is broken; the new name applies everywhere:
    namespaces and packages `Dcb.*` → `Deedwork.*` (for example `Deedwork.Core`, `Deedwork.Messaging.RabbitMq`); types and methods `Dcb…` → `Deedwork…`
    (`AddDeedworkCore`, `DeedworkOptions`, `MapDeedworkScreens`); MSBuild properties (`DeedworkAnalyzers`, `DeedworkModelFile` …); warning codes
    `DCBnnn` → `DWnnn` (same numbers; `DWEXP001`, `DWS001`, `DWM1502`/`DWM1506`); configuration section `Dcb:` → `Deedwork:`; environment variables
    `DCB_…` → `DEEDWORK_…`; telemetry and health check names `dcb.…` → `deedwork.…`; developer tools `/_dcb/…` → `/_deedwork/…`; the HTTP
    message endpoint `/deedwork/messages`, headers `Deedwork-Seen`, `deedwork-messaging-version` …, OpenAPI extensions `x-deedwork-…`, the CloudEvents
    extension `deedworktarget`; the model file `deedwork-model.json`; the Claude Code plugin `deedwork` (skills `deedwork-*`). References to the real DCB
    pattern (README "inspired by the DCB notation", "DCB's append condition") stay. Historical records (old release notes and the project's internal records)
    stay as they are, under the old name.
  - **Schema:** the framework's tables `Dcb…` → `Deedwork…` (`DeedworkInbox`, `DeedworkOutbox`, `DeedworkDelivery`, `DeedworkInboxBasis`,
    `DeedworkInboxWait`, `DeedworkProcessedMark`, `DeedworkRecipientSet`, `DeedworkSequenceCounter`, `DeedworkBatches`, `DeedworkBatchItems`) and
    index/key names. Persisted event names `Dcb…` → `Deedwork…` (`DeedworkDeliveryRetried`, `DeedworkInboxMessageRetried` …, 8 events). Framework values
    stored in data: the follow-up work's subscriber `deedwork.follow-up` and source `/deedwork.follow-up`, the system id
    `system:deedwork-retry-on-event`, the authentication type `deedwork-system`, the claim `deedwork:channel`. An application with its own migrations needs a single
    migration (the framework's samples carry it as `RenameToDeedwork`): it renames the tables, indexes and keys (data is kept; on SQLite, EF applies a key change by
    rebuilding the table), updates the old names in the event log, the inbox tables, the delivery table and the batch table; `Down` reverts it. Generate the migration
    with `dotnet ef migrations add` (first change the `Entity("Dcb.…")` and
    `HasOne("Dcb.…")` CLR names in the old migrations' `.Designer.cs` files and the snapshot to `Deedwork.…`; otherwise EF generates drop-and-create operations) and add the same data updates.
  - **Accepted communication breaks** (because there is no released version): first stop all applications, then migrate (an old version
    cannot run with the new tables). The PostgreSQL advisory lock class "DCB0" → "DEED" (`classid` 1145258544 → 1145390404): queries that watch `pg_locks` must be
    updated. RabbitMQ: the exchange/queue names (`deedwork.messages`, `deedwork.dead…`) and headers change; drain the broker before upgrading, and
    rewrite the broker user permissions (`^deedwork\.…`) with the new names. The HTTP message endpoint, headers and CloudEvents
    extension change: upgrade the two applications together. The cache key seed changes: old keys in Redis become invalid
    (they are recomputed). Configuration files, monitoring dashboards and health check watchers must be rewritten with the new names; in the sample, the JWT issuer/audience/key
    id and the cookie names changed, and signed-in users sign in again.
  - **Changed (XML documentation):** packages carry an English XML documentation file (IntelliSense). The `ForeignKeyIndexes` output is in English
    (`NONE`, `index`, `primary key`, `key`; `Uncovered` now returns the lines that end with `: NONE`); in browser tests, if the test's name cannot be resolved, the trace is named `unknown-test`.
    Screen components (`Deedwork.Core.Web.Components`: `Shell`, `ListPage`, `Pager` …) and their parameters are documented too. They had been
    left without documentation: the Razor compiler silences the missing-documentation warning in the code it generates, so the build did not show them.
  - **Changed (language of messages):** the framework's messages are in English; the Turkish is kept as a localization.
    Runtime messages (startup errors, exception messages) use a single language per process: with no setting, English in every environment (the language of the machine and of the request
    does not change it); for Turkish use `Deedwork:MessageLanguage=tr` or `DEEDWORK_MESSAGE_LANGUAGE=tr` (if both are given, the setting wins);
    any other value stops startup with `CoreStartupException`. New public type `Deedwork.Core.DeedworkMessages` (`Culture`, `SetLanguage`).
    Analyzer diagnostics follow the UI language of the compiler or the IDE (Turkish with `DOTNET_CLI_UI_LANGUAGE=tr`). Log templates, metric
    descriptions, the messages of the model tool and the comments of generated code are English only. Screen texts did not change. Code that looks at a message
    (a log or a test that compares text) must be updated to the English text, or choose Turkish through the setting.
  - **Changed (breaking, authorization):** a process that sets up the batch package (`AddDeedworkBatch`) does not start outside development if no authorization policy is registered
    (the default `AllowAll`) (`CoreStartupException`): items started on behalf of a person would
    run without an authorization check. A setup without a host has no environment, so the check does not run there. `RunInBackground = false` does not change this (items can still be run with `IBatchStore.RunDue`). **Migration:** register your own
    `IAccessPolicy`, or, if the process is deliberately open to everyone, set `Deedwork:AllowAnonymousEverything=true` in the configuration (the same setting as for the web application).
    A process that does not set up the batch package and only handles messages with the system identity keeps starting without a policy; a worker that uses the module that sets up the package (for example
    `AddEnrolment` in the sample) also falls under this rule.
  - **Changed (breaking, build):** new rule **DW061** (error): requesting a handler (`ICommandHandler<>`, `ICommandHandler<,>`,
    `IQueryHandler<,>`, `IListQueryHandler<,>`, `INoticeHandler<>` or a class that implements them) or `CommandPipeline<>` from outside the single gate that every request goes through (`IApp`) (constructor parameter,
    `[Inject]` / `@inject`, service provider) or running it (`Handle`, `Execute`; a call or a method group) does not build: authorization,
    static checks and the cache would be skipped. **Migration:** run the request through `IApp`. Allowed: a wrapper that wraps the same request (it implements all the
    handler interfaces of the requested type), and a command or notice handler's own pipeline. Test projects (`IsTestProject`) and the framework's projects are exempt; for any other
    case use `#pragma warning disable DW061` with a justification. The cost is only at build time.
  - **New (help links):** every `DW` diagnostic carries the link `https://deedwork.github.io/rules/<CODE>` (the IDE and the build
    log show it); the `[Experimental]` markers (`DWEXP001`, `DWEXP002`) give the same address through `UrlFormat`. The pages go live when the public site is published.
  - **Packages (signing):** assemblies are unsigned (no strong name). Sibling packages access internal members (`InternalsVisibleTo`); any assembly
    that carries the allowed name gets this access. This is a deliberate trade-off (see "Packages" in the README).
  - **New (public site and plugin):** the Claude Code plugin is installed from the public repository (`claude plugin marketplace add deedwork/deedwork.github.io`,
    `claude plugin install deedwork@deedwork`); the skills' links point to the site's pages. Security reports go through GitHub's private reporting (`SECURITY.md`). The repository and the site go public at the first release.
    The documentation is in two languages: the English on the site, the Turkish in the repository.
  - **New (NuGet packages):** the framework comes as 22 packages on nuget.org for the first time (`Deedwork.*`; the list is in "Packages" in the README).
    Sibling packages depend on each other with an exact version (`[0.99.0]`): use them all at the same version. The analyzers, code generators and build setup
    come with the `Deedwork.Core` package and attach to every project that reaches it directly or through another package or project; nothing is written in the project.
    `<DeedworkAnalyzers>false</DeedworkAnalyzers>` turns off the analyzers and generators; an application built that way stops at startup with `CoreStartupException`
    (the build-time checks did not run). The model file (`<DeedworkModelFile>true</DeedworkModelFile>`) is written by the model tool that the package carries.
    `Deedwork.Core.Web` carries Basecoat and the list of the classes its components use; before the build they are copied to the `obj/deedwork/styles/` folder
    (the `DeedworkStyles` target); the application runs Tailwind itself (Getting started, section 1). Debug information is embedded in the DLL; source code is not
    embedded, and there is no separate symbol package. Every package carries `README.md`, `LICENSE` and `NOTICE`; the ones that contain third-party code also carry their own
    `THIRD-PARTY-NOTICES.md` (`Deedwork.Core.Web`: htmx, Basecoat; `Deedwork.Core.Web.DevTools`: elkjs). The Turkish messages are in the `tr` satellite assemblies.
  - **Changed (versioning policy):** the public surface is recorded from 0.99; in 0.x a breaking change can be made by marking it "breaking" in the release note; the rule
    "a minor release only adds" binds from 1.0 (README, "Versioning policy").
  - **New (cache rule):** **DW060** (error): a negative constant (constant expressions included) given to `[Cached(Ttl = …)]` does not build; it used to fall back
    silently to the default lifetime (`DeedworkCachingOptions.Ttl`, 30 s by default). 0 selects the default lifetime.
  - **New (retention of message records):** in production (`IHostEnvironment.IsProduction()`), if no retention period is set for delivery or inbox records, a
    warning is written once at startup: `7108` (`DeedworkDeliveryOptions.Retention`), `7206` (`DeedworkInboxOptions.Retention`). The default did not
    change (without a period, records are not deleted). The inbox period should be longer than the sender's retry window.
  - **Changed (experimental parts):** delivery with a mapping to a module in the same application (`AddDeedworkLocalRecipient`) is stable. Every part the
    documentation calls experimental carries `[Experimental]`: remote messaging `DWEXP001`, user flows `DWEXP002`.
  - **New (public type):** `Deedwork.Core.TextIndexAttribute`: the index from which the text generator reads the text keys and languages of referenced assemblies
    (generated code writes it; not for direct use).
  - **Fixed (analyzers in the IDE):** when an application references a module from another project (e.g. a rule or handler in another project, a cache
    context or personalizer in another project), IDEs such as Rider also give that project's source, while the build sees only its DLL. The analyzers and
    generators (DW025, DW013, read inference, the text generator) now look only at their own compilation's source: they do not throw in the IDE
    (`ArgumentException`) and give the same result as the build.
  - **Changed (breaking, how the screens look):** the style entry line changed: the application's Tailwind entry writes
    `@import "../obj/deedwork/styles/deedwork.css";` instead of `@import "../obj/deedwork/styles/basecoat-1.0.2/basecoat-vega.css";` (the framework's style
    layer; it imports Basecoat itself). The old line still builds but does not get the framework's layer: the rules below do not apply and the menu is invisible on a wide screen (the menu's container is a closed `popover`; the rule that shows it in place is in `deedwork.css`). **Migration:** change the entry line. The screens'
    visual standard (the screen standard page, section 9.4): the focus ring has the brand colour (`--primary`) and is opaque (Basecoat's
    ring at 50% opacity stayed at 1.5:1 against the background); phone layout: a page does not overflow sideways down to 320 px, and on a narrow screen
    the menu is in a panel opened by the "Menu" button (HTML `popover`; `app.js` closes it when htmx changes the page and when the screen becomes wide);
    in an invalid field only the message and the control's border are red, the label and the option names stay ink; on a touch or narrow screen
    controls, menu and language links are at least 44 px high (36 px stays on the desktop); no text smaller than 13 px (badge, the menu's section heading);
    with reduced motion there are no transitions or animations; the first element of a full page is a "Skip to content" link (new text
    `WebTexts.SkipToContent`); the dialog's title is larger; content you read (list total, the option's description, the empty list message) is ink,
    not grey. New component `ResponsiveMenu` (the menu's container and button; a custom layout `AppShell` gets the phone layout only if it uses it, once
    per page). New parameter `Table.Label` (the name of the table's scroll region; the region also scrolls with the keyboard).
    Default classes: `MainArea` `flex-1 min-w-0 p-4 md:p-6 max-w-5xl` (`min-w-0`: a wide table scrolls its own box, not the page) and
    `tabindex="-1"`; `Navigation` gives its width and border only on a wide screen (`md:w-56 md:shrink-0 md:border-r p-4 flex flex-col gap-1`).
    Markers: list total `data-total`, the option's description `data-option-detail`, empty list `data-empty`.
  - **Fixed (list field on the record page):** a list field (`FieldKind.Tags`, e.g. a role's permissions) showed the type's name
    (``System.Collections.Generic.List`1[System.String]``) on the record page; it is now one badge per item, as in the table, and the empty text for an empty
    list. `Display.Text` joins the items of a list (a non-text `IEnumerable`) with `", "` (the last safeguard for other drawings).
  - **New (a request's display name):** `IRequestNames.Label(name, language)`: the display name of a registered request in the given language (to show a
    request name that comes from data, such as a role's permission, to a person); the name itself when it is not registered. The name-to-text map is
    built once on the first call (those who do not use it do not pay; no reflection per call). A class that implements `IRequestNames` itself must add this member.
  - **Changed (names in the catalog):** in the developer tools' catalog the name of a command or query follows the screen model's order: `[Page]`, `[Label]`,
    `[Task]`, a single `[Action]`, otherwise the type's name (previously only `[Label]`, otherwise the type's name). The same rule as `IRequestNames.Label`, in one place.

Versions before 0.99 were unpublished pre-releases; their notes are not translated.
