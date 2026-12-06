# Module 1: Scaffold the solution

> **Time:** about 60 minutes · **You need:** [Module 0](00-introduction.md) finished (all tools installed and verified)

## What you'll learn

- What an Aspire AppHost project consists of, file by file
- What the ServiceDefaults project sets up (OpenTelemetry, health checks, service discovery, resilience) and why every service calls `AddServiceDefaults()`
- What `aspire.config.json` is for
- How to start and stop an Aspire application with the `aspire` CLI
- How to sign in to the Aspire dashboard and where its five pages are

## Where you are

You have the tools from module 0 and no code. Confirm the two tools this module depends on most:

```powershell
aspire --version
dotnet new details Aspire.ProjectTemplates
```

The first should print a version that starts with `17.`, the second should contain `Package version: 17.0.1`. If not, go back to [0.4](00-introduction.md#04-aspire-cli-17) and [0.5](00-introduction.md#05-aspire-project-templates).

## Concepts

### What "scaffold" means here

In this module you create every project of the solution, empty, and connect them to each other. You write no feature code yet. At the end you have this:

```text
Shortly/
├── .gitignore
├── aspire.config.json            tells the aspire CLI where the AppHost is
├── Shortly.sln
├── Shortly.AppHost/              the AppHost: describes and starts the system
├── Shortly.ServiceDefaults/      shared setup: telemetry, health checks, service discovery, resilience
├── Shortly.Data/                 class library for the EF Core model (module 3)
├── Shortly.MigrationService/     worker that applies migrations (module 4)
├── Shortly.Admin.Api/            Web API with controllers (module 5)
├── Shortly.Redirect.Api/         Web API with controllers (module 6)
└── shortly-web/                  Angular app (module 10)
```

The course uses the word **service** for the three .NET projects that run as their own process: `Shortly.MigrationService`, `Shortly.Admin.Api` and `Shortly.Redirect.Api`.

### Two projects come from Aspire, the rest are ordinary

Only `Shortly.AppHost` and `Shortly.ServiceDefaults` are Aspire-specific. Module 0 introduced them:

- The **AppHost** describes the system and starts it. There is exactly one, and nothing references it.
- **ServiceDefaults** is a class library that every service references. It switches on the things each service needs to be a good citizen in a distributed system.

The other four .NET projects come from the standard `classlib`, `worker` and `webapi` templates, and the Angular app comes from `ng new`. That is worth noticing: an application doesn't have to be "an Aspire application" to be part of an Aspire system. The only Aspire-related change you make to the services in this module is one project reference and one or two lines in `Program.cs`.

### What you do after the templates have run

Templates give you a starting point, with sample code you don't want and without the connections between the projects. So this module is a sequence of `dotnet new` commands followed by a few edits you make by hand: add two lines to each `Program.cs`, delete the weather forecast sample, and fix one line in each `.http` file. Between the commands you stop and read what the Aspire templates generated, because that is where this module's learning is.

## 1.1 Create the folder and the git repository

Choose where the solution will live. The course calls it **the `Shortly` folder**, and the examples use `C:\Courses\Shortly`. Every command in the course runs in this folder unless the text says otherwise.

Create the folder and go into it:

```powershell
mkdir C:\Courses\Shortly
cd C:\Courses\Shortly
```

Create an empty git repository with `main` as the branch name:

```powershell
git init -b main
```

Create a `.gitignore` file from the .NET SDK's template:

```powershell
dotnet new gitignore
```

A `.gitignore` file lists files that git should leave alone. This one covers what .NET produces and you don't want in a repository: `bin/` and `obj/` folders, the `.vs/` folder, `*.user` files. It also ignores `node_modules/` and `.env` files, which matters later in the course. The Angular app will bring its own `.gitignore` for its own folder.

> **✅ Checkpoint:** `Get-ChildItem -Force` lists a `.git` folder and a `.gitignore` file, and nothing else.

## 1.2 Create the AppHost and ServiceDefaults

Create the Aspire part of the solution with the `aspire` template. Its full name is "Aspire Empty App":

```powershell
dotnet new aspire -n Shortly -o . -f net11.0
```

| Option | Meaning |
|---|---|
| `-n Shortly` | The name. The template uses it as a prefix: `Shortly.sln`, `Shortly.AppHost`, `Shortly.ServiceDefaults`. |
| `-o .` | Create the files in the current folder. Without it, `dotnet new` would create a subfolder `Shortly` inside the `Shortly` folder. |
| `-f net11.0` | Target .NET 11. **Don't leave this out:** the template's default is `net10.0`. |

The command ends with `Restore succeeded.` You now have:

```text
Shortly/
├── .gitignore
├── aspire.config.json
├── Shortly.sln
├── Shortly.AppHost/
│   ├── AppHost.cs
│   ├── appsettings.json
│   ├── appsettings.Development.json
│   ├── Properties/launchSettings.json
│   └── Shortly.AppHost.csproj
└── Shortly.ServiceDefaults/
    ├── Extensions.cs
    └── Shortly.ServiceDefaults.csproj
```

> **Why `dotnet new aspire` and not `aspire new`?** The Aspire CLI has its own command for new applications, `aspire new`. In Aspire 17 its empty template creates a *single-file* AppHost (one `apphost.cs` file without a project) and no ServiceDefaults project, and it refuses to write into a folder that isn't empty. This course uses a *project-based* AppHost, a normal `.csproj` that you can open in any editor together with the rest of the solution. The `dotnet new aspire` template creates exactly that.

> **✅ Checkpoint:** Run `dotnet sln Shortly.sln list`. It prints two projects:
>
> ```text
> Project(s)
> ----------
> Shortly.AppHost\Shortly.AppHost.csproj
> Shortly.ServiceDefaults\Shortly.ServiceDefaults.csproj
> ```

## 1.3 Read the AppHost project

Don't change anything in this step. Open the `Shortly` folder in your editor (`code .` for VS Code, or open `Shortly.sln` in Visual Studio) and read the files as the text goes through them.

### `Shortly.AppHost/AppHost.cs`

```csharp
var builder = DistributedApplication.CreateBuilder(args);

builder.Build().Run();
```

This is the whole AppHost program, and it follows the same pattern as an ASP.NET Core `Program.cs`: create a builder, add things to it, build, run.

- `DistributedApplication.CreateBuilder(args)` creates the builder for the **application model**: the list of resources and how they relate. Between this line and the last one you will add resources in module 2, with calls such as `builder.AddRedis("redis")`.
- `builder.Build().Run()` builds the model and runs it: it starts every resource and the dashboard, and blocks until you stop it.

There are no resources between the two lines yet. An AppHost with an empty model is still a working program: it starts the dashboard and nothing else. You will run it in step 1.11.

### `Shortly.AppHost/Shortly.AppHost.csproj`

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net11.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <UserSecretsId>...</UserSecretsId>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Aspire.Hosting.AppHost" Version="17.0.1" />
    <PackageReference Include="Aspire.Hosting.Dotnet" Version="17.0.1" />
  </ItemGroup>

</Project>
```

- It is a plain console application (`Microsoft.NET.Sdk`, `OutputType` `Exe`). What makes it an AppHost is the package **`Aspire.Hosting.AppHost`**, which contains `DistributedApplication`, the dashboard and the machinery that starts processes and containers.
- **`Aspire.Hosting.Dotnet`** adds the ability to run .NET projects as resources. It provides the `AddDotnetProject` method that you use in module 2.
- **`UserSecretsId`** connects the project to the .NET user secrets store, a file in your Windows user profile, outside the repository. Aspire uses it for values that must not be committed, such as the generated SQL Server password you will meet in module 2. Your GUID differs from everyone else's.
- Check that `TargetFramework` is `net11.0`. If it says `net10.0`, you left out `-f net11.0`: see [Troubleshooting](#troubleshooting).

> **Note:** Older Aspire material shows an AppHost project file that starts with `<Project Sdk="Aspire.AppHost.Sdk/...">` or contains an `<Sdk Name="Aspire.AppHost.Sdk" ... />` line, and that has a `<ProjectReference>` to every service. In Aspire 17 that SDK is deprecated. The AppHost is an ordinary project with package references, and it finds the services by path, not by project reference.

### `Shortly.AppHost/Properties/launchSettings.json`

Open the file and look at the `https` profile. With your own port numbers it looks like this:

```json
"https": {
  "commandName": "Project",
  "dotnetRunMessages": true,
  "launchBrowser": true,
  "applicationUrl": "https://localhost:17181;http://localhost:15073",
  "environmentVariables": {
    "ASPNETCORE_ENVIRONMENT": "Development",
    "DOTNET_ENVIRONMENT": "Development",
    "ASPIRE_DASHBOARD_OTLP_ENDPOINT_URL": "https://localhost:21274",
    "ASPIRE_RESOURCE_SERVICE_ENDPOINT_URL": "https://localhost:22168"
  }
}
```

Three addresses are defined here, all for the dashboard:

| Setting | What it is |
|---|---|
| `applicationUrl` | The address of the **dashboard** in your browser. |
| `ASPIRE_DASHBOARD_OTLP_ENDPOINT_URL` | The address where the dashboard **receives telemetry** (logs, traces, metrics) from your services. OTLP is the OpenTelemetry Protocol; more about it in step 1.4. |
| `ASPIRE_RESOURCE_SERVICE_ENDPOINT_URL` | The address where the dashboard **asks the AppHost** which resources exist, what state they are in and what they print. |

The template picked random ports, so yours are different. You never need to type them: the `aspire` CLI prints the dashboard link when it starts.

### `aspire.config.json`

This file is in the `Shortly` folder, next to the solution file:

```json
{
  "appHost": {
    "path": "Shortly.AppHost/Shortly.AppHost.csproj"
  }
}
```

It is the configuration file of the `aspire` CLI for this repository. The one setting in it tells the CLI which project is the AppHost. Because of it, you can type `aspire run`, `aspire add` or `aspire describe` in the `Shortly` folder (or any folder below it) and the CLI knows which AppHost you mean. The file belongs in git, so everyone who clones the repository gets the same behaviour.

> **✅ Checkpoint:** You have found the two `PackageReference` lines with version `17.0.1` and `<TargetFramework>net11.0</TargetFramework>` in `Shortly.AppHost.csproj`, and you can point at the dashboard address in `launchSettings.json`.

## 1.4 Read the ServiceDefaults project

Again, don't change anything. This project has two files.

### `Shortly.ServiceDefaults/Shortly.ServiceDefaults.csproj`

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <IsAspireSharedProject>true</IsAspireSharedProject>
  </PropertyGroup>

  <ItemGroup>
    <FrameworkReference Include="Microsoft.AspNetCore.App" />

    <PackageReference Include="Microsoft.Extensions.Http.Resilience" Version="10.10.0" />
    <PackageReference Include="Microsoft.Extensions.ServiceDiscovery" Version="10.10.0" />
    <PackageReference Include="OpenTelemetry.Exporter.OpenTelemetryProtocol" Version="1.18.0" />
    <PackageReference Include="OpenTelemetry.Extensions.Hosting" Version="1.18.0" />
    <PackageReference Include="OpenTelemetry.Instrumentation.AspNetCore" Version="1.18.0" />
    <PackageReference Include="OpenTelemetry.Instrumentation.Http" Version="1.18.0" />
    <PackageReference Include="OpenTelemetry.Instrumentation.Runtime" Version="1.18.0" />
  </ItemGroup>

</Project>
```

It is a class library, and notice what is *not* there: no Aspire package at all. The packages are general .NET and OpenTelemetry libraries. ServiceDefaults is not an Aspire runtime that your services depend on. It is a piece of ordinary setup code that the template wrote for you and that you own. You may change it, and in a real project you will.

### `Shortly.ServiceDefaults/Extensions.cs`

Open the file. It has about 130 lines and contains five extension methods. The first thing to notice is the namespace:

```csharp
namespace Microsoft.Extensions.Hosting;
```

The class is placed in a namespace that every .NET application already imports through implicit usings. That is why a service can call `builder.AddServiceDefaults()` without a `using` line.

The entry point is `AddServiceDefaults`:

```csharp
public static TBuilder AddServiceDefaults<TBuilder>(this TBuilder builder) where TBuilder : IHostApplicationBuilder
{
    builder.ConfigureOpenTelemetry();

    builder.AddDefaultHealthChecks();

    builder.Services.AddServiceDiscovery();

    builder.Services.ConfigureHttpClientDefaults(http =>
    {
        // Turn on resilience by default
        http.AddStandardResilienceHandler();

        // Turn on service discovery by default
        http.AddServiceDiscovery();
    });

    return builder;
}
```

(The file has a commented-out block here too, which the listing leaves out.) The method works on `IHostApplicationBuilder`, the interface that both `WebApplication.CreateBuilder` and `Host.CreateApplicationBuilder` implement, so the same call works in a Web API and in a worker. It does four things.

#### 1. OpenTelemetry: `ConfigureOpenTelemetry()`

In a system of several services, the output of one service is not enough to understand what happened. You need the output of all of them, in one place, connected to each other. That is called **telemetry**, and it comes in three kinds:

| Kind | What it is | Example in Shortly |
|---|---|---|
| **Logs** | Messages a service writes, with a level and named values | "Created link aB3xK9p for user 42" |
| **Traces** | The path of one request through the system, as a tree of timed steps (**spans**) across services | A redirect: HTTP request → Redis lookup → SQL query |
| **Metrics** | Numbers measured over time | Requests per second, request duration, memory use |

**OpenTelemetry** (often written OTel) is the open standard for producing these three kinds of data and for sending them somewhere. The sending part has its own protocol, **OTLP** (OpenTelemetry Protocol). The Aspire dashboard is, among other things, an OTLP receiver.

Now read `ConfigureOpenTelemetry` in the file with that in mind:

```csharp
builder.Logging.AddOpenTelemetry(logging =>
{
    logging.IncludeFormattedMessage = true;
    logging.IncludeScopes = true;
});

builder.Services.AddOpenTelemetry()
    .WithMetrics(metrics =>
    {
        metrics.AddAspNetCoreInstrumentation()
            .AddHttpClientInstrumentation()
            .AddRuntimeInstrumentation();
    })
    .WithTracing(tracing =>
    {
        tracing.AddSource(builder.Environment.ApplicationName)
            .AddAspNetCoreInstrumentation(tracing =>
                // Exclude health check requests from tracing
                tracing.Filter = context =>
                    !context.Request.Path.StartsWithSegments(HealthEndpointPath)
                    && !context.Request.Path.StartsWithSegments(AlivenessEndpointPath)
            )
            .AddHttpClientInstrumentation();
    });

builder.AddOpenTelemetryExporters();
```

- **Logs:** everything written through `ILogger` is also handed to OpenTelemetry. Your code keeps using `ILogger` as always.
- **Metrics:** three *instrumentations* are switched on. An instrumentation is a library that produces telemetry about another library, so you don't have to. Here: incoming HTTP requests (ASP.NET Core), outgoing HTTP requests (`HttpClient`), and the .NET runtime (garbage collection, thread pool, memory).
- **Traces:** incoming and outgoing HTTP requests each become a span. Requests to the health endpoints are filtered out, because they would drown the real traces.

The last line calls `AddOpenTelemetryExporters`, which decides where the data goes:

```csharp
var useOtlpExporter = !string.IsNullOrWhiteSpace(builder.Configuration["OTEL_EXPORTER_OTLP_ENDPOINT"]);

if (useOtlpExporter)
{
    builder.Services.AddOpenTelemetry().UseOtlpExporter();
}
```

This is the link between a service and the dashboard. `OTEL_EXPORTER_OTLP_ENDPOINT` is a standard OpenTelemetry setting: the address to send telemetry to. Nothing in your services sets it. **The AppHost sets it**, as an environment variable, for every project it starts, and the value is the dashboard's OTLP address that you saw in `launchSettings.json` in step 1.3. So:

- Started by the AppHost, a service sends its logs, traces and metrics to the dashboard.
- Started on its own with `dotnet run`, the same service finds no such setting and exports nothing. It works exactly as before, just without a telemetry destination.
- In production you point the same setting at whatever collects telemetry there. The service code doesn't change.

#### 2. Health checks: `AddDefaultHealthChecks()` and `MapDefaultEndpoints()`

A **health check** is a small piece of code that answers the question "is this service able to do its job right now?". Whoever runs the service (Aspire, Docker, a load balancer) asks that question over HTTP and acts on the answer: wait before sending traffic, or restart the service.

```csharp
builder.Services.AddHealthChecks()
    // Add a default liveness check to ensure app is responsive
    .AddCheck("self", () => HealthCheckResult.Healthy(), ["live"]);
```

This registers one check, named `self`, that always succeeds and carries the tag `live`. If the service can answer at all, it is alive. Integrations add more checks later: in module 4 the SQL Server client integration adds a check that the database is reachable.

A second method, `MapDefaultEndpoints`, exposes the checks as two HTTP endpoints:

| Endpoint | Passes when | Question it answers |
|---|---|---|
| `/health` | **all** registered checks pass | Is the service ready to do work (database reachable, and so on)? |
| `/alive` | the checks tagged `live` pass | Is the process responsive at all? |

`MapDefaultEndpoints` extends `WebApplication`, so only the two APIs call it. The migration worker has no HTTP endpoints. Notice also the `if (app.Environment.IsDevelopment())` around the two `MapHealthChecks` calls: the template exposes the endpoints only in development, because a health endpoint that is open to the internet can leak information. Module 11 comes back to this.

#### 3. Service discovery: `AddServiceDiscovery()`

**Service discovery** lets a service call another service by its *name* instead of by host and port. With it, code can use the address `https://admin-api`, and the name `admin-api` (the name of the resource in the AppHost) is translated to the real address at run time. The real addresses come from configuration that the AppHost injects. Module 2 shows what that configuration looks like.

#### 4. Resilience: `AddStandardResilienceHandler()`

`ConfigureHttpClientDefaults` applies settings to every `HttpClient` that the service creates through `IHttpClientFactory`. `AddStandardResilienceHandler` adds retries with back-off, timeouts and a circuit breaker to outgoing HTTP calls, so that one slow or briefly unavailable service doesn't take its callers down with it. The same block turns on service discovery for those clients.

### Why every service calls `AddServiceDefaults()`

Each of the four things only has value if **all** services do it the same way:

- A trace that passes through three services is complete only if all three produce spans and send them to the same place.
- The dashboard can show logs and metrics only for services that export them.
- Health endpoints are useful to whoever runs the system only if every service has them at the same paths.

One shared method, called in one line per service, is how Aspire makes that consistent. The alternative is copying 100 lines of setup into each `Program.cs` and keeping the copies in step.

> **✅ Checkpoint:** In `Extensions.cs` you have found the five methods `AddServiceDefaults`, `ConfigureOpenTelemetry`, `AddOpenTelemetryExporters`, `AddDefaultHealthChecks` and `MapDefaultEndpoints`, and the two constants `"/health"` and `"/alive"` at the top of the class.

## 1.5 Create the four .NET projects

Now the ordinary projects. Run these four commands in the `Shortly` folder:

```powershell
dotnet new classlib -n Shortly.Data -f net11.0
dotnet new worker -n Shortly.MigrationService -f net11.0
dotnet new webapi -n Shortly.Admin.Api -f net11.0 --use-controllers
dotnet new webapi -n Shortly.Redirect.Api -f net11.0 --use-controllers
```

Each command creates a folder with the project's name. `--use-controllers` makes the Web API template generate a `Controllers` folder and the `AddControllers()` / `MapControllers()` calls. Without it you get a minimal API.

> **✅ Checkpoint:** `Get-ChildItem -Directory -Name` prints:
>
> ```text
> Shortly.Admin.Api
> Shortly.AppHost
> Shortly.Data
> Shortly.MigrationService
> Shortly.Redirect.Api
> Shortly.ServiceDefaults
> ```

## 1.6 Add the projects to the solution and reference the shared projects

`dotnet new` created the projects but didn't add them to `Shortly.sln`. Add all four:

```powershell
dotnet sln Shortly.sln add Shortly.Data Shortly.MigrationService Shortly.Admin.Api Shortly.Redirect.Api
```

Each of the three services needs two project references: `Shortly.ServiceDefaults` (so it can call `AddServiceDefaults()`) and `Shortly.Data` (for the EF Core model that module 3 puts there):

```powershell
dotnet add Shortly.MigrationService reference Shortly.ServiceDefaults Shortly.Data
dotnet add Shortly.Admin.Api reference Shortly.ServiceDefaults Shortly.Data
dotnet add Shortly.Redirect.Api reference Shortly.ServiceDefaults Shortly.Data
```

Each command prints two lines that start with ``Reference `..\Shortly.`` and end with `added to the project.`

Open `Shortly.Admin.Api/Shortly.Admin.Api.csproj`. It now ends with:

```xml
  <ItemGroup>
    <ProjectReference Include="..\Shortly.ServiceDefaults\Shortly.ServiceDefaults.csproj" />
    <ProjectReference Include="..\Shortly.Data\Shortly.Data.csproj" />
  </ItemGroup>

</Project>
```

> **Why:** Notice what you did *not* do: you didn't add any reference to or from `Shortly.AppHost`. The services don't know that an AppHost exists, and in Aspire 17 the AppHost points at the services by file path (module 2). The only thing that ties a service to Aspire is the reference to ServiceDefaults, which is your own code.

> **✅ Checkpoint:** `dotnet sln Shortly.sln list` prints six projects:
>
> ```text
> Project(s)
> ----------
> Shortly.Admin.Api\Shortly.Admin.Api.csproj
> Shortly.AppHost\Shortly.AppHost.csproj
> Shortly.Data\Shortly.Data.csproj
> Shortly.MigrationService\Shortly.MigrationService.csproj
> Shortly.Redirect.Api\Shortly.Redirect.Api.csproj
> Shortly.ServiceDefaults\Shortly.ServiceDefaults.csproj
> ```

## 1.7 Call the service defaults from each service

A project reference alone does nothing. Each service must call `AddServiceDefaults()` on its builder, and the two APIs must also map the health endpoints.

### The Admin API

Open `Shortly.Admin.Api/Program.cs`. The template generated this:

```csharp
var builder = WebApplication.CreateBuilder(args);

// Add services to the container.

builder.Services.AddControllers();
// Learn more about configuring OpenAPI at https://aka.ms/aspnet/openapi
builder.Services.AddOpenApi();

var app = builder.Build();

// Configure the HTTP request pipeline.
if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
}

app.UseHttpsRedirection();

app.UseAuthorization();

app.MapControllers();

app.Run();
```

Make two changes:

1. Find the line `// Add services to the container.` and replace it with:

   ```csharp
   builder.AddServiceDefaults();
   ```

2. Find the line `// Configure the HTTP request pipeline.` and replace it with the line below, followed by one empty line:

   ```csharp
   app.MapDefaultEndpoints();
   ```

The complete file must now look exactly like this:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.AddServiceDefaults();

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

- `builder.AddServiceDefaults()` comes first, directly after the builder is created, so that telemetry and health checks are in place before anything else is registered.
- `app.MapDefaultEndpoints()` adds `/health` and `/alive`. It comes directly after `builder.Build()`.

### The Redirect API

Open `Shortly.Redirect.Api/Program.cs`. The template generated the same content as for the Admin API. Make the same two changes, so that the file is identical to the complete listing above.

### The migration service

Open `Shortly.MigrationService/Program.cs`. The template generated this:

```csharp
using Shortly.MigrationService;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.AddHostedService<Worker>();

var host = builder.Build();
host.Run();
```

Directly below the line `var builder = Host.CreateApplicationBuilder(args);`, add an empty line and then `builder.AddServiceDefaults();`. The complete file must look like this:

```csharp
using Shortly.MigrationService;

var builder = Host.CreateApplicationBuilder(args);

builder.AddServiceDefaults();
builder.Services.AddHostedService<Worker>();

var host = builder.Build();
host.Run();
```

There is no `MapDefaultEndpoints()` here: a worker has no HTTP pipeline to map endpoints in. It still gets logs, traces, metrics and service discovery from `AddServiceDefaults()`.

Leave `Shortly.MigrationService/Worker.cs` as the template made it (a loop that logs a line every second). Module 4 replaces it.

> **✅ Checkpoint:** Run this in the `Shortly` folder:
>
> ```powershell
> Select-String -Path Shortly.*/Program.cs -Pattern 'AddServiceDefaults|MapDefaultEndpoints'
> ```
>
> It prints five matching lines: `AddServiceDefaults` in all three `Program.cs` files, and `MapDefaultEndpoints` in the two API projects.

## 1.8 Remove the template samples

The templates added sample code that Shortly doesn't use.

**Delete** these five files:

- `Shortly.Admin.Api/WeatherForecast.cs`
- `Shortly.Admin.Api/Controllers/WeatherForecastController.cs`
- `Shortly.Redirect.Api/WeatherForecast.cs`
- `Shortly.Redirect.Api/Controllers/WeatherForecastController.cs`
- `Shortly.Data/Class1.cs`

Keep the two `Controllers` folders, even though they are empty now. Modules 5 and 6 add controllers there.

Each API project also has a `.http` file with sample requests, and one of the requests calls the endpoint you just deleted. Point it at the health endpoint instead.

Open `Shortly.Admin.Api/Shortly.Admin.Api.http`. Find this line:

```http
GET {{Shortly.Admin.Api_HostAddress}}/weatherforecast/
```

Replace it with:

```http
GET {{Shortly.Admin.Api_HostAddress}}/health
```

Don't change anything else. The first line of the file defines the variable `Shortly.Admin.Api_HostAddress` with the HTTP port that the template gave *your* project, and the rest of the course depends on it. The file now looks like this, with your own port number in the first line:

```http
@Shortly.Admin.Api_HostAddress = http://localhost:5081

GET {{Shortly.Admin.Api_HostAddress}}/openapi/v1.json
Accept: application/json

###

GET {{Shortly.Admin.Api_HostAddress}}/health
Accept: application/json

###
```

Open `Shortly.Redirect.Api/Shortly.Redirect.Api.http` and do the same there. Find:

```http
GET {{Shortly.Redirect.Api_HostAddress}}/weatherforecast/
```

Replace it with:

```http
GET {{Shortly.Redirect.Api_HostAddress}}/health
```

> **Note:** A `.http` file is a list of HTTP requests separated by `###` lines. In VS Code with the REST Client extension, a **Send Request** link appears above each request. Visual Studio shows a green arrow in the margin. You use these files throughout the course to call the APIs.

> **✅ Checkpoint:** Run this in the `Shortly` folder:
>
> ```powershell
> Get-ChildItem -Recurse -File -Include WeatherForecast*.cs, Class1.cs | Select-Object -ExpandProperty Name
> Select-String -Path Shortly.*/*.http -Pattern 'weatherforecast'
> ```
>
> Both commands print nothing.

## 1.9 Build, and run one API on its own

Build the whole solution:

```powershell
dotnet build Shortly.sln
```

> **✅ Checkpoint:** The output lists all six projects with a path that contains `bin\Debug\net11.0\` and ends with:
>
> ```text
> Build succeeded.
>     0 Warning(s)
>     0 Error(s)
> ```

Now check that the service defaults are active, by running the Admin API **without Aspire**:

```powershell
dotnet run --project Shortly.Admin.Api --launch-profile http
```

Wait for these lines (your port differs):

```text
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://localhost:5081
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
```

Leave it running and call the health endpoint. Either open `Shortly.Admin.Api/Shortly.Admin.Api.http` in your editor and send the `GET .../health` request, or open a **second terminal** and run this, with the port from the `Now listening on` line in place of `<port>`:

```powershell
curl.exe http://localhost:<port>/health
```

The answer is the single word:

```text
Healthy
```

That endpoint doesn't exist in the Web API template. It comes from `MapDefaultEndpoints()` in ServiceDefaults, and the answer `Healthy` comes from the `self` check that `AddDefaultHealthChecks()` registered. Try `/alive` too: it gives the same answer for now, because the only check there is has the `live` tag.

Go back to the first terminal and stop the API with `Ctrl+C`.

> **Why:** You just ran a service of an Aspire solution with plain `dotnet run`. No AppHost and no dashboard were involved. The service started, served requests and exported no telemetry, because nobody set `OTEL_EXPORTER_OTLP_ENDPOINT`. Keep this in mind for the rest of the course: the services are ordinary .NET applications, and everything Aspire gives them arrives from outside, as configuration.

> **✅ Checkpoint:** `/health` answered `Healthy`, and the API is stopped (the first terminal shows a prompt again).

## 1.10 Create the Angular app

The frontend isn't built until module 10, but you create the project now so that the AppHost can start it from module 2 onwards.

Run this in the `Shortly` folder, as one line:

```powershell
ng new shortly-web --routing --style=scss --ssr=false --skip-git --ai-config=none --package-manager=npm --defaults --interactive=false
```

It creates the folder `shortly-web`, then installs the npm packages, which takes a minute or two. The last line is `Packages installed successfully.`

| Option | Why |
|---|---|
| `--routing` | The app gets several pages (link list, create/edit, statistics), so it needs the Angular router. |
| `--style=scss` | Stylesheets are written in SCSS. |
| `--ssr=false` | No server-side rendering. Shortly's frontend is a plain single-page application made of static files. |
| `--skip-git` | Don't create a git repository inside `shortly-web`. The `Shortly` folder already is one. |
| `--ai-config=none` | Don't generate configuration files for AI coding tools. |
| `--package-manager=npm` | Use npm, which came with Node.js. |
| `--defaults --interactive=false` | Ask no questions and use the default for everything else. |

One generated detail matters for Aspire. Open `shortly-web/package.json` and find the `scripts` section:

```json
"scripts": {
  "ng": "ng",
  "start": "ng serve",
  "build": "ng build",
  "watch": "ng build --watch --configuration development",
  "test": "ng test"
},
```

`npm start` runs `ng serve`, the Angular development server. In module 2 you tell the AppHost to run exactly that script, which is how a non-.NET application becomes a resource.

Check that the app builds. The Angular commands must run **inside** the `shortly-web` folder, so go there, build, and come back:

```powershell
cd shortly-web
npm run build
cd ..
```

> **Note:** `npm` installed the newest Angular 22 packages that `package.json` allows (`^22.2.3` means "22.2.3 or a later 22.x"). If you run `ng version` inside `shortly-web`, it may therefore report a slightly later Angular CLI than the 22.2.3 you installed globally. That is expected.

> **✅ Checkpoint:** `npm run build` ends with `Application bundle generation complete.` and an `Output location:` line that ends with `shortly-web\dist\shortly-web`. Your terminal is back in the `Shortly` folder: `Get-Location` prints its path, not the path of `shortly-web`.

## 1.11 Start the AppHost with `aspire run`

Everything exists. Start the system. Make sure you are in the `Shortly` folder, then run:

```powershell
aspire run
```

The CLI finds the AppHost through `aspire.config.json`, checks the development certificate, builds the AppHost, starts it, and waits for the dashboard. Then it prints a summary and keeps running:

```text
     AppHost:  Shortly.AppHost\Shortly.AppHost.csproj

   Dashboard:  https://localhost:17181/login?t=4d31e0644f2b0971cb1751441e9dcc7a

        Logs:  C:\Users\<you>\.aspire\logs\cli_20261206T112713_4f0aba9b.log

               Press CTRL+C to stop the AppHost and exit.
```

Your port and the value after `t=` are different.

`aspire run` is a foreground command: this terminal belongs to the AppHost until you stop it. That is the normal way of working in this course. **Keep the terminal open, and use a second terminal for other commands.**

> **✅ Checkpoint:** The terminal shows a `Dashboard:` line with an `https://localhost:<port>/login?t=...` link and the line `Press CTRL+C to stop the AppHost and exit.`

## 1.12 A first tour of the dashboard

The dashboard is where you will watch Shortly for the rest of the course. Right now the AppHost has no resources, so every page is empty. That makes this a good moment to learn where things are without anything in the way.

### Sign in

Open the `Dashboard:` link from the terminal: hold `Ctrl` and click it, or copy the whole link, including everything after `?t=`, into your browser.

The dashboard shows data you wouldn't want to expose: environment variables with passwords, logs, requests. So it is protected, even on `localhost`. The protection is a **token**, a long random value that the AppHost generates each time it starts. The link in the terminal carries the token in its `t` parameter, which signs you in directly. The browser then remembers the sign-in in a cookie.

If you open the dashboard address *without* the token, for example from a bookmark or in another browser, you get the login page:

![The dashboard login page with a field for the token](images/m01-dashboard-login.png)

The page is titled **Shortly dashboard** and has one field, **Enter token to log in...**. Paste the value that follows `t=` in the terminal's `Dashboard:` link and choose **Log in**. Because the token is new on every start, an old link from an earlier run doesn't work: always take the link from the terminal of the current run.

### The Overview page

After signing in you are on the **Overview** page. It is the list of resources. Older Aspire versions and many articles call it the Resources page.

![The Overview page of the dashboard with no resources](images/m01-dashboard-overview-empty.png)

What to notice:

- **The name `Shortly`** in the top left corner. The dashboard takes it from the AppHost project's name, `Shortly.AppHost`.
- **Five tabs** in the top bar: **Overview**, **Console logs**, **Structured logs**, **Traces** and **Metrics**. These are the five pages of the dashboard.
- **`No resources found`** under **All resources**. This is correct: `AppHost.cs` adds no resources yet. From module 2 on, this page lists SQL Server, Redis, Keycloak, the three services and the Angular app, each with its state, its start time, the image or project it runs, and its URLs. It is the page you look at first whenever you start Shortly.
- A banner that welcomes you to the new dashboard may be shown at the top. Close it with the **X** on its right.
- Four buttons at the top right. The first one, a clock with a green dot, is **Recordings**; the green dot means you are looking at the live view, and the course doesn't use this button. The other three you'll use now and then: **Help** (the question mark), **Notifications** (the bell) and **Settings** (the gear).

### The four other pages

Choose each tab in turn. All of them are empty now. Each page has the same resource list on the left (**All resources**, `No resources found`) and its own content on the right.

| Tab | What it will show | What it shows now | Used for real in |
|---|---|---|---|
| **Console logs** | The raw console output (stdout and stderr) of one resource, as if you had its terminal window open. Works for containers too. | An empty black console area next to the empty resource list. The page has no message of its own. | [Module 2](02-model-the-apphost.md) |
| **Structured logs** | Log entries from all services in one searchable table, with level, message and named values. Sent through OpenTelemetry. | `No structured logs found` | [Module 5](05-admin-api.md) |
| **Traces** | One row per request that entered the system. Open one to see the timed steps across services. | `No traces found` | [Module 5](05-admin-api.md) |
| **Metrics** | Charts of numbers over time, per service: request rates, durations, runtime counters. | `No metrics for the selected resource` | [Module 7](07-click-analytics.md) |

![The Structured logs page of the dashboard with no log entries](images/m01-dashboard-structured-logs-empty.png)

The picture shows the Structured logs page: a table with the columns **Resource**, **Level**, **Timestamp**, **Message**, **Trace** and **Actions**, and the text `No structured logs found` with a two-line hint: `Configure your app to send telemetry to the dashboard.` and `For setup instructions, see Add telemetry.` The Traces and Metrics pages show the same hint under their own "not found" text. You have already done what the hint asks for. That configuration is `AddServiceDefaults()` from step 1.7 plus the `OTEL_EXPORTER_OTLP_ENDPOINT` variable that the AppHost sets. The table is empty only because the AppHost doesn't start any service yet.

There is a line between the first two pages and the last three that is worth remembering:

- **Overview** and **Console logs** work for *every* resource, because the AppHost itself starts the resources and captures their output. A Redis container needs no changes to show up there.
- **Structured logs**, **Traces** and **Metrics** show *telemetry*, which a resource must send through OpenTelemetry. Your services will, because of ServiceDefaults.

### Settings

Choose the **Settings** button (the gear at the top right).

![The Settings panel of the dashboard](images/m01-dashboard-settings.png)

The panel has a few things you may want to set once:

- **Theme:** System, Light or Dark.
- **Language:** the dashboard follows your browser's language. The course uses the English names of pages and buttons. If your dashboard is in another language, choose **English** here so that the text matches what you see.
- **Time format:** 12-hour or 24-hour.
- **Experience:** leave it on **New dashboard**. The course describes the new one.

The panel has more than these four. Under **Appearance** there are also **Resource list density** and **Overview layout** (Summary or Graph), which you can leave as they are. The last section, **Data and telemetry**, says whether the dashboard sends usage data to Microsoft and has a **Manage** button to change that. It concerns the dashboard's own usage statistics, not the telemetry of your services.

The bottom of the panel shows the dashboard version, `17.0.1`. Close the panel with **Close**.

> **✅ Checkpoint:** You are signed in to the dashboard, the top bar shows `Shortly` and the five tabs, and the Overview page says `No resources found`.

## 1.13 Stop the AppHost, and the other `aspire` commands

Go to the terminal where `aspire run` is running and press `Ctrl+C`. The CLI stops the AppHost, which stops the dashboard and (from module 2) every resource it started, and you get your prompt back. Reload the dashboard page in the browser: it can't be reached any more. The dashboard is part of the running AppHost, and it keeps its logs and traces only in memory. When the AppHost stops, they are gone.

`aspire run` with `Ctrl+C` is what the course uses. The CLI has a few more commands that you should know about. Try them now, in the `Shortly` folder.

Start the AppHost **in the background**:

```powershell
aspire start
```

This prints the same `AppHost:` and `Dashboard:` lines, plus a `PID:` line and `AppHost started successfully.`, and then gives the prompt back. The AppHost keeps running without a terminal of its own.

List the AppHosts that are running on your machine:

```powershell
aspire ps
```

The table has one row. Its path ends with `Shortly.AppHost\Shortly.AppHost.csproj`, its status is `running`, and it shows the dashboard link (useful when you have lost it).

Show the resources of the running AppHost:

```powershell
aspire describe
```

It prints `No resources found.` From module 2 on, this command prints a table of all resources with state, health and URLs: the same information as the Overview page, in the terminal.

Stop the background AppHost:

```powershell
aspire stop
```

The last line of the output is `Shortly.AppHost\Shortly.AppHost.csproj stopped successfully.`

| Command | What it does | When to use it |
|---|---|---|
| `aspire run` | Builds and starts the AppHost in the foreground. `Ctrl+C` stops it. | The course default. You see at once whether the system is running. |
| `aspire start` | Builds and starts the AppHost in the background. | When you don't want to give up a terminal. |
| `aspire stop` | Stops the AppHost that `aspire start` started. | After `aspire start`. |
| `aspire ps` | Lists running AppHosts with their dashboard links. | "Is it still running?" and "where was the dashboard?" |
| `aspire describe` | Lists the resources of the running AppHost with state and URLs. | To find a URL or a state without opening the dashboard. |
| `aspire doctor` | Checks the prerequisites (module 0). | When something that used to work stops working. |

Every command explains itself with `--help`, for example `aspire run --help`.

> **Tip:** Only one copy of an AppHost runs at a time. If you start it while a copy is already running, in another terminal or in the background, the CLI first prints `Stopping previous instance` and stops that copy, then starts the new one. So a forgotten AppHost never blocks you, but its dashboard link stops working: use the link from the newest start.

> **✅ Checkpoint:** `aspire stop` printed `stopped successfully`, and `aspire ps` no longer lists your `Shortly.AppHost.csproj`. Nothing is left running.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| A `.csproj` says `<TargetFramework>net10.0</TargetFramework>` | `-f net11.0` was left out of a `dotnet new` command. | Change the value to `net11.0` in that `.csproj` and build again. For `dotnet new aspire`, check both `Shortly.AppHost.csproj` and `Shortly.ServiceDefaults.csproj`. |
| `Shortly.AppHost.csproj` references Aspire packages with version 9.x or 13.x, or contains `Aspire.AppHost.Sdk` | An old Aspire template package was used. | Run `dotnet new install Aspire.ProjectTemplates@17.0.1`. Delete `Shortly.AppHost`, `Shortly.ServiceDefaults`, `Shortly.sln` and `aspire.config.json`, and repeat step 1.2. |
| `dotnet new aspire` says `No templates or subcommands found matching: 'aspire'` | The Aspire templates aren't installed. | Do step [0.5](00-introduction.md#05-aspire-project-templates). |
| `dotnet new aspire` created a folder `Shortly\Shortly` | `-o .` was left out. | Delete the inner `Shortly` folder and repeat step 1.2 with `-o .`. |
| `dotnet new` prints a warning that a "plugin credential provider could not acquire credentials" | A NuGet credential provider for a private feed is installed on the machine. | Ignore it. All packages come from nuget.org. |
| Build error `CS1061: 'WebApplicationBuilder' does not contain a definition for 'AddServiceDefaults'` | The project has no reference to `Shortly.ServiceDefaults`. | Run the matching `dotnet add ... reference` command from step 1.6. |
| Build error `CS0246` about `WeatherForecast` | `WeatherForecast.cs` was deleted but the controller that uses it is still there. | Delete `Controllers/WeatherForecastController.cs` in that API project too (step 1.8). |
| `/health` answers `404 Not Found` when the API runs on its own | `app.MapDefaultEndpoints()` is missing from `Program.cs`, or the API isn't running in the Development environment. | Compare `Program.cs` with step 1.7. Start the API with `--launch-profile http` as in step 1.9: the profile sets `ASPNETCORE_ENVIRONMENT` to `Development`. |
| `curl.exe` can't connect to the API | Wrong port, or the API has stopped. | Use the port from the API's own `Now listening on:` line. |
| `ng new` fails with a message about the Node.js version | Node.js is too old for Angular 22. | Do step [0.7](00-introduction.md#07-nodejs-and-the-angular-cli). |
| `ng : File ...\ng.ps1 cannot be loaded because running scripts is disabled on this system` | PowerShell's execution policy blocks npm's script wrappers. | Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` and try again. |
| `aspire run` says it can't find an AppHost, or asks you to choose a project | You are not in the `Shortly` folder, or `aspire.config.json` is missing. | `cd` to the `Shortly` folder. Check that `aspire.config.json` exists and contains the path `Shortly.AppHost/Shortly.AppHost.csproj`. |
| `aspire run` prints `Stopping previous instance` before it starts | A copy of this AppHost was still running, in another terminal or in the background. | Nothing to fix. The CLI stopped the old copy. Use the new dashboard link. |
| The browser warns that the dashboard's connection isn't private | The development certificate isn't trusted. | Stop the AppHost, run `dotnet dev-certs https --trust`, restart the browser and run `aspire run` again. |
| The dashboard shows the login page and refuses the token | The token is from an earlier run. | Use the link that the current `aspire run` printed, or run `aspire ps` to get it. |
| `git add .` prints many lines `warning: in the working copy of '...', LF will be replaced by CRLF` | The Angular files have Unix line endings and git on Windows converts them. | Ignore it. The warnings are harmless. |
| `git commit` fails with `Author identity unknown` | Git has no name and email address. | Do the `git config` commands in step [0.2](00-introduction.md#02-git). |

## Recap

You built the skeleton of Shortly:

- A git repository with a `.gitignore`.
- `Shortly.AppHost` and `Shortly.ServiceDefaults` from the `aspire` template, plus `aspire.config.json`, which points the `aspire` CLI at the AppHost.
- `Shortly.Data`, `Shortly.MigrationService`, `Shortly.Admin.Api` and `Shortly.Redirect.Api` from the standard .NET templates, added to the solution, each service referencing ServiceDefaults and the data library.
- The Angular app `shortly-web`.

You made these edits by hand: `AddServiceDefaults()` in three `Program.cs` files, `MapDefaultEndpoints()` in the two APIs, the sample code removed, and the `.http` files pointed at `/health`.

And you learned:

- The **AppHost** is a small console program: create a builder, add resources, `Build().Run()`. It has no resources yet.
- **ServiceDefaults** is ordinary code that you own. `AddServiceDefaults()` switches on OpenTelemetry (logs, traces, metrics), health checks, service discovery and HTTP resilience, and `MapDefaultEndpoints()` exposes `/health` and `/alive`.
- A service exports telemetry only when `OTEL_EXPORTER_OTLP_ENDPOINT` is set, and the AppHost is what sets it. The services run fine without Aspire.
- `aspire run` starts the AppHost in the foreground and `Ctrl+C` stops it. `aspire start`, `aspire stop`, `aspire ps` and `aspire describe` do the same job in the background and from the terminal.
- The dashboard is protected by a token that changes on every start, and it has five pages: Overview, Console logs, Structured logs, Traces and Metrics.

## Check your understanding

1. The dashboard's Structured logs page is empty. You start the Admin API with `dotnet run --project Shortly.Admin.Api` while the AppHost is running in another terminal. Will the API's log entries show up in the dashboard? Why?

   <details><summary>Answer</summary>

   No. A service sends telemetry only if `OTEL_EXPORTER_OTLP_ENDPOINT` is set (see `AddOpenTelemetryExporters` in `Extensions.cs`). The AppHost sets that variable for the resources **it** starts. An API you start yourself with `dotnet run` doesn't get it, so it exports nothing. And the AppHost doesn't start the API yet, because `AppHost.cs` has no resources.

   </details>

2. Why can `Program.cs` call `builder.AddServiceDefaults()` without a `using` line for the ServiceDefaults project?

   <details><summary>Answer</summary>

   The `Extensions` class is declared in the namespace `Microsoft.Extensions.Hosting`, which is already imported in every project through implicit usings. The project reference makes the method available, and the namespace makes it visible.

   </details>

3. What is the difference between `/health` and `/alive`, and why do both answer `Healthy` right now?

   <details><summary>Answer</summary>

   `/health` passes when **all** registered health checks pass: "is the service ready to do work?". `/alive` passes when the checks tagged `live` pass: "is the process responsive?". Right now there is only one check, `self`, which always passes and has the `live` tag, so both endpoints evaluate the same single check.

   </details>

4. Which file tells `aspire run` what to start, and what would you have to do without it?

   <details><summary>Answer</summary>

   `aspire.config.json` in the `Shortly` folder. Its `appHost.path` setting points at `Shortly.AppHost/Shortly.AppHost.csproj`. Without it, the CLI would have to search for an AppHost itself or be told with the `--apphost` option on every command.

   </details>

5. Why does the migration service call `AddServiceDefaults()` but not `MapDefaultEndpoints()`?

   <details><summary>Answer</summary>

   `AddServiceDefaults()` works on any host builder and gives the worker telemetry, service discovery and resilient HTTP clients. `MapDefaultEndpoints()` maps HTTP endpoints and is an extension method on `WebApplication`. A worker service has no web server, so there is nothing to map them on.

   </details>

## Commit

Make sure the AppHost is stopped. Then stage everything, in the `Shortly` folder:

```powershell
git add .
```

On Windows, `git add .` can print many lines of the form `warning: in the working copy of '...', LF will be replaced by CRLF`, here and in later modules; the warnings are harmless.

Before you commit, check that no build output or downloaded packages were staged:

```powershell
git ls-files | Select-String -Pattern '(^|/)(bin|obj|node_modules|dist)/'
```

This must print nothing. Count the staged files:

```powershell
(git ls-files).Count
```

It should print `52`: the `.gitignore`, `aspire.config.json`, `Shortly.sln`, 26 files in the six .NET projects and 23 files in `shortly-web`.

Commit:

```powershell
git commit -m "Scaffold the solution: AppHost, ServiceDefaults, data library, migration service, two APIs and the Angular app"
```

> **✅ Checkpoint:** `git status` prints `nothing to commit, working tree clean`, and `git log --oneline` shows one commit.

---

Next: [Module 2: Model the AppHost](02-model-the-apphost.md)
