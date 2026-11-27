---
name: "deedwork-diagnostics"
description: "Use when the build reports a Deedwork diagnostic (DW001-DW069) or the app stops with a Deedwork startup error. For each: what it wants, the right fix, and the wrong fix (usually suppressing it). Startup errors: CoreStartupException, ScreenModelException, MessagingStartupException, SchemaNotReadyException. Covers the core analyzers and the caching analyzers."
when_to_use: "Any error or warning whose id starts with DW, or a startup exception from the framework."
metadata:
  author: "Deedwork"
  tags: "roslyn analyzers, diagnostics, startup errors, dotnet, deedwork"
---

# Deedwork diagnostics: what each code wants

Deedwork checks at build time everything that the source code can prove (analyzers in `Deedwork.Core.Analyzers` and `Deedwork.Caching.Analyzers`,
attached automatically to every project that references `Deedwork.Core` / `Deedwork.Caching`). Startup checks
only what the build cannot see (DI registrations, the EF model, settings).

## General rules

- **Fix the code, not the diagnostic.** Suppressing (`#pragma warning disable`, `[SuppressMessage]`, `<NoWarn>`, `.editorconfig` severity
  `none`) is the wrong fix in almost every row below; the startup does not check again what the build checked, so a silenced rule ships
  broken behaviour.
- The only accepted suppression is a **narrow** `#pragma warning disable DWxxx` / `restore` pair **with the reason on the line**, where the
  row below says so (e.g. a lookup protected by a unique index).
- `DW008` and `DW063` are off by default; projects enable them in `.editorconfig` (`dotnet_diagnostic.DW008.severity = warning`). `DW019` is an
  error by default.
- `<DeedworkAnalyzers>false</DeedworkAnalyzers>` turns all of this off; a hosted app containing handlers from such an assembly refuses to start.
  Never use it to get a build through.

## Table

| Code | Severity | What it wants | Right fix | Wrong fix |
|---|---|---|---|---|
| `DW001` | Error | A record's key is an id type | `XId : IId<XId, Guid>` key (see [the id type](https://deedwork.github.io/reference#the-id-type-in-one-line-short-form)); parts of a record are `[Owned]`/`[ComplexType]`, keyless `[Keyless]` | `int`/`Guid`/`string` key with suppression |
| `DW002` | Error | An event carries the id of every record it creates (`Create`) or changes (`Apply`) | Add the id field (`BookId BookId`) to the event | Load the record elsewhere and write it in the handler |
| `DW003` | Error | That id is not nullable | `BookId`, not `BookId?` | Default value to dodge null |
| `DW004` | Error | Business code (handlers, events, subscribers, rules) does not read `[OutsideEvents]` tables | Model the data as a real record changed by events | Reading it through raw SQL |
| `DW005` | Warning | An untracked read in a rule (projection, `Count`, `Any`, `AsNoTracking`, framework or keyless table) is guarded | `await db.DependsOn(id, ct)` before it in the same slice, or load tracked records | Suppress; justified `#pragma` only when the read is not a basis for the decision |
| `DW006` | Error | EF lookups are interceptable | `await db.X.FindAsync([id], ct)` | Sync `Find`, `FindAsync` as a method group |
| `DW007` | Info | Request/event/subscriber types are nameable from generated code | Make the type non-private, non-file-local, non-open-generic | Ignore it (the catalog misses the type) |
| `DW008` | Off (Warning) | `Apply`/`Create` only map event fields | Compute in the rule, add a field to the event, assign it | Add a helper method or `if` in `Apply` |
| `DW009` | Error | `Create()` does not return a part of a record; a part parameter's `[PartKey]` is in the event | Event changes the owner; add the key field (`int LineNo`) | Give the part its own id just to silence it |
| `DW010` | Error | An id contract names its own type | `struct BookId : IId<BookId, Guid>` | `IId<OtherId, Guid>` |
| `DW011` | Error | A `partial` id can be completed | `readonly partial record struct XId(Guid Value)`, containing types `partial`, no alias, not `file` | Write half the members by hand |
| `DW012` | Warning | At most 10 events from the input per command | Split the command, use a batch (`Decision.Batch`), or, for work sized by stored data, use follow-up work | Raise `DeedworkAnalyzerMaxEvents`; justified `#pragma` only when the count is provably ≤ 10 |
| `DW013` | Error | A cached handler/personalizer takes only person-independent services | `VaryBy` resolver; handler takes the key value | Inject `ICurrentUser` and suppress (one person's data to another) |
| `DW014` | Error | Command handlers, subscribers and slices do not call cached queries | Read from `db` in the slice | Suppress without re-reading (justified narrow `#pragma` + re-read only for a preview) |
| `DW015` | Error | A cached query's dependencies are known and change by events | `[Cached(DependsOn = [typeof(X)])]`; do not cache event-log/outside-events reads | Long `Ttl` instead |
| `DW016` | Error | Cached results, keys and inputs are immutable; key collections are `KeySet<T>` | `record` + `init`, `IReadOnlyList<T>`, `KeySet<T>` | `List<T>`/arrays/setters |
| `DW017` | Error | Cache definitions fit (resolver, personalizer row/key, `Apply` not writing id/version) | Match the types; return a full row | Suppress |
| `DW018` | Error | Personalized values are not used in `OrderBy`/`Where` | Put the value in the key (`VaryBy`) or a read model | Sort in memory after paging |
| `DW019` | Error | Rejections are named (the scenario coverage check and the book see only named rules) | `static readonly Rule X = new("…")`; `Decision.Reject(X)` | `Decision.Reject("…")`; turning it off except in a project that tests unnamed rejections themselves |
| `DW020` | Error | `new Rule(…)` is a static field/property initializer (or gives `Code:`) | Move it to a static field | Create rules inside methods |
| `DW021` | Error | Static check attributes are valid (type fits, JS-compatible `[Pattern]`, `Min ≤ Max`, parsable `[Check]`) | Fix the attribute; pattern without `.`, `\d`, `\w`, `^`, `$` | Move the check into the rule |
| `DW022` | Error | A `VersionedDbContext` overriding `OnConfiguring` calls `base.OnConfiguring` | Call it | Remove the override's base call |
| `DW023` | Error | List sort keys are `string`, `int`, `long`, `DateTime` or comparable ids | Sort by a stored, supported key (add an order column) | Sort in memory |
| `DW024` | Error | Stored type names fit their columns (follow-up/batch item 200, wait condition 300) | Shorter name or `[StoredName("…")]` | Suppress |
| `DW025` | Error | A command's named rules have distinct codes | Rename the field or give `Code:` | Suppress |
| `DW026` | Error | Screen attributes are valid on one type (`[Page]` id param, `<Entity>Id` name, `When`, `[Creates]` not taking the id, `[Pick]` list…) | Fix per ui-standard section 8 | Remove `[Page]` and hand-write the page |
| `DW027` | Error | Messaging attributes are valid (`[Published]` on events, `[Subscriber]` with `IReceive<T>`, `[MessageType]`, no `deedwork.` prefix) | Fix the attribute | Suppress |
| `DW028` | Error | Event shape (one `Apply`/`Create`, parameterless `Create` returning a record, no `[OutsideEvents]` table, `[EventName]`, `[SystemOnly]` only on commands, `[OutsideEvents]` with reason) | Fix the event | Suppress |
| `DW029` | Error | Assembly-wide screen rules (one `[Page]` per entity key, `When` fields exist, `[Creates]` returns the new id) | Fix the duplicate / field / return type | Suppress |
| `DW030` | Error | Two events are not published with the same name and version | Rename or bump `Version` | Suppress |
| `DW031` | Error | Two events in an assembly do not share a name | Rename one or `[EventName("…")]` | Suppress |
| `DW032` | Warning | Host requests can be exposed by the API (nameable, URL-readable parameters, no `page`/`size`/`after` parameter) | Rename the parameter / make the type public | Suppress |
| `DW033` | Error | Every app text has a translation in each declared language | Add the key to `texts.{lang}.json`; partial languages via `<DeedworkPartialLanguages>` | Delete the language |
| `DW034` | Error | Placeholders match between template and parameters/translation | Same `{name}`s on both sides | Suppress |
| `DW035` | Error | No orphan translation | Delete the key or restore the text | Suppress |
| `DW036` | Error | Translation file is a flat JSON object, no duplicate or empty values, one file per language | Fix the file | Suppress |
| `DW037` | Error | Text classes are `partial`, `[Text]` on valid members, no reserved names | Fix the class | Suppress |
| `DW038` | Warning | Rejection/`Skip`/`Defer` texts are constant templates in a multi-language project | `new Rule("… {x} …")` + `Decision.Reject(rule, ("x", v))` | String interpolation |
| `DW039` | Error | Template placeholders equal the given value names | Pass every `("name", value)` | Leave `{name}` unfilled |
| `DW040` | Error | One `[StoredName]` per class | Choose a unique name | Suppress |
| `DW041` | Warning | Telemetry subscription by package, not by name | `tracing.AddDeedwork()`, `metrics.AddDeedwork(o => o.Off(…))` (`Deedwork.OpenTelemetry`) | `AddSource("Deedwork.*")` |
| `DW042` | Error | Messaging registrations name publications/notices (`[Published]`, `[MessageType]`) | Pass the right types | Suppress |
| `DW043` | Error | User-flow definition shape (accepted `Define` syntax, `[UserFlow]`, screen names, one `Start`) | Fix the flow per ui-standard 6.1 | Suppress |
| `DW044` | Error | User-flow types and edges fit (screen request kind, form fields, `When`, `Rejected(rule)`) | Fix the flow | Suppress |
| `DW045` | Error | User-flow graph: every screen reachable and leads somewhere; required inputs filled on every path | Add the missing edge/value | Suppress |
| `DW046` | Error | `[Secret]` values are not needed on another flow screen | Ask for the secret on the screen that uses it | Remove `[Secret]` |
| `DW047` | Error | `[ExternalSource]` has `TimeoutSeconds > 0` | Set a timeout | Huge timeout to silence |
| `DW048` | Warning | External reads get the caller's token | Pass `ct` | `CancellationToken.None` |
| `DW049` | Error | External source definition is valid (implements `IExternalSource<,>`, not abstract/generic, `Retries` 0/1, `Transient` exception types) | Fix the class/attribute | Suppress |
| `DW050` | Error | Constructors take `IExternalSource<TKey, TValue>`, not the source class | Inject the interface | Suppress (only test rigs that build the class by hand, with reason) |
| `DW051` | Warning | A conditional lookup (`FirstOrDefault`/`SingleOrDefault`/`LastOrDefault`) in a rule is guarded | `await db.DependsOn(id, ct)` first | Suppress; justified narrow `#pragma` only when a unique index protects it |
| `DW052` | Error | External source names are unique in an assembly | Rename one | Suppress |
| `DW053` | Error | Id-keyed records have `public long Version { get; set; }` | Add it | Suppress (updates get lost silently) |
| `DW054` | Error | Framework projects only: public registration methods are `AddDeedwork…`/`MapDeedwork…`, options types (not screen components) `Deedwork…` | Rename (framework authors) | Suppress |
| `DW055` | Error | `[Prefill]` is valid (single-id `IQuery<T?>` source with `long Version`, matching names and types) | Fix the source query or field names | Fill the form by hand |
| `DW056` | Error | `[Audited]` only on queries | Move it to the query | Suppress |
| `DW057` | Error | `[View]`/`[MenuList]` are valid (filter names/values, optional params, row has id and a title) | Fix per ui-standard 4.4 | Suppress |
| `DW058` | Error | A `[View]` list is some `[Page]`'s main list; a `[MenuList]` row's entity has a `[Page]` in the assembly | Add/point to the `[Page]` | Suppress |
| `DW059` | Error | Batch items are one concrete class (not interface/record struct/collection expression), not `[SystemOnly]`, handled in the starter's module | `List<X>` of a concrete record; same module | Suppress |
| `DW060` | Error | A cached query's `Ttl` is not negative (seconds; `0` = the default lifetime) | `[Cached(Ttl = 300)]` or omit it | Suppress (the lifetime silently becomes the default) |
| `DW061` | Error | Handlers and `CommandPipeline<>` are used only behind the gate (`IApp`): not requested (constructor, `[Inject]`/`@inject`, service provider) or called (`Handle`, `Execute`) from other code | Run the request with `IApp`. Allowed: a wrapper implementing every handler interface of what it wraps; a command or notice handler's own pipeline (with its nested types and lambdas). Test and framework projects are exempt | Only with a justified `#pragma warning disable DW061` |
| `DW062` | Error | A book chapter is well formed: `[Chapter("…")]` on a class deriving `Chapter`; `Define` has only `c.Record<…>()`, `c.Step<…>()`, `c.Flow<…>()` statements; a step is a command or query (not a notice), once; `After` is another chapter and the chain does not loop; `Record<T>`'s `T` is a record with a process readable from code (an event assigns its status field a constant, an action's `When` uses it); a `Step<X>` is not already covered by the chapter's `Record<>` | Fix the definition; use `Step<…>` for requests without a process; drop a step the record already covers | Suppress (a flawed chapter is left out of the book) |
| `DW063` | Off (Warning) | Every command and query handled in the assembly is in one of its chapters (`Step<…>`, or covered by a `Record<…>`) | Add it to the chapter whose story it belongs to | Add a meaningless chapter just to silence it |
| `DW064` | Warning | A test project that sets up a test application (`TestApp<TDb>.Start`) and references an assembly with named rules has scenarios | Write the module's scenarios (`Scenarios`, skill `deedwork-testing`); `[assembly: NoScenarioCoverage("reason")]` waives the whole project and is not for a module's test project | A project-level waiver in a module's test project |
| `DW065` | Warning | Every (command, named rule) pair of an application the test project covers (a scenario runs one of its commands or receives one of its subscribers' notices) has a scenario rejected with that rule; every subscriber branch (run a command, skip or defer with a reason) has a receive scenario that shows it (same notice, same command or same reason template) | Write the scenario: `.When(who, new Command(…)).Rejected(RuleClass.Rule)`; if the rule's example is on another command, `[assembly: ScenarioWaiver(typeof(Command), typeof(RuleClass), nameof(RuleClass.Rule), exampleOn: typeof(Other))]`; make an inaccessible rule field public. For a branch, a `ReceiveScenarios` scenario: `.When(new Notice(…)).Runs(new Command(…))`, `.Skips("reason template", ("name", value))` or `.Defers(…)` | Suppress it, or waive a pair whose example exists nowhere |
| `DW066` | Error | Scenario declarations are consistent: the rejected rule is one of the command's, a waiver names an existing pair and an `exampleOn` command that has the rejected scenario, `NoScenarioCoverage` has a reason and no scenarios beside it, one runner (`ScenarioTests<TDb>`) per assembly, `Forbidden()` only with a `Checked` runner, the readable form (`When(who, request)` with a concretely typed request, directly followed by `Rejected(RuleClass.Field)`); a receive scenario's outcome is one of the notice's subscriber branches, in the readable form (`When(notice)` with a concretely typed notice, directly followed by `Runs(command)` with a concretely typed command, or `Skips`/`Defers` with a constant reason template). When the generator could not follow where a subscriber's reaction comes from (a method of another assembly that can build reactions, an abstract, virtual or interface member, a field or property, a constructor parameter, beyond its depth, an inherited `Receive`), the branch list may be incomplete and "not one of the branches" is reported as a warning naming what was not followed | Fix the declaration; for the warning, check the scenario against the subscriber: if it is right, build the reaction in `Receive` or a method of the same assembly (or suppress the warning there) | Suppress the error, or rewrite a correct scenario to match the known branches |
| `DW067` | Warning | In an assembly with chapters every request handled there and every event declared there has a display name, so the book does not show code names (`EnrolMember`, `AppliedToCourse`): a request by `[Page]`, `[Label]`, `[Task]` or a single `[Action]`, an event by `[Label]` (translated in `texts.{language}.json` like any label). An assembly without chapters is not looked at | Add `[Label("…")]` with a name a non-developer reads, and its translations | Suppress it, or use the type name as the label |
| `DW068` | Error | The record's title (`[Title]`) is in a valid place: at most one per detail result or list row, and not on an id, `[Hidden]`, `[Secret]` or list field | Keep one `[Title]`, on the readable field that names the record (a full name, a title) | Suppress it (the model then takes the first `[Title]`, wherever it is) |
| `DW069` | Info | A `[Page]` detail result or a list row with an id has no `[Title]`, its first readable field's name ends in `Number`, `No`, `Code` or `Kod`, and another text field exists: the page heading probably shows a code instead of a name | Add a readable title field marked `[Title]` (for example `[Title] string FullName`), or put `[Title]` on the code itself when the code is the record's name (an order number) | Reorder the fields only to hide it |

## Other codes

Not analyzer rules, but codes the compiler or the IDE shows with the same link scheme (`https://deedwork.github.io/rules/<CODE>`).

| Code | Kind | What it means | What to do |
|---|---|---|---|
| `DWS001` | Suppressor | The "unused parameter" hint (`IDE0060`) is hidden on an event's `Apply`/`Create` parameter: the framework loads that record from the id in the event and protects its version | Nothing; keep the parameter even if the body does not use it |
| `DWEXP001` | Experimental API | Remote messaging (`Deedwork.Messaging.Http` delivery, `Deedwork.Messaging.RabbitMq`, remote recipients and senders): the contract can still change | Opt in with `<NoWarn>$(NoWarn);DWEXP001</NoWarn>`; expect changes on upgrade |
| `DWEXP002` | Experimental API | User flows (`[UserFlow]`, `UserFlowBuilder`): the contract can still change | Opt in with `<NoWarn>$(NoWarn);DWEXP002</NoWarn>`; expect changes on upgrade |

## Startup errors

- `CoreStartupException` (collects all): two handlers for a request, id provider problems, event name clash across modules, EF-model checks
  from `UseDeedworkModel` (event ids, keys, versions), follow-up work without an inbox.
- "…the framework's provider support is not registered": add the provider line `AddDeedworkSqlite()` / `AddDeedworkPostgreSql()`.
- `ScreenModelException`: screen problems across assemblies (unknown entity, picker without a readable column, id field without a `[Page]`).
- `MessagingStartupException` / `MessagingConfigurationException`: registrations the build cannot see.
- `SchemaNotReadyException`: migrations missing or not applied; the message prints the commands to run.

The message says what to do; do the fix it names.

## Read more

- [Anatomy of a slice](https://deedwork.github.io/reference#anatomy-of-a-slice): the "Build-time checks" table (DW001-DW059 and DW061-DW069 in detail)
- [The application's book](https://deedwork.github.io/book): chapters (DW062, DW063, DW067), scenarios and their coverage check (DW064-DW066), named rules (DW019)
- [Analyzer and startup check](https://deedwork.github.io/caching#analyzer-and-startup-check) (DW013-DW018, DW060)
- [8. Definition checks: at build time, the rest at startup](https://deedwork.github.io/ui-standard#8-definition-checks-at-build-time-the-rest-at-startup) (screens and flows)
