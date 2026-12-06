# Build Shortly: a hands-on course in Aspire, Docker, OAuth 2.0 / OpenID Connect and Keycloak

In this course you build **Shortly**, a link shortener in the style of bit.ly, from an empty folder to a deployed system. You type every line of code yourself, run the system after every change, and look at what it does through the Aspire dashboard.

## What you build

A signed-in user pastes a long URL into Shortly and gets a short one back, for example `https://localhost:<port>/aB3xK9p`. Anyone who opens the short URL is redirected to the long one, and Shortly counts the click.

The finished system has these parts:

| Part | What it is | What it does |
|---|---|---|
| `shortly-web` | Angular app | Sign in, list your links, create and edit links (with an optional custom alias), see click statistics per link |
| `Shortly.Admin.Api` | ASP.NET Core Web API | Create, list, update and delete links. Requires a signed-in user. Also writes click statistics |
| `Shortly.Redirect.Api` | ASP.NET Core Web API | One anonymous endpoint, `GET /{code}`, that redirects to the long URL |
| `Shortly.MigrationService` | .NET worker service | Applies the database migrations, then exits |
| `Shortly.Data` | Class library | The EF Core model, shared by the three .NET applications |
| SQL Server | Container | Stores links and click events |
| Redis | Container | Caches links for the Redirect API and carries click events to the Admin API |
| Keycloak | Container | Signs users in and issues the tokens that the Admin API validates |
| `Shortly.AppHost` | Aspire AppHost | Describes all the parts above in C# and starts them with one command |

[Module 0](00-introduction.md) has the architecture diagram and the reasons behind this design.

## What you learn

The link shortener is the vehicle. The course is about four things:

- **Aspire.** Describe a system of several applications, containers and a frontend in one C# file, start it all with `aspire run`, and let Aspire hand out connection strings and URLs. Use the Aspire dashboard to read console logs, structured logs, distributed traces and metrics. Generate a deployment from the same description.
- **Docker.** What images, containers, registries, volumes and port mappings are; how to inspect running containers with the `docker` command; how to write a Dockerfile; how a Docker Compose file describes a whole deployment.
- **OAuth 2.0 and OpenID Connect.** Who the parties are, what an access token and an ID token contain, what scopes, claims and audiences are for, and how the authorization code flow with PKCE works, step by step, with real tokens you decode yourself.
- **Keycloak.** Realms, clients, users and scopes. You configure Keycloak by hand in its admin console first, then turn that configuration into a file that is loaded automatically.

You also get working experience of EF Core migrations run by a separate service, cache-aside with Redis, Redis Streams, JWT bearer validation in ASP.NET Core, and integration tests that start the whole system.

## Who the course is for

You should be comfortable with:

- C# and ASP.NET Core: controllers, dependency injection, configuration
- The basics of EF Core: entities, a `DbContext`, LINQ queries
- A terminal

You do **not** need to know Aspire, Docker, containers, OAuth, OpenID Connect or Keycloak. Those are explained from the beginning. You also don't need to know Angular, Redis or nginx: the course gives you complete files for those parts and explains them briefly.

The course is written for **Windows 11** with **PowerShell 7** and either **Visual Studio Code** or **Visual Studio**.

## Modules

Do the modules in order. Each one starts from the result of the one before.

| # | Module | What it covers | Time (about) |
|---|---|---|---|
| 0 | [Introduction and setup](00-introduction.md) | Architecture of Shortly; what Aspire is; Docker in 10 minutes; install and verify the tools | 60 min |
| 1 | [Scaffold the solution](01-scaffold-the-solution.md) | AppHost and ServiceDefaults anatomy; the `aspire` CLI; first run; first tour of the dashboard | 60 min |
| 2 | [Model the AppHost](02-model-the-apphost.md) | Hosting integrations; containers hands-on; `WithReference`, connection strings, service discovery, `WaitFor` | 90 min |
| 3 | [Data layer (EF Core)](03-data-layer.md) | Entities, DbContext, design-time factory, first migration | 30 min |
| 4 | [Migration service](04-migration-service.md) | Client integrations; a worker that migrates and exits; `WaitForCompletion`; health checks | 45 min |
| 5 | [Admin API](05-admin-api.md) | Link CRUD; Redis client integration; structured logs and distributed traces | 60 min |
| 6 | [Redirect API](06-redirect-api.md) | Cache-aside with Redis; 302 vs 301; comparing traces; resource commands | 75 min |
| 7 | [Click analytics](07-click-analytics.md) | Redis Streams and consumer groups; a background consumer; metrics | 90 min |
| 8 | [OAuth 2.0, OpenID Connect and Keycloak](08-oauth-oidc-and-keycloak.md) | The theory; Keycloak concepts; build a realm, client and user by hand; walk the flow and inspect a token | 90 min |
| 9 | [Secure the Admin API](09-secure-the-admin-api.md) | Realm as code; JWT bearer validation; audience; 401 vs 403; link owner from the token | 75 min |
| 10 | [Angular frontend](10-angular-frontend.md) | Authorization code flow with PKCE in a single-page app; route guard; token interceptor; dev proxy | 120 min |
| 11 | [Deploy with Docker Compose](11-deploy-with-docker-compose.md) | Dockerfiles; `aspire publish` and `aspire deploy`; the Compose file; reverse proxy; scaling; Keycloak in production mode; secrets | 150 min |
| 12 | [Verify](12-verify.md) | Integration tests with `Aspire.Hosting.Testing`; a Playwright browser test; load test; wrap-up | 120 min |

The times are rough estimates for typing the code and doing the checks, about 18 hours in total. Modules 3, 4 and 5 each have an optional exercise of about 15 minutes on top. The first run of modules 0, 2 and 11 also downloads tools and container images, which depends on your connection. Plan for three days in total.

## How to use the course

### Type the code yourself

The course never gives you a script that writes code for you. Projects are created with the same command-line tools a developer uses every day (`dotnet new`, `aspire add`, `ng new`). Everything after that, you write:

- **New file:** the text says "Create `path/to/File.cs`:" followed by the complete file.
- **Changed file:** the text either shows the complete new file, or names the exact line to find and shows what to put there.
- **Deleted file:** the text says "Delete `path/to/File.cs`".

Typing is slower than pasting, and that is the point: you read each line as you write it. If you are short on time, paste the plain .NET and Angular parts, and type the parts about Aspire, Docker, tokens and Keycloak.

### Paths and commands

- The folder that holds the solution is called **the `Shortly` folder**. You choose where it lives. The examples use `C:\Courses\Shortly`.
- All paths in the text are relative to the `Shortly` folder. `Shortly.AppHost/AppHost.cs` means `C:\Courses\Shortly\Shortly.AppHost\AppHost.cs`.
- Commands are **PowerShell 7** and run in the `Shortly` folder unless the text names another folder.
- **Your port numbers differ from anyone else's.** The project templates give every project random ports. Where the text says `<port>`, use the value from your own terminal output or from the Aspire dashboard. A few ports are fixed by the course and are the same for everyone: Keycloak uses `8080`, the Angular app uses `4200`, and the deployment in module 11 uses `8000`, `8001`, `8002` and `18888`.

### Checkpoints

Every hands-on step ends with a checkpoint:

> **✅ Checkpoint:** what you should see now.

Don't go on until your result matches. If it doesn't, look in the **Troubleshooting** section at the end of the module. It lists the failures that really happen at that point, with cause and fix.

### Commits

Module 1 creates a git repository, and every module from 1 onwards ends with a commit. The commits give you:

- a known-good state to go back to (`git restore .` throws away uncommitted changes),
- a way to see exactly what a module changed (`git show --stat`),
- a way to find a typing mistake (`git diff` shows what you changed since the last commit).

### Screenshots

The screenshots show two things: **how to do a task in a user interface** (the Aspire dashboard, the Keycloak admin console) and **what a successful result looks like** (a trace, a log, the running app). Compare them with your own screen at the checkpoints. Ports, IDs, timestamps and durations in your screen will differ from the picture; the structure should be the same. The text describes what to notice in each picture, so you can follow the course without them.

### Notes in the text

> **Note:** a detail worth knowing.

> **Why:** the reason behind a decision or a line of code.

> **Tip:** a shortcut or a good habit.

### Each module ends with

- **Recap:** what you built and what you learned.
- **Check your understanding:** a few questions. Answer them before you open the answers.
- **Commit:** the `git` commands for the module.

## Versions

The course was written and verified on Windows 11 in December 2026 with these versions:

| Component | Version |
|---|---|
| .NET SDK | 11.0.100 |
| Aspire CLI | 17.0.1 |
| Aspire project templates (`Aspire.ProjectTemplates`) | 17.0.1 |
| Aspire NuGet packages | 17.0.1 (the Keycloak packages: `17.0.1-preview.1.26602.2`) |
| EF Core | 11.0.0 |
| Docker Desktop (Docker Engine) | Engine 29.10.1, Linux containers |
| Node.js / npm | 24.22.1 / 11.19.1 |
| Angular CLI | 22.2.3 |
| Keycloak (container image) | 26.8 |
| SQL Server (container image) | 2022 |
| Redis (container image) | 8.10 |
| PowerShell | 7 |

The modules pin package versions in every `dotnet add package` command, so the code keeps working when newer packages ship. Newer patch versions of the tools (for example .NET SDK 11.0.2xx or Aspire CLI 17.0.x) should work. A newer **major** version of Aspire, .NET or Angular can change template output and API names, and the text may then no longer match what you see.

> **Note:** Aspire 17 differs from what many older tutorials, blog posts and AI assistants show. For example, .NET projects are registered in the AppHost with `AddDotnetProject` and a path, where older material uses `AddProject<T>`, and the generated AppHost project no longer uses `Aspire.AppHost.Sdk`. When this course and an older source disagree, follow the course.

---

Start here: [Module 0: Introduction and setup](00-introduction.md)
