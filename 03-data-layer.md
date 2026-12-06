# Module 3: Data layer (EF Core)

> **Time:** about 30 minutes (plus 15 for the optional exercise) · **You need:** Module 2 finished

## What you'll learn

- Why the EF Core model and the migrations live in a shared class library, `Shortly.Data`, and not in one of the applications
- What "the connection string comes from the AppHost" means, and why `Shortly.Data` therefore contains no real connection string
- Why the `dotnet ef` tool needs a design-time factory in an Aspire solution
- How to pin `dotnet-ef` to the solution as a local tool
- How to create the first migration and what to check in the generated files
- (Optional) How to run SQL inside the SQL Server container with `docker exec`

## Where you are

Module 2 left you with an AppHost that starts SQL Server, Redis, Keycloak, three .NET services and the Angular app. The services don't use the database yet. `Shortly.Data` is an empty class library.

If `aspire run` is still running in a terminal, stop it with `Ctrl+C`. The AppHost must be stopped while you add packages and build, because a running service locks its own files. The `sql`, `redis` and `keycloak` containers from module 2 keep running after that, because they are persistent. Leave them as they are.

Check your starting point. In the `Shortly` folder:

```powershell
git status --short
Get-ChildItem Shortly.Data -Name -File
```

The first command prints nothing (everything from module 2 is committed). The second prints one line:

```text
Shortly.Data.csproj
```

## Concepts

### One data layer, three applications

Three applications use the Shortly database, and each has a different job:

```text
                      Shortly.Data   (class library)
                      entities, ShortlyDbContext, Migrations/
                                    ▲
           ┌────────────────────────┼────────────────────────┐
           │                        │                        │
Shortly.MigrationService    Shortly.Admin.Api       Shortly.Redirect.Api
applies the migrations      creates and edits       looks up a link by
(module 4)                  links (module 5)        its code (module 6)
```

All three need the same entity classes and the same `DbContext`. The migrations describe how the schema changes over time, so they belong next to the model they were generated from. That's why the model and the migrations live in a class library that all three applications reference. You already added those project references in [module 1](01-scaffold-the-solution.md).

The alternative would be to put the model in one application, for example the Admin API. Then the migration service and the Redirect API would have to reference an API project to get at the `DbContext`, and they would drag in its controllers and its startup code. A class library has none of that.

`Shortly.Data` knows about EF Core and SQL Server. It knows nothing about Aspire, and it doesn't need to.

### Where the connection string comes from

In a classic ASP.NET Core application the connection string sits in `appsettings.json`. In Shortly it sits nowhere in your source code. This is the chain you built in [module 2](02-model-the-apphost.md):

```text
Shortly.AppHost/AppHost.cs               the service's process                  the service's configuration

var sql = builder.AddSqlServer("sql")
var db  = sql.AddDatabase("shortlydb")
...
    .WithReference(db)            ──►    environment variable            ──►    ConnectionStrings:shortlydb
                                         ConnectionStrings__shortlydb
```

1. `AddSqlServer("sql")` makes the AppHost start a SQL Server container. The AppHost generates the `sa` password and picks a free port on your machine for the container.
2. `.WithReference(db)` makes the AppHost put an environment variable named `ConnectionStrings__shortlydb` into the service's process when it starts that service. Its value looks like this:

   ```text
   Server=127.0.0.1,<port>;User ID=sa;Password=<generated>;TrustServerCertificate=true;Initial Catalog=shortlydb
   ```

3. .NET configuration reads environment variables and turns `__` into `:`. The service finds the value under the key `ConnectionStrings:shortlydb`, exactly where `GetConnectionString("shortlydb")` looks.

So "the connection string comes from the AppHost" means: **the value exists only in the environment of a process that the AppHost started.** It isn't in `appsettings.json`, and it isn't in git. The port and the password are different on every developer's machine. When you deploy in [module 11](11-deploy-with-docker-compose.md), the same name `shortlydb` gets a completely different value, and no code changes.

For `Shortly.Data` this has one consequence: the `DbContext` must not configure its own connection. It takes `DbContextOptions` from the outside and has no `OnConfiguring` method.

### Design time and run time

That design creates a problem for the `dotnet ef` tool. `dotnet ef migrations add` has to create an instance of your `DbContext` to read the model. It runs on your machine, directly, without the AppHost. The environment variable isn't there.

- **Run time** means your service was started by the AppHost. The connection string is there.
- **Design time** means the `dotnet ef` tool loads your code. No AppHost, no connection string.

EF Core has an interface for this situation: `IDesignTimeDbContextFactory<TContext>`. If the tool finds a class that implements it, the tool calls that class to get a `DbContext` and doesn't look any further. The class is called a **design-time factory**. Your services never use it.

The factory needs a connection string to configure the SQL Server provider, but most design-time commands never open a connection:

| Command | Connects to a database? |
|---|---|
| `dotnet ef migrations add` | No. It compares your model with the model snapshot file. |
| `dotnet ef migrations script` | No. It turns migrations into SQL text. |
| `dotnet ef migrations list` | Yes, to mark which migrations are applied. Not with `--no-connect`. |
| `dotnet ef database update` | Yes. It applies migrations. |

So the factory can hold a **placeholder** connection string with no password in it. For the few commands that do connect, you pass a real connection string with `--connection`. In day-to-day work you won't need to: from module 4 on, the migration service applies the migrations for you.

## 3.1 Add the EF Core packages

`Shortly.Data` needs the SQL Server provider for EF Core, and the design-time package that the `dotnet ef` tool works with.

In the `Shortly` folder:

```powershell
dotnet add Shortly.Data package Microsoft.EntityFrameworkCore.SqlServer --version 11.0.0
dotnet add Shortly.Data package Microsoft.EntityFrameworkCore.Design --version 11.0.0
```

- `Microsoft.EntityFrameworkCore.SqlServer` is the SQL Server provider. It brings in EF Core itself.
- `Microsoft.EntityFrameworkCore.Design` contains the code that `dotnet ef` calls inside your project. `dotnet add` writes it with `<PrivateAssets>all</PrivateAssets>`, which means the package stays inside `Shortly.Data` and doesn't flow on to the three applications that reference it.

> **✅ Checkpoint:** Open `Shortly.Data/Shortly.Data.csproj`. It now contains this `ItemGroup`:
>
> ```xml
>   <ItemGroup>
>     <PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="11.0.0">
>       <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
>       <PrivateAssets>all</PrivateAssets>
>     </PackageReference>
>     <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="11.0.0" />
>   </ItemGroup>
> ```

## 3.2 Install `dotnet-ef` as a local tool

`dotnet ef` is not part of the .NET SDK. You install it as a .NET tool. A **global tool** is installed once per machine, in one version. A **local tool** is listed in a file in the repository, so everyone who clones the repository gets the same version, and that version can match the EF Core packages exactly. Inside the `Shortly` folder the local tool wins over a global `dotnet-ef` of another version.

In the `Shortly` folder:

```powershell
dotnet new tool-manifest
dotnet tool install dotnet-ef --version 11.0.0
```

The first command creates the tool manifest, `dotnet-tools.json`, in the `Shortly` folder. The second adds `dotnet-ef` 11.0.0 to it.

```powershell
dotnet ef --version
```

> **✅ Checkpoint:** The command prints:
>
> ```text
> Entity Framework Core .NET Command-line Tools
> 11.0.0
> ```
>
> and `dotnet-tools.json` in the `Shortly` folder looks like this:
>
> ```json
> {
>   "version": 1,
>   "isRoot": true,
>   "tools": {
>     "dotnet-ef": {
>       "version": "11.0.0",
>       "commands": [
>         "dotnet-ef"
>       ],
>       "rollForward": false
>     }
>   }
> }
> ```

> **Note:** The local tool only works when your terminal is in the `Shortly` folder or below it. After a fresh `git clone`, run `dotnet tool restore` once to download the tools in the manifest.

## 3.3 Create the entities

Shortly stores two things: the short links, and one row for every time somebody follows a link.

Create `Shortly.Data/Entities/ShortLink.cs` (create the `Entities` folder too):

```csharp
namespace Shortly.Data.Entities;

public class ShortLink
{
    public const int CodeMaxLength = 32;
    public const int TargetUrlMaxLength = 2048;
    public const int OwnerIdMaxLength = 128;

    public int Id { get; set; }

    /// <summary>The short code in the URL, e.g. "aZ3kP9x" or a custom alias. Case-sensitive.</summary>
    public required string Code { get; set; }

    /// <summary>The URL the redirect sends the visitor to.</summary>
    public required string TargetUrl { get; set; }

    /// <summary>True if the user chose the code, false if it was generated.</summary>
    public bool IsCustomAlias { get; set; }

    /// <summary>Keycloak user id ("sub" claim) of the owner.</summary>
    public required string OwnerId { get; set; }

    public DateTimeOffset CreatedAt { get; set; }

    /// <summary>Denormalized total, updated by the click consumer (module 7).</summary>
    public long ClickCount { get; set; }

    public List<ClickEvent> Clicks { get; set; } = [];
}
```

Create `Shortly.Data/Entities/ClickEvent.cs`:

```csharp
namespace Shortly.Data.Entities;

public class ClickEvent
{
    public const int ReferrerMaxLength = 2048;
    public const int UserAgentMaxLength = 512;

    public long Id { get; set; }

    public int ShortLinkId { get; set; }

    public ShortLink ShortLink { get; set; } = null!;

    public DateTimeOffset OccurredAt { get; set; }

    public string? Referrer { get; set; }

    public string? UserAgent { get; set; }
}
```

The design choices that matter later in the course:

| Member | Why |
|---|---|
| `ShortLink.Code` (max 32) | The public identifier of a link. Generated codes are about 7 characters; custom aliases can be longer (module 5 sets the rules). |
| `ShortLink.OwnerId` (max 128) | The id of the user who created the link. Users live in Keycloak, not in SQL Server, so this is a plain string and not a foreign key. Module 9 fills it from the `sub` claim of the access token. |
| `ShortLink.ClickCount` | A running total, so that listing links doesn't need a `COUNT(*)` over all click events. Module 7 keeps it up to date. |
| `ClickEvent.Id` (`long`) | Clicks pile up much faster than links. |
| The `...MaxLength` constants | Used by the `DbContext` in the next step, and by the API validation in module 5, so the limits are defined once. |

> **✅ Checkpoint:** `dotnet build Shortly.Data` ends with `Build succeeded.` and `0 Error(s)`.

## 3.4 Create the DbContext

The `DbContext` maps the two entities to tables and defines the indexes.

Create `Shortly.Data/ShortlyDbContext.cs`:

```csharp
using Microsoft.EntityFrameworkCore;
using Shortly.Data.Entities;

namespace Shortly.Data;

public class ShortlyDbContext(DbContextOptions<ShortlyDbContext> options) : DbContext(options)
{
    public DbSet<ShortLink> ShortLinks => Set<ShortLink>();

    public DbSet<ClickEvent> ClickEvents => Set<ClickEvent>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<ShortLink>(link =>
        {
            link.Property(l => l.Code)
                .HasMaxLength(ShortLink.CodeMaxLength)
                // Binary collation: codes are case-sensitive ("abc" != "ABC") and compared exactly.
                .UseCollation("Latin1_General_100_BIN2");

            link.HasIndex(l => l.Code).IsUnique();

            link.Property(l => l.TargetUrl).HasMaxLength(ShortLink.TargetUrlMaxLength);

            link.Property(l => l.OwnerId).HasMaxLength(ShortLink.OwnerIdMaxLength);
            link.HasIndex(l => l.OwnerId);

            link.HasMany(l => l.Clicks)
                .WithOne(c => c.ShortLink)
                .HasForeignKey(c => c.ShortLinkId)
                .OnDelete(DeleteBehavior.Cascade);
        });

        modelBuilder.Entity<ClickEvent>(click =>
        {
            click.Property(c => c.Referrer).HasMaxLength(ClickEvent.ReferrerMaxLength);
            click.Property(c => c.UserAgent).HasMaxLength(ClickEvent.UserAgentMaxLength);

            // Per-link stats over time (module 7).
            click.HasIndex(c => new { c.ShortLinkId, c.OccurredAt });
        });
    }
}
```

Three things to notice:

- **The constructor takes `DbContextOptions<ShortlyDbContext>`, and there is no `OnConfiguring`.** The context never decides which database it talks to. At run time the options come from the Aspire client integration, which reads the connection string that the AppHost injected (module 4). At design time they come from the factory in the next step.
- **The binary collation on `Code`.** SQL Server's default collation is case-insensitive. Shortly's generated codes mix upper and lower case, so `aZ3k` and `AZ3K` are two different links. With the default collation the unique index would reject the second one as a duplicate, and a lookup for one could return the other. `Latin1_General_100_BIN2` compares the characters exactly.
- **The indexes follow the queries.** The unique index on `Code` serves the redirect lookup and stops duplicate codes. The index on `OwnerId` serves "show my links". The index on `(ShortLinkId, OccurredAt)` serves click statistics per link over time.

> **✅ Checkpoint:** `dotnet build Shortly.Data` ends with `Build succeeded.` and `0 Error(s)`.

## 3.5 Add the design-time factory

Now give the `dotnet ef` tool a way to create the context without the AppHost, as described in [Design time and run time](#design-time-and-run-time).

Create `Shortly.Data/ShortlyDbContextFactory.cs`:

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Design;

namespace Shortly.Data;

/// <summary>
/// Used only by the dotnet-ef tool at design time (migrations add/script).
/// At runtime the apps get their connection string from Aspire.
/// </summary>
public class ShortlyDbContextFactory : IDesignTimeDbContextFactory<ShortlyDbContext>
{
    public ShortlyDbContext CreateDbContext(string[] args)
    {
        var options = new DbContextOptionsBuilder<ShortlyDbContext>()
            .UseSqlServer("Server=localhost;Database=shortlydb;Integrated Security=true;TrustServerCertificate=true")
            .Options;

        return new ShortlyDbContext(options);
    }
}
```

The connection string here is the placeholder. It tells EF Core "this is a SQL Server model", which is all that `migrations add` and `migrations script` need. Nothing is listening at that address, and that's fine. Because it's a placeholder, the file holds no password and is safe to commit.

> **Why:** a factory, and not one of the APIs as the starting point for the tool? `dotnet ef` can also get the context from an application's `Program.cs` (the `--startup-project` option). In an Aspire solution that application expects `ConnectionStrings:shortlydb` from the AppHost, which isn't there at design time, so the tool would fail with a missing connection string. The factory avoids the problem, and it keeps the tool working against `Shortly.Data` alone.

> **✅ Checkpoint:** `dotnet build Shortly.Data` ends with `Build succeeded.` and `0 Error(s)`.

## 3.6 Create the first migration

A migration is generated code. You don't type it; `dotnet ef` writes it from your model.

In the `Shortly` folder:

```powershell
dotnet ef migrations add InitialCreate --project Shortly.Data --output-dir Migrations
```

`--project Shortly.Data` is the only project option you need. The class library holds the migrations, and because it has the design-time factory it can also act as the startup project for the tool.

> **✅ Checkpoint:** The output ends with:
>
> ```text
> Build started...
> Build succeeded.
> Done. To undo this action, use 'ef migrations remove'
> ```
>
> and `Shortly.Data/Migrations` contains three new files:
>
> ```text
> <timestamp>_InitialCreate.cs            the Up and Down operations
> <timestamp>_InitialCreate.Designer.cs   the model as it looks after this migration
> ShortlyDbContextModelSnapshot.cs        the current model, used to work out the next migration
> ```
>
> `<timestamp>` is the UTC time when you ran the command, for example `20261206112811`.

Open `Shortly.Data/Migrations/<timestamp>_InitialCreate.cs` and read it. Don't change it. Look for these things:

- The class is named `_<timestamp>_InitialCreate`. The `Designer.cs` file gives it the id `<timestamp>_InitialCreate` through a `[Migration(...)]` attribute. That id is what SQL Server will remember in its `__EFMigrationsHistory` table.
- In `Up`, the `ShortLinks` table has the column `Code` with `type: "nvarchar(32)"` and `collation: "Latin1_General_100_BIN2"`. That is your `HasMaxLength` and `UseCollation` from step 3.4.
- The `ClickEvents` table has a foreign key to `ShortLinks` with `onDelete: ReferentialAction.Cascade`: deleting a link deletes its click history.
- Three `CreateIndex` calls. `IX_ShortLinks_Code` has `unique: true`.
- `Down` drops `ClickEvents` before `ShortLinks`, the reverse order of `Up`, because of the foreign key.

The three files are source code. They are compiled into `Shortly.Data.dll`, and that is how the migration service in module 4 gets them. Commit them with the rest.

> **Note:** No database has been touched. A migration is only a description of a change until something applies it.

## 3.7 Check the result without a database

Three quick checks. None of them needs Docker or the AppHost.

Build the whole solution:

```powershell
dotnet build Shortly.sln
```

List the migrations. `--no-connect` stops the tool from trying the placeholder connection string:

```powershell
dotnet ef migrations list --project Shortly.Data --no-build --no-connect
```

Show the SQL that the migration will run:

```powershell
dotnet ef migrations script --project Shortly.Data --no-build
```

> **✅ Checkpoint:**
>
> - The build ends with `Build succeeded.`, `0 Warning(s)` and `0 Error(s)`.
> - `migrations list` prints `<timestamp>_InitialCreate`, followed by a line that starts with `Pending status not shown. Unable to determine which migrations have been applied.` That line is expected with `--no-connect`.
> - `migrations script` prints SQL that contains these statements:
>
>   ```sql
>   CREATE TABLE [ShortLinks] (
>       [Id] int NOT NULL IDENTITY,
>       [Code] nvarchar(32) COLLATE Latin1_General_100_BIN2 NOT NULL,
>       [TargetUrl] nvarchar(2048) NOT NULL,
>       [IsCustomAlias] bit NOT NULL,
>       [OwnerId] nvarchar(128) NOT NULL,
>       [CreatedAt] datetimeoffset NOT NULL,
>       [ClickCount] bigint NOT NULL,
>       CONSTRAINT [PK_ShortLinks] PRIMARY KEY ([Id])
>   );
>
>   CREATE TABLE [ClickEvents] (
>       [Id] bigint NOT NULL IDENTITY,
>       [ShortLinkId] int NOT NULL,
>       [OccurredAt] datetimeoffset NOT NULL,
>       [Referrer] nvarchar(2048) NULL,
>       [UserAgent] nvarchar(512) NULL,
>       CONSTRAINT [PK_ClickEvents] PRIMARY KEY ([Id]),
>       CONSTRAINT [FK_ClickEvents_ShortLinks_ShortLinkId] FOREIGN KEY ([ShortLinkId]) REFERENCES [ShortLinks] ([Id]) ON DELETE CASCADE
>   );
>
>   CREATE INDEX [IX_ClickEvents_ShortLinkId_OccurredAt] ON [ClickEvents] ([ShortLinkId], [OccurredAt]);
>
>   CREATE UNIQUE INDEX [IX_ShortLinks_Code] ON [ShortLinks] ([Code]);
>
>   CREATE INDEX [IX_ShortLinks_OwnerId] ON [ShortLinks] ([OwnerId]);
>   ```
>
>   Around them the script creates the `__EFMigrationsHistory` table and inserts one row with your migration id.

The module is complete at this point. Step 3.8 is optional. If you skip it, go to [Recap](#recap).

## 3.8 Optional: apply the migration to a scratch database in the container

In this exercise you apply the migration to a real SQL Server and prove that the unique index on `Code` is case-sensitive. It is good practice with containers: you find a container, find the port Docker published for it, and run a command inside it.

You use a **separate** database named `shortly_efcheck` on the SQL Server container that Aspire started, and you drop it at the end. The real database, `shortlydb`, is not touched. Module 4's migration service takes care of that one.

### Start the AppHost

In the `Shortly` folder:

```powershell
aspire run
```

Leave it running. Open the dashboard link and wait until `sql` shows **Running**.

> **Note:** If the containers from module 2 are still running, the AppHost doesn't start new ones. It reuses them, and `sql` shows Running almost at once. If you restarted Windows or Docker Desktop since module 2, the AppHost creates the containers again, and `sql` needs up to a minute.

### Find the container and its port

Open a **second terminal** in the `Shortly` folder. Do every remaining command of this exercise in that terminal, because the variables you set only exist there.

```powershell
docker ps --filter "name=sql-" --format "table {{.Names}}\t{{.Ports}}"
```

The output looks like this, with your own values:

```text
NAMES          PORTS
sql-ed5afc8a   127.0.0.1:29213->1433/tcp
```

- `sql-ed5afc8a` is the **container name**. Aspire builds it from the resource name `sql` and a suffix.
- `127.0.0.1:29213->1433/tcp` is the **port mapping**. SQL Server listens on port 1433 inside the container. Docker publishes that port on your machine as `127.0.0.1:29213`. The number before `->` is the **host port**. It is the same port that the dashboard shows for `sql` (`tcp://localhost:29213`).

> **Note:** If the command prints more than one row, you have more than one Aspire application with a resource named `sql` on your machine. Yours is the row whose host port matches the `sql` URL in your dashboard.

Put your two values into variables. Replace `sql-ed5afc8a` and `29213` with the values from **your** output:

```powershell
$sqlContainer = "sql-ed5afc8a"
$sqlPort = 29213
```

### Get the password and build a connection string

The AppHost generated the `sa` password in module 2 and saved it in its secret store. Read it with the Aspire CLI:

```powershell
$sqlPassword = aspire secret get Parameters:sql-password
$check = "Server=127.0.0.1,$sqlPort;Database=shortly_efcheck;User Id=sa;Password=$sqlPassword;TrustServerCertificate=true"
```

This is the same kind of connection string that the AppHost builds for the services, except for the database name.

> **Note:** Write `127.0.0.1`, not `localhost`. The port mapping above is bound to `127.0.0.1`, which is IPv4. With `localhost`, the SQL client can try the IPv6 address `::1` first and time out.

### Apply the migration

`--connection` replaces the placeholder from the design-time factory for this one command:

```powershell
dotnet ef database update --project Shortly.Data --connection $check
```

Expected output:

```text
Build started...
Build succeeded.
Acquiring an exclusive lock for migration application. See https://aka.ms/efcore-docs-migrations-lock for more information if this takes too long.
Applying migration '<timestamp>_InitialCreate'.
Done.
```

`database update` created the database `shortly_efcheck`, because it didn't exist, and then ran the migration. List the migrations again, this time against the database:

```powershell
dotnet ef migrations list --project Shortly.Data --no-build --connection $check
```

It prints `<timestamp>_InitialCreate` and nothing else. There is no `(Pending)` after the name, because the migration has been applied.

### Look inside the container

`docker exec <container> <command>` runs a command inside a running container. The SQL Server image contains the command-line client `sqlcmd`, so you can query the server without installing anything on your machine.

List the databases:

```powershell
docker exec $sqlContainer /opt/mssql-tools18/bin/sqlcmd -C -W -S localhost -U sa -P $sqlPassword -Q "SELECT name FROM sys.databases"
```

```text
name
----
master
tempdb
model
msdb
shortlydb
shortly_efcheck

(6 rows affected)
```

What the options mean:

| Option | Meaning |
|---|---|
| `-S localhost` | The server to connect to. The command runs **inside** the container, so `localhost` is the container itself, on SQL Server's own port 1433. The host port plays no part here. |
| `-U sa -P $sqlPassword` | User name and password. |
| `-C` | Trust the server's self-signed certificate. |
| `-W` | Remove trailing spaces, so the output is readable. |
| `-Q "..."` | Run this query and exit. |
| `-d <name>` | The database to use (in the next commands). |

`shortlydb` is already in the list. The AppHost created it, empty, when the `shortlydb` resource started. `shortly_efcheck` is the one you just created.

List the tables that the migration created:

```powershell
docker exec $sqlContainer /opt/mssql-tools18/bin/sqlcmd -C -W -S localhost -U sa -P $sqlPassword -d shortly_efcheck -Q "SELECT name FROM sys.tables"
```

```text
name
----
__EFMigrationsHistory
ShortLinks
ClickEvents

(3 rows affected)
```

### Prove that codes are case-sensitive

Insert two links whose codes differ only in case:

```powershell
docker exec $sqlContainer /opt/mssql-tools18/bin/sqlcmd -C -W -S localhost -U sa -P $sqlPassword -d shortly_efcheck -Q "INSERT ShortLinks (Code, TargetUrl, IsCustomAlias, OwnerId, CreatedAt, ClickCount) VALUES ('abc', 'https://example.com', 0, 'u1', SYSDATETIMEOFFSET(), 0), ('ABC', 'https://example.org', 0, 'u1', SYSDATETIMEOFFSET(), 0)"
```

It prints `(2 rows affected)`. The unique index accepted both, so `abc` and `ABC` are different codes.

Look up one of them:

```powershell
docker exec $sqlContainer /opt/mssql-tools18/bin/sqlcmd -C -W -S localhost -U sa -P $sqlPassword -d shortly_efcheck -Q "SELECT Code, TargetUrl FROM ShortLinks WHERE Code = 'abc'"
```

```text
Code TargetUrl
---- ---------
abc https://example.com

(1 rows affected)
```

Only the lower-case row comes back. Now try to insert `abc` a second time:

```powershell
docker exec $sqlContainer /opt/mssql-tools18/bin/sqlcmd -C -W -S localhost -U sa -P $sqlPassword -d shortly_efcheck -Q "INSERT ShortLinks (Code, TargetUrl, IsCustomAlias, OwnerId, CreatedAt, ClickCount) VALUES ('abc', 'https://dup.example', 0, 'u1', SYSDATETIMEOFFSET(), 0)"
```

This one fails, as it should:

```text
Msg 2601, Level 14, State 1, Server <id>, Line 1
Cannot insert duplicate key row in object 'dbo.ShortLinks' with unique index 'IX_ShortLinks_Code'. The duplicate key value is (abc).
The statement has been terminated.
```

### Clean up

Drop the scratch database:

```powershell
dotnet ef database drop --project Shortly.Data --no-build --connection $check --force
```

```text
Dropping database 'shortly_efcheck' on server '127.0.0.1,<port>'.
Successfully dropped database 'shortly_efcheck'.
```

Go back to the first terminal and stop the AppHost with `Ctrl+C`.

> **✅ Checkpoint:** The migration applied to a real SQL Server, `abc` and `ABC` were stored as two links, the duplicate `abc` was rejected, and `shortly_efcheck` is gone. `git status --short` shows the same files as before the exercise: nothing in it changed your source code.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `dotnet ef` says the command isn't found, or `dotnet ef --version` shows another version than 11.0.0 | Your terminal isn't in the `Shortly` folder, so the local tool manifest isn't found and a global tool (or nothing) is used. | `cd` to the `Shortly` folder. After a fresh clone, run `dotnet tool restore`. |
| `dotnet add package` or `dotnet build` fails because a file "is being used by another process" | The AppHost is still running and its services lock their files. | Stop `aspire run` with `Ctrl+C` and run the command again. |
| `Unable to create a 'DbContext' of type 'ShortlyDbContext'` | The tool found no design-time factory. `ShortlyDbContextFactory.cs` is missing or doesn't compile, or `--project Shortly.Data` was left off. | Check step 3.5 and repeat the command with `--project Shortly.Data`. |
| `dotnet ef migrations list` waits 15 to 20 seconds and then prints `A network-related or instance-specific error occurred while establishing a connection to SQL Server` | The tool tried the placeholder connection string from the factory. | Add `--no-connect`, or pass a real connection string with `--connection` as in step 3.8. |
| The generated migration is missing the collation, an index or a column | A typing mistake in an entity or in `OnModelCreating`. | Fix the code, then remove the migration with `dotnet ef migrations remove --project Shortly.Data --offline` and run the `migrations add` command from step 3.6 again. `--offline` tells the tool not to ask a database whether the migration was applied. Only do this while the migration hasn't been applied to `shortlydb` (that is, before module 4). |
| Step 3.8: `database update` fails after a while with `TCP Provider, error: 0 - The wait operation timed out` | The connection string says `localhost` instead of `127.0.0.1`, or `$sqlPort` isn't the host port from `docker ps`. | Set `$sqlPort` and `$check` again as shown. |
| Step 3.8: `Login failed for user 'sa'` | `$sqlPassword` is empty or wrong. This happens if you ran the command outside the `Shortly` folder, or if the password in the secret store no longer matches the data volume. | Run `aspire secret get Parameters:sql-password` in the `Shortly` folder and check that it prints a password. If it does and the login still fails, see the troubleshooting section of [module 2](02-model-the-apphost.md). |
| Step 3.8: `docker exec` says `No such container` | `$sqlContainer` doesn't hold your container name, or you are in a new terminal where the variable isn't set. | Run the `docker ps` command again and set the variables again. |

## Recap

You built the shared data layer of Shortly:

- `Shortly.Data` now has the EF Core SQL Server provider, two entities (`ShortLink`, `ClickEvent`), `ShortlyDbContext` and the `InitialCreate` migration.
- `dotnet-ef` 11.0.0 is pinned to the repository as a local tool in `dotnet-tools.json`.

And you learned what is different about a data layer in an Aspire solution:

- The model and the migrations sit in a class library, because three applications share them and none of them owns the database.
- The real connection string exists only in the environment of processes that the AppHost starts. The `DbContext` takes its options from the outside and has no `OnConfiguring`.
- The `dotnet ef` tool runs without the AppHost, so it gets the context from a design-time factory with a placeholder connection string. Commands that really connect take `--connection`.
- A migration is only code until something applies it. In the next module, that something is the migration service.

## Check your understanding

1. `Shortly.Data` contains a connection string in `ShortlyDbContextFactory.cs`. Why is that not a security problem, and why do the running services never use it?

   <details><summary>Answer</summary>

   It is a placeholder: it holds no password and points at a server that doesn't have to exist. Only the `dotnet ef` tool calls the factory, at design time. The running services get their `DbContext` options from dependency injection, built from the connection string `ConnectionStrings:shortlydb` that the AppHost injects as an environment variable.

   </details>

2. You run `dotnet ef migrations add AddSomething --project Shortly.Data` while the AppHost is stopped and Docker Desktop is closed. Does it work? Why?

   <details><summary>Answer</summary>

   Yes. `migrations add` never connects to a database. It builds the project, creates the context through the design-time factory, and compares the model with `ShortlyDbContextModelSnapshot.cs`.

   </details>

3. Why do the migrations live in `Shortly.Data` and not in `Shortly.MigrationService`, the project that applies them?

   <details><summary>Answer</summary>

   Migrations are generated from the model and must change together with it, so they sit next to the entities and the `DbContext`. All three applications reference `Shortly.Data` and get the same model. The migration service only *runs* the migrations that are compiled into `Shortly.Data.dll`.

   </details>

4. What would go wrong without `UseCollation("Latin1_General_100_BIN2")` on `Code`?

   <details><summary>Answer</summary>

   SQL Server's default collation is case-insensitive. The unique index would treat `aZ3k` and `AZ3K` as the same value, so creating the second link would fail, and a lookup for one code could return a link with a differently-cased code. Generated codes use both cases, so that would be a real bug.

   </details>

5. In step 3.8, `sqlcmd` connected to `-S localhost`, but the connection string for `dotnet ef` used `127.0.0.1,<port>`. Why the difference?

   <details><summary>Answer</summary>

   `sqlcmd` ran **inside** the container through `docker exec`, where SQL Server listens on its own port 1433 on `localhost`. `dotnet ef` ran on your machine, **outside** the container, and has to go through the host port that Docker published for the container's port 1433.

   </details>

## Commit

In the `Shortly` folder:

```powershell
git add .
git status
```

`git status` lists nine files: `dotnet-tools.json`, the changed `Shortly.Data/Shortly.Data.csproj`, the two entities, `ShortlyDbContext.cs`, `ShortlyDbContextFactory.cs` and the three files in `Shortly.Data/Migrations`. There must be no `bin` or `obj` folders in the list.

```powershell
git commit -m "Data layer: entities, ShortlyDbContext, design-time factory, InitialCreate migration"
```

---

Next: [Module 4: Migration service](04-migration-service.md)
