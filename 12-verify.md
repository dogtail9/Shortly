# Module 12: Verify

> **Time:** about 120 minutes · **You need:** Module 11 finished

Shortly is built and deployed. In this last module you prove that it works: with automated tests that start the whole application, with a browser test that signs in through Keycloak, and with a load test against the Docker Compose deployment. The module ends with a wrap-up of the whole course.

## What you'll learn

- How `Aspire.Hosting.Testing` starts your real AppHost, with real containers, from a test, and what that costs and buys compared with mocked tests
- How a test waits for resources to be healthy and gets URLs and connection strings from the app model instead of hard-coding them
- How a test gets an access token without a browser, by doing the authorization code flow with PKCE over plain HTTP
- Why a test user belongs in the realm import file, and how to import a changed realm file again
- How Playwright for .NET drives a real browser through the Keycloak sign-in page
- How to load test scaled replicas and prove, with the proxy log and the traces, that every click was counted once

## Where you are

You have the complete Shortly solution from modules 1 to 11: the AppHost, two APIs, the migration service, the Angular app, Keycloak with the `shortly` realm, and a Docker Compose deployment. The deployment may still be running or not; both are fine for now.

Confirm that your work is committed. In the `Shortly` folder:

```powershell
git status
```

Expected: `nothing to commit, working tree clean`. The last commit (`git log --oneline -1`) is the one from module 11.

Two more things must be true before you start:

- Docker Desktop is running.
- **The AppHost is not running.** If `aspire run` is still open in a terminal, stop it with `Ctrl+C`.

## Concepts

### What this module adds

```text
 dotnet test ──► Shortly.Tests
                  ├─ ShortlyApp (fixture): starts the AppHost, waits until admin-api, redirect-api and web are healthy
                  ├─ RedirectTests:  token for "tester" ──► Admin API: create a link ──► Redirect API: 302 ──► Redis: cache entry
                  └─ BrowserTests:   headless Chromium ──► http://localhost:4200 ──► Keycloak sign-in ──► create, follow, stats

 loadtest.ps1 ──► https://localhost:8001 (proxy) ──► redirect-api ×3 ──► Redis Stream ──► admin-api ──► SQL Server
                                                         └─ traces ──► the deployment's dashboard (http://localhost:18888)
```

There are three levels of checking, and each one sees something the others can't:

| Level | Talks to | Proves |
|---|---|---|
| API test | The APIs over HTTP, and Redis directly | Redirects, the cache (a browser can't see Redis), the click count |
| Browser test | The Angular app in a real browser | Sign-in through Keycloak, the pages, the token reaching the Admin API |
| Load test | The Compose deployment through the proxy | Several replicas share the work and no click is lost or counted twice |

### Aspire testing

An **integration test** checks several parts of a system working together. The NuGet package **`Aspire.Hosting.Testing`** takes that as far as it goes: its class **`DistributedApplicationTestingBuilder`** starts your AppHost project from inside the test process. The AppHost then does what it does under `aspire run`: it starts the SQL Server, Redis and Keycloak containers, runs the migration service, starts both APIs and the Angular dev server, and wires them together with the same connection strings and service discovery you have used since [module 2](02-model-the-apphost.md).

```text
 test process (dotnet test)
 ┌────────────────────────────────────────────┐
 │ test code ── HttpClient ───────────────────┼──► admin-api, redirect-api, web   (separate processes)
 │     │                                      │
 │     └─ DistributedApplicationTestingBuilder│
 │            └─ your AppHost ────────────────┼──► starts containers and processes, like aspire run
 └────────────────────────────────────────────┘        sql, redis, keycloak        (containers)
```

Three things make these tests different from the unit tests you know:

- **Closed box.** The APIs run as separate processes. The test can't reach into their dependency injection container, replace a service with a mock, or read a private field. It can only do what a client can do: send requests and look at the results. The test project doesn't even reference the API projects.
- **Resources need time.** A container that is *running* isn't necessarily *ready*. The test must wait until a resource is **healthy**, which means its health checks pass ([module 4](04-migration-service.md)). `app.ResourceNotifications.WaitForResourceHealthyAsync("admin-api")` does that.
- **Nothing is hard-coded.** The test asks the app model for what it needs: `app.GetEndpoint("admin-api", "https")` returns the URL, `app.GetConnectionStringAsync("redis")` returns the connection string with the generated password. That's the same information `WithReference` hands to your services.

By default the testing builder changes two things compared with `aspire run`: it doesn't start the dashboard, and it gives every endpoint a **random port**, so that a test run can't collide with a running `aspire run` or with another test run.

**Shortly can't use random ports**, because three URLs are fixed outside the AppHost:

| Fixed URL | Where it's fixed | Module |
|---|---|---|
| `https://localhost:8080/realms/shortly` | The token issuer the Admin API checks | [09](09-secure-the-admin-api.md) |
| `http://localhost:4200/*` | The redirect URI in the realm | [08](08-oauth-oidc-and-keycloak.md) |
| The Redirect API's URL | `shortUrlBase` in the Angular app's `config.json` | [10](10-angular-frontend.md) |

So the tests switch the random ports off and run on the same ports as `aspire run`. That has consequences you should know:

- **Ports:** the tests and `aspire run` can't run at the same time. A running AppHost also locks its own `.exe`, so the build before the test fails. Stop `aspire run` before you run the tests.
- **Persistent containers:** SQL Server, Redis and Keycloak have `ContainerLifetime.Persistent` ([module 2](02-model-the-apphost.md)). The AppHost that the tests start finds those containers and uses them. When the tests end, the fixture stops the APIs and the dev server, and the three containers keep running, exactly as after `aspire run`.
- **Volumes:** because the containers and their data volumes are the same, the tests work on your development data. Links that the tests create stay in your database. A test must therefore never assume an empty database: every test here creates its own link with a unique code and only looks at that link.

Is all this worth it? Compare:

| | Mocked or in-memory test | Aspire test |
|---|---|---|
| Starts | One class or one project, dependencies replaced | The whole application, real containers |
| Speed | Milliseconds | 30 to 60 seconds to start, then seconds per test |
| Needs | Nothing | Docker, free ports, Node.js for the dev server |
| Finds | Logic errors in your code | Wiring errors: connection strings, migrations, Redis key formats, token validation, proxy settings, wait order |
| Can simulate failures | Easily (the mock throws) | Hardly: you can't reach into the processes |

The two kinds complement each other. Use plain unit tests for logic with many cases (the alias rules, the short code generator), and a small number of Aspire tests for the paths that cross several services. The paths in this module (a redirect that goes through SQL Server, Redis and a Redis Stream, and a sign-in that goes through Keycloak) can't be tested honestly with mocks.

### Signing in from a test

The Admin API accepts only access tokens issued by the `shortly` realm for the audience `shortly-api` ([module 9](09-secure-the-admin-api.md)). A test that wants to create a link needs such a token. There are four ways to get one:

| Way | Verdict |
|---|---|
| Switch authentication off in tests, or sign your own fake tokens | The test would no longer prove that the security configuration works. Not here. |
| The **password grant** (the client posts user name and password to the token endpoint) | The realm doesn't allow it: `directAccessGrantsEnabled` is `false` for `shortly-web`. The current OAuth security best practice (RFC 9700) says this grant must not be used, because the application sees the password. Enabling it only to make testing easier would weaken the realm. |
| The real flow in a real browser | That's what the browser test does. It's the most realistic and the slowest. |
| The real flow **over plain HTTP** | That's what the API test does. |

The last one is the flow you walked through by hand in [module 8](08-oauth-oidc-and-keycloak.md): authorization code with PKCE. The sign-in helper you write in 12.6 plays both the browser and the app:

```text
 helper                                             Keycloak
   │  1. GET  .../auth?client_id=shortly-web&code_challenge=...   ──►   sign-in page (HTML) + session cookie
   │  2. POST the form: username, password (+ cookie)             ──►   302 Location: http://localhost:4200/?code=...
   │  3. read the code from the Location header (don't follow it)
   │  4. POST .../token: code + code_verifier                     ──►   access token
```

Nothing has to listen on `http://localhost:4200` for this: the helper never follows the redirect, it only reads the `code` from it. Keycloak can't tell the helper from a browser, which is the point: the test gets exactly the kind of token the Angular app gets, through the same client, with the same PKCE check.

### A test user in the realm file

The tests sign in as their own user, `tester`. Two reasons:

- **Separation:** the test links don't end up in `alice`'s or `bob`'s list, and the tests don't depend on what you did by hand as `alice`.
- **Repeatability:** the user is in the realm import file, so every Keycloak that imports the file has it: yours, a colleague's, and a build server's that starts from nothing. A user created by hand in the admin console exists only in one data volume.

Keycloak imports the file only when the realm doesn't exist yet ([module 9](09-secure-the-admin-api.md)). Your realm exists, so after you add the user you delete the realm and let Keycloak import it again.

### Playwright

**Playwright** is a library that drives a real browser from code: it opens pages, fills in fields, clicks, and waits for results. `Microsoft.Playwright` is its .NET package. Three things to know:

- **The browsers are a separate download.** The NuGet package contains only the driver. A script in the build output downloads the browser, once per Playwright version, to a folder shared by all projects on your machine.
- **Headless** means the browser runs without a window. That's the default, and it's what makes the same test run on a build server without a screen.
- **Locators and assertions wait.** `page.GetByRole(...)` describes an element, and `Expect(...).ToBeVisibleAsync()` retries until it's true or a timeout passes (5 seconds by default). You don't write `Thread.Sleep`.

### The load test

In [module 11](11-deploy-with-docker-compose.md) you scaled the Redirect API to several replicas behind the reverse proxy. In [module 7](07-click-analytics.md) you built the click pipeline: every redirect adds an entry to a Redis Stream, and the Admin API reads the stream through a **consumer group**, which hands each entry to one consumer only. The load test puts both under pressure at once and checks three things:

1. Every request gets a `302`, whichever replica takes it.
2. The click count goes up by exactly the number of requests: nothing lost, nothing counted twice.
3. The requests were spread over the replicas (from the proxy's log), and you can find them as traces in the deployment's dashboard.

---

## 12.1 Add a test user to the realm file

The tests need the user `tester` with the password `tester`. You add it to the realm import file, next to `alice` and `bob`.

Open `Shortly.AppHost/Realms/shortly-realm.json` and go to the end of the file. The last entry in the `users` array is `bob`, and the file ends like this:

```json
      "credentials": [ { "type": "password", "value": "bob", "temporary": false } ]
    }
  ]
}
```

Change that `}` after bob's `credentials` line to `},` and add the new user below it, so that the file ends like this:

```json
      "credentials": [ { "type": "password", "value": "bob", "temporary": false } ]
    },
    {
      "id": "7e57e000-0000-4000-8000-000000000003",
      "username": "tester",
      "enabled": true,
      "email": "tester@shortly.test",
      "emailVerified": true,
      "firstName": "Test",
      "lastName": "User",
      "requiredActions": [],
      "credentials": [ { "type": "password", "value": "tester", "temporary": false } ]
    }
  ]
}
```

| Field | Why |
|---|---|
| `id` is fixed | As for `alice` and `bob` ([module 9](09-secure-the-admin-api.md)): the id becomes the `sub` claim of the token and the `OwnerId` of the links. After the realm is imported again, `tester` still owns the same links. |
| `emailVerified: true`, `requiredActions: []` | Keycloak signs the user in straight away. A **required action** is something Keycloak makes a user do before the sign-in completes, such as "verify your email" or "update your password". A page like that in the middle of a test would break it. |
| `temporary: false` | The password doesn't have to be changed at the first sign-in. |

> **Note:** `tester`, like `alice` and `bob`, is for development only. The realm file also goes into the deployment ([module 11](11-deploy-with-docker-compose.md)), so the realm file of a real production system must not contain users with known passwords.

✅ **Checkpoint:** the file is still valid JSON and has three users. In the `Shortly` folder:

```powershell
(Get-Content Shortly.AppHost/Realms/shortly-realm.json -Raw | ConvertFrom-Json).users | Format-Table username, email, emailVerified
```

```text
username email               emailVerified
-------- -----               -------------
alice    alice@shortly.test           True
bob      bob@shortly.test             True
tester   tester@shortly.test          True
```

An error such as `Conversion from JSON failed` means a comma or a brace is wrong. Compare with the block above.

## 12.2 A health check for the Angular dev server

The tests must wait until the application can be used. For the two APIs that's easy: they have the `/health` endpoint from the ServiceDefaults project, and Aspire uses it as their health check. The `web` resource has no health check, so Aspire counts it as healthy as soon as the `ng serve` process has started. But the dev server needs several more seconds to build the Angular app before it answers. A browser test that starts in that gap fails.

Open `Shortly.AppHost/AppHost.cs` and find the statement that adds the Angular app. It starts with `builder.AddJavaScriptApp("web", "../shortly-web", "start")`. Directly below its line that starts with `.WithHttpEndpoint(port: 4200, isProxied: false)`, add this line:

```csharp
        .WithHttpHealthCheck("/") // healthy once ng serve has built the app and answers (module 12)
```

The statement now looks like this:

```csharp
    builder.AddJavaScriptApp("web", "../shortly-web", "start")
        .WithHttpEndpoint(port: 4200, isProxied: false) // fixed: Keycloak redirects back to http://localhost:4200 (module 8)
        .WithHttpHealthCheck("/") // healthy once ng serve has built the app and answers (module 12)
        .WithReference(adminApi)
        .WaitFor(adminApi)
        .WithExternalHttpEndpoints();
```

`WithHttpHealthCheck("/")` tells Aspire to send `GET /` to the resource's HTTP endpoint and to call the resource healthy only when the answer is `200`. Everything that waits for `web` now waits for a page that really loads: the dashboard, `WaitFor(web)` if another resource used it, and the tests.

> **Why only here:** this statement is inside `if (builder.ExecutionContext.IsRunMode)`, so it applies to `aspire run` and to the tests. The deployment doesn't have a dev server: there, nginx serves the built app ([module 11](11-deploy-with-docker-compose.md)).

You'll see the health check in the dashboard in the next step.

## 12.3 Import the realm again

Keycloak already has a `shortly` realm in its data volume, and the import skips realms that exist. To get `tester` into Keycloak, you delete the realm in the admin console and restart Keycloak. It is the procedure from [section 9.4](09-secure-the-admin-api.md#94-delete-the-hand-made-realm-and-import-the-file), repeated here step by step.

**1. Start the AppHost.** In the `Shortly` folder:

```powershell
aspire run
```

The start takes as long as usual. The development Keycloak container is persistent ([module 2](02-model-the-apphost.md)), and `aspire run` uses the container that is already there. Aspire updates the copy of the realm file in the container's import folder, so the file with `tester` is in place. That alone changes nothing: Keycloak looks at the import file only when it starts, and it imports a realm only when that realm doesn't exist yet. The realm in the data volume is still the old one, without `tester`.

**2. Look at the new health check.** Open the dashboard and click the `web` resource. Scroll down in its details to the **Health checks** section. It has one entry, `web_http_/_200_check`. For the first seconds after `ng serve` starts it isn't healthy; when the Angular build is done it turns to **Healthy**, and so does the **Health state** of `web`.

![The web resource in the dashboard with its HTTP health check](images/m12-web-health-check.png)

In the picture, **Health state** at the top of the details says `Healthy`, and the **Health checks** section at the bottom right lists `web_http_/_200_check` as `Healthy`.

**3. Delete the realm.** Wait until `keycloak` is running in the dashboard. Then:

1. Open **https://localhost:8080** and sign in to the admin console as `admin`. The password is the value of the `keycloak-password` parameter. To print it, open a second terminal in the `Shortly` folder and run `aspire secret get Parameters:keycloak-password`. (In the dashboard it's the environment variable `KC_BOOTSTRAP_ADMIN_PASSWORD` of the `keycloak` resource.)
2. Click **Manage realms** in the menu on the left, then click **shortly** in the **Name** column of the list. The top of the menu now says **Shortly** / **Current realm**.
3. Click **Realm settings** in the menu on the left.
4. Open the **Action** dropdown at the top right of the page and choose **Delete**. Confirm with **Delete**.

![The Action dropdown on the Realm settings page with the Delete entry](images/m12-keycloak-delete-realm.png)

The picture shows the open **Action** dropdown with its three entries: **Partial import**, **Partial export** and **Delete**.

**4. Restart Keycloak.** In the Aspire dashboard, find the `keycloak` row in the resource list, click its **…** button (**Actions for keycloak**) and choose **Restart**. This restarts Keycloak in the same container. On startup Keycloak looks at its import folder, finds no `shortly` realm in its database, and imports the file.

> **Tip:** the same from the second terminal: `aspire resource keycloak restart`.

**5. Check the import.** When `keycloak` is running again (about 20 seconds), run this in the second terminal, in the `Shortly` folder:

```powershell
aspire logs keycloak | Select-String "Realm 'shortly' imported"
```

Expected: one line that ends with `Realm 'shortly' imported`, with the time of the restart. Keycloak writes this line once, at the start that finds the realm missing. At every other start it writes `Realm 'shortly' already exists. Import skipped`, as you saw in module 9. If there's no output yet, Keycloak is still starting: wait a few seconds and run the command again.

> **Note:** if the command prints two lines, your Keycloak container is still the one in which you did section 9.4, and the older line is from that import. The newer line is the one that counts.

Go back to the admin console and reload the page (sign in again if Keycloak asks). Click **Manage realms**, click **shortly**, then click **Users** in the menu on the left.

![The Users list of the shortly realm with alice, bob and tester](images/m12-keycloak-users-tester.png)

✅ **Checkpoint:** the **Users** list shows `alice`, `bob` and `tester`.

**6. Stop the AppHost** with `Ctrl+C` in the first terminal. The tests need it stopped.

> **Note:** a realm that is created again gets **new signing keys**. The Admin API downloaded the old keys when it started and looks for new ones at most every 5 minutes, so right after the import it would answer `401` to fresh tokens ([module 9](09-secure-the-admin-api.md)). You stopped the AppHost, so the Admin API fetches the new keys the next time it starts. `alice` and `bob` have fixed ids in the realm file, so they still own their links. Everyone who was signed in has to sign in again.

## 12.4 Create the test project

Aspire has a project template for tests. Run these commands in the `Shortly` folder:

```powershell
dotnet new aspire-xunit --name Shortly.Tests --output Shortly.Tests --framework net11.0 --xunit-version v3
dotnet sln Shortly.sln add Shortly.Tests/Shortly.Tests.csproj
dotnet add Shortly.Tests/Shortly.Tests.csproj reference Shortly.AppHost/Shortly.AppHost.csproj
dotnet add Shortly.Tests/Shortly.Tests.csproj package Microsoft.Playwright --version 1.65.2
dotnet add Shortly.Tests/Shortly.Tests.csproj package StackExchange.Redis --version 3.5.0
```

Expected: `The template "Aspire Test Project (xUnit)" was created successfully.`, then `Project … added to the solution.`, `Reference … added to the project.` and two messages that a `PackageReference` was added.

Then delete `Shortly.Tests/IntegrationTest1.cs`. It contains only a commented-out example.

| Part | What it's for |
|---|---|
| `aspire-xunit` template | A test project with `Aspire.Hosting.Testing`, xUnit v3 and global usings for Aspire. It comes from the `Aspire.ProjectTemplates` package you installed at the start of the course. |
| Reference to the AppHost | Makes the build generate the type `Projects.Shortly_AppHost`, which tells the testing builder which AppHost to start. The test project does **not** reference the APIs: it uses them over HTTP, like any client. |
| `Microsoft.Playwright` | Drives the browser in the browser test. |
| `StackExchange.Redis` | Lets the API test read and change the cache entries that the Redirect API writes. |

✅ **Checkpoint:** open `Shortly.Tests/Shortly.Tests.csproj`. It must look like this. If a version number differs, change it to the one shown here:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <IsPackable>false</IsPackable>
    <IsTestProject>true</IsTestProject>
    <OutputType>Exe</OutputType>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Aspire.Hosting.Testing" Version="17.0.1" />
    <PackageReference Include="coverlet.collector" Version="10.0.1" />
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="18.10.0" />
    <PackageReference Include="Microsoft.Playwright" Version="1.65.2" />
    <PackageReference Include="StackExchange.Redis" Version="3.5.0" />
    <PackageReference Include="xunit.runner.visualstudio" Version="4.0.0" />
    <PackageReference Include="xunit.v3.mtp-off" Version="4.0.0" />
  </ItemGroup>

  <ItemGroup>
    <Using Include="System.Net" />
    <Using Include="Microsoft.Extensions.DependencyInjection" />
    <Using Include="Aspire.Hosting.ApplicationModel" />
    <Using Include="Aspire.Hosting.Testing" />
    <Using Include="Xunit" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\Shortly.AppHost\Shortly.AppHost.csproj" />
  </ItemGroup>

</Project>
```

The `Shortly.Tests` folder now contains only this file (and `obj`).

## 12.5 The fixture: one AppHost for all tests

Starting the AppHost takes 30 to 60 seconds, so the tests share one. In xUnit a **fixture** is an object that is created before tests run and disposed after them. An **assembly fixture** (xUnit v3) is created once, before the first test of the whole test project, and handed to every test class that asks for it in its constructor.

Create `Shortly.Tests/ShortlyApp.cs`:

```csharp
using Aspire.Hosting;
using Microsoft.Extensions.Logging;
using StackExchange.Redis;

// One AppHost for every test in this assembly: starting it takes a while.
[assembly: AssemblyFixture(typeof(Shortly.Tests.ShortlyApp))]

namespace Shortly.Tests;

/// <summary>Starts the AppHost the way aspire run does, and waits until the app can be used.</summary>
public sealed class ShortlyApp : IAsyncLifetime
{
    private static readonly TimeSpan StartTimeout = TimeSpan.FromMinutes(5);

    private DistributedApplication? app;
    private IConnectionMultiplexer? redis;

    /// <summary>The Angular dev server: http://localhost:4200.</summary>
    public Uri WebUrl { get; private set; } = null!;

    public Uri AdminApiUrl { get; private set; } = null!;

    /// <summary>Short links are {RedirectApiUrl}/{code}.</summary>
    public Uri RedirectApiUrl { get; private set; } = null!;

    /// <summary>Keycloak: https://localhost:8080.</summary>
    public Uri KeycloakUrl { get; private set; } = null!;

    /// <summary>The Redis the APIs use, to look at the cache.</summary>
    public IDatabase Redis => redis!.GetDatabase();

    public async ValueTask InitializeAsync()
    {
        using var timeout = new CancellationTokenSource(StartTimeout);

        // Fixed ports, as in aspire run. The testing builder picks random ports by default, but Keycloak's
        // issuer (8080), the realm's redirect URI (4200) and shortUrlBase in the app's config.json need these.
        var builder = await DistributedApplicationTestingBuilder.CreateAsync<Projects.Shortly_AppHost>(
            ["DcpPublisher:RandomizePorts=false"], timeout.Token);
        builder.Services.AddLogging(logging =>
        {
            logging.SetMinimumLevel(LogLevel.Information);
            logging.AddFilter("Aspire.", LogLevel.Warning);
        });

        app = await builder.BuildAsync(timeout.Token);
        await app.StartAsync(timeout.Token);

        // The APIs have /health; web is healthy once ng serve answers (WithHttpHealthCheck in the AppHost).
        foreach (var resource in new[] { "admin-api", "redirect-api", "web" })
        {
            await app.ResourceNotifications.WaitForResourceHealthyAsync(resource, timeout.Token);
        }

        WebUrl = app.GetEndpoint("web", "http");
        AdminApiUrl = app.GetEndpoint("admin-api", "https");
        RedirectApiUrl = app.GetEndpoint("redirect-api", "https");
        KeycloakUrl = app.GetEndpoint("keycloak", "http");

        var redisConnectionString = await app.GetConnectionStringAsync("redis", timeout.Token)
            ?? throw new InvalidOperationException("The AppHost has no connection string for redis.");
        redis = await ConnectionMultiplexer.ConnectAsync(redisConnectionString);
    }

    /// <summary>An Admin API client that sends the access token.</summary>
    public HttpClient CreateAdminClient(string accessToken)
    {
        var client = new HttpClient { BaseAddress = AdminApiUrl };
        client.DefaultRequestHeaders.Authorization = new("Bearer", accessToken);
        return client;
    }

    /// <summary>A Redirect API client that returns the 302 instead of following it.</summary>
    public HttpClient CreateRedirectClient() =>
        new(new HttpClientHandler { AllowAutoRedirect = false }) { BaseAddress = RedirectApiUrl };

    public async ValueTask DisposeAsync()
    {
        redis?.Dispose();
        if (app is not null)
        {
            await app.DisposeAsync();
        }
    }
}
```

What matters here:

| Code | Why |
|---|---|
| `[assembly: AssemblyFixture(...)]` and `IAsyncLifetime` | xUnit calls `InitializeAsync` once before the first test and `DisposeAsync` once after the last one. |
| `DistributedApplicationTestingBuilder.CreateAsync<Projects.Shortly_AppHost>(...)` | Loads your AppHost and runs its `AppHost.cs` up to `builder.Build()`. The result is a builder for the same application model that `aspire run` uses. The array holds command-line arguments for the AppHost. |
| `"DcpPublisher:RandomizePorts=false"` | Switches off the random ports, for the reasons in [Concepts](#aspire-testing). The price: tests and `aspire run` can't run at the same time. |
| `BuildAsync`, `StartAsync` | Start the containers, the projects and the dev server. `StartAsync` returns when the start has *begun*, not when everything is ready. |
| `WaitForResourceHealthyAsync` | Waits until the resource's health checks pass. The APIs start only after the migration service has finished (`WaitForCompletion`, [module 4](04-migration-service.md)), so when they're healthy, the database is migrated too. `web` is the reason for the health check in 12.2. |
| One `CancellationTokenSource` with 5 minutes | Every wait must have a limit. Without one, a resource that never becomes healthy (a port in use, Docker stopped) would make the test run hang forever instead of failing. |
| `app.GetEndpoint("admin-api", "https")` | The URL comes from the app model: no port from `launchSettings.json` appears in the test code. |
| `app.GetEndpoint("keycloak", "http")` | The Keycloak integration names its endpoint `http`, although under `aspire run` it serves HTTPS on port 8080. You met that name in the proxy configuration in [module 11](11-deploy-with-docker-compose.md). |
| `app.GetConnectionStringAsync("redis")` | The same connection string that `WithReference(redis)` gives the APIs, including the generated password. |
| `app.DisposeAsync()` | Stops what the AppHost started: the APIs and the dev server. The persistent containers keep running. |

The two `Create…Client` methods are plain .NET. The Redirect API client doesn't follow redirects, because the tests want to look at the `302` itself.

## 12.6 The sign-in helper

The helper gets an access token for a user without a browser. It does the authorization code flow with PKCE that you did by hand in [module 8](08-oauth-oidc-and-keycloak.md), over plain HTTP.

Create `Shortly.Tests/KeycloakSignIn.cs`:

```csharp
using System.Security.Cryptography;
using System.Text;
using System.Text.Json;
using System.Text.RegularExpressions;
using System.Web;

namespace Shortly.Tests;

/// <summary>
/// Gets an access token the way the Angular app does: authorization code flow with PKCE for the
/// shortly-web client. The realm allows no password grant, so the helper fills in Keycloak's sign-in form.
/// </summary>
public static partial class KeycloakSignIn
{
    public static async Task<string> GetAccessTokenAsync(
        Uri keycloak, Uri web, string username, string password, CancellationToken cancellationToken)
    {
        var oidc = new Uri(keycloak, "realms/shortly/protocol/openid-connect/");
        var redirectUri = new Uri(web, "/").ToString(); // one of the realm's redirect URIs
        var verifier = Base64Url(RandomNumberGenerator.GetBytes(32));
        var challenge = Base64Url(SHA256.HashData(Encoding.ASCII.GetBytes(verifier)));

        // Keycloak's sign-in needs its cookies; the 302 back to the app carries the code.
        using var http = new HttpClient(new HttpClientHandler { AllowAutoRedirect = false, CookieContainer = new() });

        var authorize = new Uri(oidc,
            $"auth?client_id=shortly-web&response_type=code&scope=openid&state=test" +
            $"&redirect_uri={Uri.EscapeDataString(redirectUri)}&code_challenge={challenge}&code_challenge_method=S256");
        var loginPage = await http.GetStringAsync(authorize, cancellationToken);
        var formAction = WebUtility.HtmlDecode(FormAction().Match(loginPage).Groups[1].Value);

        using var afterLogin = await http.PostAsync(formAction, new FormUrlEncodedContent(new Dictionary<string, string>
        {
            ["username"] = username,
            ["password"] = password,
        }), cancellationToken);
        if (afterLogin.StatusCode != HttpStatusCode.Found || afterLogin.Headers.Location is not { } location)
        {
            // A wrong password shows the form again (200), with an error.
            throw new InvalidOperationException($"Sign-in as '{username}' failed (HTTP {(int)afterLogin.StatusCode}).");
        }

        var code = HttpUtility.ParseQueryString(location.Query)["code"];
        using var tokenResponse = await http.PostAsync(new Uri(oidc, "token"), new FormUrlEncodedContent(new Dictionary<string, string>
        {
            ["grant_type"] = "authorization_code",
            ["client_id"] = "shortly-web",
            ["code"] = code ?? "",
            ["redirect_uri"] = redirectUri,
            ["code_verifier"] = verifier,
        }), cancellationToken);
        tokenResponse.EnsureSuccessStatusCode();

        using var tokens = JsonDocument.Parse(await tokenResponse.Content.ReadAsStringAsync(cancellationToken));
        return tokens.RootElement.GetProperty("access_token").GetString()!;
    }

    private static string Base64Url(byte[] bytes) =>
        Convert.ToBase64String(bytes).TrimEnd('=').Replace('+', '-').Replace('/', '_');

    [GeneratedRegex("action=\"([^\"]+)\"")]
    private static partial Regex FormAction();
}
```

Follow the flow in the code. Each step is one you know from module 8:

| Step in the code | In OAuth terms |
|---|---|
| `verifier`, `challenge` | PKCE. The **code verifier** is 32 random bytes. The **code challenge** is its SHA-256 hash, Base64URL-encoded. The helper sends the challenge now and the verifier later, so only the party that started the flow can finish it. |
| `GET …/auth?client_id=shortly-web&response_type=code&…` | The **authorization request** to Keycloak's authorization endpoint, as the Angular app sends it. `redirect_uri` is `http://localhost:4200/`, which matches the client's `http://localhost:4200/*`. Keycloak answers with its sign-in page and sets a session cookie. That's why the `HttpClient` has a `CookieContainer`. |
| `FormAction()` and the `POST` | The user "types" the name and password: the helper finds the form's `action` URL in the HTML and posts the fields to it. |
| `afterLogin.Headers.Location` | Keycloak answers `302` with `Location: http://localhost:4200/?state=test&code=…`. A browser would now load the Angular app. The helper has `AllowAutoRedirect = false` and only reads the **authorization code** from the URL. |
| `POST …/token` with `grant_type=authorization_code` | The **token request**: code plus `code_verifier`, no client secret, because `shortly-web` is a public client. Keycloak hashes the verifier, compares it with the challenge from the first step, and returns the tokens. |
| `access_token` | The JWT the Admin API accepts: issuer `https://localhost:8080/realms/shortly`, audience `shortly-api`, `sub` = the tester's fixed id. |

> **Note:** the helper depends on the HTML of Keycloak's sign-in page (a form with an `action` attribute and fields named `username` and `password`). That's acceptable for a test helper, and the browser test in 12.8 would catch a change to the page too. Application code should never handle a user's password like this: that's what the redirect to Keycloak is for.

## 12.7 The API test

The first test class works at the API level. It creates a link as `tester`, follows it, proves that the second redirect came from the Redis cache, and checks the click count.

Create `Shortly.Tests/RedirectTests.cs`:

```csharp
using System.Net.Http.Json;
using System.Text.Json;
using System.Text.Json.Nodes;

namespace Shortly.Tests;

/// <summary>The API level: create a link, follow it, and check the cache and the click count.</summary>
public sealed class RedirectTests(ShortlyApp shortly)
{
    private sealed record Link(int Id, string Code, string TargetUrl, long ClickCount);

    private sealed record LinkStats(long TotalClicks, int ClicksInPeriod);

    [Fact]
    public async Task Link_redirects_from_the_cache_and_counts_every_click()
    {
        var cancellationToken = TestContext.Current.CancellationToken;
        var token = await KeycloakSignIn.GetAccessTokenAsync(
            shortly.KeycloakUrl, shortly.WebUrl, "tester", "tester", cancellationToken);
        using var admin = shortly.CreateAdminClient(token);
        using var redirect = shortly.CreateRedirectClient();

        // Create a link with a random code.
        var target = $"https://example.com/api-test/{Guid.NewGuid():N}";
        using var created = await admin.PostAsJsonAsync("/api/links", new { targetUrl = target }, cancellationToken);
        Assert.Equal(HttpStatusCode.Created, created.StatusCode);
        var link = (await created.Content.ReadFromJsonAsync<Link>(cancellationToken))!;
        var cacheKey = $"shortly:link:{link.Code}";
        Assert.False(await shortly.Redis.KeyExistsAsync(cacheKey));

        // 1. Cache miss: the Redirect API reads SQL and stores the link in Redis.
        Assert.Equal(target, await FollowAsync(redirect, link.Code, cancellationToken));
        var cached = JsonNode.Parse((await shortly.Redis.StringGetAsync(cacheKey)).ToString())!;
        Assert.Equal(link.Id, (int)cached["Id"]!);
        Assert.Equal(target, (string)cached["TargetUrl"]!);
        Assert.True(await shortly.Redis.KeyTimeToLiveAsync(cacheKey) > TimeSpan.Zero);

        // 2. Cache hit: change the cached target. The redirect follows Redis, not SQL.
        cached["TargetUrl"] = "https://example.com/from-the-cache";
        await shortly.Redis.StringSetAsync(cacheKey, cached.ToJsonString(), TimeSpan.FromMinutes(1));
        Assert.Equal("https://example.com/from-the-cache", await FollowAsync(redirect, link.Code, cancellationToken));

        // 3. Without the cache entry, SQL has the real target again.
        await shortly.Redis.KeyDeleteAsync(cacheKey);
        Assert.Equal(target, await FollowAsync(redirect, link.Code, cancellationToken));

        // Each redirect queued a click in the Redis Stream. The Admin API writes them to SQL within seconds (module 7).
        var clickCount = await PollAsync(
            async () => (await admin.GetFromJsonAsync<Link>($"/api/links/{link.Id}", cancellationToken))!.ClickCount,
            count => count >= 3, cancellationToken);
        Assert.Equal(3, clickCount);

        var stats = await admin.GetFromJsonAsync<LinkStats>($"/api/links/{link.Id}/stats?days=7", cancellationToken);
        Assert.Equal(3, stats!.TotalClicks);
        Assert.Equal(3, stats.ClicksInPeriod);
    }

    [Fact]
    public async Task Unknown_code_is_404_and_the_answer_is_cached()
    {
        var cancellationToken = TestContext.Current.CancellationToken;
        using var redirect = shortly.CreateRedirectClient();
        var code = $"nope-{Guid.NewGuid():N}"[..16];

        using var response = await redirect.GetAsync($"/{code}", cancellationToken);

        Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
        // A missing link is cached as the JSON literal null, briefly (module 6).
        Assert.Equal("null", (await shortly.Redis.StringGetAsync($"shortly:link:{code}")).ToString());
    }

    /// <summary>Requests a short link and returns where the 302 points.</summary>
    private static async Task<string?> FollowAsync(HttpClient redirect, string code, CancellationToken cancellationToken)
    {
        using var response = await redirect.GetAsync($"/{code}", cancellationToken);
        Assert.Equal(HttpStatusCode.Found, response.StatusCode);
        return response.Headers.Location?.ToString();
    }

    /// <summary>Repeats a read until the condition holds, for at most 30 seconds, and returns the last value.</summary>
    private static async Task<T> PollAsync<T>(Func<Task<T>> read, Func<T, bool> done, CancellationToken cancellationToken)
    {
        var deadline = DateTime.UtcNow.AddSeconds(30);
        var value = await read();
        while (!done(value) && DateTime.UtcNow < deadline)
        {
            await Task.Delay(500, cancellationToken);
            value = await read();
        }
        return value;
    }
}
```

The class gets the fixture through its constructor (`RedirectTests(ShortlyApp shortly)`), so it uses the running application and never starts one itself.

How the first test works:

- **It's a client.** The records `Link` and `LinkStats` are the test's own view of the JSON. The test project has no reference to the API's contract classes, so it also notices when the JSON changes shape.
- **It proves the cache hit by lying to the cache.** After the first redirect, the link is in Redis under `shortly:link:{code}` ([module 6](06-redirect-api.md)). The test writes a different target into that entry. If the next redirect goes to `https://example.com/from-the-cache`, the answer must have come from Redis, because SQL Server still has the real target. Then the test deletes the entry, and the redirect comes from SQL Server again. A test that only measured "the second call is faster" would prove nothing.
- **It waits for the clicks instead of sleeping.** The three redirects put three entries on the Redis Stream, and the Admin API's consumer writes them to SQL Server a moment later ([module 7](07-click-analytics.md)). `PollAsync` asks every half second, for at most 30 seconds. `Assert.Equal(3, …)` then fails both when clicks are lost (fewer than 3) and when they're counted twice (more than 3).
- **It doesn't depend on other data.** The target contains a new GUID, the code is generated, and all assertions are about this one link. That's what makes the test safe to run against your development database, again and again.

The second test needs no token: redirects are public. It checks the negative caching from module 6.

✅ **Checkpoint:** run the two API tests. The AppHost must be stopped (12.3, step 6). In the `Shortly` folder:

```powershell
dotnet test Shortly.Tests --filter "FullyQualifiedName~RedirectTests"
```

After the build and about a minute for the AppHost to start, the last line is:

```text
Passed!  - Failed:     0, Passed:     2, Skipped:     0, Total:     2, Duration: 5 s - Shortly.Tests.dll (net11.0)
```

Your duration differs. It covers only the tests themselves, not the start of the AppHost. No dashboard opens during a test run: the testing builder leaves it out.

## 12.8 The browser test

The second test class does what a user does: it opens the app, signs in on Keycloak's page, creates two links, clicks them, and reads the stats page.

Create `Shortly.Tests/BrowserTests.cs`:

```csharp
using System.Text.RegularExpressions;
using Microsoft.Playwright;
using static Microsoft.Playwright.Assertions;

namespace Shortly.Tests;

/// <summary>The whole app in a browser: sign in, create links, follow them, read the stats.</summary>
public sealed class BrowserTests(ShortlyApp shortly) : IAsyncLifetime
{
    private IPlaywright playwright = null!;
    private IBrowser browser = null!;

    public async ValueTask InitializeAsync()
    {
        playwright = await Playwright.CreateAsync();
        browser = await playwright.Chromium.LaunchAsync(); // headless
    }

    [Fact]
    public async Task Tester_creates_links_follows_them_and_sees_the_clicks()
    {
        var id = Guid.NewGuid().ToString("N")[..10];
        // Targets on a local page, so the test doesn't need the internet: the Admin API's health endpoint.
        var randomTarget = new Uri(shortly.AdminApiUrl, $"health?link=random-{id}").ToString();
        var aliasTarget = new Uri(shortly.AdminApiUrl, $"health?link=alias-{id}").ToString();
        var alias = $"t-{id}";

        await using var context = await browser.NewContextAsync();
        var page = await context.NewPageAsync();

        // Sign in: the app sends the browser to Keycloak, and Keycloak back to the app.
        await page.GotoAsync(shortly.WebUrl.ToString());
        await Expect(page).ToHaveURLAsync(new Regex($"^{Regex.Escape(shortly.KeycloakUrl.ToString())}realms/shortly/"));
        await page.Locator("#username").FillAsync("tester");
        await page.Locator("#password").FillAsync("tester");
        await page.Locator("#kc-login").ClickAsync();
        await Expect(page.Locator("header .user")).ToHaveTextAsync("Signed in as tester");
        await Expect(page.GetByRole(AriaRole.Heading, new() { Name = "My links" })).ToBeVisibleAsync();

        // Create a link with a random code and one with a custom alias.
        await CreateLinkAsync(page, randomTarget, alias: null);
        await CreateLinkAsync(page, aliasTarget, alias);

        var randomRow = page.Locator("tbody tr", new() { HasText = randomTarget });
        var aliasRow = page.Locator("tbody tr", new() { HasText = aliasTarget });
        await Expect(aliasRow.Locator("td").First).ToHaveTextAsync(new Uri(shortly.RedirectApiUrl, alias).ToString());

        // Open the short links: each opens its target in a new tab.
        await FollowShortLinkAsync(page, randomRow, randomTarget);
        await FollowShortLinkAsync(page, aliasRow, aliasTarget);
        await FollowShortLinkAsync(page, aliasRow, aliasTarget);

        // Stats: the clicks reach SQL within a few seconds (module 7), so reload until they're there.
        await aliasRow.GetByRole(AriaRole.Link, new() { Name = "Stats" }).ClickAsync();
        await Expect(page.GetByRole(AriaRole.Heading, new() { Name = $"Stats for {alias}" })).ToBeVisibleAsync();
        var total = page.Locator(".tile-value").First;
        for (var attempt = 0; attempt < 30 && await total.TextContentAsync() != "2"; attempt++)
        {
            await page.WaitForTimeoutAsync(1000);
            await page.ReloadAsync();
            await Expect(total).ToBeVisibleAsync();
        }
        await Expect(total).ToHaveTextAsync("2");
        await Expect(page.Locator("table.referrers")).ToContainTextAsync(shortly.WebUrl.ToString());
    }

    private static async Task CreateLinkAsync(IPage page, string targetUrl, string? alias)
    {
        await page.GetByRole(AriaRole.Link, new() { Name = "New link" }).ClickAsync();
        await Expect(page.GetByRole(AriaRole.Heading, new() { Name = "New link" })).ToBeVisibleAsync();
        await page.GetByLabel("Target URL").FillAsync(targetUrl);
        await Expect(page.GetByLabel("Target URL")).ToHaveValueAsync(targetUrl);
        if (alias is not null)
        {
            await page.Locator("#alias").FillAsync(alias);
        }
        await page.GetByRole(AriaRole.Button, new() { Name = "Save" }).ClickAsync();

        // Saved: back on the list, with the new link in it.
        await Expect(page.GetByRole(AriaRole.Heading, new() { Name = "My links" })).ToBeVisibleAsync();
        await Expect(page.Locator("tbody tr", new() { HasText = targetUrl })).ToHaveCountAsync(1);
    }

    private static async Task FollowShortLinkAsync(IPage page, ILocator row, string expectedTarget)
    {
        var shortLink = row.Locator("td").First.GetByRole(AriaRole.Link);
        var tab = await page.RunAndWaitForPopupAsync(() => shortLink.ClickAsync());
        await tab.WaitForURLAsync(expectedTarget);
        await Expect(tab.Locator("body")).ToHaveTextAsync("Healthy");
        await tab.CloseAsync();
    }

    public async ValueTask DisposeAsync()
    {
        await browser.DisposeAsync();
        playwright.Dispose();
    }
}
```

| Code | Why |
|---|---|
| `playwright.Chromium.LaunchAsync()` | Starts Chromium without a window (headless), which is the default. |
| `browser.NewContextAsync()` | A **browser context** is like a new private window: no cookies, no stored tokens. So the test always starts signed out, and Keycloak always shows its sign-in page. |
| `GotoAsync(WebUrl)`, then `ToHaveURLAsync(…realms/shortly/)` | The route guard sends a signed-out user straight to Keycloak ([module 10](10-angular-frontend.md)). The test checks that the browser really is on the `shortly` realm's page before it types a password. This is the redirect step of the authorization code flow, seen from outside. |
| `#username`, `#password`, `#kc-login` | The ids of the fields and the button on Keycloak's sign-in form. |
| `Signed in as tester`, heading **My links** | Keycloak redirected back with a code, the app exchanged it for tokens, and the list loaded from the Admin API with the access token. One line checks the whole flow from modules 8 to 10. |
| Wait for the heading **New link**, then check the field's value | The form is a lazy-loaded page. Typing before it has rendered can get lost. |
| Targets on the Admin API's `/health` | The test must open the target of a short link, and it shouldn't depend on the internet. `/health` is a local page that answers `Healthy`. The query string makes every target unique, so the test finds its own rows in the list. |
| `RunAndWaitForPopupAsync` | The short links open in a new tab (`target="_blank"`). Playwright calls that a popup. |
| The reload loop | The stats page reads the numbers once, and the clicks reach SQL Server a few seconds after the redirect ([module 7](07-click-analytics.md)). |
| `table.referrers` contains `http://localhost:4200/` | The browser sent the app's address in the `Referer` header when it followed the short link. The Redirect API stored it with the click. |

`RedirectTests` and `BrowserTests` are different classes, so xUnit runs them at the same time against the one application. That's safe because neither test touches the other's data.

## 12.9 Install the browser

Playwright's NuGet package doesn't contain a browser. The build puts a script in the output folder that downloads one. In the `Shortly` folder:

```powershell
dotnet build Shortly.Tests
./Shortly.Tests/bin/Debug/net11.0/playwright.ps1 install chromium
```

Expected: `Build succeeded` with `0 Error(s)`, then download progress that ends with lines containing `downloaded to C:\Users\<you>\AppData\Local\ms-playwright\…`. The download is about 125 MB. If this Chromium version is already on your machine, the script prints nothing.

The browser goes into a folder that all projects share, and each Playwright version wants its own browser version. Run the install command again whenever you update the `Microsoft.Playwright` package.

## 12.10 Run all tests

In the `Shortly` folder, with the AppHost stopped:

```powershell
dotnet test Shortly.Tests
```

✅ **Checkpoint:** after about a minute, the last line is:

```text
Passed!  - Failed:     0, Passed:     3, Skipped:     0, Total:     3, Duration: 8 s - Shortly.Tests.dll (net11.0)
```

What just happened, in terms of the course topics:

- **Aspire:** the test process started your AppHost. It found the three persistent containers and started the migration service, both APIs and `ng serve`. The fixture waited until `admin-api`, `redirect-api` and `web` were healthy, then asked the app model for the URLs and the Redis connection string. After the last test it stopped the processes again.
- **Docker:** run `docker ps --format "table {{.Names}}\t{{.Status}}"` now. The `sql-…`, `redis-…` and `keycloak-…` containers are still up, because they're persistent. The tests added no containers of their own.
- **OAuth and Keycloak:** `tester` signed in twice, once over plain HTTP and once in Chromium. Both times Keycloak issued a token for the audience `shortly-api`, and the Admin API accepted it and stored the links under the tester's `sub`.

The links are still there, because the tests used your development database. To see them (optional): run `aspire run`, open `http://localhost:4200`, sign in as `tester` / `tester`, look at the list, and stop the AppHost again with `Ctrl+C`. Each test run adds three links.

> **Tip:** to watch the browser test, change the launch line in `BrowserTests.cs` temporarily to `browser = await playwright.Chromium.LaunchAsync(new() { Headless = false, SlowMo = 500 });` and run `dotnet test Shortly.Tests --filter "FullyQualifiedName~BrowserTests"`. A Chromium window opens and every action is slowed down by half a second. Change the line back afterwards.

### Running the tests in CI

**CI** (continuous integration) means a build server runs the tests on every change. This course doesn't set up a pipeline, but the tests are ready for one:

- They're headless, so they need no screen.
- The build agent needs Docker, the .NET 11 SDK, Node.js (for `ng serve`) and a trusted development certificate for the HTTPS endpoints. It doesn't need the Aspire CLI: the tests start the AppHost themselves.
- After the build, the pipeline installs the browser with `pwsh Shortly.Tests/bin/Debug/net11.0/playwright.ps1 install --with-deps chromium`. `--with-deps` also installs the system libraries that Chromium needs on Linux.
- A fresh agent has no containers and no volumes. The first start pulls the images, creates the database, and imports the realm from the file. That's the moment the `tester` user in the realm file pays off: nobody has to create it by hand.

## 12.11 Load test: start the deployment with three replicas

The load test runs against the Docker Compose deployment from [module 11](11-deploy-with-docker-compose.md), through the proxy, with three Redirect API replicas. The development setup isn't involved, so keep the AppHost stopped.

First find out whether the deployment still exists:

```powershell
docker compose ls -a
```

- If the list has **no** project whose name starts with `aspire-shortly-`, deploy again. This takes a few minutes:

  ```powershell
  aspire deploy
  ```

- If the project is listed, running or stopped, you don't need to deploy.

Then start everything and scale the Redirect API to three replicas. This command is safe in every case: it starts stopped containers, leaves running ones alone, and adds the missing replicas:

```powershell
./compose.ps1 up -d --scale redirect-api=3
```

✅ **Checkpoint:** three replicas run, and the proxy reaches the Redirect API:

```powershell
./compose.ps1 ps redirect-api --format 'table {{.Name}}\t{{.Status}}'
curl.exe -s -o NUL -w "%{http_code}`n" https://localhost:8001/no-such-link
```

Expected: three containers named `aspire-shortly-…-redirect-api-1`, `-2` and `-3` with a status that starts with `Up`, then `404`. The `404` comes from a Redirect API replica: the code doesn't exist. If you get `502`, the replicas are still starting. Wait 20 seconds and try again.

> **Note:** the deployment's Keycloak imported the realm before `tester` existed (unless you deployed from scratch just now), so the next step signs in as `alice`. It's the same lesson as in 12.3: a changed realm file doesn't change a realm that exists.

## 12.12 Create the link to test

Open **https://localhost:8000** in the browser. You're sent to the deployment's Keycloak on `https://localhost:8002`. Sign in as `alice` / `alice`.

Click **New link** and fill in:

- **Target URL:** `https://example.com/load-test`
- **Custom alias (optional):** `load-test`

Click **Save**.

✅ **Checkpoint:** the list **My links** has a row with the short link `https://localhost:8001/load-test` and `0` in the **Clicks** column. Don't click the short link: every click counts.

## 12.13 The load script

A load generator is a tool, not part of the application, so a small script is the right size for it. It sends many requests to one short link, a limited number at a time, and counts the answers by status code.

Create `loadtest.ps1` in the `Shortly` folder (next to `compose.ps1`):

```powershell
# Load test: sends many GET requests to one short link and counts the answers per status code.
# Example: ./loadtest.ps1 -Requests 3000
param(
    [string]$Url = 'https://localhost:8001/load-test',
    [int]$Requests = 3000,
    [int]$Parallel = 50
)

# Don't follow the 302 to the target: the Redirect API's own answer is what we measure.
# At most $Parallel requests are open at a time. HttpClient queues the rest.
$handler = [System.Net.Http.SocketsHttpHandler]@{ AllowAutoRedirect = $false; MaxConnectionsPerServer = $Parallel }
$client = [System.Net.Http.HttpClient]::new($handler)

$watch = [System.Diagnostics.Stopwatch]::StartNew()
$tasks = 1..$Requests | ForEach-Object { $client.GetAsync($Url) }
[System.Threading.Tasks.Task]::WaitAll($tasks)
$watch.Stop()

$tasks | Group-Object { [int]$_.Result.StatusCode } | Format-Table Count, @{ Label = 'Status'; Expression = 'Name' }
'{0} requests in {1:N1} s: {2:N0} per second' -f $Requests, $watch.Elapsed.TotalSeconds, ($Requests / $watch.Elapsed.TotalSeconds)
```

The script uses the .NET `HttpClient` you know from C#, called from PowerShell:

| Lines | What they do |
|---|---|
| `param(…)` | Three settings with defaults: the short link, the number of requests, and how many may be open at once. |
| `$handler`, `$client` | One `HttpClient` for all requests. `AllowAutoRedirect = $false` returns the `302` instead of fetching `example.com` 3000 times. `MaxConnectionsPerServer = 50` opens at most 50 connections to the proxy, and each connection carries one request at a time. |
| `$tasks = 1..$Requests \| ForEach-Object { $client.GetAsync($Url) }` | Starts all requests without waiting for answers. `GetAsync` returns a `Task` right away, and `HttpClient` queues the requests until one of the 50 connections is free. |
| `[Task]::WaitAll($tasks)` | Waits until every request has an answer. |
| `Group-Object …` | Counts the answers per HTTP status code. |
| The last line | Prints the elapsed time and the requests per second. |

Run it from the `Shortly` folder:

```powershell
./loadtest.ps1
```

✅ **Checkpoint:** all 3000 answers are `302`. Your time and rate differ:

```text
Count Status
----- ------
 3000 302

3000 requests in 1.9 s: 1,579 per second
```

The first run after a deploy is the slowest, because the replicas still compile code and open their first connections to Redis and SQL Server. Run the script a second time later and compare.

## 12.14 Every click was counted once

Go back to the browser tab with **My links** on `https://localhost:8000` and reload the page.

![The link list in the deployed app with 3,000 clicks on the load-test link](images/m12-loadtest-link-clicks.png)

The picture shows two rows: `load-test` with `3,000` clicks, and below it the `aspire-docs` link from module 11 with its own count.

✅ **Checkpoint:** the **Clicks** column of `load-test` shows `3,000`. If it shows less, the Admin API is still writing: reload after a few seconds. (If you ran the script more than once, it shows 3,000 per run.)

Exactly 3,000 is the result that matters, and it isn't a coincidence:

- Three replicas took the requests. None of them writes clicks to SQL Server. Each one adds an entry to the same Redis Stream with `XADD`, which takes well under a millisecond, and answers the `302` ([module 7](07-click-analytics.md)).
- The Admin API reads the stream through a **consumer group**. Redis hands each entry to one consumer of the group, so the same click is never written by two consumers. The consumer acknowledges an entry only after the SQL commit, so a click that was read but not yet written isn't lost when the Admin API restarts.
- The replicas share nothing in memory. The cache and the stream are in Redis, the links in SQL Server. That's what made scaling to three a one-line command in module 11.

Click **Stats** on the `load-test` row: **3,000** clicks in total, all of them today, and no referrers, because the script sends no `Referer` header.

## 12.15 Which replica answered

The proxy writes one log line per short-link request, and module 11 configured that line to include the **upstream**: the address of the replica that answered. Look at the last three of those lines:

```powershell
./compose.ps1 logs --no-log-prefix proxy | Select-String 'upstream=' | Select-Object -Last 3
```

The filter on `upstream=` is needed because the same log holds the app's requests on port 8000 in another format, and you just used the app. Each line looks like this (your addresses differ):

```text
172.20.0.1 "GET /load-test HTTP/1.1" 302 upstream=172.20.0.10:8080
```

Now count the lines per upstream address:

```powershell
./compose.ps1 logs proxy --since 15m | Select-String '/load-test .* upstream=(\S+)' | ForEach-Object { $_.Matches[0].Groups[1].Value } | Group-Object | Format-Table Count, Name
```

`--since 15m` limits the log to the last 15 minutes. `Select-String` keeps the lines for `/load-test` and captures the address after `upstream=`, and `Group-Object` counts each address.

✅ **Checkpoint:** three addresses, each with about a third of the requests (the counts add up to 3,000 per run in the last 15 minutes):

```text
Count Name
----- ----
 1011 172.20.0.10:8080
  983 172.20.0.11:8080
 1006 172.20.0.12:8080
```

These are the addresses of the three `redirect-api` containers on the Compose network. To see which container has which address:

```powershell
./compose.ps1 ps -q redirect-api | ForEach-Object { docker inspect -f '{{.Name}} {{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' $_ }
```

Docker's DNS answers the name `redirect-api` with all three addresses, and nginx spreads the requests over them ([module 11](11-deploy-with-docker-compose.md)).

## 12.16 The traces in the deployment's dashboard

Every replica sends its telemetry to the dashboard container of the deployment. Get the dashboard's login URL into a variable and print it:

```powershell
$login = (./compose.ps1 logs shortly-dashboard | Select-String 'http://localhost:18888/login\?t=\w+' | Select-Object -Last 1).Matches[0].Value
$login
```

Expected: a URL of the form `http://localhost:18888/login?t=…`. Keep this terminal open: the next commands use `$login`.

> **Why `-Last 1`:** the dashboard container makes a new login token every time it starts, and its log keeps the lines of earlier starts. After `./compose.ps1 stop` and `start` the log has two login lines, and only the newest token is valid.

**In the browser.** Open that URL. The dashboard opens on **Structured logs**: click **Traces**. Two banners may be at the top of the page: the **Endpoint is unsecured** warning that [module 11](11-deploy-with-docker-compose.md) explained, and an invitation to give feedback about the dashboard. You can close both. The pictures below were taken after closing them.

The list also contains the Admin API's stream reads, so type `GET {code}` in the **Filter…** box above the trace list, at the top right of the page next to the **Type** list. Now every row is one request to the Redirect API, named `redirect-api: GET {code}`.

![The Traces page of the deployment's dashboard filtered on the Redirect API's requests](images/m12-loadtest-traces.png)

In the picture, `GET {code}` is in the filter box, every row has `redirect-api (3)` in the **Spans** column, and the line below the list says `Showing 3,001 traces`: the 3,000 requests of the load test and the `/no-such-link` request from 12.11. Your total is higher if the Redirect API got more requests since the dashboard container last started.

Click one of the traces, then click its top span, `GET {code}`. The span details open. Type `shortly` in the filter box of the details to find the attribute `shortly.cache`.

![One redirect trace from the load test with its Redis spans and the shortly.cache attribute](images/m12-loadtest-trace-detail.png)

In the picture, the trace has three spans, `GET {code}` with `DATA redis GET` and `DATA redis XADD` below it, and the span details on the right show `shortly.cache` with the value `hit`.

What to notice:

- A complete trace of a **cache hit** has three spans: the request `GET {code}` and two Redis calls below it, the `GET` that reads the cache and the `XADD` that queues the click. No SQL. That's why these requests take a millisecond or two.
- `shortly.cache` is the tag the Redirect API sets on its request span ([module 6](06-redirect-api.md)): `hit` or `miss`. A **miss** has two more spans: the SQL `SELECT` and the Redis call that stores the link.
- Right after a load test some traces show only one span. The child spans arrive a moment later.

**From the command line.** The Aspire CLI can read the same telemetry from a dashboard. The last five traces:

```powershell
aspire otel traces redirect-api --dashboard-url $login --limit 5
```

Expected: a table with five rows named `redirect-api: GET {code}`, each with a span count, a duration and the status `OK`, and below it `Showing 5 of … traces`.

And the count of hits and misses over all `/load-test` requests the dashboard has:

```powershell
$spans = aspire otel spans redirect-api --dashboard-url $login --limit 20000 --format Json | ConvertFrom-Json
$spans | Where-Object { $_.attributes.'url.path' -eq '/load-test' } | Group-Object { $_.attributes.'shortly.cache' } | Format-Table Count, Name
```

✅ **Checkpoint:** nearly all requests were cache hits. After one run of the load script:

```text
Count Name
----- ----
 2950 hit
   50 miss
```

Your miss count is between 1 and 50. The link was new, so the cache was empty. The first requests arrived at the same moment, up to 50 because that's the script's limit, and each of them found nothing in Redis and read SQL Server. From then on every request was a hit. A second run has only hits, until the cache entry expires. If the two counts add up to less than 3,000, the last spans haven't arrived yet: run the two lines again.

> **Note:** the dashboard keeps telemetry in memory and has a limit (10,000 traces by default). It drops the oldest, so after a few load test runs the numbers stop growing. The dashboard is a development and diagnostics tool. A production system sends the same OpenTelemetry data to a monitoring system that stores it.

---

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `dotnet test` or `dotnet build` fails with `MSB3027` or `MSB3021`: `Could not copy "…apphost.exe" to "…Shortly.AppHost.exe"`, `The file is locked by: "Shortly.AppHost"` | The AppHost is still running. Stop `aspire run` with `Ctrl+C` (or run `aspire stop`), then try again. |
| A test fails with `Sign-in as 'tester' failed (HTTP 200)` | Keycloak doesn't know `tester`, so it showed the sign-in form again. The realm wasn't imported again: do 12.3, and check the **Users** list. |
| A test fails with `401` from the Admin API right after 12.3 | The Admin API still has the old realm's signing keys. That happens when it kept running after the realm was imported again. Stop the AppHost and run the tests again. |
| The fixture fails after 5 minutes with `OperationCanceledException` or `TaskCanceledException` | A resource didn't become healthy. Most often a port is in use: 8080 by another Keycloak container, 4200 by another `ng serve`, or an API port by a process that's still running. `Get-NetTCPConnection -LocalPort 8080,4200 -State Listen` shows who listens. Also check that Docker Desktop is running. To see what's wrong, run `aspire run` and look at the dashboard. |
| The fixture times out, and `web` is the resource that never gets healthy | Check the line from 12.2: it must be `.WithHttpHealthCheck("/")`, below `.WithHttpEndpoint(port: 4200, isProxied: false)`. |
| `Endpoint 'https' for resource 'keycloak' not found` | The Keycloak endpoint is named `http` (12.5). |
| `Executable doesn't exist at …\ms-playwright\chromium_headless_shell-…` | The browser for this Playwright version isn't installed. Do 12.9. |
| The browser test times out waiting for the target URL, and the new tab shows `chrome-error://chromewebdata/` | The browser couldn't open the target, which is on the Admin API (`/health`). Check that the development certificate is trusted: `dotnet dev-certs https --check --trust`. |
| `./compose.ps1` says `Expected one aspire-shortly-* Compose project, found 0` | There's no deployment. Run `aspire deploy`, then the scale command (12.11). |
| `aspire deploy` fails with `MSB3027` | The AppHost is running. Stop it first. |
| The load script reports some `502` answers | Replicas were still starting, right after `aspire deploy` or the scale command. Wait 20 seconds and run the script again. |
| The load script reports `404` for every request | The link `load-test` doesn't exist in the deployment. Create it as in 12.12, with exactly this alias. |
| The load script fails with an error about the SSL connection or the certificate | The proxy's certificate isn't trusted. Open `https://localhost:8001/load-test` in the browser: if it warns about the certificate too, fix the certificate as described in [module 11](11-deploy-with-docker-compose.md). |
| All requests went to one replica | The proxy looks the name `redirect-api` up every 10 seconds. If you scaled a moment ago, wait and run the script again. |
| `$login` is empty, or `.Matches` fails with `You cannot call a method on a null-valued expression` | The dashboard's log has no login line. Check that the container runs: `./compose.ps1 ps shortly-dashboard`. |
| `aspire otel traces` or `aspire otel spans` fails with `Could not fetch telemetry data from the dashboard. The login token in the URL is invalid or expired.` | `$login` holds an old token. The dashboard container makes a new token at every start, for example after `./compose.ps1 stop` and `start`, and its log still has the old login lines. Run the two lines at the start of 12.16 again. The first must end with `Select-Object -Last 1).Matches[0].Value`, which takes the newest login line. Open the new URL in the browser too. |

## Recap

You built:

- A `tester` user in the realm file, and imported the realm again.
- A health check that makes the `web` resource healthy only when the Angular dev server answers.
- The test project `Shortly.Tests` with a fixture that starts the AppHost once, a sign-in helper, two API tests and one browser test.
- A load script, and a load test of the deployment with three Redirect API replicas.

You learned:

- **Aspire:** `DistributedApplicationTestingBuilder` runs the real AppHost inside a test. Tests wait for *healthy*, not for *started*, and take URLs and connection strings from the app model. Fixed ports mean the tests and `aspire run` take turns. Persistent containers and their volumes are shared between both.
- **OAuth 2.0 and Keycloak:** a test can run the authorization code flow with PKCE over plain HTTP and get a real token, so no shortcut such as the password grant has to be opened. Test users belong in the realm file, and a changed realm file needs a new import.
- **Playwright:** a headless browser checks the one thing no API test can: the sign-in redirect, the Keycloak page and the app working together.
- **Docker:** `docker compose` scales a service, the proxy log shows which replica answered, and the deployment's dashboard shows the traces of all replicas in one place.

## Check your understanding

1. The fixture passes `"DcpPublisher:RandomizePorts=false"` to the testing builder. What does that switch off, why does Shortly need it, and what's the consequence?

   <details><summary>Answer</summary>

   By default the testing builder gives every endpoint a random port, so tests can run next to `aspire run` or next to each other. Shortly has three URLs that are fixed outside the AppHost: the token issuer `https://localhost:8080/realms/shortly` that the Admin API checks, the redirect URI `http://localhost:4200/*` in the realm, and `shortUrlBase` in the Angular app's `config.json`. With random ports, sign-in and token validation would fail. The consequence: the tests use the same ports as `aspire run`, so the two can't run at the same time.

   </details>

2. Why did the `web` resource need `WithHttpHealthCheck("/")` before the tests could rely on `WaitForResourceHealthyAsync("web")`?

   <details><summary>Answer</summary>

   A resource without a health check is healthy as soon as it's running. For `web` that's the moment the `ng serve` process starts, several seconds before the Angular app is built and the server answers. With the HTTP health check, `web` is healthy only when `GET /` returns `200`, so the browser test doesn't start too early.

   </details>

3. The realm doesn't allow the password grant. How does the API test get a token for `tester` anyway, and why didn't we just enable the password grant for testing?

   <details><summary>Answer</summary>

   The sign-in helper does the authorization code flow with PKCE over HTTP: it requests the authorization endpoint, posts the user name and password to Keycloak's sign-in form, reads the authorization code from the `Location` header of the `302`, and exchanges the code and the code verifier for tokens. Enabling the password grant would change the realm for every client that knows the client id, also in the deployment, only to make a test shorter. And the tests would then use a different flow than the real app, so they would prove less.

   </details>

4. How does `RedirectTests` prove that a redirect was answered from the Redis cache and not from SQL Server?

   <details><summary>Answer</summary>

   After the first redirect it overwrites the cache entry `shortly:link:{code}` with a different target URL. The next redirect goes to that changed target, which exists only in Redis: SQL Server still has the original. After the test deletes the cache entry, the redirect goes to the original target again, which shows the fallback to SQL Server.

   </details>

5. In the load test, three replicas handled 3000 requests and the click count rose by exactly 3000. Which design decisions from earlier modules make that work?

   <details><summary>Answer</summary>

   The Redirect API keeps no state in memory: the cache is in Redis and the links are in SQL Server, so any replica can answer any request (module 11). A redirect doesn't write the click to SQL Server. It appends an entry to a Redis Stream (module 7). The Admin API reads the stream through a consumer group, which delivers each entry to one consumer and keeps it pending until it's acknowledged, so clicks are neither lost nor counted twice, however many replicas produce them.

   </details>

## Commit

In the `Shortly` folder:

```powershell
git add Shortly.sln Shortly.AppHost Shortly.Tests loadtest.ps1
git status
```

`git status` should list `Shortly.sln`, `Shortly.AppHost/AppHost.cs`, `Shortly.AppHost/Realms/shortly-realm.json`, `loadtest.ps1`, and the new files `Shortly.Tests/BrowserTests.cs`, `Shortly.Tests/KeycloakSignIn.cs`, `Shortly.Tests/RedirectTests.cs`, `Shortly.Tests/Shortly.Tests.csproj` and `Shortly.Tests/ShortlyApp.cs`. It must not list anything under `bin`, `obj` or `aspire-output`.

```powershell
git commit -m "Verify: Aspire integration tests, Playwright browser test, tester user, web health check, load test script"
```

---

## Course wrap-up

You started with an empty folder. You now have a complete, tested, deployed application, and you wrote every part of it yourself.

```text
 development (aspire run)
   browser ──► web (ng serve, 4200) ──► admin-api ──► SQL Server ◄── migrations
      │                                  │    ▲
      │ sign-in                 validates│    │ clicks (Redis Stream)
      ▼                            tokens│    │
   keycloak (8080) ◄─────────────────────┘   redirect-api ──► Redis (cache) and SQL Server

 deployment (aspire deploy, Docker Compose)
   browser ──► proxy (nginx, HTTPS)
                 ├─ 8000 ──► web (nginx) and admin-api
                 ├─ 8001 ──► redirect-api ×3
                 └─ 8002 ──► keycloak (production mode) ──► keycloak-db (Postgres)
   all services ──► telemetry ──► dashboard (18888)
```

What you learned, by topic:

| Topic | What you can do now | Modules |
|---|---|---|
| **Aspire** | Describe an application as code in an AppHost: containers, projects, a JavaScript app, parameters. Connect resources with `WithReference`, order their start with `WaitFor` and `WaitForCompletion`, and use health checks. Add client integrations and ServiceDefaults to services. Read console logs, structured logs, traces and metrics in the dashboard. Publish and deploy the same model to Docker Compose. Start the model from tests. | 1, 2, 4–7, 11, 12 |
| **Docker** | Explain images, containers, volumes, ports and networks, and inspect them with the `docker` CLI. Write Dockerfiles with multi-stage builds. Read a Compose file, run a deployment with `docker compose`, put a reverse proxy in front of it, and scale a service. | 0, 2, 11, 12 |
| **OAuth 2.0 and OpenID Connect** | Name the roles, tokens and endpoints. Explain the authorization code flow with PKCE and walk through it by hand, in a single-page app, and in test code. Read a JWT, and validate issuer, audience, signature and lifetime in an API. Tell `401` from `403`. | 8, 9, 10, 12 |
| **Keycloak** | Run Keycloak as a container, in development mode and in production mode behind a proxy. Create realms, clients, users and mappers in the admin console, and keep a realm as a file that is imported. Know when a realm file is imported and when it isn't. | 8, 9, 11, 12 |

Along the way you also used EF Core migrations run by a worker, cache-aside with Redis, Redis Streams with consumer groups, an Angular app with a route guard and a token interceptor, and nginx.

## Clean up your machine

Shortly leaves containers, volumes and images on your machine. They use several gigabytes of disk space, and running containers use memory. Clean up when you're done with the course.

> **Note:** the commands in this section delete data: all links, clicks and Keycloak users, in the deployment and in development. Your source code and your git history are not touched. If you want to keep working with Shortly, skip this section. Stopping is enough: `Ctrl+C` for the AppHost and `./compose.ps1 stop` for the deployment.

> **Note:** Docker doesn't know what belongs to this course. Names such as `sql-…`, `redis-…`, `keycloak-…`, `web` and `proxy` are common, and a second copy of Shortly on the same machine uses the same names with another suffix. So every step below first lists what it is about to remove. Read each list, and remove only what is yours. Don't use `docker system prune` or `docker volume prune` as a shortcut: they don't stop at this course.

Run everything in the `Shortly` folder.

**1. Remove the deployment.** List the Compose projects on your machine:

```powershell
docker compose ls -a
```

Find the line whose name starts with `aspire-shortly-`. Its **CONFIG FILES** column must show the `docker-compose.yaml` in the `Shortly.AppHost\aspire-output` folder of *this* `Shortly` folder: that path tells you the project is yours. Remember its full name. If there is no such line, there is no deployment: go on with step 2.

These are the containers of the project. Every name starts with the project name:

```powershell
./compose.ps1 ps -a --format 'table {{.Name}}\t{{.Status}}'
```

Now remove the project. `down` removes its containers and its network, and `-v` removes its volumes too:

```powershell
./compose.ps1 down -v
```

`compose.ps1` gives the project name to `docker compose -p`, so this touches nothing outside the project. If the script stops with `Expected one aspire-shortly-* Compose project, found 2`, another copy of Shortly is deployed on this machine. Then run the script's last line yourself. Replace `<your project name>` with the name of the project whose config file is in this folder:

```powershell
docker compose -p <your project name> -f Shortly.AppHost/aspire-output/docker-compose.yaml --env-file Shortly.AppHost/aspire-output/.env.Production down -v
```

Check:

```powershell
docker compose ls -a
docker volume ls --filter "name=aspire-shortly-"
```

Your project is no longer in the first list, and the second list has no volume whose name starts with your project name. A line with another `aspire-shortly-…` name belongs to another copy of Shortly: leave it alone.

**2. Remove the development containers and volumes.** The SQL Server, Redis and Keycloak containers of `aspire run` are persistent, so stopping the AppHost never removed them. Aspire can remove them, and only the ones of this AppHost, but it needs a running AppHost for that ([module 2](02-model-the-apphost.md), section 2.14). Start it in a first terminal:

```powershell
aspire run
```

When the dashboard shows `sql` as running, open a second terminal in the `Shortly` folder. Ask Aspire for the name of *this* AppHost's SQL Server container, and keep the suffix that all its containers share:

```powershell
$sql = (aspire describe sql --format Json | ConvertFrom-Json).resources[0].name
$suffix = $sql -replace '^sql-', ''
$sql, $suffix
```

Expected: two lines such as `sql-5782b124` and `5782b124`, with your own eight characters. If the second line is empty, stop here and don't run the next commands. Now list what carries this suffix:

```powershell
docker ps -a --filter "name=-$suffix"
docker volume ls --filter "name=shortly.apphost-$suffix"
```

Expected: the three containers `sql-…`, `redis-…` and `keycloak-…` with your suffix (plus the deployment's containers, if you skipped step 1 and their project name has the same suffix), and three volumes that end in `-sql-data`, `-redis-data` and `-keycloak-data`. In the volume names, the suffix is followed by two more characters. This is what the next command removes. It stops the AppHost, also the `aspire run` in the first terminal, removes the AppHost's persistent containers, and with `--volumes` also their data volumes:

```powershell
aspire stop --force --volumes
```

Check: run the two list commands again, in the same terminal. Both should print only a header line. If something with your suffix is still listed, remove it by name: the container first, with `docker rm -f <name>`, then the volume, with `docker volume rm <name>`.

Containers named `sql-…`, `redis-…` or `keycloak-…` with another suffix, and `shortly.apphost-…` volumes with another suffix, belong to another solution or another copy of Shortly. These commands don't list them, and you leave them alone.

**3. Remove the images that `aspire deploy` built.** Every deploy built five images, `migrations`, `admin-api`, `redirect-api`, `web` and `proxy`, and gave them the tag `aspire-deploy-<date and time>` ([module 11](11-deploy-with-docker-compose.md), section 11.10). After a few deploys there are many. List the images with such a tag, each with the time it was built:

```powershell
docker image ls --format '{{.Repository}}:{{.Tag}}  (created {{.CreatedAt}})' | Select-String '^(migrations|admin-api|redirect-api|web|proxy):aspire-deploy-'
```

Check the list before you remove anything. The date and time in a tag is the moment of one `aspire deploy` run, in UTC; the `created` time next to it is in your local time. Another copy of Shortly, or another Aspire solution with a resource called `web` or `proxy`, makes images with the same names and the same kind of tag. If some of the lines are not from your deploys of this solution, do not use the one-go command below: remove yours one by one with `docker image rm <name>:<tag>`. Only if every line is yours, remove them in one go:

```powershell
docker image ls --format '{{.Repository}}:{{.Tag}}' | Select-String '^(migrations|admin-api|redirect-api|web|proxy):aspire-deploy-' | ForEach-Object { docker image rm $_.Line }
```

The same images can have two more kinds of tag (11.10): `latest` on the three .NET images, and a long hash on `web` and `proxy`. An image is deleted only when its last tag is removed. List what is left under the five names:

```powershell
docker image ls --format '{{.Repository}}:{{.Tag}}' | Select-String '^(migrations|admin-api|redirect-api|web|proxy):'
```

Don't remove this list in one go. Here only the name decides, and the names are generic: `web:latest` or `proxy:<something>` can just as well be an image that another project of yours built. Remove the ones you recognise as Shortly's, one by one, with `docker image rm <name>:<tag>`. If you aren't sure about one, leave it: an image that stays costs disk space and nothing else.

**4. Decide about the base images.** The images that were pulled from registries are still there: SQL Server (the largest, about 1.7 GB), Keycloak, Postgres, Redis, nginx, Node.js and the Aspire dashboard. They aren't Shortly's own. Any other project on your machine that uses the same image shares it, and has to download it again if you remove it. So look before you delete:

```powershell
docker image ls
```

Remove only the ones you know nothing else needs, with `docker image rm <repository>:<tag>`. Docker refuses to remove an image that a container still uses. `docker system df` shows how much space images, containers, volumes and the build cache take.

**5. Optional: remove the Playwright browser.** This removes the browsers that this project's Playwright version uses:

```powershell
./Shortly.Tests/bin/Debug/net11.0/playwright.ps1 uninstall
```

The browsers are in the folder that all projects on your machine share (12.9). Another project that uses the same Playwright version loses its browser too, and has to run its own install command again. Skip this step if you use Playwright for anything else. Don't add `--all`: that removes the browsers of every Playwright installation on the machine.

What stays, on purpose: the tools from module 0 (.NET SDK, Aspire CLI, Docker Desktop, Node.js), the trusted development certificate, and your `Shortly` folder with its git history. The folder `Shortly.AppHost/aspire-output` and the deployment state under `%USERPROFILE%\.aspire\deployments` contain the generated passwords of a deployment that no longer exists. They're harmless. After a clean-up, `aspire run` and `aspire deploy` build everything again from your code: containers, volumes, the database, the realm.

## Where to go next

Shortly is small on purpose. Each topic of the course goes much further, and the official documentation is the best next step:

- **Aspire: aspire.dev.** Look at the list of integrations (the same model works for PostgreSQL, RabbitMQ, Azure and AWS services and many more), at the other deployment targets besides Docker Compose, such as Kubernetes and Azure Container Apps, and at the testing section for more patterns. You can search the same documentation from the terminal: `aspire docs search <text>`.
- **Docker: docs.docker.com.** Good next subjects are image registries (pushing your images somewhere a server can pull them from), keeping images small and secure, Compose features you haven't used (profiles, health checks, resource limits), and what changes when you move from one host to an orchestrator such as Kubernetes.
- **Keycloak: keycloak.org.** Shortly only asks "who is this?". Keycloak can also answer "what may they do?": realm and client roles, groups, and mapping them into tokens. Then identity providers (sign in with an existing company or social account), multi-factor authentication, custom themes for the sign-in page, and the guides for running Keycloak in production.
- **OAuth 2.0 and OpenID Connect: oauth.net.** Read about refresh tokens and their rotation, the client credentials grant for service-to-service calls, the security best practices that explain why the flows look the way they do, and the backend-for-frontend pattern as an alternative to keeping tokens in the browser.
- **Playwright: playwright.dev.** Tracing and screenshots for failed tests, and reusing a signed-in state so not every test has to go through the sign-in page.

Ideas for extending Shortly on your own, each one a good exercise for one topic:

- Add an `admin` role in Keycloak and an endpoint that lists everyone's links, protected by a role check. You'll finally see a `403`.
- Add a second API replica type: scale the Admin API, and watch the consumer group share the click entries between two consumers.
- Add a unit test project for the alias rules and the short code generator, and compare how fast it runs with `Shortly.Tests`.
- Add link expiry dates, and make the cache entry's lifetime respect them.

That's the course. You have the code, the commits and the understanding to build the next distributed application yourself.

---

Back to the [course index](README.md)
