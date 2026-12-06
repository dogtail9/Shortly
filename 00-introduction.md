# Module 0: Introduction and setup

> **Time:** about 60 minutes (more on a slow connection) · **You need:** a Windows 11 machine where you may install software

## What you'll learn

- How the finished Shortly system is put together, and why it is split the way it is
- What Aspire is, which problem it solves, and what the words AppHost, resource, integration, ServiceDefaults and dashboard mean
- What a container image, a container, a registry, a volume and a port mapping are
- How to install and verify every tool the course uses

This module has no code. You read, install and check. [Module 1](01-scaffold-the-solution.md) starts building.

## Where you are

You have nothing yet: no folder, no code. All you need is a terminal with **PowerShell 7**. Open one (Windows Terminal → PowerShell) and run:

```powershell
$PSVersionTable.PSVersion.Major
```

It should print `7`. If it prints `5`, you are in the older Windows PowerShell. Install PowerShell 7 with `winget install Microsoft.PowerShell`, then open a new terminal and choose the **PowerShell** profile (not "Windows PowerShell").

## Concepts

### The system you are going to build

Shortly is a link shortener. A signed-in user creates short links and sees how often they are clicked. Anyone can open a short link and is redirected to the long URL.

This is the finished system as it runs on your machine during development. The names in the boxes (`web`, `admin-api`, `redis`, ...) are the names the parts have in Aspire, and you will see them in the dashboard throughout the course.

```text
                                  Browser
          ┌──────────────────────────┬──────────────────────────┐
          │ uses the app             │ signs in                 │ opens a short link
          ▼                          ▼                          ▼
┌───────────────────┐      ┌───────────────────┐      ┌───────────────────┐
│ web               │      │ keycloak          │      │ redirect-api      │
│ Angular app       │      │ signs users in,   │      │ GET /{code}       │
│ (shortly-web)     │      │ issues tokens     │      │ answers 302       │
└─────────┬─────────┘      └─────────▲─────────┘      └────┬─────────┬────┘
          │ /api/links               │ fetches             │         │
          │ + access token           │ signing keys        │         │
          ▼                          │                     │         │
┌───────────────────┐                │                     │         │
│ admin-api         ├────────────────┘                     │         │
│ link CRUD, stats, │                                      │         │
│ click consumer    │                                      │         │
└────┬─────────┬────┘                                      │         │
     │         │           ┌───────────────────┐           │         │
     │         └──────────►│ redis             │◄──────────┘         │
     │                     │ link cache,       │                     │
     │                     │ click stream      │                     │
     │                     └───────────────────┘                     │
     ▼                                                               ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ sql (SQL Server)          database: shortlydb                           │
└────────────────────────────────────▲────────────────────────────────────┘
                                     │ applies EF Core migrations, then exits
                           ┌─────────┴─────────┐
                           │ migrations        │
                           │ worker service    │
                           └───────────────────┘
```

The parts:

| Name in Aspire | Project or image | Role |
|---|---|---|
| `web` | `shortly-web` (Angular) | The user interface. Sends the user to Keycloak to sign in, then calls the Admin API with the access token it got back. |
| `admin-api` | `Shortly.Admin.Api` (ASP.NET Core) | Create, list, update and delete links, and return click statistics. Accepts only requests with a valid token from Keycloak. Also runs a background consumer that stores clicks. |
| `redirect-api` | `Shortly.Redirect.Api` (ASP.NET Core) | One anonymous endpoint, `GET /{code}`. Looks the code up (Redis first, SQL Server if it isn't cached), answers with an HTTP 302 redirect and reports the click. |
| `migrations` | `Shortly.MigrationService` (.NET worker) | Starts first, brings the database schema up to date with EF Core migrations, and exits. The two APIs wait for it. |
| `sql` / `shortlydb` | SQL Server container | The database server and the database with the links and click events. |
| `redis` | Redis container | A cache of links for the Redirect API, and a stream that carries click events from the Redirect API to the Admin API. |
| `keycloak` | Keycloak container | The identity provider: it owns the user accounts and the login page, and issues signed tokens. |

There is one more project, `Shortly.Data`. It is a class library with the EF Core model that `migrations`, `admin-api` and `redirect-api` share. It doesn't run on its own, so it isn't in the diagram.

### The design decisions

| Decision | Reason |
|---|---|
| The redirect endpoint is its own application | Redirects are the hot path: there are far more clicks than link edits. A separate application can be scaled on its own. In module 11 you run several copies of it behind a reverse proxy. |
| Migrations are applied by a separate worker | Schema changes stay out of API startup. When several copies of an API start at once, none of them tries to migrate the database. |
| Redis sits in front of SQL Server in the redirect path | A redirect should cost one cache lookup, not one SQL query. |
| The redirect path never writes to SQL Server | A click is pushed to a Redis stream, which is fast. The Admin API reads the stream in the background and writes the clicks to SQL Server in batches. |
| The redirect answers 302, not 301 | Browsers cache a 301 (permanent) redirect and stop asking the server. Then the clicks couldn't be counted. |
| Keycloak handles sign-in | Shortly never sees or stores a password. The APIs only validate tokens. |
| Deployment uses Docker Compose | It runs on any machine with Docker, and it shows what a deployment is made of without a cloud account. |

### What Aspire is

Look at the diagram again and count what must be right before you can test a single redirect: three containers running with the right settings, a database created, migrations applied, three .NET applications started in the right order, each with a connection string to SQL Server and Redis that matches the ports and passwords of the containers, and a frontend dev server that knows the URL of the API. Then, when a redirect is slow, you have logs in five different terminal windows.

Without help, that turns into a README with twenty steps, a hand-written Docker Compose file, connection strings copied into several `appsettings.json` files, and a different setup on every developer's machine.

**Aspire** is a toolset for building, running and observing applications that consist of several parts. It solves the problem above with one idea: **you describe the whole system in code, in one place, and tools act on that description.**

The words you need:

- **AppHost.** A small .NET project (here `Shortly.AppHost`) with a file `AppHost.cs` that describes the system: which containers, which projects, how they depend on each other. It contains no business logic. When you run it, it starts everything it describes. The finished `AppHost.cs` contains lines like these (you write them in module 2, so read them only for the shape):

  ```csharp
  var redis = builder.AddRedis("redis");

  builder.AddDotnetProject("redirect-api", "../Shortly.Redirect.Api/Shortly.Redirect.Api.csproj")
      .WithReference(redis)
      .WaitFor(redis);
  ```

  This says: there is a Redis server called `redis`; there is a .NET project called `redirect-api`; it uses Redis, so give it Redis' connection string and don't start it until Redis is ready.

- **Resource.** One part of the system as the AppHost sees it: a container, a .NET project, a database inside a server, an npm script. Every box in the diagram is a resource.

- **Hosting integration.** A NuGet package that you add to the **AppHost** and that teaches it a new kind of resource. `Aspire.Hosting.Redis` adds the `AddRedis` method and knows which container image to run, which port Redis listens on, how to check that it is healthy and what its connection string looks like.

- **Client integration.** A NuGet package that you add to a **service** that uses a resource. `Aspire.StackExchange.Redis` registers a ready-to-use Redis client in dependency injection, configured from the connection string that the AppHost handed over, with health checks and telemetry included. Hosting integrations and client integrations come in pairs but are separate packages for separate projects:

  | Resource | Hosting integration (in the AppHost) | Client integration (in the services) |
  |---|---|---|
  | SQL Server | `Aspire.Hosting.SqlServer` | `Aspire.Microsoft.EntityFrameworkCore.SqlServer` |
  | Redis | `Aspire.Hosting.Redis` | `Aspire.StackExchange.Redis` |
  | Keycloak | `Aspire.Hosting.Keycloak` | `Aspire.Keycloak.Authentication` |

- **ServiceDefaults.** A small class library (here `Shortly.ServiceDefaults`) that every .NET service references. It switches on the things every service in a distributed system needs: telemetry, health checks, service discovery and resilient HTTP calls. Module 1 goes through it line by line.

- **Dashboard.** A web application that the AppHost starts next to your system. It lists every resource with its state and URLs, and shows the console output, logs, traces and metrics of all of them in one place. You will have it open in every module.

- **The `aspire` CLI.** The command-line tool that drives all of this: `aspire run` starts the AppHost, `aspire add` adds a hosting integration, `aspire publish` generates deployment files.

```text
 Shortly.AppHost/AppHost.cs                 aspire run
┌───────────────────────────┐
│ sql  +  shortlydb         │    1. starts the containers (through Docker) and the
│ redis                     │       projects, in dependency order
│ keycloak                  │    2. hands each one the connection strings and URLs
│ migrations                │──►    it needs, as environment variables
│ admin-api                 │    3. collects console output, logs, traces and metrics
│ redirect-api              │       from all of them and shows them in the dashboard
│ web                       │
└───────────────────────────┘
```

Three things Aspire is **not**:

- **Not a framework your services are written in.** `Shortly.Admin.Api` is an ordinary ASP.NET Core application. It can run without Aspire, as you will see in module 1.
- **Not something that runs in production.** The AppHost is a development-time tool. For deployment, Aspire uses the same description to generate files for a target, in this course a Docker Compose file (module 11). No AppHost runs in the deployed system.
- **Not tied to .NET services.** The AppHost starts the Angular dev server and three containers that have nothing to do with .NET.

> **Note:** Aspire used to be called ".NET Aspire", and its API has changed between versions. This course uses Aspire 17. Older articles and samples show APIs that are deprecated now. The documentation for the current version is at <https://aspire.dev>, and you can search it from the terminal with `aspire docs search <text>`.

Modules 1 and 2 cover the AppHost, ServiceDefaults and the dashboard in detail. Module 4 covers client integrations.

### Docker in 10 minutes

Shortly needs SQL Server, Redis and Keycloak. You could install all three on your machine, but then you would have three installers, three Windows services, version conflicts with other projects, and a setup nobody else can reproduce. Containers remove that problem.

- **Image.** A read-only package that holds everything a program needs to run: the program itself, its libraries, and a minimal operating system file tree. An image has a name and a **tag**, which usually is a version. `redis:8.10` is the image `redis` with the tag `8.10`.

- **Container.** A running instance of an image: one or more processes that are isolated from the rest of the machine. A container has its own file system (a copy-on-write layer on top of the image), its own network address and its own process list. You can start several containers from the same image. When you remove a container, everything it wrote to its own file system is gone.

- **Registry.** A server that stores images. `docker pull` downloads an image from a registry, and Docker does that automatically the first time an image is needed. The full name of an image starts with the registry it comes from. Shortly uses three registries:

  | Image | Registry |
  |---|---|
  | `docker.io/library/redis:8.10` | Docker Hub, the default registry |
  | `mcr.microsoft.com/mssql/server:2022-latest` | Microsoft Artifact Registry |
  | `quay.io/keycloak/keycloak:26.8` | Quay, run by Red Hat |

- **Volume.** Storage that Docker manages **outside** the container and attaches to a folder inside it. A database container without a volume loses its data when the container is removed. With a volume on the database's data folder, you can remove and recreate the container and the data is still there.

- **Port mapping.** A container has its own network. To reach a server in a container from your machine, a port on the host is mapped to a port in the container. With the mapping `8080:8080`, `http://localhost:8080` on your machine reaches port 8080 in the container. The two numbers don't need to be equal.

```text
 Registry (docker.io, mcr.microsoft.com, quay.io)
     │  pull: download the image once
     ▼
 Image   redis:8.10             a read-only template: files + a start command
     │  run: create and start a container from the image
     ▼
 Container                      isolated running processes
     ├─ port mapping            localhost:<host port>  ──►  <container port>
     └─ volume                  data that outlives the container
```

A container is not a virtual machine. A virtual machine runs a whole operating system with its own kernel. Containers share the kernel of the host and isolate only the processes, so a container starts in about a second and costs little more than the program it runs.

That shared kernel is a Linux kernel, since the three images above are Linux images. On Windows, **Docker Desktop** provides it: it runs a small Linux environment through WSL 2 (Windows Subsystem for Linux), runs the **Docker Engine** (the service that manages images and containers) inside it, and installs the `docker` command on Windows. You type `docker` commands in PowerShell, and the containers run in that Linux environment. You don't have to work with Linux yourself.

Where Aspire comes in: when the AppHost says `builder.AddRedis("redis")`, Aspire asks Docker to pull the Redis image and to run a container with a port mapping, and with a volume if you ask for one. You don't type `docker run` for Shortly. In module 2 you use `docker` commands to look at the containers Aspire started, so you can see that nothing magic happens. In module 11 you write Dockerfiles, which are the recipes for building your own images, and you run the whole system from a Docker Compose file.

### OAuth 2.0, OpenID Connect and Keycloak come later

The first seven modules build Shortly without any sign-in, so you can concentrate on Aspire and containers. In module 8 you learn OAuth 2.0 and OpenID Connect, the standards that describe how an application gets a token proving who a user is and what the application may do for that user, and you set up Keycloak, an open-source identity provider that implements those standards. Modules 9 and 10 then secure the Admin API and add sign-in to the Angular app. Keycloak is part of the system from module 2, where it runs as a container, but nothing uses it until module 8.

## 0.1 Before you install

You need:

- **Windows 11** with administrator rights, because several installers need them.
- **Memory:** 16 GB is comfortable. SQL Server, Keycloak, Redis, three .NET applications, the Angular dev server and your editor run at the same time.
- **Disk:** about 10 GB free for the tools and the container images.
- **`winget`**, the Windows package manager, for the install commands below. It is part of Windows 11. Every tool can also be installed from its website; the links are given.

Each section below starts with a check. If the check already passes, skip the install.

> **Tip:** After you install a tool, open a **new** terminal before you check it. A terminal that was already open doesn't see the changed `PATH`.

## 0.2 Git

Module 1 creates a git repository and every module ends with a commit.

Check:

```powershell
git --version
```

If the command isn't found, install Git for Windows and open a new terminal:

```powershell
winget install Git.Git
```

(Or download it from <https://git-scm.com/download/win>.)

Git needs a name and an email address for commits. Check that they are set:

```powershell
git config --global user.name
git config --global user.email
```

If either prints nothing, set it (use your own values):

```powershell
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

> **✅ Checkpoint:** `git --version` prints `git version 2.` followed by more digits, and both `git config` commands print a value.

## 0.3 .NET 11 SDK

Check:

```powershell
dotnet --list-sdks
```

You need a line that starts with `11.0.`. Older SDKs can stay installed next to it. If there is no such line, install the SDK and open a new terminal:

```powershell
winget install Microsoft.DotNet.SDK.11
```

(Or download it from <https://dotnet.microsoft.com/download/dotnet/11.0>.)

### Trust the development certificate

The Aspire dashboard and the two APIs use HTTPS on `localhost`. For that, .NET creates a self-signed **development certificate**. Your browser accepts it only if Windows trusts it. Create and trust it:

```powershell
dotnet dev-certs https --trust
```

If Windows shows a dialog asking whether to install the certificate, choose **Yes**. Then check:

```powershell
dotnet dev-certs https --check --trust
```

> **✅ Checkpoint:** `dotnet --list-sdks` shows a line starting with `11.0.`, and the certificate check prints a line starting with `A trusted certificate was found:`.

## 0.4 Aspire CLI 17

The Aspire CLI is the `aspire` command. It is not part of the .NET SDK.

Check:

```powershell
aspire --version
```

You need `17.0.1` or a later 17.x (the output looks like `17.0.1+81f56a6b…`). If the command isn't found or shows an older version, install the CLI with the official script:

```powershell
irm https://aspire.dev/install.ps1 | iex
```

`irm` (`Invoke-RestMethod`) downloads the script and `iex` (`Invoke-Expression`) runs it. The script puts `aspire.exe` in `%USERPROFILE%\.aspire\bin` and adds that folder to your `PATH`. Open a new terminal and run `aspire --version` again.

> **Note:** The script installs the newest released version. If that is a later major version than 17 by the time you read this, install 17.0.1 explicitly:
>
> ```powershell
> & ([scriptblock]::Create((irm https://aspire.dev/install.ps1))) -Version 17.0.1
> ```

> **✅ Checkpoint:** `aspire --version` prints a version that starts with `17.`.

## 0.5 Aspire project templates

In module 1 you create the solution with `dotnet new`. The `dotnet new` command has its own copy of the Aspire templates, separate from the Aspire CLI, and it must be the same version. Install it (this also replaces an older version of the template package):

```powershell
dotnet new install Aspire.ProjectTemplates@17.0.1
```

Check:

```powershell
dotnet new details Aspire.ProjectTemplates
```

> **✅ Checkpoint:** The output contains `Package version: 17.0.1` and a template table that includes the row `Aspire Empty App` with the short name `aspire`.

## 0.6 Docker Desktop

Docker Desktop gives you the Docker Engine, the WSL 2 environment it runs in, and the `docker` command (see [Docker in 10 minutes](#docker-in-10-minutes) above).

Check:

```powershell
docker version --format '{{.Server.Os}}/{{.Server.Arch}} {{.Server.Version}}'
```

If this prints something like `linux/amd64 29.10.1`, Docker is installed and running, and you can go to the hello-world test below.

If the `docker` command isn't found, install Docker Desktop:

```powershell
winget install Docker.DockerDesktop
```

(Or download it from <https://www.docker.com/products/docker-desktop/>.)

Then:

1. Keep the default option **Use WSL 2 instead of Hyper-V** if the installer asks.
2. Restart Windows if the installer asks you to.
3. Start **Docker Desktop** from the Start menu and accept the service agreement. You don't need to sign in to a Docker account for this course.
4. Wait until the Docker Desktop window shows **Engine running** in its lower left corner.

If the command is found but prints an error that it can't connect to the Docker Engine, Docker Desktop is installed but not started: do steps 3 and 4.

> **Note:** Docker Desktop is free for personal use, education and small companies. Larger companies need a paid subscription. If you take this course at work, check which rule applies to you.

Run the check again. The first part of the output must be `linux`: Shortly's images are Linux images. If it says `windows`, right-click the Docker icon in the notification area of the taskbar and choose **Switch to Linux containers...**.

### Run your first container

```powershell
docker run --rm hello-world
```

The output starts like this:

```text
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
...
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.
```

Every concept from the Docker primer is in these few lines:

1. `docker run hello-world` asks for a container from the **image** `hello-world`. You gave no tag, so Docker uses the tag `latest`.
2. The image wasn't on your machine (`Unable to find image ... locally`), so Docker **pulled** it from the default **registry**, Docker Hub (`library/hello-world`).
3. Docker created a **container** from the image and started it. The program in it printed the message and exited, and the container stopped with it.
4. `--rm` told Docker to remove the stopped container. The image stays on your machine, so a second `docker run --rm hello-world` starts at once, without the pull. Try it.

> **✅ Checkpoint:** The version check prints a line that starts with `linux/`, and `docker run --rm hello-world` prints `Hello from Docker!`.

> **Tip:** Docker Desktop must be running whenever you run Shortly, from module 2 onwards. If `aspire run` reports that containers can't be started, look at the Docker icon in the taskbar first.

## 0.7 Node.js and the Angular CLI

The frontend is an Angular app. The Angular tools run on Node.js. You don't need to know either of them; you need them installed.

Check Node.js:

```powershell
node --version
```

Angular CLI 22.2.3 accepts Node.js `22.22.3` or later in the 22 line, `24.15.0` or later in the 24 line, and `26.0.0` or later. The course was verified with `v24.22.1`. If the command isn't found or your version is outside those ranges, install Node.js 24 and open a new terminal:

```powershell
winget install OpenJS.NodeJS.24
```

(Or download it from <https://nodejs.org>.)

Node.js comes with `npm`, its package manager. Use it to install the Angular CLI, the `ng` command, in the version the course uses:

```powershell
npm install -g @angular/cli@22.2.3
```

`-g` installs it globally, for your user, not into a project. Check it:

```powershell
ng version
```

If `ng` asks whether to enable autocompletion or to share usage data, answer `N`. Both are optional.

> **✅ Checkpoint:** `node --version` prints a supported version, and the output of `ng version` contains the line `Angular CLI       : 22.2.3`.

## 0.8 An editor

Use the editor you know. The course works with both of these.

### Option A: Visual Studio Code

Install it with `winget install Microsoft.VisualStudioCode` or from <https://code.visualstudio.com>. Then install two extensions:

| Extension | ID | What you use it for |
|---|---|---|
| **C# Dev Kit** (Microsoft) | `ms-dotnettools.csdevkit` | C# editing, IntelliSense, the Solution Explorer view and debugging |
| **REST Client** (Huachao Mao) | `humao.rest-client` | Sending HTTP requests from `.http` files. The course uses `.http` files to call the APIs. |

Install them from the Extensions view (`Ctrl+Shift+X`), or from the terminal:

```powershell
code --install-extension ms-dotnettools.csdevkit
code --install-extension humao.rest-client
```

There is also an **Aspire** extension for VS Code. It is optional and the course doesn't use it: everything is done with the `aspire` command in a terminal, so that the steps are the same in every editor.

### Option B: Visual Studio

Use a version of Visual Studio that supports .NET 11 (update to the latest release), with the **ASP.NET and web development** workload. Visual Studio has built-in support for `.http` files, so you need no extension for them.

Even if you use Visual Studio, run the system the way the course does, with `aspire run` in a terminal, not with F5. Then the text matches what you see.

> **✅ Checkpoint:** Your editor opens, and (for VS Code) `code --list-extensions` lists `ms-dotnettools.csdevkit` and `humao.rest-client`.

## 0.9 Check everything with `aspire doctor`

The Aspire CLI can check its own prerequisites:

```powershell
aspire doctor
```

The output is grouped under headings. On a machine that is ready it looks like this:

```text
Aspire Environment Check
========================

Aspire
  ✅ Aspire CLI version 17.0.1 (channel: stable)
  ✅ Developer Control Plane (DCP) connection health checks succeeded

Container Runtime
  ✅ Docker v29.10.1: running ← active

Environment
  ✅ Operating system: Windows 10.0.26200.0
  🚨 Multiple HTTPS development certificates found (2 certificates)
       Run 'aspire certs clean' to remove all certificates, then run 'aspire certs trust' to create and trust a new one.

Development Tools
  🚨 VS Code is installed, but the Aspire extension is not installed
       Install the Aspire extension from the VS Code Marketplace for an integrated Aspire experience.

Summary: 4 passed, 2 warnings, 0 failed
```

Below the summary, the command also prints a table, **Aspire CLI Installations**, with every copy of the CLI it found.

Lines with a green check mark passed. Lines with a red siren icon are **warnings**, not failures: the summary counts them separately, and you may have none, one or both of the two in the sample. What matters is **`0 failed`** in the summary line, and the line `Docker ...: running` under **Container Runtime**. That line is Aspire confirming that it can reach the Docker Engine.

> **Note:** The "Developer Control Plane" (DCP) is the part of Aspire that starts and stops processes and containers on behalf of the AppHost. You never use it directly, but its name shows up in log messages.

Warnings are fine. The two in the sample are the common ones:

- `VS Code is installed, but the Aspire extension is not installed`: the optional extension from 0.8.
- `Multiple HTTPS development certificates found`: several .NET versions have each created a certificate. It works as long as one of them is trusted, which you checked in 0.3. The message names the commands that tidy it up (`aspire certs clean`, then `aspire certs trust`).

Finally, run all the version checks once more in a **new** terminal and compare with the table:

```powershell
dotnet --list-sdks
aspire --version
docker version --format '{{.Server.Os}} {{.Server.Version}}'
node --version
ng version
git --version
```

| Command | You need |
|---|---|
| `dotnet --list-sdks` | A line starting with `11.0.` |
| `aspire --version` | `17.0.1` or a later 17.x |
| `docker version ...` | `linux` followed by a version number |
| `node --version` | `v22.22.3`+, `v24.15.0`+ or `v26`+ |
| `ng version` | `Angular CLI       : 22.2.3` |
| `git --version` | Any 2.x version |

> **✅ Checkpoint:** `aspire doctor` ends with a summary that says `0 failed`, and every row in the table matches.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| A command isn't found right after you installed the tool | The terminal was open before the install and has the old `PATH`. | Open a new terminal. If that doesn't help, sign out of Windows and in again. |
| `aspire --version` shows `9.x` or `13.x` after you installed 17 | An older copy of the CLI comes first on your `PATH`, usually an old .NET global tool. | Run `dotnet tool list -g`. If `aspire.cli` is listed, run `dotnet tool uninstall -g aspire.cli` and open a new terminal. `aspire doctor` lists every installed copy under **Aspire CLI Installations**. |
| `dotnet new details Aspire.ProjectTemplates` shows another version than 17.0.1 | An older template package is installed. | Run `dotnet new install Aspire.ProjectTemplates@17.0.1` again. It replaces the installed version. |
| `dotnet new install` prints a warning that a "plugin credential provider could not acquire credentials" | A NuGet credential provider for a private feed (for example Azure Artifacts) is installed on the machine. | Ignore it. All packages in this course come from nuget.org. |
| `docker version` prints `error during connect` or "cannot find the file specified" for the server | Docker Desktop isn't running. | Start Docker Desktop and wait for **Engine running**. |
| Docker Desktop stops at start with a message about WSL | WSL 2 isn't installed or is out of date. | In a terminal run `wsl --update`, restart Windows, and start Docker Desktop again. If WSL isn't installed at all, run `wsl --install` first. |
| `docker version` prints `windows/...` | Docker Desktop is in Windows container mode. | Right-click the Docker icon in the notification area → **Switch to Linux containers...**. |
| `aspire doctor` reports a failure under **Container Runtime** | The Docker Engine isn't reachable. | The same as the Docker rows above: start Docker Desktop, then run `aspire doctor` again. |
| `ng` or `npm` fails with `cannot be loaded because running scripts is disabled on this system` | PowerShell's execution policy blocks the `.ps1` wrappers that npm installs. | Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, then try again. |
| `npm install -g @angular/cli@22.2.3` prints an `EBADENGINE` warning, or `ng version` reports an unsupported Node.js version | Node.js is too old for Angular 22. | Install Node.js 24 as in 0.7 and open a new terminal. |
| The browser later warns that a `https://localhost` page isn't secure | The development certificate isn't trusted. | Run `dotnet dev-certs https --trust` and restart the browser. |

## Recap

You now know what you are going to build: an Angular app, two APIs, a migration worker, SQL Server, Redis and Keycloak, described and started by an Aspire AppHost. You know what Aspire adds (a description of the system in code, one command to run it, a dashboard to observe it) and what it doesn't (it is not a framework for your services and it doesn't run in production). You know the five Docker words the course relies on: image, container, registry, volume and port mapping. Your machine has the .NET 11 SDK with a trusted development certificate, the Aspire CLI and templates, Docker Desktop, Node.js, the Angular CLI, git and an editor, and `aspire doctor` confirms it.

## Check your understanding

1. What is the difference between the AppHost and ServiceDefaults?

   <details><summary>Answer</summary>

   The AppHost is a project that **describes and starts the whole system**: which containers and projects exist and how they depend on each other. There is one, and no service references it. ServiceDefaults is a **class library that each .NET service references**, to switch on telemetry, health checks, service discovery and resilient HTTP calls in that service.

   </details>

2. `Aspire.Hosting.Redis` and `Aspire.StackExchange.Redis` are both "Redis integrations". Which project gets which package, and what does each one do?

   <details><summary>Answer</summary>

   `Aspire.Hosting.Redis` is a **hosting integration** and goes into the AppHost. It adds `AddRedis` and knows how to run Redis as a container. `Aspire.StackExchange.Redis` is a **client integration** and goes into the services that use Redis. It registers a configured Redis client in dependency injection, using the connection string the AppHost hands over.

   </details>

3. What is the difference between an image and a container?

   <details><summary>Answer</summary>

   An image is a read-only package with a program and everything it needs. A container is a running, isolated instance created from an image. One image can be the source of many containers. Removing a container doesn't remove the image.

   </details>

4. You remove a SQL Server container and create a new one from the same image. In which case is your database still there?

   <details><summary>Answer</summary>

   Only if the database files are on a **volume**. A volume is stored outside the container and can be attached to the new one. Without a volume the files were in the container's own file system, which was deleted with the container.

   </details>

5. Why is the redirect endpoint a separate application and not one more controller in the Admin API?

   <details><summary>Answer</summary>

   Redirects are by far the most frequent requests, they are anonymous, and they must be fast. As a separate application, the Redirect API can be scaled to several copies without scaling the Admin API, and it carries none of the Admin API's authentication.

   </details>

## Commit

This module has no code, so there is nothing to commit. You create the git repository in module 1.

---

Next: [Module 1: Scaffold the solution](01-scaffold-the-solution.md)
