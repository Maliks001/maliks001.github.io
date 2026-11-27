# Deedwork

Deedwork is an event-based application framework for .NET 10, inspired by the dynamic consistency boundary (DCB) pattern. Every change
is made by a command: the command passes its rules, is written as events, and records are updated from the events. Commands and queries run through a single gate (`IApp`); screens and the
API call that gate, messaging and caching plug in behind it, so they behave the same on every surface. Analyzers check most rules at
build time.

## Installation

The packages are on NuGet; all ship with the same version and depend on each other with an exact version, so use them at the same
version. The smallest application takes the core, a database provider and EF Core's matching provider:

```bash
dotnet add package Deedwork.Core
dotnet add package Deedwork.Core.Sqlite
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
```

A first application step by step: [Getting started](/getting-started).

## Packages

| Package | What for |
|---|---|
| `Deedwork.Core` | The core: commands, queries, rules and events behind the single gate; build-time analyzers and source generators |
| `Deedwork.Core.Sqlite` | SQLite support |
| `Deedwork.Core.PostgreSql` | PostgreSQL support (including the append condition's lock) |
| `Deedwork.Core.Http` | ASP.NET Core connection: the request's user, per-request authorization, health checks |
| `Deedwork.Core.Web` | Screens generated from commands and queries (htmx, Razor on the server) |
| `Deedwork.Core.Web.DevTools` | Developer tools: catalog, architecture diagram (development only) |
| `Deedwork.DevTools.Abstractions` | The contract through which add-ons contribute to the developer tools |
| `Deedwork.Api` | HTTP API for commands and queries (with OpenAPI) |
| `Deedwork.Caching` | Query result cache |
| `Deedwork.Caching.Redis` | The cache's shared store on Redis |
| `Deedwork.Messaging` | Messaging between modules: outbox, inbox, delivery, subscribers |
| `Deedwork.Messaging.Http` | HTTP transport between applications and webhooks (experimental) |
| `Deedwork.Messaging.RabbitMq` | RabbitMQ transport between applications (experimental) |
| `Deedwork.Messaging.Web` | Operator screens for stuck work |
| `Deedwork.Batch` | Batch jobs: command lists started by a command's decision and run in the background |
| `Deedwork.External` | External data sources: timeout, retry, circuit breaker |
| `Deedwork.Audit` | Read trail: who ran a marked query, when, and with which parameters |
| `Deedwork.OpenTelemetry` | Connects traces and metrics to OpenTelemetry |
| `Deedwork.Core.Testing` | Test helpers: the real application on a temporary database |
| `Deedwork.Core.Web.Testing` | Screen tests: the web application in process |
| `Deedwork.Core.Web.BrowserTesting` | Browser tests (Playwright, an installed Chrome) |
| `Deedwork.Messaging.Testing` | Messaging tests: delivery and inbox rounds without waiting for the background loop |

## Diagnostics

Every build warning and error (`DW001` …) has its own page: what it asks for, the right fix and the wrong one. The compiler's help
link goes there, for example <https://deedwork.github.io/rules/DW001>.

## Claude Code plugin

The skill documents for AI coding tools come as a Claude Code plugin; in a project that uses Deedwork, each developer installs it once:

```bash
claude plugin marketplace add deedwork/deedwork.github.io
claude plugin install deedwork@deedwork --scope project
```

Team setup, pinning a release, updates and other tools (Cursor, Codex): [AI tools](/reference#ai-tools).

## No strong names

The packages are not author-signed; nuget.org adds its own repository signature to every package it hosts. The assemblies have no strong
name, which modern .NET does not require. Sibling packages access each other's internal members. Internal members are not a security
boundary: any assembly with an allowed name can call them, and they can change between versions without notice.

## Other pages

- [Reference](/reference): anatomy of a slice, running commands and queries, the API, multiple languages, concurrency, batch jobs, the diagnostics table
- [AI tools](/reference#ai-tools): the Claude Code plugin, its versions, and the skills for other tools
- [Getting started](/getting-started), [Database providers](/providers), [Common mistakes and good practices](/best-practices)
- [Screens](/ui-standard), [Messaging](/messaging), [Caching](/caching), [Read trail](/read-trail),
  [External data sources](/external-sources), [Telemetry](/telemetry)
- [Changelog](/changelog), [Security](/SECURITY), [License](/LICENSE)
