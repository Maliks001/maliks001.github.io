# Telemetry: name dictionary and rules

The framework produces traces, metrics, and log events compatible with OpenTelemetry. The core and the add-ons use only .NET's own tools
(`ActivitySource`, `Meter`, `ILogger`); only the connection package `Deedwork.OpenTelemetry` is tied to OpenTelemetry. The application subscribes
by type, not by name:

```csharp
builder.Services.AddOpenTelemetry()
    .WithTracing(t => t.AddDeedwork().AddAspNetCoreInstrumentation())
    .WithMetrics(m => m.AddDeedwork().AddAspNetCoreInstrumentation());
```

**Default: everything is on.** `AddDeedwork()` subscribes to the sources and meters of every registered Deedwork package. Each package adds its own telemetry definition
(`DeedworkTelemetryDefinition`: source, meter, and measurement names) in its own registration (`AddDeedworkCore`, `AddDeedworkCaching` …); the connection package knows no name,
it reads the definitions when the provider is built (OpenTelemetry's deferred builder: `AddDeedwork` can also be written before the registrations). If it
finds no definition, building the provider fails with an error (a provider built outside the application's services, e.g. `Sdk.CreateMeterProviderBuilder()`, or an application without `AddDeedworkCore`),
instead of silently subscribing to nothing. A new measurement or add-on
does not change the connection. Two tests guarantee this: every framework package that creates a meter or a source registers its definition (`RepositoryTests.TelemetryDefinitionsRegistered`,
from the source code, all packages); with the core, caching, and messaging on, every meter, measurement, and source created at runtime is in a definition
(`OpenTelemetryTests.EveryInstrumentDefined`).

**Turning off is typed:** a single measurement or a whole package.

```csharp
.WithMetrics(m => m.AddDeedwork(o =>
{
    o.Off(DeedworkCachingTelemetry.All);                 // all caching metrics: its meter is never subscribed to
    o.Off(DeedworkTelemetry.Metrics.QueryDuration);      // single measurement: dropped with a view (MetricStreamConfiguration.Drop)
}))
```

Handles: package `DeedworkTelemetry.All`, `DeedworkCachingTelemetry.All`, `DeedworkExternalTelemetry.All`; measurement `DeedworkTelemetry.Metrics.CommandDuration` / `QueryDuration` / `EventsAppended`,
`DeedworkCachingTelemetry.Metrics.Lookup` / `Eviction` / `EntryCount` / `StoreError`. The messaging and batch packages have the same kind of handle (see their sections). **A turned-off measurement has no cost:** nobody listens
(`Instrument.Enabled` is false), the framework's measurement path returns after a single field read, no tag is built; the function of an observed gauge is not called. In a benchmark
(Release, a command that does no work, run through the single gate, the one entry point every command and query passes through), the time without a provider, with the measurement off, and with the package off is the same
within noise; with the measurement on it is clearly higher. A test pins the allocation (`OpenTelemetryTests.OffCostsNothing`): without a provider, with the measurement off, and with the package off,
all three equal the single gate's constant (`HotPathAllocationTests.GatewayBytes`: Release 752, Debug 1272); the on case is only printed. There is no turning off for traces, per package or per record: the core, messaging, and batch write to one source
(`Deedwork.Core`) and the external-sources package has its own (see its section); the only way to turn traces off is not writing `t.AddDeedwork()`.

**Do not subscribe by name (DW041, warning):** in host code, an `AddMeter` / `AddSource` with a literal text starting with "Deedwork." (written out, `const`,
`"Deedwork.*"`) gives an analyzer warning and suggests `AddDeedwork()`: a subscription by name misses a package's new meter, and turning off would also have to be written by name.

The sample application's full wiring is in its host's telemetry file (service name `host-web`). To see it with Aspire: README → "Running with Aspire".

**If there is no exporter, do not set up the provider.** An installed trace provider listens to the source even if it has nowhere to send: every command builds a full trace record
(display name, tags) and throws it away, and the framework's "no listener, no work" path does not run (tried, OpenTelemetry 1.20). The sample sets up the whole `AddOpenTelemetry()`
block (including the log provider) only when an endpoint (`OTEL_EXPORTER_OTLP_ENDPOINT`) is given or the Telemetry:Enabled setting is on (for example, a test that adds its own exporter).

**Names are an external API.** Changing a name breaks the dashboards and alarms of those who use it; the release note says "breaking".
The single source of the core's names is the `DeedworkTelemetry` class; tests (`TelemetryTests.NamesPinned`) pin the values. The packages' names are in their own
classes (caching: `DeedworkCachingTelemetry`); the 7xxx numbers of messaging are in the attributes of its log methods (below).

## Traces

Source: `Deedwork.Core` (version: `DeedworkTelemetry.Version`, separate from the package version; it increases when a name or tag changes, currently 3.0.0: the `prepare` stage was removed; in 2.1.0 `unavailable` was added to the stage). The core's records are of kind `Internal`, messaging's processing record is of kind `Consumer`. The operation name
is fixed; the display name also carries the type (`deedwork.command DefineCourse`), so it reads well on the dashboard while the number of distinct values stays bounded by the code.

| Trace record | When | Tags | Error marker |
|---|---|---|---|
| `deedwork.command` | When a command or notice (`app.Accept`) enters the single gate, until its result returns | `deedwork.command.type` (for a notice, the contract's name), `deedwork.outcome` (`ok` / `invalid` / `rejected` / `conflict` / `forbidden` / `unavailable` / `cancelled` / `error`; `unavailable`: the expected answer did not come (an external service did not respond, `TimeoutException`, `OperationCanceledException` while the caller's signal was not canceled), not an error), when a named rule rejects, `deedwork.rule` (the rule's code, e.g. `HasSeat`; absent for an unnamed rejection, never the message) | Only on an unexpected exception: status `Error`, `error.type` = the exception's full type name, and an `exception` event (only `exception.type`, `exception.stacktrace`). The description and the exception message are not written. |
| `deedwork.pipeline.stage` | Under the command, in order: `authorize`, `validate`, `decide` (outside the transaction; the external source is read here; if record-level authorization is asked for an external read, an `authorize_records` stage runs inside it, and the result of decide is `forbidden` if authorization is refused), `apply` (the transaction opens here; waiting for the write lock in SQLite is included in this stage's duration), `authorize_records` (only with a non-default authorization policy), `append`, `persist` | `deedwork.pipeline.stage.name`, `deedwork.pipeline.stage.result` (`ok` / `invalid` / `rejected` / `conflict` / `forbidden` / `unavailable` / `cancelled` / `error`); if `validate` does not pass, `deedwork.invalid.fields` (the field **names**); for `append`, `deedwork.event.count` | If an unexpected exception occurs in a stage, the stage is also `Error` + `error.type` + `deedwork.outcome=error`; only if the caller's signal was canceled is the stage `cancelled`, and if the expected answer did not come, `unavailable` (neither has an error marker) |
| `deedwork.query` | When a detail query or a list page is requested (the list is lazy: it is not opened until a page is requested) | `deedwork.query.type`, `deedwork.outcome`, for a detail `deedwork.query.found`, for a list `deedwork.page.kind` (`numbered` / `cursor`) and `deedwork.page.size` | Only on an unexpected exception (as with the command) |
| `deedwork.message.process` (`Consumer`; `Deedwork.Messaging`) | When the inbox takes a message (lease, the subscriber's reaction, its command, writing the result; follow-up work steps too), the display name with the message's type (`deedwork.message.process com.example.billing.FeePaid.v1`). It is a **link** to the sender's trace, not a parent record: see below | `messaging.system` (`deedwork`), `messaging.operation.type` and `messaging.operation.name` (`process`), `messaging.destination.name` (the message's type; for follow-up work, the command's registered name), `messaging.consumer.group.name` (subscriber), `messaging.message.id` | If processing ended with an exception (the reaction or the command threw, even a timeout that reaches the inbox as an exception; the result could not be written; an infrastructure error): status `Error`, `error.type` = the full type name. The exception event and message are not written (the stack trace is in the log, 7001). Rejection, skip, and defer are not errors |

**Message-to-message trace (a link, not nested):** when the sending command writes the publication, it puts the current trace
context (`traceparent`) in the row; delivery carries it to the recipient's inbox row (local recipient and follow-up work included). While the recipient
processes the message, it opens the `deedwork.message.process` record and adds the sender's context to it as a **link** (the OpenTelemetry messaging recommendation):
the sender's trace and the recipient's trace stay separate, and on the dashboard (Aspire) you move from one to the other through the link; the subscriber's command (`deedwork.command`) goes
under the processing record. No parent record is given: if a record is open at that moment (e.g. the application wrapped the loop in its own record), it goes under that one, otherwise into a new trace.
If the row has no `traceparent`, or it is invalid, the record opens without a link. If nobody is listening, nothing is built (record, link, tag, text):
a single field read per message. Ids (`messaging.message.id`) appear only in the trace record, never as a metric tag; the message's data and
the sender's identity are not written.

Trace event: for every event appended in the `append` stage, `deedwork.event.appended` (`deedwork.event.type`, `deedwork.event_log.id`). The event type is the event's persistent name:
the class name or `[EventName]` (the trace event, the event counter, and the `deedwork.event.appended` log use the same name).

After the authorization stage, which every authorized command has, a command that does not pass the static checks has only the `validate` stage; on a rule rejection, `validate` and `decide`
(`decide` result `rejected`); on a conflict at save time, `persist` result `conflict`; if the screen saw an old version
(seen version, `SeenVersions`), the rule never runs and the `decide` result is `conflict`. Rejection, invalid, and conflict are not errors.

**Authorization:** the single gate first asks the authorization policy (`IAccessPolicy`) for every command and query, with the request name. A rejected command becomes `forbidden`
(it has only the `authorize` stage; static checks and rules do not run). Record-level authorization (like a branch rule) is the `authorize_records` stage after the effects are
applied; if it rejects, the command is still `forbidden`, and nothing is written. Loading the user's authorizations (`IAccessPolicy.Load`) is not a separate stage: outside the web, once per single gate call, it is included in the duration of the `authorize` stage for a command and of the query record for a query; on screens it is done once per HTTP request, during the screen's name lookups, before any Deedwork record is opened, and is visible only in the duration of the HTTP request. With the default policy (open to everyone) nothing is loaded and the record-level stage is not opened (the request-level stage is still opened and passes at once); the result of a rejected query record is `forbidden` (a query has no separate stage). Being unauthorized is not an error: the trace record is not marked as failed, `error.type` is not written. The user's id is not written to telemetry or the log.

**Cancellation:** a request cut short by the caller's cancellation signal (e.g. the user left the page) becomes `cancelled`: it is not an error; the trace record
is not marked as failed, `error.type` is not written, the metric has `deedwork.outcome=cancelled`, and the log is at Debug level. An `OperationCanceledException` that arrives while the signal
was not canceled (e.g. the timeout of `HttpClient` or of the command's own code) is `unavailable`: the expected answer did not come, not an error
(it used to be `error`). It is 503 on screens and in the API, an `Unavailable` edge in a flow, and transient in messaging: the same on every interface.

**Screens** (`Deedwork.Core.Web`): added to ASP.NET's HTTP trace record (`IHttpActivityFeature`, not `Activity.Current`); even if the application opens
its own record in between, the tags stay on the HTTP record. The framework's records go under it.

| Tag | Values |
|---|---|
| `deedwork.screen.kind` | `menu`, `list`, `menu_list`, `entity`, `live` (a part of a self-refreshing detail: at most `RefreshFor / RefreshEvery` requests per waiting page), `tab`, `form`, `command`, `picker`, `task`, `task_step`, `flow` |
| `deedwork.entity` | the entity key (`course`) |
| `deedwork.screen.target` | the name of the command, list, detail query, or flow (`DefineCourse`, `ListStudents`) |

Only names validated in the model are written; an address that is not found (404) is not tagged.

## Metrics

Meter: `Deedwork.Core`. If the application provides `IMeterFactory`, it is created with it.

| Metric | Type | Unit | Tags |
|---|---|---|---|
| `deedwork.command.duration` | histogram | `s` | `deedwork.command.type`, `deedwork.outcome`, `error.type` if there is an error, `deedwork.rule` when a named rule rejects |
| `deedwork.query.duration` | histogram | `s` | `deedwork.query.type`, `deedwork.outcome`, for a list `deedwork.page.kind`, `error.type` if there is an error |
| `deedwork.event.appended` | counter | `{event}` | `deedwork.event.type` (only in a transaction that was saved) |

The histogram boundaries are 14 values between 5 ms and 10 s. Conflict rate: the count of `deedwork.command.duration`, filtered with `deedwork.outcome=conflict`. The rules that
reject most: `deedwork.outcome=rejected`, grouped by `deedwork.rule` (a name bounded by the code: the number of distinct values is bounded by the number of named rules in the application).

## Log events

Category `Deedwork.Core` (screens `Deedwork.Screens`; 1004 and 1005 are from the PostgreSQL package, `Deedwork.Core.PostgreSql`; 1101 is from the developer tools,
`Deedwork.Core.Web.DevTools`). Precompiled (`LoggerMessage`); if the level is off, nothing is formatted.
Message format: `event_name field=value …` (1101 and 1006 append an explanation at the end; for 1101: "developer tools are mapped only in the development environment").

| Number | Name | Level | Fields |
|---|---|---|---|
| 1001 | `deedwork.startup.screen_model_warning` | Warning | `warning` |
| 1002 | `deedwork.startup.unmatched_override` | Warning | `component` |
| 1003 | `deedwork.startup.navigation_targets` | Information | `context_type`, `target_types` (the record types reachable through navigation; not written if there are none) |
| 1004 | `deedwork.startup.lock_table_small` | Warning | `context_type`, `max_events`, `event_type`, `tags`, `locks`, `max_locks_per_transaction`, `advice` (PostgreSQL only, `AddDeedworkPostgreSql`; once per module at startup: the per-command event limit × the tags of the event type that carries the most ids + 32 read tags exceeds the server's `max_locks_per_transaction`; startup does not stop) |
| 1005 | `deedwork.startup.lock_table_unknown` | Information | `context_type`, `error_type` (the same check: the server could not be queried, e.g. no authorization or unreachable at startup; startup continues) |
| 1006 | `deedwork.startup.stylesheet_missing` | Warning | `stylesheet` (development only, once at startup: the screens' style file is not in the web root, the screens are unstyled) |
| 1101 | `deedwork.devtools.not_mapped` | Information | `environment` (the developer tools were not mapped in a non-development environment; once at startup) |
| 2001 | `deedwork.command.completed` | Debug | `command_type`, `outcome`, `duration_ms` |
| 2002 | `deedwork.command.conflict` | Warning | `command_type`, `cause_type`, `duration_ms` |
| 2003 | `deedwork.command.failed` | Error | `command_type`, `error_type`, `duration_ms` |
| 2004 | `deedwork.command.cancelled` | Debug | `command_type`, `duration_ms` |
| 2005 | `deedwork.command.forbidden` | Information | `command_type`, `duration_ms` |
| 2006 | `deedwork.command.commit_observer_failed` | Error | `observer_type`, `error_type` |
| 2007 | `deedwork.command.unavailable` | Warning | `command_type`, `service`, `duration_ms` (the expected answer did not come; `service`: the service's name for `ExternalServiceUnavailableException`, the exception's full type name for `TimeoutException` and `OperationCanceledException`; only here, not in the trace or the metric) |
| 3001 | `deedwork.event.appended` | Debug | `event_type`, `event_log_id` |
| 4001 | `deedwork.query.failed` | Error | `query_type`, `error_type`, `duration_ms` |
| 4002 | `deedwork.query.cancelled` | Debug | `query_type`, `duration_ms` |
| 4003 | `deedwork.query.forbidden` | Information | `query_type`, `duration_ms` |
| 4004 | `deedwork.query.unavailable` | Warning | `query_type`, `service`, `duration_ms` (`service` as in the command) |

`cause_type`: the full type name of the exception that caused the conflict (never its message): for a version conflict,
`Microsoft.EntityFrameworkCore.DbUpdateConcurrencyException`; for a uniqueness race, the provider's exception (SQLite:
`Microsoft.Data.Sqlite.SqliteException`); when a package taking part in the pipeline loses the race, and when the append condition does not hold in PostgreSQL (a record the rule read or a tag it depended on was changed by a write that came in between), `Deedwork.Core.TransactionConflictException`; for a concurrency error wrapped by the provider (PostgreSQL deadlock 40P01, serialization 40001), `Npgsql.PostgresException`; for a conflict without an exception (the version the screen saw is old, the handler's own conflict), `none`.

`deedwork.command.commit_observer_failed`: a listener that is notified after the commit (`ICommitObserver`, or `IAwaitedCommitObserver`, which the command waits for)
threw an error. The command is successful (the commit happened); only the notification was lost, and the listener's fallback path takes over (e.g.
the periodic scan in messaging, the lifetime in the cache's shared store; the shared store writes its own error separately as 5001).

Number ranges are by topic: 1xxx startup (the developer tools' are 11xx), 2xxx command, 3xxx event log, 4xxx query; the packages' are separate:
5xxx caching, 6xxx read trail, 7xxx messaging, 8xxx external sources, 91xx batches (below). The core's numbers and
names are in `DeedworkTelemetry.Events` (the caching's are in `DeedworkCachingTelemetry`). The catalog test (`TelemetryTests.Catalog`) checks that every log method of all the framework's packages (`Deedwork.Core`, `Deedwork.Core.Web`,
`Deedwork.Core.PostgreSql`, `Deedwork.Core.Web.DevTools`) is in the catalog, that numbers and names are unique, and that each number is in the right
range. Messaging's 7xxx has its own guard (below).

## Messaging package

`Deedwork.Messaging` writes with its own log category (`Deedwork.Messaging`); the numbers are 7xxx (separate from the framework's catalog, `TelemetryTests.Catalog`
checks only the framework). The same rule: only type names, message ids, and subscriber names; the message's data and personal data are not written.
`ErrorType` is the full type name (`System.InvalidOperationException`; the same as the core). `StackTrace` is the exception's stack trace (call
lines only; if empty, it is a data or infrastructure error, not a code error); it is built only if the log's level is on. The framework does not write the exception message or a value into the fields an operator sees
(`Reason`, `LastErrorType`); texts given by the application (the rejection message, the `Skip`/`Defer` reason,
`SendResult.Reason`, the operator's reason) are stored as they are (in the row cut at the column limit, 1000 characters; the full text in the rejection event). The catalog guard (`MessagingCatalogTests`): numbers are unique and match this table
one to one, there is no exception parameter, and field names are in the allowed list. Usage: [messaging.md](/messaging).

| Number | Level | When | Fields |
|---|---|---|---|
| 7001 | Warning | Processing an incoming message ended with an error (corrupt data, setup error, infrastructure, unexpected exception; the result could not be written, the round continues) | `MessageId`, `ErrorType`, `StackTrace` (empty for unreadable data and for an infrastructure error; infrastructure = a database error the provider calls transient, a permanent database error has a stack trace) |
| 7002 | Warning | A message called "not yet" exceeded the defer limit and failed (alarm) | `MessageId`, `Subscriber` |
| 7101 | Warning | The transport threw an exception (including its own cancellation, e.g. an HttpClient timeout; not while the application is shutting down); the outcome of the send was treated as unknown | `MessageId`, `Subscriber`, `ErrorType`, `StackTrace` |
| 7102 | Error | Delivered, but the immediate reply was not accepted (unrecognized type, data that does not fit the contract, an invalid envelope field, an unregistered or unauthorized sender; or this application has no gate for incoming notices) | `MessageId`, `Subscriber`, `Outcome` (`Invalid`, `Forbidden`…; `NoGate` if there is no gate for incoming notices), `Fields` (field names if invalid, comma separated; e.g. `data`, `type`) |
| 7103 | Warning | An immediate reply was accepted but it is not declared in its contract as the reply to this request (`[RespondsTo]`); the flow view does not show it behind this request | `MessageId`, `Subscriber`, `ReplyType`, `RequestType` |
| 7104 | Error | The mapping failed in the local transport; delivery failed permanently | `MessageId`, `Subscriber`, `ErrorType`, `StackTrace` |
| 7105 | Warning | The sequencer's recipient set differs from the source's last saved set (once per process, before the first round; version upgrade). While replicas sequence with different sets, a recipient known to only one version does not receive the publications the other version sequenced ([messaging.md](/messaging#version-upgrade-adding-a-recipient)). It cannot know which set is new, so it writes the difference in both directions; it cannot see whether the old replicas are still running | `Module`, `ThisInstanceOnly` and `RecordedOnly` ("recipient type" pairs, comma separated; `-` if there is no difference) |
| 7106 | Warning | The sequencer could not compare the recipient set with the recorded set or could not save it (permanent database error; e.g. the `DeedworkRecipientSet` table is missing or the application account lacks authorization). Sequencing continues; 7105 is not written in this process and is not retried (on a transient error the round drops and the next round tries again) | `Module`, `ErrorType`, `StackTrace` |
| 7107 | Warning | The status query for a delivery with an uncertain outcome threw an exception; the outcome is still unknown, it is not resent, it backs off and is asked again (counts as an attempt; if the budget runs out, it fails) | `MessageId`, `Subscriber`, `ErrorType`, `StackTrace` |
| 7108 | Warning | In production (`IsProduction`), the delivery side's retention period is not set (`DeedworkDeliveryOptions.Retention`): sent and abandoned delivery records and outbox rows are never deleted. Once per module at startup (when the cleanup loop starts; not written if the background is off in this process or in a setup without a host); the setting does not change, it only warns ([messaging.md](/messaging#retention-and-cleanup)) | `Module` |
| 7401 | Warning | A remote message was rejected at the endpoint (HTTP package; category `Deedwork.Messaging.Http`): signature, unknown sender, out of time, or body limit. The body, the key, and the incoming values are not written | `Code` (`signature`, `unknown-sender`, `timestamp`, `too-large`) |
| 7404 | Error | The mapping of a message from a remote sender failed (the recipient application, `RemoteInbox`); the message is not written, and only "mapping" is returned to the sender | `MessageId`, `Sender`, `ErrorType`, `StackTrace` |
| 7405 | Warning | An external provider's webhook was rejected at the endpoint (HTTP package; category `Deedwork.Messaging.Http`). The body, the key, and the incoming values are not written. With a custom verifier (`VerifyWith`), signature and time are not told apart: the code is `signature` | `Sender`, `Code` (`signature`, `timestamp`, `too-large`, `https`, `body`, `id`) |
| 7406 | Error | The webhook's translation or extraction function (the application's code) failed; the endpoint returns `500`, the provider resends, and once the code is fixed the message is received. The exception message is not written (it may carry a piece of the input) | `Sender`, `Event` (the provider's mapped type name, a constant in the code; empty if unmapped), `ErrorType` |
| 7407 | Information | An unmapped or typeless webhook was ignored (`204`): providers also send types that were not subscribed to. The raw type value is not written | `Sender` |
| 7201 | Error | A round of the send loop failed (the loop continues) | `Module`, `ErrorType`, `StackTrace` |
| 7202 | Error | A round of the inbox loop failed (the loop continues) | `Module`, `ErrorType`, `StackTrace` |
| 7203 | Error | A round of the wait round ("retry when an event arrives") failed (the loop continues) | `Module`, `ErrorType`, `StackTrace` |
| 7204 | Error | A round of the delivery loop for remote recipients failed (the loop continues; the local loop is not affected) | `Module`, `ErrorType`, `StackTrace` |
| 7205 | Error | A round of the retention cleanup loop failed (the loop continues; message processing is not affected) | `Module`, `Target` (`inbox` / `delivery`: the side being cleaned), `ErrorType`, `StackTrace` |
| 7206 | Warning | In production, the inbox's retention period is not set (`DeedworkInboxOptions.Retention`): finished incoming messages are never deleted. Once per module at startup (like 7108). Choose a period longer than the sender's retry window ([messaging.md](/messaging#retention-and-cleanup)) | `Module` |
| 7501 | Warning | A brokered message was quarantined (RabbitMQ package, recipient; category `Deedwork.Messaging.RabbitMq`): its identity could not be verified, it cannot be refused back to a sender | `MessageId`, `Target`, `Code` (`no-user`, `unknown-user`, `sender-mismatch`, `already-refused`, `refusal-undeliverable`) |
| 7502 | Warning | The broker did not accept the recipient's refusal or quarantine publication (it could not be routed, no confirmation came); the message is not lost. For a refusal, written the first time and every 5 attempts (after the 5th, the message goes to quarantine); for a quarantine publication, written only the first time, and the message is put back | `MessageId`, `Target`, `Code`, `Sender` |
| 7503 | Information (`Applied`), Debug (others) | The sender processed the refusal: the delivery record became a permanent error, or (stale, duplicate) did not change | `MessageId`, `Recipient`, `Result` |
| 7504 | Warning | A message not recognized in the sender's refused queue (a missing header, or someone else's publication that the broker left there); it is acked | `MessageId`, `Module` |
| 7505 | Warning (Error for `error`) | The recipient refused the message back to the sender (it could not get past the gate) | `MessageId`, `Sender`, `Code`, `ErrorType` and `StackTrace` (only `error`) |
| 7506 | Error (Warning for `unreachable`) | The broker's state changed (once per state change): unreachable, version older than 4.3, topology could not be set up, identity rejected | `Code` (`unreachable`, `version`, `topology`, `auth`), `Version` |
| 7507 | Error | A channel-specific close or an unprocessable error in the recipient's queue loop (the loop continues) | `Target`, `ErrorType`, `StackTrace` |
| 7508 | Error | The sender's refusal loop could not write the record or its channel closed (the message stays in the queue; on the first drop and every 5 attempts) | `Module`, `MessageId`, `ErrorType`, `StackTrace` |
| 7509 | Error | The connection guard got an unexpected error (the loop does not stop, it retries at an interval) | `ErrorType`, `StackTrace` |
| 7301 | Information | A waiting message was reopened because the event it was waiting for arrived | `MessageId`, `Subscriber`, `Event` |
| 7303 | Warning | The awaited event arrived but the message could not be opened because it lost the race (conflict); the marker stays awake, the next round looks again | `MessageId`, `Subscriber`, `Event`, `Outcome` |
| 7304 | Warning | The type of the wait's condition is not recognized in this module; the message was opened unconditionally (the command's rule gives the decision) | `MessageId`, `Subscriber`, `Condition` |
| 7305 | Warning | The wait's condition failed; the message was opened | `MessageId`, `Subscriber`, `Condition`, `ErrorType`, `StackTrace` |
| 7306 | Warning | The awaited event arrived but the message cannot be opened permanently (unauthorized, invalid, its state does not allow it); the wait was removed, and the message stays rejected with its reason (in stuck work) | `MessageId`, `Subscriber`, `Event`, `Outcome` |
| 7307 | Warning | The wait round could not evaluate a record that was woken up (exception); the rest of the round continues, the record is asked again in the next round | `ErrorType`, `StackTrace` |

### Messaging metrics

Meter `Deedwork.Messaging` (version 1.2.0; definition `DeedworkMessagingTelemetry.All`, `AddDeedworkMessaging` / each messaging registration adds it, and `Deedwork.OpenTelemetry`'s
`AddDeedwork()` subscribes automatically). The tags are only the module's context name and the record's status, kind, or table; never the message id, sender, or subscriber. A count is made only
if the lease itself closed the record (the row was updated): one closed by another worker is not counted.

| Name | Type | Unit | Tags |
|---|---|---|---|
| `deedwork.messaging.delivery.completed` | counter | `{delivery}` | `deedwork.messaging.module`, `deedwork.messaging.status` (`sent` / `failed`) |
| `deedwork.messaging.delivery.duration` | histogram | `s` | the same; from the first attempt to the outcome (retries included) |
| `deedwork.messaging.inbox.completed` | counter | `{message}` | `deedwork.messaging.module`, `deedwork.messaging.status` (`processed` / `rejected` / `skipped` / `failed` / `invalid` / `unmarked`) |
| `deedwork.messaging.inbox.duration` | histogram | `s` | the same; from the message's arrival in the inbox to the outcome (defers included). For timed follow-up work, from the requested moment to the outcome (the planned wait is not counted) |
| `deedwork.messaging.backlog` | observed gauge, **optional** | `{record}` | `deedwork.messaging.module`, `deedwork.messaging.kind` (`delivery` / `inbox` / `inbox-scheduled`): the number of open records. `inbox` is open rows whose time has come (accumulated work); `inbox-scheduled` is those whose time has not come (timed follow-up work and retries waiting in backoff; separate since telemetry version 1.1.0: before that, all were in `inbox`) |
| `deedwork.messaging.retention.deleted` | counter | `{row}` | `deedwork.messaging.module`, `deedwork.messaging.table` (`inbox` / `outbox` / `delivery`): the rows the retention cleanup deleted; it increases only in an application that sets a retention period (telemetry version 1.2.0) |

The backlog gauge is off by default: `AddDeedworkMessaging(prefix, o => o.BacklogGauges = true)`. Its cost is one count query per module and kind on every read
of the metric collector; in an unreachable database, that source is skipped. The read is time-limited: all
sources together get 5 s; when the time is up, the collector is not kept waiting (ASP.NET metrics are not delayed), what was counted up to that point is written, the queries are canceled,
and the rest are skipped in that read. If reads overlap (two exporters), the second joins the running read: the count is made once, both write the same
values, and both are released at the first read's time limit; if the expired read is still running (a driver that does not listen for cancellation), a new one is not started,
and no value is written in that read. Counters and durations are not
written if nobody is listening (one enabled check per closed record).

## Caching package

`Deedwork.Caching` writes with its own meter (`Deedwork.Caching`; the core has no cache name): `AddDeedworkCaching` registers its definition, `m.AddDeedwork()` subscribes
(to turn it off: `o.Off(DeedworkCachingTelemetry.All)` or a single metric, e.g. `o.Off(DeedworkCachingTelemetry.Metrics.EntryCount)`).
The single source of the names and the log id is `DeedworkCachingTelemetry`, its test is `CachingTests.NamesPinned`. The same rules apply: tags are only names bounded by code, never an id or
a key value; if nobody is listening, no measurement is written. It writes no trace; it writes to the log only when the shared store cannot be reached or a value stored there cannot be read (below). Usage:
[Caching](/caching#telemetry).

| Metric | Type | Unit | Tags |
|---|---|---|---|
| `deedwork.cache.lookup` | counter | `{lookup}` | `deedwork.query.type` (for a personalizer's input, the personalizer's name), `deedwork.cache.result` (`hit` / `miss` / `bypass` / `unavailable`: the shared store could not be reached, the query was read from the database) |
| `deedwork.cache.eviction` | counter | `{entry}` | `deedwork.cache.reason` (`commit` / `ttl` / `size` / `outside`; in the shared store only `commit`) |
| `deedwork.cache.entry.count` | observable gauge | `{entry}` | — (counted in in-memory mode only; with the shared store it reports 0) |
| `deedwork.cache.store_error` | counter | `{error}` | `deedwork.cache.operation` (`read` / `write` / `bump` / `flush`): the operation that failed against the shared store (the store could not be reached; for a read, also a stored value that could not be read, which counts as a miss); `bump` = this command's invalidation did not reach the other replicas (they can serve stale data for at most the entry's lifetime) |

| Id | Name | Level | Fields |
|---|---|---|---|
| 5001 | `deedwork.cache.store_unavailable` | Warning | `Operation`, `ErrorType` (the exception's type, not its message: a connection string can carry a password); at most once every 10 seconds, the count is in the metric |

## Read trail package

`Deedwork.Audit` writes with its own log category (`Deedwork.Audit`); the single source of the names and the id is `DeedworkAuditTelemetry`, its test is
`ReadTrailTests.LogEvent`. It has no meter and no trace of its own: a query whose trail could not be written shows the result `unavailable` in its own trace record and metric,
and in the `deedwork.query.unavailable` log event the service is `audit`. Usage: [Read trail](/read-trail).

| Id | Name | Level | Fields |
|---|---|---|---|
| 6002 | `deedwork.audit.retention_failed` | Error | `error_type`. One round of the retention cleanup failed; the next round retries |
| 6001 | `deedwork.audit.write_failed` | Error | `query_type`, `error_type` (the exception's type, not its message: the provider's error text can carry the audited query's parameters). The result was not given to the caller |

## External sources package

`Deedwork.External` writes with its own source and meter (`Deedwork.External`, telemetry version
`DeedworkExternalTelemetry.Version`, currently 1.0.0). The definition is `DeedworkExternalTelemetry.All`; `AddDeedworkExternalSource` registers it, the OpenTelemetry setup reads the names
from there. Polly's own metrics (`resilience.polly.*`) are not emitted: the trace and the metric below are the only source.

| Name | Type | When | Tags |
|---|---|---|---|
| `deedwork.external.read` | Trace (`Client`; the display name carries the source's name, `deedwork.external.read address-validation`) | Each read through the framework's wrapper (including the authorization of the records read in the slice, the attempts and the waits); in a command, under the `decide` stage | `deedwork.external.source` (the name in the registration), `deedwork.outcome` (`ok` / `unavailable` / `forbidden` / `cancelled` / `error`), `deedwork.external.reason` (only for `unavailable`: `transient` / `timeout` / `circuit_open` / `limit`), `deedwork.external.attempts`. The status is `Error` only for `error` |
| `deedwork.external.read.duration` | Histogram (s) | Same | `deedwork.external.source`, `deedwork.outcome`, `deedwork.external.reason` |

The key's value, the query text, the address and personal data are not written. Log category `Deedwork.External`:

| Number | Level | When | Fields |
|---|---|---|---|
| 8001 | Debug | A read that was abandoned after timing out (or after the caller gave up) later ended with an error (the error is only logged here; the read's trace had already ended) | `Source`, `ErrorType` |

Optional health check: `services.AddHealthChecks().AddDeedworkExternalSources()` (`deedwork.external`): `Degraded` if any source has an open circuit,
with the names of the sources in the description.

## Batch package

`Deedwork.Batch` writes with its own meter (`Deedwork.Batch`, telemetry version `DeedworkBatchTelemetry.Version`, currently 1.0.0)
and log category (`Deedwork.Batch`); the item's trace is in the core's source. The definition is `DeedworkBatchTelemetry.All`; `AddDeedworkBatch` registers it,
the OpenTelemetry setup reads the names from there. The single source of the names and numbers is `DeedworkBatchTelemetry`; the catalog guard is `BatchTelemetryTests.Catalog`
(numbers are unique, 91xx, match this table one to one, no exception parameter, fields are allowed names). The same rules apply: tags are only names bounded by code
(the module's context name, the outcome); the batch's id is only in the log and the trace; the item's data and personal data (the starter's claims) are nowhere.

| Name | Type | When | Tags |
|---|---|---|---|
| `deedwork.batch.item` | Trace (`Internal`; the display name carries the item's persistent name, `deedwork.batch.item RegisterStudent`) | One attempt at an item (read, single gate, writing the result; items are spread across servers and concurrent workers, each attempt is its own record); the item's command (`deedwork.command`) goes under it. It is a **link** to the trace of the starting transaction (`TraceParent` in the row), not a parent record | `deedwork.batch.id`, `deedwork.batch.position`, `deedwork.batch.item_type`, `deedwork.batch.outcome`; if the item's command threw an exception (other than on a shutdown or a lost lease) the status is `Error` and `error.type` is the full type name |
| `deedwork.batch.items` | counter (`{item}`) | An attempt at an item reached a result (only if this executor wrote it); canceled items together after the cancellation is confirmed; `lost`: the item's lease was lost (the lease extension updated 0 rows, or the time was about to expire without reaching the database), the command's token was canceled, the result was not written (9108) | `deedwork.batch.module`, `deedwork.batch.outcome` (`done` / `rejected` / `forbidden` / `invalid` / `failed` / `cancelled` / `retried` / `lost`) |
| `deedwork.batch.duration` | histogram (`s`) | The duration of one attempt at an item (from being taken until the result is written); none on cancellation, or when an item fails at the take because its attempts are used up | same |

| Number | Name | Level | Fields |
|---|---|---|---|
| 9101 | `deedwork.batch.started` | Information | `module`, `batch_id`, `command`, `total`. The batch started running: the first take of the first item (position 0) (a single conditional write, so it is logged once even if many servers run). Not at the confirmation of the start: a rolled-back start must not be logged |
| 9102 | `deedwork.batch.completed` | Information | `module`, `batch_id`, `total`, `done`, `rejected`, `forbidden`, `invalid`, `failed`. No pending item is left (once: the executor that wrote the completion) |
| 9103 | `deedwork.batch.cancelled` | Information | `module`, `batch_id`, `cancelled` (the pending items that were canceled). After the cancel command is confirmed |
| 9104 | `deedwork.batch.item_failed` | Warning | `module`, `batch_id`, `position`, `error_type` (the exception's full type; `-` if there is no exception), `stack_trace` (only when an exception from the command used up the attempts; empty for an unreadable item, a nested command, a configuration error). The item failed |
| 9105 | `deedwork.batch.misconfigured` | Error | `module`, `batch_id`, `current_user_type`. The application's `ICurrentUser` does not return the person being acted for (it should look at `RunAs.CurrentPerson`) or the stored authorization information could not be read (the field then holds the exception's type): the batch does not run, no attempt is used up; once per process for each batch; the health check is unhealthy |
| 9106 | `deedwork.batch.retention` | Information | `module`, `batches`, `items`. A retention round deleted something |
| 9107 | `deedwork.batch.loop_failed` | Error | `module`, `loop`, `error_type`, `stack_trace` (empty when an infrastructure error in an item cut the round). `loop`: `run` (a round of the run loop failed, or an infrastructure error in an item, that is a database error the provider calls transient, cut the round; the item's lease marker was released), `run-unreleased` (an infrastructure error cut the round and the marker could not be released: when it expires, the next take counts as an attempt), `lease` (the lease of a long item could not be extended, the database cannot be reached: when the time is about to expire the command's token is canceled, 9108; the item is still written once), `retention` (the retention round). The loop continues |
| 9108 | `deedwork.batch.item_lost` | Warning | `module`, `batch_id`, `position`, `reason` (`taken`: the lease extension updated 0 rows, another executor took the item or the batch was canceled; `expiring`: the time was about to expire without reaching the database, or had passed when the process froze and woke up). The cancellation token given to the item's command was canceled (a listening command stops early); the result was not written, this executor did not count an attempt (if the marker stayed in the row, when it expires the next take counts as an attempt). It does not cut the round, unless it coincides with a shutdown or an infrastructure error |

Optional health check: `services.AddHealthChecks().AddDeedworkBatch()` (`deedwork.batch`): unhealthy if there is a batch for which 9105 was seen; degraded if the last round of a module's background
loop is older than 10 times the polling interval (the heartbeat is per module: the rounds of other modules do not hide a stuck one; the description
names the stuck module: `the batch loop has not run a round for 21 s (module: Roster)`).

## Rules

- **No cost without a listener:** if nobody is listening, no trace is created, no tag is computed, no measurement is written.
- **A bounded number of distinct values:** metric tags are only names bounded by code (type, outcome, stage, paging kind,
  error kind, the code of a named rule). Ids (entity, event) are never metric tags. An unregistered request type is written as `_OTHER`, not with its raw name.
- **Personal data is not written:** name, e-mail, entered value, rejection message, exception message do not enter any trace, metric or
  log; for a failed static check, only the field names. For an exception, only the type name (OpenTelemetry's `error.type`) and the stack trace
  (`exception.stacktrace`; it contains no message). The framework's logs do not take the exception object. For loop and reaction errors in messaging, the stack trace
  is in a separate `StackTrace` field in the log (the loop has no trace; the processing record of a message is opened only while someone is listening and carries only `error.type`) (`Exception.StackTrace`: only the call lines; no message and no
  inner exceptions). For unreadable data, only the kind and the JSON path are written, never the value. Known limit: the JSON path contains dictionary keys and the property
  names written by the sender (`$.Scores['ada@…']`); the path goes only to the database and the caller (cut at 200 characters), not to the log.
- **The one exception, the transaction chain of the developer tools:** `/_deedwork/chain` can show the data of the event and of the incoming
  message. This is a deliberate loosening of this rule; its limits: the data is not in the first response, it is requested separately step by step with "Show data"
  (`chain/data`); the response is not cached (`no-store`); it is not written to the log or the trace; it is opened only in the development environment and only from a local
  address; the page writes the data only as text. Reason: when a developer looks at why a job is stuck, they want to see the data itself;
  it opens nothing new to a person who already has access to the application's database.
- **The application's responsibility:** the ASP.NET instrumentation package writes the query part of the address (`url.query`), and in Aspire development it turns off this
  package's own redaction (`OTEL_DOTNET_EXPERIMENTAL_ASPNETCORE_DISABLE_URL_QUERY_REDACTION`). Because screens put the search text in the
  query, the application must redact the values; in the sample it is `Telemetry.RedactQuery` (`?search=Redacted`), its test is
  `TelemetryPrivacyTests`.
- **The exception message, also in ASP.NET's own error log:** ASP.NET writes an unhandled exception to the log with the object itself (message and stack trace);
  the OpenTelemetry log export carries it out. In the sample a processor is added to the log pipeline before the exporter
  (`ExceptionMessageRedaction`, in the sample host's telemetry file): the exception is removed from the record, only its type stays in the `exception.type` field;
  if the message has entered the body, the formatted message or a field, `Redacted` is written there. If the order changes, the message leaks (its test is
  `TelemetryPrivacyTests.ExceptionMessageRedacted`). Known cost: a very short message is also replaced where the same characters occur in unrelated text in that record.
- **Service name:** in the sample it is in code (`host-web`, the same as the resource name in the AppHost); the `OTEL_SERVICE_NAME` and
  `OTEL_RESOURCE_ATTRIBUTES` that Aspire provides are read later and win, the instance id (`service.instance.id`) is not generated in code.
- **Database calls** do not appear as separate traces: the EF Core instrumentation package is currently only in a beta release, it was not adopted.
