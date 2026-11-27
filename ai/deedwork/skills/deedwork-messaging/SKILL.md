---
name: "deedwork-messaging"
description: "Use when an event in one Deedwork module must reach another module, another app or an external system, or a message arrives from one. Covers [Published] events, notices (INotice, [MessageType]), subscribers ([Subscriber], IReceive of the notice type, Reaction), host wiring (AddDeedworkMessaging, AddDeedworkOutbox, AddDeedworkInbox, AddDeedworkLocalRecipient with Map), webhooks and remote transports. Modules never reference each other; only the host knows both sides."
when_to_use: "Cross-module notification, integration with a payment provider / lab / webhook, a command that must run after another module's event, or a subscriber that skips, defers or runs a command."
metadata:
  author: "Deedwork"
  tags: "messaging, outbox, inbox, webhooks, deedwork"
---

# Deedwork messaging: between modules and systems

Modules have separate databases; one transaction cannot write both. `Deedwork.Messaging` delivers without loss and processes once: a `[Published]`
event writes an outbox row in the same transaction, delivery sends it per recipient, the receiver's notice gate stores it in a
deduplicating inbox, and the receiver's **subscriber** reacts by running one of its own commands through the gate with the sender's system
identity.

## Three sides

1. **Publisher** (module A): put `[Published("Name", Subject = nameof(SomeId))]` on the event. The name is explicit and versioned
   (`[Published("Name", Version = 2)]`); the envelope type is `{prefix}.{module}.{Name}.v{n}`. Nothing else changes in the slice.
2. **Receiver** (module B): its own notice in its own words (`INotice` + `[MessageType("b.Something.v1")]`), a subscriber, and a
   `[SystemOnly]` command the subscriber runs.
3. **Host** (knows both): `AddDeedworkMessaging(prefix)`, each module's setup, and the recipient with its mapping.

Each module installs only itself:

```csharp
public static class LibraryServices
{
    /// <summary>The module installs only itself; the host wires messaging between modules.</summary>
    public static IServiceCollection AddLibrary(this IServiceCollection services) =>
        services
            .AddDeedworkCore(typeof(LibraryDbContext).Assembly)                                  // handlers, ids, rules: found by scanning
            .AddDeedworkInbox<LibraryDbContext>()                                                // follow-up work runs from the module's inbox
            .AddDeedworkOutbox<LibraryDbContext>("library", typeof(LibraryDbContext).Assembly)   // [Published] events
            .AddDeedworkDelivery<LibraryDbContext>();                                            // sends publications to recipients
}
```

The receiving module's notice, subscriber and command (a different module, a different assembly):

```csharp
// the target module's own notice: its own type name and fields, no reference to the publishing module
[MessageType(Type)]
public sealed record LoanStarted(string Book, string Borrower) : INotice
{
    public const string Type = "readers.LoanStarted.v1";
}

// the module's reaction to news from outside: decides, then runs one of its own commands through the gate
[Subscriber(Name)]
public sealed class LoanEvents : IReceive<LoanStarted>
{
    public const string Name = "readers.loans";

    public ValueTask<Reaction> Receive(LoanStarted message, CancellationToken ct = default) =>
        ValueTask.FromResult<Reaction>(message.Borrower.Length == 0
            ? new Reaction.Skip("loan without a borrower")
            : new Reaction.Run(new RecordLoan(message.Book, message.Borrower)));
}

// the command that records what another system said: only the system runs it
[SystemOnly]
public record RecordLoan(string Book, string Borrower) : ICommand;
```

The receiver installs `AddDeedworkCore(features)`, `AddDeedworkInbox<TDb>()`, `AddDeedworkSubscribers(features)` and `AddDeedworkNotices<TDb>(features)` (owns
its notices without naming a sender). The host maps the publication to the notice:

```csharp
// the host is the only place that knows both modules: who sends to whom, and how a publication becomes the target's notice
public static class AppModules
{
    public static IServiceCollection AddAppModules(this IServiceCollection services) =>
        services
            .AddDeedworkMessaging("com.example")   // prefix of publication types: com.example.library.BookLent.v1
            .AddLibrary()
            .AddReaders()
            .AddDeedworkLocalRecipient<LibraryDbContext, ReadersDbContext>("readers", r => r
                .Map<BookLent, LoanStarted>(e => new(e.BookId.ToString(), e.Borrower)));
}
```

Each module's context calls `modelBuilder.UseDeedworkMessaging()` (outbox, inbox and delivery tables enter the app's migrations).

## Do

- **Reaction:** `new Reaction.Run(command)` (`Reaction.Run<TResult>` for `ICommand<T>`), `new Reaction.Skip("reason")` ("not for me"),
  `new Reaction.Defer("reason")` ("not yet": retried after a delay). Reasons are app texts: constant template + values
  (`new Reaction.Skip("role {role}", ("role", r))`), no exception messages or personal data. Write the reaction in `Receive` or a method of
  the same assembly with a constant reason: the build reads each branch and its reason for the application's book; a reason built at run time
  shows there as "the reason is produced at run time", and the branch cannot be shown by a scenario.
- **Subscriber names are permanent** (`"readers.loans"`): part of the inbox key and the channel used for authorization. Never start with `deedwork.`.
- **The subscriber's command lives in the module that owns the notice**, runs in the same transaction as the inbox row, and is
  `[SystemOnly]` when it records another system's statement.
- **Tell the sender about a business refusal by publishing a refusal event**, not by rejecting: a rejection stays in the inbox (operator
  sees it under stuck work). A rejection that waits for an event uses `Decision.Reject(rule).RetryOn<TEvent>(id)`.
- **Mapping only translates shape** (`Map<BookLent, LoanStarted>(e => new(...))`); decisions ("is this role a student?") belong to the
  receiver's subscriber or rule.
- **External systems:** incoming webhooks `MapDeedworkWebhook` / `IExternalInbox`, outgoing `AddDeedworkWebhookRecipient` / `IExternalTransport`;
  another Deedwork app over HTTP or RabbitMQ (`Deedwork.Messaging.Http`, `Deedwork.Messaging.RabbitMq`, experimental). Read messaging.md before writing one.
- **Test** with `services.RunMessagingUntilIdle()` (`Deedwork.Messaging.Testing`): runs every module's delivery and inbox rounds until idle.
- **Show each branch with a subscriber scenario** (`ReceiveScenarios`, `Deedwork.Messaging.Testing`): `.When(new LoanStarted(…)).Runs(new RecordLoan(…))`,
  `.Skips("loan without a borrower")`; the build asks for every branch of a covered subscriber (`DW065`). See skill `deedwork-testing`, section 5.

## Don't

| Don't | Why | Instead |
|---|---|---|
| Reference another module's types, context or names | Modules must install alone (module boundary tests) | Own notice type; host maps |
| Call another module's `IApp.Execute` or write its database from a handler | Two databases, no shared transaction; nested commands are refused | Publish an event; the other side subscribes |
| Run the command inside `Receive` yourself | The inbox could not record "processed" in the same transaction | Return `Reaction.Run(command)` |
| Reject in the subscriber's rule to tell the sender "no" | The sender never hears it | Accept and publish a refusal event |
| `[Published]` without `AddDeedworkOutbox` for that module | The command stops (`MessagingConfigurationException`) | Register the outbox in the module setup |
| Put names starting with `deedwork.` on subscribers | Reserved (`DW027`) | `module.purpose` |

## Read more

- [Setup](https://deedwork.github.io/messaging#setup), [Publishing](https://deedwork.github.io/messaging#publishing),
  [Subscribing](https://deedwork.github.io/messaging#subscribing), [Receiving notices (announce)](https://deedwork.github.io/messaging#receiving-notices-announce)
- [Sending: recipients and transport](https://deedwork.github.io/messaging#sending-recipients-and-transport) (local, remote, HTTP, RabbitMQ)
- [External operations that need an immediate answer (the screen waits)](https://deedwork.github.io/messaging#external-operations-that-need-an-immediate-answer-the-screen-waits) (screen waits for a reply)
- [Stuck work](https://deedwork.github.io/messaging#stuck-work), [Version upgrade: adding a recipient](https://deedwork.github.io/messaging#version-upgrade-adding-a-recipient)
- Follow-up work (also runs from the inbox): skill `deedwork-long-work`.
