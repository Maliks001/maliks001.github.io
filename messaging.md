# Messaging between modules (Deedwork.Messaging)

Modules have separate databases (one can be SQLite, another PostgreSQL); you cannot write to two databases in one transaction. `Deedwork.Messaging`
passes what happened in one module to another module or to an external system **without losing it and without running it twice**: a
publication record written in the same transaction as the event (outbox), a delivery record per recipient, and an inbox with duplicate protection on the receiving
side.

The core does not know about messaging; the package connects to the core only through open hooks (pipeline participation, notification after approval, system identity).
If the package is never registered, nothing changes.

## Guarantees

| | Guarantee | How |
|---|---|---|
| G1 | If the event was saved, the publication record was saved too; on rejection and conflict neither exists | The publication record is written in the same transaction as the event |
| G2 | A publication is not lost; a stuck message is visible and can be recovered | A delivery record per subscriber; "sent" only after the receiver has written to its own store (for a broker recipient: the broker accepted it; if the receiver cannot take it at the gate it sends it back, and the record becomes a permanent failure; a message whose identity cannot be verified falls into the receiver's quarantine and stays "sent" at the sender); the rows of a removed recipient or subscriber are not closed, they wait; operator commands |
| G3 | A message is processed once for a subscriber | The inbox key (verified sender, source, message id, subscriber) and "insert if absent"; "processed" is written in the same transaction as the subscriber's command, conditional on the lease marker |
| G4 | If the process dies after the provider accepted, there is no second payment | "Send started" and an uncertainty marker: a send whose result is unknown is first checked with a status query, and if it cannot be queried it is repeated with the same key only within a safe period |
| G5 | The publication order within a source has no gaps and no duplicates | The sequencer assigns the order from the source's counter in one transaction |
| G6 | The authorization policy does not see the messaging records; an incoming notice and the command it causes are authorized with the **sender's** system identity (the subscriber as the channel) | The package adds the records after the authorization step; `RunAs` (`system:{sender}` + `deedwork:channel`) |

Each of these is tied to a fault-injection test, and the tests were themselves checked by deliberately breaking the code they protect.

## Setup

The module's context adds the package's tables (the names and the schema can be configured; the package's SQL reads the names from the model):

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // … the module's own entities
    modelBuilder.UseDeedworkMessaging(t => (t.Inbox, t.Delivery) = ("BillingInbox", "BillingDelivery"));   // optional names
    modelBuilder.UseDeedworkModel(typeof(BillingDbContext).Assembly);
}
```

Tables: the publication record, the inbox, the delivery record, the sequence counter, the processed-sequence marker (created empty and unused: nothing reads or writes it; it stays because removing it would force a migration), the basis of a rejected incoming message
(`DeedworkInboxBasis`; "Stuck work") and its wait (`DeedworkInboxWait`; "Retry when an event arrives"), and the last saved recipient set
(`DeedworkRecipientSet`; "Version upgrade"). Because the tables are in the module's
model, they enter the application's EF Core migrations automatically (README, "Schema migrations"); if the package's schema changes in a version, the release
note tells you to add a new migration, and the startup error says which command to run in which migration project. In a module that runs without migrations (only with `EnsureCreated`),
a schema change means recreating the database yourself: an existing database is not updated. In the model of a module that does not call `UseDeedworkMessaging`, none of these tables exist.

Application side (the setup of the payment scenario; the framework's tests contain this scenario):

```csharp
services
    .AddDeedworkMessaging("com.example")                                              // prefix of the publication types (reverse domain name), once
    .AddDeedworkOutbox<BillingDbContext>("billing", typeof(BillingDbContext).Assembly) // module name → source /billing; [Published] events
    .AddDeedworkInbox<BillingDbContext>()                                             // inbox, handler and its loop
    .AddDeedworkDelivery<BillingDbContext>()                                          // sequencer, sender and its loop
    .AddDeedworkSubscribers(typeof(ProviderReplies), typeof(ProviderWebhooks))         // reactions; or AddDeedworkSubscribers(assembly)
    .AddDeedworkNotices<BillingDbContext>(from: "payment-provider",                      // Billing owns these notices, the payment provider sends them
        typeof(ProviderAccepted), typeof(ProviderCompleted), typeof(ProviderRejected))
    .AddDeedworkRecipient<BillingDbContext>("payment-provider", ["com.example.billing.PaymentRequested.v1"],
        sp => new ProviderAdapter(…), target: "https://payment-provider.example/charges");
```

**Modules are foreign to each other.** A module does not know another module or the host, neither by reference nor by knowledge (the sender's name,
another module's type names, fields, role names); it can be set up on its own. So the setup is split in two:

- **The module's own entry point** sets up only itself: its commands and queries, its publications or inbox, its subscribers, the notices in its own language
  **without a sender** (`AddDeedworkNotices<Db>(assembly)`); a rejection says by itself which event it waits for (`RetryOn`; there is no separate rule registration). Information that depends on the module's decision
  but whose data is held by someone else (for example, which role counts as a student) is the module's setting; whoever sets it up provides it.
- **The host** (the only place that knows both sides) configures the transport: who sends to whom, and which notice a publication is translated into at the target. In the same application, the local
  transport and the mapping are in code; when an external transport (webhook) comes, the mapping and the sender permission move there. In every case the flow is publication record → transport → inbox
  → reaction.

```csharp
// example (the sample application's host): two modules do not know each other, the host connects them
services
    .AddDeedworkMessaging("com.example")
    .AddAuth()                                                         // sets up its own publication and delivery
    .AddEnrolment(o => o.StudentRole = AuthSeed.StudentRole)           // its own inbox, subscriber, notices, rules; knows nobody
    .AddDeedworkLocalRecipient<AuthDbContext, EnrolmentDbContext>("enrolment", r => r   // Auth's publication → Enrolment's own notice
        .Map<AuthOrganizations.MemberAdded, Members.MemberJoined>(e => new(e.OrganizationId, e.UserId, e.Role, e.Email, e.GivenName, e.FamilyName))
        .Map<AuthOrganizations.MemberRejoined, Members.MemberJoined>(e => new(…))   // two publications can land on the same notice
        …);
```

The mapping only translates the shape; the business decision (for example, "is this role a student?") is in the target module's reaction. In the sample, a guard test measures this
(the sample's module boundary test): Enrolment is set up and runs without any part of Auth, every message
type starts with `enrolment.`, and the two modules do not reference each other or the host.

The attributes' own rules are checked at build time (DW027: on a `[Published]` event, its name, version and subject; the same name and version in one assembly, DW030;
`[Subscriber]` on a concrete class, with `IReceive<T>`, its message with `[MessageType]`, its name valid and without the `deedwork.` prefix; `[MessageType]` is not empty and does not exceed 200
characters; `[RespondsTo]`/`[Follows]` refer to a publication). Definition errors that the build cannot see (the same publication name as an event in another assembly,
the same event in two modules, a misspelled recipient type, the same subscriber name in two classes, a type that exceeds the length limit with the prefix, a notice owned by two modules,
a listened type with no owner, a notice with no listener, a subscriber name given by hand …)
are reported while the application starts (`MessagingStartupException`): some by the registration call itself, the rest by the startup checks, and each call or check lists all of its own errors together. If any part of the package is registered, a `[Published]` event whose publication setup is missing
stops the command (`MessagingConfigurationException`, nothing is written): there is no "I thought I published it, but it did not go".

The "insert if absent" of duplicate protection (the incoming message row, the marker row of a waiting tag) comes from the module's provider support
(`IProviderSupport.InsertIfAbsent`; it is registered by `AddDeedworkSqlite()` / `AddDeedworkPostgreSql()`, which the application already writes): there is no extra line
for messaging, the provider packages do not reference messaging, and an application that does not use messaging does not pay the cost. Another database provider
writes `IProviderSupport` in its own package and adds it with `services.AddDeedworkProviderSupport(...)`. With a provider whose support is not registered, the application
does not start; in a setup without a host the inbox handler is not set up (never without duplicate protection).

## Publishing

```csharp
/// <summary>The request going to the collection; the duplicate-protection key is this event's message id.</summary>
[Published("PaymentRequested", Subject = nameof(PaymentId))]
public record PaymentRequested(PaymentId PaymentId, int Amount) : IEvent { … }
```

- **The name is written explicitly** (it is not derived from the event's internal name): when the internal name changes, recipients do not break. The type in the envelope is `{prefix}.{module}.{name}.v{version}`:
  `com.example.billing.PaymentRequested.v1`. The version is `[Published(..., Version = 2)]`.
- `Subject` is the name of a property of the event; its value (if it is an id, in the framework's id format) becomes the envelope's `subject`.
- The message id is the event's id; the data and the time are read from the event log (two copies are not kept).
- **Correlation:** in a user's command, `correlationid` is the id of the first event; in a command that runs with a message, it is the incoming message's `correlationid`
  (if it is missing or an empty string, its id), and `causationid` is the incoming message's id. The same values also stay in the event log (`EventLogRow.CorrelationId`,
  `CausationId`, `TraceParent`; in a command that runs with a message, `Channel` is the subscriber's name): the transaction chain (`/_deedwork/chain`) is built from them.
- **Trace:** while the receiver processes a message (if someone is listening) it opens the `deedwork.message.process` trace record; the sender's `traceparent` is added to it as a link,
  not as the parent record; the subscriber's command is under this record ([Telemetry: name dictionary and rules](/telemetry), "Message-to-message trace").

**Envelope:** CloudEvents 1.0, structured JSON (`application/cloudevents+json`): `id`, `source`, `type`, `subject`, `time` (RFC 3339, UTC,
millisecond), `datacontenttype`, `data` (as a JSON value for JSON content), extensions `sequence` (zero-padded to 20 digits: text order
= number order), `traceparent`, `correlationid`, `causationid`. Reserved: `partitionkey`, `expiresat`, `replyto`. `CloudEvent.ToJson()` /
`CloudEvent.Parse()`; when reading, unknown extensions are ignored, binary data is not supported.

## Subscribing

```csharp
[MessageType(Type)]
public sealed record ProviderCompleted(string Reference, int Amount, PaymentId? PaymentId = null) : INotice
{
    public const string Type = "payment-provider.PaymentCompleted.v1";
}

[Subscriber(Name)]
public sealed class ProviderWebhooks(IApp app) : IReceive<ProviderCompleted>, IReceive<ProviderRejected>
{
    public const string Name = "billing.provider-webhooks";

    public async ValueTask<Reaction> Receive(ProviderCompleted message, CancellationToken ct = default) =>
        await Find(message.Reference, message.PaymentId, ct) switch
        {
            null => new Reaction.Defer("no payment with reference {reference} yet", ("reference", message.Reference)),   // not yet: make it wait, never reject
            var p when Payment.Settled(p.Status) => new Reaction.Skip("payment already settled ({status})", ("status", p.Status)),
            var p => new Reaction.Run(new CompletePayment(p.PaymentId, message.Reference, message.Amount)),
        };
    …
}
```

- **A subscriber is the module's reaction to news that comes from outside.** Its name is permanent: it is the channel in authorization (the `deedwork:channel` claim) and part of the inbox key.
  Changing it breaks the subscriber's history. The identity is the sender's: the reaction and its command run as `system:{sender}`, and in the event log
  "who caused it" is the sender.
- **Reaction:** `Reaction.Run(command)` (for a command that returns a result, `Reaction.Run<TResult>(command)`, for example
  `new Reaction.Run<PaymentId>(new StartPayment(…))`; the result is ignored, success/rejection/conflict are handled the same), `Reaction.Skip(reason)` ("not for me"), `Reaction.Defer(reason)` ("not yet": it is
  retried after a delay, and when the limit is exceeded it fails with a warning). A subscriber can run a query (with the sender's identity, from its own channel); it does not run the command itself.
  The reason of `Skip`/`Defer` and the rejection message of the rule are stored and shown in the transaction chain and in stuck work: **do not put an exception message
  or personal data in them**. The reason is application text (multiple languages): it is written as a constant, and its translation is in the project's `texts.{language}.json`; the changing
  detail goes in as template + value (`new Reaction.Skip("role {role}: no enrolment", ("role", role))`; the placeholders of the template and the values must match,
  DW039). In a project that declares languages, a reason built with a variable is a warning (DW038). The row gets the filled text in the default language (`Reason`) and next to it the template
  and the values (`ReasonTemplate`, `ReasonValues`); the transaction chain shows it in the request's language ("Stored reasons", below).
- **Make the command that handles an external system's statement `[SystemOnly]`** (for example, `CompletePayment`: the reference and the amount are what the payment system says).
  If an unmarked command takes an entity's id, it becomes a button on that entity's page on the screen; a user cannot write the statement, and prefilling it from the record
  would make the comparison meaningless. The single gate runs a marked command only with the system identity (a subscriber runs it that way).
- The command runs through the single gate, **in the same transaction** as the message's inbox row; a nested command is forbidden (the unit being processed is a single pipeline transaction).
  The prohibition is also checked in the pipeline: if a command's handler calls another handler or the pipeline without going through the single gate (nested or
  one after another), it throws `NestedCommandException` before the second pipeline starts. Earlier only the single gate checked this: the second pipeline wrote
  "processed" for the message in its own transaction, and what the main command wrote was lost (on PostgreSQL; on SQLite the nested pipeline deadlocked and was retried).
  The subscriber's command must be in the module that owns the notice.
- **Business rejection contract:** if the sender needs to learn about the rejection, the rule does not reject; it accepts and publishes a rejection event.
- Shortcut with a mapping function: `services.AddDeedworkSubscription<TMessage>(name, type, m => command or null)` (null = skip); with a command that returns a result,
  `AddDeedworkSubscription<TMessage, TResult>(…)`.
- **Catalog and diagram:** `Deedwork.Core.Analyzers` finds, at build time, the commands that the subscriber class creates in its `Receive` method
  (the analyzers are attached automatically to a project that references `Deedwork.Core`, unless it is turned off with `DeedworkAnalyzers=false`); the developer tools show this in the catalog (the "Commands" column) and in the architecture diagram. In the diagram,
  a subscriber is a separate box for each message type it receives (its name is the message's short name, its subtitle is the subscriber): event → message box → command; in the module view,
  the names of the source events are written on the arrow that comes from another module (for example, Auth `MemberAdded, MemberRejoined` → `MemberJoined` → `EnrolMember`).
  For a local recipient with a mapping, the catalog shows the publication and the notice together (`com.example.auth.MemberAdded.v1 → enrolment.MemberJoined.v1`).
  The commands of a subscriber defined with a mapping function are not known.

**Reaction by kind of error** (the handler leases the row in a short transaction; the attempt is counted at the lease, even if the process dies while working):

| Situation | Reaction | Inbox state |
|---|---|---|
| Conflict, timeout (including the code's own cancellation, for example HttpClient; not when the application is shutting down) | Retried with an increasing, jittered wait; when `AttemptBudget` (10) is used up | `failed` |
| Infrastructure error: a database error that the provider calls transient (`DbException.IsTransient`: connection lost, server shutting down, resources ran out, deadlock; also what the save wrapped) | Retried; the attempt is given back (the budget is never burned). The wait grows with consecutive infrastructure errors per message (`RetryBase` × 2^(n−1), stops at `RetryMax`; counted in this process, any other result ends the series). The row is left, and the round continues with the next message; if the lease or the first read gives an infrastructure error, the round drops (the next round tries again) | unchanged |
| Unexpected exception; permanent database error (invalid value, constraint, schema: retrying does not fix it). The SQLite driver does not fill `IsTransient`: in SQLite every database error is here | The same counter, small limit `UnexpectedBudget` (3); stack trace in the log (7001) | `failed` |
| "Not yet" | Retried after `DeferDelay`, until `DeferLimit` has passed since the message was accepted | `deferred` → `failed` + warning |
| Unreadable data, a type the subscriber does not recognize | Stops immediately; the reason has only the type and the JSON path ("unreadable data (JsonException, path $.FeeId)"), never the value or the exception message | `invalid` |
| Invalid command, unauthorized, setup error | Stops immediately | `failed` |
| Rejection by the rule | No automatic retry; if the rejection waits for an event (`RetryOn`) it opens when that event arrives, and an operator can also open it with a reason ("Retry when an event arrives") | `rejected` |
| Subscriber says "not for me" | — | `skipped` |
| The subscriber is not registered (removed) | It is not closed, it waits; the budget is not burned. Its reason ("the subscriber is not registered") is visible in the transaction chain, and not visible in the stuck work list (an orphaned state is for a later version) | `received` |

The failure of one message (for example, its rejection could not be written) does not cut the rest of the round: that message is handled as above according to the kind of error, and the next message
is processed. The reason of the rule and of the subscriber is cut in the row at the limit of the `Reason` column (1000 characters) (PostgreSQL does not
write the longer one); the full text stays in the rejection event (`DeedworkInboxMessageRejected`).

## Receiving notices (announce)

The core has three kinds of operation: **ask** (`IQuery`, `app.Query`), **do** (`ICommand`, `app.Execute`: it waits until everything is done) and
**announce** (`INotice`, `app.Accept`). An external system's "this happened to me" message is a **notice**: its identity and structure are checked at the gate,
the module that owns it records it and a **receipt** comes back; the real work is done later, in the module's reaction (the subscriber). As a user
calls a command from the screen, an external system gives the notice through an adapter (HTTP webhook, queue …); both go through the same single gate and the same authorization
policy.

```csharp
// adapter (for example a laboratory's TCP listener), after it verified the sender and translated the message into a notice: the open entry is IExternalInbox
var outcome = await inbox.Accept(new VerifiedSender("lab"), counterpartStableId, new LabResultArrived(…), ct: ct);
// Ok(receipt)  → "we received it" (if the same id comes again, nothing is written, same receipt)
// Invalid     → an unregistered notice type ("type"), a notice with a non-nullable field left empty ("data", with the field's path: "$.Lines[1].Sku"),
//               a static check or an envelope field (with the field name)
// Forbidden   → an unregistered sender or a sender that is not registered for this notice; the authorization policy's rejection
```

The sender is the identity that the adapter verified. The id must be the other side's **stable** id (it is the duplicate-protection key; for example HL7 `MSH-10`,
the provider's event id); if it exceeds 200 characters it is reduced to a stable id. The framework's own transports (Deedwork ↔ Deedwork) use the inner gate with an envelope;
in a test, `services.AcceptNotice`.

**The ready-made webhook endpoint (`Deedwork.Messaging.Http`).** It translates a Standard Webhooks signed message into a notice:

```csharp
builder.Services.AddDeedworkWebhooks(builder.Configuration);        // Deedwork:Webhooks:{sender}: Keys, Tolerance (5 min), MaxBody (1 MB)
app.MapDeedworkWebhook("/hooks/payments", "payment-provider", w => w
    .Notice<PaymentCompleted>("payment.completed", data => new PaymentCompleted(data.GetProperty("id").GetString()!)));
```

- Provider-specific signature: `w.VerifyWith(IWebhookVerifier)` (the key is given as it is written in the settings); provider-specific body: `IdFrom`, `TypeFrom`,
  `TimeFrom`, `DataFrom`. Default: the id is the `webhook-id` header, the body is `{type, timestamp, data}`.
- Responses: accepted and duplicate `204`; an unmapped type `204` (ignored, log 7407); signature or time `401`; translation error `500` (the provider
  sends again, log 7406); size `413`; not `https`, a broken body, no id, or data that does not fit the rule `400`; the gate's other outcomes
  `403`, `422`, `409`, `503`. The error body is ProblemDetails; the fixed values of the `code` field are in `DeedworkWebhookCodes` (permanent contract: `signature`,
  `timestamp`, `too-large`, `https`, `body`, `id`, `mapping`, `invalid`, `forbidden`, `rejected`, `conflict`, `unavailable`).
- Stops at startup: a notice with no owner, an unauthorized sender (`AddDeedworkNotices(from: …)`), a type with no subscriber, a missing or (in the default verifier)
  broken key, the same sender on two paths or in both `Deedwork:Senders` and `Deedwork:Webhooks`.

- **Ownership:** a notice type goes to a single module (the owner of the integration). The module owns it in its own setup, without a sender:
  `AddDeedworkNotices<Module>(contracts…)` or, for all the contracts in the assembly, `AddDeedworkNotices<Module>(assembly)`. The sender permission belongs to the transport setting:
  a local recipient with a mapping gives it itself, and for an external sender the host says `AddDeedworkNotices<Module>(from: sender, contracts…)` (ownership + permission in a single
  call; one module can have several senders). If another module also reacts to the same news, it receives it from the owner through internal messaging; the external system
  does not know our modules. Two modules cannot own the same type.
- **Sender:** only registered systems (`AddDeedworkNotices` registers the sender's system identity). A user cannot send a notice (`Forbidden`):
  the work later runs on behalf of the sender, and a user's session at that moment cannot be rebuilt; a user calls a command.
- **Structure:** the type in the envelope → the contract; the data is read **strictly** (a missing field, or an empty value in a field that cannot be empty, is an error), and then the contract's static
  checks run as in commands (`[Min]`, `[Pattern]` …). A notice that does not pass is not written; the sender learns immediately.
- **Distribution:** in the owning module, one row for each subscriber that listens to that type, all with the same receipt, in one transaction.
- **Receipt:** `Receipt` (UUIDv7, ordered by time), stored in the inbox (indexed only if the application turns on the transaction chain indexes). A notice that comes again is not written, the stored receipt
  is returned; with concurrent first arrivals too, a single receipt remains.
- **Duplicate protection:** the key (verified sender, source, message id, subscriber): one sender cannot imitate another sender's ids
  and make that sender's real notice count as a "duplicate". The id of an external message can be derived from a name: `MessageIds.Of(source, providersEventId)`
  (UUID version 5).
- **Internal paths go through the same gate too:** in a local message between modules the sender is the name of the source module (in a local recipient with a mapping the permission is automatic;
  without a mapping, `AddDeedworkNotices<Target>(from: "billing", …)`), and in an immediate answer it is the name of the recipient.

**When a notice arrives (notes).** A message that comes from outside arrives in one or more of three situations; the note written on the contract gives the architecture
page's flow view the "what first, what next" information (the code does not know this by itself):

| Note | Meaning | Example |
|---|---|---|
| `[RespondsTo(typeof(Request))]` | The **immediate answer** to a request we published: it comes back with the answer of the request's transport call | "accepted with Y" for a payment request |
| `[Follows(typeof(Request))]` | It **can come after** our request: with a separate call, in its own time (it can be tied to more than one request) | the "completed", "rejected" webhook |
| `[Unprompted]` or no note at all | It comes **on its own**, it starts a new flow | the sales system's "order created" news |

```csharp
[MessageType(Type), RespondsTo(typeof(PaymentRequested))] public sealed record ProviderAccepted(…) : INotice;
[MessageType(Type), Follows(typeof(PaymentRequested))]    public sealed record ProviderCompleted(…) : INotice;
[MessageType(Type)]                                       public sealed record PaymentReceived(…) : INotice;   // on its own
```

- Notes must be true: the event it refers to must be a publication of the module that owns the notice and must go to a recipient that is the notice's sender; otherwise
  startup gives an error (so the page does not draw a flow that does not exist).
- Notes do not change behavior: an immediate answer that was not declared is also accepted, and only a warning is written (7103). That a notice can also
  come on its own requires the reaction that handles it to cover this too (for example, what happens if "completed" comes for an unknown payment is a business
  rule; the note only writes the fact).

## Sending: recipients and transport

- A **recipient** is registered in the publishing module: the recipient's name, the publication types it listens to (they must be among the module's publications), the transport and the target. The recipient
  set is fixed when the publication is sequenced: a recipient added later receives what comes after that sequence number; a publication with no recipient also gets a sequence number. The set
  comes from the records of the replica that sequences the publication: when you roll out the version that adds a recipient, follow the rule in [Version upgrade: adding a recipient](#version-upgrade-adding-a-recipient).
- **To a module in the same application, with a mapping** (if the modules do not know each other):
  `services.AddDeedworkLocalRecipient<SourceDb, TargetDb>(recipient, r => r.Map<Publication, Notice>(e => new(…)) …)`. The source's `[Published]` publication is translated into the target's
  own notice; the type and data of the envelope change, and the id, source, subject, time and correlation stay as they are (duplicate protection and the transaction
  chain are not broken). The types the recipient listens to derive from the mappings; the source module's name gets the sender permission for the mapped notices. The target must
  own the notices; it does not have to name a sender (checked at startup). A publication is mapped to a single notice in one recipient; more than one publication can be mapped to the same notice. Startup errors: no mapping at all, an event that is
  not the source's publication, the same publication twice, a notice with no type. **A mapping error is permanent** (the mapping code throws or the record cannot be read): a single attempt, `failed`, in the delivery record "permanent failure", the transport's reason in the field for the other side's text ("mapping failed (InvalidOperationException)"; for unreadable
  publication, the JSON path too: "(JsonException, path $.FeeId)"; never the exception message), the full type in `LastErrorType`, and the full type and stack trace in log 7104; because
  it would be the same in every attempt, it is not counted as "unknown" and not retried. Cost: for each transported message one read and one write of the data
  (a mapped send stays within a fixed allocation budget of about 2 KB, the `LocalTransportAllocationTests` budget; the time difference is within measurement noise).
- **To a module in the same application, without a mapping** (if the two sides speak the same language): `services.AddDeedworkLocalRecipient<SourceDb, TargetDb>(recipient, types…)`;
  the target must own these types with `AddDeedworkNotices<TargetDb>(from: "source", …)`.
- In both, the message enters the target's notice gate with the source module's name ("delivered" only after the record is finished); in the target, every subscriber
  that listens to that type gets a row. The local transport does not read the target's table: the status question is also asked through the gate (the notice gate's "was it received": was a message received from
  this sender with this source and id; for a sender without permission or an unrecognized type, no).
- **To a module in another application (remote transport, experimental):** the shared model is ready, the HTTP
  package is below. In the sending application `services.AddDeedworkRemoteRecipient<SourceDb>(recipient, transport, target, typeof(Publication)…)`:
  the types are an explicit list (only these go out to the network; each must be `[Published]`, DW042 at build time), the transport argument is a factory that creates an `IRemoteTransport` (which reports the timeout),
  the target is the name of the module in the receiving application (if not given, the recipient name; the envelope's `deedworktarget` extension). In the receiving application
  `services.AddDeedworkRemoteSender<TargetDb>(sender, r => r.Map<Publication, Notice>(e => new(…)))` (the line is the same as in the local recipient; the wire type comes from the sender
  name and the `[Published]` name, the prefix is the receiver's or `r.Prefix(…)`) or, without a mapping, `AddDeedworkRemoteSender<TargetDb>(sender)` + the module's
  `AddDeedworkNotices(from: sender, …)`. The target module's name comes from the context's name (`EnrolmentDbContext` → `enrolment`). The transport gives the envelope, with the
  sender whose signature it verified, to the remote inbox (map → gate; "did it arrive" looks only at that sender's messages; the error the transport counts as transient:
  a database error that the provider calls transient, or an expected answer that did not arrive). The remote inbox and the sender registration are internal parts of the framework (the framework's transport packages use them with internal access,
  so in this version a third party can write the sending side of a transport but not the receiving side). The transport package marks in the receiving application from which transport the sender is accepted
  (`AddDeedworkRemoteSenderVia(sender, RemoteTransports.Http | RabbitMq)`); if there is at least one mark, every registered sender must be in at least one transport (at startup). In a brokered transport
  "sent" = "the broker accepted it": if the receiver cannot take the message at the gate it sends it back to the sender, and the transport gives this to `RemoteRefusals.Refused(module, recipient, message, attempt stamp, reason)` at the sender (`AddDeedworkRemoteRefusals<Source>()`): the delivery record becomes a permanent failure (visible in stuck work,
  `RetryDelivery` reopens it). It applies only to its own attempt (`OutgoingMessage.AttemptStartedAtMs`, the same as in the record; if after the operator's
  retry no new attempt has started, it does not apply) and it releases the lease (a late "sent" is not written over a refusal that came before the confirmation).
  At startup: a remote sender's name cannot be the same as the local module names, the inbox ids and the recipient names (the same system identity); the target must own the mapped
  notice; a sender without a mapping must be permitted for a notice at the target; the remote recipient's module must have `AddDeedworkDelivery`;
  the transport's timeout must be shorter than half of the remote lease. **A separate lane:** a separate sender and loop send the records of remote recipients
  (internal; the settings are `DeedworkDeliveryOptions.Remote`: lease 2 min, budget 20, longest wait 30 min, 20 records per round); the local round does not
  take them, so a slow or dead remote recipient does not hold up local delivery. In a module with no remote recipient the delivery query does not change. If the recipient says "try
  again after this long" (`SendResult.RetryAfter`), the wait is the larger of the two and does not exceed `RetryMax`. Envelope signature: `MessageSignature` (Standard Webhooks v1).
- **Over HTTP (`Deedwork.Messaging.Http`, experimental):** at the sender `services.AddDeedworkHttpRecipient<SourceDb>(recipient, configuration.GetSection("Deedwork:Remote:recipient"), target, typeof(Publication)…)` (settings: `Url` https, `Keys` `whsec_…` (the first one signs), `Timeout` 30 s, `MaxBody` 1 MB; a named `HttpClient`
  `"Deedwork.Remote." + recipient`, redirects are not followed). At the receiver `services.AddDeedworkMessagesEndpoint(configuration)` (`Deedwork:Messages`: `Path` `/deedwork/messages`,
  `MaxBody`, `Tolerance` 5 min; `Deedwork:Senders:{sender}:Keys`) and `app.MapDeedworkMessages()`: `POST /deedwork/messages` (the envelope in the body,
  `application/cloudevents+json`) and `GET /deedwork/messages/{target}/{sender}/{id}` ("did it arrive"). Without sign-in and without antiforgery: the identity is the Standard
  Webhooks v1 signature (`webhook-id` = the envelope's id, `webhook-timestamp`, `webhook-signature`; over the raw bytes, the key from the `source` in the body;
  at a key change, more than one key or signature), the contract version is `deedwork-messaging-version: 1`. HTTPS only (except in development a request from this machine:
  the other end of the connection is local and `Host` is local; a setup that terminates TLS at a proxy passes the scheme on with `UseForwardedHeaders`). Results: 204 delivered (a duplicate too); 400 `invalid`/`mapping`/
  `target`/`https` permanent, `version` transient; 401 `signature`/`unknown-sender` permanent, `timestamp` (clock difference) transient; 403, 413, 422 permanent;
  404, 408, 409, 429/503 (`Retry-After`), 5xx, could not connect transient; a timeout or a disconnect after the request went is unknown (first
  "did it arrive" is asked). The error body is ProblemDetails with a fixed `code`; the input is not reflected. Rollout order: first the receiver (the endpoint and `AddDeedworkRemoteSender`),
  then the sender; when removing, first the recipient at the sender. At startup: the address is https, the keys are valid; at the receiver every remote sender has a key
  (except a sender accepted through a broker: it is not accepted from HTTP), and every sender that has a key is registered.
- **Reverse proxy (if the proxy terminates TLS):** the endpoint accepts only a request that comes with HTTPS (`IsHttps`). If a proxy (nginx, load balancer,
  container gateway) terminates TLS and forwards to the application with HTTP, the application sees the request as HTTP and the endpoint rejects every request with `400 https`. Accept the scheme that
  the proxy reports, and only from a proxy you trust (so that nobody else can skip the check by writing `X-Forwarded-Proto: https`):

  ```csharp
  builder.Services.Configure<ForwardedHeadersOptions>(o =>
  {
      o.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto;
      o.KnownProxies.Add(IPAddress.Parse("10.0.0.5"));   // the proxy's address (or o.KnownIPNetworks)
  });
  …
  app.UseForwardedHeaders();   // first: before HSTS, routing and the endpoint
  ```

  The sample application turns on HSTS in production and limits the allowed hosts in `appsettings.Production.json` (`AllowedHosts`).
- **Over RabbitMQ (`Deedwork.Messaging.RabbitMq`, experimental; RabbitMQ 4.3+):** on both sides `services.AddDeedworkRabbitMq(configuration)` (`Deedwork:RabbitMq`:
  `Uri` `amqps://user:password@host/vhost`, `amqp` for a local address in development; `ClientName`, `RetryBase` 1 s, `RetryMax` 1 min (shorter than the broker's
  `consumer_timeout`), `RunInBackground`). At the sender `services.AddDeedworkRabbitMqRecipient<SourceDb>(recipient, configuration.GetSection("Deedwork:Remote:recipient"), target, typeof(Publication)…)` (`Timeout` 30 s: publish and confirm,
  by the application's clock; `MaxBody` 1 MB). At the receiver `AddDeedworkRemoteSender` (as in HTTP) and
  `services.AddDeedworkRabbitMqInbox(configuration)` (`Deedwork:RabbitMq:Senders:{sender}:User`: the senders accepted from the broker and the broker users;
  one user can be given to more than one sender: modules in the same application; a sender that is not in the list is not accepted from the broker; `MaxBody`).
  - **Layout:** `deedwork.messages` (direct; key = target module) → the target queue `deedwork.{target}` (quorum; delivery limit 20, `at-least-once` dead-lettering,
    `reject-publish`; these arguments are fixed, to change them use a RabbitMQ policy); the refused ones `deedwork.dead` (headers, `deedwork-sender`) →
    the sender's `deedwork.dead.{sender}` (no delivery limit); quarantine `deedwork.{target}.quarantine`. The receiver sets up the target and quarantine queues, the sender
    sets up the refused queue; both set up the exchanges. The target name cannot be `messages`, `dead`, cannot start with `dead.`, and cannot end with `.quarantine`.
  - **Identity:** the sender writes its connection's user into the message's `user_id`, and the broker rejects it if it differs (RabbitMQ "validated user-id"; 406).
    A user with the `impersonator` tag can write on behalf of someone else: it must not be given. Recommended permissions (per virtual host; names `Regex.Escape`d):
    sender (modules M) configure `^deedwork\.(messages|dead|dead\.(M))$`, write `^deedwork\.(messages|dead\.(M))$`, read `^deedwork\.(dead|dead\.(M))$`;
    receiver (targets T) configure `^deedwork\.(messages|dead|(T)|(T)\.quarantine)$`, write `^(deedwork\.(dead|(T)|(T)\.quarantine)|amq\.default)$`,
    read `^deedwork\.(messages|(T))$`; an application that is both gets the union. Only receiving applications write to `deedwork.dead`.
  - **Results (sender):** the broker confirmed → "sent" (the broker accepted it); it came back (no target queue: the receiver has not set it up yet) or the broker
    rejected it → transient; no connection (sending does not try to connect) → transient; access refused (403) or `user_id` mismatch (406) → permanent;
    the confirmation did not arrive in time or a disconnect after publishing → unknown: the broker cannot be asked "did it arrive", it is sent again with the same id (the receiver's
    duplicate protection stops a second run for as long as it keeps the record; if the receiver turns on inbox retention cleanup, give the recipient's SafeRetryWindow setting that period, and an older unknown send is left to the operator). Body limit → permanent.
  - **Receiver:** identity (`user_id` → senders; `deedwork-sender` is in that set) → contract version → structure → gate. Entered the gate → ack. Could not enter the gate
    (`invalid`, `forbidden`, `rejected`, `mapping`, `target`, `too-large`) → first, if the envelope could be read, is it already in the inbox (so a stale copy does not spoil what was accepted), and if not,
    it is sent back to the sender (`deedwork.dead`, `deedwork-refused` code), ack. The gate's conflict, an expected answer that did not arrive and a transient database error → wait, put back (unlimited;
    `basic.nack` does not burn the delivery limit since RabbitMQ 4.3). An unsupported version and an exception that is the same every time → after 5 attempts it is sent back with
    `version` / `error` (a message that is put back returns to the head of the queue: no message holds up the queue indefinitely). A message whose identity
    cannot be verified → quarantine (`deedwork-quarantine`). Prefetch 1: if the process crashes, only the delivery count of the message in hand goes up; at the delivery
    limit the broker leaves the message to the sender.
  - **Sender:** it listens to `deedwork.dead.{module}`; a refusal makes the delivery record a permanent failure (`RemoteRefusals`; "broker: the receiver refused it:
    {code}" or "broker: the receiver could not process it ({reason})"); it is visible in stuck work, `RetryDelivery` reopens it. Only what the broker left is accepted if it is the sender's own
    publication (`user_id`). If the record cannot be written, the message stays in the queue.
  - **Connection:** one per application; set up not at startup but by the connection guard (the application starts while the broker is down, the messages wait at the sender).
    At every (re)connection a server check: version 4.3+, the layout can be set up; if it fails the loops do not run and the guard tries again at intervals.
    The client's automatic recovery is off (the guard manages disconnection). The health check is `services.AddHealthChecks().AddDeedworkRabbitMq()`
    (`deedwork.rabbitmq`): connected → healthy, unreachable → `Degraded`, version, layout or identity refusal → unhealthy.
  - **Rollout order:** first the receiver (it sets up the target queue), then the sender (in the reverse order the sender waits); when removing, first the recipient at the sender
    (in the reverse order the messages are sent back with `forbidden`/`target`).
- **To an external system (adapter):** an external system does not speak our format (an HL7 line, a SOAP
  envelope, the provider's own JSON). The application writes only the translation (`IExternalTransport`); the delivery row, the retry, not sending blindly in the "did it go, it is not
  known" state, and showing the stuck work on the operator screen are the framework's:

```csharp
services.AddDeedworkExternalRecipient<LabDb>("lab", sp => new LabOrderAdapter(…), typeof(TestOrderPlaced));   // explicit list; each one is [Published] (DW042)

public sealed class LabOrderAdapter : IExternalTransport
{
    public TimeSpan Timeout => TimeSpan.FromSeconds(5);   // upper limit of a single send (shorter than half the lease of the separate lane: checked at startup)

    public async Task<SendResult> Send(OutgoingMessage message, CancellationToken ct = default)
    {
        var order = message.Event<TestOrderPlaced>();     // event-typed; any other event throws InvalidOperationException (ask with message.Is<T>())
        var control = message.Envelope.Id;                // stable id: goes to the other side as the message id (the same on resend)
        // … convert to the other side's format, send, read the reply …
        return SendResult.Replied(new LabOrderAccepted(order.TestOrderId));   // if the other side replied right away: typed immediate reply
        // DeliveryResult.Delivered (delivered without a reply), Transient (did not go, try later), Unknown (unclear whether it went),
        // new SendResult(DeliveryResult.Permanent) { Reason = "…" } (permanent; the reason is shown to the operator)
    }
}
```

  - **Separate lane:** external recipients are sent in the same separate loop as remote recipients (its own lease, budget, longest wait:
    `DeedworkDeliveryOptions.Remote`); a slow or down external system does not hold up other deliveries.
  - **Default under uncertainty: do not resend.** The safe retry window of `IExternalTransport` is zero by default: it is not known whether
    the other side rejects the same id a second time, and a blind resend can cause a duplicate record. An uncertain send becomes
    stuck work; the operator checks the other side and says "send anyway" or "mark as sent" (below). If the other side blocks duplicates by id,
    the adapter defines `public TimeSpan SafeRetryWindow => …` (the property must be on the class that implements `IExternalTransport` directly: an adapter
    derived from a base class restates the interface in the class declaration, otherwise the property does not count); if it can query the status, it
    implements `IMessageStatusQuery` and the uncertainty resolves by itself.
  - **External webhook recipient (ready-made; `Deedwork.Messaging.Http`):** we announce our publications with Standard Webhooks:
    `services.AddDeedworkWebhookRecipient<BillingDb>(configuration, "accounting", typeof(PaymentCollected))`; the setting is
    `Deedwork:WebhookRecipients:accounting` (`Url` https, `Keys` (the first one signs), `Timeout` 30 s, `SafeRetryWindow` 24 hours: the recipient is expected to block duplicates by `webhook-id`).
    The body is `{type, timestamp, data}`; the headers are `webhook-id` (the message id), `webhook-timestamp`,
    `webhook-signature`. Response: 2xx is delivered; `408`, `409`, `425`, `429`, 5xx try later (`Retry-After` is honored only on the last two); `410` and the other 4xx, 3xx are permanent
    (including `404`: for an external address it means a wrong address); a timeout and a connection drop after sending are uncertain. The administrator writes the address: there is
    no private-network address block (SSRF); a setup where external subscribers write their own address is the job of a separate module.
  - The base of the contract is `IMessageTransport` (a permanent contract): with `AddDeedworkRecipient` a transport that receives the envelope as JSON can also be written.

```csharp
public interface IMessageTransport
{
    Task<SendResult> Send(OutgoingMessage message, CancellationToken ct = default);   // envelope + subscriber + target
    TimeSpan SafeRetryWindow { get; }   // how long the other side remembers the duplicate-protection key
}
public interface IMessageStatusQuery    // optional: "did this message arrive?" (+ the reply, if any)
{
    Task<StatusResult> QueryStatus(OutgoingMessage message, CancellationToken ct = default);
}
```

| Transport result | Meaning | What the sender does |
|---|---|---|
| `Delivered` (+ optional reply) | The recipient wrote it to its own store | the reply enters through the gate as a notice from the recipient; then `sent` (if the gate does not accept the reply, the delivery still counts as sent: its reason is "immediate reply not accepted", and the gate's result is stored as the other side's text) |
| `Transient` | Not accepted, can be resent | Retries with increasing wait; does not create uncertainty |
| `Permanent` | Permanent error | `failed`; the reason of the delivery record is "permanent error", and the adapter's reason (`SendResult.Reason`) is stored raw in a separate column (`RemoteReason`; not translated). The reason is shown in the transaction chain ("Other side's reply") and in stuck work: do not put an exception message or personal data in it |
| `Unknown` or an exception (including the transport's own cancellation, e.g. an HttpClient timeout) | It is not clear whether it was accepted | The attempt counts as uncertain: the next attempt asks the status first; if it cannot ask, it sends with the same key only within the safe window (measured from the first uncertain attempt); if the window has passed it does not send and the row stays `failed`. If the status query throws, the result stays unknown: it is not sent, and the status is asked again with increasing wait (counts as an attempt; log 7107) |

- The duplicate-protection key is **the message id**; the adapter passes it to the provider. No transaction is open during the transport call.
- **Immediate reply** (e.g. "accepted with Y"): returns with the transport result or with the status query and is **a notice from the recipient**: the module
  that claims its type receives it with `AddDeedworkNotices(from: recipient's name, …)` (if there is no registration, the reply is not accepted, and the reason is visible in the delivery record). Its id
  is derived from the request's id (`MessageIds.ReplyTo`): the same reply does not enter twice, and the late reply of a sender that lost its lease does not enter a
  second time either; even if the process dies after acceptance, the reply is recovered from the status query.
- The sender leases the row conditionally (counts as an attempt); it writes the result only with the lease's mark: a sender whose lease has passed cannot write over it.
  A delivery whose recipient was removed does not close, it waits.

## External operations that need an immediate answer (the screen waits)

A call that writes to an external system is not made inside the command (the command's transaction cannot wait for the external system, and cannot undo the call if it fails). The pattern:

1. The command writes the record as "waiting" and publishes the request (one transaction).
2. The external recipient's adapter sends the request; if the other side replies right away, the reply is a typed immediate reply (`SendResult.Replied`); if it replies later,
   it arrives as a notice (`IExternalInbox`).
3. The subscriber applies the reply to the record ("accepted", "concluded").
4. The screen waits: the page is marked with `[Page(…, RefreshWhile = "Status == Waiting")]`; while the record is "waiting" the detail refreshes itself, shows the result
   once the reply is processed, and stops ([UI standard](/ui-standard) section 4.1). An API client polls the record itself.

5. **If the reply never comes:** while publishing the request, the command also sets up a timed follow-up work ("when the reply time is up, if the record is still waiting, mark
   it unanswered": `…FollowUp(new ExpireTestOrder(id, deadline), at: deadline)`, see "Follow-up work"). If the reply comes in time, the job is skipped when its time comes;
   if it does not, the record becomes "unanswered" and the waiting page shows this by itself (the refresh condition no longer holds). A late reply is handled by the subscriber's
   rule (e.g. a late acceptance is skipped, a late result is still processed). The alarm (telling someone) is the application's job: a subscriber to the "unanswered" event
   or a list of waiting records.

Only **reading** from an external system (e.g. an exchange-rate query) is not this pattern; it is an external data source ([External data sources (Deedwork.External)](/external-sources)). The delivery
row and the incoming message are visible on the operator screen.

**Notice contract file.** The contract to give to an external team that will send us notices is in the developer tools' catalog (in development only, from the local address):
`/_deedwork/catalog/notices.schema.json`. For each notice type it lists the owning module, the systems that can send it, and the data's
JSON Schema (from the same information as the gate's strict reading: a non-nullable field is required; ids are strings, Guid ids are `uuid`). In production there is no such
endpoint: the gate does not tell a foreign sender which types it recognizes.

## Operator commands

Operator commands pass through the single gate (the authorization policy asks by request name and does not see messaging records); the decision is written to the module's event log as an **audit event**
with its "who"; the package changes the row in the same transaction:

| Command | From which status | Result | Audit event |
|---|---|---|---|
| `RetryDelivery(message, subscriber)` | `failed`, `abandoned` | `pending`, attempt counter zero; the uncertainty rule stays in force (a send with an unknown result is still not sent if the window has passed and the status cannot be queried) | `DeedworkDeliveryRetried` |
| `AbandonDelivery(message, subscriber, reason)` | `pending`, `sending`, `failed`, … | `abandoned`; if it is being sent, the result that returns late is not written | `DeedworkDeliveryAbandoned` |
| `ResendDelivery(message, subscriber)` ("send anyway") | `failed`, `abandoned` **and the result is uncertain** | `pending`, attempt counter zero, the uncertainty is lifted: it is sent with the same message id. If the other side has received it and does not block duplicates by id, a duplicate record results: the operator first verifies that it is not on the other side | `DeedworkDeliveryResent` |
| `MarkDeliverySent(message, subscriber)` ("mark as sent") | `failed`, `abandoned` **and the result is uncertain** | `sent` (reason "the result was unknown; the operator marked it as sent"), not resent; no immediate reply was received, the result arrives later as a notice | `DeedworkDeliveryMarkedSent` |
| `RetryInboxMessage(sender, source, message, subscriber, reason?, template?, values?)` | `rejected`, `failed`, `invalid`, `abandoned` | `received`, attempt counter zero, first arrival time the same; `Reopened` increases, `ReopenReason` = the reason (with its template; the framework's wait round supplies it); the rejection's basis is deleted | `DeedworkInboxMessageRetried` (version 3: reason; version 4: template, values) |
| `AbandonInboxMessage(sender, source, message, subscriber, reason)` | `received`, `deferred`, `failed`, `invalid`, `rejected`, `unmarked` | `abandoned`; the handler does not take it again | `DeedworkInboxMessageAbandoned` |

A decision from a status that is not allowed is rejected; if the row changes between the decision and its application, it is a conflict (409). Rejections are named (in the result
`Outcome.Rejected.Code`): `AllowedStatus` (cannot be done in this status), `ReasonLength` (the reason limit was exceeded), `MessageFound` (the message was not found),
`UncertainOnly` (the delivery's result is not uncertain). **A delivery with an uncertain result:** the other side may have received the message (the send returned "unclear" or
the process died while sending) and the status cannot be queried; "retry" keeps the uncertainty (if the safe window has passed it is still not sent), and the way out is these two
decisions. For a recipient that has a status query, or whose safe window has not passed, the uncertainty resolves by itself. The audit events of an incoming message
are written to the message's work (its correlation), and their cause is the event that opened the waiting message when there is one, otherwise the message's id: they appear in the transaction chain
under the message (earlier events are in their own work).

## Stuck work

Background work that will not move on by itself is listed through the single gate: `app.Query(new ListStuckWork(module, kind, status?, tag?))`.
The module is the name of the context (e.g. `EnrolmentDbContext`, as in the transaction chain); the kind is `StuckWorkKind.Inbox` or `StuckWorkKind.Delivery`. The authorization
policy decides by request name (`ListStuckWork`).

| Kind | Statuses counted as stuck | Order |
|---|---|---|
| Inbox | `rejected`, `failed`, `invalid`, `unmarked` | time of intake, then key |
| Delivery | `failed` (`orphaned` is also listed; the framework itself never moves a row to this status) | message id (ascending by time), then recipient |

### Operator screen (Deedwork.Messaging.Web)

The stuck work screen, in production too: `builder.Services.AddDeedworkMessagingScreens()` (the screens require `AddDeedworkScreens`/`MapDeedworkScreens` and messaging to be on).
The address is `/operator/stuck?module=&kind=&status=&tag=&page=`; in the menu "Stuck work", only for someone who is allowed `ListStuckWork`. It is not a live feed:
when the page opens or is refreshed it reads the persistent tables (no push from the server, no polling).

- **List:** a choice of module and kind (the application's registered sources; the module without the "DbContext" suffix; first the incoming messages of all modules, then
  the deliveries: when the address names no module and kind the first is selected, because most stuck work builds up in the inbox), a status and tag filter, and
  `Listing.PageSize` rows per page. An unknown module or kind is 404; a status that is not a stuck status and a malformed page are 400.
- **Decisions:** on the row "Retry" (if the status allows it: `OperatorDecisions.CanRetry`) and "Abandon" (a reason is required). On a delivery with an uncertain
  result (`StuckWork.Uncertain`, `OperatorDecisions.CanResolveUncertain`) a note and two more decisions: "Send anyway" and "Mark as sent"; both of them
  first ask the operator to confirm that the other side was checked. The endpoints are
  `POST /operator/stuck/retry`, `/operator/stuck/abandon`, `/operator/stuck/resend` and `/operator/stuck/mark-sent`; the commands are the operator commands above, through the single gate: authorization, rule, audit event
  exactly the same. The result codes are the same as those of the general command endpoint: 400 (reason empty), 422 (rule: cannot be done in this status, reason too long), 403, 409. Then the list
  is redrawn with the same filter.
- **Content:** never in the list. When "Show data" on a row is clicked, the `ShowStuckMessageData` query (a separate authorization name) returns the data of a single message
  (for an incoming message the row's data, for a delivery the publication's data; only a stuck row). The response is `Cache-Control: no-store`; if it is rejected, only on that row
  "You are not allowed to see this message's data." (403).
- **Authorization:** the screen does not ask for authorization; buttons are hidden as a convenience (`ScreenAccess`: on the package's addresses the add-on's request names are asked in the same bulk
  question as the screen names; on other screens they are not asked, and on a full page only the menu entry's request is). The same commands and the query are also in the API, only with
  `DeedworkApiOptions.Framework = true`.
- **Customization:** a component named `AppStuckWork` in the application's custom screen assembly replaces the page (parameters: `Ctx`,
  `Screen` = `StuckWorkScreen`).
- **"Run now" is not in production:** the loops run by themselves in production; with many replicas a manual round brings races and load. In development the developer tools' catalog page has,
  per module, "Run a round now" (README, "Developer tools and the catalog").
- **CSS:** the screens' class list is added to the application's Tailwind entry: `@source "../obj/deedwork/styles/deedwork-messaging-classes.txt";` (the package's build step
  copies the list into the project's `obj/deedwork/styles/` folder before the build; [Getting started](/getting-started)).

**Stored reasons (multiple languages).** Every reason the framework writes (`MessagingReasons`: "recipient is not registered", "attempt budget spent: …", "follow-up chain broken: …" …),
the rule's rejection, and the subscriber's reason are written to the row in four parts: `Reason` (the full text in the default language; old readers see this), `ReasonTemplate` (the translation key),
`ReasonValues` (the values, JSON; a value can itself be a reason, one level deep), `RemoteReason` (the other side's raw text: the adapter's reason, why the reply was not accepted; not translated). The transaction chain builds the reason in the request's
language (`StoredTexts.Show`); stuck work (`StuckWork`) gives the data as it is (`Reason` in the default language, with the template, values and remote text next to it: the client builds it in its own language).
A reason without a template is shown as it is: rows written before this version, the operator's reason, a technical name (exception type, result type). The reopen reason is the same (`ReopenTemplate`, `ReopenValues`). If a template's text
changes later, old rows are keyed with the old text: they are shown in the default language. The rejection event is `DeedworkInboxMessageRejected` version 3 (`Template`, `Values`),
the reopening is `DeedworkInboxMessageRetried` version 4 (`ReasonTemplate`, `ReasonValues`); old versions can be read.

Follow-up work ("Follow-up work", below) is also an inbox row: its subscriber is `deedwork.follow-up`, its message type is the job's command name. The reason of a rejected untimed follow-up work
starts with "follow-up chain broken: …" (a rejected timed one is closed as skipped and is not stuck work); a step that exceeds the chain limit is `failed` with the reason "follow-up chain limit exceeded".

- **No copy of the data:** the list is read from the rows themselves; the status is in one place. The count and the page are read from the partial index of stuck work (only rows in a stuck
  status; in the inbox `Status, ReceivedAtMs`, in delivery `Status, MessageId, Subscriber`); sorting is done only over stuck rows. The query carries the set of stuck statuses as its condition even when a single status is asked
  (the database uses the partial index only that way).
- **The polling and report indexes are partial:** processed rows stay in the table (they are deleted only if a retention period is set: "Retention and cleanup", below); the polling index
  (`NextAttemptAtMs, MessageId`) holds only open rows (in the inbox `received`, `deferred`; in delivery `pending`, `sending`), and the report index
  holds only stuck rows. So polling and the report do not slow down as closed rows pile up, and the index stays small (the order is the index's order). Cost: a write per
  message is somewhat more expensive inside the database on PostgreSQL (the cost of the report index; the polling index alone made no difference; leaving the report without an index would be a table scan on a large table).
  The plans are locked on both providers (`InboxTests.IndexPlans`, `StuckWorkTests.Plans`; its trace in the schema is `FrameworkFootprintTests`).
- **Basis:** if a rule rejects the subscriber's command, the records the rule read and the tags it declared with `DependsOn` (`RejectionBasis`)
  are written to `DeedworkInboxBasis` in the same transaction as the row (indexed by tag). If the row is not closed with that lease (another worker took it), the basis is not written either.
  It is not written on any path other than a rejection. A record looked up with `FindAsync` and not found is also in the basis (below); a record looked up with a conditional query
  (`SingleOrDefaultAsync(x => …)`) and not found does not appear in the basis: a rule that depends on absence says `db.DependsOn(id)`.
  A delivery has no command, so its basis is empty.
- **By tag:** when `Tag` is given, only the work whose basis has that tag (e.g. "stuck work that depends on this organization").
- **Waiting:** if a rejected message is waiting for an event, `StuckWork.Waiting` shows it ("Event tag", e.g. `OrganizationRecorded organization:…`); the transaction chain
  page (`/_deedwork/chain`) also shows it in the incoming message step with the "Waiting for" field (a conditional wait is marked "(conditional)"), and on a reopened message with the "Reopened"
  (how many times) and "Reopen reason" fields.
- **`unmarked` ("processed not written"):** the command returned successfully but "processed" was not written to the row (the participant did not run: a setup error). The command
  has written; running it again applies it twice. So it is not reopened, only abandoned (before, it was `failed` and the operator could reopen it: a double-apply hole, now closed).
- **Reopening:** a rejected message can also be reopened. Not a copy, the same row: it is processed as if it had just arrived
  (attempts zero), the first arrival time is kept; `Reopened` shows how many times it was reopened, `ReopenReason` why it was reopened; who opened it is in the audit
  event. It is safe, because "processed" is written in the same transaction as the command: the command of an unprocessed row has written nothing.
- **The move to `unmarked`:** before this version, "processed not written" was written as `failed`. An application that uses migrations adds this conversion to its migration (the table name is
  `MessagingTables.Inbox`, by default `DeedworkInbox`): `UPDATE "DeedworkInbox" SET "Status" = 'unmarked' WHERE "Status" = 'failed' AND "Reason" = 'komut başarılı ama ''işlendi'' yazılmadı (katılımcı kayıtlı değil mi?)'` (`InboxStatus.UnmarkedReason`). The operator and the wait also do not reopen a row that was not converted (it is recognized from its reason).
- **Extension:** another package adds its own stuck work with `IStuckWorkSource` (one per module + kind, a scoped registration).
  Messaging registers its own two sources with `AddDeedworkInbox` and `AddDeedworkDelivery`.

## Retry when an event arrives

If a rule rejects the command that runs as the reaction to an incoming message, the rejection itself says which event it is waiting for. When that event
is written the message is retried by itself; the command runs again and decides again with its own rule:

```csharp
// the student membership arrived before its organization (EnrolMember): it is retried once the organization record is written
var organization = await db.Organizations.FindAsync([cmd.OrganizationId], ct);
if (organization is null)
    return Decision.Reject(MembershipRules.OrganizationOpen).RetryOn<OrganizationRecorded>(cmd.OrganizationId);

// waiting for a state: when money arrives in the account or the limit is raised; if the balance is still not enough the command rejects again and waits again
if (account.Balance < invoice.Amount)
    return Decision.Reject(BalanceEnough).RetryOn<MoneyDeposited>(cmd.AccountId).RetryOn<CreditLimitRaised>(cmd.AccountId);

// optional condition: on waking it is asked before the command; if it does not hold, the message goes back to waiting (it reads state, and can look at what is not in the event)
    return Decision.Reject(BalanceEnough).RetryOn<MoneyDeposited>(cmd.AccountId, when: new BalanceCovers(cmd.AccountId, invoice.Amount));

public sealed record BalanceCovers(AccountId Account, decimal Amount) : IRetryCondition<BillingDbContext>
{
    public async ValueTask<bool> Ready(RetryContext<BillingDbContext> c, CancellationToken ct) =>
        (await c.Db.Accounts.FindAsync([Account], ct))!.Balance >= Amount;   // c.EventType, c.EventId: the event that woke it
}
```

- **Only in the reaction to an incoming message:** in a command that a user runs, `RetryOn` is ignored (the rejection returns to the user, there is no waiting message);
  the distinction is not by the command's type but by that run. If it is called in an accept decision it is an error (a definition error).
- **Several `RetryOn` calls mean "or".** The record must be one the rule read (loaded, or looked up with `FindAsync` and not found):
  only that way is its position at the time of the rejection known, so an event written in between is not missed. If an unread record is given, the pipeline raises a clear error; if the record
  is depended on without loading it (e.g. a count), first `db.DependsOn(id)`.
- **No limit on the count:** every wake-up comes from a new event; a rejection writes no event and cannot wake itself. In the balance example, if two deposits
  are not enough, the third is: three wake-ups, one record.
- **A rejection waiting on several records** locks the records' marker rows in tag order (the same order as the guard): two concurrent
  rejections do not lock each other. A provider's concurrency error in the participant's command (a deadlock, serialization on PostgreSQL) is a conflict as the pipeline's result
  (409, as in save); if the rejection conflicts, it is retried with increasing wait.
- **If the condition code repeats the rule,** the two must be changed together (drift: either it never wakes or it wakes for nothing). It is stored in the wait row with its type and
  its data (JSON); the type is resolved only from conditions in the module's assembly and those seen with a rejection in this process. If it cannot be resolved or
  it throws, the message is opened and the command's rule decides (7304, 7305).
- **Persistent name (`[StoredName("…")]`):** the wait row stores the condition by its full name (namespace + class); if the namespace or the class name changes, the condition
  of the rows written before that deployment cannot be resolved: the message is opened, the rule runs again (7304), and the wait ends early. For a class that will be renamed, first give
  a persistent name (like `[EventName]` on events): the row is written with that name and the class's name is free. A persistent name added later
  does not break old rows (those written with the full name are also resolved). The length (DW024) and the use of the same name on two classes (DW040) are checked
  at build time.

**A record that is not found, without developer work.** `Deedwork.Core.Analyzers` redirects the EF `FindAsync` calls in the project to the framework's
helper at build time (the compiler's interceptor feature; `Deedwork.Core.Generated` is added to `InterceptorsNamespaces` automatically by the build file the package ships, so there is nothing to set).
The forms it intercepts, each with its two signatures (`(keys, ct)` and `params`), as direct calls: `db.Orders.FindAsync(…)`,
`db.Set<T>().FindAsync(…)`, `set?.FindAsync(…)`, on a generic `DbSet<T>` (a general wrapper), `db.FindAsync<T>(…)` (through `Set<T>()`, like EF itself)
and `db.FindAsync(typeof(T), …)`; even if the record type is private, nested, or file-local. The forms that cannot be intercepted are a build
error (`DW006`): synchronous `Find` and `Find`/`FindAsync` given as a method group. The add-on is attached automatically to every project that references `Deedwork.Core`
(README "Developer tools and the catalog"); in a project where it is turned off with `DeedworkAnalyzers=false`, no lookup is intercepted:
an application that has a handler, a subscriber, a published event (`AddDeedworkOutbox`) or a claimed notice (`AddDeedworkNotices`) in such an assembly does not start
(`MessagingStartupException`, with the assembly's name and what to look at; the assembly's generated table does not have the add-on's mark,
`CompiledTables.Analyzed`; also in an application that only publishes and has no inbox set up). The same fallback of the core also checks the handler's assembly.
While a command's rule runs (a user's command too) and while the rejection basis is collected (inbox), if the record does not exist, first the record's tag position is taken and then the record is looked up again: a record that arrives in between is seen,
and the decision depends on the record that does not arrive. If the record is found, or outside a command's rule (a query handler, a screen, subscriber code), the lookup returns as it is. The developer does not write `DependsOn` by hand or
the second read. Out of scope: a conditional query (`SingleOrDefaultAsync(x => …)`; `DependsOn` by hand). An untracked read in a rule
(projection, count, `AsNoTracking`) written without `DependsOn` gives the build warning `DW005` (README "Build-time checks").

**How it works:**

1. **Rejection** (inbox, in the same transaction as the rejection): the message is "rejected", and a wait row is written for each `RetryOn` (`DeedworkInboxWait`: tag, event, position at the time
   of the rejection, condition); the record's marker row (`EventTagHead.Watch`) becomes "watched", only if the position is that of the rejection. If not,
   an event was written to the awaited record in between: the rejection is stale, nothing is written, and the message is retried after the usual increasing wait, within its attempt budget (reason "stale rejection …").
2. **When the event is written:** the command that writes the event to that record makes the marker row, which it already updates, "woken"; no extra command (on PostgreSQL with the guard's
   locking read). All or nothing: if the event was written, the marker was written. After commit the wait round is woken
   (`CommittedTransaction.Woke`).
3. **Round** (`RetryWaits<Db>`, in the background; a `WaitPollInterval` scan if it is missed): only "woken" tags are read (partial index). For each
   wait, if an event of the awaited type was written to that tag after the position at the time of the rejection and its condition holds, the message is reopened through the single gate
   (`RetryInboxMessage`, system identity `deedwork-retry-on-event`, the channel is the event's name, reason "event <type> <tag>"). The "has it arrived" question (event type,
   position) is asked once per pair. The position of the others is moved to the current one (the same events are not looked at again; a single set update, independent of the number
   of waiting). If the event order is uncertain (on PostgreSQL transactions may not finish in id order) it opens: an unnecessary attempt is rejected again and
   writes nothing.
   - **If it cannot open:** if it lost the race (conflict, 7303) the wait's position is kept, the marker stays "woken", and the next round asks again. If it is permanent
     (the authorization policy rejects the system identity, invalid, the message's status no longer allows it; 7306), asking again does not fix it: the message's wait on that
     record is removed, the message stays rejected, its reason becomes "the awaited event arrived but the message could not be reopened (<event> <tag>: <result>); rejection:
     <previous reason>", and it is visible in stuck work (the operator opens it). If the evaluation of a record throws (7307), the rest of the round continues.
   - **Order and starvation:** woken tags are taken in tag order, at most `WaitBatchSize`; if the round fills up, the next round continues from where it stopped,
     and at the end it starts over (kept in this process; the query is from the same partial index). A tag that cannot be opened does not starve the ones behind it. If the loop
     goes over the woken tags once from start to end and no work progressed (nothing opened, nothing removed, no tag stopped being woken) it does not spin idle; it waits for the
     next wake-up or `WaitPollInterval`.
4. **The marker** is set under a row lock: if no waiting remains "none", if some remain "watched". A new wait that starts during the round is not lost
   (its rejection updates the same row and waits for the round's transaction).

- **Cost:** the command that writes the event pays no extra database command, even if the record is
  watched (test: `RetryOnTests.WakingIsFree`). A rejection is a few commands more. When nothing has woken, the round is a single empty index read;
  the messages waiting on a woken tag, even thousands of them, are handled in the background (not in the user's transaction). The query plans are `RetryOnEventTests.Plans`,
  `CursorPlans`. The record's row lock is held in the round's last transaction; user commands that write to that record wait for this period. That transaction is at most 4 commands, independent of the number of waiting messages
  (lock, a single set update for those that have not arrived, is anyone still waiting, the marker;
  `RetryOnEventTests.ManyWaitsOneLockedUpdate`): the lock time does not grow with the number of waiting messages.
- **Many replicas:** correctness is in the database (conditional lease, row lock, marker row). Tests that run 10 replicas in parallel on the same PostgreSQL database:
  `RetryOnEventTests.TenInstances…`, `ManyInstancesTests` (sequencer and delivery).
- **Scope:** only the rule's rejection. Failed, invalid, and "processed not written" messages have no event to wait for; the operator reopens failed and invalid ones, and can only abandon "processed not written" ones.
- **History:** the row is updated in place (when it is reopened the reason is cleared, and the basis and wait go); the history
  is in the event log. Every rejection is written as `DeedworkInboxMessageRejected` (sender, source, message, subscriber, reason, the events it waits for; since version 2 the code of the named
  rule that rejected, README "Rules are named") in the same transaction as the row,
  from the pipeline: who is the command's identity (`system:{sender}`), the channel is the subscriber, the cause is the message's id, the correlation is the message's. It has no tag
  (it does not advance the position of the awaited record: the wait does not go stale and does not wake itself). A stale rejection and a rejection whose lease passed to another worker write
  nothing. The reopening (`DeedworkInboxMessageRetried`; when the wait round opens it, the cause is the event that opened it) and the abandonment are also written to the message's work: the transaction chain shows
  under the message, in order, "rejected → reopened → … → the command's events". The cost is only on the rejection path: a few more
  database commands (the event log's last id and the event itself); the time difference is within measurement noise. Rejections before the migration have no history.
  Failed, conflict, and "not yet" transitions have no history (the last status and attempt count are in the row).
- **In the developer tools:** the build-time generator finds which command can wait for which event (`RetryOn<Event>` calls →
  the generated table `CommandWaits`). The catalog shows "Waits on rejection for" on the command, the architecture page draws a dashed "retries" arrow from the event to the command, and the flow
  writes it in the command's box. The message that is actually waiting and its reopening appear in the transaction chain (above,
  "Waiting"). A wait given with a generic helper's type parameter (`RetryOn<T>`) cannot be known at build time and is not shown.

## Follow-up work

A decision that accepts can say "after the events are recorded, also run this command": `Decision.Emit(…).FollowUp(new …Work(…))`. Work whose size comes from
stored data is done this way, piece by piece: the user's command writes only its own event. Each step of the follow-up work reads the current
state, does as much work as fits within one command's event limit, asks for itself again if work is left, and writes a "completed" event if none is left.
Why and how, with an example: [Common mistakes and good practices](/best-practices).

```csharp
public static Decision Decide(ArchiveCourse cmd, Course? course) =>
    course?.Status != CourseStatus.Existent ? Decision.Reject(CourseActive)
    : Decision.Emit(new CourseArchived(cmd.CourseId)).FollowUp(new UnsubscribeStudentsWork(cmd.CourseId));

[SystemOnly] public record UnsubscribeStudentsWork(CourseId CourseId) : ICommand;   // step: at most 9 students, then asks for itself again
```

- **Where it is stored:** in the requesting module's inbox, as one row **in the same transaction** as the events (the pipeline writes it and it goes
  with the save: no extra round trip). If no event is written, there is no request either; on rejection and on a conflict neither exists.
  The row's key: the sending module's system id, source `/deedwork.follow-up`, subscriber `deedwork.follow-up` (reserved for the framework: a
  subscriber name that starts with `deedwork.` is a build error, DW027; if it is given by hand, a registration error), and the message id is derived from the
  requester (`MessageIds.Of`): if the requester is the command of an inbox row (a step of a chain, or the reaction to a notice), from that row's
  key; otherwise from the id of the command's first event. The framework generates the id, not the database. The type is the command's request name, the data is
  `{"step":n,"work":{…}}` (for timed work `{"step":n,"at":ms,"work":{…}}`).
- **How it runs:** the inbox handler leases the row like other messages and runs the command through the single gate with the module's system id (`system:{module}`, from the
  context name: `EnrolmentDbContext` → `enrolment`; `AddDeedworkInbox` registers it) and the channel `deedwork.follow-up`. "Processed"
  is written in the same transaction as the command: a step is applied once; a late worker whose lease expired conflicts and writes nothing. The type is resolved only from the
  application's registered `[SystemOnly]` commands; an unrecognized type is `invalid`.
- **Wake-up:** when the transaction that wrote untimed follow-up work commits, the module's inbox loop is woken (`CommittedTransaction.FollowedUp`): steps
  run back to back without waiting for `PollInterval`. If the wake-up is lost, the loop still scans at its interval. A transaction that writes only timed work does not wake it (below).
- **Failure:** a conflict and a timeout are retried within `AttemptBudget` (10); an unexpected exception within `UnexpectedBudget` (3); when the budget is
  spent the row is `failed`. If the process dies in the middle of a step, the transaction is rolled back and the row is processed again after its lease expires (this counts as an attempt). If a step
  rejects, the row is `rejected`, with **"follow-up chain broken: "** at the start of the reason (follow-up work must never reject: when no work is left it writes "completed").
  All of these show in stuck work; operator commands apply as they are.
- **Chain limit:** the step number in the chain is carried on the row (the first request is 1, a request made by a step is one more). A step beyond `Decision.MaxFollowUpSteps`
  (10 000) is not run: the row is `failed` ("follow-up chain limit exceeded: step …"), and it shows in stuck work.
- **Correlation:** the whole chain is in the same work (the row's correlation is that of the requesting transaction; the step's events carry it). The person who started it is on the first event;
  in the steps' events the "who" is the module's system id, and the cause is the row's id. The transaction chain page shows the row under the requesting event.
- **Setup and check:** the inbox must be set up in the requesting module. The build-time generator finds the `FollowUp(new Work(…))` calls
  (the generated table is `CommandFollowUps`); at startup it checks: is there an inbox in the module, is the work a registered `[SystemOnly]` command, is it in the
  same module as the requesting command (`CoreStartupException`). In a setup without a host, only the missing inbox is caught this way: the pipeline fails with the same text on the first request and writes nothing.
  `FollowUp` can be called in an accepting decision, with a `[SystemOnly]` command; at most one untimed work item per decision (timed ones are counted separately; otherwise an error).
- **Timed follow-up work:** `Decision.Emit(…).FollowUp(new …Work(…), at: time)`: the work runs at that moment
  ("after 10 minutes, if the request is still waiting, mark it unanswered", "if the person has not come 15 minutes after the appointment time, mark it").

  ```csharp
  public static Decision Decide(PlaceTestOrder cmd, TestOrderId id, DateTimeOffset now, TimeSpan answerWithin) =>
      Decision.Emit(new TestOrderPlaced(id, cmd.Test)).FollowUp(new ExpireTestOrder(id, now + answerWithin), at: now + answerWithin);

  public static Decision Expire(ExpireTestOrder cmd, TestOrder? order) =>
      order?.Status != TestOrderStatus.Waiting ? Decision.Reject(NotWaiting)   // the answer has arrived: skipped
      : Decision.Emit(new TestOrderTimedOut(cmd.TestOrderId, cmd.Deadline));
  ```

  - **Time is an input of the rule:** the rule does not read the clock; the handler reads it from `TimeProvider` and passes it as a value. `at` is an absolute moment; a moment in the past
    is not an error (it runs in the first round).
  - **The work's rule says "if the record is still in this state"** and says it with a rejection: in timed work a rejection is not a fault. The row closes as `skipped`,
    and the reason becomes "its time came, no longer needed (rule code): the rule's reason" (it shows in the transaction chain), it does not go to stuck work, and no rejection event
    is written. `RetryOn` is ignored. In untimed work a rejection is "follow-up chain broken" as before. Note: if the rule of timed work rejects
    by mistake, that also shows as `skipped`, and `skipped` cannot be reopened; fix the rule and run a new command for the record. A rejection applies to the state at the moment the rule
    read it (there is no stale-read check).
  - **No cancellation and no postponement:** even if the record leaves the expected state early (the answer arrived), the work waits until its time and is skipped when the time comes. For work whose time
    can change (the appointment time), the work carries the time it was set up with and the rule compares it with the current record. An operator can
    abandon work whose time has not come (`AbandonInboxMessage`); if reopened, the work still does not run before its time.
  - **How many items:** one decision requests at most one untimed item and `Decision.MaxTimedFollowUps` (4) timed items (for example a reminder and a "did not come" check).
    Timed work can also request follow-up work (the chain limit is shared); it is not designed for periodic work (every day, cron).
  - **When it runs:** after its time, at most one scan interval of the inbox loop later (`DeedworkInboxOptions.PollInterval`, 5 s).
    A commit that requests only timed work does not wake the loop (`CommittedTransaction.FollowedUp` is true only for untimed work).
  - **Cost:** no new table, column, loop or lock: the requested moment is written to the row's "earliest" field, and the requested moment also stays in the data
    (`{"step":n,"at":ms,"work":{…}}`). Rows whose time has not come do not enter the scan query: with 100 000 waiting
    rows the round query reads none of them (it walks a time range on the index; `TimedFollowUpScanTests` checks the query plan). Rows stay in the table until their time.
  - **Rolling deployment:** if a replica on an older version that does not know timed work takes a row whose time has come, it writes its rejection as "follow-up chain broken"
    (stuck work; it can be reopened). Code that uses timed work goes live only after this version of the framework has been deployed to all replicas.
- **Stored name:** the row stores the work under the command's short name; if the name changes, rows written before the deployment that have not yet run close as "invalid"
  (`UnknownFollowUp`). Before renaming a command, first give it `[StoredName("…")]`: the row is written under that name; a name added later does not break old rows
  written with the short name.
- **If the command's shape changes:** stored work is read strictly (`DeedworkJson.Stored`): when a parameter without a default is added to the command, an old row does not
  silently run with 0 or the enum's first member; it closes as invalid with "unreadable follow-up work" (in a batch item, "item could not be read"; in a wait
  condition, it opens unconditionally). Give the new parameter a default value, or add it after the old rows are finished.
- **Cost:** a command that does not request follow-up work pays nothing (the request is carried in the event list, not in a separate field; the pipeline's allocation measurements
  did not change). A command that requests it: one added row (in the same save). The number of steps is the amount
  of work divided by the work per step (with 9 students per step, 20 / 500 / 5 000 students take 3 / 56 / 556 steps; `ArchiveMeasureTests`); the time grows with the number of steps (see the Common mistakes and good practices page).
- **In tests:** `TestApp.RunFollowUps()` runs the module's follow-up work whose time has come until none is left (it does not touch other incoming messages),
  and returns the number of steps it ran.
- **Timed form:** `Decision.FollowUp(work, at: …)` writes the "earliest" time of the same row; described above.

## Background loops and settings

`AddDeedworkInbox` and `AddDeedworkDelivery` register the module's background services (`BackgroundService`). The inbox side has the inbox loop, the loop that reopens
messages waiting for an event, and the retention cleanup loop; the delivery side has the send loop and the retention cleanup loop, plus a separate send loop if the module has
remote or external recipients. A committed command wakes the send loop;
a local delivery wakes the target's inbox loop; if the wake-up is lost, the loop still scans at the `PollInterval` interval. An error in a round is written to the log and
the loop does not stop; it stops cleanly when the application shuts down. Each loop can run in several processes: correctness rests on conditional leases.

Settings are named `IOptions` per module; to bind from configuration, the name is `DeedworkMessagingServiceCollectionExtensions.OptionsName<TDb>()`:

```csharp
services.AddOptions<DeedworkInboxOptions>(DeedworkMessagingServiceCollectionExtensions.OptionsName<BillingDbContext>()).Bind(configuration.GetSection("Messaging:Billing:Inbox"));
```

| `DeedworkInboxOptions` | Default | | `DeedworkDeliveryOptions` | Default |
|---|---|---|---|---|
| `BatchSize` | 100 | | `BatchSize` | 100 |
| `AttemptBudget` | 10 | | `AttemptBudget` | 10 |
| `UnexpectedBudget` | 3 | | `Lease` | 1 min |
| `Lease` | 1 min | | `RetryBase` / `RetryMax` | 1 s / 5 min |
| `RetryBase` / `RetryMax` | 1 s / 5 min | | `Jitter` | 0.2 |
| `Jitter` | 0.2 | | `OrphanRecheck` | 5 min |
| `DeferDelay` / `DeferLimit` | 1 min / 24 h | | `RunInBackground` | on |
| `RunInBackground` | on | | `PollInterval` | 5 s |
| `PollInterval` | 5 s | | | |
| `WaitBatchSize` | 100 | | | |
| `WaitPollInterval` | 30 s | | | |

An invalid value makes the handler or sender fail at setup, with all the reasons. Tests do not run the loops (`RunInBackground = false`);
they run the rounds with the test helper (`Deedwork.Messaging.Testing`; the engine's parts are internal) and supply the clock with `TimeProvider`:

```csharp
await services.AcceptNotice("org-system", envelope, ct);         // gives the notice to the gate (what the transport does)
await services.RunMessagingRound<EnrolmentDbContext>(ct);        // the module's rounds once: sending, then waiting items and the inbox
await services.RunMessagingUntilIdle(ct: ct);                    // all modules, until the work is done (a round with no progress and no full batch)
```

The two round helpers return the total progress: publications sequenced, deliveries or messages closed, messages reopened (not those looked at). A message that is deferred or
set to retry does not run before its time: advance the clock and call again. `RunMessagingUntilIdle` fails if it exceeds the limit on rounds with progress
(`maxRounds`, default 10) (messages may be triggering each other forever). A round is the same as the developer tools' "run now";
the test's user and the seen-version scope do not carry over into the round.
The loops' intervals (`PollInterval`, `WaitPollInterval`) are also measured by the application's clock (the registered `TimeProvider`; the system clock if there is none).

## Version upgrade: adding a recipient

The recipient set comes from the records of the replica that sequences the publication. In a rolling deployment, the old and new versions sequence in the same database
together; during that time, a recipient known to only one version gets no delivery record for publications sequenced by the other version (measured on two
databases: `RollingDeployTests`). If the new version has added recipient `b`:

| Publication | Sequenced by | `b` |
|---|---|---|
| N | new replica | receives |
| N+1 | old replica | **does not receive**; and does not receive later either (a sequenced publication is not looked at again), and does not show in stuck work |
| N+2 | new replica | receives |

- The same happens when a new type is added to a recipient. In the opposite direction (the new version removed a recipient), a delivery record for that recipient is still created for publications sequenced by the old
  replica; the old replicas send, and when they have all stopped the rest wait ("recipient is not registered").
- While the versions run together, the old replica's sender does not recognize the new recipient's row: it postpones the row by `OrphanRecheck` (5 min) without counting an attempt;
  delivery to the new recipient can be delayed by that much.

**Rule: in a version that adds a recipient or adds a type to a recipient, the sequencers run on a single version at the same time.** The ways:

- **Stop first, then start (Recreate):** all old replicas stop, the new ones start. Commands are interrupted for a short time; no publication is lost, they are sequenced when the new
  replicas come up, and the new recipient receives all of them.
- **Without interruption, in two steps:** (1) deploy the new version with the send loop off (`DeedworkDeliveryOptions.RunInBackground = false`, bound from configuration).
  The old replicas keep sequencing; when the last old replica stops, sequencing and sending stop, and publications accumulate (they are not lost). (2) Turn the setting on and
  restart the replicas. The new recipient receives every publication sequenced after (2), without gaps.
- **Accept:** if the new recipient needs only what comes after the deployment ends (it gets what came before by its own means), an ordinary rolling deployment is enough.
  Its complete history starts with the first publication sequenced after the last old replica stopped; what it received before that may have gaps.

**Visibility (log 7105).** Each replica's sequencer, once per process, before its first round and in a separate short transaction, compares its own recipient set
("recipient type" pairs) with the source's last saved set (`DeedworkRecipientSet`); if they differ, it writes the difference in both directions as a warning
and saves its own set. The cost is one read at startup per replica (and one write if the set changed); the sequencing rounds did not change (the same number of
commands per round, the allocation difference is within measurement noise). This is a **deployment-time warning, not proof of a miss**:

- It is written in every deployment that changes the recipient set (in Recreate too); it cannot see whether the old replicas are still running.
- It cannot know which set is the new one: an old replica restarting in the middle of the upgrade saves its own set again and writes what it lacks;
  the next new replica writes the difference again.
- It is silent in the first deployment of the version that introduced this record (the previous version had not saved one).
- If the comparison hits a persistent database error (for example the `DeedworkRecipientSet` table is missing, or the application account has no permission: if permissions
  are granted table by table, the new table must be granted too), sequencing does not stop: log 7106 is written once, and it is not retried in that process. On a transient error
  (the connection dropped) the round fails and the next round tries again.

The lasting solution (keeping the recipient set in the database and having every sequencer use it) was deliberately not built: the rule and the 7105 warning are
enough.

## Log events

The package's log events (only type names and ids; no personal data is written): [Telemetry: name dictionary and rules](/telemetry#messaging-package).

## Retention and cleanup

The framework's messaging tables do not shrink on their own. If you set a retention period, the background cleanup loop deletes records older than the period that are **finished**, in small
batches. If you set no period, nothing is deleted and the loop never runs. In production
(`IHostEnvironment.IsProduction()`), if no period is set, a warning is written once per module and side at startup (log 7108 delivery, 7206 inbox;
[Telemetry: name dictionary and rules](/telemetry#messaging-package)); the default does not change. A replica whose background is off in this process (another
replica runs the cleanup) does not warn.

Choosing the period: **the inbox period must be longer than the sender's retry window** (longer than the latest time the other side can resend a message;
below, "How long the other side remembers a message"). The delivery and outbox period is only history: it is chosen by how far back you want to see
delivery records.

```csharp
services.AddDeedworkInbox<BillingDbContext>(o => o.Retention = TimeSpan.FromDays(90));      // inbox: duplicate protection
services.AddDeedworkDelivery<BillingDbContext>(o => o.Retention = TimeSpan.FromDays(30));   // outbox and delivery records: history only
```

| Table | Deleted | Never deleted |
|---|---|---|
| Inbox | Processed, skipped or abandoned, and its **closing** is older than the period; together with the supporting rows of a rejection | Waiting, deferred and stuck (rejected, failed, invalid) messages |
| Delivery record | Sent or abandoned, and its message is older than the period | Waiting, sending, stuck, paused |
| Outbox | Sequenced, no delivery record left, and older than the period | A publication whose delivery record remains |

The event log is not touched: even if the publication's record is deleted, the event itself stays.

**The inbox period is the period of duplicate protection.** If a deleted message arrives again, it counts as new and is processed a second time. Example (90 days):
if the bank resends a processed notice after 45 days, it is caught; if it sends it after 120 days, it is processed a second time. Choose the period by the latest time the other
side can resend. The period is measured from closing: a message that was stuck for a long time and then processed stays for the whole period after it is processed.
(By the closing-time column; rows closed before v0.79 are measured from their first arrival.)

The sending side: if the receiving module is in the same application, the sender knows this period automatically; if it is a separate application, you enter it in the sender's settings
(below, "How long the other side remembers a message").

What you need to know:

- The period is at least 1 day (anything shorter is a configuration error): so that a period written in the wrong unit does not delete the duplicate protection.
- An abandoned (`abandoned`) record whose period has expired can no longer be reopened by the operator.
- In the transaction chain (developer tools), the steps of deleted messages become invisible.
- The inbox key is not in time order; the cleanup walks the table in key order, in pieces (no index was added: it would add a write to the closing of every
  message). A row whose period has expired is deleted after one pass at the latest. With the default settings a round looks at
  no more than 10 000 rows per minute: walking a table of 1 million rows takes about 100 minutes (computed from the settings). In delivery and outbox the key
  is in time order: "older than the period" is a key range, and the whole table is not walked.
- Fine tuning: `RetentionEvery` (1 minute), `RetentionBatch` (1000), `RetentionBatchesPerRun` (10). In an application with years of accumulated data, the first
  rounds delete in pieces.
- Several replicas can clean at the same time; each row is deleted once.
- The counter is `deedwork.messaging.retention.deleted`; a loop error is log 7205 (the next round retries, message processing is not affected).
- A process with the background off (`RunInBackground = false`) does no cleanup: the cleanup loop exits at startup and the cleanup step is not public API. Keep the background on in at least one replica.

## How long the other side remembers a message

On a send with an unknown result, the sender asks the other side, on a transport that has a status query, "did this message reach you?"; on a "not found"
answer it resends the message with the same id. If the other side deletes its old records (retention cleanup), "not found" can mean "it never arrived"
or "it arrived, was processed, and its record was deleted". So:

- The transport reports how long the other side remembers a message (`IMessageStatusQuery.Remembers`; the default is unlimited).
- If the uncertainty is older than this period, the question is still asked ("accepted" is always a delivery), but "not found" is not trusted: the message is not
  resent automatically, the delivery gets stuck with "result unknown; the safe retry period has passed and the status cannot be asked", and the operator decides.
- On the stuck work screen and in the API, this delivery is marked with `MayBeForgotten`; the screen shows the warning "The recipient may no longer remember this message; resending it may process it a second time."
  Actions are not blocked.

| Transport | Setting | Default |
|---|---|---|
| HTTP (Deedwork ↔ Deedwork) | `Deedwork:Remote:{recipient}:ReceiverRetention` (at least 1 day) | Unlimited |
| RabbitMQ (no status query) | `Deedwork:Remote:{recipient}:SafeRetryWindow` | Unlimited |
| Your own adapter | `Remembers` (with a status query) or `SafeRetryWindow` | Unlimited / zero |

If the receiving application turns on inbox cleanup, enter the receiver's retention period in this setting of the sending application. They are separate applications: the framework
cannot check that they agree. A transport that wraps the status query (for example one that adds measurement) must also pass `Remembers` through; if it does not, the default (unlimited)
is returned and this protection is lost.

## Known limits (first release)

- Unless a retention period is set, messaging records are not deleted; growth is linear. Once a period is set, they are cleaned ("Retention and cleanup").
- Pausing a subscriber automatically during an outage, and the operator closing and reopening an orphaned subscriber: planned for a later release (the states are already defined). The operator screen
  has shipped (above, "Operator screen").
  So the delivery of a removed recipient (`pending`, "recipient is not registered") and the message of a removed subscriber (`received`, "subscriber is not registered")
  do not show in the stuck work list: they wait, and their cause shows in the transaction chain (`/_deedwork/chain`); when the recipient or subscriber comes back, they continue on their own.
- The original person who started the message is not stored (by design): the chain is followed by the correlation id, and the person shows in the source module's event log.
- If a worker is shut down while processing a message (the application stopped: the round's cancellation signal), that lease counts as an attempt; the work is left halfway, no result
  is written, and it is taken again when the lease ends. A cancellation exception that arrives when no signal was given (the transport's or the handler's own timeout)
  is not a shutdown: it is written as an error.
- If a database error that the provider calls transient repeats on a single message all the time (for example Npgsql's client command timeout), the message keeps being tried with a growing wait, up to `RetryMax` (5 min) between attempts,
  without spending budget, and does not show in stuck work; log 7001 is written on every attempt. The count of consecutive failures
  is kept in the process (each replica has its own count; when the process restarts, it starts from the base).
- The SQLite driver (Microsoft.Data.Sqlite 10.0) does not fill in `IsTransient`: in SQLite a busy or locked database (after the driver's 30 s
  wait) also ends as `failed` through the unexpected-error budget; the operator reopens it.
- If a reply never arrives, the timeout is set up with timed follow-up work ("External operations that need an immediate answer", step 5); there is no ready-made alarm (the application
  subscribes to the "unanswered" event).
- A sequencer race cannot happen in SQLite (the transaction takes the write lock at the start); in PostgreSQL, the one that loses the race writes nothing.
- **In a version upgrade, the new recipient does not receive publications sequenced by old replicas** ([Version upgrade](#version-upgrade-adding-a-recipient)): in a version that adds a recipient or adds a type
  to a recipient, the sequencers must run on a single version at the same time. It is visible at startup (7105); it does not close on its own.
- **Retry when an event arrives, a rare miss on PostgreSQL (an accepted risk).** Because the event id is generated before the record's lock,
  with two commands writing to the same record at the same time, the event with the smaller id can be saved later. If the expected event is saved late this way and
  another event is written to the same record before the round runs, the round counts the wait as "did not arrive"; the message stays rejected. It does not reopen on its own
  but it is not lost: it shows as "rejected" in the stuck work list and the operator retries it (`RetryInboxMessage`). An application that wants regular retries
  does this with its own scheduled work (for example, listing the rejected ones at a certain interval and retrying them). It does not happen in SQLite
  (the id is generated inside the write lock). Generating the id after the lock closes this but, for commands writing to the same record, lengthens the lock time a little
  for each command; the framework chose not to put this cost on everyone.
