# Caching (Deedwork.Caching)

An optional add-on: it keeps the **result** of a query in the cache and returns it without going to the database when the same question comes again. The result becomes invalid as soon as a command that changes it is committed.

**Two modes, the same feature code** (`[Cached]`, `VaryBy`, and the personalizer are the same in both modes; the slice does not change between modes):

| Application | Mode | Setup |
|---|---|---|
| **Single replica** (one process) | The process's memory (default) | `AddDeedworkCaching()` |
| **Several replicas** (behind a load balancer) | Shared store: Redis (Valkey and Garnet too) | `AddDeedworkCaching(o => o.UseRedis(connection, prefix))` + the `Deedwork.Caching.Redis` package ([below](#multiple-replicas-the-shared-store-redis)) |

> **Do not turn on in-memory mode with several replicas.** A command committed on one replica cannot invalidate the memory of the other replicas: a user does not see what they saved, on a request that lands on another replica, until the lifetime (`Ttl`) runs out ("I saved it but it's not in the list"). With several replicas, use the shared store. The same rule holds in tests: a setup that issues the command from another process (for example, a browser test whose data is prepared by a separate process) turns the in-memory cache off.
> **A declaration is required in production:** outside development, in-memory mode does not turn on without an "I am a single replica" declaration (`CoreStartupException`): `AddDeedworkCaching(o => o.SingleInstance = true)` or, in the settings, `Deedwork:Caching:SingleInstance=true` (the number of replicas is a deployment decision, so a setting fits; for example in `appsettings.Production.json`). The shared store needs no declaration.

**In short:**

```csharp
// Program.cs: before or after the AddDeedworkCore calls (the modules); order does not matter
builder.Services.AddEnrolment(…).AddDeedworkCaching();

// slice: one line
[Cached(VaryBy = typeof(VisibleOrganizationsScope))]
public record ListCourses(CourseStatus? Status = null) : IListQuery<CourseRow>;

public class ListCoursesHandler(EnrolmentDbContext db, VisibleOrganizations visible) : IListQueryHandler<ListCourses, CourseRow> { … }
```

## When to use it and when not

- **It helps with:** results that are read a lot and change rarely. Pickers in forms (the organization list), total counts of numbered pages, shared lists of people who see the same set of organizations, detail pages that are opened often. Measurement (see "Cost (measured)" below): a hit allocates about a kilobyte and is much faster than a direct query, which allocates far more (local SQLite; with a database over the network the difference is larger).
- **Never inside a rule.** A command handler, a notice handler, a subscriber (`IReceive<T>`), and a slice that returns a decision cannot call a cached query (**DW014**, build error). If the input of a rule comes from the cache, the guard of the append condition does not see it: two commands take the same last free seat and the quota is exceeded. The legitimate pattern is "preliminary information from the cache, re-read from the database in the slice for the decision" (for example, an expensive preliminary calculation is made from the cached result, and the record the rule depends on is read from `db` in the slice; the guard protects it). It is written with a narrow suppression:

  ```csharp
  #pragma warning disable DW014 // preliminary information from the cache (expensive preliminary calculation); for the decision it is re-read from the database in the slice
  var preview = await app.Query(new GetCourse(cmd.CourseId), ct);
  #pragma warning restore DW014
  return await pipeline.Execute(async db => { var course = await db.Courses.FindAsync([cmd.CourseId], ct); … }, ct);
  ```
- **Cannot be cached:** a query that reads a table that does not change through events (the event log, the inbox and other framework tables, `[OutsideEvents]` tables, tables without a key): its entry would be cleared only by its lifetime (**DW015**; `DependsOn` does not solve this). Example: the History list.
- **Per-person results** (each person's own list) almost never hit; caching them is not free (memory, invalidation). If a per-person **value** (a price) is added to a shared list, use the personalizer (Path 2).

## Turning it on

```csharp
builder.Services.AddDeedworkCaching(o =>
{
    o.Ttl = TimeSpan.FromSeconds(30);   // default; the longest staleness of outside-event writes (manual SQL, migrations)
    o.MaxEntries = 10_000;              // the most entries in memory; at the limit no new entry is added and the least recently used are evicted
    o.Enabled = true;                   // false: the shell stays, no lookups are made (bypass in the metric); "does the result change when the cache is off"
});
```

- **Order does not matter:** it can be called before or after the `AddDeedworkCore` calls (`AddEnrolment`, `AddAuth` …). It wraps the handlers registered up to that point, and it wraps the cached handler of a later `AddDeedworkCore` while the core's registration hook registers it (`CachingTests`: "registration order does not matter"). A cached handler registered by hand outside `AddDeedworkCore` and not wrapped is a startup error (at startup in an application with a host, otherwise at the first cached query).
- **Those who do not use it do not pay:** if `AddDeedworkCaching` is not called, the handlers are not wrapped, there is no commit listener, and the pipeline is unchanged. The only cost is in an application that uses a module that has `VaryBy` handlers without the cache: the key value is built on every query (see "Cost (measured)" below). There is nothing in the core with "cache" in its name; the add-on connects to the core only through general hooks (`CommittedTransaction.Appended`, `IOutsideEventsObserver`, `IAwaitedCommitObserver`, which in the shared store is awaited before the command returns, and the wrapping of the handler in DI).
- The size limit is the size limit of `MemoryCache` (1 per entry): a standard .NET component, in the version EF Core already brings. Compaction that evicts the least recently used entries and the expiration scan come with it; a hand-written cache would have to reimplement them. In the shared store `MaxEntries` is not used (the limit is the memory setting of the store).
- **The mode is fixed at the first call:** `AddDeedworkCaching` can be called more than once, but the shared store must be given in the first call; a later call that says `UseRedis` is a startup error (queries would stay in memory and invalidation in the store).

## Multiple replicas: the shared store (Redis)

In an application that runs several replicas, the cache lives in the replicas' **shared store** (only the shared store, no local memory layer in front of it). Each replica reads entries and generation counters directly from the store and writes to the store. A command committed on one replica increments the counters in the store **before the command returns**: the next request of the person who wrote sees the change, whichever replica it lands on (read-your-own-writes across replicas). There is no watching of the event log, no memory invalidation across replicas, and no "last written" marker: these problems do not arise in the shared store.

```csharp
// Program.cs: reference the Deedwork.Caching.Redis package; one line (before or after the AddDeedworkCore calls)
builder.Services.AddEnrolment(…).AddDeedworkCaching(o => o.UseRedis(builder.Configuration.GetConnectionString("cache")!, keyPrefix: "shop"));

// or with the application's own connection / settings
builder.Services.AddDeedworkCaching(o => o.UseRedis(r =>
{
    r.Connection = sp => sp.GetRequiredService<IConnectionMultiplexer>();   // the store does not close this connection
    r.KeyPrefix = "shop";
    r.Timeout = TimeSpan.FromSeconds(1);   // default
    // r.Configuration = "localhost:6379";   // connection string (instead of Connection)
    // r.Database = 2;                       // Redis database number; default -1: the connection's own
}));
```

- **Extra work for the developer:** the package reference and `o => o.UseRedis(…)` on the `AddDeedworkCaching` line. Nothing changes in the feature code, the resolver, or the personalizer (for example, the cached queries run unchanged in shared store mode: `Enrolment.Tests` `CourseCacheTests.SharedStoreMode`).
- **The prefix is required:** all replicas that use the same database use the **same** prefix (invalidation lives within the prefix: two replicas with different prefixes do not see each other's commands). Other applications and environments (production, staging) that share the same Redis use a **different** prefix. It cannot contain curly braces.
- **Redis, Valkey, Garnet:** the package uses StackExchange.Redis, and these three work with the same protocol (on Garnet, Lua scripts must be enabled: `--lua true`). Another store implements `ICacheStore` and is supplied with `o.UseStore(sp => …)` (the contract is in the interface's documentation: four operations, each a single round trip; .NET's `IDistributedCache` is not enough: it has no atomic increment and no conditional write).

### How it works

| Operation | Round trip | What it does |
|---|---|---|
| Hit | **1** | One Lua script: the generations of the entry + the epoch + the dependency cells. The entry is returned if the generations it recorded are the same as the current ones |
| Miss | **2** | The same read (the generations are taken **before** going to the database), the database, then a conditional write: the store writes the value, with its lifetime, only if the epoch and the cells are still the same (an atomic script) |
| Personalized query | 2 (hit) | The shared result and the per-person input are separate entries; they are read in sequence (the two reads cannot be done at the same time on a miss because they share the database context of the same request) |
| Committed command | **1** | The cells of the events (the same derivation as in-memory mode) with `HINCRBY` in one script; the command waits for this (the core's general hook `IAwaitedCommitObserver`). If the module's model cannot be read (the cells cannot be derived), the epoch is incremented: everything becomes invalid |
| Outside-event write | 1 | The epoch is incremented: everything becomes invalid (the notice is synchronous; it is rare) |

- **Scripts** are called by their digest (`EVALSHA`); if the server does not know the script (the first call after a restart), once with its text: that call is 2 commands.
- **Keys:** the generation table is `{prefix}:g` (a hash; field `e` is the epoch, field `n` is cell number n; no expiry), the entry is `{prefix}:e:<name>` (with a lifetime, `PX`). The number of cells is fixed at 65,536: memory does not grow with the number of tags, and if two dependencies fall on the same cell, the only result is an unnecessary miss.
- **The name of an entry is independent of the process:** the first 16 bytes of `SHA-256(seed ‖ page ‖ query JSON ‖ key JSON)` (base64url). The seed: the format version, the module, the name of the query, and the **version**: the identities (MVID) of the assemblies of the query, the handler, the result, and the key, and always those of `Deedwork.Caching` and `Deedwork.Core` too (upgrading the framework makes the shared store cold once). The assembly of the personalizer goes into the seed of the per-person input, not of the shared result (personalizer, input, key). A cryptographic digest, because the fields of the query come from the user: with a non-cryptographic digest, a person could build a query that collides with the entry of another key (another organization).
  .NET's `GetHashCode` (random per process) is not used in any name or cell; a test pins values computed in another process.
- **Cells are independent of the process:** at type level `"t|module|record type"`, at id level `"i|module|id type|"` + the text of the id (`Ids.Format`), FNV-1a. The query side and the commit side call the same function (a test checks that the two meet in the same cell and that the command increments exactly that field in the store).
- **Why the version is the assembly identity:** a deployment that changes the shape of the result or the behavior of the handler (a filter, a calculation) does not read the old entries; a shape digest would see only the fields, not the changed filter of the handler. In a gradual deployment, old and new replicas use separate entries, and **the generation cells have no version** (they are shared): one sees the other's commands. The cost: after a deployment with a changed assembly, a cold cache once (misses for at most the lifetime).
- **Values are JSON** (`System.Text.Json`; ids are plain text, `KeySet<T>` is a sorted array); an empty result (`null`) is an entry too. The store writes the recorded generations in front of the value.
- **Startup check (no silent corruption):** every field of the types that go into the key (the query, the resolver's value) must go into the JSON: a field that does not (`[JsonIgnore]`, a non-public property, a private field) would make two different queries fall on the same name, and one would get the result of the other (of another person). Every field of the types that go into the value (the result, the row, the page, the personalizer's input) must also be readable back (a writable property or a constructor parameter). `object`, an interface (except collections), and an abstract type are rejected. The error is `CoreStartupException`; there is no such check in in-memory mode (the value does not leave the process).
- **Stampede protection is within the process:** those who ask the same question on the same replica share one read; an in-flight read is joined only if the generations it took from the store before reading are the same as the current ones (the person who wrote does not join an old read). There is no merging across replicas.
- **`Enabled = false`:** no lookups are made, but a committed command still increments the counters (the other replicas may be on: their freshness depends on this).

### Guarantees (the same as in-memory mode, across replicas)

- **Rules are not affected:** the cache sits only behind `IApp.Query`; commands, DW014, and the pipeline are unchanged. The cache feeds no decision.
- **Read-your-own-writes, across replicas:** the command does not return before the increment in the store is done; the next request sees fresh data, whichever replica it lands on (test: `RedisCachingTests.FreshAcrossInstances`).
- **No stale fill across replicas, with two defenses:** (1) the conditional write: if B's read, which started before the commit, is interleaved with A's command, it cannot be written to the store at all; (2) the check on read: an entry carries the generations it recorded, and if they are old it is not returned. Test `StaleFillPrevented` (B's write was rejected, both replicas are fresh); the checks: when the conditional write is turned off, the stale value gets into the store but the read does not return it; when both checks are turned off, or the generations are taken after the read, the stale value goes to the other replica (this is why the tests measure something).
- **If the generation table is lost** (eviction from memory, a restart without persistence): the epoch is rebuilt with a random value given by the application; the entries of the lost table never become valid again (everything misses once).
- **If the store cannot be reached:** the query is read from the database (the old value is not returned, the query does not fail); the command returns successfully (the commit has happened); the error goes to the metric and the log. When there is no connection, Redis calls fail at once instead of waiting in a queue (`FailFast`); the timeout (default 1 s) is only for a server that does not respond.
- **Staleness is at most the lifetime (no extra mechanism):** if a replica crashes between the commit and the increment in the store, or if the increment cannot be written to the store (an unreachable store, a timeout), the old entry of that record can be seen on the other replicas (and on this replica once the store is back) for at most `Ttl`. Default 30 s. Setting the timeout very short makes the increment drop by mistake under load (a garbage collection pause); that is why it is 1 s.
- **The lifetime is by Redis's clock:** the entry is written with `PX`; the application's `TimeProvider` does not affect the lifetime in the shared store.

### Operations

- **Memory limit:** if Redis evicts keys at its memory limit, a `volatile-*` policy is recommended (`volatile-lru`, `volatile-ttl`): only entries with a lifetime are evicted, and the generation table, which has no expiry, stays. `allkeys-*` does not break correctness (the epoch is rebuilt), but when the table is evicted everything misses once.
- **Redis cluster:** all keys fall into a single slot through the `{prefix}` hash tag (one script touches both keys: the conditional write checks the generation table and writes the entry atomically): the cache of one application is on a single node. The generation table is the one key every operation touches (a hot key).
- **Connection:** the package builds its own connection with `AbortOnConnectFail=false` (if Redis is absent at startup, the application still starts), `BacklogPolicy.FailFast`, and the timeout. If you supply your own connection (`r.Connection`), the same is recommended.

### In tests

- In your own application: two `ServiceProvider`s connect to the same database and the same store, and "write on A → read on B: is it fresh" is tested. Instead of Redis, Garnet can run inside the test process (its NuGet package, with Lua on): no installation, container, or network is needed. Round trips are counted with StackExchange.Redis's profiling session.

## Marking a query: `[Cached]`

```csharp
[Cached]                                      // a single record, by its id: only a change to that record invalidates
public record GetProduct(ProductId ProductId) : IQuery<ProductDetails?>;

[Cached(Ttl = 300)]                           // changes rarely: 5 minutes (for outside-event writes)
public record ListCategories : IListQuery<CategoryRow>;

[Cached(DependsOn = [typeof(Product)])]       // the handler counts through a helper: the analyzer cannot see it, so the dependency is written
public record CountProducts : IQuery<int>;
```

- **Key:** the query itself (a record: compared by value with its fields; for a list query, the page kind, the number or cursor, and the page size) + the value of the `VaryBy` resolver. In a list query each page is a separate entry.
- **Dependencies are inferred at build time:** the analyzer collects the `DbSet`s used in the handler's body (`db.Courses` → `Course`) and the navigations (`p.Category!.Name` → `Category`) and writes them into the build (the generated table is `Deedwork.Caching.Generated.DeedworkCacheTables`; it is not written by hand, and it is not a build attribute: see the README section on generated information). A detail query that reads a single record by its id (the query has a single id field, a single table, and in the filter `x.CourseId == q.CourseId` joined with "and", or `FindAsync`) is **at id level**: only a change to that record invalidates. The rest are **at type level**: every change to the type. The read inference shares its source with the core's analyzer: with the same inference the core writes the records each query reads into the catalog (shown as "reads" in the developer tools), so the two inferences do not drift apart. The cache also contributes to the tools (`ICatalogContributor`): a cached queries section in the catalog (key, personalizer, lifetime, invalidator), a "cached" badge in the architecture view, and an "invalidates when it changes" link from record to query.
- **Helpers are followed:** a helper method whose source is in the same assembly, an extension method (for example, the visibility filter `Visible(…)`), and the context's own method are scanned (nested too; the depth is limited). Previously these were counted as "cannot be inferred", and the other table an extension method went to was never seen (when that table changed, the cache was not invalidated).
- The cases that cannot be inferred (the context is given to an interface, to an overridable/abstract method, to a function (a delegate), or to a method in another assembly; raw SQL; more than one module) require `DependsOn`, otherwise **DW015**: the body that will run is not known at build time.
- The result type must be immutable (**DW016**): `record` and `init`, the collection `IReadOnlyList<T>`; a property with `set`, an array, and `List<T>` are rejected (the entry is shared across requests: if one changes it, everyone sees it).

## Path 1: the query says what it varies by (`VaryBy`)

If the same query can give two different answers to two people (visibility: a person sees only the courses of their own organizations; a price group), the key must contain this, otherwise the list of organization A goes to B. The query names a resolver that converts the person into a **typed key value**:

```csharp
// key: an immutable record compared by value; the set inside it is a KeySet (sorted, compared by value)
public sealed record VisibleOrganizations(bool All, KeySet<OrganizationId> Organizations);

// resolver: the only code that sees the person. Its result does not go into the cache, it becomes the key.
public sealed class VisibleOrganizationsScope(IOrganizationScope? scope = null) : ICacheVary<VisibleOrganizations>
{
    public VisibleOrganizations KeyOf(ClaimsPrincipal user) => VisibleOrganizations.Of(scope?.VisibleTo(user));
}

[Cached(VaryBy = typeof(VisibleOrganizationsScope))]
public record ListCourses(…) : IListQuery<CourseRow>;

// the handler sees not the person but only their key
public class ListCoursesHandler(EnrolmentDbContext db, VisibleOrganizations visible) : IListQueryHandler<ListCourses, CourseRow>
{
    public IListing<CourseRow> Handle(ListCourses query) => Listing.Of(db.Courses.AsNoTracking().Visible(visible)) …;
}

// no registration: when AddDeedworkCore registers a [Cached(VaryBy = …)] query it registers the resolver too (the handler takes the value from there even if the cache is not on;
// whichever setup adds the module: the module's own setup, a test, a separate host). The same for the personalizer's [VaryBy] resolver.
```

- **"The function that goes into the cache sees only its key."** A cached handler cannot take any service that depends on the person; the allow list: the database context and its factory (the context's own constructor may also take its options, `DbContextOptions`; the handler may not), `TimeProvider`, `ILogger` / `ILogger<T>` / `ILoggerFactory`, `IOptions<T>` / `IOptionsSnapshot<T>` / `IOptionsMonitor<T>`, the query's own key value, and types marked `[PersonIndependent]` (**DW013**). `ICurrentUser`, `IOrganizationScope`, `IHttpContextAccessor`, `IServiceProvider`, and ambient access (`RunAs.Current`, `ClaimsPrincipal.Current`, `Thread.CurrentPrincipal`, the HTTP context) are rejected. Forgetting becomes a build error, not a leak.
- Two people who return the same value share the same entry (30 people who see the same set of organizations: one entry).
- The value is computed once per call through the application gate (the single entry point that runs queries and commands); the identity is the gate's (the system identity if it is set, otherwise the request's user).
- **The collection in the key must be `KeySet<T>`** (**DW016**): in C#, a record's equality compares `IReadOnlyCollection<T>` by reference; two equal sets of organizations would be two separate keys (no hit), or a set built in the wrong order would look different.
- Only one resolver can provide a key type (the handler takes the value by its type).
- **The resolver does not read from the cache:** it takes the value from authorization's own source (in the sample, the same "organization + role" rows as the gate's authorization). A stale key for a person means not "old data" but "the data of another group".

## Path 2: shared result + per-person value (personalizer)

If the set of rows and their order are the same for everyone and only the **value** of some fields changes per person (a price, "is it in my favorites"), the result is stored once and the per-person value is applied at request time:

```csharp
public sealed record PriceKey(string Group, CustomerId? Customer);
public sealed class PricingScope : ICacheVary<PriceKey> { public PriceKey KeyOf(ClaimsPrincipal user) => …; }

public sealed record Discounts(int Group, int Personal);

[VaryBy(typeof(PricingScope))]                                     // the key of the input
public sealed class PriceList(PricingDbContext db) : IPersonalizer<ProductRow, Discounts, PriceKey, PriceList>
{
    public async Task<Discounts> Input(PriceKey key, CancellationToken ct = default) => …;   // sees only its key
    public static ProductRow Apply(ProductRow row, Discounts d) =>                           // static: cannot reach db
        row with { Price = row.ListPrice * (100 - d.Group) / 100 * (100 - d.Personal) / 100 };
}

[Cached(VaryBy = typeof(CatalogScope), Personalize = typeof(PriceList))]
public record ListProducts(string? Search = null) : IListQuery<ProductRow>;
```

- The shared result (the page) is one entry; the per-person input is a separate entry per key, with its own dependencies (the tables `Input` reads) and the default lifetime (`DeedworkCachingOptions.Ttl`; a personalizer can be used in more than one query); the combination is not stored. When the list price changes, only the shared part is invalidated. When a discount changes, the shared part stays and the inputs are invalidated: an input's dependencies are at type level, so the inputs of every key of that personalizer are read again, not only those of the group that changed.
- `Input` takes not the person but their key: the parameter type is the key of the `[VaryBy]` resolver on the class (**DW017**). An `Input` that takes a `ClaimsPrincipal` is not allowed: if it saw the whole person while being stored under the group key, a discount special to Alice would go to all dealers.
- `Apply` is static (`static abstract`): by the language, it cannot reach instance fields. It returns a full row from the row (it cannot delete or add): the total count, the page boundaries, and the cursor do not change. It cannot write to the id or the hidden version field (**DW017**): the screen gives the version to the command, and the `409` safety net would break.
- The add-on resolves the personalizer by its concrete type (it registers it in DI itself) and calls `Apply` through a constrained generic method.
- It also works in a detail query (`[Cached(Personalize = …)] … : IQuery<ProductRow?>`); it is not applied to an empty result.

## The partitioning rule

| What changes per person | Path |
|---|---|
| **Which rows, in which order, how many** (visibility, products specific to a group) | `VaryBy` |
| **The value of the row** (a price, a marker) | Personalizer |
| Both (dealer products + a per-person discount) | `VaryBy` + personalizer (example: `ListProducts`) |
| **Sorting or filtering** by a per-person value ("sort by price", "under 100") | Not supported: the database sorts by the shared value, and the person's value arrives on the screen; the order, the page boundaries, and the total are wrong. The key must contain that value (`VaryBy`, the handler sorts by the group's price) or a cut read model (a group × product table updated by events). The analyzer makes what it can catch an error (**DW018**: the source, in the projection, of the field `Apply` writes, in `OrderBy`/`ThenBy`/`Where`); sorting that goes through a helper method or is dynamic is not seen |

## Invalidation: when and with what

- **A committed command (in in-memory mode in this process, in the same flow as the commit; in the shared store the counters are in the store, before the command returns):** the ids the events carry (the same as the tags: `course:c1` ↔ `CourseId c1`, together with the module; tags are unique only within a module) and the record types the event changes: the return of `Create()`, the parameters of `Apply` (a part of a record is converted to its owner), the records reached from `Apply`'s record by navigation whose key is in the event. A page rendered in the same request is fresh. A record that the event only mentions (the category of a new product) does not invalidate at type level.
- **An outside-event write** (written to one of the application's tables inside `using (db.OutsideEvents("…"))` and then closed): everything becomes invalid. A scope that writes only to the framework's tables (the event log, the messaging inbox and deliveries …) or to `[OutsideEvents]` tables does not invalidate: the messaging loops write like this on every turn. If the scope was closed inside an open transaction, the notice is repeated when the context closes (after the commit).
- **Lifetime:** default 30 s (per query with `Cached.Ttl`, in seconds; 0 is the default, negative is a build error: DW060; the same in both modes). Manual SQL, the data steps of migrations, and a restore from backup become visible only through the lifetime. In in-memory mode, commands committed in another process do not affect this process (with several replicas, the shared store); in the shared store, an increment left half done is also bounded by the lifetime.
- **Size:** when `MaxEntries` is full, the least recently used are evicted.

## Consistency: what you can rely on

- **Rules are not affected:** the cache sits only behind `IApp.Query`, and it never enters the command pipeline (`CommandPipeline`). The append condition, the single transaction, duplicate protection, order, and authorization work exactly as before.
- **Authorization:** the gate's request-level authorization is still asked on every request (the cache is in the handler's place, after authorization). The authorization of the buttons on the screen is not stored in the cache.
- **No stale fill:** before going to the database, the read takes the generation counters of its dependencies; a command committed while the read is in progress increments the counter, and the read does not store its result (the next request reads fresh data). Test: `CachingTests.StaleFillPrevented` (with a check that fails when the mechanism is turned off).
- **Read-your-own-writes (in this process):** those who ask the same question at the same time share one read (stampede protection), but the person who wrote does not join a read that started before the commit: their first query after the commit sees fresh data. If the leader's request is canceled, the one that joined reads for itself.
- **The number of replicas:** in in-memory mode these guarantees hold for a single replica (see the warning at the top). With several replicas, the shared store gives the same guarantees across replicas ("Multiple replicas: the shared store", "Guarantees").
- **An old version does not turn into a silent overwrite:** the detail and the row carry the version of the record; a command given with an old version coming from the cache becomes `409` ("This record was changed by someone else first.").
- **Filling an edit form skips the cache** (`[Prefill]`, section 5 of the UI standard page): it reads the form value and its seen version from the database (an old version from the cache would cause a `409` when nothing has changed); `bypass` in the metric. In an application that does not use prefill it is a single branch (a process flag); the allocation is the same (measured with the flag on too).

## Analyzer and startup check

A project that references Deedwork.Caching gets the add-on's analyzer automatically (from the package: the `analyzers/` folder of the `Deedwork.Caching` package, with an indirect reference too; `DeedworkAnalyzers=false` turns it off). All are errors; a legitimate exception is a narrow `#pragma warning disable` with its reason.

| Code | What it catches |
|---|---|
| DW013 | A cached handler or personalizer takes a service that is not on the allow list (that may depend on the person; a key type other than its resolver's counts too); ambient access in the body; the constructor of a context visible in the source takes something not allowed, or the query filter (`HasQueryFilter`) looks at the state of the context; the constructor of a `[PersonIndependent]` class takes a type that depends on the person |
| DW014 | A command/notice handler, a subscriber, or a slice that returns a decision calls a cached query. The call chain is not followed: a query in a method of another class that the handler calls is not seen (that class must not write rules) |
| DW015 | The dependency cannot be inferred and there is no `DependsOn`; the generator's table cannot be written (a file-local or inaccessible type); there is no context in the handler; a table that does not change through events is read |
| DW016 | The result, the key, or the personalizer input that goes into the cache is mutable; the collection in the key is not `KeySet<T>` |
| DW017 | `VaryBy` is not a resolver or is abstract; the personalized result is a nullable value type; the personalizer does not personalize the query's row, has no `[VaryBy]` on its class, or does not provide the input's key; `Apply` writes to an id or version field |
| DW018 | The source of the field the personalizer writes is in the ordering or the filter |
| DW060 | `[Cached(Ttl = …)]` is negative (the lifetime is in seconds; 0 selects the default lifetime). It used to fall silently to the default lifetime; because the value is known at build time, it is not checked separately at startup |

**At startup** (what the build cannot see): a cached handler registered by hand outside `AddDeedworkCore` and not wrapped; the assembly of a cached query, its handler, or its personalizer was built without the analyzer (the only startup fallback for the checks at build time); in the constructor tree of the handler and the personalizer, including the implementations in DI, a type known to depend on the person (`ICurrentUser`, `ClaimsPrincipal`, `IHttpContextAccessor`, resolvers, implementation types marked `[VariesByPerson]`) or a service registered with a factory (which cannot be seen); in shared store mode, the types that go into the key and the value must go through JSON completely, in and out (the build cannot see the private fields of a type in another assembly, and it would imitate the rules of the JSON library only with a copy that could drift apart from it). The error is `CoreStartupException`; an application with a host does not start. What is checked at build time and also stays at startup **as a guarantee** (a suppressed rule would give wrong cache data): a query whose dependency is unknown, a handler whose context cannot be found, a `VaryBy` that is not a resolver (it would not vary by person), the shape of the personalizer (the inference code depends on it).

## Telemetry

The meter is `Deedwork.Caching` (separate from the core's; the `m.AddDeedwork()` of `Deedwork.OpenTelemetry` subscribes to it, and `o.Off(DeedworkCachingTelemetry.All)` turns it off; see the Telemetry page). The names are in `DeedworkCachingTelemetry`, and tests
use the constants. Ids and key values are never metric tags.

| Metric | Type | Tags |
|---|---|---|
| `deedwork.cache.lookup` | counter | `deedwork.query.type` (the query; the personalizer, for a personalizer's input), `deedwork.cache.result` (`hit` / `miss` / `bypass` / `unavailable`: the shared store could not be reached, the read came from the database) |
| `deedwork.cache.eviction` | counter | `deedwork.cache.reason` (`commit` / `ttl` / `size` / `outside`): an entry found invalid or dropped (in the shared store only `commit`: an entry from an older generation was read) |
| `deedwork.cache.entry.count` | observable gauge | the number of entries in memory (in-memory mode only; with the shared store it reports 0) |
| `deedwork.cache.store_error` | counter | `deedwork.cache.operation` (`read` / `write` / `bump` / `flush`): an operation on the shared store that failed (the store could not be reached, or a stored value could not be read back, which counts as a failed read and then as a miss) |

Log (shared store only): `5001 deedwork.cache.store_unavailable` (warning; the operation and the type of the exception, not its message: a connection string can carry a password),
at most once every 10 seconds (so that every query during an outage does not fill the log; the count is in the metric). A `bump` error means "this command's invalidation did not
reach the other replicas, staleness is at most one lifetime": a candidate for an alarm.

Hit rate: `hit / (hit + miss)` per query. The effect of the cache on the `409` rate shows in the core's `deedwork.command.duration` (`deedwork.outcome=conflict`)
metric.

## Cost (measured)

### In-memory mode

`CachingCostTests` (SQLite in memory, 20 products) measures the allocation of a hit against the direct query: the hit must allocate less than the direct query and stay within its budget (Release / Debug):

| | Direct query | Hit |
|---|---|---|
| Detail (`GetProduct`) | tens of kilobytes | 704 / 1288 bytes (budget 768 / 1352) |
| Page (`ListCategories`, 1 row) | tens of kilobytes | 1088 / 1584 bytes (budget 1152 / 1648) |
| Personalized page (20 rows) | over a hundred kilobytes | 3432 / 4152 bytes (budget 3496 / 4216) |

The budgets in the test are the highest measured value + 64. The test also reports times but does not pin them: a hit takes microseconds, the direct query far longer.

- On a hit, the handler and the context are not built; what remains is the single gate's own work (measurement, authorization, the DI scope), the key object and the list shell.
- **Per command in an application that turns the cache on:** +984 bytes (handing the committed transaction to the listener and reading the id fields of the event; the `CachingCostTests` budget is 1048).
- **For an application that does not use the package:** zero: the core's cost tests (`HotPathAllocationTests`) measure on an application without the cache, and their
  constants did not change when the package was added (their budgets today: the single gate 1272 / 752, the command pipeline's own share 8672 / 5792; Debug / Release).
- **For an application that uses a module with cached queries but has the cache off:** for a query with `VaryBy`, the key value (the resolver, the holder in scope,
  `KeySet`) is still built: a few hundred bytes per query, a small fraction of the query's own allocation (not pinned in a test). This is the cost of the decision that the handler sees the typed key, not the person; when the cache is on, this value also goes into the key and is not built a second time.
- Memory: the limit is `MaxEntries` (the memory per entry depends on the size of the result; not measured). The generation table is a fixed 512 KB (65,536 × 8 bytes).

### Shared store (Redis)

`RedisCostTests` (Release; Garnet inside the test process instead of Redis, a local round trip; with Redis over a network, the network round trip is added; allocation is counted across the whole
process, including the Redis client's reader threads). The test reports times and allocations but pins only that a hit allocates less than the direct query and that a command allocates less than 16 KB more; the round trips are pinned in `RedisCachingTests.RoundTripsPerOperation`:

| | Direct query | Hit (shared store) |
|---|---|---|
| Detail (`GetProduct`), SQLite / PostgreSQL | allocates more than the hit | **1 round trip**, a few kilobytes |
| Personalized page (20 rows) | allocates more than the hit | 2 round trips (page + input), more than the detail (the value is rebuilt from JSON) |
| Miss | | 2 round trips + database |

- **Per command** (an application that turns the cache on): 1 round trip (the increment) and a few kilobytes.
  This is more than the +984 bytes of in-memory mode: the network call, the script arguments and the awaited task.
- The allocation on a hit is above that of in-memory mode: the Redis client (command, result array, task) and rebuilding the value from JSON
  (20 rows in the page). The time is dominated by the local round trip: faster than the direct query, slower than an in-memory hit.
- **For an application that does not use the package:** zero (as above; the core's hook for a listener that the command awaits builds nothing and waits for nothing
  when no listener is registered. The same rule, "an application without the hook pays less than one with the hook", is measured for the synchronous hooks in `HotPathAllocationTests`).

## Pitfalls

1. **The cache in a rule:** if you suppress DW014 and decide on a value that came from the cache, a quota can be exceeded (the append condition does not see that read). The suppression is only for the pattern "read first, read again
   in the slice"; the read in the slice is done from the database.
2. **A resolver with a missing key:** everything that changes the result must be in the key. When people see only "their own" records (students in the sample), visibility also depends on the person themselves,
   so the set of institutions alone is not a sufficient key (in the sample, student queries are uncached for this reason).
3. **Sorting by a per-person value:** a list sorted or filtered by the personalizer's value is paged wrongly (see "The partitioning rule" above).
4. **A key with a collection:** inside a `record`, `IReadOnlyCollection<T>` is compared by reference; use `KeySet<T>`.
5. **A hidden table in a helper:** the analyzer follows helper and extension methods whose source is in the same assembly. It cannot see inside a method from another assembly or one called through an interface or a virtual member: if the context is passed to such a method, the build fails with DW015; if only a query is passed, nothing reports the table it reaches. In both cases write `DependsOn`.
6. **In-memory mode with many replicas:** when several replicas run behind a load balancer, a user can save a change and then not see it with an in-memory cache (a request that lands on another
   replica sees the old value until the `Ttl` runs out). With many replicas, use the shared store (`o.UseRedis(…)`).
7. **Outside-event writes:** hand-written SQL and the data steps of migrations do not announce themselves (only a write inside an `OutsideEvents` scope does): even in this process, the old value
   may be visible until the lifetime runs out.
8. **A key per person:** `VaryBy` per customer gives every customer their own copy; hits fall to one person's repeats. If the per-person part
   is small, use a personalizer; if not, do not cache.
9. **A wrong prefix in the shared store:** two replicas that use the same database with different prefixes do not see each other's commands (each invalidates only its own cache);
   two environments (production, test) with the same prefix read each other's results. The prefix is the name of "this database".
10. **A field that does not go into JSON:** in the shared store, `[JsonIgnore]`, a non-public property or a field in the key or result type is a startup error; make it a public
   property (in-memory mode does not have this problem: the value never leaves the process).

## In tests

- Turning the cache on in `TestApp`: `TestApp.Start(s => s.AddDeedworkCaching())` (`AddDeedworkCore` registers the resolvers automatically). Every test gets a new application and an empty cache.
- The shared store: "Multiple replicas: the shared store (Redis)" → "In tests".
- The freshness contract: "query → command → query: is it fresh?".
- Counting trips to the database: `TestApp.Sql` (the running SQL log).
