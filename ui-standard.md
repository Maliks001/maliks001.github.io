# Screens generated from commands and queries: the standard

Status: **approved and implemented: phase 1 (Core), phase 2 (web: Deedwork.Core.Web + the sample web application), phase 3 (real browser tests).** The framework version is the topmost entry of the changelog (section 12 links to it). The course/student examples come from the sample application; the framework does not depend on them.

## 1. Purpose and how it works

To add a new piece of work, writing the command and its handler should be enough; the screen comes by itself.
There should be no need to write the screen by hand.

```
C# command/query records ──(naming rules + attributes)──► screen model (on the server, in memory)
                                                              │
                                     generic Razor components turn the model into HTML
                                                              │  htmx: hx-get / hx-post
                                                              ▼
                                   the browser only receives HTML; it knows no screen logic
                                                              │
                                                              ▼
                                       IApp.Execute / IApp.Query (today's single gate)
```

- **The single source is the C# code.** The screen model is built from the code at every startup and kept in memory. No recipe or JSON goes to the browser, only HTML.
- **The server makes every decision:** which button appears, which field is shown, which list becomes a tab. The browser only asks for fragments with htmx and places the returned HTML.
- **Each request produces only that screen's HTML.** The whole application is not loaded at once.
- **A slice owns its screen.** When the generic rendering is not enough, a `.razor` file is placed in the slice's folder and replaces the generic component (section 9).
- **The rule has the last word.** Hiding a button and checking a field in the browser are conveniences. The rule and the static checks run again on the server on every request.

## 2. Concepts

| Concept | What it is | Example | Do not call it |
|---|---|---|---|
| **Entity page** | The detail of an entity, its tabs and its action buttons | The Course c1 page | "detail page": the detail is only the card of the page (the detail query); the page also carries the actions and the tabs |
| **Main list** | All records of an entity; clicking a row opens the entity page | Courses | "table": a table is a component; tabs and pickers also show a table/list |
| **Tab** | On an entity page, a list that belongs to that entity | Course c1 → Students | "subpage": the selected tab is in the page's address (`?tab=`), it loads inside the page |
| **Action** | A button on an entity page; runs the command for that entity | Archive | "command": the command is what the action runs; the same command can be both an action and a task (Enroll in course: an action on the student page, a task in the menu) |
| **Creation** | The "new" button on the main list; opens a new record | Define course | "action": creation is on the main list, not on the entity page, and the system generates the id |
| **Task** | A process that starts from the menu and fills a single command step by step: pickers for the id fields, a form for the remaining fields, a confirmation at the end | Enroll in course | "wizard", "form": a task has several steps and each step is a separate request; the steps are derived from the command's fields, not written by hand |
| **User flow** | A process that starts from the menu, consists of several screens and commands, and branches on the result; its screens and transitions are written in C# (section 6.1) | Shopping: product, cart, address, shipping, payment, confirmation | "task": a task is a single command; a flow carries several commands and branches (out of stock, bank declined) |
| **Picker** | A selection box from a list for an id field | Select student | "dropdown": the picker is searchable and scrollable, it is not a native `<select>` |

## 3. Naming rules

These rules work without writing attributes. All of them rest on one basic rule.

**Basic rule.** Primary keys are strongly typed: `public readonly partial record struct CourseId(Guid Value) : IId<CourseId, Guid>;`. A field of this type is the id of that entity; the **type** of the field is checked, not its name. The entity key comes from the type name: `CourseId` → `course`, `StudentId` → `student`. Event tags use the same rule (`EventTags`).
An entity counts as an entity only if a `[Page]` defines it (section 4).

**The system always generates ids** (section 4.3). The user cannot assign or change an id; readable and user-defined values (course code, student number) are separate business fields.

| Code | On the screen |
|---|---|
| A single-record query with `[Page]`, `GetCourse(CourseId CourseId)` | the page of the `course` entity; this query fills the detail card |
| A list query with a parameter of type `CourseId` and other parameters optional | a tab on the course page; the id comes from the page |
| A command with a field of type `CourseId` (without `[Creates]`) | an action button on the course page; the id comes from the page |
| A `[SystemOnly]` command (run only by the system, e.g. one that handles a payment system's "completed" notification) | **not on the screen**: no button, no form, no submit address (404); the "no place on the screen" warning is not given. The single gate rejects a user call (403). Combined with `[Action]`, `[Creates]` or `[Task]` it is a build error (DW026) |
| An id field of another entity (`StudentId`) in a command | a picker for that field; the options come from that entity's main list |
| An id field in a row or in the detail | **not shown**. The record's title is the field marked `[Title]`; without one, the first readable field (the course code). The row's title column is a link to that row's entity page; the page title is the detail's title field ("Course c1", with `[Title]` the student's full name) |
| Address | `/{entity}/{id}`: `/course/0192f3a1-…`. A malformed id returns 404 |
| A parameter named `Search` in a list query | the search box of the list and of the picker |
| Other parameters | the filter bar |

**Field types.**

| C# | Form field (HTML) | Display |
|---|---|---|
| `string` | `<input type="text" required>` | text |
| `string?` or a parameter with a default value | `<input type="text">` (optional) | text |
| `int`, `long` | `<input type="number" step="1">` | number |
| `decimal`, `double` | `<input type="number" step="any">` | number |
| `bool` | `<input type="checkbox">` | yes / no |
| `DateTime` | `<input type="datetime-local" step="1">` | date-time |
| enum | `<select>` | the label of the member |
| id type (`IId`) | a picker or a hidden field that comes from the page; a creation command does not have the id of the entity it creates | not shown; the readable column becomes a link |
| `IEnumerable<string>` (e.g. `IReadOnlyList<string>`) | — | tag badges |

**Display.**
- Table columns and detail card fields come in the order of the fields in the row or result record. The title field chosen with `[Title]` is not
  repeated on the detail card (it is in the page title); without `[Title]` the card is unchanged.
- **Order:**
  - In tabs, first come the lists that belong only to that entity (those whose key is required), then the general lists (those whose key is optional, such as `EventHistory`); each group is sorted by label, in the sort order of the page's language.
  - Actions, creation buttons, the entities in the menu and tasks are sorted by label, in the sort order of the page's language (in Turkish, by Turkish rules).
- If the detail query returns `null`, a "not found" page is shown with `404`.

**Paging.** The context decides the paging type; no attribute is needed:
- Main list and tabs: numbered pages (`Page`). Numbered pages meet the UI rule book's requirement that a list shows a limited number of rows at
  first and offers a way deeper (the book's "Show all" example is for summary cards).
- Pickers: infinite scroll (`After`)

## 4. Attributes

They are used for information the naming rules do not cover. All of them are in `Deedwork.Core`. All are optional except `[Page]`, which every entity needs.
Attributes are written directly on the record parameter; the `property:` prefix is not needed.
When `[Page(List = …)]` and `[Pick(…)]` refer to the type of another slice, they are written with the full name: `typeof(ListCourses.ListCourses)`.
The short name does not compile, because the slice folder (namespace) and the record have the same name.
The screen model reads them from the constructor parameters.

| Attribute | Where | What it does |
|---|---|---|
| `[Page("Course", "Courses", List = typeof(ListCourses))]` | single-record query | Defines the entity. The entity comes from the type of the query's single id (`IId`) parameter; the type name must be `<Entity>Id`. `List` sets the main list. The plural name appears in the menu. `RefreshWhile = "…"`: while the condition holds, the detail of the page refreshes itself (section 4.1) |
| `[Label("Capacity")]` | record, parameter, field, enum member | The name in the default language (its translation is in `texts.{language}.json`). If not given, it is derived from the name: `NewCapacity` → "New capacity". The name of a command comes from the `[Label]`, the `[Task]` or (if there is only one) the `[Action]` label, in that order |
| `[Action("Archive", On = "course", When = "…", Confirm = "…")]` | command | The action name, its visibility condition and its confirmation text (`Confirm`: written inside the dialog or the button's popover, above the buttons; the browser's confirmation window is not opened). If a command appears on two pages, it is written separately for each page (it can be used more than once). If it is not written, the action is still shown and its name comes from the command label |
| `[View("Pending samples", "Status=Requested", For = typeof(TakeSample))]` | main list | View: an entry with a ready filter that appears under the main list in the menu under its own name (section 4.4). More than one can be written |
| `[Creates("course")]` | command | The creation button: appears on the main list, not on the entity page. The command does **not take** the id of its own entity and **returns** the new id (`ICommand<CourseId>`); both are checked at build time (not taking the id is DW026, returning the new id is DW029). After success, the page of the new record opens |
| `[Task("Enroll in course")]` | command | Appears in the menu as a task (section 6) |
| `[Pick(typeof(AvailableCourses))]` | id parameter | Makes the picker draw from this list instead of the default main list |
| `[SearchFirst("Search for the person by e-mail.")]` | list query (with a `Search` parameter) | The list fills when searched: in a picker, while nothing has been typed in search and there are no results, a hint is shown instead of "no records". The list's handler decides who sees what (e.g. an organization administrator finds a person only by the full e-mail address) |
| `[Title]` | a parameter of a detail result or a list row | The record's title: the page title, the table's link column, the picker's option and the record's name in a task's confirmation step (for example a student's full name instead of the number). Without it, the first readable field. At most one per record; not on an id, `[Hidden]`, `[Secret]` or list field (DW068). The title is not repeated on the detail card. Written on the row too, because the picker and the table read the row |
| `[Secret]` | text parameter | Hidden field (password): a password box, the value is never written back in any response |
| `[Multiline]` | text parameter | Multi-line text: a text area (`textarea`) instead of a single-line box |
| `[Radio]` | enum parameter | The options appear as radio buttons instead of a dropdown; in an optional field the first button is the empty value ("All", same as in the dropdown) |
| `[Trim]`, `[Digits]` | text parameter of a command or notice | Corrects the value before validation (section 4.2, "Correction") |
| `[Min]`, `[Max]`, `[MinLength]`, `[MaxLength]`, `[Pattern]`, `[Email]` | parameter | Single-field static checks (section 4.2) |
| `[Check("…", "message")]` | command | A static check that compares several fields together (section 4.2) |
| `[Prefill(typeof(GetCourse))]` | command | The edit form opens with the record's current values (see "The edit form opens with current values" below): the source is a detail query with a single id parameter |
| `[Prefill(nameof(CourseDetails.Capacity))]` | command parameter | The field is filled from a field with a different name in the source's result (the names need not match) |
| `[DisplayOnly]` | result field | Shown, but not subject to change: does not fill the command field of the same name |
| `[Hidden]` | field, list query, enum member, command | Not shown on the screen (for example `CourseStatus.NonExistent`). On a command: it has its own screen or endpoint (e.g. login), not in the generated screen |

**A field that points to another record is selected, not typed.** If a field points to another record (organization, person, course…), its type is the id of that record
(`OrganizationId`, `UserId`), not text. If the id has a page (`[Page]`), a picker is rendered in the form automatically; if not, it is a startup error (the user
does not type an id). Readable values such as e-mail, number or code are not the field itself; they are the search and display name in the picker, and the confirmation step also shows the readable
title of the record. The options are narrowed with `[Pick]`; who can see what is the job of the list's handler (`[SearchFirst]` is only a hint). The picker
is a convenience, the decision is in the rule: if the selected record was closed in the meantime, the rule rejects. A command that takes an id of an entity is also an action
on that entity's page (in the sample, "Add member" and "Open organization" on the person's page).

### 4.1 Visibility condition (`When`)

**Syntax.** `Field op Value` expressions (field, operator, value) are joined with `&&`.
- Available operators: `==`, `!=`, `<`, `<=`, `>`, `>=`
- The value can be an enum member name, a number or `true`/`false`.
- For `bool` and enum fields only `==` and `!=` are used; the others are a build error.
- The fields come from the detail result of that page (`CourseDetails` on the course page).
- Example: `When = "Status == Existent && IsFull == false"`

**Evaluation.**
- The condition is parsed at build time (DW029; at startup if the entity's detail is in another assembly). If a field or enum member does not exist, the code does not compile or the application does not start (section 8).
- The **server** evaluates the condition while rendering the page. If the condition is false, the button is not put into the HTML at all.
- An empty (`null`) field is not equal to any value: comparisons such as `==`, `<`, `>` are false, `!=` is true.

**Direction of the guarantee.** If the condition is false, the rule certainly rejects this command. The reverse is not guaranteed: even if the condition is true, the rule may look at the values in the form and reject.
So hiding a button never hides work that could be done.
The framework's contract test checks this: `Deedwork.Core.Testing` → `HiddenActionContract<TDb>`. The rule is in the framework; the application only sets up records in which the conditions are both true and false (in the sample application, `HiddenActionsTests`). The contract also runs in the framework's test application. In the prepared states, every action whose condition is false is actually run, and it is verified that the rule rejects it. It is also checked that every action with a condition is false in at least one state, so the test cannot pass empty.
By default the screen model is built only from the application's assembly (`Features`). If the application's command creates an entity in another assembly
(e.g. import `[Creates("batch")]`: the entity is in the screens of `Deedwork.Batch`), the test class overrides `Screens` (protected, virtual) and returns
all the assemblies the application gave to `AddDeedworkScreens`. The conditional actions of those assemblies also enter the contract (in the sample, the batch job's "Cancel"):
their records are set up by `Seed`, and the services they need are added by `Configure` (`HiddenActionsTests`).
This test does **not catch a condition that is stricter than necessary**. For example, `RemainingCourseSlots > 5` hides work that could be done, and the test does not notice. This is a consequence of the guarantee being deliberately one-way.

**Self-refreshing page (`RefreshWhile`).** Written on `[Page]`, with the same condition language: while the condition holds, the detail card and the action
bar of the entity page refresh themselves. It is for a record that waits for the answer of an external system: the command writes "waiting" to the record, the answer arrives as a message, and the screen shows the result
by itself (see [Messaging between modules (Deedwork.Messaging)](/messaging), "External operations that need an immediate answer").

```csharp
[Page("Lab order", "Lab orders", List = typeof(ListTestOrders), RefreshWhile = "Status == Waiting")]
public record GetTestOrder(TestOrderId TestOrderId) : IQuery<TestOrderDetails?>;
```

- The condition looks at the query's own result and is parsed at build time (DW026).
- Refresh: at the `DeedworkScreenOptions.RefreshEvery` (2 s) interval, the `GET /{entity}/{id}/live` fragment is requested and put in place of the card. When the
  condition no longer holds, the incoming fragment stops the refresh; it also stops `DeedworkScreenOptions.RefreshFor` (30 s) after the page opened and a "still waiting"
  note appears (the user refreshes the page by hand). No request is sent while a form (dialog) is open: what was typed is not lost. Tabs are not refreshed.
- Authorization and visibility are the same: the fragment reads the detail through the single gate and renders the actions with the filter on the page (condition, name and record-level authorization).
- It is display only: there is no counterpart in the API (the client polls itself). A page without the marker pays nothing: no extra attribute, no extra component, no extra address
  (`EntityPageAllocationTests`).
- The custom page (`{Entity}Page`, `AppEntityPage`) of an entity with RefreshWhile defines the `Refresh` parameter and renders the detail with `<LiveDetail … Refresh="Refresh" />`; if it does not define the parameter, the application does not start.
- Limits: it is polling, not server push. The filter is evaluated in the browser as a script:
  in an application that sets a content security policy that forbids `unsafe-eval`, the refresh does not work. If the answer never arrives, the record stays at "waiting";
  the timeout is set up with a timed follow-up work (`FollowUp(work, at: …)`, where work is the follow-up command; [Messaging between modules (Deedwork.Messaging)](/messaging), "External operations that need an immediate answer", step 5):
  when the record becomes "no response", the condition no longer holds and the page shows the result by itself.

### 4.4 Views (several lists of the same record in the menu)

A record has a single main list; but users often work with a particular slice of it: the nurse sees "Pending samples", the physician sees "Awaiting
approval"; both are the list of lab orders. A view is an entry of the main list in the menu, standing under its own name with a ready filter:

```csharp
[Label("Lab orders")]
[View("Pending samples", "Status=Requested", For = typeof(TakeSample))]
[View("Awaiting approval",   "Status=Resulted",  For = typeof(Approve))]
public record ListTestOrders(TestOrderStatus? Status = null, bool Mine = false) : IListQuery<TestOrderRow>;
```

- **Filter:** `Name=Value` (name=value), joined with `&` if there are several. The name is the C# name of the parameter; the value is read as in the address (enum member name, number, date `yyyy-MM-ddTHH:mm`,
  text; for bool only `true`: `false` is the same as empty). The framework builds the address (`/testorder?status=Requested`).
- **Menu and home page:** views are under the entity's entry (a separate card on the home page), in the order of the language. If `For` is given, it is visible only
  to someone who can perform that operation. Hiding is a display convenience: anyone authorized for the list query who opens the address sees the list; the list query decides who can see the record
  (narrowing by person or unit is the query's job).
- **Title:** when the list's filter exactly matches that of a view (the view's values are the same, the other filters are empty; another spelling of the same value also
  matches), the title shows the name of the view. Paging, the filter form and the return to the list after an operation carry the filter, so the view is kept.
  If the user changes the filter, the list returns to its own name: a view is a shortcut, not a limit.
- **A custom list page** (`AppListPage`, `{Entity}ListPage`) gets the same title with `ListViews.Matching(Entity, Raw)` (no new parameter).
- **Checked at build time:** DW057 (the filter's names and values, only true for a bool, no two views with the same name, `For` must be a command that has a place on the screen), DW058 (a view only on a main list whose
  `[Page]` is in the same assembly).
- Do not mix up the names: the custom screen suffix `{List}View` (the component that replaces the table) is something else.

**Separate list (`[MenuList]`).** For a case a view cannot express (e.g. "Orders assigned to me": it cannot be expressed with the main list's filters), a list
with its own query:

```csharp
[Label("Full teams")]
[MenuList(For = typeof(ChangeTeamCapacity))]
public record FullTeams(string? Search = null) : IListQuery<TeamRow>;
```

- Its address is `/lists/{List}`; it is in the menu under the entry of the record of its rows, and on the home page it has its own card. If the user is not authorized for the main list, only the separate list
  is visible, with its own authorization. The rows link to the record's page; after an operation you can return to this list.
- Rules (DW057, DW058): all parameters are optional (it opens from the menu without a filter); no parameter of an id type (the list would become a tab
  of a record); the `[Page]` of the row's first entity id is in the same assembly; a visible column in the row other than the id; it cannot be a main list or `[Hidden]`;
  `For` is as in a view.
- Narrowing by person or unit is the job of this query: keep it the same as the main list's (otherwise the list shows a record that cannot be processed or hides
  a record that can be processed).
- Custom page: `{List}MenuListPage`, `AppMenuListPage` (parameters `Ctx`, `MenuList`, `Rows`, `Raw`, `Errors`, `Flash`).

### 4.2 Static checks

**Definition.** A static check is a check that can be done with the incoming data alone, without looking at the database or an external system.

**Difference from business rules.**

| Static check (attribute) | Business rule (`Rule.Decide`) |
|---|---|
| Capacity at least 1 | Is the course active |
| E-mail format | Is the student already enrolled |
| End date is after the start date | Is the course full |

If a check looks at the current state, it is a business rule; if it does not, it is a static check.
Static checks are **not written** in the business rule, otherwise the same check would stand in two places.
For example, the "Capacity must be at least 1" check in `DefineCourseRule` moves to `[Min(1)]`.

**Where it runs.** Each static check is written once as an attribute, then it runs in two places:

| | Single-field checks | Multi-field checks (`[Check]`) |
|---|---|---|
| **In the browser** | HTML5's own check attributes are generated from the attribute; the browser checks locally | The rule is written structurally into the form (`data-checks`); a small generic script evaluates it as fields change. There is no trip to the server |
| **On the server** | At the single gate, before the handler, in C# | The same way, with the C# evaluator |

The server reruns all the checks on every submission, without looking at whether the browser checked.
If there is a violation, the handler is not called at all and the form is rendered again with its errors (`400`, section 5).
In normal use this does not happen, because the browser performs the same checks before submitting the form. If `400` is seen, either the browser check was bypassed or there is a mismatch between the two sides.

**Single-field checks.**

| Attribute | Type | HTML | C# check on the server | Default message |
|---|---|---|---|---|
| (from the type) required | all except `bool` | `required`; for text also `pattern="\s*\S(?:\s\|\S)*"` | text: not empty and at least one character other than whitespace. Number, date, enum: a missing or unparseable value is caught while binding the form (web layer), because in a typed command an `int` field is also 0 when it is missing | "Required" |
| `[Min(n)]` / `[Max(n)]` | number | `min` / `max` | lower or upper bound, n inclusive | "Must be at least n" / "Must be at most n" |
| `[MinLength(n)]` / `[MaxLength(n)]` | text | `minlength` / `maxlength` | number of characters (UTF-16 units, as in HTML) | "Must be at least n characters" / "Must be at most n characters" |
| `[Pattern("[a-z][0-9]+")]` | text | `pattern` | the same expression, applied to the whole value | "Invalid format" |
| `[Email]` | text | `pattern` with a fixed e-mail expression (not `type="email"`) | the same expression | "Must be a valid e-mail address" |

**Correction (`[Trim]`, `[Digits]`).** It is not a check and produces no error: it corrects the value before the checks.

| Attribute | What it does | Example |
|---|---|---|
| `[Trim]` | Removes leading and trailing whitespace (the JavaScript `trim()` set; if only whitespace, an empty text remains, and in a required field "Required") | `"  Alice "` → `"Alice"` |
| `[Digits]` | Removes every character other than 0-9 (ASCII digits only) | `"0532 123-45-67"` → `"05321234567"` |

- **On the server:** at the single gate, before everything else (the authorization policy can look at the request value: the policy, the static checks and the handler all
  see the same, corrected value). For a command, a command that returns a value, and a notice; the same on every interface (screen, API, messaging). If there is nothing to correct, the same instance remains,
  there is no allocation; a command with no field to correct pays nothing (the memory budget did not change in `HotPathAllocationTests`). In error display,
  the submitted value is the corrected one (the one the check looked at).
- **In the browser:** `checks.js` applies the same rule when a field is left, on submit with Enter (before the browser's own validation) and on submit
  (`data-normalize`); it is not applied while typing (so the cursor does not jump). That both sides give the same result is tested with Jint on random texts.
- **In an intermediate step:** the screen's own validation also corrects first (the same decision as the single gate); the raw input is shown in the form.
- **Use:** only on a text field, only on a command and a notice (the single gate does not correct a query, so the attribute on a query is a build error, DW021: otherwise the developer would assume it runs).
- **Pattern of a text area (`[Multiline]`):** `textarea` has no `pattern` attribute; the pattern (including the "must not consist only of whitespace" pattern of a required field)
  is written with `data-pattern`, and `checks.js` checks it with the same message.

Details that must be followed:
- **The expression applies to the whole value.** The HTML `pattern` expression is always applied to the whole value; `^`/`$` are not written at the start and end. The C# side also applies the expression to the whole value in the same way.
- **It must work the same in two engines.** The expressions run with JavaScript in the browser and with the .NET engine on the server. So they are limited to a subset that works the same in both; this is checked at build time (DW021, section 8).
- **`type="email"` is not used for e-mail.** The browser's own definition of an e-mail is not the same as our C# check. A fixed expression gives the same result on both sides.
- **`required` is not enough for required text.** A text made only of whitespace passes the `required` check. The `pattern="\s*\S(?:\s|\S)*"` (at least one character other than whitespace) catches it. The expression is written to stay within our own subset; `\S` inside a class such as `[\s\S]` is not in the subset.
- **An optional field left empty.** Its other checks do not run; the browser behaves the same way. The server takes an empty text as "no value": `null`, or the parameter's default value if it has one.
- **A `bool` is never required.** An unchecked checkbox is not sent in the form at all and means `false`. HTML `required` would require the box to be checked.
- **The application's messages, in the page's language.** The browser shows messages in its own language; we do not want that. The messages are written to the field's `data-msg-*` attributes in the page's language (`data-msg-min="Capacity must be at least 1"`; on a page in another language, its translation). A small script in `Deedwork.Core.Web` catches the error through HTML5's constraint interface (the Constraint Validation API) and writes this message into Basecoat's error line (`<p role="alert">`). The messages the server returns are the same texts (in the request's language). The script contains no text: if the server wrote no message, the browser's own message is shown. If the browser cannot parse the value (badInput) or the step does not match (stepMismatch; e.g. sub-second in a date, a fraction in an integer), the message comes from the field's `data-msg-type` attribute; this text is the binding message on the server itself (the constants in the framework's form reader): the server is the single source.

Verification with examples:
- Examples for every kind of check (required text, boundary values, e-mail, every `[Pattern]`) run in a C# test.
- **In a real browser** (the framework's browser tests, `ClientChecksTests`, with the installed Chrome): for every expression and for special whitespace (`\u00A0`, `\uFEFF`, `\u3000`, `\u200B`), `\x85`, emoji and Turkish letters, the decision of the HTML `pattern` check is compared with `JsPattern` on the server. The combined "required + own expression" attribute that the page produces is also tested with an expression that allows whitespace.
- **Two boundary cases that cannot be proved in the browser:**
  - **Values containing a line break:** The browser strips the line break from a text box. So such a value never comes from the browser; only in a hand-made request does the server's own decision apply.
  - **Lone surrogate characters:** Playwright's transport layer corrupts them. This case is proved only with .NET tests.

**Multi-field checks.**
The syntax is the same as `When`, the only difference being that the right-hand side can also be a field:

```csharp
[Check("EndDate > StartDate", "End date must be after the start date")]
[Check("MaxStudents >= MinStudents", "The maximum cannot be less than the minimum")]
public record PlanTerm(DateTime StartDate, DateTime EndDate, int MinStudents, int MaxStudents) : ICommand;
```

The error is bound to the first field in the expression (`EndDate` above).

**The copy in the browser.** The server writes the rule structurally into the form:

```html
<form hx-post="/commands/PlanTerm"
      data-checks='[{"field":"endDate","msg":"End date must be after the start date",
                     "parts":[{"field":"endDate","kind":"datetime","op":">","other":"startDate","value":null}]}]'>
```

The `checks.js` script in `Deedwork.Core.Web` does the following:
- It evaluates the rules as fields change. It reports a violation with HTML5's own mechanism (`setCustomValidity`).
- So the form is not submitted, as with single-field errors, and the message appears in the same place (`<p role="alert">`).

**The two evaluators carrying the same meaning.** `[Check]` is a closed and small language: 6 comparison operators and `&&`. The comparison rules are the same on both sides:
- **Numbers** are compared as numbers.
- **Dates** are compared as date values on the server. In the browser they are compared as text in the `datetime-local` format (`2026-10-17T13:00`). A value without seconds is completed to the format with seconds (`13:00:00`). In this format alphabetical order is the same as chronological order; JavaScript's date parsing differences are avoided.
- **Texts** are compared by character code order (`StringComparison.Ordinal` in C#).
- **If one of the two fields is empty,** that comparison is skipped (the other comparisons joined with `&&` still apply). Emptiness is the job of that field's required check.

**Proof of equality.**
- The shared cases file (record type, values in the form, expected failing fields) runs twice in a single C# test (`ClientChecksParityTests`). The rule JSON that goes to the browser (`ClientChecks.Json`) is used as is: once with the C# evaluator, and once with **the same `checks.js` file** under Jint. Jint is a JavaScript interpreter that runs inside .NET; Node is not needed.
- If the two evaluators decide differently on a case, the test fails.
- In addition to the cases file, the same test generates random form values for every command type (CsCheck; when a failure is found it shrinks to the smallest input that still fails): integers above 2^53, `-0`, long decimals, JavaScript whitespace and `\x85`, emoji, lone surrogates. Every counterexample found is added to `check-cases.json`. Jint verifies only the decision logic of checks.js; for regular expressions the independent measure is the real Chrome test.
- The single-field message of checks.js (`messageFor`) also runs in Jint: the message for a format/step violation given with the attributes the page renders is compared with the error the server gives for text it cannot bind to the same field. That the violation actually occurs in the browser is verified in the Chrome test (`ClientChecksTests.StepMismatchMessages`).
- Numbers are compared as double on both sides; a `decimal` field is converted to the nearest double as in the browser (so 2^53 and 2^53+1 are considered equal).

### 4.3 Ids

**Type.** Every primary key is a strongly typed id and is written in one line:

```csharp
public readonly partial record struct CourseId(Guid Value) : IId<CourseId, Guid>;
```

`From`, `ToString` (`Ids.Format`) and, if the value can be ordered, `IComparable<CourseId>` + `CompareTo` + `< > <= >=` (for text: `string.CompareOrdinal`)
are generated at build time (`Deedwork.Core.Analyzers`). A member that the type already has is not generated; if `partial` is not written, none of them is generated and the members are written by hand.
For details and the diagnostics for wrong use (`DW010`, `DW011`), see the README, "The id type in one line".

**Generation.** The handler gets the new id from `IIdProvider<TId>` and passes it to the rule as a ready value; the rule stays pure. A create command does not take the id from the user; it returns the new one as its result:

```csharp
public class DefineCourseHandler(CommandPipeline<EnrolmentDbContext> pipeline, IIdProvider<CourseId> ids) : ICommandHandler<DefineCourse, CourseId>
{
    public Task<Outcome<CourseId>> Handle(DefineCourse cmd, CancellationToken ct = default) => pipeline.Execute(async db =>
    {
        var newId = await ids.Next(db, ct);
        … DefineCourseRule.Decide(cmd, organization, sequence, newId) …
    }, events => events.OfType<CourseDefined>().Single().CourseId, ct);
}
```

**Default generator: Guid7** (`Guid.CreateVersion7(time)`, .NET 10; the time comes from the application's clock: the registered `TimeProvider`, or the system clock if there is none). Ids are ordered by time at millisecond level. The order of ids generated in the same millisecond is not guaranteed, so lists are sorted by a readable field (code, number), not by id. The generator does not have to be in the same assembly as the id type; it replaces the default that an earlier `AddDeedworkCore` provided (call order does not matter). Two generators for the same id (in the same or in separate `AddDeedworkCore` calls) is a startup error; to choose one, call `AddDeedworkIdProvider<TId, X>()`, before or after `AddDeedworkCore`: the conflict is not raised in the `AddDeedworkCore` call, it is kept and reported at startup, so a later choice still resolves it. The same goes for a non-Guid id whose generator is in another assembly: that assembly can be registered before or after the assembly of the id.

**Another generator.** If a feature writes a class that implements `IIdProvider<TId>` for its own id type, `AddDeedworkCore` finds and uses it automatically.
- Two generators for the same id is a startup error.
- A non-Guid id type (such as `TicketId(long Value)`) without a generator is a startup error.
- `services.AddDeedworkIdProvider<TId, TProvider>()` makes an explicit choice (for example a fixed id in tests). It can be called before or after `AddDeedworkCore`, even if the generators found conflict (two for the same id): the choice resolves the conflict whether it comes before or after AddDeedworkCore, because a conflict is reported only at startup, not in the `AddDeedworkCore` call.
- The generator receives the command's database context (`ValueTask<TId> Next(DbContext db, …)`). This way a generator such as a sequence table can work in the same transaction.
- The id is generated before the rule; a rejected command uses up a value. This does not matter for Guid7; with a sequence-based generator it leaves a gap.

**One format.** The text form of an id comes from a single place (`Ids.Format`; for Guid, the lowercase `D` format). Addresses, event tags (`course:0192f3a1-…`), event JSON (`{"CourseId":"0192f3a1-…"}`), database columns and forms all use it. Lists of ids in the database (`List<StudentId>`) keep each id in the same format: on SQLite as a JSON array searched in queries with `json_each`, on PostgreSQL as a native text array.

**Empty id.** `default(CourseId)` is never valid; the static check counts it as "Required" and it does not reach the handler. The database does not generate ids either (`ValueGeneratedNever`).

**The database generates no value.** The persistence layer can change over time; for this reason the application generates every value, including ids, sequence numbers and time. The framework's tests (`Deedwork.Core.Tests` → `EventLogIdTests.NothingDbGenerated`, on the model of the test applications) and each application's own test (in the sample `AppModelTests.NothingDbGenerated`, in Auth `SchemaTests`) check this; they also check that no column default remains in a schema built by migration (`StoreGenerated.ColumnDefaults`; a column added by migration is filled with a constant, then its default is removed). What the framework enforces is the key (id type, `ValueGeneratedNever`); it does not forbid applications from using database generation in non-key columns, but it is forbidden in the samples and the test applications.

**Event name and tags.** The type in the event record is the event's permanent name: the class name or `[EventName("name", Version = n)]` (the version is in `EventLogRow.Version`; two events with the same name are a build error within one assembly (DW028) and a startup error across assemblies). Tags come from the event's fields of an id type, and the name is derived from the name of the **type**, not of the field (`FromCourseId` → `course:<id>`); plain `string`/`int` "…Id" fields are not tagged. Tags are kept in a separate `EventLogTag` table, with a `(Tag, EventLogId)` index; the filter is `EventTags.Tagged(db, tag)`. The event log has a `(Type, Id)` index. In the event's JSON, enums are written **by name** (v0.90: even if the order of the members changes, the meaning of a new row does not change; the same format as the API); numbers written before v0.90 are still read, but their meaning still depends on the order. If a member's name is going to change, `[JsonStringEnumMemberName("OldName")]` preserves the stored name.

**The event id** (`EventLogId`, Deedwork.Core) is also a Guid7 and in SQLite it increases **strictly** in recording order: the pipeline reads the id of the last event under the write lock (outside SQLite, with two commands saved at the same time the order can differ from the recording order; README "Concurrency"). If the new Guid7 is not greater than that (same millisecond, clock going backwards), it takes the id a random step of 1 to 2^32 after the last one (`EventLogId.Next`, `EventLogId.Advance`); the step is random because in PostgreSQL two concurrent commands that read the same last id would choose the same id with "+1" and one of them would get a `409` for no reason. The event history is sorted and paged by this id. The text order of the id (database) and its value order are the same. The history table does not show the event id column; it lists the events newest first and shows the time and who caused each one ("Who": the user's id, empty if anonymous). **Exception:** The History tab is a technical view; the raw data of the event (`Data`, JSON) and its tags (`course:<id>`) are shown as they are, so ids are visible here. It is the only exception to the rule "ids are not shown to the user".

**User-defined unique values** (such as a student number) belong to the business domain. The rule rejects a duplicate (`422`); if two records race at the same moment, the unique index catches it and the result is a conflict (`409`, "This record was changed by someone else first"). The provider-specific `IUniqueViolations` recognizes a uniqueness violation (SQLite: `Deedwork.Core.Sqlite` → `AddDeedworkSqlite()`; PostgreSQL: `Deedwork.Core.PostgreSql` → `AddDeedworkPostgreSql()`, which also registers the guard of the append condition; both register provider support, and an application with a context on that provider does not start without the call). Other database errors (a field that cannot be left empty, a foreign key) are not counted as conflicts; they come out as errors. When a race ends in this conflict, the message does not say "number in use"; this was accepted because the race is rare.

## 5. How results appear on screen

| Server result | HTTP | Screen (the HTML that htmx places) |
|---|---|---|
| `Ok` | `200` + `HX-Retarget: #main`, `HX-Reswap: innerHTML` | The page where the form was opened is redrawn in its current state, with "Saved." shown at the top. The dialog is inside this region, so it closes by itself |
| `Ok` + `[Creates]` | `200` + same headers + `HX-Push-Url: /{entity}/{new id}` | The new record's page is drawn and the address bar switches to it |
| `Ok` (task) | `200` + `HX-Push-Url: /tasks/{Command}` | "Done" and links to the related records |
| Static check error (`Outcome.Invalid`) | `400` | The form is redrawn with errors under the fields; the entered values are kept |
| `Rejected("…")` | `422` | The form is redrawn with the rule's message at the top; values are kept. The rejection of a named rule also carries its code (`Outcome.Rejected.Code`; README "Rules are named"): a custom screen can branch on it |
| `Conflict` | `409` | The form shows the message "This record was changed by someone else first" at the top and a "Refresh" button; values are kept. It has two sources: a race at save time and the **seen version** (below) |
| `Forbidden` (no authorization) | `403` | Command: the form is redrawn in place, with the values kept, with the message "You are not allowed to do this."; a field error is not shown to someone who has no authorization (authorization comes before validation). Exception: an unreadable value (for example text in a number field) returns `400` before the request reaches the gate, and the form's static check errors are shown (unreadable input does not reach the gate). Query (detail, main list, tab, picker, the titles in the confirmation step, the page drawn after success): the 403 page (`ForbiddenPage`). If the page after success is not authorized, the command has still been written; only the page cannot be shown. The text says what happened and how it is put right: in a form and a picker "You are not allowed to do this. The application's administrator grants access."; on a page "You are not allowed to see this page. The application's administrator grants access." and [Home]. A visitor who has not signed in, when the application has a sign-in page (`SignInPath`, section 9), gets "You need to sign in to see this page." and [Sign in] (+ [Register] when `RegisterPath` is set); the link returns to the page asked for |
| Not found | `404` | An undefined address: "There is no page at this address."; a missing record: "This {entity} does not exist or was deleted." Both have a [Home] link (the id is not written in the text) |

**Closing the dialog.** If the form in the dialog has not changed, a click outside, Esc, "Cancel" and the browser's Back close the dialog as before
(no request goes to the server). If the form has changed (something was typed or chosen in a field of the dialog; the picker's search box does not
count), they do not close it: what was entered stays, the line "You have unsaved changes." appears inside the dialog with [Discard changes and
close] and [Back to the form], and the focus moves to "Back to the form"; the browser's confirmation window is not opened, and no dialog opens on
top of the dialog. For Back, the dialog gets its own history entry on the first change: Back returns to that entry and the page does not change. A
form redrawn with a rule rejection (422) still counts as changed; after a new record is created, one Back returns to the list. Remaining risks
(not measured): closing the tab and reloading the page lose what was entered (the browser's "leave the page" question is not used); a jump of
several steps to another document (a long press on Back to an old full page) loses what was entered; a physical Back button and the Back in the
browser's interface (the closest way, the mouse's back button sent to the browser as input, was measured); Firefox could not be measured on this
machine (Playwright's Firefox freezes when idle on macOS 27, the installed Firefox is closed to automation by a company policy) and will be
measured in Linux CI at the first push; Playwright's WebKit was measured instead of Safari.

**Seen version.** If the detail or row record has a `long Version` field (usually `[Hidden]`; the field is optional), the screen carries the version the record had when it was seen (`__seen`) in actions on that record. At save time, before the rule runs, the record's current version is checked; if it is different, nothing is done and `409` is returned. This way an operation based on an old value on the screen (for example "raise the capacity by 1" = seen + 1) cannot silently overwrite someone else's change. Every operation that changes the record raises the version (enrolling a student in a course also changes the course). If the field is not sent, no check is made; a malformed value is `400`. This is not a security measure; it protects against a stale screen. Its counterpart in the core is the internal `SeenVersions.Scope(...)`, which applications do not call; in the trace the decision stage ends with the result `conflict`.

**The edit form opens with current values (`[Prefill]`).** By default an action form opens empty. If the command carries `[Prefill(typeof(Source))]`,
the form opens filled with the record's current values; the user changes only what they want to change:

```csharp
[Action("Kontenjanı değiştir", On = "course", When = "Status == Existent")]
[Prefill(typeof(GetCourse.GetCourse))]
public record ChangeCourseCapacity(
    [Label("Ders")] CourseId CourseId,
    [Label("Yeni kontenjan"), Min(1, "Kontenjan en az 1 olmalı"), Prefill(nameof(GetCourse.CourseDetails.Capacity))] int NewCapacity) : ICommand;
```

- **The source** is a detail query with a single id parameter (`IQuery<T?>`); the id is given from the command's id field of the same type. The result
  carries `long Version`: the form carries the version that the prefill read as the seen version, and an intervening change gives `409` (the prefilled value
  does not silently overwrite someone else's change). The source does not have to be the page's detail: if the display differs from the record (the detail shows the role by its name, the command
  wants its id), a separate edit query is written (in the sample, "Change role": `GetMembershipForEdit`).
- **Matching:** for each field, first its own `[Prefill(nameof(…))]`, otherwise the field with the same name in the result; the type must be the same (`T?` ↔ `T`; no conversion).
  Skipped: the source's id field, fixed fields, `[Secret]`, `[Hidden]`, list fields, and fields that are `[DisplayOnly]` in the result.
- **Read through the single gate and fresh:** the prefill read goes through `IApp` (same authorization) and skips the cache (value and version come from the database). If
  there is no read authorization, the form still opens empty (opening a form is not an operation, no `403`), with a non-destructive warning (`role="status"`, "Current values
  cannot be shown"); the same if the read does not respond (you can fill in the fields yourself). The decision is made at the gate on submit.
- **Preselected in the picker:** another prefilled id (for example a role) is shown in the picker as a separate, selected option at the top of the list
  (its title is the one from the confirmation step; "(cannot be shown)" if it cannot be read), and it is not repeated in the list for slices without search; when a search is typed, the list shows it itself.
- **Same behavior in a task and in a flow:** in a task (`[Task]`), when the step of the source id (the first step as far as dependencies allow) is completed, the following steps are filled;
  in a user flow's `Form<Command>` screen the source's id must have been selected on an earlier screen (DW055 at build time), and it is filled when the screen opens.
  Which id the prefill was done for is carried (in a task `__prefilled`, in a flow `__prefilled.{screen}` for each screen): when you return to the same record with "Back" the user's value is kept
  (including a field they emptied), and when another record is selected it is filled again. The seen version is carried in a task as `__seen`, in a flow as
  `__sv.{key}` (the version and the id it belongs to; it is not tied to another record when you move to it). In a flow the command is checked only with the versions of its own ids (on confirmation also those of `Shows`);
  after Ok the version is released. On a conflict (409) in an action form, a task or a flow form screen that runs the command, the version stays, and resubmitting gives 409 again; the flow's form
  screen is filled again with the current value and version the next time it opens (Back, refresh). A flow's confirmation screen instead releases the versions it used on a conflict, so a resubmit is checked against what its redraw carries. The version of the record that the confirmation shows is refreshed on every draw
  (unless it is the record that the prefill used and that version is still carried, in which case it stays).
- **If the read fails, what the user typed is kept:** after the warning the user can fill in the fields themselves; in a task the read is done only
  when leaving the source step and is not repeated on later forward moves; if you return to the same record with "Back" and the read succeeds this time, only the empty fields are filled.
- Definition errors are found at build time (DW055); the form of an unmarked command does not change and pays no cost.

**Status code principle.**
- **`400`:** There is an error the client could have prevented, but the request reached the server. Static check violations, an out-of-range page size and a malformed cursor are in this group.
- **`422` and `409`:** There is a mismatch with a state the client could not know. A business rule rejection (`422`) depends on the existing records; a conflict (`409`) is someone else's concurrent change.

Since htmx 4 also places `4xx` responses by default, `400`, `403`, `422` and `409` need no extra setting.

## 6. Tasks (the steps of a single command) and user flows

A command with `[Task]` becomes a task that starts from the menu:

1. A **pick step** is created for each id field.
2. The fields other than ids are collected in a single **form step**.
3. The last step is **confirmation**: a summary of the selections is shown and a "Complete" button appears.

The step button names the next step: "Next: Choose course", "Next: Confirm" (the framework's text `ForwardTo`; the task's name is in the page
heading, so the last button stays "Complete").

**The step order comes from dependencies.**
- If a picker's list asks for another field as a parameter, that field's pick step comes earlier.
- If there is no dependency, the fields come in the order of the command; in a prefilling command (`[Prefill]`) the id of the source record is moved to the front. A circular dependency
  gives a startup error.

**Parameters of the picker list.**
- They are filled from values selected earlier in the flow: an id parameter from the id field of the same entity (by type), the others from the field with the same name.
- Every parameter that cannot be filled must be optional, otherwise a startup error is raised.

**Options of the picker.** The first line of an option is the list's title alone (`[Title]`, otherwise the first readable column); under it, on a
second line, the values of at most 3 additional columns of the row ("value · value", in ink: content). A yes/no column is written with its label
("Open: Yes"; the value alone means nothing). The search box has no placeholder (its name is in `aria-label`). If a required picker has a single
option (there is no next slice, no value selected), that option comes selected.

**Double submit.** Forms, action buttons, task steps and flow screens carry `hx-sync="this:drop"`: a second click before the response arrives is dropped.

**The state of the task is not kept on the server.**
- The selected values are carried in the form of the next steps as hidden fields.
- Each step asks for the next step with `hx-post`. The server runs the static checks of the selections so far, then draws the next step.
- The "Back" button does not submit the form; it makes its own request (`hx-post` + `hx-vals='{"__back":"1"}'`). This way the validation of a step that has not been filled in yet does not prevent going back.
- If the command is rejected (`422`) or conflicts (`409`) in the last step, the form comes with a "Start over" link.
- If a value carried hidden from an earlier step is malformed (`400`), the message is shown at the top of the form with the field's name, because its field is not in this step ("Player: …"); a "Start over" link comes with it (the value cannot be corrected in this step, "Back" goes back only one step).

**Edit task (`[Prefill]`).** If the command prefills, once you move forward from the source record's pick step the following steps open with the record's current
values; in a later pick step the current id is preselected (in the sample "Change role": a membership is picked, the role step comes with the current
role). The seen version and which record the prefill was done for are carried between steps in hidden fields and move into the form at confirmation: an intervening
change gives `409`. When you return to the same record with "Back", the values you changed are kept, and when another record is selected it is filled again. The rules are in section 5,
"The edit form opens with current values"; the same as in the action form and the flow.

Example:

```csharp
[Task("Enroll in course")]
public record SubscribeStudentToCourse(
    [Pick(typeof(AvailableCourses))] CourseId CourseId,
    StudentId StudentId) : ICommand;
```

Because the `AvailableCourses(StudentId)` list asks for `StudentId`, the flow proceeds in this order:
1. Pick a student (the student main list; it has a search box because it has a `Search` parameter)
2. Pick a course (`AvailableCourses(StudentId)`; only the courses the student can enroll in)
3. Confirmation: in place of the id fields, the record's readable title is written (code, number). If the record was deleted after it was selected, "(no record)" is written; the id itself is never shown. In this case "Complete" returns the rule's rejection (`4xx`).

Because the command has an id field for both entities, it also appears as an action on the course and student pages (`[Pick]` only chooses the list of the course picker):
- On the student page `StudentId` comes from the page. The course picker is filled with `AvailableCourses(StudentId)`.
- On the course page `CourseId` comes from the page. The student picker is filled from the student main list.

### 6.1 User flows (experimental)

A process with a single command is a task (`[Task]`; its steps are derived from the command's fields). A process made of several commands or one that branches on the result
is a **user flow**. One class is written per flow (`UserFlow`, `[UserFlow("menu name")]`); in `Define`, the screens and the transitions between them
(edges) are defined fluently. The build generator writes the graph to a table (`DeedworkTables.UserFlows`); `Define` is never called at runtime.
Three working examples are in the Showcase sample application (book an appointment,
create a refund request, shopping).

```csharp
[UserFlow("Book an appointment")]
public sealed class AppointmentFlow : UserFlow
{
    protected override void Define(UserFlowBuilder f)
    {
        var search    = f.Filter<FindDoctors>("search");
        var noResult  = f.Info("no-result", "No results", "No doctor matches your search.");
        var doctors   = f.Choose<FindDoctors>("doctors");
        var slots     = f.Choose<FreeSlots>("slots").Runs<HoldSlot>();          // the choice runs a command: holds the time slot for 10 min
        var slotTaken = f.Info("slot-taken", "Slot taken", "The slot was taken while you were choosing it.");
        var patient   = f.Form<BookAppointment>("patient", c => c.Name, c => c.Surname, c => c.NationalId, c => c.Phone, c => c.Note);
        var summary   = f.Confirm<BookAppointment>("summary").Shows<GetHold>();
        var failed    = f.Info("failed", "Booking failed", "The appointment could not be created.");
        var booked    = f.Exit("booked", "Appointment booked");
        var cancelled = f.Exit("cancelled", "Appointment request cancelled");

        f.Start(search);
        search.Next(doctors).WhenEmpty(noResult);
        noResult.Button("Change search", search);
        doctors.Next(slots).Back(search);
        slots.Ok(patient).Rejected(HoldSlotRule.SlotFree, slotTaken).Back(doctors);   // a named rejection goes to its own screen
        slotTaken.Button("Refresh slots", slots);
        patient.Next(summary).Back<ReleaseHold>(slots);                              // the hold is released when going back
        summary.Ok(booked).Conflict(failed).Button("Edit details", patient);
        failed.Button("Try again", summary);
        f.Cancel(cancelled).From(search, doctors, slots, patient, summary).Runs<ReleaseHold>();
    }
}
```

**Screens.** The screen's name is written explicitly (`^[a-z][a-z0-9-]*$`, unique within the flow, cannot be `options`): it is the source of the address and of the custom screen's name.

| Kind | What it draws | The value it provides |
|---|---|---|
| `Filter<List>("name")` | The list's filter form | The filter's parameters (in the address) |
| `Choose<List>("name")[.Runs<Command>()]` | The option list (search, next slice on scrolling) | The id of the selected row; with `Runs`, the id the command returned |
| `List<List>("name")` | A table; a button per row (`RowRuns<Command>("…")`),screen buttons (`Button("…", target)`); if empty the column headings stay and the message is inside the table with the screen's name ("Cart: no records.") | The id the row command returned |
| `Form<Command>("name", fields…)[.Runs()]` | Only the given fields of the command (if none are given, the fields that are not hidden and that no other screen provides) | The values of the fields (on submit); with `Runs`, the id returned |
| `Confirm<Command>("name")[.Shows<Detail>()]` | A summary of the visible fields that are filled at that moment (for an id, the record's title); with `Shows`, the record's detail and seen version | The id the command returned |
| `Info("name", "title", "text")` | A title and a text; if you arrived by a rejection or a conflict, first the rule's message | — |
| `Exit("name", "title")` | The end: a title and links to the pages of the ids that have been provided (entities that have `[Page]`) | — |

**Edges** (the result of a screen, button or row button → the target screen):

| Edge | When |
|---|---|
| `Next(target)` | A screen without a command was submitted (filter, choice, form) |
| `When("condition", target)` | The condition held on the selected row (in the `When` language; it only routes, the guarantee is in the rule) |
| `Ok(target)` | The command succeeded |
| `Rejected(Rule, target)` / `Rejected(target)` | The command was rejected by that named rule / by any rule |
| `Conflict(target)` | The record changed in the meantime (the seen version did not match, or a race at save time) |
| `Unavailable(target)` | The expected answer did not arrive: the command's result is `Outcome.Unavailable` (an external service did not respond, timed out) |
| `WhenEmpty(target)` | The list is empty (the result of a filter, the list of the screen whose button was pressed, or what is left after a row command) |
| `Back(target)` / `Back<Command>(target)` | The "Back" button; `Back<Command>` runs the command when going back (it goes to the target even if rejected) |
| `f.Cancel(exit).From(screens…)[.Runs<Command>()]` | "Cancel": a dialog opens in the browser; "No" does not go to the server, "Yes" runs the command and goes to the exit |

A result without an edge stays on the same screen: an invalid form is redrawn with field errors and `400`, a rejection with the rule's message and `422`, a conflict with
a "refresh" message and `409`, and an authorization failure with `403`. An external service error without an edge is the `503` page, as on every screen.

**A tab's or a list's partial request.** The pressed tab shows selected at once; the area is `aria-busy` while the request runs, and when the
answer takes more than ~300 ms the old content dims under "Loading…" with a small indicator (with reduced motion the indicator does not turn; a fast
answer shows nothing). When the answer is a 4xx or 5xx (except the 503 page and a refusal drawn in place, `data-denied`), the raw body is not shown:
the area gets the framework's alert "This section couldn't be loaded. Please try again shortly." and [Try again] (asks the same address again); the
selected tab stays the pressed one. When the request gets no answer at all (the server is down, no connection) or something other than us aborts it
(htmx's 60 s timeout), the same alert shows. The area's latest request wins: when a new request for the same area starts, the older one still running
is aborted (the server does not work in vain; this abort is silent), and the older request's answer, error or failed connection never touches the
area, the selected tab or the address. A body that breaks off after the headers is not handled (known, untested). Client only (`app.js`,
`deedwork.css`; the texts are in the full page's `#deedwork-texts` template): the partial answer does not grow.

**Values.**
- The key of a provided value comes from the type's name for an id (`DoctorId` → `doctor`), and from the field's name for the others. A query's parameter and the command's
  field are bound by the same name (for an id, by type).
- Selections, filters, returned ids and the run id (`run`, `UserFlowRunId`) stay in the address; form values are in hidden fields (`__v.*`, raw
  inputs `__in.*`). `[Secret]` is never carried: it opens empty when you come back. The id field that the flow carries is `[Hidden]` in the command.
- An optional field left empty is also carried, with an empty value. When going back, the values that the target provided (and that are not certainly filled before reaching the target) are
  released; the user selects again.
- A screen's required input must be provided on every path that reaches it (the build checks this). Computed values such as an amount are not carried; the rule computes them.
- The run id can be given to the command with a `[Hidden] UserFlowRunId? Run` field: the open hold or cart of the same run is found (when a new
  time slot is chosen with the back key the old one is released, and when you return to the products a second cart is not opened).

**The guarantee is in the rule.** The order of screens is not a guarantee: the address can be changed, and the API does not use the screen at all. Each command's rule checks its own
precondition (no order before the payment is verified, no second order after the cart is closed; `StepSkipTests` in the showcase).

**Back key and refresh.** The submitted values are kept in the state of the entry in the browser history (`flows.js`; loaded only in an application that has a flow). The browser's back and forward keys bring the screen back with its values; on refresh the restore shell brings the same screen. If a value the screen requires is missing and the entry has no state
(a bookmark, a hand-typed address), you go to the start of the run; a screen whose required values are all in the address opens directly.

**Personal data and shared computers (`FlowValuesInMemory`).** By default, values that are not `[Secret]` (name, phone, national id number) stay in the tab's
browser history: they go away when the tab or the browser is closed, but the browser's "restore previous session" feature (continue where you left off,
crash recovery, reopen closed tab) can write the history to disk and bring it back. An application that collects personal data and is used on a shared computer
turns this on:

```csharp
builder.Services.Configure<DeedworkScreenOptions>(o => o.FlowValuesInMemory = true);
```

When it is on, only a random key is written to the browser history; the values are in the page's memory: they are never written to disk and are certainly gone when the tab or the browser is
closed. The back and forward keys keep working. The cost: after a page refresh (F5) or a full page load (for example logging in again), when you go back the values are gone and the flow returns to the start. Scope: what happens after the browser is closed is
guaranteed; another person using a browser that was left open is not the subject of this setting (sign out, close the tab).

**Edit screen (`[Prefill]`).** If the command of a `Form<Command>` screen prefills, the screen opens with the current values of the record selected on an earlier screen
(the source's id must arrive filled on that screen by every path: DW055). The seen versions are carried in `__sv.{key}` (the version and the id it belongs to), and which record the prefill was done for is carried
for each screen in `__prefilled.{screen}` hidden fields and in the browser history: when you return to the same
record with "Back" or the back key, what you typed is kept, and with another record it is filled again. The command is checked only with the versions of its own ids (on confirmation also those of `Shows`);
on a conflict on a form screen that runs the command the version stays (resubmitting is `409` again), and when the screen is opened again it is filled with the current value. A custom flow screen draws these carriers with
`State.Hidden(Screen.Name)`. The rules are in section 5, "The edit form opens with current values".

**Menu and authorization.** Flows are in the menu in the same group as tasks, in the order of the language. If the start screen's list or command is not authorized, it is hidden in the menu
(a convenience). A flow screen is not an operation and does not return its own 403; each command and query is authorized at the single gate in its own call.

**Texts.** Titles come from the label of the list or the command. `Info`/`Exit` texts and button labels are written in the definition in the default language
and go into the translation file (`[UiText]`); the texts of the cancel dialog belong to the framework.

**The Next button.** When the screen has exactly one way on of its own (`Next` or `Ok`) and no conditional edge (`When`, `WhenEmpty`), the button
names the target screen: "Next: {the target's title}". When the next screen depends on a condition (or the target has no title or is the exit),
the button stays "Next" and carries `data-next="branch"`. Rejection, conflict, unavailable and back edges are not branches (they are error and
return paths). The confirmation screen's button is "Complete".

**Checks** (section 8): DW043 format (accepted spelling, screen name, `Start`), DW044 type and edge, DW045 graph and value (an unreachable screen, a non-exit screen that leads nowhere,
a required input not provided on every path), DW046 a secret field needed on another screen, DW055 the source's id not certainly filled on a prefilling form screen. At startup, only what the build could not see.

**Cost.** An application with no flow pays nothing: addresses are not mapped, the script is not loaded, the table is empty (`NoFlowsNoCost`).

**Custom screen:** section 9 (`AppFlow`, `{Flow}{Screen}Screen`).

**Map.** The developer tools' architecture page draws each flow as a map of screens and transitions (`/_deedwork/architecture?userflow={Flow}`; README
"Developer tools and the catalog").

## 7. Addresses

When every address is opened directly, it returns a **full page**. When it is called with an htmx request (`HX-Request` header), it returns **only the relevant fragment**; `HX-Request-Type: full` (restore from history) still gets a full page.
This way every screen has an address; it can be bookmarked and the page can be refreshed.
Every screen address can return 403: a query that the single gate rejects is the 403 page. `/forms/{command}`, `/tasks/{command}` and task steps are not operations and do not return their own 403 (authorization is evaluated when an operation is called): the form opens; an unauthorized picker list gets a 403 from the gate in its own request and the picker shows it in place; `/commands/{command}` shows the gate's 403 in the form. The button and the menu entry of a form that cannot be completed are hidden (a convenience).

| Request | Returns |
|---|---|
| `GET /` | Menu: entity main lists and tasks |
| `GET /{entity}?page=2&{filters}` (the page size is fixed, `Listing.PageSize`) | Main list: filter bar, numbered paging, create buttons |
| `GET /{entity}/{id}` | Entity page: detail card, the action buttons the server finds visible, tabs (the tab given with `?tab=` is filled, otherwise the first allowed tab) |
| `GET /{entity}/{id}?tab={List}` | The same page with that tab selected and filled. Pressing a tab writes the address like this (the tab's `/tabs/` address is not written to the history; pressing the selected tab adds no entry); reload and Back return to the same tab. An unknown name, or one the user cannot see at name level: the first allowed tab. If the tab's query is refused at record level the page opens and the refusal shows only in the tab area. The tab is kept after an action. The tab's page number does not go into the address |
| `GET /{entity}/{id}/tabs/{List}?page=…` | Tab content |
| `GET /{entity}/{id}/live?since=…` | The fragment of a self-refreshing detail (detail card and action bar; section 4.1). Only for an entity with `[Page(RefreshWhile = …)]`; 404 for any other. `since` is the moment the page was first drawn (the time limit is measured from it) |
| `GET /forms/{Command}?{fixed fields}&__on={entity}&__return={address}&__seen={version}` | Action or create form (inside a `<dialog>`). `__on` says which page the action was opened from (title and confirmation text), `__return` says which page to draw after success. The return address can only be a path inside the application |
| `POST /commands/{Command}` | The results in section 5 |
| `GET /pick/{Command}/{field}?__after=…&__search=…&{form values}` | Picker options (radio). List parameters are bound from the values in the form (an id parameter from the id field of the same entity, the others from the field with the same name). When the last item (`data-more`) becomes visible in the scroll box (`intersect root:#opts-{field}`), it asks for the next slice |
| `GET /tasks/{Command}` and `POST /tasks/{Command}/steps/{n}` | The steps of the task |
| `GET /flows/{Flow}?run=` | A new run of the user flow (if `run` is given, that run continues): in htmx the start screen and `HX-Push-Url`, on a full page 302 (section 6.1) |
| `GET /flows/{Flow}/{screen}?{address values}` / `POST …` | The flow's screen / submit (depending on the trigger, a query or a command through the single gate → result → edge → target screen) |
| `GET /flows/{Flow}/{screen}/options/{field}` | The options of a flow screen (`choice` for Choose, the field's name for a picker field of a form) |
| `GET /{entity}/{id}/tabs/{List}`, `GET /{entity}/{id}/live`, `GET /forms/…`, `GET /pick/…` | Always return a fragment; opening them on their own is meaningless |
| The addresses of a screen add-on (for example `GET /operator/stuck`, `Deedwork.Messaging.Web`) | The package's pages, in the same group and with the same rules (section 9.2) |
| The addresses of a package that generates its own screens (for example `GET /batch`, `GET /anybatch/{id}`, `Deedwork.Batch`) | Ordinary entity screens: the package's assembly is given to `AddDeedworkScreens` (section 9.3) |

**Hidden fields.** The single source of the names is `FormFields`; a custom screen does not write them by hand, it uses `ScreenLinks` (`ScreenLinks.Form`, `ScreenLinks.Values`, `ScreenLinks.Command`, `ScreenLinks.VersionOf`).

| Field | Meaning |
|---|---|
| `__on` | The entity page the action was opened on (entity key): the title, the confirmation text, which record the seen version belongs to |
| `__fixed` | The names of the fields that come from the page and that the user cannot change |
| `__return` | The page to draw after success: an in-application address **with its query** (filters, page) or `task:Command`. An address that leaves the application (`//…`, containing `\`) is turned into the home page. If the return query is malformed, the first page without filters is drawn |
| `__seen` | The seen version (section 5) |
| `__step`, `__back` | The task's step and "Back" |
| `__search`, `__after`, `__selected` | The picker's search text, cursor and selected id |

- `{Command}` and `{List}` are record names and must be unique across the application.
- If the page number or the cursor is malformed, `400` is returned (the principle in section 5). The page size is not read from the query.
- **`404` is returned only if the resource requested by the address does not exist:** a record with no such id (`/course/{nonexistent id}`), a malformed id (`/course/c1`), or an undefined entity, command or list name.
- **If no record matches the filter, screens return `200`**; the table keeps its column headings and the message is a single cell inside the table spanning all the columns and starts with the list's name ("Students: no records."; an empty list does not lose its frame and says what is empty). The create button is in the same screen's heading; no second button is added to the message. An empty tab offers no action (a tab request does not load the detail). `204` is not used for this on screens, because htmx does not place a `204` and the earlier results would stay on the screen. In the JSON API (`Deedwork.Api`) an empty list returns `200` + an empty array; `204` only for a command that returns no value.
- **Antiforgery:** Command, task step and flow screen submits (POST) require an antiforgery token. The token is added to every htmx request through `hx-headers:inherited` on the `<body>` of the full page (the `RequestVerificationToken` header).
- Because the same address returns both a full page and a fragment, responses carry `Vary: HX-Request`. On restore from history (`HX-History-Restore-Request`) a full page is returned; the region that changes is `<main hx-history-elt>`.
- `hx-push-url` is used when moving between pages; the browser's back button works.
- **The JSON API is in a separate package** (`Deedwork.Api`; the decision is in section 11): a thin layer over the same single gate (`IApp`), with the same decisions as the screen (`SameBehaviorTests`).

## 8. Definition checks: at build time, the rest at startup

Every definition rule that is known at build time is checked at build time (working rule: a check that can be done at build time is not left to startup or runtime). At startup, only what the build cannot see is checked: which assemblies enter a screen or a module, an entity or event in another assembly, the model that EF builds. The only fallback: if the build ran without the analyzer, the application does not start (`CompiledTables.Analyzed`). If a rule is silenced with `#pragma`, startup does not check it again. The screen model skips a broken definition without crashing: a `[Creates]` that does not return the new id is not placed on the screen (a "has no place on screen" warning), and a `When` that cannot be parsed becomes an unconditional action (the decision is still made at the gate).

**At build time (error; the code does not build):**

- Event (DW028): more than one `Apply` or `Create`; `Create` takes parameters or does not return the new record; `Apply`/`Create` touches an `[OutsideEvents]`
  table; the `[EventName]` name is empty or its version is less than 1; two events in the build have the same name (DW031; the name of an unmarked event is its type's name);
  `[SystemOnly]` outside a command; `[OutsideEvents]` without a reason.
- Screen attributes (DW026):
  - `[Action]`, `[Creates]` or `[Task]` on a command that is `[SystemOnly]` or `[Hidden]`.
  - A `[Page]` query has no id (`IId`) parameter or has more than one; the id type's name is not `<Entity>Id`; the entity key does not consist only of
    lowercase English letters (rejected: `ÖğrenciId` → `öğrenci`, `Room2Id` → `room2`) or it is one of the reserved addresses of the web layer (`forms`,
    `commands`, `pick`, `tasks`, `flows`, `lists`; the key is used in the address as `/{entity}`); `[Page].List` is not a list query or its row has no id field of the entity;
    the same entity key in two `[Page]`s in the build (DW029).
  - `[Action(On=…)]`: the command has no id of that entity; the `When` condition refers to a field or enum member that does not exist, or its right side has a field
    (if the entity's detail is in the same build; DW029).
  - A create command (`[Creates]`) takes the id of its own entity or does not return the new id (not `ICommand<TId>`; DW029).
  - `[Pick]` is not a list query, the id field selected in its list's row is missing, or (if the field is not hidden) there is no visible field other than the id:
    the options are labeled with a readable field, the id is not shown.
  - `[SearchFirst]` on a list that has no search parameter (`Search`); `[Secret]` and `[Multiline]` on a field that is not text; `[Radio]` on a field that is not an enum.
- The record's title (DW068): more than one `[Title]` in a record; `[Title]` on an id, `[Hidden]`, `[Secret]` or list field. Not repeated at startup:
  if silenced, the model takes the first `[Title]` (only a display defect).

**At build time (information; the build does not break):** a detail result of a query with `[Page]`, or a list row carrying an id field, has no
`[Title]`, its first readable field's name ends in `Number`, `No`, `Code` or `Kod`, and the record has another readable text field (DW069): the title
is probably a code. When the code is the record's name (for example an order's number), `[Title]` goes on that field.
- Filling an edit form (DW055): the source is not `IQuery<T?>` with a single id parameter; the command has no single id field of that type; the result has
  no `long Version`; the X in `[Prefill(nameof(X))]` is not in the result or is `[DisplayOnly]`; the type of the matching field differs; `[Prefill]` on a secret, `[Hidden]` or
  list field; no field matches; `[Prefill(nameof)]` on a field without `[Prefill(typeof)]` on the command; the entity of `[Action(On=…)]` differs from
  the id of the source; in the `Form` screen of a user flow, the id of the source does not arrive filled on that screen on every path.
- User flows (DW043-046): the definition's shape, types, graph and values, carrying of secret fields.
- Static checks (DW021): an attribute on a field of a type it does not fit (for example `[Min]` on a text field, `[Digits]` on a number); a correction (`[Trim]`,
  `[Digits]`) on a type other than a command or notice; `[Min]` > `[Max]`; both `[Pattern]`
  and `[Email]` on the same field (HTML allows only one `pattern` per field; a required text and its own expression are combined into a single expression: `(?=\s*\S)(?:ifade)`,
  and the browser still shows "Required" for an empty value); a `[Check]` expression cannot be parsed or the types of the two compared fields
  do not match; a `[Pattern]` expression is outside the subset that works the same in the JavaScript and .NET engines (`JsPattern`):
  - **Accepted:** literal characters (letters, digits and others with no special meaning), escaped punctuation (`\.` `\(` …), `\s` `\S` `\uXXXX`, classes (`[a-z]`, `[^@\s]`), `( )` and `(?: )` groups, `|`, quantifiers (`* + ? {n} {n,} {n,m}`, including lazy `?`). `\uXXXX` needs exactly four hexadecimal digits; the quantifier limit is at most 2147483647; groups can be nested at most 100 levels deep.
  - **Rejected:** `.`, `\d`, `\w`, `\b`, `^` `$`, lookahead/lookbehind, backreferences, named groups, `\S` inside a class, characters outside the BMP (such as emoji) and the surrogate range.
  - The browser's `v` flag rules also apply: inside a class, `( ) [ ] { } / | -` are written with an escape, and consecutive punctuation such as `&&` or `!!` is not used.
  - **The server's counterpart:** for `\s`, JavaScript's whitespace set is used (not .NET's: `\x85` is not in it, `\uFEFF` is). Characters outside the BMP count as one character, as in JavaScript.

**At startup** (what the build cannot see). The framework itself (`AddDeedworkCore`, and `UseDeedworkModel` while the model is built) collects these in a `CoreStartupException`:

- Two handlers for the same command or query.
- Two generators for one id type; no generator for a non-Guid id.
- The same event name as another module's event (all `AddDeedworkCore` calls together).
- Those that depend on the EF model: the `Apply` parameter or the return of `Create` is not an entity; an event does not carry the id of the record it changes or creates; in an event that carries two ids of the same type, the parameter name does not say which one it is.

While the screen model is built (`ScreenModelException`; the same setup also runs in a test, so the errors are seen right after the build):

- The same entity key as a `[Page]` in another build; two commands or queries have the same name (the build does not know which assemblies enter the screen).
- `[Creates]` or `[Action(On=…)]` points to an undefined entity; a `When` condition refers to a field that is not in the detail of an entity in another build.
- A picker's list has a required parameter that cannot be filled; there is a loop between the steps of a task; the row of the default picker (the entity's main list) has no visible field other than the id. At run time, as a last safeguard, an option without a title shows "(cannot be shown)".
- The main list has a visible filter parameter of an id type (even of one entity): the filter form has no picker, so the user would type the id by hand. Make the parameter optional (with a default value) and `[Hidden]`, or remove it; to show the rows of one record, make the list a tab on that entity's page (on a tab the page provides the id).
- In a command that is not a task, a visible field of an id type that has no `[Page]`: in the form it would be a text box without a picker, and the user would type the id by hand. A picker (`[Pick]` included) is drawn only for the id of an entity. Solution: define a `[Page]` for the entity, or make the field optional and `[Hidden]`. An id pinned from the page (`[Action(On=…)]`) is always the id of an entity. Commands that have no place on a screen are also checked (`/forms/{command}` opens every command). (The id's page can be in another module: it is checked at startup.)
- In a task, a visible id field is not the id of an entity (no `[Page]`), or the entity's detail has no visible field other than the id (the title). The confirmation step shows the selected record with its title; the id is never shown. At run time, as a last safeguard, an unreadable id shows "(cannot be shown)" and a deleted record shows "(no record)".
- A type that cannot be shown on the screen (which types enter the screen is decided by the application that has screens).
- A custom form that falls on a command with prefill (`[Prefill]`) does not define `Seen`, or a custom picker that falls on its picker does not define `Preselected` (custom screens are matched by name from the assemblies given at startup;
  the build does not know which component falls where). This error and the next one come from that matching: each is a separate startup error, not part of the collected list above.
- A custom entity page that falls on a self-refreshing entity (`[Page(RefreshWhile = …)]`) does not define the `Refresh` parameter (same reason: custom
  screens are matched at startup). The condition itself is checked at build time (DW026).

At run time a **warning**; in a test an **error** if the test asserts that the screen model has no warnings (the framework's and the samples' tests do; nothing fails by itself in an application's tests):
- Commands that have no place on a screen (not on any page, list or menu).
- Fields with a missing label (in the default language). The application keeps starting and the field is shown with a label derived from its name.

## 9. Server-side structure

**Projects.**
- `Deedwork.Core` (package): the attributes, the code that builds the screen model, the C# implementation of the static checks, the startup validation. It does not depend on the web.
- `Deedwork.Core.Web` (package, ASP.NET Core): the general Razor components, the addresses (section 7), the error message script, the htmx and style files.
- The application's web project (in the sample application, the host web project: it combines two modules) starts the application: `AddDeedworkCore(features)` + `AddDeedworkScreens(features)` + `UseStaticFiles` → `UseRouting` → `UseAntiforgery` → `MapDeedworkScreens()`. Static files come before routing so that a file in the web root is served first: `/app.css` has a dot and does not match the `/{entity}` route (letters only), but a file whose name is only letters would. The database settings are read with `builder.ReadDbSettings(defaultPath)` (`Db:Path`, `Db:Reset`; the keys are in `DbSettings`). `Db:Reset` is valid only in the development environment; if it is on in another environment, the application does not start and no data is deleted.
- `MapDeedworkScreens` returns an endpoint group; an endpoint convention can be added to the group (for example a rate limit). Authorization is not added to the group: it is asked only at the single gate, and the screen and the API get the same decision; an application that requires sign-in says so in its policy (Auth in the sample: nothing for anonymous users). If `AddDeedworkCore` or `AddDeedworkScreens` is missing, `MapDeedworkScreens` gives an error at startup that says what to do.
- Screen settings follow the options pattern (`IOptions<DeedworkScreenOptions>`): multiple `AddDeedworkScreens` calls merge the settings and do not overwrite the earlier ones; the screen model is built from all `AddDeedworkScreens` assemblies; `Stylesheet` cannot be empty (checked at startup). Test helpers extend the setting with `PostConfigure`. Optional `SignInPath` and `RegisterPath`: the application's sign-in and registration pages; when given, the 403 page of a visitor who has not signed in carries sign-in and registration links. The link carries the local address to come back to the page asked for: every `{return}` in the path is replaced by the escaped address (e.g. `/Account/Login?ReturnUrl={return}`), otherwise `return=` is added; only for a GET request and only a local path (for a fragment request, the page in htmx's `HX-Current-URL` header). The sample Auth sets them without overriding the application's own setting.
- A module's custom screens can live in its own screen library (in the sample, `Enrolment.Web`, which is not a running application): the host adds the assembly to `DeedworkScreenOptions.ComponentAssemblies`. Another module (Auth in the sample) in the same application gives its own screens with `AddDeedworkScreens(assembly)`; entity pages merge by id type (the actions and tabs of one module are placed on the page of the other).
- An application that writes its features directly in the web project also works (the framework's own test application is like this).

**Rendering.** Razor components only produce HTML on the server (`RazorComponentResult`); Blazor's browser-side interaction is not used.

General components (in the `Deedwork.Core.Web` package):

| Component | What it draws |
|---|---|
| `Shell` | The page skeleton, menu, scripts, antiforgery token (on a full page only) |
| `MenuPage` | The home page |
| `ListPage` | The main list: create buttons, filters, table |
| `EntityPage` | Detail card, action buttons, tabs |
| `DetailCard` | The fields of the detail query (custom screen slot) |
| `RowsSlot` / `Table` | The rows and numbered paging (custom screen slot) |
| `TabPanel` | Tab content |
| `FormSlot` / `CommandForm` | A command's form (custom screen slot) |
| `FieldInput` | The right input for the field type and the static check attributes |
| `Picker` / `PickOptions` | The picker with search and infinite scroll, where the choice is made with a radio |
| `TaskPage` / `TaskDone` | The steps of a task and its end |
| `Dialog` / `DialogForm` / `Flash` / `NotFoundPage` / `ForbiddenPage` | Dialog, the form in the dialog, status message, not found, not authorized |
| `TabNav` / `TabSwitch` | The tab bar; the tab response (the content and the bar updated out of band) |
| `PickDenied` | A message in place when the picker's list is rejected (403); the form stays open |

All of them depend only on the screen model; they contain no course or student information.

**User and authorization.** `AddDeedworkScreens` makes the request's user the current user (`HttpContext.User`, anonymous outside a request); it replaces only the framework's default (`AnonymousUser`), and the application's own `ICurrentUser` registration is kept; it does not matter whether it is called before or after `AddDeedworkCore`. Authentication belongs to the application (for example `UseAuthentication`); the sign-in requirement is also written into the authorization policy, not the group (above). Screens do not show what the user cannot use (`ScreenAccess`, per request):
- Name level (`AccessStage.Request`): asked once per request on screen addresses, for all commands and lists in the screen model (never asked in the default policy). An entity whose main list is not authorized is absent from the menu (side menu and home page); a tab whose list is not authorized is absent (the page opens with the first allowed tab); a form that cannot be completed is not offered: if the command is not authorized, or the list of a picker the user has to fill is not authorized, the action, create button and task are not shown. The id pinned by the page and the given values (`CommandButton.Values`) are not counted.
- Record level (`AccessStage.Display`, record: row or detail, `RecordState.Read`): on the entity page, detail × actions, and on the main list and tabs, the page's rows × the actions of the row's entity are asked before drawing. The rows are asked only if a custom component draws them: a custom table (`{List}View`, `AppTable`) or a custom page that takes the rows (`{Entity}ListPage`/`AppListPage` on the main list, `{Entity}Page`/`AppEntityPage` on the first tab of the entity page). The general table draws no button in a row; if it were asked, the answers would not be used. This way, rules such as "no Delete on a record of another branch" also work on the screen; the rule looks at the record's field (the field must be in the row/detail). A record that is not loaded (a custom screen drawing other records) falls back to the name-level decision: the button can be visible, and the server still rejects.
- Hiding is a convenience, authorization is on the server: the single gate and the pipeline ask again on every command and query. If `ScreenAccess` is not registered (drawing outside a screen address), everything is treated as allowed.
- Custom screens read the same decision with `ScreenAccess.Of(services)`: `Allows(name)`, `CanUse(command, entity, inputs)`, `CanShow(command, record, entity, inputs)`. A custom page must give `ActionBar` the `Actions` that the address provides (filtered at the record level); if it gives `Entity.Actions` directly, there is no record-level hiding.
- Cost: if a policy is given, per request as many name questions as the number of commands + lists in the model, plus detail × actions and (only if a custom component draws them) rows × actions as record questions (at most 20 rows per page). The user's permissions are loaded once per request (`IAccessPolicy.Load`; every query and command in the request uses the same load) and the questions are answered in memory; those that cannot be decided in memory are asked in a single batch at each pre-load (name questions, detail, the page's rows) (`AreAllowed`). In a policy that writes only `IsAllowed`, every question goes to it one by one.

**Custom screen.** Every screen slot can be customized. A component that follows the naming rule takes the place of the general component; no registration is needed. A slot is replaced at up to two levels: **one by one** (only the screen of one entity or command) or **application-wide** (all screens of that kind); a slot with no one-by-one name in the table below exists only application-wide. The order of precedence: one by one → application-wide → the framework's general component. The component takes the same parameters as the general one and is a `.razor` file. If the slices are in a project that compiles Razor, it goes in the slice's folder; if the slices are a plain library (so that the domain layer is not tied to ASP.NET), it stays in the web project and that assembly is added to `DeedworkScreenOptions.ComponentAssemblies` (in the sample, `Enrolment.Web/Screens`). In both cases it must be added to the scan list of the CSS build.

| Slot | Application-wide | One by one (example) | Parameters it takes |
|---|---|---|---|
| Page layout (menu + content area) | `AppShell` | — | `Ctx`, `Title`, `ChildContent` |
| Home page | `AppMenu` | — | `Ctx`; if defined, `SignInHref`, `RegisterHref` (for a visitor who has not signed in, when `SignInPath` is set; returning to the home page). The generic home page with no entry says what is going on: with the sign-in link "Sign in to get started.", otherwise "No page is open to you. Ask your administrator." |
| Not found / invalid request | `AppNotFound` | — | `Ctx`, `Message` |
| Not authorized (403) | `AppForbidden` | `{Request}Forbidden` (`GetCourseForbidden`; the rejected command or query) | `Ctx`, `Request`, `Message`; `SignInHref`, `RegisterHref` if defined (for a visitor who has not signed in, when `SignInPath` is set; a screen that does not define them is drawn as before) |
| External service did not respond (503) | `AppUnavailable` | — | `Ctx` |
| A user flow's screen | `AppFlow` | `{Flow}{Screen}Screen` (`AppointmentFlowSlotTakenScreen`; the screen name is PascalCase) | `Ctx`, `Flow`, `Screen`, `State`, `Message`, `Errors`; by kind `Chunk` (Choose, List), `Raw`, `Titles`, `Detail` (Confirm); `Notice` (a form screen with prefill, if defined). The seen versions and the id of the prefill are in the flow state's hidden fields: a custom screen must draw `State.Hidden(Screen.Name)` into its form |
| Main list page | `AppListPage` | `{Entity}ListPage` (`CourseListPage`) | `Ctx`, `Entity`, `Rows`, `Raw`, `Errors`, `Flash` |
| Entity page | `AppEntityPage` | `{Entity}Page` (`CoursePage`) | `Ctx`, `Entity`, `Key`, `Detail`, `Actions`, `FirstTab` (the selected tab: the address's `?tab=`, otherwise the first allowed one), `FirstRows`, `Flash`; if defined, `TabDenied` (the selected tab's query was refused at record level: passed to `TabBar`, the refusal shows in the tab area; a custom page that does not define it is the 403 page as before) |
| Detail card | `AppDetail` | `{Query}View` (`GetCourseView`) | `Entity`, `Key`, `Detail`. The record's title field comes from `ScreenModel.TitleOf(Entity.Detail.Fields)` (the mark of `[Title]` is inside the model; a custom screen does not see it directly) |
| Table (main list or tab) | `AppTable` | `{List}View` (`CourseStudentsView`) | `List`, `Rows`, `BaseUrl`, `Target`, `PushUrl` |
| Command form (in a dialog, in a task confirmation, in a redraw after an error) | `AppForm` | `{Command}Form` (`ArchiveCourseForm`) | `Command`, `Fixed`, `Raw`, `Errors`, `Message`, `Conflict`, `Return`, `Confirm` (the confirmation text written inside the form, above its buttons; the browser is not asked), `SubmitLabel`, `InDialog`, `On` |
| The steps of a task | `AppTaskPage` | `{Command}Task` (`SubscribeStudentToCourseTask`) | `Ctx`, `Command`, `Step`, `Raw`, `Errors`, `Titles`; for a command with prefill `Seen`, `Prefilled` (it is mandatory to define them; they are carried in the step form with the hidden fields `FormFields.Seen` and `FormFields.Prefilled`, and at the confirmation `Seen` passes to the form), `Notice` (if defined) |
| The end of a task | `AppTaskDone` | `{Command}Done` (`SubscribeStudentToCourseDone`) | `Ctx`, `Command`, `Raw` |
| The picker's options | `AppPicker` | `{List}Picker` (`AvailableCoursesPicker`) | `Command`, `Field`, `Chunk`, `Selected`, `Cursor`, `Searched` (the `[SearchFirst]` hint) |

`{Entity}` is the name of the id type without `Id` (`CourseId` → `Course`).

**Reusable parts.** A custom page does not have to be written from scratch; the framework's general pages are also built from these parts:

| Part | What it draws |
|---|---|
| `Shell` | The page: on a full request the document skeleton + layout, on a partial request only the content and the page's title (htmx updates the tab title). The custom screens of the page slots put their content inside it. It passes the context (`PageContext`) to the content by an immutable cascade: the component receives it with `[CascadingParameter] PageContext? Ctx`, there is no need to pass it by hand (`Navigation` too; the `Ctx` parameter stays for backward compatibility). |
| `Navigation`, `MainArea` | The menu and the content area (for the custom layout `AppShell`); at the end of the menu, the language selection (`LanguagePicker`: in an application that declares more than one language, the languages by their own names; its links go to `/_language/{code}`, which stores the choice in a cookie and returns to the same page) |
| `ResponsiveMenu` | The menu's container: in place on a wide screen, in the panel the menu button opens on a narrow screen; a custom layout gets the phone layout with it (section 9.4) |
| `CreateButtons`, `FilterForm`, `RowsSlot` | The main list's create buttons, filters, table |
| `Pager` | Numbered paging (previous / page X / Y / next; the total on a single page). A custom screen that draws its own list does not copy it: `<Pager Rows="Rows" BaseUrl="@BaseUrl" Target="@Target" PushUrl="PushUrl" />`; the page address is `Pager.Url(BaseUrl, page)` (for example a command's return) |
| `DetailCard`, `ActionBar`, `TabBar`, `TabPanel` | The entity page's detail card, action buttons (their conditions evaluated by the server; `Return` and `Seen` can be given), tabs (when the tab changes, the selected mark changes too: the tab response redraws the bar out of band) |
| `ActionButton` | The button of a single action (opens the form). If `Subject` (a detail or a row) is given, it evaluates the condition with it and takes the seen version from it; if the condition cannot be evaluated with that record, it names the missing field. `Return` can be given |
| `CommandButton` | Sends the command without a form (`Values` + the pinned id + return + seen version). It keeps the action's condition; with a confirmation text the button opens a popover (the text, [Cancel] with the focus, the action button that sends; no browser window and no extra request); on a rejection, an invalid value or a conflict, it opens in a dialog with the form message |
| `FormSlot`, `CommandForm`, `FieldInput`, `Picker` | The form and its fields (with the static check attributes and the messages in the page's language) |
| `Dialog`, `Flash` | The dialog (where forms open, `#dialog-body`) and the status message |

**Contract (htmx and security).** The document skeleton (scripts, style, antiforgery token) is always in the framework; `AppShell` changes only the layout in the body and must show the content inside `MainArea` (htmx's target is `#main`, with `hx-history-elt` for the back button). A page that opens forms (the `ListPage` and `EntityPage` slots) must contain a `Dialog`. The parts already carry these ids.

- Custom components are looked up in the assembly given to `AddDeedworkScreens`; other assemblies are added to `DeedworkScreenOptions.ComponentAssemblies`, or individual components are given to `DeedworkScreenOptions.Components`.
- Two components with the same name make the application fail to start.
- **A new member on the public surface is added as an `init` property** (the rule is for the public surface of all packages): the records
  that have Razor parameters (`FieldModel`, `CommandModel`, `EntityModel` …), the framework's events (such as `InboxMessageRetried`; the JSON reader gives the same result, the stored
  format does not change), the data records of the add-on contract (`Deedwork.DevTools.Abstractions`: `CatalogFlow` …) and public constructors (`CommandPipeline`:
  a new dependency is not an optional parameter but a property of the settings object or a new constructor; the old signature stays as a hidden overload).
  Adding a positional parameter or an optional parameter breaks precompiled code (binary incompatible). If a member is made `required`, code that calls the constructor
  from outside breaks; it is written as breaking in the release note. The rule becomes binding from 1.0 (version policy, README); until then the version stays 0.x, where an intermediate release can still be breaking.
- A custom form (`{Command}Form`, `AppForm`) receives the seen version only if it defines a `Seen` parameter; then it must carry it with the hidden field named `FormFields.Seen`. A custom form that does not define it works as before (without the protection); however, if a custom form that falls on a command with prefill (`[Prefill]`) does not define `Seen`, the application does not start (a filled but versionless submission would overwrite a change that came in between). If it also defines the prefill's notice (`Notice`), it receives it; the filled values arrive through the existing `Raw` parameter.
- A custom picker (`{List}Picker`, `AppPicker`) that falls on the picker of a command with prefill must define the `Preselected` (`(string Key, string Title)?`) parameter, otherwise the application does not start (today's record would not be visible if it is not in the first slice); `Skip` (the id to skip in the list) is optional.
- If an action's condition is to be evaluated with a list row, the row must carry the fields that the condition reads (`Condition.CanEvaluate`, `Condition.Fields`).
- A component whose name looks like a custom screen but fits nowhere (a typo: `CoursPage`, `AppShel`) is written as a warning at startup (`deedwork.startup.unmatched_override`, 1002).

**Client side.** The JavaScript sent to the browser is limited to these (an application that has user flows also gets the framework's flow script, for the back button and page refresh):
- htmx 4.0.0
- `checks.js`: showing the check messages in the page's language and evaluating multi-field checks (section 4.2)
- `app.js`: the dialog opens when a form arrives in it and is emptied when it closes; the close button (`data-close-dialog`) and closing on a click outside it (`data-backdrop-close`); a changed form does not close (section 5 "Closing the dialog"); the hint of a scrolling table container (one size observer); it copies the dialog's warning and the flow's leave confirmation from the full page's text template (`#deedwork-texts`) to their place; a form whose request runs is `aria-busy`; pressing a tab that is not selected writes `?tab=` to the page's address once the tab arrives (from the button's `hx-get`; the server writes no address per tab); while a tab or a list page loads the area is `aria-busy` at once and, after ~300 ms, its old content dims
under "Loading…" (the pressed tab is selected at once); a 4xx/5xx answer other than 503 and a refusal drawn in place (`data-denied`) is not swapped in,
the area gets the alert "This section couldn't be loaded…" with [Try again] (asks the same address again), also for a request with no answer or
one aborted by something other than us; the area's latest request wins (a new request aborts the older one still running, the older one's answer
never touches the area); the menu panel (`ResponsiveMenu`) closes when htmx changes the page and when the screen becomes wide
- Basecoat's JS scripts are not used: the native `<select>`, the native `<dialog>` and a radio-based picker are enough. If they are added later, it must be verified that they are reinitialized after htmx swaps.

Dialogs are opened with the native `<dialog>` element.

**Style.**
- Tailwind v4 + Basecoat (the plain HTML counterpart of shadcn components: `btn`, `field`, `input`, `select`, `table`, `dialog`, `combobox`).
- The package carries the framework's style layer (`deedwork.css`; it imports Basecoat and adds the rules of the visual standard, section 9.4), Basecoat and the list of class names its components use; before the build it copies them into the project's `obj/deedwork/styles/` folder (the `DeedworkStyles` target), and the application's Tailwind entry points at that fixed path ([Getting started](/getting-started), "Styles for screens").
- The error state is shown by Basecoat's convention: `aria-invalid="true"` on the field, `data-invalid` on the container, and `<p role="alert">` below it. Only the message and the control's border are red; the label stays ink (section 9.4).
- The htmx and Basecoat files are put into the project with a pinned version; no CDN is used at run time. The versions and licenses are in the package's `THIRD-PARTY-NOTICES.md` (the license texts in its `licenses/` folder).
- The CSS is built in the application's web project, because the class names of both the general components and the application's custom screens must be scanned. The package does not ship a Tailwind compiler: the application runs its own (the standalone Tailwind CLI 4.x, which needs no Node, or `npx @tailwindcss/cli`). If `wwwroot/app.css` is missing, a warning is written at startup in development (log 1006) and the screens appear unstyled.

### 9.1 Browser tests

The `Deedwork.Core.Web.BrowserTesting` package starts the application in a separate process on a real port and drives the installed Chrome (headless) with Playwright. The tests of a collection share a single browser and run in sequence. Each test closes its own tab; at the end the browser and the application process are closed.

Test classes derive from `BrowserTest<TDb>` and open the tab with its `Open`; the tab (`BrowserPage`) keeps the console errors and the POST paths that were sent. Expected console messages are declared with `ExpectConsoleError` (for 409 and 422, `BrowserPage.Conflict409`, `Unprocessable422`; the texts depend on the Chrome version). On a failed test, the screenshot and the Playwright trace are kept as `TestResults/browser/<Namespace.Class.Method>.png/.zip`. The shared helpers are in `ScreenExpect`: `DialogOpen`, `LoadAllOptions` (all slices of the picker), `ColumnCells` (finds the column from its header).

Process safety:
- The application is started inside a small guard shell. If the test process is closed by force (cancellation, hang timeout), the guard closes the application within one second at most. This was measured by killing `testhost` with `kill -9`: none of Chrome, the Playwright driver and the application remained.
- Temporary databases left over from interrupted runs are deleted at the start of the next run (those older than 10 minutes).
- The guard uses `/bin/sh`; it does not work on Windows.

### 9.2 Screen add-ons (`IScreenAddOn`)

A package can plug its own page into the screen layer (the first is `Deedwork.Messaging.Web`: the operator screen for stuck work, described on the Messaging page). The package
registration adds `IScreenAddOn` (`TryAddEnumerable`); the application only writes the package's `Add…` line and wires nothing else.

| Member | What it does |
|---|---|
| `Requests` | The request names the package's pages use. On the package's own addresses they are asked at name level, in the same batched question as the names of the screen model (`ScreenAccess.Allows`). A name that is not asked counts as "allowed", so the names of buttons must be listed here |
| `Menu` | Menu entries (`ScreenMenuItem`: a label produced from the request's services, so it appears in the request's language, an address, the request required for it to be visible). The menu shows only what is allowed; the entry's request is asked on the full page |
| `Screens` | Component names that a custom screen can replace (for example `AppStuckWork`): `Overrides.Named(name)`; the name does not trigger a typo warning at startup |
| `Map(group)` | The package's addresses are attached to the group of `MapDeedworkScreens`: authorization loading, the 403 page for an unauthorized query, the 503 for an external service, and the request language are the same as on the framework's screens |

- **Rendering:** `ScreenResults.Page` (full page or the `#main` fragment; `Ctx` is added; the component itself wraps its content in `Shell`), `ScreenResults.Fragment` (always a fragment, without that context),
  `ScreenResults.NotFound`, `ScreenResults.BadRequest`: the same path as the framework's pages (`Vary: HX-Request`, and the antiforgery token on a full page).
- **Authorization:** the presentation layer does not ask for authorization; the package's addresses run commands and queries only through the single gate (`IApp`).
- **Every page that renders the menu must be in the screens group:** if a page that renders `Shell` (the menu) is attached outside the screens group, authorization
  is not loaded on that request and the menu treats every entry as allowed (for example "Courses" and "Stuck work" for a person who is not signed in). A package that has its own page
  therefore attaches its addresses through the add-on. In the sample application the sign-in pages work the same way (`Auth.Web`: `AuthScreens`; they were attached in a separate group before).
- **Cost (what you do not use, you do not pay):** in an application without an add-on, the names asked, the menu and the addresses do not change. In an application with an add-on, the add-on's names
  are asked only where needed: on the package's own addresses all of them; on any other address, only the menu entries' names on a full page and none
  on a fragment request (the menu is rendered only on a full page). The lists of names are built once at startup (no list per request). Asking all of them on every request added allocation to every fragment
  request in the sample application; with this rule the allocation budget of `TaskAllocationTests` did not change.
- **CSS:** the package's classes are added to the application's Tailwind entry. The NuGet package does not contain the components' source: it copies its class-name list into the project's `obj/deedwork/styles/` folder and the entry adds it with `@source "../obj/deedwork/styles/deedwork-messaging-classes.txt";` ([Getting started](/getting-started), "Styles for screens").

### 9.3 Packages that generate their own screens (batch jobs, `Deedwork.Batch`)

The package's requests are written with the framework's ordinary attributes, and its pages come from the naming rules: there is no add-on (`IScreenAddOn`) and no new component.
The application gives the package's assembly to the screens: `AddDeedworkScreens(typeof(Deedwork.Batch.BatchRequests).Assembly)`. The package's requests are framework requests
(`[assembly: FrameworkAssembly]`): with that line they appear on the screens; in the API they are opened only when `DeedworkApiOptions.Framework` is turned on (it is off by default). Authorization is at the single gate, by request name; hiding in the menu and on the button
is a convenience.

| Screen | Request | Content |
|---|---|---|
| Batches (`/batch`) | `ListBatches` | The batches the person started (module, job, started, status, finished, total). The application's `[Creates("batch")]` commands are the list's "new" buttons (in the sample, "Import students"); when the action ends, the batch's page opens |
| Batch (`/batch/{id}`) | `GetBatch`, tab `ListBatchItems` | Status, counts by status, start and finish; "Cancel" (`CancelBatch`, `When = "Status == Running"`, with confirmation); tab "Items": number, status (filter), reason (in the person's language), value, attempts. The item's data is not shown. Someone else's batch is 404 (for a record filtered by person, the record's existence is not leaked; the refusal text is only for 403) |
| All batches (`/anybatch`) | `ListAllBatches` | Administration: whoever started it (module, started by, job, status, counts); no "new" button |
| Batch, administration (`/anybatch/{id}`) | `GetAnyBatch`, tab `ListAnyBatchItems` | The same page, with the person who started it; "Cancel" (`CancelAnyBatch`) |

- The two pages carry the same Guid with two separate id types (`BatchId` → `batch`, `AnyBatchId` → `anybatch`): the screen a request belongs to follows from the id's type,
  so that the administration's rows do not link to the `/batch/…` page, which filters rows by who started them.
- In an application with several modules, the list called without a module merges the batches of all modules from newest to oldest (the row shows the module's screen name); the page,
  the tab and cancel find the module from the id.
- The page does not refresh itself (no `RefreshWhile`): progress shows when the page is reloaded.

### 9.4 Visual standard

The screens' user is someone who enters data all day: a screen is also used on a phone, the keyboard shows where you are, the text you read is
easy to read, and colour appears only where it carries meaning. The rules are in the framework's style layer (`deedwork.css`, on top of Basecoat;
Basecoat is not changed) and in the components; the application gets them with the style entry line ([Getting started](/getting-started), "Styles for screens"). The old entry line
(`basecoat-vega.css`) still builds but does not get the framework's layer: these rules do not apply and the menu is invisible on a wide screen (the
menu's container is a closed `popover`; the rule that shows it in place on a wide screen is in `deedwork.css`, and the button that opens it exists only on a narrow screen).

**Colour roles.** The interface is neutral; colour comes from content and meaning.

| Role | Variable | Where |
|---|---|---|
| Ink | `--foreground` | Every piece of content you read: table cell, the record's value, list total, the option's description, the empty list message. At least 7:1 against the background |
| Grey | `--muted-foreground` | Only text that says what the data is: the field name on a record, help text, time, step number, the menu's section heading. At least 4.5:1 against the background |
| Brand colour | `--primary`, `--primary-foreground` | The primary button and the focus ring. The application's single colour; neutral by default |
| Error | `--destructive` | Only the invalid field's message (`[role=alert]`) and the control's border; the field's label and the option names stay ink. Colour is not the only sign: the error is also told by the message text and by `aria-invalid` |

A custom screen keeps the same split: data the user reads and acts on is ink and does not get `text-muted-foreground`.

The application's colour is a single variable. It is written in the application's Tailwind entry, after the entry line and **unlayered**
(Basecoat's theme variables are unlayered; a rule inside a layer cannot override them):

```css
:root {
  --primary: oklch(0.45 0.15 250);
  --primary-foreground: oklch(0.98 0 0);
}
```

The primary button and the focus ring come from this colour (`--ring` = `--primary`). The framework does not check the chosen colour: text on
it must be at least 4.5:1, and the colour itself at least 3:1 against the background (the focus ring has this colour too).

**Focus.** On every element focused with the keyboard the ring has the brand colour and is opaque: Basecoat's ring at 50% opacity stayed at 1.5:1 on
a white background (WCAG 2.4.7 and 1.4.11 ask for at least 3:1). Focusable elements without a Basecoat ring (a plain link, a card, `summary`, the
table's scroll region, the skip link) get a 2 px outline. The rule is in Tailwind's `utilities` layer: the application's own
`focus-visible:ring-…` utility still wins.

**Skip to content.** The first element of a full page is the "Skip to content" link (`WebTexts.SkipToContent`): invisible until focused, it
shows at the top left on the first Tab, and Enter moves the focus to the content area (`#main`, `MainArea`). The framework draws it before the
layout: a custom layout (`AppShell`) gets it too, as long as it shows the content inside `MainArea` (the contract, above).

**Phone layout.** No page overflows sideways at any width (down to 320 px); a wide table scrolls in its own box. The menu is drawn once: on
a wide screen it stays in place, on a narrow screen it is hidden and the "Menu" button at the top of the page opens it as a panel from the left.
The container is an HTML `popover`, so no script is needed: Esc, a click outside and the return of the focus come from the browser. When htmx
changes the page, or when the screen becomes wide (a phone turned sideways), `app.js` closes the panel; without JavaScript the panel stays open
and a link opens the full page.

- The part for this behaviour is `ResponsiveMenu`: the menu button and the container; what is put inside it (`ChildContent`) sits in the layout on
  a wide screen and in the panel on a narrow screen. The default layout (`Shell`) uses it.
- **A custom layout (`AppShell`) gets the phone layout only if it uses `ResponsiveMenu`.** It puts the menu (`Navigation`, with the sign-in status
  if needed) inside it. Use it once per page: the button opens the container by a fixed id. The sample application's layout:

```razor
<div class="flex flex-col md:flex-row min-h-screen">
    <aside class="flex flex-col md:w-56 md:shrink-0 md:border-r md:p-4">
        <ResponsiveMenu>
            <Navigation Class="flex flex-col gap-1" />
            @* e.g. the signed-in person and sign out *@
        </ResponsiveMenu>
    </aside>
    <MainArea>@ChildContent</MainArea>
</div>
```

- In a flexible layout the content item carries `min-w-0`: without it a flex item is as wide as its content, the wide table does not scroll in
  its box, and the page widens. The default class of `MainArea` is `flex-1 min-w-0 p-4 md:p-6 max-w-5xl`; a layout that changes its `Class`
  keeps `min-w-0`. The default of `Navigation` gives its width and border only on a wide screen: `md:w-56 md:shrink-0 md:border-r p-4 flex flex-col gap-1`.
- The breakpoint is Tailwind's `md` (48rem by default, 768 px): if the application changes `--breakpoint-md`, the menu follows it. The touch
  target rule (below) and the widening query of `app.js` are fixed at 48rem (a media query cannot read a variable).

**Table container.** The general table (`Table`) is in a scroll container; the container takes the focus, so that it can also be scrolled with
the keyboard, and is a named region (`role="region"`, its name is `Table.Label`; `RowsSlot` gives the list's name). A custom screen that draws its
own table (`AppTable`, `{List}View`) uses `Table` with `Label` or puts its table in the same container:
`<div class="table-container" tabindex="0" role="region" aria-label="…">`. When the container overflows sideways, a short line right after it appears ("The table scrolls sideways →", `[data-scroll-hint]`); it is hidden when it does not overflow (the one observer of `app.js`). A custom screen gets the same behaviour by putting the same line after its container.

**Sizes.**
- No text is smaller than 13 px (the badge and the menu's section heading are 13 px).
- On a touch screen or a narrow screen (`pointer: coarse` or narrower than 48rem) buttons, inputs, selects, text areas, menu and language links
  are at least 44 px high; for a check box or radio button the clickable area, with its label, is 44 px. Icon buttons get only the 44 px height.
  On a desktop with a mouse Basecoat's 36 px stays (the density of a data screen).
- The dialog's title (`h2`) is larger than a field label; the page's title is `h1`.
- A long menu entry wraps inside its own box (it does not run over the menu's edge); an entry is at least 36 px (44 px on touch).

**Forms.** The gap to the next field is at least twice the gap between a label and its own box (the form `gap-6`; in the filter form `gap-y-6`
between rows, `gap-x-3` side by side): which label belongs to which box is read from the spacing. While its request runs, the submit button keeps
its label and the focus (it is not `disabled`), shows a small indicator after its label, and the form is `aria-busy` (`app.js`); with reduced
motion the indicator does not turn. A required field's label carries `*` (not read to a screen reader; the field is already `required`); at the top of
the form "Fields marked * are required." is written once, only when the form shows a required field.

**Motion.** For a user who chose reduced motion (`prefers-reduced-motion: reduce`) transitions and animations take zero time and scrolling is
instant (Basecoat's smooth scrolling is turned off). No appear-on-scroll animation is used, so nothing stays hidden. Frequent surfaces change at
once in every motion setting: a table row has no colour transition and a tab button none; other buttons keep their press transition (150 ms).

**Measuring test.** These rules are measured in the browser: overflow at five widths (1440, 1024, 768, 390, 320, with a wide table probe),
the focus ring's contrast, the skip link, the menu on a phone, text size, the contrast of ink and grey (content is ink), touch targets (touch at 390
and 1024, mouse at 1440), the colours of a form with errors, reduced motion, the contrast of the default brand colour, the dialog's title, a cut-off
control and the hint of a scrolling box (at five widths), the frame of an empty list and its message starting with the list's name, the gap
between form fields, button names (no bare "Next", "Yes", "No" …; a conditional branch is marked), the main work starting on the first
1280 × 800 screen, a menu entry fitting its box, the button names of the open leave confirmation and of the flow screens in the showcase, a required
field's `*` and the form's note, no transition on table rows and tabs without reduced motion, the occupancy bar starting at the heading's edge on
the course page, a tab's loading state (slow and fast answer), the alert with [Try again] on a 500, on a request with no answer and on an outside abort, a second tab press silently aborting the first, and a late answer of the older request (200 or 500) never touching the area, the selected tab or the address. On the book page, a reference to another chapter starting with its column number and the lanes' alternating ground in both themes. The developer tools' pages (catalog, architecture diagram, operation chain, book page) are measured too, in the light and the dark theme:
overflow, a cut-off control and the hint of a scrolling box at five widths, 13 px at the size on screen (also in the diagram's scaled-down drawing),
contrast with the page's own colours, text inside its box in a drawing and readable on its fill, the focus ring. The
measurement is the framework's internal test; it is not offered to consumers in the browser testing package.

**Not taken.** The rules come from the general principles of [taste-skill](https://github.com/Leonxlnx/taste-skill) 2.5.1 (MIT); the ones
specific to a marketing site and the ones that do not fit a data screen were not taken:

| Rule | Why it was not taken |
|---|---|
| 44 px controls on the desktop too | Density on a data screen; WCAG 2.5.8 (AA) asks for 24 px, 44 px is for touch and is applied there |
| All text at 16 px | Tables and dense lists stay smaller; the contrast rule was taken in full |
| No purple or violet | The application's brand colour is its own choice; the default theme has none anyway |
| Button text "verb + object" | The application's button text comes from the command's name; the framework writes no text for it. The framework's own texts (the step button "Next: {step}", the leave confirmation) follow the UI rule book |
| Hero opening, one section per screen, photos, effects, palette and typeface by business type | Specific to a marketing page; they spoil a data screen |
| Dark page | Out of scope: the `.dark` variables were fixed for the ring, there is no switch that turns it on |
| Gate script and a hook that runs at every finish | Replaced by the browser test above |
| No horizontal scrolling at all | Taken in adapted form: the page does not scroll, a wide table scrolls in its own box |

### 9.5 Interface rulebook

How the screens look and behave is bound to an interface rulebook: a general book with rule ids (names and text, one leading action, spacing and
visibility, screen states, feedback and trust, box-and-arrow drawings; severities blocking, should fix, note) and its annex adapted to the
framework (widths 390 and 1280 px, the decisions on its conflicts with this document, the exceptions written into the annex). What is shown (which
screen, field, button) stays in this document; if a rule requires changing it, this document changes first. If the annex and the book conflict,
the annex wins.

**Gate.** A change to a screen is checked before it is merged into the main branch. The automatic part is the browser measurement in section 9.4:
once a rule is bound to a measurement, a regression stops the merge whatever its severity. The rules not yet bound to a measurement are reviewed
with the screen's narrow and wide captures and its accessibility tree; a blocking violation that the change brings stops the merge. Behaviour
rules (focus, lost input, feedback time) are not "passed" from a capture; they are probed in the browser. The violations that exist today are an
owned debt list, closed in order, and do not stop a new change.

## 10. The sample application's screens

What the naming rules and attributes turn into in an application (the annotated source, the screens that result, the actual HTML output)
is in the sample application's own documentation. The course and student
examples in this document come from there as well.

Working examples of the user flows (section 6.1) are in the showcase sample (no sign-in; book an appointment, create a return
request, shopping). Start it by running the showcase's web project; the flows are in the menu.

## 11. Decisions

When a decision changes, the old one is not deleted: the new decision is written, and the old one and the reason for the change move to the "Superseded decision and reason" column, with evidence where there is any.
All decisions were made while this document was being written.

| Topic | Decision | Date | Superseded decision and reason |
|---|---|---|---|
| Screen path | **htmx + HTML generated on the server.** No description is sent to the browser. Reason: not everything loads at once, it fits the slice structure, the front end knows no screen logic, and the static checks are defined once, in C# (the browser only evaluates what the server writes into the page) | | First a single JSON description + React, then a JSON description per screen + React + JSON Schema. Reason: everything loaded at once and the front end knew screen logic (see "Options considered and not chosen"). |
| Button visibility | The server evaluates the `When` condition while rendering; if the condition is false, the button is not put into the HTML. | | "The front end evaluates the `When` condition" (the JSON description path). Reason: once the screen path moved to htmx, the front end does not know conditions; the button is rendered on the server. Evidence: `ScreensTests` checks that the server puts the button in or leaves it out according to the condition. |
| Static checks | Every check that can be done with the data alone is written once as an attribute. Single-field checks run in the browser as HTML5 attributes, multi-field checks with `checks.js`; on the server they run in C#. A shared example test that runs with Jint proves the two evaluators agree (section 4.2) | | — |
| Status codes | A static check error is `400` (something the client could have prevented), a business rule rejection is `422`, a conflict is `409` (a situation the client could not know) | | — |
| HTML generation | Razor components, on the server only (`RazorComponentResult`) | | — |
| Style | Tailwind v4 (single-file compiler) + Basecoat | | — |
| htmx version | 4.0.0, the exact version pinned. Note: on npm the default (`latest`) tag was still 2.0.11 on the day of verification; 4.0.0 is on the `next` tag. Because this is a new project, 4 was chosen to avoid the cost of a 2→4 migration | | — |
| JSON API | A separate package `Deedwork.Api`: a thin layer over the single gate; an empty list is `200` + an empty array | | "None for now; if added, an empty list is `204`". Why it changed: the API arrived later; the decision to return an empty list as `204` was not carried out there, and in the code an empty list is `200` + an empty array (`ApiReplies`). The reason is not recorded. |
| Empty result (screens) | `200` + "No records". `404` is only for a record requested by id and not found, and for an undefined address | | Proposed: `204` when a search result is empty. Why it changed: on an HTML screen `204` makes htmx leave the area unchanged, so the user would not see "No records". In the JSON API `204` answers a command that returns no value; an empty list there gets a normal response with an empty array (row "JSON API"). |
| Antiforgery | On. The token is sent with `hx-headers:inherited` | | — |
| Ids | Strongly typed (`IId<TSelf, TValue>`), a hand-written one-line `record struct`; no extra library. Always generated by the system; Guid7 by default. If a feature writes its own `IIdProvider<TId>`, `AddDeedworkCore` finds it; tests select with `AddDeedworkIdProvider` (section 4.3) | | The id was text the user typed (course "c1", student "s1"). Reason: an id should not be assigned or changed by the user; readable values became a separate business field (course code, student number). |
| Event id | The event record's id is a Guid7 generated by the application and strictly increasing in write order (`EventLogId`, section 4.3) | | A sequence number given by the database. Reason: the persistence layer can change, and the database should generate no value; the order is kept by forcing each id to be greater than the last one (measured: Guid7 does not increase within the same millisecond). |
| Value generated by the database | None: ids, order and time are generated in the application; a test checks it | | — |
| .NET version | .NET 10 (LTS). Moved because .NET 8 support ends on 10 November 2026 and for `Guid.CreateVersion7()` | | — |
| Projects | The framework is a set of packages (`Deedwork.Core`, which does not depend on the web, `Deedwork.Core.Web`, the provider packages and the optional packages: messaging, cache, developer tools, test packages); the sample application has two modules that do not know each other (Enrolment, Auth), a neutral contract, and a host that combines and publishes the two; the framework's tests do not depend on this sample application (the tree in the README) | | Earlier: the sample was a single Enrolment project (library, web, console). Reason for the change: the sign-in and authorization module Auth was added and Enrolment must not know it; the host combines the two modules, and the console demo was removed. Before that: `Deedwork.Core`, `Deedwork.Core.Web`, `Deedwork.Api` and the console demo in the same project. Reason: to separate the framework from the sample; the framework's tests should not depend on the sample. |
| Missing label (in the default language) | An error in tests, a warning at runtime | | — |
| `AvailableCourses` tab | Stays on the student page | | — |
| Form prefill | Supported: a command can declare a source query, and its edit form then opens with the record's current values | | "Not in v1". Why it changed: the feature was added later; the reason is not recorded. |
| Interface rulebook | How the screens look and behave is bound to an interface rulebook with rule ids and its framework annex; a gated rule: a regression of a rule bound to a measurement and a blocking violation that the change brings stop the merge, today's violations are owned debt (section 9.5) | 2026-11-22 | — |
| Closing the dialog | A changed form does not close on a click outside, Esc, "Cancel" or Back; a warning line inside the dialog (section 5) | 2026-11-23 | "Closes on a click outside and is emptied when it closes" (review 2026-10-28 E6; the ban on inline event handlers is kept). Why: what was entered was lost (UI rule book) |
| Confirmation text | `Confirm` is written inside the dialog or the button's popover; the browser's confirmation window is not opened | 2026-11-23 | The browser's `confirm()` window (`hx-confirm`), on top of the open dialog. Why: a window on top of a window |
| Empty table | The column headings stay, "No records." is inside the table | 2026-11-23 | "No records." instead of the table (2026-10-17). Why: an empty list lost its frame (HAL-02) |
| Selected tab | In the page's address (`?tab=`); reload and Back return to the same tab; a tab refused at record level shows the refusal only in the tab area | 2026-11-23 | "A tab has no address of its own" (2026-10-17). Why: reload and Back went back to the first tab (UI rule book) |
| Empty list message and empty home page | The message names the list ("Students: no records."); a home page without entries says what is going on and the way (a sign-in link, or ask the administrator) | 2026-11-23 | The same "No records." everywhere; only a heading on an empty home page. Why: what was empty and the next action were not said (UI rule book) |
| Step button | "Next: {the next step's name}"; in a flow whose next screen depends on a condition "Next" (marked as a branch) | 2026-11-23 | "Next". Why: the button did not name its result (UI rule book) |
| Form spacing and the working button | The gap between fields ≥ 2 × the gap inside a field; while a request runs an indicator on the button, the form `aria-busy`, no `disabled` | 2026-11-23 | The form `gap-4`, a button without an indicator. Why: which field a label belonged to was unclear; the working button gave no feedback (UI rule book) |
| Refusal and not-found texts | 403: what happened and who grants access; a sign-in link for a visitor who has not signed in (`SignInPath`); 404: an undefined address and a missing record get different sentences, with a home link | 2026-11-23 | "You are not allowed to see this page." / "The record you are looking for does not exist." Why: the way out was not said (HAL-05, AD-03) |
| The record's title | The field marked `[Title]` (in the detail and the row); otherwise the first readable field. The title is not repeated on the card; at build time DW068 (placement) and DW069 (a title that looks like a code, information) | 2026-11-24 | "The page title is the first readable field of the detail". Why: the student's title was the number ("Student u06H09DS8Y1Y7N5J"; rule book AD-01) |
| Required field and the option's extra columns | `*` in a required field's label, a note once at the top of the form; an option's extra columns under the name on a second line, as values (yes/no with its label); no placeholder in the picker's search box | 2026-11-24 | Required fields unmarked; "Label: value" on the name's line; the placeholder "Search". Why: rule book AD-11, AD-04, AD-10 |
| Motion on frequent surfaces | A table row and a tab change at once in every motion setting; other buttons keep their press transition | 2026-11-24 | Transitions were zero only with reduced motion. Why: the rule book (no motion on frequent surfaces) |
| Loading and failing tabs and lists | While loading `aria-busy`, after 300 ms dimmed content + "Loading…"; on a 4xx/5xx (except 503 and a refusal drawn in place), on a request with no answer and on an outside abort the framework's alert + [Try again]; the area's latest request wins | 2026-11-24 | Nothing changed while loading; the raw body of a failed answer was put into the tab; a request with no answer left the area without a message; a late answer of an older tab request was drawn under the other tab's address. Why: the rule book's edge cases (user decision, from a mockup); the selected tab in the address |

**Options considered and not chosen.**

| Option | Why it was not chosen |
|---|---|
| A single JSON description + React | Everything loaded at once, and it went against the slice structure |
| A JSON description per screen + React + JSON Schema/AJV | The front end knew screen logic. Static checks ran in two separate libraries; multi-field checks needed two separate implementations |
| JSON Forms | It covers only forms. There is no shadcn component set. It offers no standard for multi-field checks either (AJV `$data` and JsonSchema.Net `data` are not interchangeable) |
| Zod | Its main strength is deriving types from schemas written in TypeScript; here the source of the schema is C#. Converting from JSON Schema at runtime (`z.fromJSONSchema`) is marked experimental |
| Generating TypeScript at build time | It required publishing the front end on every command change, risked version mismatch, and did not solve the front end knowing screen logic |

## 12. Release notes

They are in [Changelog](/changelog) in the root directory (they were in this section before).
