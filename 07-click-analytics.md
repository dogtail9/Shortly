# Module 7: Click analytics

> **Time:** about 90 minutes · **You need:** Module 6 finished

Shortly should count clicks: how many, on which days, coming from where. The obvious way is to insert a row into SQL Server on every redirect. In this module you do it differently, so that counting never slows a redirect down: the Redirect API drops each click into a **Redis Stream**, and a background service in the Admin API moves the clicks to SQL in batches. You then watch the stream fill up and drain while you stop and start the consumer from the dashboard, and you meet the last page of the dashboard: **Metrics**.

## What you'll learn

- Why the redirect path never writes to SQL Server, and what the application gives up in return
- What a Redis Stream and a **consumer group** are: entries, consumers, pending entries, acknowledging, and what happens when a consumer crashes
- How a background service reads a stream in batches and writes them to SQL without losing clicks
- How to watch a stream from outside with `redis-cli` (`XLEN`, `XINFO GROUPS`, `XPENDING`)
- How to read the **Metrics** page of the dashboard, and where its numbers come from
- Why a trace of a redirect ends at Redis, and what it would take to connect it to the consumer's work

## Where you are

After module 6, `GET /{code}` on the Redirect API answers with `302`, using Redis as a cache in front of SQL Server. The Admin API manages links. Nothing counts clicks yet: `clickCount` is `0` on every link.

The AppHost and the database need **no changes** in this module. Both APIs already reference Redis, and the `ClickEvents` table and the `ClickCount` column have existed since module 3.

Confirm your starting point. In the `Shortly` folder, with the app **not** running:

```powershell
git status --short
dotnet build Shortly.sln
```

✅ **Checkpoint:** `git status --short` prints nothing (module 6 is committed), and the build ends with `Build succeeded.`

## Concepts

### Why the redirect path never writes to SQL

A redirect that is answered from the cache costs one Redis read, about a millisecond. If it also had to insert a row into SQL Server, every click would:

- **wait for a database write**, which is many times slower than the cache read you just worked for in module 6,
- **depend on SQL Server being up**, although the redirect itself doesn't need it,
- **compete for the database** with every other click, so a burst of traffic would pile up at the slowest part of the system.

Click statistics don't have to be exact to the millisecond. Nobody notices if a click shows up in the statistics a second late. So Shortly separates the two jobs:

```text
 visitor ──GET /{code}──► Redirect API ──XADD──► Redis Stream "shortly:clicks"
                              │                         │
                              └──302──► target URL      │ consumer group "click-writers"
                                                        ▼
                         Admin API: ClickConsumer ──batch INSERT ClickEvents──► SQL Server
                                                  └─UPDATE ShortLinks.ClickCount
```

The Redirect API only *records* the click, with one fast Redis command, and answers. A background service, the **consumer**, *processes* the clicks later, many at a time. The stream between them is a **queue**: it holds the clicks until the consumer has dealt with them.

What Shortly gives up: statistics lag about a second behind, and in rare failure cases a click can be lost or counted twice (you'll see exactly when). For click statistics that is a good trade. For payments it wouldn't be.

### Redis Streams in plain words

A **Redis Stream** is an append-only log stored under one key, here `shortly:clicks`.

- **Entry.** One record in the log. It has an id that Redis generates, such as `1796556903558-0` (a timestamp in milliseconds, a dash, and a counter), and a set of field–value pairs. A click is the fields `linkId`, `at`, `ref` and `ua`.
- **Append.** `XADD` adds an entry at the end. Nothing is ever inserted in the middle.
- **Entries stay.** Reading an entry does not remove it. It stays until someone deletes it (`XDEL`) or the stream is trimmed to a maximum length.

That last point is the difference from Redis' simpler publish/subscribe feature, where a message is gone if nobody is listening at that moment. A stream keeps the clicks while the consumer is down.

### Consumer groups

If two programs read the same stream on their own, both get every entry. For a work queue you want the opposite: each click handled by exactly one worker, even when several workers run. That is what a **consumer group** does.

- **Consumer group.** A named reader of the stream, here `click-writers`. Redis keeps the group's position in the stream: which entry it handed out last.
- **Consumer.** One member of the group, with a name. Each running copy of the click consumer is one consumer. When a consumer asks the group for new entries (`XREADGROUP`), Redis gives it entries no other member has received and moves the group's position forward.
- **Pending entries.** Handing an entry to a consumer doesn't mean the work got done. Redis remembers every entry it handed out as **pending** for that consumer.
- **Acknowledge.** When the consumer has finished its work, it tells Redis with `XACK`. Only then does Redis take the entry off the pending list.
- **When a consumer crashes** between receiving entries and acknowledging them, those entries stay pending, with the dead consumer as owner. Another consumer can take them over (`XAUTOCLAIM`) once they have been pending longer than a time limit, and process them.

The life of one click:

```text
 XADD ───────────────► in the stream, not yet handed to the group   (counted as "lag")
                                │
                                │ XREADGROUP by consumer A
                                ▼
                       pending for consumer A                        (counted as "pending")
                          │                 │
       A writes to SQL,   │                 │ A crashes; after 60 seconds
       then XACK          │                 │ consumer B takes over with XAUTOCLAIM
                          ▼                 ▼
                    acknowledged      pending for consumer B ──► B writes to SQL, XACK
                          │
                          │ XDEL
                          ▼
                   removed from the stream
```

Two numbers describe the health of this pipeline, and you will read both with `redis-cli`:

- **lag**: entries in the stream that the group has not handed to any consumer yet. A growing lag means nobody is reading.
- **pending**: entries that were handed out but not acknowledged. A growing pending count means consumers receive work and fail to finish it.

Because an entry is acknowledged only *after* the SQL write, a crash can never lose a click that reached the stream. The other side of that coin: if a consumer crashes after the SQL write but before the acknowledgement, the click is processed again and counted twice. This guarantee is called **at-least-once delivery**.

### Batching

The consumer doesn't write clicks one by one. Each round it takes up to 100 entries, inserts them in one transaction, and adds each link's number of clicks to its `ClickCount` with a single `UPDATE`. Under load, 100 clicks cost roughly the same number of database round trips as one click.

## 7.1 The stream contract in `Shortly.Data`

The Redirect API writes the stream and the Admin API reads it. Both must use the same key, the same group name and the same field names, so these go in the shared project, next to the cache key from module 5.

Create the folder `Shortly.Data/Clicks`, and in it the file `Shortly.Data/Clicks/ClickStream.cs`:

```csharp
namespace Shortly.Data.Clicks;

/// <summary>
/// The Redis Stream that carries clicks from the Redirect API (producer)
/// to the click consumer in the Admin API.
/// </summary>
public static class ClickStream
{
    public const string Key = "shortly:clicks";

    public const string ConsumerGroup = "click-writers";

    // Fields of each stream entry.
    public const string LinkIdField = "linkId";
    public const string OccurredAtField = "at"; // Unix time in milliseconds, UTC
    public const string ReferrerField = "ref";
    public const string UserAgentField = "ua";
}
```

## 7.2 Redirect API: the click recorder

The Redirect API's only new job is to append one entry per click.

Create `Shortly.Redirect.Api/Redirects/ClickRecorder.cs`:

```csharp
using Shortly.Data.Clicks;
using Shortly.Data.Entities;
using StackExchange.Redis;

namespace Shortly.Redirect.Api.Redirects;

/// <summary>Appends one entry per click to the click stream. Never touches SQL.</summary>
public sealed class ClickRecorder(IConnectionMultiplexer redis, ILogger<ClickRecorder> logger)
{
    /// <summary>
    /// Safety cap if the consumer is down for a long time. Redis trims the oldest
    /// entries beyond this (approximately, which is cheaper than an exact trim).
    /// </summary>
    private const int MaxStreamLength = 1_000_000;

    public void Record(int linkId, HttpRequest request)
    {
        if (!redis.IsConnected)
        {
            logger.LogWarning("Redis unavailable, click on link {LinkId} not recorded", linkId);
            return;
        }

        NameValueEntry[] fields =
        [
            new(ClickStream.LinkIdField, linkId),
            new(ClickStream.OccurredAtField, DateTimeOffset.UtcNow.ToUnixTimeMilliseconds()),
            new(ClickStream.ReferrerField, Truncate(request.Headers.Referer.ToString(), ClickEvent.ReferrerMaxLength)),
            new(ClickStream.UserAgentField, Truncate(request.Headers.UserAgent.ToString(), ClickEvent.UserAgentMaxLength)),
        ];

        try
        {
            // FireAndForget: the command is queued and the redirect doesn't wait for Redis to answer.
            redis.GetDatabase().StreamAdd(
                ClickStream.Key,
                fields,
                maxLength: MaxStreamLength,
                useApproximateMaxLength: true,
                flags: CommandFlags.FireAndForget);
        }
        catch (RedisException ex)
        {
            logger.LogWarning(ex, "Could not record click on link {LinkId}", linkId);
        }
    }

    private static string Truncate(string value, int maxLength) =>
        value.Length <= maxLength ? value : value[..maxLength];
}
```

What matters here:

- **`CommandFlags.FireAndForget`.** `StreamAdd` sends the Redis command `XADD`. With this flag the command is put on the connection and the method returns at once, without waiting for Redis to confirm. The redirect is never delayed by click recording. The price: if Redis fails at that very moment, that one click is lost, and nobody is told.
- **The link id, not the code**, goes in the stream. The id comes from the cached value of module 6 (`{"Id":…,"TargetUrl":…}`), so recording a click costs no extra lookup.
- **`maxLength` with `useApproximateMaxLength`.** A safety cap. If the consumer is down for a very long time, Redis drops the oldest entries beyond about a million instead of filling its memory.
- **Referrer and user agent are cut** to the column sizes from module 3, so an oversized header can't make the consumer's insert fail later.
- **`redis.IsConnected`.** If Redis is down, redirects still work from SQL (module 6), but there is nowhere to put the click. It is dropped, with a warning in the log.

## 7.3 Redirect API: record the click in the controller

Open `Shortly.Redirect.Api/Controllers/RedirectController.cs` and make two changes.

**1.** Find the class declaration:

```csharp
public sealed partial class RedirectController(LinkResolver resolver) : ControllerBase
```

Replace it with this line, which adds the `ClickRecorder` as a second constructor parameter:

```csharp
public sealed partial class RedirectController(LinkResolver resolver, ClickRecorder clicks) : ControllerBase
```

**2.** Find this comment line inside the `Follow` method:

```csharp
        // Module 7 records the click here.
```

Replace it with these two lines:

```csharp
        // Queued in a Redis Stream; the Admin API writes it to SQL (module 7).
        clicks.Record(link.Id, Request);
```

The complete file now looks like this:

```csharp
using System.Text.RegularExpressions;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Shortly.Data.Entities;
using Shortly.Redirect.Api.Redirects;

namespace Shortly.Redirect.Api.Controllers;

[ApiController]
[AllowAnonymous]
public sealed partial class RedirectController(LinkResolver resolver, ClickRecorder clicks) : ControllerBase
{
    /// <summary>Redirects a short code to its target URL.</summary>
    [HttpGet("{code}")]
    public async Task<IActionResult> Follow(string code, CancellationToken cancellationToken)
    {
        // Generated codes are base62 and aliases add '-' and '_' (module 5).
        // Anything else can't exist, so don't spend a Redis or SQL call on it.
        if (code.Length > ShortLink.CodeMaxLength || !CodeFormat().IsMatch(code))
        {
            return NotFound();
        }

        var link = await resolver.ResolveAsync(code, cancellationToken);
        if (link is null)
        {
            return NotFound();
        }

        // Queued in a Redis Stream; the Admin API writes it to SQL (module 7).
        clicks.Record(link.Id, Request);

        // 302, not 301: browsers cache a 301 forever and would skip this endpoint next time.
        Response.Headers.CacheControl = "no-store";
        return Redirect(link.TargetUrl);
    }

    [GeneratedRegex("^[A-Za-z0-9_-]+$")]
    private static partial Regex CodeFormat();
}
```

The call sits after the two `NotFound()` returns, so only links that exist are counted. A `404` is not a click on anything.

## 7.4 Redirect API: register the recorder

Open `Shortly.Redirect.Api/Program.cs`. Directly below the line

```csharp
builder.Services.AddScoped<LinkResolver>();
```

add this line:

```csharp
builder.Services.AddSingleton<ClickRecorder>();
```

The recorder is a singleton because it keeps no per-request state, and the `IConnectionMultiplexer` it uses is a singleton too.

✅ **Checkpoint:** that part of `Program.cs` now reads:

```csharp
builder.Services.Configure<RedirectCacheOptions>(builder.Configuration.GetSection(RedirectCacheOptions.SectionName));
builder.Services.AddScoped<LinkResolver>();
builder.Services.AddSingleton<ClickRecorder>();
```

## 7.5 Admin API: the click consumer

Now the other end: a `BackgroundService` that reads the stream as a member of the consumer group and writes the clicks to SQL Server. It is the longest file of this module. Read the explanation below it before you move on; it maps the code to the concepts from the start of the module.

Create the folder `Shortly.Admin.Api/Clicks`, and in it the file `Shortly.Admin.Api/Clicks/ClickConsumer.cs`:

```csharp
using Microsoft.EntityFrameworkCore;
using Shortly.Data;
using Shortly.Data.Clicks;
using Shortly.Data.Entities;
using StackExchange.Redis;

namespace Shortly.Admin.Api.Clicks;

/// <summary>
/// Reads clicks from the Redis Stream as a member of the consumer group, writes them to SQL
/// in batches and updates ShortLink.ClickCount. Several Admin API replicas can run this side by
/// side: the group hands every entry to exactly one of them.
/// </summary>
public sealed class ClickConsumer(
    IConnectionMultiplexer redis,
    IServiceScopeFactory scopeFactory,
    ILogger<ClickConsumer> logger) : BackgroundService
{
    private const int BatchSize = 100;
    private static readonly TimeSpan IdleDelay = TimeSpan.FromSeconds(1);
    private static readonly TimeSpan ErrorDelay = TimeSpan.FromSeconds(5);

    /// <summary>Entries a consumer read but didn't acknowledge for this long are taken over.</summary>
    private static readonly TimeSpan ClaimAfter = TimeSpan.FromSeconds(60);

    // Unique per process, so replicas (and restarts) never share a consumer name.
    private readonly string consumerName = $"{Environment.MachineName}-{Environment.ProcessId}";

    private sealed record ParsedClick(int LinkId, DateTimeOffset OccurredAt, string? Referrer, string? UserAgent);

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        var stream = redis.GetDatabase();
        await EnsureConsumerGroupAsync(stream, stoppingToken);
        logger.LogInformation("Click consumer {Consumer} started", consumerName);

        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                // 1. Entries that another consumer (or an earlier failed batch) left unacknowledged.
                var claimed = await stream.StreamAutoClaimAsync(
                    ClickStream.Key, ClickStream.ConsumerGroup, consumerName,
                    (long)ClaimAfter.TotalMilliseconds, "0-0", BatchSize);
                var entries = claimed.ClaimedEntries;
                if (entries.Length > 0)
                {
                    logger.LogWarning("Claimed {Count} unacknowledged click(s)", entries.Length);
                }
                else
                {
                    // 2. New entries, never delivered to any consumer in the group.
                    entries = await stream.StreamReadGroupAsync(
                        ClickStream.Key, ClickStream.ConsumerGroup, consumerName,
                        StreamPosition.NewMessages, BatchSize);
                }

                if (entries.Length == 0)
                {
                    await Task.Delay(IdleDelay, stoppingToken);
                    continue;
                }

                await SaveAsync(entries, stoppingToken);

                // 3. Only after the SQL commit: acknowledge, then delete, so the stream stays small.
                var ids = entries.Select(e => e.Id).ToArray();
                await stream.StreamAcknowledgeAsync(ClickStream.Key, ClickStream.ConsumerGroup, ids);
                await stream.StreamDeleteAsync(ClickStream.Key, ids);
            }
            catch (OperationCanceledException) when (stoppingToken.IsCancellationRequested)
            {
                break;
            }
            catch (RedisServerException ex) when (ex.Message.StartsWith("NOGROUP"))
            {
                // The stream or group was deleted (for example a Redis reset). Create it again.
                await EnsureConsumerGroupAsync(stream, stoppingToken);
            }
            catch (Exception ex)
            {
                // The batch stays pending in the group and is claimed again after ClaimAfter.
                logger.LogError(ex, "Saving clicks failed, retrying in {Delay}", ErrorDelay);
                await Task.Delay(ErrorDelay, stoppingToken);
            }
        }
    }

    private async Task EnsureConsumerGroupAsync(IDatabase stream, CancellationToken stoppingToken)
    {
        while (true)
        {
            try
            {
                // Position 0: also process clicks recorded before the group existed.
                await stream.StreamCreateConsumerGroupAsync(
                    ClickStream.Key, ClickStream.ConsumerGroup, StreamPosition.Beginning, createStream: true);
                logger.LogInformation("Created consumer group {Group}", ClickStream.ConsumerGroup);
                return;
            }
            catch (RedisServerException ex) when (ex.Message.StartsWith("BUSYGROUP"))
            {
                return; // Already exists: the normal case.
            }
            catch (RedisException ex)
            {
                logger.LogWarning(ex, "Redis not ready, retrying in {Delay}", ErrorDelay);
                await Task.Delay(ErrorDelay, stoppingToken);
            }
        }
    }

    private async Task SaveAsync(StreamEntry[] entries, CancellationToken cancellationToken)
    {
        var clicks = new List<ParsedClick>(entries.Length);
        foreach (var entry in entries)
        {
            if (Parse(entry) is { } click)
            {
                clicks.Add(click);
            }
            else
            {
                // Acknowledged with the rest of the batch, so a bad entry can't block the stream.
                logger.LogWarning("Skipping malformed click entry {EntryId}", entry.Id);
            }
        }

        if (clicks.Count == 0)
        {
            return;
        }

        using var scope = scopeFactory.CreateScope();
        var db = scope.ServiceProvider.GetRequiredService<ShortlyDbContext>();

        // A link can be deleted between the click and now. Its clicks are dropped.
        var linkIds = clicks.Select(c => c.LinkId).Distinct().ToList();
        var existing = (await db.ShortLinks
            .Where(l => linkIds.Contains(l.Id))
            .Select(l => l.Id)
            .ToListAsync(cancellationToken)).ToHashSet();

        var dropped = clicks.RemoveAll(c => !existing.Contains(c.LinkId));
        if (dropped > 0)
        {
            logger.LogInformation("Dropped {Count} click(s) for deleted links", dropped);
        }

        if (clicks.Count == 0)
        {
            return;
        }

        // Aspire enables EF Core's retrying execution strategy. A transaction you start yourself
        // must then run inside ExecuteAsync, so a retry repeats the whole unit of work.
        var strategy = db.Database.CreateExecutionStrategy();
        await strategy.ExecuteAsync(async () =>
        {
            db.ChangeTracker.Clear(); // A retry starts from scratch.
            await using var transaction = await db.Database.BeginTransactionAsync(cancellationToken);

            db.ClickEvents.AddRange(clicks.Select(c => new ClickEvent
            {
                ShortLinkId = c.LinkId,
                OccurredAt = c.OccurredAt,
                Referrer = c.Referrer,
                UserAgent = c.UserAgent,
            }));
            await db.SaveChangesAsync(cancellationToken);

            // One UPDATE per link in the batch: ClickCount = ClickCount + n.
            foreach (var link in clicks.GroupBy(c => c.LinkId))
            {
                var count = link.Count();
                await db.ShortLinks
                    .Where(l => l.Id == link.Key)
                    .ExecuteUpdateAsync(s => s.SetProperty(l => l.ClickCount, l => l.ClickCount + count), cancellationToken);
            }

            await transaction.CommitAsync(cancellationToken);
        });

        logger.LogInformation("Saved {Clicks} click(s) for {Links} link(s)", clicks.Count, existing.Count);
    }

    private static ParsedClick? Parse(StreamEntry entry)
    {
        try
        {
            if (!int.TryParse((string?)entry[ClickStream.LinkIdField], out var linkId) ||
                !long.TryParse((string?)entry[ClickStream.OccurredAtField], out var unixMs))
            {
                return null;
            }

            return new ParsedClick(
                linkId,
                DateTimeOffset.FromUnixTimeMilliseconds(unixMs),
                NullIfEmpty((string?)entry[ClickStream.ReferrerField]),
                NullIfEmpty((string?)entry[ClickStream.UserAgentField]));
        }
        catch (ArgumentOutOfRangeException)
        {
            return null; // Timestamp out of range.
        }
    }

    private static string? NullIfEmpty(string? value) => string.IsNullOrEmpty(value) ? null : value;
}
```

How it works, in the order things happen:

| Part of the code | Redis command | Why |
|---|---|---|
| `EnsureConsumerGroupAsync` | `XGROUP CREATE` | Creates the stream and the group `click-writers` if they don't exist. Redis answers `BUSYGROUP` if the group is already there, which is the normal case on every start but the first. |
| `consumerName` | | The machine name plus the process id. Every running copy of the Admin API is its own consumer in the group. |
| `StreamAutoClaimAsync(…, ClaimAfter, …)` | `XAUTOCLAIM` | First, look for entries that have been pending for more than 60 seconds: left behind by a crashed copy, by an earlier run of this process (a restart gives a new consumer name), or by a batch of its own that failed. Take them over. |
| `StreamReadGroupAsync(…, StreamPosition.NewMessages, BatchSize)` | `XREADGROUP … >` | If there was nothing to take over, ask for up to 100 *new* entries. Redis marks them as pending for this consumer. |
| `Task.Delay(IdleDelay)` | | Nothing to do: wait one second and ask again. So an idle consumer sends two cheap commands per second. |
| `SaveAsync` | | Writes the batch to SQL (see below). |
| `StreamAcknowledgeAsync`, then `StreamDeleteAsync` | `XACK`, `XDEL` | Only after the SQL transaction is committed: acknowledge the entries, then delete them from the stream. With a single consumer group nobody else needs them, and the stream stays small. |
| `catch (Exception)` around the loop body | | If saving fails, for example because SQL Server is unreachable, nothing is acknowledged. The entries stay pending and are picked up again by the `XAUTOCLAIM` step after 60 seconds. That is the retry. |

And inside `SaveAsync`:

| Part of the code | Why |
|---|---|
| `Parse` returns `null` for a broken entry | A malformed entry is skipped but still acknowledged with the rest of the batch. Otherwise it would be retried forever and block the stream (a "poison message"). |
| Clicks for links that no longer exist are dropped | A link can be deleted between the click and now. The foreign key from module 3 would reject its clicks, and one such row would fail the whole batch. |
| `scopeFactory.CreateScope()` | A hosted service is a singleton, and `ShortlyDbContext` is scoped. So the consumer creates a scope per batch. |
| `CreateExecutionStrategy()` and `ExecuteAsync` | The Aspire SQL Server integration turns on EF Core's automatic retries. EF Core then requires a transaction that you start yourself to run inside the execution strategy, so that a retry repeats the whole unit of work. |
| One transaction for inserts and counts | `ClickEvents` and `ShortLinks.ClickCount` always agree. |
| `ExecuteUpdateAsync(… ClickCount + count …)` | One `UPDATE … SET ClickCount = ClickCount + @n` per link. The addition happens inside SQL Server, so it is correct even when several consumers update the same link at once. |

> **Why polling:** Redis can make a consumer wait for new entries (`XREADGROUP … BLOCK`), but the .NET Redis client shares one connection between all callers and doesn't support blocking commands, because one waiting command would hold up everyone else. Asking once a second is the simple alternative.

**At-least-once, not exactly-once.** If the process dies after the SQL commit but before `XACK`, the batch is still pending, gets claimed after 60 seconds and is written a second time. Those clicks are counted twice. That needs a crash inside a window of a few milliseconds. Closing the window would mean storing each stream entry id in SQL with a unique index, which is more schema and code than click statistics are worth.

## 7.6 Admin API: the stats endpoint

The numbers need a way out. `GET /api/links/{id}/stats?days=30` returns the total, the clicks per day and the top referrers.

Create `Shortly.Admin.Api/Clicks/LinkStatsContracts.cs`:

```csharp
namespace Shortly.Admin.Api.Clicks;

public sealed record LinkStatsResponse(
    int LinkId,
    string Code,
    long TotalClicks,
    int Days,
    int ClicksInPeriod,
    IReadOnlyList<DailyClicks> Daily,
    IReadOnlyList<ReferrerClicks> TopReferrers);

public sealed record DailyClicks(DateOnly Date, int Clicks);

public sealed record ReferrerClicks(string Referrer, int Clicks);
```

Create `Shortly.Admin.Api/Controllers/LinkStatsController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using Shortly.Admin.Api.Clicks;
using Shortly.Admin.Api.Links;
using Shortly.Data;

namespace Shortly.Admin.Api.Controllers;

[ApiController]
[Route("api/links/{id:int}/stats")]
public sealed class LinkStatsController(ShortlyDbContext db, ICurrentUser currentUser) : ControllerBase
{
    /// <summary>Total clicks, clicks per day (UTC) for the last <paramref name="days"/> days, and the top 5 referrers.</summary>
    [HttpGet]
    public async Task<ActionResult<LinkStatsResponse>> Get(
        int id,
        [FromQuery] int days = 30,
        CancellationToken cancellationToken = default)
    {
        days = Math.Clamp(days, 1, 365);

        var link = await db.ShortLinks
            .AsNoTracking()
            .Where(l => l.Id == id && l.OwnerId == currentUser.Id)
            .Select(l => new { l.Id, l.Code, l.ClickCount })
            .SingleOrDefaultAsync(cancellationToken);
        if (link is null)
        {
            return NotFound();
        }

        var today = DateOnly.FromDateTime(DateTime.UtcNow);
        var firstDay = today.AddDays(1 - days);
        var from = new DateTimeOffset(firstDay.ToDateTime(TimeOnly.MinValue), TimeSpan.Zero);

        var clicks = db.ClickEvents
            .AsNoTracking()
            .Where(c => c.ShortLinkId == id && c.OccurredAt >= from);

        // Grouped in SQL. Clicks are stored in UTC, so .Date is the UTC day.
        var perDay = await clicks
            .GroupBy(c => c.OccurredAt.Date)
            .Select(g => new { Day = g.Key, Clicks = g.Count() })
            .ToDictionaryAsync(d => DateOnly.FromDateTime(d.Day), d => d.Clicks, cancellationToken);

        var topReferrers = await clicks
            .Where(c => c.Referrer != null)
            .GroupBy(c => c.Referrer!)
            .Select(g => new { Referrer = g.Key, Clicks = g.Count() })
            .OrderByDescending(r => r.Clicks)
            .ThenBy(r => r.Referrer)
            .Take(5)
            .ToListAsync(cancellationToken);

        // Every day in the period, including days without clicks, so a chart has no gaps.
        var daily = Enumerable.Range(0, days)
            .Select(i => firstDay.AddDays(i))
            .Select(day => new DailyClicks(day, perDay.GetValueOrDefault(day)))
            .ToList();

        return new LinkStatsResponse(
            link.Id,
            link.Code,
            link.ClickCount,
            days,
            daily.Sum(d => d.Clicks),
            daily,
            topReferrers.Select(r => new ReferrerClicks(r.Referrer, r.Clicks)).ToList());
    }
}
```

In short:

- **The same ownership rule as in module 5.** A link that belongs to another user, or doesn't exist, gives `404`.
- **`TotalClicks` is the stored `ClickCount`**, for all time. `ClicksInPeriod` is counted from `ClickEvents` for the chosen number of days.
- **The grouping runs in SQL Server.** One row per day and five referrers come back, not every click.
- **Days are UTC days.** A click at 00:30 in Stockholm (UTC+1 in winter) counts on the previous UTC day.

## 7.7 Admin API: start the consumer

Open `Shortly.Admin.Api/Program.cs` and make two changes.

**1.** Add this as the very first line of the file:

```csharp
using Shortly.Admin.Api.Clicks;
```

**2.** Directly below the line

```csharp
builder.Services.AddScoped<ICurrentUser, DevelopmentCurrentUser>();
```

add an empty line and these two lines:

```csharp
// Writes clicks from the Redis Stream to SQL. Can move to its own worker later.
builder.Services.AddHostedService<ClickConsumer>();
```

The complete file now looks like this:

```csharp
using Shortly.Admin.Api.Clicks;
using Shortly.Admin.Api.Links;
using Shortly.Data;

var builder = WebApplication.CreateBuilder(args);

builder.AddServiceDefaults();

// SQL Server via EF Core and Redis, both configured from the AppHost references.
builder.AddSqlServerDbContext<ShortlyDbContext>("shortlydb");
builder.AddRedisClient("redis");

builder.Services.Configure<ShortLinkOptions>(builder.Configuration.GetSection(ShortLinkOptions.SectionName));
builder.Services.AddSingleton<ShortCodeGenerator>();
builder.Services.AddSingleton<LinkCache>();
builder.Services.AddScoped<ICurrentUser, DevelopmentCurrentUser>();

// Writes clicks from the Redis Stream to SQL. Can move to its own worker later.
builder.Services.AddHostedService<ClickConsumer>();

builder.Services.AddProblemDetails();
builder.Services.AddControllers();
// Learn more about configuring OpenAPI at https://aka.ms/aspnet/openapi
builder.Services.AddOpenApi();

var app = builder.Build();

app.MapDefaultEndpoints();

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
}

app.UseHttpsRedirection();

app.UseAuthorization();

app.MapControllers();

app.Run();
```

`AddHostedService` starts the consumer together with the Admin API and stops it when the Admin API stops. For Aspire this means: the consumer is part of the `admin-api` resource. When you stop `admin-api` in the dashboard later in this module, you stop the consumer.

> **Note:** The consumer only needs Redis and SQL Server, not the rest of the Admin API. If clicks ever needed their own scaling, you could move `ClickConsumer.cs` to a worker project of its own and add that project to the AppHost with references to `db` and `redis`, the same way the migration service was added in module 4. The stream and the consumer group would not change.

## 7.8 Add the stats request to the `.http` file

Open `Shortly.Admin.Api/Shortly.Admin.Api.http` and add these lines at the end of the file, after the `### Health (SQL + Redis)` request. Leave one empty line before `###`:

```http
### Click stats for a link (last 7 days)
GET {{Shortly.Admin.Api_HostAddress}}/api/links/2/stats?days=7
Accept: application/json
```

The `2` in the address is a link id. You use the request in 7.11.

## 7.9 Build and run

In the `Shortly` folder:

```powershell
dotnet build Shortly.sln
```

✅ **Checkpoint:** `Build succeeded.` with `0 Warning(s)` and `0 Error(s)`.

Start the app and leave the terminal open:

```powershell
aspire run
```

Open the dashboard and wait until `admin-api` and `redirect-api` show **Running** in the resource list. Then click `admin-api` in the resource list and choose **Console logs** in the top bar.

✅ **Checkpoint:** near the end of the log you find these lines (the consumer name is your machine name and a process id):

```text
info: Shortly.Admin.Api.Clicks.ClickConsumer[0]
      Created consumer group click-writers
info: Shortly.Admin.Api.Clicks.ClickConsumer[0]
      Click consumer DESKTOP-ABC123-12345 started
```

`Created consumer group` appears only the first time. The group is stored in Redis, and Redis keeps its data in a volume, so on later starts the group already exists.

As in module 6, set up two more terminals:

- **The second terminal:** a PowerShell terminal in the `Shortly` folder with the two API addresses in variables. Use the `https` addresses shown on the `redirect-api` and `admin-api` rows in the dashboard, with your own ports in place of `<port …>`:

  ```powershell
  $redirect = "https://localhost:<port of redirect-api>"
  $admin = "https://localhost:<port of admin-api>"
  ```

- **The Redis prompt,** in a third terminal: `redis-cli` inside the Redis container, opened as in [module 6, section 6.9](06-redirect-api.md#69-look-at-the-cache-with-redis-cli):

  ```powershell
  $redis = docker ps --filter "name=redis-" --format "{{.Names}}"
  docker exec -it $redis sh -c 'REDISCLI_AUTH=$REDIS_PASSWORD redis-cli -p 6380'
  ```

  The prompt `127.0.0.1:6380>` appears. If your terminal can't run interactive programs, use the one-command form from the note in section 6.9 for every Redis command below.

## 7.10 Look at the stream and the group

At the Redis prompt, ask for the length of the stream and for its consumer groups:

```text
XLEN shortly:clicks
XINFO GROUPS shortly:clicks
```

✅ **Checkpoint:**

```text
(integer) 0
```

```text
1)  1) "name"
    2) "click-writers"
    3) "consumers"
    4) (integer) 1
    5) "pending"
    6) (integer) 0
    7) "last-delivered-id"
    8) "0-0"
    9) "entries-read"
   10) (nil)
   11) "lag"
   12) (integer) 0
```

`XINFO GROUPS` prints names and values in turns. Read it as: there is one group, `click-writers`; it has one consumer (your Admin API); nothing is pending; `last-delivered-id` `0-0` means it hasn't handed out any entry yet; and the lag is 0. The stream is empty and nobody is behind.

## 7.11 Click a link and read its statistics

Create a link to click on. In the second terminal:

```powershell
Invoke-RestMethod -Method Post "$admin/api/links" -ContentType "application/json" -Body '{"targetUrl":"https://aspire.dev","alias":"click-demo"}'
```

✅ **Checkpoint:** the new link is printed, with `clickCount : 0`. Note its `id`; the commands below call it `<id>`.

Now click it five times: three times with a `Referer` header, as a browser sends when the link is clicked on a web page, and twice without:

```powershell
1..3 | ForEach-Object { curl.exe -s -o NUL -w "%{http_code}`n" -e "https://news.example/post/1" "$redirect/click-demo" }
1..2 | ForEach-Object { curl.exe -s -o NUL -w "%{http_code}`n" "$redirect/click-demo" }
```

✅ **Checkpoint:** each request prints `302` on a line of its own: three lines from the first command and two from the second, five in total.

`1..3 | ForEach-Object { … }` runs the command in braces three times. `-e` sets the `Referer` header. ``-w "%{http_code}`n"`` prints only the status code, followed by a line break (`` `n `` is how you write a line break in a PowerShell string).

Read the statistics. Replace `<id>` with your link's id:

```powershell
Invoke-RestMethod "$admin/api/links/<id>/stats?days=7" | ConvertTo-Json -Depth 3
```

✅ **Checkpoint:** (`linkId` and the dates are yours)

```json
{
  "linkId": 3,
  "code": "click-demo",
  "totalClicks": 5,
  "days": 7,
  "clicksInPeriod": 5,
  "daily": [
    { "date": "2026-11-30", "clicks": 0 },
    { "date": "2026-12-01", "clicks": 0 },
    { "date": "2026-12-02", "clicks": 0 },
    { "date": "2026-12-03", "clicks": 0 },
    { "date": "2026-12-04", "clicks": 0 },
    { "date": "2026-12-05", "clicks": 0 },
    { "date": "2026-12-06", "clicks": 5 }
  ],
  "topReferrers": [
    { "referrer": "https://news.example/post/1", "clicks": 3 }
  ]
}
```

Seven days, the last one today (in UTC) with 5 clicks, and one referrer with 3 clicks. PowerShell prints each object on several lines; the content is what counts. If `totalClicks` is still lower than 5, wait a second and run the command again: the consumer asks for new entries once a second.

You can send the same request from `Shortly.Admin.Api/Shortly.Admin.Api.http`: it is the **Click stats for a link** request you added in 7.8. If your link's id isn't `2`, change the `2` in the address to your id before you send it.

Look at the stream again, at the Redis prompt:

```text
XLEN shortly:clicks
XPENDING shortly:clicks click-writers
```

✅ **Checkpoint:**

```text
(integer) 0
```

```text
1) (integer) 0
2) (nil)
3) (nil)
4) (nil)
```

The stream is empty again: the five entries were read, written to SQL, acknowledged and deleted. `XPENDING` gives a summary of the group's pending entries: the first line is how many (0), and the others would be the lowest and highest pending entry id and the consumers that own them.

On the **Console logs** page of `admin-api` you find one or more lines `Saved <n> click(s) for 1 link(s)`, adding up to 5.

## 7.12 The trace of a click, and where it ends

In the dashboard, open **Traces** and click `redirect-api` in the resource list. Open the newest trace named `redirect-api: GET {code}` (the last row).

![The trace of a redirect with a Redis GET and a Redis XADD and no SQL span](images/m07-trace-redirect-xadd.png)

> **Note:** Redis spans reach the dashboard in batches (module 5). If the trace shows fewer rows than described below, go back to the list, wait ten seconds and open it again.

✅ **Checkpoint:** three rows:

| Row | What it is |
|---|---|
| `GET {code}` | The HTTP request. |
| `DATA redis GET` | The cache lookup from module 6. A hit, because the link was cached by the first click. |
| `DATA redis XADD` | The click being appended to the stream. |

There is no SQL span. A redirect for a cached link talks to Redis twice and to nothing else, and it still gets counted. (The trace of the *first* click on `click-demo` also has `SELECT [ShortLinks]` and `DATA redis SETEX`, because that one was a cache miss.)

The trace ends at `XADD`. The other half of the story, the consumer writing the click to SQL, is not in it. To find that half, click **All resources** at the top of the resource list.

![The Traces page for all resources, filled with XAUTOCLAIM and XREADGROUP traces from admin-api](images/m07-traces-consumer-polling.png)

The list is now dominated by two names, `admin-api: XAUTOCLAIM` and `admin-api: XREADGROUP`, two new rows every second. That is the consumer's polling loop from 7.5, made visible: each Redis command it sends becomes a trace of its own, with a single span.

Type `XACK` in the **Filter** box above the trace list (top right, next to the **Type** list, not the box above the resource list on the left). The list shrinks to one trace per batch that the consumer saved. Then try `INSERT` and `UPDATE`: the SQL statements of the batches are there too, each as a separate one-span trace.

So the work for one batch is spread over several unrelated traces (`XREADGROUP`, `SELECT [ShortLinks]`, `INSERT`, `UPDATE`, `XACK`, `XDEL`), and none of them is connected to the redirect that caused it. Two reasons:

- **Nothing carries the trace across the stream.** When one service calls another over HTTP, the caller adds a `traceparent` header with the trace id, and the receiver continues the same trace ([module 5](05-admin-api.md)). OpenTelemetry does that for you. A stream entry has only the four fields you put in it, and none of them is a trace id.
- **A background loop has no request.** In an API, the incoming HTTP request is the top span, and everything done while handling it becomes a child. The consumer's loop has no such top span, so every instrumented command starts a new trace.

To connect the two halves you would add a field with the trace context to each stream entry in `ClickRecorder`, and start an `Activity` per batch in `ClickConsumer` that *links* to the traces of the clicks in it (one batch has many origins, so it can't have a single parent). Shortly doesn't do this. What you take from here is how to read the picture: a queue is a place where traces stop, unless someone carries the context across by hand.

> **Tip:** From now on, when you look for a particular request on the **Traces** page, click its resource in the resource list or use the **Filter** box above the trace list. Otherwise the polling traces bury it.

## 7.13 Stop the consumer and watch clicks wait

The stream exists so that clicks survive while the consumer is away. Test it with the dashboard's resource commands from [module 6](06-redirect-api.md#612-stop-redis-from-the-dashboard).

**1. Stop the Admin API.** Go to the dashboard's start page with the full resource list (the house icon at the top left) and click the **Stop resource** button (the square) on the `admin-api` row.

![The resource list with admin-api stopped: state Finished, and a Start resource button](images/m07-admin-api-stopped.png)

✅ **Checkpoint:** after a few seconds `admin-api` shows **Finished** with a grey dot, and the link to its address is gone from the row. The other rows have not changed: `redirect-api`, `keycloak`, `sql`, `shortlydb`, `redis` and `web` are still **Running**, and `migrations` and `web-installer` are **Finished**, as they were before. The Admin API, and with it the consumer, is not running. (Don't send requests to the Admin API now: they get no answer until it is started again.)

**2. Click the link four times.** In the second terminal:

```powershell
1..4 | ForEach-Object { curl.exe -s -o NUL -w "%{http_code}`n" "$redirect/click-demo" }
```

✅ **Checkpoint:** four lines with `302`. Redirects don't need the Admin API.

**3. Look at the stream.** At the Redis prompt:

```text
XLEN shortly:clicks
XINFO GROUPS shortly:clicks
XPENDING shortly:clicks click-writers
```

✅ **Checkpoint:**

- `XLEN` answers `(integer) 4`: four clicks are waiting in the stream.
- `XINFO GROUPS` shows `"lag"` `(integer) 4` and `"pending"` `(integer) 0`.
- `XPENDING` starts with `(integer) 0`.

Four entries are in the stream, and none has been handed to a consumer, because there is no consumer to ask for them. That is lag, not pending. If you want to see what a waiting click looks like, run:

```text
XRANGE shortly:clicks - + COUNT 1
```

It prints the first entry: its id, then `linkId`, `at` (the time in Unix milliseconds), `ref` (empty, no `Referer` header) and `ua` (the user agent, `curl/…`).

**4. Start the Admin API again.** In the full resource list, click the **Start resource** button (the triangle) on the `admin-api` row and wait until it shows **Running**.

**5. Watch the stream drain.** At the Redis prompt:

```text
XLEN shortly:clicks
```

✅ **Checkpoint:** `(integer) 0`, a few seconds after the Admin API is running. On the **Console logs** page of `admin-api` the new process reports:

```text
info: Shortly.Admin.Api.Clicks.ClickConsumer[0]
      Click consumer DESKTOP-ABC123-23456 started
info: Shortly.Admin.Api.Clicks.ClickConsumer[0]
      Saved 4 click(s) for 1 link(s)
```

The four clicks went to SQL in **one batch**. Read the statistics again in the second terminal:

```powershell
Invoke-RestMethod "$admin/api/links/<id>/stats?days=7" | ConvertTo-Json -Depth 3
```

✅ **Checkpoint:** `"totalClicks": 9`. No click was lost while the consumer was away.

One more look at the group:

```text
XINFO GROUPS shortly:clicks
```

It now reports `"consumers"` `(integer) 2`. The restarted Admin API is a new process with a new process id, so it joined the group under a new name. The old consumer is still registered, with nothing pending. That is harmless. `XINFO CONSUMERS shortly:clicks click-writers` lists both.

## 7.14 Metrics

You have used three kinds of telemetry so far: console logs, structured logs and traces. A log entry or a trace describes *one* event. A **metric** is different: it is a number that is measured over and over, such as "how long requests take" or "how much memory the process uses", and stored as a series over time. Metrics can't tell you why one request was slow. They are cheap enough to keep for every request, so they answer questions like "how many requests per minute?" and "did it get slower after lunch?".

The words you meet on the Metrics page:

- **Instrument.** One thing being measured, with a name such as `http.server.request.duration`.
- **Meter.** A named group of instruments, usually one per library, such as `Microsoft.AspNetCore.Hosting`.
- **Tag** (also called attribute or dimension). A label on each measurement, such as `http.route` or `http.response.status_code`, so that you can filter and split the numbers.

First create something to look at. In the second terminal, click the link 20 times:

```powershell
1..20 | ForEach-Object { curl.exe -s -o NUL "$redirect/click-demo" }
```

In the dashboard, open **Metrics**. The page opens with **All resources** selected and shows the instruments of all your projects together. Click `redirect-api` in the resource list, so that you only see the Redirect API. The column next to the resource list now shows the meters that this application reports, with the number of instruments in each:

| Meter | What it measures |
|---|---|
| `Microsoft.AspNetCore.Hosting` | Incoming HTTP requests: how long they take, how many are active |
| `Microsoft.AspNetCore.Server.Kestrel` | The web server: connections, TLS handshakes |
| `Microsoft.AspNetCore.Routing`, `Microsoft.AspNetCore.MemoryPool` | Routing and buffer pooling inside ASP.NET Core |
| `System.Net.Http`, `System.Net.NameResolution` | Outgoing HTTP requests and DNS lookups |
| `System.Runtime` | The .NET runtime: memory, garbage collection, thread pool, exceptions |

Long meter names are cut off in that column. `Microsoft.AspNetCore.Hosting` is the first one in the list, with 2 instruments.

The main area shows one card per instrument. Click the card `http.server.request.duration` (under `Microsoft.AspNetCore.Hosting`).

![The Metrics page showing http.server.request.duration for redirect-api](images/m07-metrics-request-duration.png)

✅ **Checkpoint:** you see:

- **A graph with the lines P50, P90 and P99**, over the last 5 minutes (the **Duration** box at the top right changes the period). This instrument is a *histogram*: it records how long each request took, and the lines are percentiles. P50 is the median. P90 is the time that 90% of the requests stayed under. The graph is at 0 while no requests arrive, and every group of requests is a bump. Your 20 requests are the bump nearest the right edge. Bumps further to the left are clicks from the earlier sections that are less than five minutes old; the picture has five bumps, because requests were sent in five groups during those five minutes.
- **How to read the height.** The unit is seconds, and the y-axis ends at the highest value in the period. In the picture it ends at `0.01`, and most bumps reach `0.005`: those redirects took about 5 milliseconds. Where the three lines have the same value you see only one of them. In the two bumps at the right of the picture, the green P99 line rises above the blue P50 line: one request in those groups took longer than the others. The dots (**Exemplars** in the legend) are single requests that were measured.
- **Filters**, below the graph: one row per tag, with a button for each value that has occurred. So far every row has one value, because all requests to the Redirect API were of the same kind: `GET` in the `http.request.method` row, `{code}` (the route of `RedirectController`) in the `http.route` row, and `302` in the `http.response.status_code` row. You also find `404` there if you requested an unknown code since the last start. When a row has several values, you use these buttons to limit the graph to some of them, for example to the `404` answers only.
- **Options**, below the filters (scroll down; it is outside the picture), with a **Show count** switch.

> **Note:** If your y-axis runs to several seconds and the graph looks like a flat line with one tall peak, the peak is the first request the Redirect API handled after it started. That one request takes seconds instead of milliseconds, because .NET compiles the code the first time it runs and the first connections are opened. As long as it is inside the period, it stretches the y-axis so far that requests of a few milliseconds can't be told from 0. Choose **Last 1 minute** in the **Duration** box and run the `1..20 | ForEach-Object …` line again: the slow request is outside the period, the y-axis ends near `0.01`, and the 20 requests are a clear bump. The other way is to wait until the slow request is more than five minutes old.

Try this:

1. Turn on **Show count**. The graph changes to a single line, **Count**: the number of requests since the application started. Your 20 requests are a step upwards.
2. In the second terminal, run the `1..20 | ForEach-Object …` line again and watch the line step up by 20.

Go back to the list of instruments with the arrow button to the left of the instrument name, and look at two more: `http.server.active_requests` (requests being handled right now) and, under `System.Runtime`, `dotnet.process.memory.working_set` (the memory of the process).

**Where these numbers come from.** You wrote no metrics code. Open `Shortly.ServiceDefaults/Extensions.cs` and find this part of `ConfigureOpenTelemetry`:

```csharp
            .WithMetrics(metrics =>
            {
                metrics.AddAspNetCoreInstrumentation()
                    .AddHttpClientInstrumentation()
                    .AddRuntimeInstrumentation();
            })
```

Three groups are switched on: ASP.NET Core (incoming requests), `HttpClient` (outgoing requests) and the .NET runtime. Every project that calls `AddServiceDefaults()` reports them, and the same exporter that sends logs and traces to the dashboard sends the metrics ([module 5](05-admin-api.md)). Click `admin-api` in the resource list: it has the same meters.

**What is not there.** Look through the list for anything about Redis, the stream or clicks: there is nothing. The length of the stream and the group's lag are facts about *Redis*, and Redis is a container that sends no OpenTelemetry data to the dashboard, only its console output. That is why you used `redis-cli` to watch the stream. Your own code reports no numbers either, such as "clicks saved". If you wanted one, you would create a `Meter` and a counter in `ClickConsumer` and register the meter's name with `metrics.AddMeter(…)` in ServiceDefaults. The course doesn't do that, but it is worth knowing where it would go.

## 7.15 Optional: recover the clicks of a crashed consumer

This exercise shows the last part of the consumer group story: entries that were handed to a consumer that then died. You play the dead consumer yourself, with `redis-cli`. It takes about three minutes, one of them waiting.

**1.** Stop `admin-api` from the dashboard (the **Stop resource** button), and wait until it shows **Finished**.

**2.** Click the link once, in the second terminal:

```powershell
curl.exe -s -o NUL -w "%{http_code}`n" "$redirect/click-demo"
```

**3.** At the Redis prompt, read the entry as a consumer named `ghost`, and never acknowledge it:

```text
XREADGROUP GROUP click-writers ghost COUNT 10 STREAMS shortly:clicks >
```

Redis prints the entry and marks it as pending for `ghost`. The `>` at the end means "entries that no consumer of this group has received yet". It is what `StreamPosition.NewMessages` sends in `ClickConsumer`.

> **Note:** If you use the one-command form of `redis-cli` instead of the prompt, put the `>` in double quotes, or the shell in the container takes it for output redirection:
>
> ```powershell
> docker exec $redis sh -c 'REDISCLI_AUTH=$REDIS_PASSWORD redis-cli -p 6380 --no-raw XREADGROUP GROUP click-writers ghost COUNT 10 STREAMS shortly:clicks ">"'
> ```

**4.** Look at the pending entries:

```text
XPENDING shortly:clicks click-writers
```

✅ **Checkpoint:** one pending entry, owned by `ghost` (your entry id differs):

```text
1) (integer) 1
2) "1796557066406-0"
3) "1796557066406-0"
4) 1) 1) "ghost"
      2) "1"
```

This is the state a real crash leaves behind: the entry was handed out, the work was never done.

**5.** Start `admin-api` from the dashboard (the **Start resource** button). Run `XPENDING shortly:clicks click-writers` again right away: the entry is **still pending**. The new consumer asks for *new* entries, and this one isn't new. It can only be taken over once it has been pending for 60 seconds (`ClaimAfter` in `ClickConsumer`).

**6.** Wait until a minute has passed since step 3. Then check the **Console logs** page of `admin-api`.

✅ **Checkpoint:**

```text
warn: Shortly.Admin.Api.Clicks.ClickConsumer[0]
      Claimed 1 unacknowledged click(s)
info: Shortly.Admin.Api.Clicks.ClickConsumer[0]
      Saved 1 click(s) for 1 link(s)
```

`XPENDING shortly:clicks click-writers` now starts with `(integer) 0` again, and the link's `totalClicks` has gone up by one.

**7.** Remove the `ghost` consumer from the group, at the Redis prompt:

```text
XGROUP DELCONSUMER shortly:clicks click-writers ghost
```

It answers `(integer) 0`: the number of pending entries the removed consumer still had.

---

When you are done, stop the app with `Ctrl+C` in the terminal where `aspire run` is running, and leave the Redis prompt with `exit`.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `dotnet build` fails with `MSB3027` or `MSB3021` (file is locked) | The app is still running. | Stop `aspire run` with `Ctrl+C`, then build again. |
| Build error `CS0246: The type or namespace name 'ClickRecorder' could not be found` | `ClickRecorder.cs` is in the wrong folder or has another namespace. | It belongs in `Shortly.Redirect.Api/Redirects`, with `namespace Shortly.Redirect.Api.Redirects;`. |
| Build error `CS0246` for `ClickConsumer` in the Admin API's `Program.cs` | The `using Shortly.Admin.Api.Clicks;` line is missing. | Add it as the first line (7.7). |
| `totalClicks` stays `0` | The consumer isn't running, or it fails. | **Console logs** → `admin-api`: look for `Click consumer … started` and for errors. At the Redis prompt, `XINFO GROUPS shortly:clicks`: a growing `lag` means nobody reads the stream (is `AddHostedService<ClickConsumer>()` in `Program.cs`?); a growing `pending` means batches fail. |
| `XINFO GROUPS` answers `ERR no such key` | The stream doesn't exist yet: the Admin API hasn't started the consumer. | Wait for `Click consumer … started` in the console log of `admin-api`. |
| `XLEN` stays above 0 although `admin-api` is running | The Admin API has only just started, or saving fails. | Wait a few seconds. Otherwise look for `Saving clicks failed` in **Console logs** → `admin-api`. |
| `Saving clicks failed, retrying in 00:00:05` in the Admin API log, again and again | SQL Server is unreachable, or a batch can't be written. | Read the exception below the message. The entries stay pending and are retried after 60 seconds, so nothing is lost while the error lasts. |
| `NOGROUP No such key 'shortly:clicks' or consumer group` in the Admin API log | The stream was deleted, for example by `FLUSHALL` or by removing the Redis volume. | Nothing: the consumer creates the group again by itself. |
| The Redirect API logs `Redis unavailable, click on link … not recorded` | Redis is down. Redirects still work from SQL (module 6), but those clicks are lost. | Start `redis` from the dashboard. |
| The clicks of one day show up on the day before | Days are UTC days. | This is by design; see 7.6. |
| `Invoke-RestMethod … click-demo` answers `Alias already taken` | You created the link before. | Find its id with `Invoke-RestMethod "$admin/api/links" \| Format-Table id, code, clickCount`. |
| A request to the Admin API hangs | `admin-api` is stopped (7.13 or 7.15). | Start it from the dashboard. |
| The Redis prompt closed, or `docker exec` says the container is not running | Redis was stopped or restarted. | Make sure `redis` is **Running** in the dashboard and open the prompt again. |
| `docker exec` prints `invalid container name or ID: value is empty` | `$redis` isn't set in this terminal. | Run the `$redis = …` line from 7.9 again. |

## Recap

You built click analytics as a small pipeline:

- `ClickStream` in `Shortly.Data` is the contract both sides share: the stream key, the group name and the field names.
- The Redirect API appends one entry per click with a fire-and-forget `XADD`. A redirect for a cached link costs two Redis commands and no SQL.
- `ClickConsumer` in the Admin API reads the stream as a member of the consumer group `click-writers`, writes up to 100 clicks per transaction, and acknowledges and deletes the entries only after the commit.
- `GET /api/links/{id}/stats` returns totals, clicks per day and top referrers.

And you saw it work from the outside:

- `XLEN`, `XINFO GROUPS` and `XPENDING` showed the stream's length, the group's lag and its pending entries.
- Stopping `admin-api` in the dashboard made clicks pile up in the stream. Starting it drained them in one batch, with none lost.
- The trace of a redirect ends at `XADD`. The consumer's work appears as separate traces, because nothing carries the trace context across the stream.
- The **Metrics** page showed request durations and counts that ServiceDefaults collects for every project, and you know why the stream's length is not among them.

## Check your understanding

1. Why doesn't the Redirect API insert the click into SQL Server itself? Name what it gains and what it gives up.

   <details><summary>Answer</summary>

   A redirect would then wait for a database write, depend on SQL Server being available, and compete with all other clicks for the database. Appending to a Redis Stream takes about a millisecond and isn't even waited for. In return, statistics are about a second behind, a click can be lost if Redis fails at the moment of the `XADD` (or is down), and in a rare crash window a batch can be counted twice.

   </details>

2. `XINFO GROUPS shortly:clicks` shows `lag` 40 and `pending` 0. An hour later, on another day, it shows `lag` 0 and `pending` 40. What is wrong in each case?

   <details><summary>Answer</summary>

   Lag 40, pending 0: forty clicks are in the stream and none has been handed to a consumer. No consumer is reading, for example because the Admin API is stopped. Lag 0, pending 40: the entries were handed to a consumer but never acknowledged. A consumer receives work and fails to finish it, for example because the SQL write fails, or it crashed after reading.

   </details>

3. `ClickConsumer` calls `XACK` only after the SQL transaction is committed. What would go wrong if it acknowledged first and saved afterwards?

   <details><summary>Answer</summary>

   If the process died, or the SQL write failed, after the acknowledgement, Redis would consider the entries done. They would no longer be pending, nobody would claim them, and the clicks would be lost. Acknowledging after the commit means a failure leaves the entries pending, so they are retried. The cost is that a crash between commit and acknowledgement writes the batch twice (at-least-once delivery).

   </details>

4. You restarted the Admin API and `XINFO GROUPS` now says `consumers` 2, although only one Admin API is running. Why, and is it a problem?

   <details><summary>Answer</summary>

   The consumer's name is the machine name plus the process id. The restarted process has a new id, so it joined the group as a new consumer, and the old one is still registered. It is not a problem: the old consumer has nothing pending, and anything it had left pending would be claimed by the new one after 60 seconds.

   </details>

5. In the dashboard, the trace of a redirect shows `GET {code}`, `DATA redis GET` and `DATA redis XADD`. Why isn't the `INSERT` into `ClickEvents` part of that trace?

   <details><summary>Answer</summary>

   The insert happens later, in another process, and nothing connects it to the redirect's trace. A trace continues across services only when the trace context travels along, as it does in the `traceparent` header of an HTTP call. The stream entry contains only the click's four fields. The consumer also has no incoming request to hang its work under, so each of its Redis and SQL commands becomes a small trace of its own.

   </details>

## Commit

Make sure the app is stopped, then in the `Shortly` folder:

```powershell
git add Shortly.Data Shortly.Redirect.Api Shortly.Admin.Api
git status
git commit -m "Click analytics: Redis Stream from redirects, consumer group writer, stats endpoint"
```

`git status` should list nine files: four new ones in `Shortly.Admin.Api` and `Shortly.Data` (`ClickConsumer.cs`, `LinkStatsContracts.cs`, `LinkStatsController.cs`, `ClickStream.cs`), the new `ClickRecorder.cs`, and the changed `Program.cs` of both APIs, `RedirectController.cs` and `Shortly.Admin.Api.http`.

---

Next: [Module 8: OAuth 2.0, OpenID Connect and Keycloak](08-oauth-oidc-and-keycloak.md)
