---
name: "deedwork-caching"
description: "Use when caching a Deedwork query's result (Deedwork.Caching), shared or varied by organization, user group or user. Covers [Cached], Ttl, DependsOn, VaryBy resolvers (ICacheVary, KeySet), personalizers (IPersonalizer), AddDeedworkCaching in memory or a shared store (UseRedis), and the hard rule that a rule's input never comes from the cache (DW014). Also DW013-DW018 and DW060 fixes."
when_to_use: "A slow or frequently read query, a list that differs per organization or user group, per-user prices on a shared list, or a caching analyzer error."
metadata:
  author: "Deedwork"
  tags: "caching, queries, redis, dotnet, deedwork"
---

# Deedwork caching: cache the result, never the rule

Optional package `Deedwork.Caching`. A query marked `[Cached]` is served from the cache behind the single gate (after authorization); entries are
invalidated when a command that changes what the query read is committed. Dependencies are inferred at build time from the handler body.

## Prerequisites

- Package `Deedwork.Caching` in the module that marks queries; its analyzers come with it.
- Host: `builder.Services.AddDeedworkCaching()` with the modules (single instance: process memory; outside development declare it:
  `o.SingleInstance = true` or `Deedwork:Caching:SingleInstance=true`). Several instances: `AddDeedworkCaching(o => o.UseRedis(connection, prefix))`
  with `Deedwork.Caching.Redis`. Feature code is the same in both modes. Apps that never call it pay nothing.

## Mark the query

```csharp
[Page("Book", "Books", List = typeof(ListBooks))]
[Cached]
public record GetBook([Label("Book")] BookId BookId) : IQuery<BookDetails?>;

public record BookDetails(
    [Label("Title")] string Title,
    [Label("Borrower")] string? Borrower,
    [Label("On loan")] bool OnLoan,
    [Label("Withdrawn")] bool Withdrawn,
    [Hidden] long Version);

public sealed class GetBookHandler(LibraryDbContext db) : IQueryHandler<GetBook, BookDetails?>
{
    public Task<BookDetails?> Handle(GetBook query, CancellationToken ct = default) =>
        db.Books.AsNoTracking()
            .Where(b => b.BookId == query.BookId)
            .Select(b => new BookDetails(b.Title, b.Borrower, b.Borrower != null, b.WithdrawnAt != null, b.Version))
            .SingleOrDefaultAsync(ct);
}
```

A detail query that reads one record by its id (single table, `x.BookId == q.BookId` or `FindAsync`) is **id-level**: only that record's
change clears it. Anything else is type-level (any change of the read types).

- `[Cached(Ttl = 300)]` seconds: the longest staleness after writes outside events (manual SQL, migrations). Default 30 s. Negative is a build error (`DW060`); `0` means the default.
- `[Cached(DependsOn = [typeof(Book)])]` when the analyzer cannot see the reads (helper behind an interface, raw SQL, another assembly).
- **Varies by person** (visibility, price group): name a resolver, the handler receives only its typed key:
  `[Cached(VaryBy = typeof(VisibleOrganizationsScope))]`, `sealed class VisibleOrganizationsScope : ICacheVary<VisibleOrganizations>` with
  `KeyOf(ClaimsPrincipal user)`, key = immutable record; collections in a key are `KeySet<T>`. The handler takes `VisibleOrganizations`
  in its constructor, never `ICurrentUser`.
- **Same rows, per-person values** (price, "is favourite"): a personalizer, `[Cached(Personalize = typeof(PriceList))]` with
  `IPersonalizer<TRow, TInput, TKey, TSelf>`; `Input(TKey key, ct)` sees only the key, `static Apply(row, input)` returns a full row.

## Don't

| Don't | What happens | Instead |
|---|---|---|
| Call a cached query from a command handler, subscriber or slice (`DW014`) | The guard does not see cached input: two commands take the last seat | Read from `db` in the slice; a cached preview is a narrow, justified `#pragma` plus a re-read |
| Inject `ICurrentUser`, `IHttpContextAccessor`, `IServiceProvider` into a cached handler (`DW013`) | Person-dependent result shared across people | `VaryBy` resolver, handler takes the key |
| Mutable result or key (`set`, `List<T>`, arrays) (`DW016`) | Entries are shared between requests | `record` with `init`, `IReadOnlyList<T>`, `KeySet<T>` in keys |
| Cache a query over tables events do not change (event log, inbox, `[OutsideEvents]`) (`DW015`) | Only the TTL would clear it | Do not cache |
| Sort or filter by a personalized value (`DW018`) | Order, page bounds and totals are wrong | Put it in the key (`VaryBy`) or a read model |
| Memory mode with several instances | One instance's command cannot clear the others | `UseRedis` |
| Treat the cache as authorization | Authorization is asked before the cache | Access policy |

## Read more

- [When to use it and when not](https://deedwork.github.io/caching#when-to-use-it-and-when-not), [Marking a query: `[Cached]`](https://deedwork.github.io/caching#marking-a-query-cached)
- [Path 1: the query says what it varies by (`VaryBy`)](https://deedwork.github.io/caching#path-1-the-query-says-what-it-varies-by-varyby), [Path 2: shared result + per-person value (personalizer)](https://deedwork.github.io/caching#path-2-shared-result--per-person-value-personalizer)
- [Analyzer and startup check](https://deedwork.github.io/caching#analyzer-and-startup-check), [Multiple replicas: the shared store (Redis)](https://deedwork.github.io/caching#multiple-replicas-the-shared-store-redis)
- [2. Caching: cache the result, never the rule](https://deedwork.github.io/best-practices#2-caching-cache-the-result-never-the-rule)
