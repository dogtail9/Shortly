# Module 4: Migration service

> **Time:** about 45 minutes (plus 15 for the optional exercise) · **You need:** Module 3 finished

## What you'll learn

- The difference between a hosting integration and a client integration, and what the client integration `AddSqlServerDbContext` adds on top of a plain EF Core registration
- The pattern "a worker that migrates, seeds and exits", and why Shortly uses it instead of migrating when an API starts
- The difference between `WaitFor` and `WaitForCompletion`
- What the resource states **Waiting**, **Running**, **Finished** and **Failed to start** mean in the dashboard
- The two kinds of health checks in an Aspire application
- How to read the console logs and the trace of a resource that has already exited

## Where you are

Module 3 gave you the `InitialCreate` migration in `Shortly.Data`. Nothing applies it yet: the database `shortlydb` exists in the SQL Server container, but it is empty. `Shortly.MigrationService` is still the worker from the project template, which logs a line every second and never stops.

If `aspire run` is still running in a terminal, stop it with `Ctrl+C`.

Check your starting point. In the `Shortly` folder:

```powershell
git status --short
dotnet ef migrations list --project Shortly.Data --no-connect
```

The first command prints nothing. The second ends with your migration, `<timestamp>_InitialCreate`, and the expected note `Pending status not shown...`.

Docker Desktop must be running.

## Concepts

### Hosting integration and client integration

[Module 0](00-introduction.md) introduced the two kinds of Aspire integration, and in [module 2](02-model-the-apphost.md) you used the first kind. This module uses the second kind for the first time. For SQL Server the pair looks like this:

| | Hosting integration | Client integration |
|---|---|---|
| NuGet package | `Aspire.Hosting.SqlServer` | `Aspire.Microsoft.EntityFrameworkCore.SqlServer` |
| Goes into | The AppHost | Every service that uses the database |
| Gives you | `AddSqlServer`, `AddDatabase` | `AddSqlServerDbContext<TContext>` |
| Its job | **Provide** the resource: run the container, generate the password, create the database, hand out the connection string | **Consume** the resource: read the connection string and register a `DbContext` that is ready for a distributed system |

The two halves never reference each other. They meet at one thing: the **name** of the resource. The AppHost says `sql.AddDatabase("shortlydb")`, the service says `AddSqlServerDbContext<ShortlyDbContext>("shortlydb")`, and the connection string travels between them as the environment variable `ConnectionStrings__shortlydb` (see [module 3](03-data-layer.md#where-the-connection-string-comes-from)).

A client integration is optional. It is a convenience package, and you could write what it does yourself. The next section shows what you would have to write.

### What `AddSqlServerDbContext` adds

Without Aspire you would register the context like this (for comparison only, don't type it):

```csharp
builder.Services.AddDbContext<ShortlyDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("shortlydb")));
```

`builder.AddSqlServerDbContext<ShortlyDbContext>("shortlydb")` does the same registration and adds four things:

| Addition | What it means |
|---|---|
| **Connection string by name** | It looks up `ConnectionStrings:shortlydb` in configuration. If the value is missing, it fails with a message that names the key it looked for. You will see that message in step 4.4. |
| **Retries** | It switches on EF Core's retrying execution strategy for SQL Server (up to 6 attempts by default). A connection that drops for a moment, or a database that is still starting, doesn't crash the service. In a system of containers that start in parallel, this matters. |
| **Health check** | It registers a health check named `ShortlyDbContext` that tests whether the database can be reached. See [Two kinds of health checks](#two-kinds-of-health-checks) below. |
| **Telemetry** | It switches on OpenTelemetry tracing and metrics for database calls. Every SQL command becomes a **span** (one timed operation inside a trace), and the dashboard can show it. You will see those spans in step 4.8. |

You can adjust each addition through settings, either in code or in configuration under `Aspire:Microsoft:EntityFrameworkCore:SqlServer`. Shortly uses the defaults.

### A worker that migrates, seeds and exits

Something has to apply the migrations to `shortlydb`. The common shortcut is to call `Database.Migrate()` when the API starts. Shortly doesn't do that, for three reasons:

- **More than one copy.** In [module 11](11-deploy-with-docker-compose.md) the Redirect API runs as several copies at the same time. If every copy migrates when it starts, they all try to change the schema at once.
- **One responsibility.** An API that serves traffic shouldn't need permission to create and drop tables. With a separate migrator, a production setup can give those rights to the migrator alone. (Shortly's development setup uses the `sa` login everywhere, but the design leaves that door open.)
- **A clear failure.** If a migration fails, you want one process that stops with an error, not an API that is half started.

So Shortly has a dedicated program, `Shortly.MigrationService`. It is a .NET worker service that:

1. gets a `ShortlyDbContext` from the client integration,
2. applies all pending migrations,
3. in the Development environment, inserts one demo link if the table is empty (this is called **seeding**),
4. **stops itself**, with exit code `0` if everything worked and `1` if anything failed.

The **exit code** is the number every process hands back to whoever started it when it ends. By convention `0` means success and anything else means failure. Here the AppHost started the process, and the AppHost reads the exit code.

This "run once, then exit" shape is common in container systems, also outside Aspire. Kubernetes, for example, calls it a Job or an init container.

> **Note:** Aspire also has a hosting integration, `Aspire.Hosting.EntityFrameworkCore`, that can apply migrations from the AppHost itself. For Aspire 17 it exists only as a preview package, so this course uses the worker pattern, which Aspire documents in [Apply EF Core migrations in Aspire](https://aspire.dev/integrations/databases/efcore/migrations/) and which needs only stable packages.

### `WaitFor` and `WaitForCompletion`

In module 2 you used `WaitFor`. There is a second method for resources that are supposed to end:

| In the AppHost | The dependent resource starts when... | Use it for |
|---|---|---|
| `.WaitFor(x)` | `x` is **running and healthy** | Things that keep running: databases, caches, APIs |
| `.WaitForCompletion(x)` | `x` has **exited with exit code 0** | Things that do a job and end: migrations, installers, seeders |

If `x` exits with another exit code, a resource that uses `WaitForCompletion(x)` is not started at all.

You already have a resource of the second kind. `web-installer` runs `npm install` for the Angular app and exits, and `web` only starts after that. The Aspire JavaScript integration set that up for you. In this module you set it up yourself for the migration service.

After this module the startup order of Shortly is:

```text
sql ──► shortlydb ──► migrations ──(exit code 0)──┬──► redirect-api
                      runs, then exits            │
                                                  └──► admin-api ──► web

redis ────────────────────────────────────────────────► admin-api, redirect-api
keycloak ─────────────────────────────────────────────► admin-api
web-installer ──(exit code 0)─────────────────────────► web
```

### Resource states

Until now every resource in your dashboard was simply Running. From this module on you will see more states:

| State in the dashboard | In `aspire describe` | Meaning |
|---|---|---|
| **Waiting** | `Waiting` | Not started yet. Something it waits for (`WaitFor` or `WaitForCompletion`) isn't ready. |
| **Running** | `Running` | The process or container is running. |
| **Finished** | `Finished (exit code: N)` | The process has exited. The exit code tells you whether that is good news. For `migrations`, Finished with exit code 0 is the normal, healthy end state. |
| **Failed to start** | `FailedToStart` | The AppHost gave up on starting it, for example because a resource it waits for finished with the wrong exit code. |

A resource that is Finished isn't gone. Its row stays in the dashboard, with its console logs and its telemetry, for as long as the AppHost runs.

### Two kinds of health checks

The word "healthy" has come up twice now, and it means two different things.

1. **Resource health checks in the AppHost.** Hosting integrations register these. For example, `sql` has a check named `sql_check` that passes when SQL Server accepts connections, and `shortlydb` has `shortlydb_check`. The AppHost runs them, the dashboard shows them in the **Health checks** panel of the resource, and `WaitFor` uses them: `migrations` has `.WaitFor(db)`, so it starts only when `shortlydb` is Running **and** its health checks pass. A SQL Server container is "running" several seconds before it can answer a query, so without this, the migration service would start too early.
2. **Health checks inside a service.** ServiceDefaults registers these ([module 1](01-scaffold-the-solution.md)), and client integrations add to them. They answer the question "can this service do its work right now?" and a web application publishes the answer on its `/health` endpoint. `AddSqlServerDbContext` adds a check named `ShortlyDbContext` to this set.

The migration service is a worker without HTTP endpoints, so nobody asks for its health. It reports success or failure through its exit code. The second kind becomes visible in [module 5](05-admin-api.md), where the Admin API uses the same client integration and its `/health` endpoint starts to include the database.

## 4.1 Add the client integration

Add the EF Core SQL Server client integration to the migration service. In the `Shortly` folder:

```powershell
dotnet add Shortly.MigrationService package Aspire.Microsoft.EntityFrameworkCore.SqlServer --version 17.0.1
```

Notice which project gets the package. Hosting integrations went into `Shortly.AppHost` in module 2. A client integration goes into the service that uses the resource. `Shortly.Data` gets nothing: it stays free of Aspire.

> **✅ Checkpoint:** `Shortly.MigrationService/Shortly.MigrationService.csproj` now has this line in its first `ItemGroup`:
>
> ```xml
> <PackageReference Include="Aspire.Microsoft.EntityFrameworkCore.SqlServer" Version="17.0.1" />
> ```

## 4.2 Register the DbContext

Now use the integration to register `ShortlyDbContext` in the migration service.

Replace the contents of `Shortly.MigrationService/Program.cs` with:

```csharp
using Shortly.Data;
using Shortly.MigrationService;

var builder = Host.CreateApplicationBuilder(args);

builder.AddServiceDefaults();

// Registers ShortlyDbContext with the "shortlydb" connection string from Aspire,
// plus health check, retries and OpenTelemetry for EF Core / SqlClient.
builder.AddSqlServerDbContext<ShortlyDbContext>("shortlydb");

builder.Services.AddHostedService<Worker>();

var host = builder.Build();
host.Run();
```

Compared with the file from module 1, there is one new `using` line and one new statement (with its comment).

- `"shortlydb"` must be exactly the name in the AppHost: `sql.AddDatabase("shortlydb")`. The name is the only link between the two.
- `AddSqlServerDbContext` is an extension method on `builder`, not on `builder.Services`. It needs the whole builder because it touches configuration, services, health checks and telemetry in one call.
- There is no connection string in this project, not in `Program.cs` and not in `appsettings.json`.

> **✅ Checkpoint:** `dotnet build Shortly.MigrationService` ends with `Build succeeded.` and `0 Error(s)`.

## 4.3 Write the worker

Now replace the template's endless loop with the worker that migrates, seeds and exits.

Replace the contents of `Shortly.MigrationService/Worker.cs` with:

```csharp
using System.Diagnostics;
using Microsoft.EntityFrameworkCore;
using Shortly.Data;
using Shortly.Data.Entities;

namespace Shortly.MigrationService;

/// <summary>
/// Applies pending EF Core migrations, seeds development data, then stops the process.
/// The AppHost starts the APIs only after this worker has exited with code 0.
/// </summary>
public class Worker(
    IServiceProvider serviceProvider,
    IHostEnvironment environment,
    IHostApplicationLifetime lifetime,
    ILogger<Worker> logger) : BackgroundService
{
    // Same name as the app, so ServiceDefaults already exports these spans.
    private static readonly ActivitySource ActivitySource = new("Shortly.MigrationService");

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var activity = ActivitySource.StartActivity("Migrating database", ActivityKind.Client);

        try
        {
            using var scope = serviceProvider.CreateScope();
            var db = scope.ServiceProvider.GetRequiredService<ShortlyDbContext>();

            var pending = (await db.Database.GetPendingMigrationsAsync(stoppingToken)).ToList();
            logger.LogInformation("Applying {Count} pending migration(s): {Migrations}", pending.Count, pending);

            await db.Database.MigrateAsync(stoppingToken);

            if (environment.IsDevelopment())
            {
                await SeedAsync(db, stoppingToken);
            }

            logger.LogInformation("Database is up to date.");
        }
        catch (Exception ex)
        {
            activity?.AddException(ex);
            logger.LogError(ex, "Database migration failed.");
            // A non-zero exit code tells Aspire the migration failed,
            // so resources that WaitForCompletion on it never start.
            Environment.ExitCode = 1;
        }

        lifetime.StopApplication();
    }

    private async Task SeedAsync(ShortlyDbContext db, CancellationToken cancellationToken)
    {
        if (await db.ShortLinks.AnyAsync(cancellationToken))
        {
            logger.LogInformation("Seed skipped: ShortLinks already has data.");
            return;
        }

        db.ShortLinks.Add(new ShortLink
        {
            Code = "aspire",
            TargetUrl = "https://aspire.dev",
            IsCustomAlias = true,
            OwnerId = "seed",
            CreatedAt = DateTimeOffset.UtcNow,
        });

        await db.SaveChangesAsync(cancellationToken);
        logger.LogInformation("Seeded development data.");
    }
}
```

The parts that make this a well-behaved Aspire resource:

| Code | Why |
|---|---|
| `lifetime.StopApplication()` | Ends the process when the work is done. A `BackgroundService` normally keeps the host alive forever. Without this line the resource would stay **Running**, and everything that waits for its completion would wait forever. |
| `Environment.ExitCode = 1` in the `catch` | Makes the process end with exit code 1 when anything fails. Without it the process would end with 0 after a failure, and the AppHost would start the APIs against a database with a broken or missing schema. |
| `ActivitySource` and `StartActivity("Migrating database")` | Creates one span around the whole job. In .NET a span is an `Activity`, and an `ActivitySource` is the named object that creates them. ServiceDefaults already exports spans from a source that has the application's name (the line `tracing.AddSource(builder.Environment.ApplicationName)` in `Shortly.ServiceDefaults/Extensions.cs`). The application name of this project is `Shortly.MigrationService`, so the source name matches and no extra setup is needed. |
| `activity?.AddException(ex)` | Attaches the exception to the span, so a failed run shows up as a failed trace in the dashboard. |
| `GetPendingMigrationsAsync` and the log line | Records in the log exactly which migrations this run is about to apply. |
| `environment.IsDevelopment()` | Seeds only in development. The demo link `aspire` → `https://aspire.dev` gives the next modules a known link to test with. The AppHost starts the worker with `DOTNET_ENVIRONMENT=Development`. |

And two plain .NET details:

- A hosted service is a singleton and `ShortlyDbContext` is scoped, so the worker creates its own scope with `CreateScope()`.
- `MigrateAsync` applies the pending migrations in order. Before it starts, it takes a lock in the database, so two migrators that run at the same time can't apply the same migration twice.

> **✅ Checkpoint:** `dotnet build Shortly.MigrationService` ends with `Build succeeded.` and `0 Error(s)`.

## 4.4 Run it without the AppHost and watch it fail

Before you wire the worker into the AppHost, start it on its own. This shows two things from the Concepts section with your own eyes: the connection string really comes from the AppHost, and a failure really produces exit code 1.

In the `Shortly` folder:

```powershell
dotnet run --project Shortly.MigrationService
```

The service starts, fails, and stops by itself after a second or two. In the output you find:

```text
fail: Shortly.MigrationService.Worker[0]
      Database migration failed.
      System.InvalidOperationException: ConnectionString is missing. It should be provided in 'ConnectionStrings:shortlydb' or under the 'ConnectionString' key in 'Aspire:Microsoft:EntityFrameworkCore:SqlServer' ...
```

followed by a stack trace and `Application is shutting down...`. Now print the exit code of the process that just ended:

```powershell
$LASTEXITCODE
```

> **✅ Checkpoint:** The log contains `ConnectionString is missing. It should be provided in 'ConnectionStrings:shortlydb'`, and `$LASTEXITCODE` prints `1`.

Nobody put `ConnectionStrings__shortlydb` into the environment, because the AppHost didn't start this process. The client integration noticed and said which key it wanted. Your `catch` block logged the error and set the exit code, and `StopApplication()` ended the process. That is exactly the behaviour the AppHost will rely on.

> **Note:** The output also contains the line `Hosting environment: Development`. `dotnet run` takes the environment from `Shortly.MigrationService/Properties/launchSettings.json`, so a standalone run counts as development too, and it would seed the demo link if it could reach a database.

## 4.5 Make the APIs wait for the migration to complete

The AppHost already starts `migrations` after the database is healthy. What's missing is the other side: the two APIs must wait until the migration service has **finished**.

Open `Shortly.AppHost/AppHost.cs` and make four small changes in the `.NET services` section:

1. Directly above the line `var migrations = builder.AddDotnetProject("migrations", ...`, add the comment line:

   ```csharp
   // Applies EF Core migrations (and dev seed data), then exits.
   ```

2. Directly above the line `var adminApi = builder.AddDotnetProject("admin-api", ...`, add the comment line:

   ```csharp
   // Both APIs start only after the migration service has exited successfully.
   ```

3. In the `admin-api` block, replace the line `    .WaitFor(db)` with:

   ```csharp
       .WaitForCompletion(migrations)
   ```

4. In the `redirect-api` block, replace the line `    .WaitFor(db)` with the same line:

   ```csharp
       .WaitForCompletion(migrations)
   ```

Do **not** change the `.WaitFor(db)` in the `migrations` block. The migration service itself must still wait for the database.

The section now reads:

```csharp
// ---------------------------------------------------------------------------
// .NET services (path-based registration, Aspire 17)
// ---------------------------------------------------------------------------

// Applies EF Core migrations (and dev seed data), then exits.
var migrations = builder.AddDotnetProject("migrations", "../Shortly.MigrationService/Shortly.MigrationService.csproj")
    .WithReference(db)
    .WaitFor(db);

// Both APIs start only after the migration service has exited successfully.
var adminApi = builder.AddDotnetProject("admin-api", "../Shortly.Admin.Api/Shortly.Admin.Api.csproj")
    .WithReference(db)
    .WithReference(redis)
    .WithReference(keycloak)
    .WaitForCompletion(migrations)
    .WaitFor(redis)
    .WaitFor(keycloak);

var redirectApi = builder.AddDotnetProject("redirect-api", "../Shortly.Redirect.Api/Shortly.Redirect.Api.csproj")
    .WithReference(db)
    .WithReference(redis)
    .WaitForCompletion(migrations)
    .WaitFor(redis)
    .WithExternalHttpEndpoints();
```

Read the two API blocks once more:

- `.WithReference(db)` stays. The APIs will read and write the database in modules 5 and 6, so they still need the connection string. `WithReference` decides **what a resource gets**.
- `.WaitFor(db)` is gone, and nothing is lost: the APIs wait for `migrations`, and `migrations` waits for `db`. `WaitFor` and `WaitForCompletion` decide **when a resource starts**.

> **✅ Checkpoint:** `dotnet build Shortly.sln` ends with `Build succeeded.`, `0 Warning(s)` and `0 Error(s)`.

## 4.6 Run and watch the startup order

Start the system. In the `Shortly` folder:

```powershell
aspire run
```

Open the dashboard link right away and watch the resource list. The order of events is:

1. `sql` and `shortlydb` become Running and healthy. (After module 2 the containers are usually still running, so this takes a moment.)
2. `migrations` is **Running** for a few seconds, then becomes **Finished**. During that time `admin-api` and `redirect-api` show **Waiting**.
3. `redirect-api` starts. `admin-api` starts too, as soon as Keycloak is healthy. `web` starts after `admin-api`.

It goes fast. If you missed the Waiting state, you will find proof of it in the logs in a moment.

![The resource list with migrations in state Finished and both APIs Running](images/m04-resources-migrations-finished.png)

In the picture, and on your screen, notice that `migrations` has a grey dot and the word **Finished** where the other projects have a green dot and **Running**. It has a start button where the others have a stop button. `web-installer` looks the same: it is the other resource that runs once and exits.

> **✅ Checkpoint:** When everything has settled, the resource list shows:
>
> | Resource | State |
> |---|---|
> | `sql`, `shortlydb`, `redis`, `keycloak` | Running |
> | `migrations` | **Finished** |
> | `admin-api`, `redirect-api` | Running |
> | `web-installer` | Finished |
> | `web` | Running |

Click `migrations` in the resource list. The page for a single resource opens, with a **Status** panel:

| Field | Value |
|---|---|
| State | Finished |
| State details | Project is no longer running. |
| Start time / Stop time | A few seconds apart |
| Exit code | 0 |

The **Exit code** field is the number your worker handed back. `0` is what `WaitForCompletion` was waiting for.

Now click `admin-api` in the resource list and choose **Console logs** in the top bar. The first lines of the log are written by the AppHost, not by the API, and they record the waiting. Among them you find:

```text
Waiting for resource 'migrations' to complete.
Waiting for resource 'redis' to enter the 'Running' state.
...
Finished waiting for resource 'migrations'.
```

Only after those lines does the API process start.

> **Note:** The log of every .NET project begins with two lines about a resource named `__dotnet-project-build`: `Waiting for resource '__dotnet-project-build' to complete.` and `Finished waiting for resource '__dotnet-project-build'.` That is a hidden resource of the AppHost. It builds all .NET projects with one `dotnet build` before any of them starts, and every project waits for it. You didn't add it, and the resource list doesn't show it.

> **Tip:** The same information is available in a terminal. Open a second terminal in the `Shortly` folder and run `aspire describe`. The State column shows `Finished (exit code: 0)` for `migrations`.

Leave `aspire run` running for the next three steps.

## 4.7 Read the console logs of a resource that has exited

The migration service process no longer exists, but the dashboard kept everything it wrote. This is how you find out what a finished resource did.

In the dashboard, click `migrations` in the resource list, then choose **Console logs** in the top bar. Scroll to the bottom of the log.

![The console logs of the migrations resource, scrolled to the end](images/m04-migrations-console-logs.png)

Read the log from the top. It has three parts:

1. **Lines from the AppHost** about waiting. The first two are about `__dotnet-project-build`, the build step from step 4.6. Then come `Waiting for resource 'sql' to become healthy.`, `Finished waiting for resource 'shortlydb'.` and so on. This is `.WaitFor(db)` at work.
2. **One long line that starts with `[sys] Starting process...: Cmd =`**, followed by the path of `Shortly.MigrationService.exe`, its arguments and its working directory. From here on, the lines come from your program.
3. **Your program's output**: every SQL command that EF Core ran, and between them the messages from your worker, marked `Shortly.MigrationService.Worker[0]`.

Find the three messages from the worker. On this first run they are:

```text
info: Shortly.MigrationService.Worker[0]
      Applying 1 pending migration(s): <timestamp>_InitialCreate
...
info: Shortly.MigrationService.Worker[0]
      Seeded development data.
info: Shortly.MigrationService.Worker[0]
      Database is up to date.
info: Microsoft.Hosting.Lifetime[0]
      Application is shutting down...
```

Between the first and the second message you can follow the migration statement by statement: `CREATE TABLE [ShortLinks]`, `CREATE TABLE [ClickEvents]`, three `CREATE INDEX` statements, and an `INSERT INTO [__EFMigrationsHistory]` that records the migration as applied. You also find `sp_getapplock` with `__EFMigrationsLock` before the first `CREATE TABLE` and `sp_releaseapplock` after the last statement. That is the lock mentioned in step 4.3.

> **Tip:** The **Filter** box at the top right of the console log filters lines. Type `Worker` to jump to the three places where your worker logged something, then clear the filter to see the lines around them.

> **✅ Checkpoint:** The console log of `migrations` contains `Applying 1 pending migration(s): <timestamp>_InitialCreate`, `Seeded development data.` and `Database is up to date.`, in that order, and ends with `Application is shutting down...`.

> **Tip:** In a second terminal, `aspire logs migrations` prints the same log.

## 4.8 Read the trace of the migration

Console logs are text. A **trace** shows the same run as a timeline: one row per operation, with start time and duration. The client integration and your `ActivitySource` produced one without any more work from you.

In the dashboard, with `migrations` still selected in the resource list, choose **Traces** in the top bar. There is one trace, named `migrations: Migrating database`. The Spans column shows how many spans it has and which resources took part: `migrations` and `shortlydb`. On this first run it shows about `migrations (18)` and `shortlydb (17)`: about 18 spans in all, and all but the root span are calls to the database. Your numbers can differ by a few.

Click the trace.

![The trace of the migration run: one root span and one child span per SQL command](images/m04-migrations-trace.png)

What you are looking at:

- The first row, **Migrating database**, is the span your worker created with `StartActivity("Migrating database")`. Its bar covers the whole run. It is the **root span**.
- Every row below it is one SQL command, created by the telemetry that `AddSqlServerDbContext` switched on. They are **child spans** of your span, because they happened while it was open. The names are short summaries: `CREATE TABLE`, `CREATE INDEX`, `INSERT`, `SELECT [__EFMigrationsHistory]`.
- Each SQL span has an arrow to `shortlydb`. The dashboard recognised the database the command went to and linked it to the resource. That is why the trace list said two resources took part, although SQL Server itself sent no telemetry.
- The bars show where the time went. Notice the gap at the start of the root span, before the first SQL command: there EF Core builds its model and opens the first connection to SQL Server.

Click one of the `CREATE TABLE` rows. A details pane opens. Under **Span** you find, among others:

| Attribute | Value |
|---|---|
| `db.query.text` | The complete SQL statement |
| `db.namespace` | `shortlydb` |
| `server.address`, `server.port` | `127.0.0.1` and the host port of your SQL Server container |

`server.address` and `server.port` are the values from the connection string that the AppHost injected. You never wrote them down anywhere.

> **✅ Checkpoint:** The Traces page for `migrations` shows one trace named `migrations: Migrating database`. Its detail page shows the root span `Migrating database` with SQL child spans, among them three `CREATE TABLE` (the first one is EF Core's own `__EFMigrationsHistory` table) and three `CREATE INDEX`.

> **Why:** can you read the logs and the trace of a process that no longer exists? While the process ran, it **pushed** its logs, traces and metrics to the dashboard over a protocol called OTLP (OpenTelemetry Protocol). ServiceDefaults sets that up. The dashboard keeps what it received in memory. So the data outlives the process, but not the dashboard: when you stop the AppHost, it is gone.

Module 5 goes deeper into traces and structured logs.

## 4.9 Look in the database

The log says the migration was applied. Check the database itself, by running `sqlcmd` inside the SQL Server container. (If you did the optional step 3.8 in module 3, this is the same technique.)

Open a **second terminal** in the `Shortly` folder and find the container:

```powershell
docker ps --filter "name=sql-" --format "table {{.Names}}\t{{.Ports}}"
```

```text
NAMES          PORTS
sql-ed5afc8a   127.0.0.1:29213->1433/tcp
```

Your name and port differ. If more than one row is printed, yours is the row whose host port (the number before `->`) matches the `sql` URL in your dashboard.

Put the container name into a variable, replacing `sql-ed5afc8a` with **your** container name, and read the generated `sa` password from the AppHost's secret store:

```powershell
$sqlContainer = "sql-ed5afc8a"
$sqlPassword = aspire secret get Parameters:sql-password
```

Run two queries inside the container:

```powershell
docker exec $sqlContainer /opt/mssql-tools18/bin/sqlcmd -C -W -S localhost -U sa -P $sqlPassword -d shortlydb -Q "SELECT MigrationId FROM __EFMigrationsHistory; SELECT Code, TargetUrl, OwnerId FROM ShortLinks"
```

`docker exec` runs a command inside a running container. `sqlcmd` is SQL Server's command-line client and is part of the SQL Server image. `-S localhost` is the server as seen from inside the container, `-C` trusts its self-signed certificate, `-W` trims trailing spaces, `-d` selects the database and `-Q` runs the query and exits.

> **✅ Checkpoint:** The output is:
>
> ```text
> MigrationId
> -----------
> <timestamp>_InitialCreate
>
> (1 rows affected)
> Code TargetUrl OwnerId
> ---- --------- -------
> aspire https://aspire.dev seed
>
> (1 rows affected)
> ```

The first result is EF Core's own bookkeeping: the list of migrations this database has. The second is the seeded demo link.

## 4.10 Run it again: nothing to do

The migration service runs on **every** start of the AppHost. That is only acceptable if a second run is harmless. Check it.

Go to the terminal where `aspire run` is running, stop it with `Ctrl+C`, and start it again:

```powershell
aspire run
```

Open the new dashboard link. Wait until `migrations` is Finished, click it, and choose **Console logs**.

> **✅ Checkpoint:** This time the three worker messages are:
>
> ```text
> info: Shortly.MigrationService.Worker[0]
>       Applying 0 pending migration(s):
> info: Shortly.MigrationService.Worker[0]
>       Seed skipped: ShortLinks already has data.
> info: Shortly.MigrationService.Worker[0]
>       Database is up to date.
> ```
>
> `migrations` is Finished with exit code 0, and both APIs are Running.

What happened:

- The SQL Server container was never stopped, and its data is on a volume ([module 2](02-model-the-apphost.md)). `shortlydb` still has the schema and the seed row.
- `MigrateAsync` compared the migrations in `Shortly.Data.dll` with the rows in `__EFMigrationsHistory`, found nothing new, and changed nothing.
- The seed found a row in `ShortLinks` and skipped itself.

A job that you can run any number of times with the same end result is called **idempotent**. Every run-once resource should be.

Choose **Traces** for `migrations`. There is again exactly one trace, and it has fewer spans than before (about 12 instead of about 18): the `CREATE INDEX` and `INSERT` spans are missing, because there was nothing to create and nothing to seed. The trace of the first run is gone, because a new AppHost run means a new dashboard with an empty memory.

From now on, this is the workflow for a schema change: change the model, run `dotnet ef migrations add <Name> --project Shortly.Data`, and start the AppHost. The migration service applies the new migration before any API starts.

Stop the AppHost with `Ctrl+C`.

The module is complete at this point. Step 4.11 is optional. If you skip it, go to [Recap](#recap).

## 4.11 Optional: see what happens when a migration fails

You have seen the good path. This exercise shows the reason for `WaitForCompletion` and the exit code: a migration that fails must stop the APIs from starting. You add a migration that fails on purpose, look at the result, and remove it again.

Do this with the AppHost **stopped**.

### Add a migration that throws

In the `Shortly` folder:

```powershell
dotnet ef migrations add BreakOnPurpose --project Shortly.Data
```

Your model hasn't changed, so the new migration is empty. Open the new file `Shortly.Data/Migrations/<timestamp>_BreakOnPurpose.cs`. Find the empty `Up` method:

```csharp
    protected override void Up(MigrationBuilder migrationBuilder)
    {

    }
```

Replace it with:

```csharp
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.Sql("THROW 50000, 'Migration failed on purpose', 1;");
    }
```

`THROW` is the T-SQL statement that raises an error. Leave the `Down` method as it is.

### Run and look

```powershell
aspire run
```

Open the dashboard and look at the resource list. After a few seconds:

- `migrations` is **Finished**, and a red badge with a number appears on its row. The number counts the errors it logged.
- `admin-api` and `redirect-api` show **Failed to start**, with a red dot. They were never started.
- `web` waits for `admin-api`, so it stays **Waiting**.

Click `migrations`. In the **Status** panel:

| Field | Value |
|---|---|
| State | Finished |
| State details | Project exited unexpectedly with exit code 1. |
| Exit code | 1 |

Choose **Console logs** and scroll up from the bottom until you find:

```text
fail: Shortly.MigrationService.Worker[0]
      Database migration failed.
      Microsoft.Data.SqlClient.SqlException (0x80131904): Migration failed on purpose
```

That is your `catch` block. A few lines above it you see the statement that failed: `THROW 50000, 'Migration failed on purpose', 1;`.

Click `admin-api` and choose **Console logs**. The AppHost explains why it never started the API:

```text
Resource 'migrations' has entered the 'Finished' state with exit code '1' expected '0'.
Failed to create resource admin-api
```

Finally, select `migrations` again and choose **Traces**. The trace `migrations: Migrating database` is marked as failed, because of the `activity?.AddException(ex)` line in the worker.

> **✅ Checkpoint:** `migrations` is Finished with exit code 1, `admin-api` and `redirect-api` are **Failed to start**, and the console log of `migrations` contains `Database migration failed.` and `Migration failed on purpose`.

### The database is unchanged

EF Core runs each migration in a transaction. The error rolled the transaction back, so the failed migration left no trace in the database. Check it in a second terminal in the `Shortly` folder, with the same commands as in step 4.9 (set `$sqlContainer` to your container name again if the terminal is new):

```powershell
$sqlContainer = "sql-ed5afc8a"
$sqlPassword = aspire secret get Parameters:sql-password
docker exec $sqlContainer /opt/mssql-tools18/bin/sqlcmd -C -W -S localhost -U sa -P $sqlPassword -d shortlydb -Q "SELECT MigrationId FROM __EFMigrationsHistory"
```

It prints only `<timestamp>_InitialCreate`. `BreakOnPurpose` is not in the list.

### Clean up

Stop the AppHost with `Ctrl+C`. Then remove the migration with the tool that created it:

```powershell
dotnet ef migrations remove --project Shortly.Data --offline
```

```text
Build started...
Build succeeded.
Removing migration '<timestamp>_BreakOnPurpose'.
Reverting the model snapshot.
Done.
```

`migrations remove` deletes the two `BreakOnPurpose` files and puts `ShortlyDbContextModelSnapshot.cs` back the way it was. Normally the command first asks the database whether the migration has been applied. `--offline` skips that question. It is needed here because, without the AppHost, the tool only has the placeholder connection string from the design-time factory ([module 3](03-data-layer.md#design-time-and-run-time)). It is safe here because you just saw that the migration was not applied.

Check that nothing is left behind:

```powershell
git status --short Shortly.Data
```

> **✅ Checkpoint:** `git status --short Shortly.Data` prints nothing, and `Shortly.Data/Migrations` contains three files again: `<timestamp>_InitialCreate.cs`, `<timestamp>_InitialCreate.Designer.cs` and `ShortlyDbContextModelSnapshot.cs`.

Run `aspire run` once more and check that `migrations` is Finished with exit code 0 and both APIs are Running. Then stop the AppHost with `Ctrl+C`.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `migrations` stays **Running**, and `admin-api` and `redirect-api` stay **Waiting** forever | The worker never ends. `lifetime.StopApplication()` is missing, or `Worker.cs` is still the template loop from module 1. | Compare `Worker.cs` with step 4.3. Stop the AppHost, fix the file, start again. |
| `redirect-api` is Running but `admin-api` stays **Waiting** | `admin-api` also waits for Keycloak. Keycloak is still starting, or it failed. | Look at `keycloak` in the resource list and at its console logs. If the log says `port is already allocated`, something else uses port 8080: see the troubleshooting section of [module 2](02-model-the-apphost.md). |
| `migrations` is Finished with exit code 1, and its log says `ConnectionString is missing. It should be provided in 'ConnectionStrings:...'` | The name in `AddSqlServerDbContext<ShortlyDbContext>("shortlydb")` differs from the name in `sql.AddDatabase("shortlydb")`, or `.WithReference(db)` is missing in the `migrations` block of `AppHost.cs`. | Make the two names identical and check the `migrations` block against step 4.5. |
| `migrations` is Finished with exit code 1, and its log says `Login failed for user 'sa'` | The password in the AppHost's secret store no longer matches the one the SQL Server data volume was created with. | See the troubleshooting section of [module 2](02-model-the-apphost.md). |
| `admin-api` and `redirect-api` show **Failed to start** | `migrations` exited with a non-zero exit code. The APIs are not the problem. | Read the console logs of `migrations`, fix the cause, and restart the AppHost. |
| The log says `Database is up to date.` but there is no `Seeded development data.` and no `Seed skipped` line | The worker doesn't run in the Development environment. | Find the line `Hosting environment:` near the top of the console log of `migrations`. Under `aspire run` it must say `Development`. |
| `dotnet build` or `dotnet add package` fails because a file "is being used by another process" | The AppHost is still running. | Stop `aspire run` with `Ctrl+C` and repeat the command. |
| `dotnet ef migrations remove` waits 15 to 20 seconds and fails with `A network-related or instance-specific error occurred while establishing a connection to SQL Server` | Without `--offline` the tool tries to ask the database, using the placeholder connection string. | Add `--offline`, as in step 4.11. |
| Step 4.9: `docker exec` prints `Login failed for user 'sa'` or `No such container` | `$sqlPassword` or `$sqlContainer` isn't set in this terminal, or the terminal isn't in the `Shortly` folder. | Go to the `Shortly` folder and set both variables again. |

## Recap

You turned `Shortly.MigrationService` into a resource that does one job and ends:

- It gets `ShortlyDbContext` from the client integration `Aspire.Microsoft.EntityFrameworkCore.SqlServer`, using only the name `shortlydb`.
- It applies pending migrations, seeds one demo link in development, and exits with code 0, or with code 1 if anything fails.
- In the AppHost, both APIs now use `WaitForCompletion(migrations)`, so they never start against a database without the right schema.
- `shortlydb` now has the tables `ShortLinks` and `ClickEvents`, and one link with the code `aspire`.

And you learned:

- A **hosting integration** provides a resource in the AppHost. A **client integration** consumes it in a service and adds retries, a health check and telemetry. The resource name connects the two.
- `WaitFor` waits for "running and healthy". `WaitForCompletion` waits for "exited with code 0".
- The states **Waiting**, **Running**, **Finished** and **Failed to start**, and that Finished with exit code 0 is a healthy end state for a run-once resource.
- Resource health checks in the AppHost decide when `WaitFor` lets a dependent start. Health checks inside a service describe whether that service can do its work.
- The dashboard keeps the console logs and traces of a process after it has exited, because the process pushed them to the dashboard while it ran.

## Check your understanding

1. The Admin API has both `.WithReference(db)` and `.WaitForCompletion(migrations)`. What does each one do, and why isn't `.WaitFor(db)` needed any more?

   <details><summary>Answer</summary>

   `.WithReference(db)` gives the Admin API the connection string for `shortlydb` as an environment variable. `.WaitForCompletion(migrations)` delays the start of the Admin API until the migration service has exited with code 0. `.WaitFor(db)` is no longer needed because `migrations` itself waits for `db`: when `migrations` has completed, the database was necessarily up.

   </details>

2. Somebody deletes the line `lifetime.StopApplication();` from the worker. What do you see in the dashboard after `aspire run`?

   <details><summary>Answer</summary>

   The migrations are applied, but the process never ends. `migrations` stays **Running**, and `admin-api`, `redirect-api` and (behind them) `web` stay **Waiting** forever, because `WaitForCompletion` waits for an exit that never comes.

   </details>

3. Why does the worker set `Environment.ExitCode = 1` in the `catch` block instead of only logging the error?

   <details><summary>Answer</summary>

   The exit code is the only thing the AppHost looks at to decide whether the job succeeded. Without that line the process would end with exit code 0 after a failure, `WaitForCompletion` would be satisfied, and the APIs would start against a database whose schema is missing or out of date.

   </details>

4. `Shortly.MigrationService` contains no connection string and no `UseSqlServer` call. Name the steps that lead from `sql.AddDatabase("shortlydb")` in the AppHost to a working `ShortlyDbContext` in the worker.

   <details><summary>Answer</summary>

   `.WithReference(db)` on the `migrations` resource makes the AppHost start the process with the environment variable `ConnectionStrings__shortlydb`. .NET configuration exposes it as `ConnectionStrings:shortlydb`. `builder.AddSqlServerDbContext<ShortlyDbContext>("shortlydb")` looks up that key, and registers the context with the SQL Server provider, retries, a health check and telemetry. The worker resolves the context from dependency injection.

   </details>

5. The migration service process ran for three seconds and is gone. Why can you still open its trace in the dashboard, and when does the trace disappear?

   <details><summary>Answer</summary>

   While it ran, the process sent its telemetry to the dashboard over OTLP, and the dashboard stores it in memory. The data is therefore independent of the process that produced it. It disappears when the AppHost (and with it the dashboard) stops.

   </details>

## Commit

Make sure the AppHost is stopped. In the `Shortly` folder:

```powershell
git add .
git status
```

`git status` lists four changed files: `Shortly.AppHost/AppHost.cs`, `Shortly.MigrationService/Program.cs`, `Shortly.MigrationService/Shortly.MigrationService.csproj` and `Shortly.MigrationService/Worker.cs`. If files under `Shortly.Data/Migrations` are listed, the clean-up in step 4.11 isn't finished.

```powershell
git commit -m "Migration service: apply EF Core migrations and seed, APIs wait for completion"
```

---

Next: [Module 5: Admin API](05-admin-api.md)
