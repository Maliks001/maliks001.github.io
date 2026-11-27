# Deedwork

Deedwork is an event-based application framework for .NET 10. Here is its public side: the documentation site
(https://deedwork.github.io) and the Claude Code plugin `deedwork`, whose skills teach an AI coding tool to write Deedwork code. The packages are on
NuGet (https://www.nuget.org/packages/Deedwork.Core).

## The Claude Code plugin

In a project that uses Deedwork, each developer runs once per clone:

```bash
claude plugin marketplace add deedwork/deedwork.github.io
claude plugin install deedwork@deedwork --scope project
```

To stay on the skills of one framework release, pin the marketplace to its tag, for example
`claude plugin marketplace add deedwork/deedwork.github.io#v0.99.0`. Updates are not automatic for this marketplace unless you turn auto-update on
in `/plugin`; get a newer copy with `claude plugin update deedwork@deedwork`. Setup for a team, versions and other AI tools:
https://deedwork.github.io/reference#ai-tools

| Skill | When |
|---|---|
| `deedwork-feature` | A command, query, rule, event or handler (a vertical slice) |
| `deedwork-screens` | Screens: entity pages, actions, forms, pickers, tasks, user flows |
| `deedwork-messaging` | Between modules or with external systems: published events, notices, subscribers, webhooks |
| `deedwork-long-work` | Follow-up work, timed work, batches |
| `deedwork-data` | Ids, entities, the module's context, seed data, indexes, migrations |
| `deedwork-caching` | Caching a query's result |
| `deedwork-testing` | Tests: rules, through the gate, follow-ups, messaging, screens, scenarios |
| `deedwork-diagnostics` | A `DWxxx` build diagnostic or a startup exception |
| `deedwork-model` | What the project contains: the catalog and the application's book |

Other tools (Cursor, Codex …): link [ai/deedwork/AGENTS.md](ai/deedwork/AGENTS.md) from your project's `AGENTS.md`.

## More

- Documentation: https://deedwork.github.io (getting started, reference, changelog)
- Security reports: [SECURITY.md](SECURITY.md) (GitHub's private reporting)
- License: [LICENSE](LICENSE), [NOTICE](NOTICE), [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)
