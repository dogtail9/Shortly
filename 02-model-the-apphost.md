# Module 2: Model the AppHost

> **Time:** about 90 minutes, plus the image downloads on the first run (about 2.3 GB) · **You need:** Module 1 finished, Docker Desktop running

## What you'll learn

- What a hosting integration adds to the AppHost, and the two ways to install one
- How to describe containers, .NET projects and an npm application as resources in `AppHost.cs`, and how `WithReference` and `WaitFor` connect them
- What Aspire asks Docker to do when you run the AppHost, and how to check every part of it yourself with `docker ps`, `docker images`, `docker port`, `docker inspect`, `docker logs`, `docker exec`, `docker network ls` and `docker volume ls`
- The difference between the lifetime of a container and the lifetime of its data: what `ContainerLifetime.Persistent` keeps, what `WithDataVolume()` keeps, and how to reset each of them
- How a service gets its connection strings and URLs (as environment variables) and where to see them in the dashboard
- How to use the dashboard's resource list, resource details and console logs

## Where you are

You have the Shortly solution from module 1: the AppHost, ServiceDefaults, the data library, the migration service, two APIs and the Angular app. The AppHost has no resources, so `aspire run` starts only the dashboard.

Open a terminal in the `Shortly` folder and check four things.

The AppHost is still empty:

```powershell
Get-Content Shortly.AppHost/AppHost.cs
```

```text
var builder = DistributedApplication.CreateBuilder(args);

builder.Build().Run();
```

Docker is running, with Linux containers:

```powershell
docker version --format '{{.Server.Os}}/{{.Server.Arch}} {{.Server.Version}}'
```

The output must start with `linux/`. If you get an error, start Docker Desktop (see [module 0, step 0.6](00-introduction.md#06-docker-desktop)).

No AppHost is running:

```powershell
aspire ps
```

The output must not list `Shortly.AppHost.csproj`. If it does, run `aspire stop`.

Ports 8080 and 4200 are free. Keycloak and the Angular dev server need them:

```powershell
Get-NetTCPConnection -LocalPort 8080, 4200 -State Listen -ErrorAction SilentlyContinue
```

This must print nothing. If it prints a row, another program uses the port: see [Troubleshooting](#troubleshooting).

In this module you work with **two terminals**, both in the `Shortly` folder. **Terminal 1** runs `aspire run`. **Terminal 2** is for `docker` and `aspire` commands while the system is running.

## Concepts

### The application model

Module 1 called the content of `AppHost.cs` the **application model**: the list of resources and how they relate. This is the model you write in this module:

```text
                        ┌──────────────────► keycloak
                        │
 web ────► admin-api ───┼──────────────────► redis ◄─────────────┐
                        │                                        │
                        └──► shortlydb (a database in sql) ◄─────┴── redirect-api
                                  ▲
                                  └──────── migrations

 An arrow means "has a reference to": the resource at the start of the
 arrow is told how to reach the resource at the end.
```

| Resource | What it is | Has a reference to |
|---|---|---|
| `sql` | Container: SQL Server | |
| `shortlydb` | A database inside `sql` | |
| `redis` | Container: Redis | |
| `keycloak` | Container: Keycloak | |
| `migrations` | .NET project `Shortly.MigrationService` | `shortlydb` |
| `admin-api` | .NET project `Shortly.Admin.Api` | `shortlydb`, `redis`, `keycloak` |
| `redirect-api` | .NET project `Shortly.Redirect.Api` | `shortlydb`, `redis` |
| `web` | npm script in `shortly-web` (the Angular dev server) | `admin-api` |

The model only *starts* things in this module. The services don't use the database, Redis or Keycloak until later modules. That is on purpose: you first get the whole system running and learn to look at it, then you fill in the services one at a time.

### Hosting integrations

[Module 0](00-introduction.md#what-aspire-is) defined a **hosting integration** as a NuGet package for the AppHost that adds a new kind of resource. The AppHost you scaffolded has two packages: `Aspire.Hosting.AppHost`, the core, and `Aspire.Hosting.Dotnet`, which adds .NET projects as a kind of resource. It has never heard of SQL Server.

The package `Aspire.Hosting.SqlServer` changes that. It contains:

- the method `AddSqlServer`, which adds a resource of the type "SQL Server" to the model,
- the knowledge needed to run it: which **image** (`mcr.microsoft.com/mssql/server`) with which **tag**, which port SQL Server listens on in the container, which environment variables the image needs (the `sa` password, the licence acceptance),
- a health check, so Aspire knows when the server is ready,
- the shape of the connection string that other resources get.

You could write all of that yourself with the general `AddContainer` method. The integration is that work, done once and tested.

There are two ways to install a hosting integration, and they give the same result:

| Command | What it does |
|---|---|
| `aspire add sqlserver` | The Aspire CLI looks up the package that belongs to the short name `sqlserver`, and adds it to the AppHost that `aspire.config.json` points at. |
| `dotnet add Shortly.AppHost package Aspire.Hosting.SqlServer` | The ordinary NuGet way. You name the project and the package yourself. |

Both end with one new `<PackageReference>` line in `Shortly.AppHost.csproj`. Nothing else happens: no code is generated and no container is started. The resource exists only when you call `AddSqlServer` in `AppHost.cs`.

> **Note:** Don't confuse this with a **client integration**, the package a *service* uses to talk to the resource. Those go into the service projects, starting in [module 4](04-migration-service.md).

### What happens when you run the AppHost

```text
 aspire run
    │
    ▼
 AppHost.cs runs and builds the application model
    │
    ▼
 DCP (Aspire's orchestrator, see module 0) works through the model
    │
    ├── for every container resource, through the Docker Engine:
    │      1. pull the image from its registry      (only if it isn't on your machine)
    │      2. create a network for the containers   (once)
    │      3. create the data volume                (only if it doesn't exist)
    │      4. create the container: image, port mappings,
    │         environment variables, volume
    │      5. start it and run the health check
    │
    └── for every project and npm resource, on your machine:
           1. wait for the resources named in WaitFor
           2. start the process with the environment variables
              that its references produce
           3. put a proxy in front of its ports
```

Everything in the upper branch is ordinary Docker. Aspire does what you would otherwise do with `docker pull`, `docker network create`, `docker volume create` and `docker run`. In steps 2.4 to 2.8 you check each of these with the `docker` command.

### Three kinds of port numbers

You will see many port numbers in this module. They fall into three groups.

```text
 Container resource, for example sql

   your machine                               inside the container
   localhost:<host port>  ──── Docker ─────►  1433
                                              (the container port)

 Project resource, for example admin-api

   your machine                               your machine
   localhost:<endpoint port>  ── Aspire ───►  localhost:<random port>
   (from launchSettings.json)    proxy        (where the process listens)
```

- **Container port.** The port the program listens on *inside* the container. The image decides it: 1433 for SQL Server, 6379 for Redis, 8443 for Keycloak with HTTPS. It is the same for everyone.
- **Host port.** The port on your machine that Docker maps to the container port (the **port mapping** from module 0). Aspire picks a free random port, unless you ask for a fixed one. You ask for a fixed one once in this module: 8080 for Keycloak.
- **Endpoint port of a project.** Your .NET projects are not containers. They run as ordinary processes on your machine. Aspire starts each of them on a random port and places a small **proxy** on the port from the project's `launchSettings.json`. You and the other resources use the proxy's address, which stays the same even when the process behind it is restarted on a new port.

An **endpoint** is Aspire's word for a named address of a resource: a scheme, a host and a port, such as `https://localhost:8080`. The dashboard lists the endpoints of every resource.

### The lifetime of a container and the lifetime of its data

Two settings in this module answer two different questions.

| Setting | Question it answers | Default without it |
|---|---|---|
| `.WithLifetime(ContainerLifetime.Persistent)` | What happens to the **container** when the AppHost stops? With this setting it keeps running, and the next `aspire run` reuses it. | The container is stopped and removed when the AppHost stops, and created again on every run. |
| `.WithDataVolume()` | Where is the **data**? With this setting it is in a Docker volume, outside the container. | The data is in the container's own file system and disappears when the container is removed. |

You want both for a database:

- The persistent lifetime makes starts fast. SQL Server and Keycloak each need 10 to 40 seconds to start. With a persistent lifetime you pay that once, not on every run.
- The persistent lifetime does **not** protect data. Aspire replaces a persistent container with a new one when you change its configuration in `AppHost.cs`, and when it finds the container stopped, which is the case after you restart Windows or Docker Desktop. The data volume is what makes the database survive that.

You try all of this out in steps 2.13 and 2.14.

### References and waiting

`WithReference` and `WaitFor` are the two calls that connect resources.

- **`a.WithReference(b)`** means "`a` uses `b`". When Aspire starts `a`, it adds environment variables that say how to reach `b`. If `b` has a connection string (a database, Redis), `a` gets a variable `ConnectionStrings__<name of b>`. If `b` has HTTP endpoints (a project, Keycloak), `a` gets the URLs of `b` in **service discovery** variables (module 1 introduced service discovery: calling a service by its name). Nothing is written to `appsettings.json`.
- **`a.WaitFor(b)`** means "don't start `a` until `b` is running and healthy". It is about start order only and adds no configuration.

They are separate on purpose. Most of the time you want both, but not always: in module 4 the APIs wait for the migration service to *finish*, without referencing it.

## 2.1 Add the hosting integrations

Shortly needs four hosting integrations: SQL Server, Redis, Keycloak and JavaScript applications. You add three with the Aspire CLI and one with `dotnet add package`, so that you have seen that both ways give the same result.

In the `Shortly` folder, run these one at a time:

```powershell
aspire add sqlserver --version 17.0.1
```

```powershell
aspire add redis --version 17.0.1
```

```powershell
aspire add keycloak --version 17.0.1-preview.1.26602.2
```

Each command ends with a line like this:

```text
The package Aspire.Hosting.SqlServer::17.0.1 was added successfully.
```

`sqlserver`, `redis` and `keycloak` are the short names of the integrations. The CLI found `aspire.config.json`, followed its `appHost.path` to `Shortly.AppHost.csproj`, and added the package there. `--version` pins the version. Without it the CLI takes the newest version, which may be newer than this course.

> **Note:** If the CLI asks you to choose between several packages or versions, choose the package and version from the command you typed. If it prints a warning that starts with `Failed to search NuGet source`, you have a private NuGet feed configured that the CLI can't reach. Ignore it as long as the last line says `was added successfully`.

Now add the fourth one the NuGet way:

```powershell
dotnet add Shortly.AppHost package Aspire.Hosting.JavaScript --version 17.0.1
```

The output ends with `PackageReference for package 'Aspire.Hosting.JavaScript' version '17.0.1' added to file ...`.

Open `Shortly.AppHost/Shortly.AppHost.csproj`. The `<ItemGroup>` now has six package references:

```xml
  <ItemGroup>
    <PackageReference Include="Aspire.Hosting.AppHost" Version="17.0.1" />
    <PackageReference Include="Aspire.Hosting.Dotnet" Version="17.0.1" />
    <PackageReference Include="Aspire.Hosting.JavaScript" Version="17.0.1" />
    <PackageReference Include="Aspire.Hosting.Keycloak" Version="17.0.1-preview.1.26602.2" />
    <PackageReference Include="Aspire.Hosting.Redis" Version="17.0.1" />
    <PackageReference Include="Aspire.Hosting.SqlServer" Version="17.0.1" />
  </ItemGroup>
```

You can't tell from the file which line came from `aspire add` and which from `dotnet add package`. That is the point.

| Package | Adds to the AppHost |
|---|---|
| `Aspire.Hosting.SqlServer` | `AddSqlServer` and `AddDatabase` |
| `Aspire.Hosting.Redis` | `AddRedis` |
| `Aspire.Hosting.Keycloak` | `AddKeycloak` |
| `Aspire.Hosting.JavaScript` | `AddJavaScriptApp`, which runs an npm script as a resource |

> **Note:** The Keycloak integration has no stable 17.x release yet, which is why its version ends in `-preview`. A preview package can change its API in a later release, so the exact version is pinned here. The Keycloak *server* that it starts is a normal, stable Keycloak 26.8.

> **Tip:** To find the short name of an integration, search for it: `aspire integration search redis` prints a table with the short name, the package and the newest version.

> **✅ Checkpoint:** `Shortly.AppHost.csproj` contains the six `PackageReference` lines above, with exactly these versions.

## 2.2 Describe the containers

You write the model in two parts. First the three containers, so that you can study what Aspire does with Docker without anything else in the way. The projects follow in step 2.9.

Replace the whole content of `Shortly.AppHost/AppHost.cs` with:

```csharp
var builder = DistributedApplication.CreateBuilder(args);

// ---------------------------------------------------------------------------
// Infrastructure (containers with persistent data volumes)
// ---------------------------------------------------------------------------

var sql = builder.AddSqlServer("sql")
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);

var db = sql.AddDatabase("shortlydb");

var redis = builder.AddRedis("redis")
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);

// Fixed host port so the token issuer URL stays the same between runs (module 9).
var keycloak = builder.AddKeycloak("keycloak", port: 8080)
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);

builder.Build().Run();
```

What the lines mean:

- **`builder.AddSqlServer("sql")`** adds a SQL Server container to the model. The string `"sql"` is the **resource name**. It shows up everywhere: in the dashboard, in the name of the container (`sql-...`), in the name of the volume, and in the names of environment variables. Resource names are lowercase with hyphens by convention. The integration also generates a password for the `sa` login and stores it outside your repository (more in step 2.12).
- **`sql.AddDatabase("shortlydb")`** adds a database as a **child resource** of the server. It is not a second container. It does two things: Aspire creates an empty database with this name when the server starts, and services that reference `db` get a connection string that points at this database (`Initial Catalog=shortlydb`). You reference the database, not the server, because the services should not care which server it lives on.
- **`builder.AddRedis("redis")`** adds a Redis container. The integration protects it with a generated password and switches on TLS.
- **`builder.AddKeycloak("keycloak", port: 8080)`** adds a Keycloak container in development mode, with an administrator called `admin` and a generated password. `port: 8080` asks for the fixed **host port** 8080. The other two containers get random host ports, which is fine because nothing outside Aspire needs to know them. Keycloak is different: the address of Keycloak is written into every token it issues (the *issuer*), and the Admin API and the Angular app compare against it, so it must be the same on every run and on every student's machine. [Module 8](08-oauth-oidc-and-keycloak.md) explains the issuer. The comment's "(module 9)" points ahead to the module in which the Admin API starts to check it.
- **`.WithDataVolume()`** stores the resource's data in a Docker volume. The integration knows which folder in the container holds the data (`/var/opt/mssql` for SQL Server), so you don't pass a path.
- **`.WithLifetime(ContainerLifetime.Persistent)`** keeps the container running when the AppHost stops. See [the concept section](#the-lifetime-of-a-container-and-the-lifetime-of-its-data) above.

The variables `sql`, `db`, `redis` and `keycloak` are **resource builders**. Nothing uses `db`, `redis` and `keycloak` yet. In step 2.9 you pass them to `WithReference`.

> **Note:** The Aspire documentation also shows a newer method, `.WithPersistentLifetime()`. It does the same for containers, but it is still marked experimental and produces a compiler diagnostic. The course uses the stable `WithLifetime(ContainerLifetime.Persistent)`.

Build the AppHost to catch typing mistakes:

```powershell
dotnet build Shortly.AppHost
```

> **✅ Checkpoint:** The build ends with `Build succeeded.`, `0 Warning(s)` and `0 Error(s)`.

## 2.3 Run it: the first start

In **terminal 1**, in the `Shortly` folder:

```powershell
aspire run
```

The CLI prints the `Dashboard:` link after a few seconds, as in module 1. Open it.

This first start is the slowest one you will ever have, because Docker has to **pull** three images from three registries: about 1.7 GB for SQL Server, 470 MB for Keycloak and 150 MB for Redis. Depending on your connection it takes one to ten minutes. While an image is downloading, its resource is listed in the dashboard but is not `Running` yet.

You can watch the dashboard, or let the CLI wait for you. When the `Dashboard:` link has appeared in terminal 1, run this in **terminal 2**, in the `Shortly` folder:

```powershell
aspire wait shortlydb --timeout 900
aspire wait redis --timeout 900
aspire wait keycloak --timeout 900
```

`aspire wait` blocks until a resource is healthy, or fails after the number of seconds in `--timeout`. Each command ends with a line like `✅ Resource 'shortlydb' is healthy. (15.9s)`. The time in parentheses is how long the command waited.

Then list the resources:

```powershell
aspire describe
```

The table (drawn with borders in your terminal) has four rows. In your terminal every name is followed by a link to that resource in the dashboard, in parentheses, for example `keycloak (https://localhost:<port>/?resource=keycloak-<suffix>)`, and a long cell can wrap over two lines. The links are left out here:

```text
Name       Type                 State    Health   URLs
keycloak   Keycloak             Running  Healthy  https://localhost:8080
redis      Redis                Running  Healthy  tcp://localhost:<port>, rediss://localhost:<port>
shortlydb  SQL Server Database  Running  Healthy  -
sql        SQL Server           Running  Healthy  tcp://localhost:<port>
```

Now look at the **Overview** page of the dashboard. It lists the same four resources:

- `sql`, with `shortlydb` indented below it. That is how the dashboard shows a child resource.
- `redis` and `keycloak`.
- Each row shows the state (`Running`, with a green dot), the resource type, when it started, the image it runs, and its URLs.
- The type of the three containers ends with **(persistent)**, and their icons carry a small infinity mark. Point at the mark: the tooltip says `This container is persistent and won't be stopped when the app host is shut down.`

`Healthy` means more than "the process is running". Every one of these integrations registered a **health check**: Aspire connects to SQL Server and Redis, and calls a health endpoint of Keycloak. `shortlydb` is healthy when the database exists and accepts connections. `WaitFor` in step 2.9 builds on this.

> **✅ Checkpoint:** `aspire describe` shows the four resources, all `Running` and `Healthy`, and the `keycloak` row has the URL `https://localhost:8080`.

Leave `aspire run` running. Steps 2.4 to 2.8 look at what it created, from terminal 2.

## 2.4 See the containers with Docker

Aspire started three containers. You didn't type a single `docker` command, but Docker did all the work, and you can ask it what it has. `docker ps` lists the running containers. The `--format` option selects the columns, which keeps the table readable:

```powershell
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"
```

```text
NAMES                                               IMAGE                                        STATUS         PORTS
keycloak-5782b124                                   quay.io/keycloak/keycloak:26.8               Up 3 minutes   127.0.0.1:8080->8443/tcp, 127.0.0.1:23403->9000/tcp
tunnel-proxy-65ab8597-2384-434d-aca6-dc7150af3c17   fcd598dd038b                                 Up 3 minutes   127.0.0.1:50655->15049/tcp, 127.0.0.1:50656->15050/tcp
redis-5782b124                                      redis:8.10                                   Up 3 minutes   127.0.0.1:23401->6379/tcp, 127.0.0.1:23402->6380/tcp
sql-5782b124                                        mcr.microsoft.com/mssql/server:2022-latest   Up 3 minutes   127.0.0.1:23400->1433/tcp
```

Your names end with a different suffix and most of your port numbers differ.

- **NAMES.** Every container has a name. Aspire builds it from the resource name and a suffix: `sql-5782b124`. The suffix is calculated from the location of your AppHost project, so it is the same for your three containers and stays the same on every run. Two different Aspire solutions on one machine get different suffixes and can both have a resource called `sql`.
- **IMAGE.** The image the container was created from. You look at images in step 2.5.
- **STATUS.** `Up 3 minutes`: the container is running and has been for three minutes.
- **PORTS.** The port mappings. You look at them in step 2.6.

> **Note:** The fourth container, `tunnel-proxy-...`, is a helper that Aspire starts by itself. Containers can't reach programs on your machine through `localhost`, because `localhost` inside a container is the container itself. The tunnel gives them a way out. Keycloak uses it to send its telemetry to the dashboard, which runs on your machine. The helper is removed a few seconds after the AppHost stops. You can ignore it.

The rest of this module uses the names of your three containers many times. Store them in variables, so that you can copy the commands as they are:

```powershell
$sql      = docker ps --filter "name=^sql-" --format "{{.Names}}"
$redis    = docker ps --filter "name=^redis-" --format "{{.Names}}"
$keycloak = docker ps --filter "name=^keycloak-" --format "{{.Names}}"
$sql, $redis, $keycloak
```

`--filter "name=^sql-"` keeps the containers whose name starts with `sql-`, and `{{.Names}}` prints only the name. The last line prints the three variables:

```text
sql-5782b124
redis-5782b124
keycloak-5782b124
```

The variables exist only in this terminal window. **If you open a new terminal later, run the four lines again.** A `docker` command that fails with `requires at least 1 argument` or `requires at least 2 arguments` means that a variable is empty.

> **Note:** If the last line prints more than three names, you have containers from another Aspire solution on this machine. Then let Aspire tell you the names of *this* AppHost's containers:
>
> ```powershell
> $sql      = (aspire describe sql --format Json | ConvertFrom-Json).resources[0].name
> $redis    = (aspire describe redis --format Json | ConvertFrom-Json).resources[0].name
> $keycloak = (aspire describe keycloak --format Json | ConvertFrom-Json).resources[0].name
> $sql, $redis, $keycloak
> ```

> **✅ Checkpoint:** `$sql, $redis, $keycloak` prints exactly three names, `sql-...`, `redis-...` and `keycloak-...`, with the same suffix.

## 2.5 Images, tags and registries

A **container** is created from an **image**. The image is the read-only package, and the container is one running instance of it ([module 0](00-introduction.md#docker-in-10-minutes)). List the images on your machine:

```powershell
docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.ID}}\t{{.Size}}"
```

Among the lines (you also have `hello-world` from module 0):

```text
REPOSITORY                       TAG           IMAGE ID       SIZE
redis                            8.10          1ec0367fba8e   146MB
quay.io/keycloak/keycloak        26.8          4938c322f47d   473MB
mcr.microsoft.com/mssql/server   2022-latest   548ecf4a8363   1.7GB
dcptun_developer_ms              0.27.5        fcd598dd038b   133MB
```

Read a full image name in three parts: **registry / repository : tag**.

| Image | Registry | Repository | Tag |
|---|---|---|---|
| `mcr.microsoft.com/mssql/server:2022-latest` | `mcr.microsoft.com` (Microsoft Artifact Registry) | `mssql/server` | `2022-latest` |
| `quay.io/keycloak/keycloak:26.8` | `quay.io` (Quay, run by Red Hat) | `keycloak/keycloak` | `26.8` |
| `redis:8.10` | none written, so Docker Hub, `docker.io` | `redis`, short for `library/redis` | `8.10` |

- **The registry** is the server the image was pulled from. Docker Hub is the default, so Docker leaves it out when it prints a name. `redis:8.10` and `docker.io/library/redis:8.10` are the same image. The dashboard prints the long form: look at the `redis` row on the Overview page.
- **The tag** selects a version. A tag is a label that the publisher can move. `8.10` means "the newest 8.10.x", so you get patch releases but no new features. `2022-latest` means "the newest build of SQL Server 2022". A plain `latest` would mean "whatever is newest today", which is why you rarely want it: the same `AppHost.cs` could start a different major version next month.
- **Who chose these tags?** You didn't write an image name anywhere. Each hosting integration has a default image and tag, and that is one reason the package versions are pinned: a newer `Aspire.Hosting.Redis` may start a newer Redis.
- **Size.** The image is stored once, however many containers you create from it. If you had a second Aspire solution with Redis, it would reuse this image and start within a second.
- **`dcptun_developer_ms`** is the image of the tunnel helper from step 2.4. Aspire creates it on your machine, so its name has no registry.

Images and containers are separate things with separate lifetimes. Removing a container never removes its image, and that is why only the *first* run had to download anything.

> **✅ Checkpoint:** `docker images` lists the three images with the tags `8.10`, `26.8` and `2022-latest`.

## 2.6 Port mappings

A container has its own network address. A program on your machine can't connect to "port 1433 in the container" directly. Docker solves that with a port mapping: it listens on a port of your machine, the **host port**, and forwards the traffic to the **container port**.

Ask Docker for the mappings of the Keycloak container:

```powershell
docker port $keycloak
```

```text
8443/tcp -> 127.0.0.1:8080
9000/tcp -> 127.0.0.1:23403
```

Read a line from right to left: connections to `127.0.0.1:8080` on your machine go to port `8443` in the container. The same information is in the PORTS column of `docker ps`, written the other way round: `127.0.0.1:8080->8443/tcp`.

Three things to notice:

- **Host port 8080 is the port you asked for** with `port: 8080`. The container port is 8443, the port where Keycloak serves HTTPS. The two numbers are independent, and that is why the address is `https://localhost:8080` and not `http://`. Keycloak also listens on port 8080 *inside* the container, for plain HTTP, but nothing is mapped to that port, so you can't reach it.
- **Port 9000** is Keycloak's management port, where its health endpoint is. Aspire mapped it to a random host port and uses it for the health check.
- **`127.0.0.1`** means the host port is open only on your own machine. Other computers on your network can't connect to your development database.

Now the SQL Server container, this time with `docker inspect`:

```powershell
docker inspect $sql --format "{{json .NetworkSettings.Ports}}"
```

```text
{"1433/tcp":[{"HostIp":"127.0.0.1","HostPort":"23400"}]}
```

`docker inspect` prints everything Docker knows about a container as one large JSON document: its image, environment variables, mounts, network settings and state. `--format` picks one part of it. Run `docker inspect $sql` without `--format` once and scroll through the output to see how much there is.

Compare with what Aspire shows. In the dashboard, on the **Overview** page, select the `keycloak` row. The right side of the page now shows the **resource details** of `keycloak`, as a set of panels:

![The resource details of the keycloak container in the dashboard](images/m02-keycloak-resource-details.png)

- **Status** shows the state, the health state, the type, `Container lifetime: Persistent` and the image.
- **Endpoints** lists `https://localhost:8080` and a second endpoint, `management`, marked `Internal`. These are the two host ports that `docker port` printed.
- **Properties** has `Container image`, `Container ID`, `Container ports` (`[ 9000, 8443 ]`) and `Container lifetime`. The container ID is the same value as in the `CONTAINER ID` column of a plain `docker ps`.

The dashboard and `docker` describe the same container. The dashboard knows it as the resource `keycloak`, Docker knows it as the container `keycloak-<suffix>`.

> **Note:** The random host ports of `sql` and `redis` are chosen on the first run and then remembered, so they are the same on your next `aspire run`. They still differ from every other student's.

> **✅ Checkpoint:** `docker port $keycloak` prints the line `8443/tcp -> 127.0.0.1:8080`, and the dashboard's Endpoints panel for `keycloak` shows `https://localhost:8080`.

## 2.7 Logs, and commands inside a container

### Console output

A container writes its console output to Docker, and `docker logs` prints it. Find the line where Keycloak reports its ports:

```powershell
docker logs $keycloak 2>&1 | Select-String "Listening on"
```

```text
... INFO  [io.quarkus] (main) Keycloak 26.8.2 on JVM (powered by Quarkus ...) started in 26.429s. Listening on: http://0.0.0.0:8080 and https://0.0.0.0:8443. Management interface listening on https://0.0.0.0:9000.
```

There are the three container ports from step 2.6, reported by Keycloak itself. Useful variants are `docker logs --tail 20 $keycloak` (the last 20 lines) and `docker logs -f $keycloak` (follow the output until you press `Ctrl+C`).

The dashboard shows the same output. With `keycloak` still selected, choose the **Console logs** tab in the top bar:

![The Console logs page showing the output of the keycloak container](images/m02-keycloak-console-logs.png)

What to notice in the output:

- `Running the server in development mode. DO NOT use this configuration in production.` The integration starts Keycloak with its `start-dev` command. That is right for now. Module 11 runs it in production mode.
- `Created temporary admin user with username admin`. You sign in as this user in step 2.12.
- The `Listening on:` line you just found with `docker logs`.
- Lines that start with `[sys]` come from Aspire, not from the container.

The Console logs page works for every resource. Select `sql` or `redis` in the list on the left to see their output. For a container the page shows what `docker logs` shows. For a project (from step 2.9) it shows what the process writes to its console.

### Run a command inside a container

`docker exec <container> <command>` starts one more process **inside** a running container. The process sees the container's files, network and environment variables. This is how you use a tool that exists in the image but not on your machine. The Redis image contains the command-line client `redis-cli`. Ask Redis whether it is alive:

```powershell
docker exec $redis redis-cli -p 6380 ping
```

```text
NOAUTH Authentication required.
```

Redis answered, and it refused: the Redis integration set a password. Aspire handed that password to the container in an environment variable called `REDIS_PASSWORD`. Use it without ever printing it:

```powershell
docker exec $redis sh -c 'redis-cli -p 6380 -a "$REDIS_PASSWORD" --no-auth-warning ping'
```

```text
PONG
```

The parts of this command:

| Part | Meaning |
|---|---|
| `docker exec $redis` | Run a command in the Redis container. |
| `sh -c '...'` | The command is a shell, which runs the text between the single quotes. A shell is needed to expand `$REDIS_PASSWORD`. |
| Single quotes | They stop **PowerShell** from touching `$REDIS_PASSWORD`. The variable doesn't exist on your machine. It exists in the container, and the shell in the container expands it. |
| `redis-cli -p 6380` | Connect to port 6380 in the container. The integration makes Redis listen with TLS on 6379 and without TLS on 6380. From inside the container the plain port is simpler. |
| `-a "$REDIS_PASSWORD" --no-auth-warning` | Sign in with the password, and don't print a warning about passwords on the command line. |
| `ping` | The Redis command. The answer to `PING` is `PONG`. |

Type the quotes exactly as shown: single quotes outside, double quotes inside.

The SQL Server image contains the client `sqlcmd`. List the databases:

```powershell
docker exec $sql sh -c '/opt/mssql-tools18/bin/sqlcmd -C -S localhost -U sa -P "$MSSQL_SA_PASSWORD" -Q "SELECT name FROM sys.databases"'
```

```text
name
--------------------------------------------------------------------------------
master
tempdb
model
msdb
shortlydb

(5 rows affected)
```

It is the same pattern: the `sa` password is in the container's environment variable `MSSQL_SA_PASSWORD`, `-S localhost` is the server *as seen from inside the container*, `-C` trusts the server's certificate, and `-Q` runs one query. The last database in the list is `shortlydb`. It exists because of the line `sql.AddDatabase("shortlydb")`. It is empty: tables arrive in modules 3 and 4.

Environment variables are how Aspire configures a container, exactly as it configures your services. One more example, harmless to print:

```powershell
docker exec $keycloak printenv KC_BOOTSTRAP_ADMIN_USERNAME
```

```text
admin
```

> **✅ Checkpoint:** The `redis-cli` command with the password prints `PONG`, and the `sqlcmd` command lists `shortlydb`.

## 2.8 The network and the volumes

Two more things were created through Docker: a network and three volumes.

### The network

```powershell
docker network ls --filter "name=aspire"
```

```text
NETWORK ID     NAME                                         DRIVER    SCOPE
0397cb78f1a9   aspire-persistent-network-5782b124-Shortly   bridge    local
```

Aspire created one network for this AppHost and attached all its containers to it. On such a network, containers reach each other **by name**: another container would connect to SQL Server as `sql:1433` and to Redis as `redis:6379`, using the resource name and the *container* port, without any port mapping.

Your .NET services don't run in containers during development. They run on your machine, outside this network, so they use `localhost` and the *host* ports. Keep the difference in mind for [module 11](11-deploy-with-docker-compose.md): there every service runs in a container, and the addresses become `sql`, `redis` and `keycloak`.

### The volumes

```powershell
docker volume ls --filter "name=shortly"
```

```text
DRIVER    VOLUME NAME
local     shortly.apphost-5782b1242f-keycloak-data
local     shortly.apphost-5782b1242f-redis-data
local     shortly.apphost-5782b1242f-sql-data
```

One volume for every `.WithDataVolume()` in `AppHost.cs`. The name is built from the AppHost project's name, a suffix and the resource name. A volume is a folder that Docker manages outside every container. A container that uses it sees it as one of its own folders. Ask each container where its volume is mounted:

```powershell
docker inspect $sql --format "{{range .Mounts}}{{.Type}}  {{.Name}}  ->  {{.Destination}}{{end}}"
docker inspect $redis --format "{{range .Mounts}}{{.Type}}  {{.Name}}  ->  {{.Destination}}{{end}}"
docker inspect $keycloak --format "{{range .Mounts}}{{.Type}}  {{.Name}}  ->  {{.Destination}}{{end}}"
```

```text
volume  shortly.apphost-5782b1242f-sql-data  ->  /var/opt/mssql
volume  shortly.apphost-5782b1242f-redis-data  ->  /data
volume  shortly.apphost-5782b1242f-keycloak-data  ->  /opt/keycloak/data
```

> **Note:** If `docker volume ls` lists more than three volumes, the extra ones belong to another copy of the solution, for example an earlier attempt in a different folder. Yours are the three in the `docker inspect` output above; their suffix starts with the suffix of your container names.

When SQL Server writes a database file to `/var/opt/mssql`, the file ends up in the volume, not in the container's own file system. Remove the container and the file is still there. You prove that in step 2.13.

The dashboard shows this too: select `sql` on the Overview page and scroll the resource details down to the **Volumes** panel, which lists the volume name, the folder `/var/opt/mssql` and the type `Volume`.

> **✅ Checkpoint:** `docker volume ls --filter "name=shortly"` lists three volumes with your suffix that end in `-keycloak-data`, `-redis-data` and `-sql-data`.

## 2.9 Add the services and the Angular app

Now the second part of the model: the three .NET projects and the Angular app, connected to the containers.

Go to **terminal 1** and stop the AppHost with `Ctrl+C`. (You can't build the AppHost while it is running.)

Replace the whole content of `Shortly.AppHost/AppHost.cs` with the complete model. The first part is what you already have. Everything from the `.NET services` comment onwards is new:

```csharp
var builder = DistributedApplication.CreateBuilder(args);

// ---------------------------------------------------------------------------
// Infrastructure (containers with persistent data volumes)
// ---------------------------------------------------------------------------

var sql = builder.AddSqlServer("sql")
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);

var db = sql.AddDatabase("shortlydb");

var redis = builder.AddRedis("redis")
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);

// Fixed host port so the token issuer URL stays the same between runs (module 9).
var keycloak = builder.AddKeycloak("keycloak", port: 8080)
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);

// ---------------------------------------------------------------------------
// .NET services (path-based registration, Aspire 17)
// ---------------------------------------------------------------------------

var migrations = builder.AddDotnetProject("migrations", "../Shortly.MigrationService/Shortly.MigrationService.csproj")
    .WithReference(db)
    .WaitFor(db);

var adminApi = builder.AddDotnetProject("admin-api", "../Shortly.Admin.Api/Shortly.Admin.Api.csproj")
    .WithReference(db)
    .WithReference(redis)
    .WithReference(keycloak)
    .WaitFor(db)
    .WaitFor(redis)
    .WaitFor(keycloak);

var redirectApi = builder.AddDotnetProject("redirect-api", "../Shortly.Redirect.Api/Shortly.Redirect.Api.csproj")
    .WithReference(db)
    .WithReference(redis)
    .WaitFor(db)
    .WaitFor(redis)
    .WithExternalHttpEndpoints();

// ---------------------------------------------------------------------------
// Angular frontend
// ---------------------------------------------------------------------------

builder.AddJavaScriptApp("web", "../shortly-web", "start")
    .WithHttpEndpoint(targetPort: 4200)
    .WithReference(adminApi)
    .WaitFor(adminApi)
    .WithExternalHttpEndpoints();

builder.Build().Run();
```

The new calls:

- **`builder.AddDotnetProject("migrations", "../Shortly.MigrationService/Shortly.MigrationService.csproj")`** adds a .NET project as a resource. The first argument is the resource name, the second is the path to the project file, relative to the AppHost project's folder. Aspire builds the project and starts it as a process on your machine. The ports of a web project come from the `https` profile in the project's own `Properties/launchSettings.json`. The AppHost needs no `<ProjectReference>` to the project. That is the "path-based registration" in the comment.
- **`.WithReference(db)`** gives the project the connection string of the `shortlydb` database. `.WithReference(redis)` gives it the connection string of Redis, and `.WithReference(keycloak)` the URL of Keycloak. Each service gets only what it references: `migrations` knows the database and nothing else, and `redirect-api` knows nothing about Keycloak. You look at the result in step 2.11.
- **`.WaitFor(db)`** holds the project back until `shortlydb` is healthy. Without it, all resources start at the same moment, and a service that connects to SQL Server in its first second would fail on a cold start.
- **`.WithExternalHttpEndpoints()`** marks the endpoints of a resource as public: reachable by users from outside the system. The Redirect API and the web app are what end users open. With `aspire run` it changes nothing, because everything is on `localhost`. It matters when you deploy in [module 11](11-deploy-with-docker-compose.md).
- **`builder.AddJavaScriptApp("web", "../shortly-web", "start")`** adds an npm application: the folder `../shortly-web` and the npm script `start`. Aspire runs `npm run start`, which is `ng serve`, the Angular dev server (see `scripts` in `shortly-web/package.json`). The third argument is needed because the default script name is `dev`, and an Angular project has no such script. Aspire also adds a helper resource, `web-installer`, that runs `npm install` before `web` starts.
- **`.WithHttpEndpoint(targetPort: 4200)`** tells Aspire that the process listens for HTTP on port 4200, the default port of `ng serve`. Aspire can't know which port an arbitrary npm script opens. Without this line, `web` would run but have no URL in the dashboard. `targetPort` is the port of the process. Aspire puts a proxy with a random port in front of it, as it does for the .NET projects.
- **`.WithReference(adminApi)`** on `web` gives the Angular dev server the URL of the Admin API. Module 10 uses it.

The variables `migrations` and `redirectApi` aren't used yet. Module 4 uses `migrations`.

Build the whole solution:

```powershell
dotnet build Shortly.sln
```

> **✅ Checkpoint:** The build ends with `Build succeeded.`, `0 Warning(s)` and `0 Error(s)`.

## 2.10 Run the whole system

In **terminal 1**:

```powershell
aspire run
```

Open the new `Dashboard:` link. The link from the earlier run no longer works, because the token is new on every start.

When the link has appeared, go to **terminal 2**, wait for the last resource in the chain and list them all:

```powershell
aspire wait web --timeout 600
aspire describe
```

The first command ends with a line like `✅ Resource 'web' is healthy. (12.4s)`. The table now has nine rows (again shown without the dashboard links in the Name column):

```text
Name           Type                 State                    Health   URLs
admin-api      Project              Running                  Healthy  https://localhost:<port>, http://localhost:<port>
keycloak       Keycloak             Running                  Healthy  https://localhost:8080
migrations     Project              Running                  Healthy  -
redirect-api   Project              Running                  Healthy  https://localhost:<port>, http://localhost:<port>
redis          Redis                Running                  Healthy  tcp://localhost:<port>, rediss://localhost:<port>
shortlydb      SQL Server Database  Running                  Healthy  -
sql            SQL Server           Running                  Healthy  tcp://localhost:<port>
web            JavaScript           Running                  Healthy  http://localhost:<port>
web-installer  Executable           Finished (exit code: 0)  -        -
```

The dashboard's Overview page shows the same nine resources:

![The Overview page with all nine resources of Shortly](images/m02-overview-all-resources.png)

What to notice:

- **This start took seconds, not minutes.** The images were already on your machine, and more than that: the three containers were still running. In terminal 2, run `docker ps --format "table {{.Names}}\t{{.Status}}"`. The STATUS of `sql`, `redis` and `keycloak` shows that they have been up since step 2.3. `Ctrl+C` stopped the AppHost and left them alone, as `ContainerLifetime.Persistent` asks.
- **`web-installer`** is `Finished`, with exit code 0. It ran `npm install` and exited. A resource that has done its job and exited successfully is not an error. It is indented under `web`, because it belongs to it.
- **`migrations`** is `Running`. It is still the worker from the template, which writes one log line per second. Select it and look at its **Console** panel. Module 4 turns it into a program that migrates the database and exits.
- **The source** in each row shows where the resource comes from: an image for the containers, a `.csproj` file for the projects, `npm` for the Angular app. One list, three very different kinds of things.
- The **Filter** box and the **Group resources** button above the list (group by resource type or by state) help when a list gets long. To return to the full-width list after selecting a resource, select **All resources**.

Try the two things that already answer:

1. In the dashboard, select the URL in the `web` row. The browser shows the placeholder page of a new Angular app, and the browser tab is titled `ShortlyWeb`. The port in this URL belongs to Aspire's proxy and changes on every run. `http://localhost:4200` shows the same page: that is the dev server itself.
2. Copy the `https` URL of `admin-api` from the dashboard and add `/health` in the browser's address bar. The page says `Healthy`. (The address without `/health` gives a 404. The API has no controllers yet.)

> **✅ Checkpoint:** `aspire describe` shows eight resources as `Running` and `Healthy` and `web-installer` as `Finished (exit code: 0)`. The `web` URL shows the Angular placeholder page, and `<admin-api URL>/health` shows `Healthy`.

## 2.11 Follow a reference into a service

`WithReference` promised that the services get connection strings and URLs. Check it.

In the dashboard, on the **Overview** page, select `admin-api`. Scroll the resource details down to the **Environment variables** panel. It lists every environment variable that Aspire set when it started the process. The values are hidden behind dots, because some of them are secrets.

Type `ConnectionStrings` in the panel's own filter box (**Filter environment variables**, in the panel's heading, not the Filter box above the resource list). Two rows remain. When the panel is narrow, the dashboard cuts long names short, for example `ConnectionStrings__shortl…`:

![The Environment variables panel of admin-api, filtered on ConnectionStrings](images/m02-admin-api-environment.png)

| Variable | Comes from |
|---|---|
| `ConnectionStrings__redis` | `.WithReference(redis)` |
| `ConnectionStrings__shortlydb` | `.WithReference(db)` |

Point at the value of `ConnectionStrings__shortlydb` and select the eye button at the end of the row (**Show value**). The value has this shape:

```text
Server=127.0.0.1,23400;User ID=sa;Password=<generated>;TrustServerCertificate=true;Initial Catalog=shortlydb
```

Every part of it is something you have already met:

- `127.0.0.1,23400` is the **host port** of the SQL Server container. Compare it with `docker port $sql` in terminal 2. The service runs on your machine, so it gets the host address, not the container port 1433.
- `Password=` is the generated `sa` password, the same value as `MSSQL_SA_PASSWORD` in the container.
- `Initial Catalog=shortlydb` is there because the reference is to the database resource `db`, not to the server.

Show the value of `ConnectionStrings__redis` too. It looks like `localhost:23401,password=<generated>,ssl=true`: the host port that maps to Redis's TLS port, and the Redis password.

> **Why the double underscore?** .NET configuration reads environment variables and treats `__` as the separator between levels. The variable `ConnectionStrings__shortlydb` becomes the configuration key `ConnectionStrings:shortlydb`, so `builder.Configuration.GetConnectionString("shortlydb")` finds it, exactly as if it stood in the `ConnectionStrings` section of `appsettings.json`. The name after the underscores is the resource name. From module 4 on, the services ask for the connection string by that name.

Now clear the filter box and type `keycloak`. Two rows:

| Variable | Value | Used by |
|---|---|---|
| `services__keycloak__https__0` | `https://localhost:8080` | .NET service discovery: lets code use the address `https://keycloak` |
| `KEYCLOAK_HTTP` | `https://localhost:8080` | Anything that just wants the URL in a variable. The name is the resource name and the endpoint name (Keycloak's endpoint is called `http`), in capitals. |

Keycloak has no connection string. It has an HTTP endpoint, so a reference to it produces URLs. `web` got the same two kinds of variables for `admin-api`. Select `web`, filter on `admin`, and you find `services__admin-api__https__0`, `services__admin-api__http__0`, `ADMIN_API_HTTPS` and `ADMIN_API_HTTP`.

The same information is available in the terminal. Secret values are replaced by `null` there:

```powershell
aspire describe admin-api --format Json | Select-String 'ConnectionStrings__|keycloak'
```

```text
        "ConnectionStrings__redis": null,
        "ConnectionStrings__shortlydb": null,
        "KEYCLOAK_HTTP": "https://localhost:8080",
        "services__keycloak__https__0": "https://localhost:8080",
```

Run the same command with `migrations` in place of `admin-api`. It prints only the `ConnectionStrings__shortlydb` line. A service gets what it references, and nothing more.

### The relationships

Select `admin-api` again and find the **Relationships** panel in the resource details:

![The Relationships panel of admin-api](images/m02-admin-api-relationships.png)

It is a small graph with `admin-api` in the middle: `web` on the left with an arrow to `admin-api`, and arrows from `admin-api` to `keycloak`, `redis` and `shortlydb`. Each arrow is one `WithReference` call in `AppHost.cs`. The boxes are links: select `shortlydb` and you see its own relationships, to its parent `sql` and to the three projects that reference it. This panel is the quickest way to answer "who depends on this?".

### The proxy in front of a project

One last look at `admin-api`. Compare two panels in its resource details:

- **Endpoints** lists `https://localhost:<port>` and `http://localhost:<port>`. These are the ports from `Shortly.Admin.Api/Properties/launchSettings.json`.
- **Console** contains two lines `Now listening on: https://localhost:<other port>` and `Now listening on: http://localhost:<other port>`, with different ports.

The ports under Endpoints belong to Aspire's proxy, and the ports in the console are where the process really listens. This is the third kind of port number from the [concepts](#three-kinds-of-port-numbers). Use the Endpoints addresses. The others change on every start.

> **✅ Checkpoint:** The `aspire describe admin-api ...` command prints the four lines above. With `migrations` it prints only the `ConnectionStrings__shortlydb` line.

## 2.12 Sign in to the Keycloak admin console

Keycloak has a web interface for administrators, the **admin console**. You build Shortly's login configuration there in module 8. For now, just confirm that you can get in.

The Keycloak integration created an administrator named `admin` with a generated password. Find the password in the dashboard: select `keycloak` on the Overview page, scroll to the **Environment variables** panel and type `KC_BOOTSTRAP` in its filter box.

![The Environment variables panel of keycloak with the two KC_BOOTSTRAP variables](images/m02-keycloak-admin-password.png)

Two rows remain: `KC_BOOTSTRAP_ADMIN_USERNAME` and `KC_BOOTSTRAP_ADMIN_PASSWORD` (cut short to `KC_BOOTSTRAP_ADMIN_U…` and `KC_BOOTSTRAP_ADMIN_P…` when the panel is narrow). These are the variables through which the Keycloak image takes its first administrator. Select the eye button (**Show value**) on the password row to see the password.

The password contains special characters, so copy it. The easiest way is from terminal 2:

```powershell
aspire secret get Parameters:keycloak-password | Set-Clipboard
```

This puts the password on the clipboard without showing it.

> **Where does the password live?** `AddKeycloak` created a **parameter** called `keycloak-password`. A parameter is a named value that the AppHost needs but that isn't written in `AppHost.cs`. This one is a secret with a generated default value. Aspire saves generated secrets in the AppHost's secret store, the file outside your repository that the `UserSecretsId` in `Shortly.AppHost.csproj` points to (module 1). `AddSqlServer` and `AddRedis` did the same: the store also contains `Parameters:sql-password` and `Parameters:redis-password`. `aspire secret list` prints all entries **with their values**, so don't run it while you share your screen. The values must be saved, because the volumes remember them: the SQL Server volume was initialised with this `sa` password, and a new random password on the next run would lock Aspire out of its own database.

Open **https://localhost:8080** in the browser, or select the URL in the `keycloak` row of the dashboard. Keycloak shows the page **Sign in to your account**. Enter:

- **Username or email:** `admin`
- **Password:** paste the password

Select **Sign In**. You land in the admin console, on a page titled **master realm** with the heading **Welcome to Keycloak**. A yellow bar at the top says `You are logged in as a temporary admin user.` That is expected in development.

Don't change anything here. [Module 8](08-oauth-oidc-and-keycloak.md) explains what a realm is and takes you through the console.

> **✅ Checkpoint:** You are signed in to the Keycloak admin console at `https://localhost:8080` and see the page **master realm**.

## 2.13 What survives a stop?

You now test the two settings from the [concepts](#the-lifetime-of-a-container-and-the-lifetime-of-its-data): the persistent lifetime and the data volume. Redis is the test object, because it starts in a second.

### Write some data

In **terminal 2** (the AppHost is running), store a value in Redis and tell Redis to write its data to disk:

```powershell
docker exec $redis sh -c 'redis-cli -p 6380 -a "$REDIS_PASSWORD" --no-auth-warning SET course:greeting "hello from module 2"'
docker exec $redis sh -c 'redis-cli -p 6380 -a "$REDIS_PASSWORD" --no-auth-warning SAVE'
```

Both commands normally answer `OK`. If the second one answers `ERR Background save already in progress` instead, Redis started a snapshot of its own at that moment: wait a second and run the `SAVE` line again until it answers `OK`. Redis keeps its data in memory and saves a snapshot to the folder `/data` from time to time (once a minute if something changed, the way the integration configures it). `SAVE` forces a snapshot now, so the experiment doesn't depend on timing. And `/data` is where the volume is mounted (step 2.8).

Note the ID of the Redis container:

```powershell
docker ps --filter "name=$redis" --format "table {{.Names}}\t{{.ID}}\t{{.Status}}"
```

```text
NAMES            CONTAINER ID   STATUS
redis-5782b124   2bc0d04b0c64   Up 25 minutes
```

### Stop the AppHost

In **terminal 1**, press `Ctrl+C`. The AppHost stops: the dashboard, the three .NET services and the Angular dev server are gone. Now, in terminal 2:

```powershell
docker ps --format "table {{.Names}}\t{{.ID}}\t{{.Status}}"
```

```text
NAMES               CONTAINER ID   STATUS
keycloak-5782b124   c616805b690c   Up 25 minutes
redis-5782b124      2bc0d04b0c64   Up 25 minutes
sql-5782b124        073e68f895df   Up 25 minutes
```

The three containers are still running, with the same IDs. That is `ContainerLifetime.Persistent`. Only the `tunnel-proxy` helper is gone. (If it is still listed, run the command again: it is removed a few seconds after the AppHost stops.) `https://localhost:8080` still answers, and so does Redis:

```powershell
docker exec $redis sh -c 'redis-cli -p 6380 -a "$REDIS_PASSWORD" --no-auth-warning GET course:greeting'
```

```text
hello from module 2
```

Nothing surprising yet: the container never stopped, so of course the value is there.

### Stop the container

Now do what a restart of Windows or Docker Desktop does: stop the container.

```powershell
docker stop $redis
```

The command takes about ten seconds. `docker stop` first asks the main process of the container to shut down, waits ten seconds, and then ends it by force. List the container again, this time with `-a`:

```powershell
docker ps -a --filter "name=$redis" --format "table {{.Names}}\t{{.ID}}\t{{.Status}}"
```

```text
NAMES            CONTAINER ID   STATUS
redis-5782b124   2bc0d04b0c64   Exited (137) 5 seconds ago
```

`docker ps` lists only running containers. `docker ps -a` lists all of them. The container still exists, with its file system, but no process runs in it. `Exited (137)` means it was ended by force.

Start the AppHost again. In **terminal 1**:

```powershell
aspire run
```

In **terminal 2**:

```powershell
aspire wait redis
docker ps --filter "name=$redis" --format "table {{.Names}}\t{{.ID}}\t{{.Status}}"
```

```text
NAMES            CONTAINER ID   STATUS
redis-5782b124   1ed4cc7a52ab   Up 10 seconds
```

Same name, **different container ID**. Aspire found the persistent container stopped, removed it and created a new one. Everything the old container had written to its own file system is gone. Is the value gone too?

```powershell
docker exec $redis sh -c 'redis-cli -p 6380 -a "$REDIS_PASSWORD" --no-auth-warning GET course:greeting'
```

```text
hello from module 2
```

It is still there. The snapshot was in the **volume**, the new container got the same volume mounted at `/data`, and Redis loaded the snapshot when it started. This is what `WithDataVolume()` is for, and it is why the persistent lifetime alone would not be enough: without the volume, your database would be empty after every restart of your computer.

> **✅ Checkpoint:** After the restart, the Redis container has a new container ID, and `GET course:greeting` still prints `hello from module 2`.

## 2.14 Reset a resource

Sometimes you want the opposite: a clean start. A reset has two parts, the container and the volume, and now you know why both are needed.

In **terminal 1**, stop the AppHost with `Ctrl+C`.

In **terminal 2**, get the name of the Redis volume from the container and try to remove it. The removal fails with an error, and that is the point of this step:

```powershell
$redisVolume = docker inspect $redis --format "{{range .Mounts}}{{.Name}}{{end}}"
$redisVolume
docker volume rm $redisVolume
```

```text
shortly.apphost-5782b1242f-redis-data
Error response from daemon: remove shortly.apphost-5782b1242f-redis-data: volume is in use - [1ed4cc7a52ab...]
```

The error is expected. Docker refuses to remove a volume while a container uses it, even a stopped container. Remove the container first, then the volume:

```powershell
docker rm -f $redis
docker volume rm $redisVolume
```

Each command prints the name of what it removed. `docker rm` removes a container, and `-f` (force) stops it first if it is running.

Start the AppHost again. In **terminal 1**:

```powershell
aspire run
```

In **terminal 2**:

```powershell
aspire wait redis
docker exec $redis sh -c 'redis-cli -p 6380 -a "$REDIS_PASSWORD" --no-auth-warning GET course:greeting'
```

The second command prints an empty line. That is how `redis-cli` shows "no such key". Aspire created a new container *and* a new, empty volume (`docker volume ls --filter "name=shortly"` lists your three volumes again). Redis has been reset. SQL Server and Keycloak were not touched.

The ways to stop and reset, from mild to thorough:

| What you want | How | What is left |
|---|---|---|
| Stop working on Shortly for a moment | `Ctrl+C` in terminal 1 | Containers running, data kept |
| Free the memory the containers use (SQL Server and Keycloak take more than 1 GB each) | `Ctrl+C`, then `docker stop $sql $redis $keycloak` | Containers stopped, data kept. The next `aspire run` creates new containers, which takes about half a minute |
| Reset one resource | `Ctrl+C`, then `docker rm -f` for the container and `docker volume rm` for its volume, as above | The other resources are untouched |
| Remove all persistent containers of this AppHost but keep the data | **While `aspire run` is running**, in terminal 2: `aspire stop --force` | Volumes |
| Reset everything: database, Redis data and all Keycloak configuration | **While `aspire run` is running**, in terminal 2: `aspire stop --force --volumes` | Nothing. The next `aspire run` starts as in step 2.3, but without the image downloads |

`aspire stop` works on a running AppHost. It also stops the `aspire run` in terminal 1. Quitting Docker Desktop has the same effect as the `docker stop` row.

> **Note:** None of these removes the passwords from the secret store, and that is good: new containers and volumes are created with the same passwords. Don't delete the secrets while the volumes still exist. See [Troubleshooting](#troubleshooting).

> **✅ Checkpoint:** After the reset, `GET course:greeting` prints an empty line, and `aspire describe` shows all resources `Running` and `Healthy` again (and `web-installer` as `Finished`).

Stop the AppHost with `Ctrl+C` in terminal 1 before you go on to the commit.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `aspire run` reports a container runtime error, or the containers never reach `Running` | Docker Desktop isn't running, or it is in Windows container mode. | Start Docker Desktop and wait for **Engine running**. `docker version --format '{{.Server.Os}}'` must print `linux`. Then run `aspire run` again. `aspire doctor` shows what Aspire sees. |
| The first run seems to hang with containers not `Running` | The images are still downloading. | Wait. To see the download, run `docker pull mcr.microsoft.com/mssql/server:2022-latest` in terminal 2: it shows the progress, or the real error if your network blocks the registry. |
| `keycloak` doesn't reach `Running`, and the message says that port 8080 is already allocated or in use | Another program uses host port 8080. | Find it: `Get-Process -Id (Get-NetTCPConnection -LocalPort 8080 -State Listen).OwningProcess`. Stop that program and run `aspire run` again. Don't change the port in `AppHost.cs`: modules 8 to 10 rely on 8080. |
| Build error `CS1061` saying that `IDistributedApplicationBuilder` has no definition for `AddSqlServer`, `AddRedis`, `AddKeycloak` or `AddJavaScriptApp` | The hosting integration isn't installed. | Compare `Shortly.AppHost.csproj` with step 2.1 and add the missing package. |
| Build errors saying that a file is being used by another process (for example `MSB3027` or `MSB3021`) | The AppHost (and with it a service) is still running. | Stop it with `Ctrl+C` in terminal 1, or with `aspire stop`, then build again. |
| `aspire add` prints `Failed to search NuGet source '...'` | A private NuGet feed in your NuGet configuration can't be reached. | Ignore it if the last line says `was added successfully`. |
| A `docker` command fails with `requires at least 1 argument` or `requires at least 2 arguments` | `$sql`, `$redis` or `$keycloak` is empty: you are in a new terminal, or the containers weren't running when you set the variables. | Run the four lines from step 2.4 again while the containers are running. |
| `docker exec $redis ...` fails with an error that names a second container, such as `exec: "redis-...": executable file not found` | The variable holds more than one name, because another Aspire solution has containers on this machine. Print it to check: `$redis`. | Use the `aspire describe ... ConvertFrom-Json` lines in the note in step 2.4. |
| `redis-cli` prints `NOAUTH Authentication required.` | No password was given. | Use the form with `sh -c '... -a "$REDIS_PASSWORD" ...'`, with single quotes outside. |
| `redis-cli` prints `Error: Connection reset by peer` | You connected to port 6379, which expects TLS. | Add `-p 6380` as in step 2.7. |
| `redis-cli` still prints an authentication error, or `sqlcmd` prints `Login failed`, although you used the variable | The outer quotes are double quotes, so PowerShell replaced `$REDIS_PASSWORD` or `$MSSQL_SA_PASSWORD` with an empty string before Docker saw it. | Single quotes around the whole `sh -c` text, double quotes inside. |
| `docker volume rm` says `volume is in use` | A container, running or stopped, still uses the volume. | Remove the container first: `docker rm -f <name>`. |
| `web` has no URL in the dashboard | `.WithHttpEndpoint(targetPort: 4200)` is missing. | Compare `AppHost.cs` with step 2.9. |
| `web` fails, and its console log says `Missing script: "dev"` | The third argument of `AddJavaScriptApp`, `"start"`, is missing. | Compare `AppHost.cs` with step 2.9. |
| `web` fails, and its console log says that port 4200 is already in use | Another `ng serve` is running, perhaps in a forgotten terminal. | Stop it, then start `web` again with the start button in its row in the dashboard, or restart the AppHost. |
| The browser warns about the certificate of `https://localhost:8080` | The development certificate isn't trusted. Aspire gives it to Keycloak. | Stop the AppHost, run `dotnet dev-certs https --trust`, restart the browser and run `aspire run` again. |
| Keycloak rejects `admin` with the password | The password was typed, or copied with a space. | Copy it with `aspire secret get Parameters:keycloak-password \| Set-Clipboard` and paste it. |
| `sql` stays unhealthy, and its console log shows `Login failed for user 'sa'` | The password in the secret store doesn't match the one the volume was initialised with. This happens if the secrets were deleted, or if you copied the solution to a new folder with the same volumes. | Reset everything with `aspire stop --force --volumes` while `aspire run` is running, then run `aspire run` again. |
| The dashboard link shows a login page | The link is from an earlier run. | Use the `Dashboard:` link of the current `aspire run`, or get it with `aspire ps`. |

## Recap

You built the application model of Shortly:

- Four hosting integrations in `Shortly.AppHost.csproj`: SQL Server, Redis, Keycloak and JavaScript.
- `AppHost.cs` with three containers that have data volumes and a persistent lifetime, the database `shortlydb`, the three .NET projects registered by path with `AddDotnetProject`, and the Angular dev server registered with `AddJavaScriptApp`.
- References from each service to exactly the resources it uses, and `WaitFor` so that nothing starts before its dependencies are healthy.

And you learned:

- A **hosting integration** is a NuGet package that adds a resource type to the AppHost. `aspire add` and `dotnet add package` both add one `PackageReference` line.
- When the AppHost runs, Aspire uses **Docker** for the container resources: it pulls images, and creates a network, volumes and containers with port mappings and environment variables. You can inspect all of it with `docker ps`, `docker images`, `docker port`, `docker inspect`, `docker logs`, `docker exec`, `docker network ls` and `docker volume ls`.
- An **image** name is registry, repository and tag. A **container** is a running instance of an image and has its own name, ID and lifetime.
- A **port mapping** connects a host port on `127.0.0.1` to a container port. Aspire picks random host ports, except where you fix one (`port: 8080` for Keycloak). Projects get a **proxy** in front of their real ports.
- `ContainerLifetime.Persistent` keeps a **container** running when the AppHost stops. `WithDataVolume()` keeps the **data** when the container is replaced. A full reset removes both the container and the volume.
- `WithReference` turns into **environment variables**: `ConnectionStrings__<name>` for resources with a connection string, and `services__<name>__<scheme>__0` plus `<NAME>_<ENDPOINT>` for resources with HTTP endpoints. The dashboard shows them, with secret values hidden.
- Generated passwords are **parameters**, saved in the AppHost's secret store. `aspire secret get Parameters:keycloak-password` reads one.
- In the dashboard: the **Overview** list, the **resource details** with the Status, Endpoints, Properties, Environment variables, Volumes and Relationships panels, and the **Console logs** page.

## Check your understanding

1. You press `Ctrl+C` in the terminal that runs `aspire run`. Afterwards `docker ps` still lists `sql-...`, `redis-...` and `keycloak-...`. Is that a bug?

   <details><summary>Answer</summary>

   No. The three containers have `.WithLifetime(ContainerLifetime.Persistent)`, which tells Aspire to leave them running when the AppHost stops and to reuse them on the next run. That is what makes later starts fast. The .NET services, the Angular dev server, the dashboard and the `tunnel-proxy` helper have the default lifetime and do stop.

   </details>

2. Suppose you removed `.WithDataVolume()` from the SQL Server resource but kept the persistent lifetime. When would you lose the database?

   <details><summary>Answer</summary>

   Whenever the container is replaced by a new one: after a restart of Windows or Docker Desktop (Aspire finds the container stopped and creates a new one), after `docker rm`, after `aspire stop --force`, or when a change to the resource's configuration in `AppHost.cs` makes Aspire create it again. Without a volume the database files are in the container's own file system, which disappears with the container. A plain `Ctrl+C` and `aspire run` would not lose it, because the same container keeps running.

   </details>

3. `docker ps` shows `127.0.0.1:23400->1433/tcp` for the SQL Server container. Which of the two ports is in the connection string that `admin-api` gets, and why?

   <details><summary>Answer</summary>

   The host port, 23400 (`Server=127.0.0.1,23400`). `admin-api` runs as a process on your machine, outside the container network, so it can reach SQL Server only through the port that Docker opened on the host. Port 1433 exists only inside the container (and for other containers on the same Docker network, which would use `sql:1433`).

   </details>

4. `migrations` has `.WithReference(db).WaitFor(db)`. What would change if you removed only `.WaitFor(db)`? And if you removed only `.WithReference(db)`?

   <details><summary>Answer</summary>

   Without `WaitFor`, the migration service would start at the same moment as SQL Server instead of waiting until the database is healthy. It would still get the connection string, but on a cold start it could try to connect before the server accepts connections. Without `WithReference`, it would wait for the database but not get the `ConnectionStrings__shortlydb` variable, so it would have no idea where the database is. `WaitFor` is about order, `WithReference` is about configuration.

   </details>

5. Keycloak in the container serves HTTPS on port 8443, and the dashboard shows `https://localhost:8080`. Where is that translation defined, and how can you see it?

   <details><summary>Answer</summary>

   In the port mapping of the container. `AddKeycloak("keycloak", port: 8080)` asks for host port 8080, and the integration knows that the container port is 8443. Aspire passes both to Docker when it creates the container. `docker port $keycloak` (or the PORTS column of `docker ps`) shows `8443/tcp -> 127.0.0.1:8080`.

   </details>

## Commit

Make sure the AppHost is stopped (`Ctrl+C` in terminal 1). In the `Shortly` folder:

```powershell
git add .
git status --short
```

Exactly two files are staged:

```text
M  Shortly.AppHost/AppHost.cs
M  Shortly.AppHost/Shortly.AppHost.csproj
```

No passwords are in this list. The generated secrets are in the secret store in your user profile, not in the repository. (`git add .` may print warnings that `LF will be replaced by CRLF`. They are harmless, as in module 1.)

```powershell
git commit -m "Model the AppHost: SQL Server, Redis, Keycloak, .NET services and Angular"
```

The containers may keep running. Module 3 doesn't need them, but module 4 does, and they will be ready.

---

Next: [Module 3: Data layer (EF Core)](03-data-layer.md)
