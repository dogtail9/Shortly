# Module 6: Redirect API

> **Time:** about 75 minutes · **You need:** Module 5 finished

In this module you build the public side of Shortly: one anonymous endpoint, `GET /{code}`, that turns a short code into a redirect. It is the endpoint that every click on every short link hits, so it has to be fast and it has to keep working when something around it fails. You then use the Aspire dashboard to *see* what a redirect does, and to break Redis on purpose.

## What you'll learn

- Why the redirect endpoint is its own application, separate from the Admin API
- How **cache-aside** works, and why Shortly also caches "this code doesn't exist" (**negative caching**)
- Why a URL shortener answers with `302 Found` and not `301 Moved Permanently`
- How to compare two traces in the dashboard to see what a request really did (Redis only, or Redis and SQL)
- How to keep an interactive `redis-cli` prompt open inside the Redis container and read what your code cached
- How to stop and start a single resource from the dashboard, and what the difference is between a resource's **state** in the dashboard and the application's own **health** endpoint

## Where you are

After module 5 the Admin API creates, changes and deletes links, and deletes the Redis key `shortly:link:{code}` on every change. The Redirect API is still the empty project from module 1: it starts, but it has no endpoint of its own.

The AppHost needs **no changes** in this module. Since module 4, `Shortly.AppHost/AppHost.cs` already describes the Redirect API completely:

```csharp
var redirectApi = builder.AddDotnetProject("redirect-api", "../Shortly.Redirect.Api/Shortly.Redirect.Api.csproj")
    .WithReference(db)
    .WithReference(redis)
    .WaitForCompletion(migrations)
    .WaitFor(redis)
    .WithExternalHttpEndpoints();
```

It gets the connection strings for the database and Redis (`WithReference`), and it starts only after the migration service has finished and Redis is ready (`WaitForCompletion`, `WaitFor`). See [module 2](02-model-the-apphost.md) and [module 4](04-migration-service.md) if you want to read about those calls again.

Confirm your starting point. In the `Shortly` folder, with the app **not** running:

```powershell
git status --short
dotnet build Shortly.sln
```

✅ **Checkpoint:** `git status --short` prints nothing (module 5 is committed), and the build ends with `Build succeeded.`

## Concepts

### Two applications for two kinds of traffic

Shortly has two very different kinds of traffic:

| | Admin API | Redirect API |
|---|---|---|
| Who calls it | Signed-in users, through the Angular app | Anyone who clicks a short link, anonymously |
| How often | A few requests when somebody manages links | Every click on every link |
| What a request does | Validation, SQL reads and writes | One lookup, one redirect |
| What matters most | Correctness, authentication (modules 8 and 9) | Speed, and staying up |

That is why they are two applications and not two controllers in one:

- **They scale independently.** If links become popular you need more copies of the Redirect API, not of the Admin API. This pays off in [module 11](11-deploy-with-docker-compose.md), where the deployment runs several replicas of the Redirect API behind a reverse proxy, next to a single Admin API.
- **A problem in one doesn't take down the other.** A slow statistics query or a bad deployment of the Admin API never delays a redirect.
- **The anonymous endpoint stays small.** The application that is open to the whole internet contains no code that writes links, and no authentication code that could be misconfigured.

The price is some coordination: both applications must agree on the Redis key for a link. That is what `LinkCacheKeys` in `Shortly.Data` is for (module 5). With Aspire, running a second application costs one `AddDotnetProject` call in the AppHost.

### Cache-aside

A redirect needs one fact: the target URL of a code. Reading it from SQL Server on every click works, but it makes every click cost a database query. Redis keeps data in memory and answers in well under a millisecond, so Shortly puts Redis in front of SQL Server.

**Cache-aside** is the simplest way to use a cache: the application itself does the work. It asks the cache first. If the answer is there (**a cache hit**), it uses it. If not (**a cache miss**), it reads the database, which stays the source of truth, and puts the answer in the cache for next time. The cache sits *aside* of the database; the database knows nothing about it.

```text
        GET /aspire
             │
             ▼
     ┌──────────────┐  1. GET shortly:link:aspire         ┌────────────┐
     │              │────────────────────────────────────►│            │
     │              │◄────────────────────────────────────│   Redis    │
     │              │     hit:  {"Id":1,"TargetUrl":"…"}  │            │
     │ Redirect API │     miss: no such key               │            │
     │              │  3. miss only: store the answer     │            │
     │              │────────────────────────────────────►│            │
     │              │                                     └────────────┘
     │              │  2. miss only: SELECT Id, TargetUrl ┌────────────┐
     │              │────────────────────────────────────►│ SQL Server │
     │              │◄────────────────────────────────────│            │
     └──────────────┘                                     └────────────┘
             │
             ▼
     302 Found, Location: https://aspire.dev
```

Two things keep the cache from serving old data:

- **Invalidation.** When a link changes, the Admin API deletes its key (module 5). The next redirect is a miss and reads the new value from SQL.
- **Expiry.** Every cached value has a **TTL** (time to live). Redis removes the key when the TTL runs out. Shortly uses 1 hour for a link. It is only a safety net in case an invalidation is ever missed.

### Negative caching

What about a code that doesn't exist? Without a cache entry, every request for it is a miss and a SQL query, forever. Someone who requests random codes in a loop would send every one of those requests to the database.

**Negative caching** means caching the answer "there is nothing here". The Redirect API stores the JSON value `null` under the key of an unknown code, with a short TTL of 30 seconds. So one unknown code costs at most one SQL query every 30 seconds.

The TTL is short because a wrong "doesn't exist" hurts: a link that was just created must not answer `404`. That case is also covered a second way: the Admin API deletes the key when it creates a link, so a new link works at once.

### 302, not 301

HTTP has two common redirect status codes:

| | `301 Moved Permanently` | `302 Found` |
|---|---|---|
| Meaning | "This address has moved for good." | "Go there this time." |
| What browsers do | Remember it, possibly forever, and go straight to the target next time | Ask the server again on every visit |
| Effect on Shortly | The Redirect API never sees repeat visits, so they can't be counted (module 7), and changing or deleting a link has no effect for people who clicked it before | Every click reaches the Redirect API |

Shortly answers with `302` and adds the header `Cache-Control: no-store`, which tells browsers and proxies not to keep the response at all. The consequence is that every click really does hit the server, which is exactly why the lookup has to be cheap.

### When Redis is down

Redis is an optimization here. The link data lives in SQL Server. So the Redirect API is written to work without Redis: if the connection is down, it skips the cache and reads from SQL. You test that in 6.12 by stopping Redis from the dashboard.

## 6.1 Add the client integrations

The Redirect API talks to SQL Server through EF Core and to Redis, exactly like the Admin API. It needs the same two **client integrations** (see [module 4](04-migration-service.md)). Run this in the `Shortly` folder:

```powershell
dotnet add Shortly.Redirect.Api package Aspire.Microsoft.EntityFrameworkCore.SqlServer --version 17.0.1
dotnet add Shortly.Redirect.Api package Aspire.StackExchange.Redis --version 17.0.1
```

✅ **Checkpoint:** `Shortly.Redirect.Api/Shortly.Redirect.Api.csproj` now contains these two lines (next to the `Microsoft.AspNetCore.OpenApi` reference that was already there):

```xml
    <PackageReference Include="Aspire.Microsoft.EntityFrameworkCore.SqlServer" Version="17.0.1" />
    <PackageReference Include="Aspire.StackExchange.Redis" Version="17.0.1" />
```

The project reference to `Shortly.Data` (entities, `ShortlyDbContext`, `LinkCacheKeys`) has been there since module 1.

## 6.2 Cache settings

The two TTLs go in an options class, so they can be changed through configuration without touching code. Everything about resolving codes goes in a new folder, `Redirects`.

Create the folder `Shortly.Redirect.Api/Redirects`, and in it the file `Shortly.Redirect.Api/Redirects/RedirectCacheOptions.cs`:

```csharp
namespace Shortly.Redirect.Api.Redirects;

/// <summary>Bound from the "RedirectCache" configuration section.</summary>
public sealed class RedirectCacheOptions
{
    public const string SectionName = "RedirectCache";

    /// <summary>
    /// How long a found link stays in Redis. The Admin API deletes the key on every change,
    /// so this is only a safety net for a missed invalidation.
    /// </summary>
    public TimeSpan LinkTtl { get; set; } = TimeSpan.FromHours(1);

    /// <summary>
    /// How long "this code doesn't exist" stays in Redis. Short, so a link created
    /// by other means than the Admin API still shows up quickly.
    /// </summary>
    public TimeSpan NotFoundTtl { get; set; } = TimeSpan.FromSeconds(30);
}
```

Because the class is bound to the configuration section `RedirectCache` (you do that in 6.5), a value can be overridden with an environment variable such as `RedirectCache__NotFoundTtl=00:00:10`. In the AppHost that would be one `.WithEnvironment("RedirectCache__NotFoundTtl", "00:00:10")` on `redirect-api`. You don't need it now.

## 6.3 The cache-aside resolver

This class is the heart of the module: Redis first, then SQL, then cache the answer.

Create `Shortly.Redirect.Api/Redirects/LinkResolver.cs`:

```csharp
using System.Diagnostics;
using System.Text.Json;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Options;
using Shortly.Data;
using Shortly.Data.Caching;
using StackExchange.Redis;

namespace Shortly.Redirect.Api.Redirects;

/// <summary>What a redirect needs to know about a link. Cached in Redis as JSON.</summary>
/// <param name="Id">Not needed for the redirect itself, but module 7 records clicks by link id.</param>
public sealed record ResolvedLink(int Id, string TargetUrl);

/// <summary>Cache-aside: Redis first, then SQL, then cache the answer (found or not).</summary>
public sealed class LinkResolver(
    ShortlyDbContext db,
    IConnectionMultiplexer redis,
    IOptions<RedirectCacheOptions> options,
    ILogger<LinkResolver> logger)
{
    public async Task<ResolvedLink?> ResolveAsync(string code, CancellationToken cancellationToken)
    {
        var key = LinkCacheKeys.ForCode(code);
        var cache = redis.GetDatabase();

        // Redis is an optimization. While the connection is down, go straight to SQL
        // instead of waiting for a Redis timeout on every request.
        var useCache = redis.IsConnected;

        // 1. Redis. A cached "not found" is stored as the JSON literal null.
        if (useCache)
        {
            try
            {
                var cached = await cache.StringGetAsync(key);
                if (cached.HasValue)
                {
                    Activity.Current?.SetTag("shortly.cache", "hit");
                    return JsonSerializer.Deserialize<ResolvedLink>(cached.ToString());
                }
            }
            catch (RedisException ex)
            {
                logger.LogWarning(ex, "Redis read failed for {Code}, falling back to SQL", code);
            }
        }

        Activity.Current?.SetTag("shortly.cache", useCache ? "miss" : "unavailable");

        // 2. SQL. Read-only, no change tracking, only the two columns the redirect needs.
        //    The binary collation on Code (module 3) makes the match case-sensitive.
        var link = await db.ShortLinks
            .AsNoTracking()
            .Where(l => l.Code == code)
            .Select(l => new ResolvedLink(l.Id, l.TargetUrl))
            .SingleOrDefaultAsync(cancellationToken);

        // 3. Cache the answer. A missing link is cached too, but only briefly.
        if (useCache)
        {
            try
            {
                var ttl = link is null ? options.Value.NotFoundTtl : options.Value.LinkTtl;
                await cache.StringSetAsync(key, JsonSerializer.Serialize(link), ttl);
            }
            catch (RedisException ex)
            {
                logger.LogWarning(ex, "Redis write failed for {Code}", code);
            }
        }

        return link;
    }
}
```

How it works:

| Part | Why |
|---|---|
| `LinkCacheKeys.ForCode(code)` | The same key the Admin API deletes (`shortly:link:{code}`). Both applications take it from `Shortly.Data`, so they can't drift apart. |
| The cached value is `{"Id":…,"TargetUrl":"…"}` | The redirect only needs the URL. The id is there for module 7, which records clicks by link id. |
| "Not found" is cached as `null` | `JsonSerializer.Serialize(link)` gives the text `null` for a missing link, and deserializing `null` gives back a null link. So there are three cases: the key is missing (a miss, `cached.HasValue` is false), the key holds `null` (a cached "not found"), or the key holds a link. |
| `NotFoundTtl` or `LinkTtl` | 30 seconds for "not found", 1 hour for a link. See *Negative caching* above. |
| `redis.IsConnected` and the caught `RedisException`s | If Redis is down, redirects keep working from SQL. `IsConnected` is checked first because a Redis command against a dead connection only fails after a timeout of several seconds. Without the check, every redirect would wait for that timeout twice. |
| `Activity.Current?.SetTag("shortly.cache", …)` | An `Activity` is .NET's name for a **span** in a trace ([module 5](05-admin-api.md)). `Activity.Current` is the span of the HTTP request being handled. The line adds your own attribute to it: `hit`, `miss` or `unavailable`. You look for it in the dashboard in 6.10. |
| `AsNoTracking()` and `Select(…)` | Read-only query that fetches two columns instead of the whole row. |

Two known limits, both acceptable here:

- **A narrow race.** If the Admin API changes a link between this class's SQL read and its Redis write, the old URL gets cached. The 1-hour TTL limits how long it can live.
- **No stampede protection.** When a popular link isn't cached, several simultaneous requests each query SQL once. They all read the same row through a unique index, which is cheap.

## 6.4 The controller

The `Controllers` folder of the Redirect API has been empty since module 1 removed the template's `WeatherForecastController.cs`, so it may not exist on disk. Create the folder `Shortly.Redirect.Api/Controllers` if it's missing.

Create `Shortly.Redirect.Api/Controllers/RedirectController.cs`:

```csharp
using System.Text.RegularExpressions;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Shortly.Data.Entities;
using Shortly.Redirect.Api.Redirects;

namespace Shortly.Redirect.Api.Controllers;

[ApiController]
[AllowAnonymous]
public sealed partial class RedirectController(LinkResolver resolver) : ControllerBase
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

        // Module 7 records the click here.

        // 302, not 301: browsers cache a 301 forever and would skip this endpoint next time.
        Response.Headers.CacheControl = "no-store";
        return Redirect(link.TargetUrl);
    }

    [GeneratedRegex("^[A-Za-z0-9_-]+$")]
    private static partial Regex CodeFormat();
}
```

What matters here:

- **`Redirect(url)` returns `302 Found`.** `RedirectPermanent(url)` would return `301`. Together with `Cache-Control: no-store` this is the *302, not 301* decision from the Concepts section.
- **`[HttpGet("{code}")]` at the root.** The route is a single parameter, so it matches `/anything`. Routes with literal segments win over parameters, which is why `/health`, `/alive` and `/openapi/v1.json` still reach their own endpoints. It is also why the Admin API refuses those words as aliases (module 5).
- **Codes that can't exist never reach Redis or SQL.** Generated codes are letters and digits, and aliases add `-` and `_`. A browser asking for `/favicon.ico` gets its `404` from the first `if`, without any lookup. The maximum length comes from `ShortLink.CodeMaxLength`, so the limit is defined in one place.
- **`[AllowAnonymous]`** states that this endpoint must stay open, also after module 9 adds authentication to the Admin API.
- **No URL validation here.** Target URLs were checked when the link was created (module 5).

## 6.5 `Program.cs`

Replace the content of `Shortly.Redirect.Api/Program.cs` with:

```csharp
using Shortly.Data;
using Shortly.Redirect.Api.Redirects;

var builder = WebApplication.CreateBuilder(args);

builder.AddServiceDefaults();

// SQL Server via EF Core and Redis, both configured from the AppHost references.
builder.AddSqlServerDbContext<ShortlyDbContext>("shortlydb");
builder.AddRedisClient("redis");

builder.Services.Configure<RedirectCacheOptions>(builder.Configuration.GetSection(RedirectCacheOptions.SectionName));
builder.Services.AddScoped<LinkResolver>();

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

Compared with the file from module 1 this adds the two `using` lines, the block from `// SQL Server via EF Core…` to `AddScoped<LinkResolver>()`, and `AddProblemDetails()`.

- **`AddSqlServerDbContext<ShortlyDbContext>("shortlydb")` and `AddRedisClient("redis")`** are the same two calls as in the Admin API. The names are the resource names from the AppHost: `WithReference(db)` and `WithReference(redis)` hand the connection strings to this process as environment variables, and the client integrations read them by name. Besides the client itself, each call also registers a **health check** and tracing for its resource. You see both later in this module.
- **`LinkResolver` is scoped** because it uses the scoped `ShortlyDbContext`. `AddSqlServerDbContext` registers the context with pooling, so a request reuses a context instance instead of building a new one, which matters on a path this hot.
- **`AddProblemDetails()`** registers the standard problem-details service, so errors are returned as JSON in the same `application/problem+json` format as in the Admin API.

## 6.6 The `.http` file

The template's `.http` file calls endpoints that no longer matter. Replace the content of `Shortly.Redirect.Api/Shortly.Redirect.Api.http` with the following, and then fix the port in the first line:

```http
@Shortly.Redirect.Api_HostAddress = https://localhost:<port>

### Follow the seeded link (302 to https://aspire.dev)
# @no-redirect
GET {{Shortly.Redirect.Api_HostAddress}}/aspire

### Unknown code (404)
GET {{Shortly.Redirect.Api_HostAddress}}/does-not-exist

### Health (SQL + Redis)
GET {{Shortly.Redirect.Api_HostAddress}}/health
```

For the first line, open `Shortly.Redirect.Api/Properties/launchSettings.json`, find the profile named `https`, and look at its `applicationUrl`. It holds two addresses separated by `;`. Copy the one that starts with `https://` and use it in place of `https://localhost:<port>`. The first line then looks like `@Shortly.Redirect.Api_HostAddress = https://localhost:7208`, with your own port.

> **Why https:** Aspire starts the API with its `https` launch profile, and `app.UseHttpsRedirection()` answers every request to the `http` address with `307 Temporary Redirect` to the `https` address. In this module you want to look at the application's own redirect, not at that one.

`# @no-redirect` is an instruction to the VS Code REST Client extension: show the `302` response itself and don't follow it. The link `aspire` exists because the migration service seeded it in module 4.

## 6.7 Build and run

In the `Shortly` folder:

```powershell
dotnet build Shortly.sln
```

✅ **Checkpoint:** `Build succeeded.` with `0 Warning(s)` and `0 Error(s)`.

Start the app as in the earlier modules, and leave this terminal open:

```powershell
aspire run
```

Open the dashboard with the link that `aspire run` prints. On its start page, which lists all resources, wait until `redirect-api` and `admin-api` show **Running**.

As in module 5, open a **second terminal** in the `Shortly` folder for commands, and store the Redirect API's address in a variable. Use the same `https` address as in the first line of the `.http` file (it is also the link on the `redirect-api` row in the dashboard). Replace `<port>` with your port:

```powershell
$redirect = "https://localhost:<port>"
```

The variable lives as long as that terminal is open.

## 6.8 Follow a link

Open `Shortly.Redirect.Api/Shortly.Redirect.Api.http` and send the three requests, one at a time (**Send Request** above each request in VS Code).

✅ **Checkpoint:**

| Request | Expected response |
|---|---|
| Follow the seeded link | `HTTP/1.1 302 Found` with the headers `Location: https://aspire.dev` and `Cache-Control: no-store`, and no body |
| Unknown code | `HTTP/1.1 404 Not Found` with a small JSON body that has `"title": "Not Found"` and `"status": 404` |
| Health | `HTTP/1.1 200 OK` with the body `Healthy` |

> **Note:** Not every `.http` client understands `# @no-redirect`. If your editor follows the redirect anyway, you get `200 OK` and the HTML of aspire.dev. Use the `curl.exe` command below to see the `302`.

The same first request from the second terminal:

```powershell
curl.exe -i "$redirect/aspire"
```

```text
HTTP/1.1 302 Found
Content-Length: 0
Date: Sun, 06 Dec 2026 11:29:32 GMT
Server: Kestrel
Cache-Control: no-store
Location: https://aspire.dev
```

`curl.exe` doesn't follow redirects unless you ask it to, so it shows exactly what the Redirect API answered. A browser does follow them: open `https://localhost:<port>/aspire` (your Redirect API address plus `/aspire`) in a browser and you land on aspire.dev.

Two more things worth trying in the second terminal. This command prints only the status code:

```powershell
curl.exe -s -o NUL -w "%{http_code}`n" "$redirect/ASPIRE"
curl.exe -s -o NUL -w "%{http_code}`n" "$redirect/favicon.ico"
```

✅ **Checkpoint:** `404` and `404`. Codes are case-sensitive (the binary collation from module 3), so `ASPIRE` is not `aspire`. And `favicon.ico` contains a dot, so the controller rejects it before any lookup.

## 6.9 Look at the cache with `redis-cli`

The redirect you just made should have left an entry in Redis. In [module 5](05-admin-api.md) you looked into the Redis container by running `redis-cli` once per command. This module and the next ask Redis many small questions, so this time you open `redis-cli` as an interactive prompt and leave it open.

Open a **third terminal**. Find the Redis container, as in module 5, and start `redis-cli` in it:

```powershell
$redis = docker ps --filter "name=redis-" --format "{{.Names}}"
docker exec -it $redis sh -c 'REDISCLI_AUTH=$REDIS_PASSWORD redis-cli -p 6380'
```

✅ **Checkpoint:** the prompt changes to `127.0.0.1:6380>`. Type `PING` and press Enter; Redis answers `PONG`.

The course calls this **the Redis prompt** from here on. The command is the one from module 5 (section 5.17 explains its parts: the single quotes, `REDIS_PASSWORD`, port 6380), with two differences:

- `-it` connects your keyboard and screen to the program in the container, which an interactive program needs.
- There is no Redis command at the end, so `redis-cli` asks you for commands instead of running one and exiting.

Leave the prompt with `exit` when you no longer need it.

> **Note:** If `docker exec` complains about the container name, `$redis` is empty or holds more than one name. Type `$redis` to see it. Module 5, section 5.17, shows how to pick the right container when there are several.

> **Note:** If your terminal can't run interactive programs, keep using the form from module 5: one Redis command per `docker exec`, without `-it`, with the Redis command at the end:
>
> ```powershell
> docker exec $redis sh -c 'REDISCLI_AUTH=$REDIS_PASSWORD redis-cli -p 6380 --no-raw GET shortly:link:aspire'
> ```
>
> `--no-raw` makes `redis-cli` format its answers the way the prompt does: `(integer) 1`, `(nil)`, strings in quotes. Every Redis command in this module and the next works both ways.

Now look at the cached link. At the Redis prompt:

```text
GET shortly:link:aspire
TTL shortly:link:aspire
```

✅ **Checkpoint:**

```text
"{\"Id\":1,\"TargetUrl\":\"https://aspire.dev\"}"
(integer) 3412
```

The first line is the JSON that `LinkResolver` stored (`redis-cli` shows it as a quoted string, so the inner quotes are escaped with `\`). The second is the remaining time to live in seconds: 3600 at the start, counting down.

Now the negative cache. Send the **Unknown code** request from the `.http` file again, and within 30 seconds run this at the Redis prompt:

```text
GET shortly:link:does-not-exist
TTL shortly:link:does-not-exist
```

✅ **Checkpoint:** `"null"` and a number of 30 or less. Wait until 30 seconds have passed and run both commands again: now you get `(nil)` and `(integer) -2`. `(nil)` is how `redis-cli` shows "no such key", and `-2` is the TTL of a key that doesn't exist. Redis removed the entry by itself.

Note the difference between `"null"` (a key that holds the text `null`: a cached "not found") and `(nil)` (no key: a cache miss).

## 6.10 Compare two traces: a miss and a hit

Reading the code tells you what *should* happen on a miss and on a hit. A trace shows what *did* happen. [Module 5](05-admin-api.md) introduced traces; here you put two of them side by side.

Make one miss and one hit:

1. At the Redis prompt, delete the cached link, as the Admin API would:

   ```text
   DEL shortly:link:aspire
   ```

   It answers `(integer) 1`: one key deleted.

2. Send the **Follow the seeded link** request from the `.http` file **twice**.

In the dashboard, open **Traces** and click `redirect-api` in the resource list on the left, so that only its traces are listed. The list is sorted by time with the newest at the bottom. Look at the last two rows named `redirect-api: GET {code}` and compare their **Spans** column:

| Request | Spans column |
|---|---|
| First (miss) | `redirect-api (4)` `redis (2)` `shortlydb (1)` |
| Second (hit) | `redirect-api (2)` `redis (1)` |

> **Note:** The column shows only as many resources as fit in its width. Unless your browser window is very wide, the miss row reads `redirect-api (4)` `redis (2)` `+1`. The `+1` stands for one more resource that didn't fit, here `shortlydb (1)`. What tells the two rows apart is then the `+1` and the higher counts; the trace you open below shows every span.

> **Note:** If a row shows fewer `redis` spans than this, wait ten seconds. Redis spans reach the dashboard in batches, as you saw in module 5.

`redirect-api (4)` means four spans were produced by the Redirect API. `redis (2)` and `shortlydb (1)` say how many of them were calls to Redis and to the database.

Click the first of the two rows to open the trace.

![The trace of a cache miss: GET {code} with a Redis GET, a SQL SELECT and a Redis SETEX below it](images/m06-trace-cache-miss.png)

✅ **Checkpoint:** the miss has four rows:

| Row | What it is |
|---|---|
| `GET {code}` | The HTTP request, from start to end. All other spans happen inside it. |
| `DATA redis GET` | Step 1 of `LinkResolver`: ask Redis. The key wasn't there. |
| `SELECT [ShortLinks]` | Step 2: the SQL query. |
| `DATA redis SETEX` | Step 3: store the answer. `SETEX` is the Redis command "set with expiry". |

Click the `GET {code}` row. The span's details open on the right. In the list of attributes, find `shortly.cache` with the value `miss`: that is the tag `LinkResolver` set with `Activity.Current?.SetTag`. The same list has `http.response.status_code` `302` and `url.path` `/aspire`.

Go back with the **Traces** button above the trace and open the last row.

![The trace of a cache hit: GET {code} with only a Redis GET below it](images/m06-trace-cache-hit.png)

✅ **Checkpoint:** the hit has two rows, `GET {code}` and `DATA redis GET`, and `shortly.cache` is `hit`. There is no SQL span: this redirect never touched the database.

Compare the durations of the two `GET {code}` spans. The exact numbers depend on your machine (on the machine this course was written on, about 10 ms for the miss and 3 ms for the hit). The very first request after the application starts is much slower, up to several seconds, because EF Core builds its model and opens its first database connection. That is start-up cost, not what a miss normally costs.

Where do these spans come from? You wrote no tracing code except the one `SetTag` line:

- `GET {code}` comes from the ASP.NET Core instrumentation that `AddServiceDefaults()` turns on.
- The Redis and SQL spans come from the two client integrations you added in 6.1.
- All of them are sent to the dashboard because the AppHost gives every project the address of the dashboard's OpenTelemetry endpoint ([module 5](05-admin-api.md)).

> **Note:** The list also contains traces named `redirect-api: PING`. Those are the health checks behind your `/health` requests, the same as you saw for the Admin API in module 5.

## 6.11 The two APIs together

Module 5 made the Admin API delete a link's Redis key on every change. Now there is a reader of that key, so you can watch the two applications cooperate through Redis.

In the second terminal, store the Admin API's `https` address too (the link on the `admin-api` row in the dashboard), and create a link to experiment with:

```powershell
$admin = "https://localhost:<port>"
Invoke-RestMethod -Method Post "$admin/api/links" -ContentType "application/json" -Body '{"targetUrl":"https://angular.dev","alias":"cache-demo"}'
```

✅ **Checkpoint:** the new link is printed. Note its `id`; the commands below call it `<id>`.

```text
id            : 3
code          : cache-demo
targetUrl     : https://angular.dev
isCustomAlias : True
createdAt     : 2026-12-06 11:34:34
clickCount    : 0
```

The `3` is only an example. Your `id` is most likely higher, because the database numbers links in the order they were created and never reuses the number of a deleted link. If you did the optional exercise in module 5, it can be far higher, for example `61`. Use the number from your own output wherever a command below says `<id>`. Your `createdAt` differs too, and the date format follows your Windows settings.

Follow the link, so that it gets cached. This form of the command prints the status code and the redirect target:

```powershell
curl.exe -s -o NUL -w "%{http_code} %{redirect_url}`n" "$redirect/cache-demo"
```

✅ **Checkpoint:** `302 https://angular.dev/`. (`curl.exe` prints the target with a `/` at the end; the `Location` header itself is exactly the stored URL.) At the Redis prompt, `GET shortly:link:cache-demo` now shows the cached JSON.

Change the target URL through the Admin API. Replace `<id>` with your id:

```powershell
Invoke-RestMethod -Method Put "$admin/api/links/<id>" -ContentType "application/json" -Body '{"targetUrl":"https://angular.dev/overview"}'
```

At the Redis prompt, look at the key again:

```text
GET shortly:link:cache-demo
```

✅ **Checkpoint:** `(nil)`. The Admin API deleted the key. Follow the link again with the same `curl.exe` command as before: it prints `302 https://angular.dev/overview`. That request was a cache miss, read the new URL from SQL and cached it, so `GET shortly:link:cache-demo` now shows the new JSON.

If you want to see the other side of it, open **Structured logs** in the dashboard, click `admin-api` in the resource list and find the message `Cache invalidated for cache-demo (key existed: True)`.

## 6.12 Stop Redis from the dashboard

`LinkResolver` claims that redirects keep working when Redis is down. In development with Aspire you can test such a claim in a few clicks, because the dashboard can stop and start each resource on its own. These actions are called **resource commands**.

### Stop Redis

In the dashboard, go to the start page with the full resource list: click the house icon at the top left, or **All resources** at the top of the resource list. On the `redis` row, click the **…** button at the right end of the row and choose **Stop**. The square button next to it, **Stop resource**, does the same.

![The actions menu of the redis resource with the Stop command](images/m06-redis-actions-menu.png)

After a few seconds the row changes.

![The resource list with redis Exited and both APIs still Running](images/m06-resources-redis-stopped.png)

✅ **Checkpoint:**

- `redis` shows **Exited** with a red dot. Aspire stopped the container; `docker ps` no longer lists it.
- `admin-api` and `redirect-api` still show **Running** with a green dot.
- After a few more seconds a red number appears next to each API. It counts **error log entries you haven't looked at**. Click the number next to `redirect-api`: the **Structured logs** page opens, filtered to errors, and shows messages from the Redis client such as `It was not possible to connect to the redis server(s) … ConnectTimeout`. The client keeps trying to reconnect, and logs every failed attempt.

The Redis prompt in your third terminal has closed, because its container stopped.

> **Why the APIs stay Running:** `WaitFor(redis)` in the AppHost only orders the *start*: don't start the API until Redis is ready. It does not stop or restart the API when Redis goes away later. What happens then is up to the application's own code.

### Redirects still work

Send the **Follow the seeded link** request from the `.http` file.

✅ **Checkpoint:** still `302 Found` with `Location: https://aspire.dev`, and without a noticeable delay.

Open **Traces**, click `redirect-api`, and open the newest `redirect-api: GET {code}` trace.

✅ **Checkpoint:** two rows, `GET {code}` and `SELECT [ShortLinks]`, and no Redis span at all. Click `GET {code}`: the attribute `shortly.cache` is `unavailable`. `redis.IsConnected` was false, so `LinkResolver` skipped both the read and the write and went straight to SQL.

### State in the dashboard, health in the application

Now send the **Health (SQL + Redis)** request.

✅ **Checkpoint:** after about 5 seconds, `HTTP/1.1 503 Service Unavailable` with the body `Unhealthy`.

Compare with the liveness endpoint, in the second terminal:

```powershell
curl.exe -s -w " (%{http_code})`n" "$redirect/alive"
```

✅ **Checkpoint:** `Healthy (200)`, at once.

So the application reports that it is unhealthy, while the dashboard shows `redirect-api` as **Running** (and, if you click the resource, **Health state: Healthy**). Both are right, because they answer different questions:

| | Where it comes from | What it says now |
|---|---|---|
| **State** in the dashboard | The AppHost watches the *process* (or the container). | The process is running. |
| **Health state** in the dashboard | Health checks that the *AppHost* runs for a resource. `redis` has one (`redis_check`), which is how `WaitFor(redis)` knows when Redis is ready. Your API projects have none, so "running" counts as healthy. | Healthy. |
| `/health` on the API | The application's own health checks, exposed by `MapDefaultEndpoints()` from ServiceDefaults ([module 1](01-scaffold-the-solution.md)). `AddSqlServerDbContext` and `AddRedisClient` each added a check for their resource. | Unhealthy: the Redis check fails (it waits about 5 seconds for an answer first). |
| `/alive` on the API | Only the checks tagged `live`, which is just the `self` check from ServiceDefaults. | Healthy: the process responds. |

These are the two kinds of health checks from [module 4](04-migration-service.md#two-kinds-of-health-checks), and now you have seen them disagree.

`/health` and `/alive` exist for whatever runs the application in production. A load balancer or a container orchestrator calls them to decide whether to send traffic to an instance (`/health`) and whether to restart it (`/alive`). The AppHost doesn't call them unless you ask it to, with `WithHttpHealthCheck` on the resource. Shortly's APIs don't do that.

> **Note:** Whether a missing cache should make the Redirect API report "unhealthy" is a design decision. The API still answers every redirect, only slower. The health check comes with the Redis client integration by default, and the course leaves it on.

### Start Redis again

Go back to the dashboard's start page (the house icon at the top left). If a resource is still selected there, because you clicked `redirect-api` to look at its health state, its resource details fill the right side of the page and the buttons on the rows can't be clicked. Close the details first: press `Esc`, or select **All resources** at the top of the resource list. The list is then full width again, with the buttons at the right end of every row.

In the full resource list, click the **Start resource** button (the triangle) on the `redis` row, or choose **Start** in the **…** menu.

✅ **Checkpoint:** within a few seconds `redis` shows **Running** again. Then:

- Send the **Health** request: `200 OK`, `Healthy`. Nobody restarted the API. The Redis client reconnected by itself.
- Send **Follow the seeded link** and open its trace: there is a `DATA redis GET` span again, and `shortly.cache` is `hit` or `miss`. (It can be a hit straight away: Redis saves its data to the volume you gave it in module 2, so cached links can survive a restart.)

Open the Redis prompt again in the third terminal with the same `docker exec -it …` command as in 6.9 (press the up arrow).

### What made this work

Three things, and it is worth knowing which is which:

1. **Your code.** `LinkResolver` checks `redis.IsConnected`, catches `RedisException` and falls back to SQL.
2. **The client libraries.** The Redis client reconnects in the background, without help. The Aspire SQL Server integration turns on EF Core's automatic retries for short connection failures.
3. **ServiceDefaults.** It gave you the `/health` and `/alive` endpoints and the telemetry that let you watch all of this. It also adds *resilience* (retries, timeouts and a circuit breaker) to every outgoing `HttpClient` call, with `AddStandardResilienceHandler()`. The Redirect API makes no outgoing HTTP calls, so that part played no role here.

Stop the app with `Ctrl+C` in the terminal where `aspire run` is running. Leave the Redis prompt with `exit` if it's still open.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `dotnet build` fails with `MSB3027` or `MSB3021` (file is locked) | The app is still running and holds the files. | Stop `aspire run` with `Ctrl+C`, then build again. |
| A request returns `307 Temporary Redirect` to `https://localhost:…` | You used the `http` address. `UseHttpsRedirection()` sends it to HTTPS first. | Use the `https` address, in the `.http` file and in `$redirect`. |
| `curl.exe` prints `000`, or an error about the certificate | The HTTPS development certificate isn't trusted. | Run `dotnet dev-certs https --trust` (see [the introduction](00-introduction.md)). |
| `curl.exe` says `URL rejected` | `$redirect` is empty: you are in a different terminal than the one where you set it. | Set `$redirect` (and `$admin`) again in this terminal. |
| A redirect returns `301` | The controller calls `RedirectPermanent`. | Use `Redirect` (302). A browser that already cached the 301 keeps using it; clear its cache. |
| Every code returns `404`, including `aspire` | The seed link is missing, or the controller isn't found. | Check **Console logs** → `migrations` for `Seeded development data.` or `Seed skipped`. Check that `RedirectController.cs` is in `Shortly.Redirect.Api/Controllers` and the class is `public`. |
| `/health` returns `404` | `app.MapDefaultEndpoints()` is missing in `Program.cs`. | Compare `Program.cs` with 6.5. |
| `redis-cli` answers `NOAUTH Authentication required.` | The `sh -c` text is in double quotes, so PowerShell replaced `$REDIS_PASSWORD` with nothing. | Use single quotes around the `sh -c` text, exactly as in 6.9. |
| `docker exec` prints `invalid container name or ID: value is empty` | `$redis` isn't set in this terminal. | Run the `$redis = …` line from 6.9 again. |
| `redis-cli` prints `I/O error` or `Connection reset by peer` | It connected to port `6379`, which expects TLS. | Add `-p 6380`. |
| `docker exec -it` fails with a message about a TTY or a terminal, such as `cannot attach stdin to a TTY-enabled container because stdin is not a terminal` or `the input device is not a TTY` (the wording depends on the Docker version) | The terminal isn't interactive. | Use the one-command form from the note in 6.9. |
| `docker exec` says the container `is not running` | Redis is stopped (6.12). | Start `redis` from the dashboard. |
| A changed link still redirects to the old URL | The Redis key wasn't deleted, for example because the link was changed directly in SQL. | Change links through the Admin API. To repair it by hand: `DEL shortly:link:<code>` at the Redis prompt. |
| `redirect-api` stays **Waiting** after `aspire run` | It waits for `migrations` to finish and for Redis to be healthy. | Look at the `migrations` and `redis` rows first; see [module 4](04-migration-service.md). If you stopped Redis in 6.12 and never started it, start it. |
| `Invoke-RestMethod … cache-demo` answers `Alias already taken` | You created the link before. | List your links with `Invoke-RestMethod "$admin/api/links" \| Format-Table id, code, targetUrl` and use the id shown there. |

## Recap

You built the Redirect API:

- `GET /{code}` answers `302 Found` with `Cache-Control: no-store`, or `404`.
- `LinkResolver` does cache-aside: Redis first, SQL on a miss, then it caches the answer for 1 hour, or "not found" for 30 seconds.
- Codes that can't exist are rejected without any lookup, and a Redis outage only makes redirects slower.

And you learned to investigate a running system with the tools Aspire and Docker give you:

- Two traces side by side showed the difference between a miss (Redis, SQL, Redis) and a hit (Redis only), and your own `shortly.cache` attribute labelled them.
- An interactive `redis-cli` prompt, opened with `docker exec -it`, let you read the cache inside the container.
- The dashboard's **Stop** and **Start** commands let you take one dependency away and watch the application cope.
- **Running** in the dashboard is about the process. `/health` is the application's own verdict, and the two can disagree.

## Check your understanding

1. A colleague suggests answering with `301 Moved Permanently` because "it's faster for the user the second time". What would Shortly lose?

   <details><summary>Answer</summary>

   Browsers cache a `301` and go straight to the target next time, without asking the Redirect API. Shortly could no longer count repeat clicks (module 7), and changing or deleting a link would have no effect for anyone who had clicked it before. That is why the API answers `302` and adds `Cache-Control: no-store`.

   </details>

2. At the Redis prompt, `GET shortly:link:abc` answers `"null"` at one moment and `(nil)` half a minute later. What is the difference, and what does the Redirect API do in each case?

   <details><summary>Answer</summary>

   `"null"` is a key that exists and holds the text `null`: a cached "this code doesn't exist". The API answers `404` without asking SQL. `(nil)` means there is no key, which is a cache miss: the API queries SQL and caches the result. The entry disappeared because "not found" is cached for only 30 seconds.

   </details>

3. In the trace of a redirect you see `GET {code}`, `DATA redis GET`, `SELECT [ShortLinks]` and `DATA redis SETEX`. What happened, and what will the trace of the next request for the same code look like?

   <details><summary>Answer</summary>

   It was a cache miss: Redis had no entry, so the API read the link from SQL and stored it in Redis with an expiry time. The next request is a hit and has only `GET {code}` and `DATA redis GET`, unless the Admin API deleted the key in between or the TTL ran out.

   </details>

4. You stopped Redis from the dashboard. `redirect-api` kept showing **Running**, but its `/health` endpoint answered `503 Unhealthy`. Why don't they agree?

   <details><summary>Answer</summary>

   They measure different things. **Running** means the AppHost sees the process running. `/health` runs the application's own health checks, and the check that the Redis client integration registered fails when Redis is unreachable. The AppHost doesn't call `/health` for the API projects, so the dashboard doesn't show that result.

   </details>

5. The AppHost says `.WaitFor(redis)` for `redirect-api`. Does that protect the Redirect API when Redis stops while the system is running?

   <details><summary>Answer</summary>

   No. `WaitFor` only controls start order: the API isn't started until Redis is ready. If Redis fails later, nothing is stopped or restarted. The application has to handle it itself, which `LinkResolver` does by checking `redis.IsConnected`, catching `RedisException` and reading from SQL.

   </details>

## Commit

Make sure the app is stopped, then in the `Shortly` folder:

```powershell
git add Shortly.Redirect.Api
git status
git commit -m "Redirect API: GET /{code} with Redis cache-aside, cached not-found, 302 redirects"
```

`git status` should list six files under `Shortly.Redirect.Api`: `Program.cs`, the `.csproj`, the `.http` file, `Controllers/RedirectController.cs`, `Redirects/LinkResolver.cs` and `Redirects/RedirectCacheOptions.cs`.

---

Next: [Module 7: Click analytics](07-click-analytics.md)
