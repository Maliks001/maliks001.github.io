# Database providers: SQLite and PostgreSQL

The framework supports two relational providers; the same guarantees apply to both (writing through events, single transaction, append condition, duplicate protection, ordering,
authorization). The framework's own fast tests run on both providers; its browser tests run on SQLite only. The differences are in **how** the guarantees are provided. This page collects the differences
that are spread over the README and the other pages into one place. A module can use SQLite and another module can use PostgreSQL (each module has its own database).

## Setup

| | SQLite | PostgreSQL |
|---|---|---|
| The framework's line | `services.AddDeedworkSqlite()` (`Deedwork.Core.Sqlite`) | `services.AddDeedworkPostgreSql()` (`Deedwork.Core.PostgreSql`) |
| EF provider | **Does not bring it**: the application adds EF's SQLite provider itself (`Microsoft.EntityFrameworkCore.Sqlite`) and registers the context with `UseSqlite(…)`. The package's only SQLite dependency is used to read error codes (`Microsoft.Data.Sqlite.Core`); the EF provider brings the native SQLite library. This is deliberate: the application chooses the provider version and the native library package (for example encrypted SQLite) itself. | **Does not bring it either**: the application adds Npgsql's EF provider itself (package Npgsql.EntityFrameworkCore.PostgreSQL) and registers the context with UseNpgsql(…). The package references only the Npgsql driver, to read error codes |
| If forgotten | The application does not start: the context's provider support and the append condition guard must be registered (startup check; in a setup without a host, the first command fails with the same text) | Same |
| Migration set | A separate migration project (example: `Enrolment.Migrations.Sqlite`) | A separate migration project (`Enrolment.Migrations.PostgreSql`) |

## Concurrency and locks

| | SQLite | PostgreSQL |
|---|---|---|
| Write | Single writer: the transaction takes the write lock at the start (so the connection is opened without a transaction before the command's slice runs, and holds no lock until then; `SerializesWrites`). All writes of the module queue up | Concurrent; records are protected by row locks and the version |
| Append condition guard (has the record or tag that the rule read changed since?) | Version and position comparison under the write lock | **Advisory locks** on the tags (`classid = 1145390404` in `pg_locks`, "DEED") + version; details in the README, "Concurrency" |
| Event limit per command | No server limit | Each written tag holds one advisory lock: an application that raises the limit must also raise `max_locks_per_transaction` (warning 1004 at startup, README) |
| Sequencer race (messaging: the step that numbers published messages) | Cannot happen (write lock) | The sequencer that loses the race writes nothing and tries again in the next round |
| Transient error | The driver does not set `IsTransient`: a busy or locked database (after the driver's 30-second wait) becomes `failed` in messaging through the unexpected-error budget; the operator reopens it (Messaging page, "Known limits (first release)") | An error the provider calls transient is an infrastructure error: it does not use up the budget |
| "Retry when an event arrives" | No misses | Rare misses (an accepted risk; Messaging page, "Known limits (first release)") |

## Ordering and data

| | SQLite | PostgreSQL |
|---|---|---|
| Text ordering (list key) | Binary | The database's language setting (for example `en_US`); not byte order (README, "Running a query") |
| Record part `ComplexCollection(…ToJson())` | A paged list over it cannot be translated to SQL | Translated (README, "Anatomy of a slice", the part mapping table) |
| Initial record (written at startup, after the migrations, inside an outside-event scope on both providers) | The race described on the right rarely shows, but the same handling applies | Visible: two instances starting at once can both see "no row" and insert, and the second gets a key violation. The migration lock does not prevent this: the application catches the error and continues if the row now exists, as the sample does (README, "Schema migrations") |

## Migrations

| | SQLite | PostgreSQL |
|---|---|---|
| Concurrent migration (EF 9+) | Lock row (`__EFMigrationsLock`): if the process dies during a migration, the row stays and later migrations wait forever; dropping the table fixes it (EF's SQLite limitations page). Applying the migration in a separate step in production keeps this risk out of startup | Npgsql locks the migration history table with `ACCESS EXCLUSIVE` for the whole transaction; the lock ends with the transaction, so an interrupted migration leaves no lock (Npgsql `NpgsqlHistoryRepository`) |

## Scope in production

**SQLite in production:** it suits a single process, a single replica, and low write concurrency (the module's writes queue up; reads are concurrent). Replicas on different
machines must not share the same SQLite file over a network drive (SQLite documentation: file locks are not reliable on network file systems,
and data can be corrupted); an application with many replicas or heavy writes uses PostgreSQL.
The in-memory cache also needs a single replica (`Deedwork:Caching:SingleInstance`, Caching page). The sample application has a single replica in its production settings.

**Measurements:** allocation and round trips per command are measured separately for the two providers (README, "Concurrency"; Caching page, "Cost (measured)"); the allocation budget tests
run on SQLite, and the PostgreSQL allocation figures are in those documents. The budgets on database commands per command run on both providers, with separate values for each.
