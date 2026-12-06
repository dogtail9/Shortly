# Module 5: Admin API

> **Time:** about 60 minutes (plus 15 for the optional exercise) · **You need:** Module 4 finished

## What you'll learn

- How a service gets a Redis connection from Aspire: the client integration, and how the name in `AddRedisClient("redis")` leads back to `AddRedis("redis")` in the AppHost
- What OpenTelemetry is, what logs, traces, spans and metrics are, and why your services already produce them
- How to use the dashboard as your daily development tool: find a service's URL, read **structured logs**, jump from a log entry to its **trace**, and see where the time of a request went
- How to look inside the Redis container with `docker exec` and `redis-cli` to confirm what your code did
- How the Admin API creates short codes safely: random base62 codes, a unique index as the judge, and a retry on collision

## Where you are

The solution has a data layer, and the migration service creates the database and exits. `Shortly.Admin.Api` is still the empty shell from module 1: it starts and answers `/health`, but it has no endpoints of its own.

Confirm it. In the `Shortly` folder, run:

```powershell
git status --short
git ls-files Shortly.Admin.Api
```

The first command prints nothing (everything is committed). The second prints exactly these six files:

```text
Shortly.Admin.Api/Program.cs
Shortly.Admin.Api/Properties/launchSettings.json
Shortly.Admin.Api/Shortly.Admin.Api.csproj
Shortly.Admin.Api/Shortly.Admin.Api.http
Shortly.Admin.Api/appsettings.Development.json
Shortly.Admin.Api/appsettings.json
```

If `aspire run` is still running from module 4, stop it now with `Ctrl+C`. You start it again in 5.12.

## Concepts

### What the Admin API does

The Admin API manages links. It is the only part of Shortly that writes links to the database.

| Endpoint | What it does |
|---|---|
| `GET /api/links?skip=0&take=50` | Lists the current user's links, newest first |
| `GET /api/links/{id}` | Gets one link |
| `POST /api/links` | Creates a link with a **random code** or a **custom alias** |
| `PUT /api/links/{id}` | Changes the target URL |
| `DELETE /api/links/{id}` | Deletes the link and its click history |

The rules:

- **Generated codes** are 7 random characters from the 62 characters `0-9`, `A-Z`, `a-z` ("base62"). If a new code already exists, the API tries again with another one, up to 5 times.
- **Custom aliases** are 3 to 32 characters: letters, digits, `-` and `_`. Reserved words such as `api`, `admin` and `health` are refused. An alias that is already taken returns `409 Conflict`.
- **Target URLs** must be absolute `http://` or `https://` URLs.
- **Ownership:** every query is filtered by the current user. There is no sign-in yet, so in this module the current user is a fixed development user called `dev-user`. Module 9 replaces it with the user from the access token.
- **Cache invalidation:** after every create, update and delete, the API removes the link's entry from Redis.

### Why the Admin API talks to Redis

In module 6 the Redirect API will keep links in Redis so that a redirect doesn't need a SQL query. A copy that is kept somewhere to save work is called a **cache**. Every cache has the same weak spot: when the original changes, the copy is wrong until someone removes or replaces it. Removing it is called **cache invalidation**.

The Admin API is where links change, so the Admin API does the invalidation. It doesn't write the new value into Redis. It only deletes the key, and the Redirect API fetches the fresh value from SQL the next time someone asks for that code.

```text
 Admin API (this module)                       Redirect API (module 6)

 PUT /api/links/2                              GET /ng-docs
   1. UPDATE the row in SQL Server               1. look for shortly:link:ng-docs in Redis
   2. delete shortly:link:ng-docs in Redis          found     → redirect, no SQL query
                                                    not found → read the row from SQL Server,
                                                                store it in Redis, redirect

        ┌──────────────────────┐            ┌───────────────────────────────┐
        │ SQL Server           │            │ Redis                         │
        │ ShortLinks table     │            │ shortly:link:ng-docs          │
        │ (the original)       │            │ (a copy that may be missing)  │
        └──────────────────────┘            └───────────────────────────────┘
```

You build the left half now. Nothing writes to Redis until module 6, so in this module you put a fake entry into Redis by hand and watch the Admin API remove it.

### The Redis client integration

[Module 4](04-migration-service.md) introduced client integrations with `AddSqlServerDbContext`. The Redis one works the same way. You add the package `Aspire.StackExchange.Redis` to the service and call one method:

```csharp
builder.AddRedisClient("redis");
```

**StackExchange.Redis** is the standard Redis library for .NET. Its central type is `IConnectionMultiplexer`: one long-lived, thread-safe connection that the whole application shares. `AddRedisClient` gives you four things that you would otherwise write yourself:

1. **A connection by name.** It registers `IConnectionMultiplexer` as a singleton in dependency injection, and takes the connection string from configuration under `ConnectionStrings:redis`. No host, port or password appears in your code or in `appsettings.json`.
2. **A health check.** It adds a check to the service's health checks that verifies Redis answers. The `/health` endpoint from ServiceDefaults now covers Redis too.
3. **Telemetry.** Every Redis command becomes a span in a trace, and the connection logs go to the dashboard. More about that below.
4. **Settings in one place.** If you ever need to switch a part off, the configuration section `Aspire:StackExchange:Redis` has settings such as `DisableHealthChecks` and `DisableTracing`.

The connection is opened the first time something asks for `IConnectionMultiplexer`, not at startup.

### How the name finds the container

The string `"redis"` is the whole contract between the service and the AppHost. Follow it once from end to end:

```text
 Shortly.AppHost/AppHost.cs  (module 2)             Shortly.Admin.Api/Program.cs  (this module)

 var redis = builder.AddRedis("redis");             builder.AddRedisClient("redis");
                               ▲                                            │
                               └───────────── the same name ────────────────┤
 builder.AddDotnetProject("admin-api", ...)                                 │
     .WithReference(redis)                                                  │
           │                                                                │
           │  when it starts admin-api, the AppHost sets                    │
           ▼  an environment variable on the process                        │
 ConnectionStrings__redis = localhost:<port>,password=...,ssl=True          │
           │                                                                │
           │  .NET configuration reads environment variables                │
           ▼  and treats "__" as ":"                                        ▼
 ConnectionStrings:redis  ◄──────────────── looked up by AddRedisClient("redis")
```

- `AddRedis("redis")` names the resource.
- `WithReference(redis)` makes the AppHost inject `ConnectionStrings__redis` into `admin-api`. The value contains the port Docker published for the container and the password Aspire generated.
- `AddRedisClient("redis")` reads `ConnectionStrings:redis`.

If the two names differ, nothing fails at build time. The service starts, and the first request that needs Redis throws an exception that says which configuration key is missing (see Troubleshooting). The same goes for `sql.AddDatabase("shortlydb")` and `AddSqlServerDbContext<ShortlyDbContext>("shortlydb")`.

### OpenTelemetry in five minutes

When a request is slow or fails in a system with several services, a database and a cache, you need to know what happened inside. The data that tells you is called **telemetry**. **OpenTelemetry** (often shortened to OTel) is the open standard for it: how to produce telemetry in code, and how to send it over the network. Because it is a standard, the libraries you use (ASP.NET Core, the SQL client, the Redis client) can produce telemetry without knowing who receives it, and the Aspire dashboard can show it without knowing who produced it.

OpenTelemetry defines three kinds of data:

- **Logs.** Events with a timestamp, a level and a message. You already write them with `ILogger`. A **structured log** keeps the values of the message as separate named fields. `logger.LogInformation("Cache invalidated for {Code}", code)` produces the text `Cache invalidated for ng-docs` *and* a field `Code = ng-docs` that you can filter on.
- **Traces.** A **trace** is the record of one operation from start to finish, across everything it touched. It consists of **spans**. A span is one timed step: it has a name, a start time, a duration, a parent span and a set of attributes. An incoming HTTP request is a span. A SQL command sent while handling that request is a child span. All spans of one trace share a **trace ID**.
- **Metrics.** Numbers measured over time, such as requests per second. Module 7 uses them.

One request to create a link gives one trace with three spans:

```text
 trace 50196e0...
 │
 ├─ POST api/links             admin-api      ██████████████████████████████  380 ms   the HTTP request
 │   ├─ INSERT                 → shortlydb                          █          10 ms   the SQL command
 │   └─ UNLINK                 → redis                                █         5 ms   the Redis command
```

Reading it takes seconds: the request took 380 ms, the database 10 ms of that, Redis 5 ms.

Logs and traces are connected. A log entry that is written while a span is active carries that span's trace ID. That is why the dashboard can take you from a log line straight to the trace of the request that wrote it.

**Who switched all this on?** You did, in module 1, without writing telemetry code:

- `builder.AddServiceDefaults()` calls `ConfigureOpenTelemetry()` in `Shortly.ServiceDefaults/Extensions.cs`. That sends `ILogger` output to OpenTelemetry, and creates a span for every incoming HTTP request and every outgoing `HttpClient` call.
- The client integrations add the rest: `AddSqlServerDbContext` adds spans for SQL commands, `AddRedisClient` adds spans for Redis commands.
- The AppHost gives every project the environment variable `OTEL_EXPORTER_OTLP_ENDPOINT`, which points at the dashboard. ServiceDefaults sends the telemetry there. **OTLP** is the OpenTelemetry network protocol.

> **Note:** Console logs and structured logs are the same log events, delivered two ways. The **Console logs** tab from module 2 shows the text a process wrote to its console. The **Structured logs** tab shows what arrived over OTLP, with every field kept apart. Containers such as SQL Server and Redis only have console logs. Your .NET services have both.

## 5.1 Add the client integrations

The Admin API needs SQL Server and Redis. Add both client integrations to the project. Run in the `Shortly` folder:

```powershell
dotnet add Shortly.Admin.Api package Aspire.Microsoft.EntityFrameworkCore.SqlServer --version 17.0.1
dotnet add Shortly.Admin.Api package Aspire.StackExchange.Redis --version 17.0.1
```

- `Aspire.Microsoft.EntityFrameworkCore.SqlServer` provides `AddSqlServerDbContext`, as in module 4. Every service that opens a database connection needs it. The reference to `Shortly.Data` gives the service the `DbContext` class, and this package connects it.
- `Aspire.StackExchange.Redis` provides `AddRedisClient` and brings the StackExchange.Redis library with it.

> **✅ Checkpoint:** `Shortly.Admin.Api/Shortly.Admin.Api.csproj` contains these two lines:
>
> ```xml
> <PackageReference Include="Aspire.Microsoft.EntityFrameworkCore.SqlServer" Version="17.0.1" />
> <PackageReference Include="Aspire.StackExchange.Redis" Version="17.0.1" />
> ```

## 5.2 Share the cache key with the Redirect API

The Admin API deletes cache entries, and the Redirect API (module 6) writes them. Both must build the Redis key in exactly the same way, or the Admin API deletes keys that nobody uses. Put the key format in the project both APIs already reference, `Shortly.Data`.

Create `Shortly.Data/Caching/LinkCacheKeys.cs` (the `Caching` folder is new):

```csharp
namespace Shortly.Data.Caching;

/// <summary>
/// Redis keys shared by the Admin API (invalidation) and the Redirect API (cache-aside, module 6).
/// </summary>
public static class LinkCacheKeys
{
    public static string ForCode(string code) => $"shortly:link:{code}";
}
```

A Redis server has one flat set of keys for everybody who uses it. The convention is to build names from parts separated by colons, starting with the application: `shortly:link:ng-docs`. That keeps Shortly's link entries apart from anything else in the same Redis, and you can recognize them when you look inside the container in 5.17.

> **✅ Checkpoint:** The file exists. You build everything together in 5.11.

## 5.3 Options and contracts

Everything about links goes into a new folder, `Shortly.Admin.Api/Links`.

Create `Shortly.Admin.Api/Links/ShortLinkOptions.cs`:

```csharp
namespace Shortly.Admin.Api.Links;

/// <summary>Bound from the "Links" configuration section.</summary>
public sealed class ShortLinkOptions
{
    public const string SectionName = "Links";

    /// <summary>Length of generated codes. 62^7 is about 3.5 trillion combinations.</summary>
    public int CodeLength { get; set; } = 7;

    /// <summary>How many generated codes to try before giving up on a unique-index collision.</summary>
    public int MaxCodeAttempts { get; set; } = 5;
}
```

> **Note:** Don't shorten the name to `LinkOptions`. ASP.NET Core already has `Microsoft.AspNetCore.Routing.LinkOptions`, and the controller would fail to compile with `CS0104: 'LinkOptions' is an ambiguous reference`.

Create `Shortly.Admin.Api/Links/LinkContracts.cs`:

```csharp
using System.ComponentModel.DataAnnotations;
using System.Linq.Expressions;
using Shortly.Data.Entities;

namespace Shortly.Admin.Api.Links;

public sealed record CreateLinkRequest(
    [Required, MaxLength(ShortLink.TargetUrlMaxLength)] string TargetUrl,
    string? Alias);

public sealed record UpdateLinkRequest(
    [Required, MaxLength(ShortLink.TargetUrlMaxLength)] string TargetUrl);

public sealed record LinkResponse(
    int Id,
    string Code,
    string TargetUrl,
    bool IsCustomAlias,
    DateTimeOffset CreatedAt,
    long ClickCount)
{
    /// <summary>Used in EF queries, so only the needed columns are read.</summary>
    public static readonly Expression<Func<ShortLink, LinkResponse>> Projection = l =>
        new LinkResponse(l.Id, l.Code, l.TargetUrl, l.IsCustomAlias, l.CreatedAt, l.ClickCount);

    public static LinkResponse From(ShortLink l) =>
        new(l.Id, l.Code, l.TargetUrl, l.IsCustomAlias, l.CreatedAt, l.ClickCount);
}
```

The API never returns the entity itself, so `OwnerId` and the `Clicks` collection never reach the client. `[ApiController]` checks `[Required]` and `[MaxLength]` automatically and answers `400` before your action method runs.

> **✅ Checkpoint:** `Shortly.Admin.Api/Links` contains `ShortLinkOptions.cs` and `LinkContracts.cs`.

## 5.4 Validation rules

Two rules need more than an attribute: what an alias may look like, and what a target URL may be.

Create `Shortly.Admin.Api/Links/LinkRules.cs`:

```csharp
using System.Collections.Frozen;
using System.Text.RegularExpressions;
using Shortly.Data.Entities;

namespace Shortly.Admin.Api.Links;

public static partial class LinkRules
{
    public const int AliasMinLength = 3;
    public const int AliasMaxLength = ShortLink.CodeMaxLength;

    /// <summary>
    /// Aliases that would clash with routes on the short domain or look official.
    /// Compared case-insensitively, so "API" and "Admin" are blocked too.
    /// </summary>
    public static readonly FrozenSet<string> ReservedAliases = new[]
    {
        "api", "admin", "health", "alive", "openapi", "swagger",
        "login", "logout", "signin", "signout", "account",
        "static", "assets", "www",
    }.ToFrozenSet(StringComparer.OrdinalIgnoreCase);

    [GeneratedRegex("^[A-Za-z0-9_-]+$")]
    private static partial Regex AliasCharacters();

    /// <summary>Returns an error message, or null if the alias is acceptable.</summary>
    public static string? ValidateAlias(string alias)
    {
        if (alias.Length is < AliasMinLength or > AliasMaxLength)
        {
            return $"Alias must be {AliasMinLength}-{AliasMaxLength} characters long.";
        }

        if (!AliasCharacters().IsMatch(alias))
        {
            return "Alias may only contain letters A-Z and a-z, digits, '-' and '_'.";
        }

        if (ReservedAliases.Contains(alias))
        {
            return $"'{alias}' is a reserved word.";
        }

        return null;
    }

    /// <summary>Returns an error message, or null if the URL is an absolute http(s) URL.</summary>
    public static string? ValidateTargetUrl(string targetUrl)
    {
        if (!Uri.TryCreate(targetUrl, UriKind.Absolute, out var uri) ||
            (uri.Scheme != Uri.UriSchemeHttp && uri.Scheme != Uri.UriSchemeHttps) ||
            string.IsNullOrEmpty(uri.Host))
        {
            return "Target URL must be an absolute http:// or https:// URL.";
        }

        return null;
    }
}
```

- **Why a reserved list.** Short links live at the root of the redirect address (`/{code}`, module 6). That address also serves `/health`, `/alive` and `/openapi`. Words like `admin` and `login` are not routes, but on a short domain they look official and invite phishing.
- **Reserved words ignore case, codes don't.** `Admin` is refused although only `admin` is in the list. But `ng-docs` and `NG-docs` are two different links, because the `Code` column has the binary collation you chose in [module 3](03-data-layer.md).
- **Only http(s) targets.** This refuses `javascript:`, `data:` and `file:` URLs. A redirect service must never send a browser to one of those.

> **✅ Checkpoint:** `Shortly.Admin.Api/Links/LinkRules.cs` exists.

## 5.5 The code generator

Create `Shortly.Admin.Api/Links/ShortCodeGenerator.cs`:

```csharp
using System.Security.Cryptography;
using Microsoft.Extensions.Options;

namespace Shortly.Admin.Api.Links;

/// <summary>Random base62 codes from a cryptographic RNG (not guessable in sequence).</summary>
public sealed class ShortCodeGenerator(IOptions<ShortLinkOptions> options)
{
    private const string Base62 = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz";

    public string Next() => RandomNumberGenerator.GetString(Base62, options.Value.CodeLength);
}
```

`RandomNumberGenerator.GetString` picks every character with equal probability from the alphabet you give it.

> **Why:** Codes are random, not a counter. With codes like `1`, `2`, `3` (or anything derived from a counter), anyone could walk through all links of all users by counting. A random 7-character code is one of 3.5 trillion, so guessing finds nothing. The price is that two links can get the same code by chance. The generator doesn't check for that. The database does, and the controller in 5.8 handles it.

> **✅ Checkpoint:** `Shortly.Admin.Api/Links/ShortCodeGenerator.cs` exists.

## 5.6 Cache invalidation with the Redis client

This is the only class in the Admin API that talks to Redis.

Create `Shortly.Admin.Api/Links/LinkCache.cs`:

```csharp
using Shortly.Data.Caching;
using StackExchange.Redis;

namespace Shortly.Admin.Api.Links;

/// <summary>Removes a link's Redis entry so the Redirect API re-reads it from SQL.</summary>
public sealed class LinkCache(IConnectionMultiplexer redis, ILogger<LinkCache> logger)
{
    public async Task InvalidateAsync(string code)
    {
        try
        {
            var removed = await redis.GetDatabase().KeyDeleteAsync(LinkCacheKeys.ForCode(code));
            logger.LogInformation("Cache invalidated for {Code} (key existed: {Removed})", code, removed);
        }
        catch (RedisException ex)
        {
            // The SQL change is already committed. Don't fail the request;
            // the cache TTL in the Redirect API (module 6) limits how long stale data can live.
            logger.LogError(ex, "Could not invalidate cache for {Code}", code);
        }
    }
}
```

What matters here:

- **`IConnectionMultiplexer` comes from dependency injection.** The class knows nothing about hosts, ports or passwords. `AddRedisClient("redis")` in 5.9 registers the multiplexer, and Aspire supplies the connection string.
- **`GetDatabase()` is cheap.** It returns a lightweight handle on the shared connection. You call it whenever you need it and don't keep it.
- **`KeyDeleteAsync` returns whether the key existed.** The log message records it. Today the answer is always `False`, because nothing fills the cache yet. In 5.17 you make it `True`.
- **The log message is a template.** `{Code}` and `{Removed}` are not string interpolation. The logger keeps both values as named fields next to the text. In 5.15 you see them as separate rows in the dashboard.
- **A Redis failure doesn't fail the request.** The change is already saved in SQL when the cache is cleared. If Redis is down, the user's update has still happened, so the API logs an error and answers normally. The cached copy then lives until it expires. Module 6 gives every cache entry a **TTL** (time to live), an expiry time after which Redis deletes it by itself.

> **✅ Checkpoint:** `Shortly.Admin.Api/Links/LinkCache.cs` exists.

## 5.7 The temporary current user

Every link has an owner, and every query must be filtered by the caller's identity. The Admin API has no authentication yet. So that you don't have to rewrite the controller later, give it an abstraction now.

Create `Shortly.Admin.Api/Links/CurrentUser.cs`:

```csharp
namespace Shortly.Admin.Api.Links;

/// <summary>The user the request is made for. Links are always scoped to this id.</summary>
public interface ICurrentUser
{
    string Id { get; }
}

/// <summary>
/// Placeholder until the API has authentication: every request is the same development user.
/// Module 9 replaces this class with one that takes the user from the access token.
/// </summary>
public sealed class DevelopmentCurrentUser : ICurrentUser
{
    public string Id => "dev-user";
}
```

> **Note:** This is a deliberate gap, not the final design. Until module 9, anyone who can reach the Admin API can read and change all links of `dev-user`, which is everybody's links. In [module 9](09-secure-the-admin-api.md) the API validates an access token from Keycloak, and a new implementation of `ICurrentUser` returns the user ID from that token. The controller depends only on the interface, so it doesn't change.

> **✅ Checkpoint:** `Shortly.Admin.Api/Links` now contains six files: `CurrentUser.cs`, `LinkCache.cs`, `LinkContracts.cs`, `LinkRules.cs`, `ShortCodeGenerator.cs` and `ShortLinkOptions.cs`.

## 5.8 The controller

Create `Shortly.Admin.Api/Controllers/LinksController.cs` (create the `Controllers` folder if it doesn't exist):

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Data.SqlClient;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Options;
using Shortly.Admin.Api.Links;
using Shortly.Data;
using Shortly.Data.Entities;

namespace Shortly.Admin.Api.Controllers;

[ApiController]
[Route("api/links")]
public sealed class LinksController(
    ShortlyDbContext db,
    ShortCodeGenerator codeGenerator,
    LinkCache cache,
    ICurrentUser currentUser,
    IOptions<ShortLinkOptions> options,
    ILogger<LinksController> logger) : ControllerBase
{
    /// <summary>Lists the current user's links, newest first.</summary>
    [HttpGet]
    public async Task<IReadOnlyList<LinkResponse>> List(
        [FromQuery] int skip = 0,
        [FromQuery] int take = 50,
        CancellationToken cancellationToken = default)
    {
        return await db.ShortLinks
            .AsNoTracking()
            .Where(l => l.OwnerId == currentUser.Id)
            .OrderByDescending(l => l.CreatedAt)
            .ThenByDescending(l => l.Id)
            .Skip(Math.Max(0, skip))
            .Take(Math.Clamp(take, 1, 200))
            .Select(LinkResponse.Projection)
            .ToListAsync(cancellationToken);
    }

    [HttpGet("{id:int}")]
    public async Task<ActionResult<LinkResponse>> Get(int id, CancellationToken cancellationToken)
    {
        var link = await db.ShortLinks
            .AsNoTracking()
            .Where(l => l.Id == id && l.OwnerId == currentUser.Id)
            .Select(LinkResponse.Projection)
            .SingleOrDefaultAsync(cancellationToken);

        return link is null ? NotFound() : link;
    }

    [HttpPost]
    public async Task<ActionResult<LinkResponse>> Create(CreateLinkRequest request, CancellationToken cancellationToken)
    {
        if (LinkRules.ValidateTargetUrl(request.TargetUrl) is { } urlError)
        {
            ModelState.AddModelError(nameof(request.TargetUrl), urlError);
        }

        var alias = string.IsNullOrWhiteSpace(request.Alias) ? null : request.Alias.Trim();
        if (alias is not null && LinkRules.ValidateAlias(alias) is { } aliasError)
        {
            ModelState.AddModelError(nameof(request.Alias), aliasError);
        }

        if (!ModelState.IsValid)
        {
            return ValidationProblem(ModelState);
        }

        var link = new ShortLink
        {
            Code = alias ?? codeGenerator.Next(),
            TargetUrl = request.TargetUrl,
            IsCustomAlias = alias is not null,
            OwnerId = currentUser.Id,
            CreatedAt = DateTimeOffset.UtcNow,
        };
        db.ShortLinks.Add(link);

        var maxAttempts = alias is null ? options.Value.MaxCodeAttempts : 1;
        for (var attempt = 1; ; attempt++)
        {
            try
            {
                await db.SaveChangesAsync(cancellationToken);
                break;
            }
            catch (DbUpdateException ex) when (IsUniqueViolation(ex))
            {
                if (alias is not null)
                {
                    return Problem(
                        statusCode: StatusCodes.Status409Conflict,
                        title: "Alias already taken",
                        detail: $"The alias '{alias}' is already in use.");
                }

                if (attempt >= maxAttempts)
                {
                    logger.LogError("No unique code after {Attempts} attempts", attempt);
                    return Problem(
                        statusCode: StatusCodes.Status503ServiceUnavailable,
                        title: "Could not generate a unique code",
                        detail: "Please try again.");
                }

                logger.LogWarning("Code {Code} already exists (attempt {Attempt}/{Max}), retrying", link.Code, attempt, maxAttempts);
                link.Code = codeGenerator.Next();
            }
        }

        // Also clears a cached "not found" for this code (module 6).
        await cache.InvalidateAsync(link.Code);

        return CreatedAtAction(nameof(Get), new { id = link.Id }, LinkResponse.From(link));
    }

    /// <summary>Changes the target URL. The code itself never changes.</summary>
    [HttpPut("{id:int}")]
    public async Task<ActionResult<LinkResponse>> Update(int id, UpdateLinkRequest request, CancellationToken cancellationToken)
    {
        if (LinkRules.ValidateTargetUrl(request.TargetUrl) is { } urlError)
        {
            ModelState.AddModelError(nameof(request.TargetUrl), urlError);
            return ValidationProblem(ModelState);
        }

        var link = await db.ShortLinks
            .SingleOrDefaultAsync(l => l.Id == id && l.OwnerId == currentUser.Id, cancellationToken);
        if (link is null)
        {
            return NotFound();
        }

        link.TargetUrl = request.TargetUrl;
        await db.SaveChangesAsync(cancellationToken);
        await cache.InvalidateAsync(link.Code);

        return LinkResponse.From(link);
    }

    [HttpDelete("{id:int}")]
    public async Task<IActionResult> Delete(int id, CancellationToken cancellationToken)
    {
        var link = await db.ShortLinks
            .SingleOrDefaultAsync(l => l.Id == id && l.OwnerId == currentUser.Id, cancellationToken);
        if (link is null)
        {
            return NotFound();
        }

        db.ShortLinks.Remove(link);
        await db.SaveChangesAsync(cancellationToken);
        await cache.InvalidateAsync(link.Code);

        return NoContent();
    }

    /// <summary>2601: duplicate key in unique index. 2627: unique constraint violation.</summary>
    private static bool IsUniqueViolation(DbUpdateException ex) =>
        ex.InnerException is SqlException { Number: 2601 or 2627 };
}
```

The design decisions:

| Part | Why |
|---|---|
| Insert first, retry on collision | The unique index on `Code` from module 3 is the only reliable judge of uniqueness. "Check if the code exists, then insert" has a gap between the two steps where another request can take the code. So the controller just inserts. A collision comes back as SQL Server error **2601**, and the loop puts a new code on the *same* tracked entity and saves again. |
| Alias collision gives `409`, no retry | The user chose that code. Only the user can choose another one. |
| `503` after `MaxCodeAttempts` | With 7 characters one collision is already very unlikely. Five in a row means something is wrong, for example a far too small `CodeLength`. The client may try again. |
| Invalidate **after** `SaveChangesAsync` | The new state is in SQL before the cache entry disappears. If the order were reversed, a redirect arriving in between could put the old value back into the cache. |
| Invalidate on **create** too | Module 6 also caches "this code doesn't exist". Creating the link must clear that. |
| `l.OwnerId == currentUser.Id` in every query | A link of another user answers `404`, not `403`. The API doesn't reveal which IDs exist. |
| `AsNoTracking()` and `Projection` for reads | Read-only queries without change tracking, selecting only the columns the response needs. |
| `PUT` changes only `TargetUrl` | The code is the public identity of a link. To get another code, delete the link and create a new one. |
| `ClickCount` | Read-only here. Module 7 updates it. |

Note the three log calls: `LogWarning` for a retry, `LogError` when the attempts run out, and the `LogInformation` in `LinkCache`. All of them use message templates with named placeholders. You find them again in the dashboard in 5.15 and 5.18.

> **✅ Checkpoint:** `Shortly.Admin.Api/Controllers/LinksController.cs` exists.

## 5.9 Register everything in `Program.cs`

Replace the whole content of `Shortly.Admin.Api/Program.cs` with:

```csharp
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

Compared with the file you had, there are two new `using` lines and three new blocks between `builder.AddServiceDefaults();` and `builder.Services.AddControllers();`. Everything from `var app = builder.Build();` down is unchanged.

The two lines that matter for this course:

```csharp
builder.AddSqlServerDbContext<ShortlyDbContext>("shortlydb");
builder.AddRedisClient("redis");
```

- Both are called on `builder`, not on `builder.Services`. A client integration needs more than the service collection: it reads configuration, and it adds health checks and telemetry.
- `"shortlydb"` and `"redis"` are the resource names from `Shortly.AppHost/AppHost.cs`. Open that file and look at the `admin-api` block. It has had `.WithReference(db)`, `.WithReference(redis)` and `.WaitFor(redis)` since module 2. The AppHost has been handing both connection strings to `admin-api` all along. Only now does the service use them. You don't change the AppHost in this module.
- There is no connection string anywhere in `Shortly.Admin.Api`. Check `appsettings.json`: it has none, and it should stay that way.

The rest is plain ASP.NET Core:

- `Configure<ShortLinkOptions>` binds the `Links` configuration section. The section doesn't exist in `appsettings.json`, so the defaults in the class apply (7 characters, 5 attempts). The optional exercise in 5.18 overrides one of them from the AppHost.
- `ShortCodeGenerator` and `LinkCache` are singletons: they hold no per-request state, and the Redis multiplexer they use is a singleton too. `ICurrentUser` is scoped, because from module 9 on it depends on the current request.
- `AddProblemDetails()` makes every error answer, also `404` and unhandled exceptions, a JSON document of type `application/problem+json`.

> **✅ Checkpoint:** `Program.cs` contains the lines `builder.AddSqlServerDbContext<ShortlyDbContext>("shortlydb");` and `builder.AddRedisClient("redis");`, in that order, between `builder.AddServiceDefaults();` and the line that starts with `builder.Services.Configure<ShortLinkOptions>`.

## 5.10 Requests for the `.http` file

An `.http` file is a list of HTTP requests that your editor can send. You use it in this module instead of a frontend.

Open `Shortly.Admin.Api/Shortly.Admin.Api.http`. **Keep the first line** exactly as it is. It looks like this, with your own port number:

```http
@Shortly.Admin.Api_HostAddress = http://localhost:5053
```

Delete everything below the first line. Leave one empty line after it, and put this there:

```http
### List my links
GET {{Shortly.Admin.Api_HostAddress}}/api/links
Accept: application/json

### Create a link with a generated code
POST {{Shortly.Admin.Api_HostAddress}}/api/links
Content-Type: application/json

{
  "targetUrl": "https://learn.microsoft.com/dotnet/aspire"
}

### Create a link with a custom alias
POST {{Shortly.Admin.Api_HostAddress}}/api/links
Content-Type: application/json

{
  "targetUrl": "https://angular.dev",
  "alias": "ng-docs"
}

### Get one link (use an id from the list)
GET {{Shortly.Admin.Api_HostAddress}}/api/links/2
Accept: application/json

### Change the target URL
PUT {{Shortly.Admin.Api_HostAddress}}/api/links/2
Content-Type: application/json

{
  "targetUrl": "https://aspire.dev"
}

### Delete a link
DELETE {{Shortly.Admin.Api_HostAddress}}/api/links/2

### Health (SQL + Redis)
GET {{Shortly.Admin.Api_HostAddress}}/health
```

How to read the file:

- The first line defines a variable. `{{Shortly.Admin.Api_HostAddress}}` inserts it.
- `###` starts a new request. The text after it is only a title.
- A request is a method and a URL, then headers, then an empty line, then the body.

> **✅ Checkpoint:** The file has your original first line, an empty line, and then seven requests that start with `### List my links` and end with the `/health` request.

## 5.11 Build

Make sure `aspire run` is not running, then build the solution in the `Shortly` folder:

```powershell
dotnet build Shortly.sln
```

> **✅ Checkpoint:** The output ends with `Build succeeded.`, `0 Warning(s)` and `0 Error(s)`.

## 5.12 Run it and find the Admin API in the dashboard

Start the system. Run in the `Shortly` folder, in a terminal that you leave open:

```powershell
aspire run
```

Open the dashboard with the link that `aspire run` prints. Wait until `migrations` shows **Finished** and `admin-api` shows **Running**.

> **Note:** The dashboard keeps logs and traces in memory. When you stop `aspire run`, they are gone. Do steps 5.12 to 5.17 in one run, without stopping the AppHost in between.

**Find the URL.** The dashboard's start page lists all resources. The `admin-api` row shows an address such as `https://localhost:7207` and a small **+1** button next to it. Click **+1** to see the second address, the one that starts with `http://`.

![The dashboard's resource list. The admin-api row shows its https address, and the +1 button reveals the http address](images/m05-resources-admin-api.png)

Now click the name **admin-api** in the list. The dashboard switches to that resource: the full-width table becomes a narrow resource list on the left with `admin-api` selected, and the tabs at the top (**Overview**, **Console logs**, **Structured logs**, **Traces**, **Metrics**) now show only `admin-api`. You are on **Overview**. The page has several cards: **Status**, **Endpoints**, **Metrics**, **Console**, **Properties** and **Environment variables**. Look at two of them:

- **Endpoints** lists both addresses, labelled `https` and `http`. Compare the `http` one with the first line of your `.http` file: it is the same port. Both come from `Shortly.Admin.Api/Properties/launchSettings.json`. Aspire starts the project with its launch profile, so the addresses you know from that file stay valid under Aspire.
- **Environment variables** (the last card, scroll down to the bottom of the page) lists what the AppHost injected into the process. Find `ConnectionStrings__redis` and `ConnectionStrings__shortlydb`. The values are hidden behind dots. Click the eye icon at the end of a row to see the value. This is the middle of the chain from the Concepts section: `WithReference(redis)` put `ConnectionStrings__redis` here, and `AddRedisClient("redis")` reads it. The card shows only the first ten variables. Type `OTEL` into the **Filter** box of the card to find `OTEL_EXPORTER_OTLP_ENDPOINT`. That is where the service sends its telemetry.

You need the `https` address in a variable for some of the commands below. Open a **second terminal** in the `Shortly` folder and set it, with your own port:

```powershell
$admin = "https://localhost:7207"
```

> **Tip:** `aspire describe admin-api` in the second terminal prints the same addresses, if you prefer the command line.

Check that the variable works:

```powershell
curl.exe -s "$admin/health"
```

> **✅ Checkpoint:** The command prints `Healthy`. The health endpoint now runs three checks: the `self` check from ServiceDefaults, the database check that `AddSqlServerDbContext` added, and the Redis check that `AddRedisClient` added. `Healthy` means the Admin API reached both SQL Server and Redis.

## 5.13 Send requests from the `.http` file

Open `Shortly.Admin.Api/Shortly.Admin.Api.http` in your editor. Above every request there is a link to send it: **Send Request** in VS Code (REST Client extension), a green arrow or **Send request** in Visual Studio. The response opens next to the file.

Send these requests, in this order. The order is not the order in the file.

**1. List my links.** The response is `200 OK` with an empty list:

```json
[]
```

The database is not empty: the migration service seeded one link with the code `aspire` in module 4. It belongs to the owner `seed`, and you are `dev-user`, so you don't see it.

**2. Create a link with a custom alias** (the third request in the file). The response is `201 Created`:

```json
{
  "id": 2,
  "code": "ng-docs",
  "targetUrl": "https://angular.dev",
  "isCustomAlias": true,
  "createdAt": "2026-12-06T11:35:39.2367357+00:00",
  "clickCount": 0
}
```

The response headers contain `Location: https://localhost:<port>/api/links/2`, the address of the new link. Note the `id`. The seeded link has ID 1, so on a fresh database this one gets `2`. **If your ID is not 2,** change the `2` in the URLs of the requests *Get one link*, *Change the target URL* and *Delete a link* to your ID.

**3. Create a link with a generated code** (the second request in the file). The response is `201 Created` with a random 7-character code and `"isCustomAlias": false`, for example:

```json
{
  "id": 3,
  "code": "ocEpFPM",
  "targetUrl": "https://learn.microsoft.com/dotnet/aspire",
  "isCustomAlias": false,
  "createdAt": "2026-12-06T11:35:48.805676+00:00",
  "clickCount": 0
}
```

**4. Get one link.** The response is `200 OK` with the `ng-docs` link.

**5. List my links** again. The response now has two links, the newest first.

Don't send *Change the target URL* and *Delete a link* yet. You need them in 5.17.

> **Note:** The `.http` file uses the `http` address. The Admin API has `app.UseHttpsRedirection()`, so it answers every `http` request with `307 Temporary Redirect` to the `https` address. A `307` tells the client to repeat the same request, with the same method and body, at the new address. REST Client and Visual Studio do that without asking, so you only see the final response. You will see the redirect again in 5.16, because the dashboard records it.

> **✅ Checkpoint:** The last list shows two links: one with the code `ng-docs` and one with a random 7-character code.

## 5.14 Validation and conflicts

Now check the rules. These requests differ only in their body, so short one-line commands are quicker than more entries in the `.http` file. They use the `$admin` variable from 5.12 and go straight to the `https` address.

Run them one at a time in the second terminal and compare each answer with the table.

```powershell
curl.exe -s -X POST "$admin/api/links" -H "Content-Type: application/json" -d '{"targetUrl":"https://example.com","alias":"ng-docs"}'
```

```powershell
curl.exe -s -X POST "$admin/api/links" -H "Content-Type: application/json" -d '{"targetUrl":"https://example.com","alias":"NG-docs"}'
```

```powershell
curl.exe -s -X POST "$admin/api/links" -H "Content-Type: application/json" -d '{"targetUrl":"https://example.com","alias":"Admin"}'
```

```powershell
curl.exe -s -X POST "$admin/api/links" -H "Content-Type: application/json" -d '{"targetUrl":"https://example.com","alias":"a b!"}'
```

```powershell
curl.exe -s -X POST "$admin/api/links" -H "Content-Type: application/json" -d '{"targetUrl":"https://example.com","alias":"ab"}'
```

```powershell
curl.exe -s -X POST "$admin/api/links" -H "Content-Type: application/json" -d '{"targetUrl":"javascript:alert(1)"}'
```

```powershell
curl.exe -s -X POST "$admin/api/links" -H "Content-Type: application/json" -d '{}'
```

| # | Request | Answer contains |
|---|---|---|
| 1 | alias `ng-docs` again | `"title":"Alias already taken","status":409` |
| 2 | alias `NG-docs` | a new link with `"code":"NG-docs"`. Codes are case-sensitive, so this is not `ng-docs` |
| 3 | alias `Admin` | `"status":400` and `"Alias":["'Admin' is a reserved word."]` |
| 4 | alias `a b!` | `"status":400` and `"Alias may only contain letters A-Z and a-z, digits, '-' and '_'."` |
| 5 | alias `ab` | `"status":400` and `"Alias must be 3-32 characters long."` |
| 6 | target `javascript:alert(1)` | `"status":400` and `"TargetUrl":["Target URL must be an absolute http:// or https:// URL."]` |
| 7 | empty body `{}` | `"status":400` and `"TargetUrl":["The TargetUrl field is required."]` |

The first answer looks like this in full:

```json
{"type":"https://tools.ietf.org/html/rfc9110#section-15.5.10","title":"Alias already taken","status":409,"detail":"The alias 'ng-docs' is already in use.","traceId":"00-b7b62ccc7151f41167d62a3c2c4228ad-285d59b9d1de6bee-03"}
```

Two things to notice:

- **`traceId`.** ASP.NET Core puts the ID of the current trace into every problem answer. The part after `00-` is the trace ID. In 5.15 you find the same ID in the dashboard. A user who reports an error can send you this value, and you can find the exact request.
- **The ID of `NG-docs`.** The link from request 2 got ID `5`, not `4`. The failed insert of request 1 used up `4`. SQL Server doesn't give identity values back when an insert fails, so IDs have gaps. Never assume they are consecutive.

> **✅ Checkpoint:** All seven answers match the table. `curl.exe -s "$admin/api/links"` now lists three links: `NG-docs`, the random code and `ng-docs`.

## 5.15 Read the structured logs

You have sent about twenty requests. Now look at what the Admin API recorded about them.

In the dashboard, make sure **admin-api** is the selected resource, and click the **Structured logs** tab at the top. The selected resource is highlighted in the resource list on the left. The button at the top left of the page, directly below the tabs, hides and shows that list. While the list is hidden, the selected resource is shown in a drop-down next to the button, and you can pick another resource there.

> **Tip:** If a column is cut off (for example `Informati...` in the **Level** column), hide the resource list. The table then gets the full width.

The table has one row per log entry, with the columns **Resource**, **Level**, **Timestamp**, **Message**, **Trace** and **Actions**. The oldest entry is at the top, and the table may be scrolled down to the newest. Scroll up to the start and go through it. You find, in this order:

- Five entries from startup, such as `Now listening on: ...` and `Application started.`
- About forty entries that start with `Connecting (sync) on .NET` and end with `Total connect time: ... ms`. This is StackExchange.Redis opening its connection, logged through the client integration. One of them reads `localhost:<port>,password=*****,ssl=True`: the connection string from `ConnectionStrings__redis`, with the password masked. The timestamps show that the connection was not opened at startup. It was opened by your first request, the `/health` call in 5.12, because the connection is created on first use.
- `Executed DbCommand ...` entries from EF Core, one per SQL command, with the SQL text.
- `Cache invalidated for ng-docs (key existed: False)`. That is your own log call in `LinkCache`.

**Filter by text.** Type `Cache invalidated` into the **Filter** box above the table, at the top right of the page next to the **Level** list. Click into that box first: there is a second box labelled *Filter...* above the resource list on the left, and that one searches the resource names, not the log. Three rows remain, one for each link you created.

![Structured logs of admin-api, filtered to the three "Cache invalidated" entries](images/m05-structured-logs-admin-api.png)

**Open a log entry.** Click the row for `ng-docs`. A panel **Log entry details** opens on the right.

![The details of one log entry, with Code and Removed as separate fields](images/m05-log-entry-details.png)

Read the panel from the top:

- **Message** is the finished text.
- **Code** is `ng-docs` and **Removed** is `false`. These are the two placeholders from `"Cache invalidated for {Code} (key existed: {Removed})"`. The logger kept the values as fields of their own. That is what "structured" means. In a real system you could ask a log store for "all entries where `Code` is `ng-docs`" without parsing text.
- **RequestPath** and **ActionName** were added by ASP.NET Core. They tell you which request and which controller action the entry belongs to. You didn't pass them to the logger.
- Under **Context**, **Category** is the class that logged (`Shortly.Admin.Api.Links.LinkCache`), and **TraceId** and **SpanId** connect the entry to a trace.

Close the panel with the **X** at its top right.

**Filter by level.** Clear the Filter box. In the **Level** list next to it, choose **Error**. The list sets a minimum level, so you now see errors and anything worse. One row remains:

```text
An exception occurred in the database while saving changes for context type 'Shortly.Data.ShortlyDbContext'. ...
```

The dashboard may already have pointed you to it: a red number on the **Structured logs** tab and next to `admin-api` counts error entries you haven't looked at yet.

Click the row. The details show the exception text, and inside it the cause: `Cannot insert duplicate key row in object 'dbo.ShortLinks' with unique index 'IX_ShortLinks_Code'. The duplicate key value is (ng-docs).` This is request 1 from 5.14, the alias that was already taken. EF Core logs every failed save as an error. Your controller caught the exception and turned it into a clean `409`, so for the caller nothing went wrong. The log still shows what happened underneath. An error in the log is not always a bug. But you should be able to explain every one of them.

**Jump from the log entry to its trace.** In the **Trace** column, the row has a link with seven characters, for example `b7b62cc`. Compare it with the `traceId` in the `409` answer you got in 5.14: it is the start of the part after `00-`. Click the link.

The dashboard opens the trace of that one request: a `POST api/links` span with one `INSERT` span below it. There is no Redis span, because the controller returned `409` before it reached `cache.InvalidateAsync`. You read traces properly in the next step.

Go back to **Structured logs** and set **Level** back to **(All)**.

> **✅ Checkpoint:** You found the three `Cache invalidated` entries with the fields `Code` and `Removed`, you found exactly one `Error` entry, and its Trace link took you to a trace named `admin-api: POST api/links`.

## 5.16 Read the traces

With **admin-api** still selected, click the **Traces** tab.

Every row is one trace. The columns are **Timestamp**, **Name**, **Spans**, **Duration** and **Actions**. The oldest trace is at the top, and the table may be scrolled down to the newest.

![The Traces list of admin-api](images/m05-traces-list.png)

How to read a row:

- **Name** is the resource and the name of the first span, for example `admin-api: POST api/links`, followed by the first characters of the trace ID. The span of an HTTP request is named after the method and the *route template*, not the concrete URL: `GET api/links/{id:int}` covers `/api/links/2` and `/api/links/3`. That way all requests to one endpoint have the same name.
- **Spans** shows who took part. `admin-api (3)`, `shortlydb (1)`, `redis (1)` means: `admin-api` recorded three spans, one of them was a call to `shortlydb` and one a call to `redis`.
- **Duration** is the time from the start of the first span to the end of the last.

Type `POST` into the **Filter** box above the table (top right, next to the **Type** list, not the box above the resource list) to see only the create requests. You can now recognize your requests by their shape:

| Row looks like | What it was |
|---|---|
| `admin-api (3)`, `shortlydb (1)`, `redis (1)` | A successful create: HTTP request, `INSERT`, cache invalidation |
| `admin-api (2)`, `shortlydb (1)` | The `409`: HTTP request and a failed `INSERT`, nothing sent to Redis |
| `admin-api (1)`, duration a few milliseconds or less, not followed by a second row for the same request | A `400`: validation refused the request before any database or Redis call |
| `admin-api (1)`, duration about a millisecond, directly above a row with the same name and more chips | The `307` redirect from 5.13 |

The last row type explains something that looks odd at first: each request you sent from the `.http` file appears **twice**. One trace is one incoming HTTP request. Your editor sent two: the first to the `http` address, answered with `307`, and the second to the `https` address, which did the work. The `curl.exe` requests from 5.14 went straight to `https`, so they appear once.

> **Note:** If a row for a successful create shows only `admin-api (2)`, `shortlydb (1)`, wait ten seconds. The Redis instrumentation collects its spans and delivers them in batches, so a Redis span can arrive up to ten seconds after the rest of its trace.

**Open a trace.** Click the first row that has all three chips. It is the request that created `ng-docs`.

![One trace: the HTTP request with a SQL span and a Redis span below it](images/m05-trace-create-link.png)

The page shows the trace as a timeline:

- The line under the title starts with **Trace detail** and the start time, and sums the trace up: **Duration**, **Resources 3**, **Depth 2**, **Total spans 3**. If you see only the duration followed by **+3**, the other three values are folded away. The line shows them in full as soon as you click a span, which you do below.
- The first row, `POST api/links`, is the span of the HTTP request. Its bar spans the whole width, because the other spans happened inside it.
- `INSERT`, with an arrow to `shortlydb`, is the SQL command. `DATA redis UNLINK`, with an arrow to `redis`, is the Redis command. Their bars are short and sit near the right end: the database and Redis work came late in the request and took little of the total time.

This answers "where did the time go?" at a glance. For this request, most of it went to neither SQL nor Redis. It was the first `POST` after startup, and .NET spends extra time the first time a piece of code runs. Open a later `POST api/links` trace with three chips: the same three spans fit into ten or twenty milliseconds.

**Look inside the spans.** Click a row to open the span's details on the right.

- Click **`INSERT`**. The **Span** section has `db.query.text` with the SQL that EF Core sent, `db.namespace` = `shortlydb`, and `server.port` with the port of the SQL Server container. The parameters appear as `@p0`, `@p1`: the values are not recorded, so no user data ends up in your traces. Under **Context**, **Source** is `OpenTelemetry.Instrumentation.SqlClient`. That is the library the SQL Server client integration switched on.
- Click **`DATA redis UNLINK`**. `db.statement` is `UNLINK`, and **Source** is `OpenTelemetry.Instrumentation.StackExchangeRedis`, from the Redis client integration. You called `KeyDeleteAsync`, and StackExchange.Redis sent `UNLINK`, a variant of `DEL` that frees the memory in the background. The **Events** section shows when the command was queued, sent and answered.
- Click **`POST api/links`**. You see `http.request.method`, `http.route`, `http.response.status_code` = `201`, `url.scheme` = `https` and `user_agent.original`, which tells you whether the request came from your editor or from `curl`. **Source** is `Microsoft.AspNetCore`: this span comes from ServiceDefaults.

Three spans from three libraries, joined into one trace, and you wrote none of the code that produces them.

**From the trace back to the logs.** Some bars have a small circle on them. A circle marks a log entry that was written during that span. Click the circle on the `POST api/links` bar: it opens the `Cache invalidated for ng-docs` entry you saw in 5.15. Logs lead to traces, and traces lead to logs.

Click **Traces** (with the arrow, above the timeline) to go back to the list, and clear the Filter box. Look at two more traces:

- **The very first row.** It is named `admin-api: PING` or `admin-api: SELECT`. Its chips are `admin-api`, `redis` and `shortlydb`, and there is no HTTP method in its name. Open it: it has two `DATA redis PING` spans and a `SELECT` span. This is your `/health` call from 5.12. ServiceDefaults leaves requests to `/health` out of tracing, so that health checks don't flood the list (module 1). That is why the HTTP span is missing. But the health checks themselves sent a `PING` to Redis and a `SELECT 1` to SQL Server, and those spans are recorded. You are looking at what "Healthy" means. The trace took long, from half a second to a couple of seconds depending on your machine, although each of its spans took only a few milliseconds. It was the first use of both connections. The Redis connection entries you saw in 5.15 all carry this trace's ID.
- **The first `admin-api: GET api/links` row with a `shortlydb` chip.** It is your first *List my links* request. Open it and compare the two bars: the request took a few hundred milliseconds, the `SELECT [ShortLinks]` span only a small part of that. Again the rest is first-use cost. The later `GET api/links` traces take a few milliseconds in total.

> **✅ Checkpoint:** You opened a `POST api/links` trace with three spans (`POST api/links`, `INSERT`, `DATA redis UNLINK`), and you can say for each of your requests in 5.13 and 5.14 which row in the list belongs to it.

## 5.17 Look inside Redis

The logs say `key existed: False`, because nothing has written a cache entry yet. Write one by hand, inside the Redis container, and watch the Admin API remove it. Looking into a container to confirm what your code did is a habit worth having.

Use the second terminal. First find the Redis container. Aspire names it `redis-` plus a suffix:

```powershell
$redis = docker ps --filter "name=redis-" --format "{{.Names}}"
$redis
```

This prints one name, for example `redis-d3071f32`.

> **Note:** If it prints more than one name, there are Redis containers from other Aspire projects on your machine. In the dashboard, click **redis** in the resource list, and on **Overview** find **Container ID** under **Properties**. Set the variable to that value instead, for example `$redis = "395f02c03261"`.

Send a `PING` to Redis from inside the container:

```powershell
docker exec $redis sh -c 'REDISCLI_AUTH=$REDIS_PASSWORD redis-cli -p 6380 PING'
```

It prints `PONG`. The command has several parts:

- `docker exec $redis ...` runs a program inside the running container (module 2).
- `sh -c '...'` starts a shell in the container and gives it the text in quotes as a command line. The quotes are **single** quotes on purpose: PowerShell leaves the text alone, so `$REDIS_PASSWORD` is replaced by the shell *inside the container*, not by PowerShell.
- `REDIS_PASSWORD` is an environment variable of the container. Aspire generated the password and started Redis with it. You can see the variable in the dashboard under **redis** → **Overview** → **Environment variables**.
- `redis-cli` is the Redis command-line client. It is part of the Redis image. It reads its password from the variable `REDISCLI_AUTH`.
- `-p 6380` selects the port. Aspire starts Redis with TLS on port 6379 and without TLS on port 6380. Inside the container the plain port is the simple choice. The Admin API connects from outside through the TLS port. That is the `ssl=True` you saw in the connection string.

Now play the Redirect API's part and put a cache entry for `ng-docs` into Redis:

```powershell
docker exec $redis sh -c 'REDISCLI_AUTH=$REDIS_PASSWORD redis-cli -p 6380 SET shortly:link:ng-docs stale'
```

```powershell
docker exec $redis sh -c 'REDISCLI_AUTH=$REDIS_PASSWORD redis-cli -p 6380 EXISTS shortly:link:ng-docs'
```

The first command prints `OK`, the second `1`: the key exists. Its value `stale` stands for an old copy of the link.

**Update.** In the `.http` file, send **Change the target URL**. The response is `200 OK` with `"code": "ng-docs"` and `"targetUrl": "https://aspire.dev"`. Then ask Redis again:

```powershell
docker exec $redis sh -c 'REDISCLI_AUTH=$REDIS_PASSWORD redis-cli -p 6380 EXISTS shortly:link:ng-docs'
```

It prints `0`. The Admin API removed the entry.

**Delete.** Put the fake entry back, then delete the link:

```powershell
docker exec $redis sh -c 'REDISCLI_AUTH=$REDIS_PASSWORD redis-cli -p 6380 SET shortly:link:ng-docs stale'
```

In the `.http` file, send **Delete a link**. The response is `204 No Content`. Check Redis once more:

```powershell
docker exec $redis sh -c 'REDISCLI_AUTH=$REDIS_PASSWORD redis-cli -p 6380 EXISTS shortly:link:ng-docs'
```

It prints `0` again. Finally, send **Get one link**. The response is `404 Not Found`: the link is gone from the database too.

**Confirm it in the dashboard.** Select **admin-api**, open **Structured logs** and type `Cache invalidated` into the Filter box above the table. The two newest entries now end with `(key existed: True)`. Open one of them: the field **Removed** is `true`.

Then open **Traces** and find the rows `admin-api: PUT api/links/{id:int}` and `admin-api: DELETE api/links/{id:int}` that have `shortlydb` and `redis` chips. Each has four spans:

| Trace | Spans |
|---|---|
| `PUT api/links/{id:int}` | `PUT api/links/{id:int}`, `SELECT [ShortLinks]`, `UPDATE`, `DATA redis UNLINK` |
| `DELETE api/links/{id:int}` | `DELETE api/links/{id:int}`, `SELECT [ShortLinks]`, `DELETE`, `DATA redis UNLINK` |

The order in the trace is the order in your code: load the link, save the change, then clear the cache.

> **✅ Checkpoint:** `EXISTS shortly:link:ng-docs` printed `1` after each `SET` and `0` after the update and after the delete. The log shows two `Cache invalidated for ng-docs (key existed: True)` entries.

If you skip the optional exercise, stop the AppHost now with `Ctrl+C` in the first terminal and continue with the Recap.

## 5.18 Optional: watch the collision retry

With 7-character codes a collision practically never happens, so the retry loop in the controller never runs. To see it work, make the codes **one character** long. Then there are only 62 possible codes, and collisions come quickly. You then ask for 80 links, more than there are codes, so the API must also give up on some requests. You change the setting from the AppHost, without touching the Admin API.

Stop the AppHost with `Ctrl+C` in the first terminal.

Open `Shortly.AppHost/AppHost.cs`. In the block that starts with `var adminApi =`, find the last line:

```csharp
    .WaitFor(keycloak);
```

Replace it with these two lines:

```csharp
    .WaitFor(keycloak)
    .WithEnvironment("Links__CodeLength", "1");
```

`WithEnvironment` sets an environment variable on the `admin-api` process. `Links__CodeLength` is the environment-variable form of the configuration key `Links:CodeLength`, which `ShortLinkOptions` is bound to. It is the same mechanism as `ConnectionStrings__redis`: the AppHost decides, the service reads configuration.

Start the system again in the first terminal:

```powershell
aspire run
```

The addresses of the services don't change between runs, so `$admin` in the second terminal is still valid. The dashboard link does change: open the dashboard with the new link that `aspire run` prints.

In the dashboard, click **admin-api** and scroll to **Environment variables** on the **Overview** tab. Type `Links` into the **Filter** box of that card. `Links__CodeLength` is there. Click the eye icon at the end of the row: the value is `1`.

In the second terminal, try to create 80 links. This one line sends the same request 80 times and prints only the status code of each answer:

```powershell
1..80 | ForEach-Object { curl.exe -s -o NUL -w "%{http_code} " -X POST "$admin/api/links" -H "Content-Type: application/json" -d '{"targetUrl":"https://example.com"}' }
```

The output is a row of status codes, for example:

```text
201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 201 503 201 201 201 201 503 201 201 201 201 201 201 503 503 503 503 503 503 201 503 201 503 503 503 503 503 201 503 201 503 201 201 201 201 503 201 503 201 503
```

Your row differs in its details, because the codes are random. What you can rely on:

- **The row starts with a long run of `201`.** A `503` needs five random tries in a row that all hit a taken code. While few codes are taken, that practically never happens. Even with half of the 62 codes taken, it happens to only about 3 requests in 100.
- **The row contains `503` answers, about 20 of them.** There are only 62 codes, so at most 62 of the 80 requests can succeed, and at least 18 must fail. In practice about 60 succeed, because the last free codes are hard to hit by chance. With 55 of the 62 codes taken, more than half of the requests fail.
- **Where the first `503` appears is chance.** Usually it is somewhere between request 30 and request 50.

> **Note:** 40 requests would not be enough. With 40 requests, about every second run ends without a single `503`.

Now see the retries in the dashboard:

1. Select **admin-api**, open **Structured logs** and choose **Warning** in the **Level** list. You see many entries such as `Code w already exists (attempt 1/5), retrying`, mixed with the EF Core errors for the failed inserts.
2. Click one of the `already exists` entries with `attempt 1/5`. The details show the placeholders as fields: **Code**, **Attempt** and **Max**.
3. Click the link in the **Trace** column of that entry. The trace has one `POST api/links` span and, below it, **two or more `INSERT` spans**. Each `INSERT` is one attempt. The trace shows the retry loop as it ran. If the request succeeded in the end, the last span is `DATA redis UNLINK`.
4. Go back to **Structured logs** and type `No unique code` into the Filter box above the table. You see one entry `No unique code after 5 attempts` for every `503`. Open the trace of one of them. It has five `INSERT` spans and no Redis span: the controller gave up and returned `503` before it reached `cache.InvalidateAsync`.

**Clean up.** First delete the one-character links (about 60). This line lists your links and deletes every link whose code is one character long:

```powershell
(Invoke-RestMethod "$admin/api/links?take=200") | Where-Object { $_.code.Length -eq 1 } | ForEach-Object { Invoke-RestMethod -Method Delete "$admin/api/links/$($_.id)" }
```

Check the result:

```powershell
curl.exe -s "$admin/api/links"
```

It lists the two links you had before the exercise: `NG-docs` and the 7-character code.

Then stop the AppHost with `Ctrl+C` and undo the change in `Shortly.AppHost/AppHost.cs`: delete the line `.WithEnvironment("Links__CodeLength", "1");` and put the semicolon back, so that the `adminApi` block ends with this line again:

```csharp
    .WaitFor(keycloak);
```

> **✅ Checkpoint:** `git status --short Shortly.AppHost` prints nothing. The AppHost is exactly as it was before the exercise.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `CS0104: 'LinkOptions' is an ambiguous reference` | The options class is called `LinkOptions`, which clashes with a type in ASP.NET Core. | Name the class and the file `ShortLinkOptions` (5.3). |
| `dotnet build` fails with `MSB3027` or `MSB3021: Unable to copy file ... because it is being used by another process` | The AppHost is still running and has the files locked. | Stop it with `Ctrl+C` in the `aspire run` terminal, then build again. |
| `admin-api` stays **Waiting** | It waits for `migrations` to finish and for `redis` and `keycloak` to be healthy. | Look at those three resources first. See the Troubleshooting section of [module 4](04-migration-service.md). |
| A request answers `500`, and the log has `ConnectionString is missing. It should be provided in 'ConnectionStrings:...'` | The name in `AddSqlServerDbContext<ShortlyDbContext>("...")` is not `shortlydb`. | The name must equal the resource name in the AppHost: `shortlydb` (5.9). |
| A request or `/health` fails, and the log has `No endpoints specified. Ensure a valid connection string was provided in 'ConnectionStrings:...'` | The name in `AddRedisClient("...")` is not `redis`. | The name must equal the resource name in the AppHost: `redis` (5.9). |
| The same two errors, with the correct names | You started the Admin API on its own (F5 or `dotnet run`). Without the AppHost nobody sets the connection strings. | Start the system with `aspire run`. |
| Sending a request from the `.http` file fails with "connection refused" | The AppHost is not running, or the port in the first line of the file is not the port of `admin-api`. | Start `aspire run`. Compare the first line with the `http` address under **Endpoints** (5.12). |
| A request or `curl.exe` fails with a certificate error | The development certificate is not trusted. | Run `dotnet dev-certs https --trust` ([module 0](00-introduction.md)). |
| `POST` answers `415 Unsupported Media Type` | The header `Content-Type: application/json` is missing. | Compare the request with 5.10 or 5.14. |
| *Get one link*, *Change the target URL* or *Delete a link* answers `404` | The ID in the URL is not the ID of your `ng-docs` link. | Send *List my links*, find the `id` of `ng-docs`, and use it in the three URLs. |
| `EXISTS shortly:link:ng-docs` still prints `1` after the update | The update changed another link. | Check the `code` in the response of *Change the target URL*. It must be `ng-docs`. |
| `redis-cli` prints `NOAUTH Authentication required.` or `AUTH failed: WRONGPASS ...` | The text after `sh -c` is in double quotes, so PowerShell replaced `$REDIS_PASSWORD` with nothing. | Use single quotes, exactly as in 5.17. |
| `redis-cli` prints `I/O error` or `Error: Connection reset by peer` | `-p 6380` is missing. The default port 6379 expects TLS. | Add `-p 6380`. |
| `docker exec` prints `invalid container name or ID: value is empty` | `$redis` is empty, for example because you opened a new terminal. | Set `$redis` again as in 5.17. |
| `docker exec` prints `executable file not found` and mentions a second container name | `$redis` holds several names. | Set `$redis` to the **Container ID** from the dashboard (the note in 5.17). |
| A trace of a create, update or delete has no Redis span | Redis spans arrive in batches, up to ten seconds late. | Wait, then open the trace again. |
| Structured logs and Traces are empty after a restart | The dashboard keeps telemetry in memory only. | Send the requests again. |
| Every create answers `503 Could not generate a unique code`, or new codes are one character long | `Links__CodeLength` from the optional exercise is still set. | Undo the change in `AppHost.cs` (end of 5.18) and restart. |

## Recap

**What you built.** The Admin API can list, read, create, update and delete links. It generates random base62 codes and lets the unique index decide about collisions, with a retry. It accepts custom aliases, with rules and a list of reserved words. It removes a link's Redis key after every change. It scopes everything to a current user, which is a fixed development user until module 9.

**What you learned.**

- A client integration is one line in `Program.cs`. `AddRedisClient("redis")` registers a shared Redis connection, a health check and telemetry. The name is the contract: `AddRedis("redis")` in the AppHost, `WithReference(redis)`, the environment variable `ConnectionStrings__redis`, and the same name in the service.
- OpenTelemetry describes logs, traces (made of spans) and metrics. ServiceDefaults and the client integrations produce them, and the AppHost tells every service to send them to the dashboard.
- **Structured logs** keep the values of a message as fields. You filtered by resource, text and level, opened an entry, and followed its trace link.
- A **trace** is one request. Its spans show the HTTP request, each SQL command and each Redis command, with their durations. The shape of a trace tells you what the code did: three spans for a create, two for a conflict, one for a validation error, several `INSERT` spans for a retry.
- `docker exec` with `redis-cli` lets you check inside the container what your code really did.

## Check your understanding

1. In `Program.cs` you write `builder.AddRedisClient("cache");` by mistake. The AppHost still says `builder.AddRedis("redis")`. What happens, and when?

   <details><summary>Answer</summary>

   The solution builds and the Admin API starts. The AppHost still injects `ConnectionStrings__redis`, but `AddRedisClient("cache")` looks for `ConnectionStrings:cache`, which doesn't exist. Because the connection is opened on first use, the error comes with the first request that needs Redis (or the first `/health` call): `No endpoints specified. Ensure a valid connection string was provided in 'ConnectionStrings:cache' ...`. The name passed to the client integration must equal the resource name in the AppHost.

   </details>

2. After an update, the Admin API deletes the Redis key. Why doesn't it write the new value into Redis instead? And why does it delete the key *after* `SaveChangesAsync`, not before?

   <details><summary>Answer</summary>

   Deleting keeps the Admin API independent of the cache format: only the Redirect API knows what a cache entry looks like, and it refills the cache from SQL on the next request. The order matters because of requests that arrive in between. If the key were deleted first, a redirect could read the *old* row from SQL and cache it again before the update is saved, and the stale value would stay. Saving first means that whatever is read from SQL after the delete is already the new value.

   </details>

3. You click **Send Request** once on *Create a link with a custom alias*. The Traces list shows two new rows named `admin-api: POST api/links`. One has a single span and takes about a millisecond. Why are there two?

   <details><summary>Answer</summary>

   A trace is recorded per incoming HTTP request, and the editor sent two requests. The `.http` file uses the `http` address. `UseHttpsRedirection` answered that request with `307 Temporary Redirect` (the one-span trace), and the editor repeated the request at the `https` address (the trace with the `INSERT` and Redis spans).

   </details>

4. What is the difference between the log line you see under **Console logs** and the same event under **Structured logs**? Use `"Cache invalidated for {Code} (key existed: {Removed})"` as the example.

   <details><summary>Answer</summary>

   The console shows only the finished text, `Cache invalidated for ng-docs (key existed: False)`. The structured log entry arrives over OTLP and keeps the parts apart: the level, the category, the message, the placeholder values as fields (`Code = ng-docs`, `Removed = false`), request information that ASP.NET Core added, and the trace ID and span ID. That makes it possible to filter by a field and to jump to the trace.

   </details>

5. A trace of `POST api/links` contains spans from ASP.NET Core, from the SQL client and from the Redis client. You wrote no tracing code. Where does each span come from, and how does the telemetry reach the dashboard?

   <details><summary>Answer</summary>

   The HTTP span comes from the ASP.NET Core instrumentation that `AddServiceDefaults()` switches on (`ConfigureOpenTelemetry` in `Shortly.ServiceDefaults`). The SQL span comes from the SQL Server client integration (`AddSqlServerDbContext`), the Redis span from the Redis client integration (`AddRedisClient`). The AppHost sets `OTEL_EXPORTER_OTLP_ENDPOINT` on the service, and ServiceDefaults exports all telemetry to that address, which is the dashboard, using the OTLP protocol.

   </details>

## Commit

Stop the AppHost with `Ctrl+C` if it is still running. Then, in the `Shortly` folder:

```powershell
git add Shortly.Data Shortly.Admin.Api
git status
```

`git status` lists eleven files: three modified (`Program.cs`, `Shortly.Admin.Api.csproj`, `Shortly.Admin.Api.http`) and eight new (`Controllers/LinksController.cs`, the six files in `Links`, and `Shortly.Data/Caching/LinkCacheKeys.cs`). `Shortly.AppHost/AppHost.cs` is not in the list.

```powershell
git commit -m "Admin API: link CRUD, base62 codes with collision retry, aliases, cache invalidation"
```

---

Next: [Module 6: Redirect API](06-redirect-api.md)
