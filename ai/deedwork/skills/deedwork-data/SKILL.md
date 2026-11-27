---
name: "deedwork-data"
description: "Use when defining or changing what a Deedwork module stores: id types, records, the database context, seed data or migrations. Covers id types (IId with the type itself and its value type), entities (id key, long Version), the module's VersionedDbContext (EventLogRow, UseDeedworkConventions, UseDeedworkModel), parts of a record (owned/complex types), indexes, seed data (OutsideEvents), migrations per provider, and the rule that the database generates no value."
when_to_use: "New entity or id type, a key or column change, a migration, a unique field, seed data, SQLite vs PostgreSQL setup, or an error from UseDeedworkModel / EnsureReady."
metadata:
  author: "Deedwork"
  tags: "entity framework core, ids, migrations, dotnet, deedwork"
---

# Deedwork data: ids, records, context, migrations

## Ids: one line

```csharp
public readonly partial record struct BookId(Guid Value) : IId<BookId, Guid>;
```

The generator writes `From`, `ToString` (same text in URLs, tags, JSON and database) and comparison members. The type name gives the
entity key on screens and the event tag (`BookId` → `book:<id>`). The value type may be `Guid`, `long`, `int`, `string`…; a non-Guid id
needs its own `IIdProvider<TId>` class (found by `AddDeedworkCore`).

## Records

```csharp
public sealed class Book
{
    public BookId BookId { get; init; }
    public ShelfId ShelfId { get; init; }
    public string Title { get; set; } = "";
    public string? Borrower { get; set; }
    public DateTimeOffset? WithdrawnAt { get; set; }
    public long Version { get; set; }
}
```

- **Key is one id-typed property** (`DW001`): never `int`, `string`, `Guid` or a composite key. A single-row record (a numbering counter) uses
  a fixed id value.
- **`public long Version { get; set; }`** on every id-keyed record (`DW053`); the framework makes it the concurrency token and increments it.
- Readable business values (code, number) are separate fields; a user-defined unique value gets a unique index: the rule rejects the
  duplicate (422), a race becomes a conflict (409).
- **Parts of a record** (invoice lines, address) are EF owned or complex types without their own id; events change them through the owner.

## The module's context

```csharp
public sealed class LibraryDbContext(DbContextOptions<LibraryDbContext> options) : VersionedDbContext(options)
{
    public DbSet<Book> Books => Set<Book>();
    public DbSet<Shelf> Shelves => Set<Shelf>();
    public DbSet<EventLogRow> EventLog => Set<EventLogRow>();

    protected override void ConfigureConventions(ModelConfigurationBuilder configurationBuilder) =>
        configurationBuilder.UseDeedworkConventions(typeof(LibraryDbContext).Assembly);

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Book>().HasKey(b => b.BookId);
        modelBuilder.Entity<Book>().HasIndex(b => b.ShelfId);   // WithdrawShelfWork searches books by shelf
        modelBuilder.Entity<Shelf>().HasKey(s => s.ShelfId);
        modelBuilder.UseDeedworkMessaging();                         // outbox + inbox tables (publications, follow-up work)
        modelBuilder.UseDeedworkModel(typeof(LibraryDbContext).Assembly);
    }
}
```

- Derive from `VersionedDbContext`, map `EventLogRow`, call `UseDeedworkConventions(features)` and `UseDeedworkModel(features)`; if you override
  `OnConfiguring`, call `base.OnConfiguring` (`DW022`).
- The app picks the provider: `AddDbContextFactory<TDb>(o => o.UseSqlite(…))` + `AddDeedworkSqlite()`, or `UseNpgsql(…)` + `AddDeedworkPostgreSql()`.
  Without the provider line the app does not start. Do not enable `EnableRetryOnFailure` (the pipeline owns its transaction).
- Startup: `await db.EnsureReady(SchemaUpdate.Apply)` in development / tests; `SchemaUpdate.Verify` where migrations are a deploy step.
- **Index rule:** every foreign key is indexed; any other column only if code searches, filters or sorts by it (write the reason next to it).

## Writing data

- Records are written **only by events** of a command (skill `deedwork-feature`). The context refuses `SaveChanges`, `ExecuteUpdate`,
  `ExecuteDelete` and raw SQL outside the pipeline.
- One-off writes (seed data, test setup) go in `using (db.OutsideEvents("reason")) { … }`. A table that never belongs to business decisions
  (an audit log) is marked `[OutsideEvents("reason")]`; business code may not read it (`DW004`) and events may not touch it (`DW028`).
- **The database generates no value**: no identity/serial columns, sequences, `now()`/`CURRENT_TIMESTAMP`/`gen_random_uuid()` defaults,
  triggers or `UPDATE … RETURNING` counters. Ids from `IIdProvider<TId>`, time from `TimeProvider`, values in events.

## Migrations

- One migration project per provider (`X.Migrations.Sqlite`, `X.Migrations.PostgreSql`), each with an `IDesignTimeDbContextFactory`; the context
  picks the set for its provider. Add a migration to each:
  `dotnet dotnet-ef migrations add <Name> --project <migrations project> --output-dir Migrations`.
- Framework tables (event log, messaging tables) are in your model: framework upgrades that change them ask for a new migration; the startup
  error prints the exact commands.
- New NOT NULL column on existing rows: `migrationBuilder.AddColumnFilled(name:, table:, fill:, type:)` instead of EF's `defaultValue:`
  (fills, then drops the default). Data steps without provider SQL: `MigrationSteps` (`using Deedwork.Core;`).

## Don't

| Don't | Instead |
|---|---|
| `int Id` / `Guid Id` key, or `[Key] string Code` | Id type `XId : IId<XId, Guid>` |
| Nullable id in an event (`BookId?`) | Non-nullable (`DW003`) |
| `ValueGeneratedOnAdd`, `HasDefaultValueSql`, `UseIdentityColumn` | App-generated values |
| `db.Add(new Book …)` in a handler or test setup outside `OutsideEvents` | Event `Create()`; or `OutsideEvents("seed")` for setup |
| A navigation write `order.Customer.Name = …` without the customer's id in the event | Put that record's id in the event (and an `Apply` parameter) |

## Read more

- [Anatomy of a slice](https://deedwork.github.io/reference#anatomy-of-a-slice): [Records are keyed by id](https://deedwork.github.io/reference#records-are-keyed-by-id-the-framework-enforces-this),
  [Every record carries a version](https://deedwork.github.io/reference#every-record-carries-a-version-the-framework-enforces-this), [The id type in one line](https://deedwork.github.io/reference#the-id-type-in-one-line-short-form),
  [The parts of a record](https://deedwork.github.io/reference#the-parts-of-a-record-ddd-aggregate-an-invoice-and-its-lines), [Index rule](https://deedwork.github.io/reference#index-rule),
  [Writing only from events](https://deedwork.github.io/reference#writing-only-from-events); for migrations, [Schema migrations](https://deedwork.github.io/reference#schema-migrations).
- [4.3 Ids](https://deedwork.github.io/ui-standard#43-ids) (generation, single text format, "database generates nothing").
- [Database providers: SQLite and PostgreSQL](https://deedwork.github.io/providers) (SQLite vs PostgreSQL).
