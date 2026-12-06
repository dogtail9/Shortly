# Module 11: Deploy with Docker Compose

> **Time:** about 150 minutes · **You need:** Module 10 finished

Until now Shortly has only run under `aspire run`: the AppHost starts your projects as processes on your machine and a few containers next to them. In this module you run Shortly the way it would run on a server: every part in a container, started by Docker Compose, behind one reverse proxy with HTTPS, with Keycloak in production mode and the Redirect API running as three replicas.

## What you'll learn

- How a Dockerfile turns source code into an image, what layers and the build cache are, and why a multi-stage build gives a small image
- What Docker Compose is and how to read every part of a Compose file: services, environment, `ports` and `expose`, `depends_on`, health checks, volumes, networks
- How one AppHost serves two purposes: **run mode** for development and **publish mode** for deployment, and what `aspire publish` and `aspire deploy` do
- How parameters and generated secrets reach a deployment, and which files must never be committed
- What a reverse proxy and TLS termination are, and how Keycloak must be configured behind a proxy so that the token issuer stays correct
- How to scale a stateless service with `docker compose up --scale` and how the proxy finds the replicas

## Where you are

Module 10 is finished and committed: `aspire run` starts the Angular app on `http://localhost:4200`, you sign in through Keycloak on `https://localhost:8080`, and you can create and follow short links.

**Stop the AppHost** if it is still running (Ctrl+C in the `aspire run` terminal). `aspire publish` and `aspire deploy` build the AppHost project, and that fails while its `.exe` is in use. The SQL Server, Redis and Keycloak containers from development may keep running. They are not part of the deployment and don't disturb it.

In the `Shortly` folder:

```powershell
git status --short
git log --oneline -1
```

`git status --short` prints nothing (everything is committed), and the last commit is the one from module 10.

## Concepts

### What you build

```text
                            ┌─ proxy (nginx, HTTPS) ───────────────────────────────────────────┐
 browser ── https://localhost:8000 ──►  /api/*  ──► admin-api ──► sql, redis, keycloak (keys)
                                     │  /*      ──► web (nginx: the built Angular app, /config.json)
         ── https://localhost:8001 ──►  /{code} ──► redirect-api ×3 ──► redis, sql
         ── https://localhost:8002 ──►  Keycloak (production mode) ──► keycloak-db (PostgreSQL)
                            └──────────────────────────────────────────────────────────────────┘
 migrations: runs once before the APIs start · Aspire dashboard: http://localhost:18888
```

Ten containers on one private network. Only the proxy and the dashboard are reachable from your machine. No AppHost runs in this picture: as [module 0](00-introduction.md) said, the AppHost is a development-time tool. For a deployment it only *generates* the description of the system and builds the images.

### From source code to an image: the Dockerfile

In [module 2](02-model-the-apphost.md) you ran images that other people built (`redis`, `mssql/server`, `keycloak`). Now you need images of your own code.

A **Dockerfile** is a text file with the recipe for an image. Each line is an **instruction**. `docker build` runs the instructions from top to bottom, and the result is an image. The instructions you use in this module:

| Instruction | What it does |
|---|---|
| `FROM image` | Starts from an existing image, the **base image**. Everything that follows is added on top of it. |
| `FROM image AS name` | The same, and gives this **stage** a name (see multi-stage builds below). |
| `WORKDIR /path` | Sets the current folder inside the image for the instructions that follow, and creates it if needed. |
| `COPY source dest` | Copies files from the **build context** (the folder you give to `docker build`) into the image. |
| `COPY --from=name source dest` | Copies files out of another stage instead of the build context. |
| `RUN command` | Runs a command inside the image while building, and keeps the files it changed. |
| `EXPOSE port` | Documents which port the program in the image listens on. It does **not** publish the port. |

Two more instructions, `ENTRYPOINT` and `CMD`, say which program a container starts. You don't write them in this module, because both of your images inherit them from the nginx base image.

**Layers.** Every instruction that changes files (`FROM`, `COPY`, `RUN`) produces a **layer**: a set of file changes on top of the previous layer. An image is a stack of layers. Layers are shared: two images built on `nginx:1.30-alpine` store the nginx layers only once.

**Build cache.** Docker remembers the layer each instruction produced. When you build again, an instruction is skipped if nothing it depends on has changed: the instruction text, the layers before it, and for `COPY` the content of the copied files. The first instruction that changed is run again, **and so is everything after it**. That is why the order of the instructions matters: put what changes rarely (installing dependencies) before what changes often (your source code).

**Multi-stage builds.** Building the Angular app needs Node.js, the Angular CLI and several hundred megabytes of npm packages. Running it needs none of that: the result of the build is a handful of static files, and any web server can serve them. A multi-stage Dockerfile has more than one `FROM`. Each `FROM` starts a new stage with its own file system, and only the **last** stage becomes the image. Earlier stages are workshops: you take what you need out of them with `COPY --from=` and the rest is thrown away.

```text
 stage "build"  (FROM node:24-alpine)            final stage  (FROM nginx:1.30-alpine)
 ┌──────────────────────────────────┐            ┌──────────────────────────────────┐
 │ Node.js, npm                     │            │ nginx                            │
 │ node_modules (Angular CLI, ...)  │            │ nginx/default.conf.template      │
 │ your TypeScript source           │  COPY      │ /usr/share/nginx/html            │
 │ dist/shortly-web/browser  ───────┼──--from──► │   index.html, main-….js, ...     │
 └──────────────────────────────────┘            └──────────────────────────────────┘
        thrown away after the build                   this is the image (about 69 MB)
```

A smaller image downloads faster, starts faster, and contains less software that could have security holes.

**`.dockerignore`.** `docker build` first sends the build context to the builder. A `.dockerignore` file in that folder lists what to leave out, in the same style as `.gitignore`. Without it, your local `node_modules` folder (hundreds of megabytes, with Windows binaries that are useless in a Linux image) would be sent and copied into the build.

**The .NET projects need no Dockerfile.** The .NET SDK can build a container image from a project by itself: it publishes the project and puts the output on top of a Microsoft base image with the ASP.NET Core runtime. Aspire uses that for `migrations`, `admin-api` and `redirect-api`. You only write Dockerfiles for the two things that are not .NET projects: the Angular app and the reverse proxy.

### Docker Compose

With `docker run` you start one container, and every setting is a command-line option. Shortly needs ten containers with the right environment variables, volumes, start order and a shared network. **Docker Compose** solves that: you describe all containers in one YAML file, the **Compose file**, and `docker compose up` creates everything in it. It is part of Docker Desktop.

The words Compose uses:

- **Service.** One entry in the Compose file: an image plus its settings. A service runs as one container, or as several identical ones (**replicas**) when you scale it.
- **Project.** One running instance of a Compose file. The project name is the prefix of everything Compose creates: the container `myproject-redis-1` is replica 1 of the service `redis` in the project `myproject`.
- **Network.** Compose puts the services of a project on a private network. On that network Docker runs a small DNS server, and **every service is reachable under its service name**: `http://admin-api:8080`, `redis:6379`. This is the Compose version of the service discovery you used in [module 2](02-model-the-apphost.md).

You will read a complete Compose file in section 11.9. You don't write it: Aspire generates it from the AppHost.

### One AppHost, two modes

The AppHost program can be executed in two ways, and it can ask which one it is in through `builder.ExecutionContext`:

| | Run mode | Publish mode |
|---|---|---|
| Started by | `aspire run` | `aspire publish`, `aspire deploy` |
| `builder.ExecutionContext` | `IsRunMode` is `true` | `IsPublishMode` is `true` |
| What happens | The AppHost starts the resources on your machine and keeps running | The AppHost only builds the resource model, hands it to a **deployment target**, and exits |
| .NET projects | Processes started from source | Container images |

A **deployment target** (Aspire calls it a compute environment) is a resource in the AppHost that knows how to turn the model into something that can run elsewhere. You add one with `AddDockerComposeEnvironment`. In run mode it does nothing.

Most of the AppHost is the same in both modes: the same resources, the same `WithReference` and `WaitFor` calls. That is the point: the description you have tested every day in development is the description that gets deployed. Where production must differ (a web server instead of the Angular dev server, a reverse proxy, a real database for Keycloak), the AppHost says so with `if (builder.ExecutionContext.IsRunMode) … else …`.

The two commands:

- **`aspire publish`** writes the deployment files (for this target: `docker-compose.yaml` and an empty `.env`) and stops there. Nothing is built or started. Use it to see what a deployment would look like.
- **`aspire deploy`** does everything: it decides the parameter values, builds the images, writes the files with the values filled in, and runs `docker compose up`.

### What production needs that development didn't

**A reverse proxy.** A reverse proxy is a web server that receives every request from outside and forwards it to the right service inside. Shortly's proxy is nginx. It gives you:

- **One way in.** Only the proxy has ports on the host. SQL Server, Redis, the APIs and Keycloak are not reachable from outside the Compose network.
- **TLS termination.** The proxy holds the certificate and speaks HTTPS with the browser. Behind it, on the private network, the services speak plain HTTP. Certificates are handled in one place.
- **Load balancing.** When a service has several replicas, the proxy spreads the requests over them.

**One public URL per concern.** The app, the short links and the sign-in each get their own address:

| Public URL | Goes to | On a real server |
|---|---|---|
| `https://localhost:8000` | The Angular app, and `/api/` to the Admin API | `https://shortly.example.com` |
| `https://localhost:8001` | The Redirect API | `https://s.example.com` |
| `https://localhost:8002` | Keycloak | `https://auth.example.com` |

A short link must be short, so the Redirect API gets the root of its own address. Keycloak gets its own address because that is how an identity provider is normally run: it serves more than one application. On your machine the three addresses differ by port. On a server they would be three host names on port 443.

**Keycloak in production mode.** In development Aspire starts Keycloak with `start-dev`: relaxed settings and a small file-based database inside the container. In publish mode the Keycloak integration uses `start`, the production mode. Production mode refuses the development database, so Keycloak gets its own PostgreSQL. It also has to be told which address it is known under, and that needs some explanation.

**The issuer behind a proxy.** In [module 8](08-oauth-oidc-and-keycloak.md) you learned that every token carries an `iss` (issuer) claim, and that the API accepts a token only if `iss` is exactly the issuer in the discovery document it downloaded. In development that was simple, because the browser and the Admin API both reached Keycloak at `https://localhost:8080`. In the deployment there are two ways to reach Keycloak:

```text
 frontchannel (the browser)                         backchannel (server to server)

 browser ── https://localhost:8002 ──► proxy        admin-api ── http://keycloak:8080 ──► keycloak
                                         │
                                         └── http://keycloak:8080 ──► keycloak

 token:              iss      = https://localhost:8002/realms/shortly
 discovery document  issuer   = https://localhost:8002/realms/shortly    must be equal to iss
 read by admin-api:  jwks_uri = http://keycloak:8080/realms/shortly/...  where admin-api gets the keys
```

The Admin API cannot use `https://localhost:8002`: inside a container, `localhost` is the container itself. It reaches Keycloak by its service name, over the private network. Three settings make this work:

- `KC_HOSTNAME` is the public URL. Keycloak uses it for everything a browser sees and for the issuer in tokens, no matter which address a request came in on.
- `KC_HOSTNAME_BACKCHANNEL_DYNAMIC=true` lets Keycloak answer backchannel requests with URLs based on the address the caller used. The Admin API asks at `http://keycloak:8080`, so the discovery document it gets points to `http://keycloak:8080/…` for the signing keys. The issuer in that same document stays the public URL.
- `KC_PROXY_HEADERS=xforwarded` tells Keycloak to trust the `X-Forwarded-*` headers the proxy adds, so it knows that the browser's original request was HTTPS even though the proxy handed it over as HTTP.

You will see both versions of the discovery document with your own eyes in section 11.11.

## 11.1 Check the prerequisites

The deployment uses four fixed ports on your machine, and section 11.4 uses one more for a test. Check that they are free:

```powershell
Get-NetTCPConnection -LocalPort 8000,8001,8002,8090,18888 -State Listen -ErrorAction SilentlyContinue
```

No output means that nothing listens on them.

The proxy will use the ASP.NET Core development certificate that you trusted in [module 0](00-introduction.md). Check that it is still trusted, and that Docker Compose is there:

```powershell
dotnet dev-certs https --check --trust
```

```powershell
docker compose version
```

> **✅ Checkpoint:** The port check prints nothing. The certificate check prints a line that starts with `A trusted certificate was found:`. `docker compose version` prints a line that starts with `Docker Compose version`.

> **Note:** The deployment starts ten more containers, including a second SQL Server and a second Keycloak. Close programs you don't need if your machine is short on memory.

## 11.2 Add the hosting integrations

Two [hosting integrations](02-model-the-apphost.md) are missing in the AppHost: the one for Docker Compose as a deployment target, and the one for PostgreSQL, which will hold Keycloak's data. In the `Shortly` folder:

```powershell
aspire add docker --version 17.0.1 --non-interactive
```

```powershell
aspire add Aspire.Hosting.PostgreSQL --version 17.0.1 --non-interactive
```

`--version` pins the package version, and `--non-interactive` skips the prompts. The second command uses the full package name, because the short name `postgres` matches more than one package.

> **✅ Checkpoint:** The commands end with `The package Aspire.Hosting.Docker::17.0.1 was added successfully.` and `The package Aspire.Hosting.PostgreSQL::17.0.1 was added successfully.` `Shortly.AppHost/Shortly.AppHost.csproj` now has these two lines among its package references:
>
> ```xml
> <PackageReference Include="Aspire.Hosting.Docker" Version="17.0.1" />
> <PackageReference Include="Aspire.Hosting.PostgreSQL" Version="17.0.1" />
> ```

## 11.3 A Dockerfile for the Angular app

`ng serve`, which you have used since module 10, is a development server. For the deployment you build the app once with `ng build` and let nginx serve the resulting files. You create three files in the `shortly-web` folder.

Create `shortly-web/Dockerfile` (the file name has no extension):

```dockerfile
# Build the Angular app.
FROM node:24-alpine AS build
WORKDIR /src
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npx ng build

# Serve the static files with nginx.
FROM nginx:1.30-alpine
COPY nginx/default.conf.template /etc/nginx/templates/default.conf.template
COPY --from=build /src/dist/shortly-web/browser /usr/share/nginx/html
EXPOSE 8080
```

Create `shortly-web/.dockerignore`:

```text
node_modules
dist
.angular
.vscode
```

Create `shortly-web/nginx/default.conf.template` (the `nginx` folder is new):

```nginx
# Serves the Angular app. ${...} values come from the container's environment (module 11).
server {
    listen 8080;
    root /usr/share/nginx/html;

    # Runtime settings for this deployment, instead of the development values in public/config.json.
    location = /config.json {
        default_type application/json;
        add_header Cache-Control "no-store";
        return 200 '{"authority":"${KEYCLOAK_AUTHORITY}","clientId":"shortly-web","shortUrlBase":"${SHORT_URL_BASE}"}';
    }

    # index.html is checked on every visit, so a new deployment is picked up right away.
    # The other files have a hash in their name and don't change.
    location = /index.html {
        add_header Cache-Control "no-cache";
    }

    # Deep links such as /links/new get the app, which routes in the browser.
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

### The Dockerfile, line by line

**Stage 1, `build`:**

| Line | Why |
|---|---|
| `FROM node:24-alpine AS build` | Starts from an image with Node.js 24 on Alpine Linux (a very small Linux distribution) and names the stage `build`. |
| `WORKDIR /src` | All following paths are relative to `/src` inside the image. |
| `COPY package.json package-lock.json ./` | Copies **only** the two files that list the dependencies. |
| `RUN npm ci` | Installs exactly the versions in `package-lock.json`. This is the slow step. |
| `COPY . .` | Copies the rest of `shortly-web` (minus what `.dockerignore` excludes). |
| `RUN npx ng build` | Builds the app. The output goes to `/src/dist/shortly-web/browser`. |

The two `COPY` instructions are split on purpose, because of the build cache. When you change a TypeScript file, `COPY . .` sees different content and runs again, and so does `ng build` after it. But `COPY package.json package-lock.json ./` still sees the same two files, so that layer and the `npm ci` layer after it come from the cache. `npm ci` only runs again when the dependencies change. With a single `COPY . .` at the top, every source change would reinstall all packages.

**Stage 2, the image:**

| Line | Why |
|---|---|
| `FROM nginx:1.30-alpine` | Starts again, from an image that contains only nginx. Nothing of the `build` stage is in it. |
| `COPY nginx/default.conf.template /etc/nginx/templates/default.conf.template` | Your nginx configuration, as a template (see below). |
| `COPY --from=build /src/dist/shortly-web/browser /usr/share/nginx/html` | Takes the built app out of the `build` stage and puts it where nginx serves files from. |
| `EXPOSE 8080` | Documents that the server listens on 8080, the same port the .NET images use. |

There is no `CMD`: the nginx base image already says how to start nginx.

### The nginx configuration: what matters

- **It is a template.** When a container starts, the nginx image looks in `/etc/nginx/templates`, replaces `${NAME}` with the value of the environment variable `NAME` in every `*.template` file, and writes the result to `/etc/nginx/conf.d`. Only variables that exist in the container's environment are replaced, so nginx's own variables such as `$uri` are left alone. The tool that does the replacing is called `envsubst`.
- **`location = /config.json`** is why this matters. In [module 10](10-angular-frontend.md) the app reads its Keycloak address and the short-link address from `/config.json` at start-up, and `public/config.json` holds the development values. Here nginx answers `/config.json` itself, with values from the environment. The image contains no address at all, so **one image works for every deployment**: your machine, a test server, production. Build once, configure at start.
- **`try_files $uri $uri/ /index.html`** sends every path that isn't a file to the app. A user who reloads the browser on `/links/new` gets `index.html`, and the Angular router shows the right page.

## 11.4 Build the image by hand and look at it

Aspire will build this image for you in section 11.10. Build it once yourself first, so you see what happens. In the `Shortly` folder:

```powershell
docker build -t shortly-web:manual shortly-web
```

`-t shortly-web:manual` names the result: image `shortly-web`, tag `manual`. The last argument, `shortly-web`, is the build context: the folder Docker sends to the builder and in which it looks for the `Dockerfile`.

How long this takes depends on what Docker already has. When it must download the two base images, install the npm packages and build the app, the build takes a few minutes. When the base images or layers of an earlier build of this Dockerfile are on your machine, it takes well under a minute. In the output, each step has a label in square brackets that tells you the stage and the instruction, for example:

```text
[build 4/6] RUN npm ci
[build 6/6] RUN npx ng build
[stage-1 3/3] COPY --from=build /src/dist/shortly-web/browser /usr/share/nginx/html
```

`build` is your first stage. `stage-1` is the second, which has no name.

Now run exactly the same command again:

```powershell
docker build -t shortly-web:manual shortly-web
```

It finishes in a second or two, and every `COPY` and `RUN` step says `CACHED`. Nothing changed, so every layer came from the build cache.

Look at the result:

```powershell
docker images shortly-web
```

```powershell
docker history shortly-web:manual
```

`docker images` shows one image of about 69 MB. For comparison: the `node:24-alpine` base image of the build stage alone is about 170 MB, before any npm package.

`docker history` lists the layers, newest first. The top three are yours (two of the columns are shown here):

```text
CREATED BY                                      SIZE
EXPOSE 8080/tcp                                 0B
COPY /src/dist/shortly-web/browser /usr/shar…   473kB
COPY nginx/default.conf.template /etc/nginx/…   872B
RUN /bin/sh -c set -x     && apkArch="$(cat …   49.6MB
...
```

Everything below them comes from `nginx:1.30-alpine`. The whole Angular app is the layer of about half a megabyte. No layer contains Node.js or `node_modules`.

### Run it once

Start a container from the image. The two `-e` options set the environment variables that the nginx template expects, here with made-up addresses:

```powershell
docker run --rm -d --name shortly-web-manual -p 8090:8080 -e KEYCLOAK_AUTHORITY=https://auth.example.com/realms/shortly -e SHORT_URL_BASE=https://s.example.com shortly-web:manual
```

You know `-d`, `--name` and `-p` from [module 2](02-model-the-apphost.md). `--rm` removes the container when it stops.

```powershell
curl.exe -s http://localhost:8090/config.json
```

Expected:

```json
{"authority":"https://auth.example.com/realms/shortly","clientId":"shortly-web","shortUrlBase":"https://s.example.com"}
```

The values you passed with `-e` are in the answer. The container's log shows the moment the template was filled in:

```powershell
docker logs shortly-web-manual
```

Look for the line `20-envsubst-on-templates.sh: Running envsubst on /etc/nginx/templates/default.conf.template to /etc/nginx/conf.d/default.conf`.

And the proof that the multi-stage build left Node.js behind:

```powershell
docker exec shortly-web-manual node --version
```

This fails with `exec: "node": executable file not found in $PATH`. That error is the expected result.

Clean up. The image built by Aspire will have another name, so remove this one:

```powershell
docker stop shortly-web-manual
```

```powershell
docker rmi shortly-web:manual
```

> **✅ Checkpoint:** The second `docker build` showed `CACHED` on every `COPY` and `RUN` step. `config.json` came back with `https://auth.example.com/realms/shortly` and `https://s.example.com`. `node --version` failed inside the container. After the clean-up, `docker ps` shows no `shortly-web-manual` container.

> **Note:** `docker rmi` removes the image name, not the build cache. When Aspire builds the same Dockerfile in 11.10, the `npm ci` and `ng build` layers come from the cache.

## 11.5 The reverse proxy

The proxy is a second nginx image with a different configuration. It gets its own folder in the solution root, next to the projects.

Create `Shortly.Proxy/Dockerfile`:

```dockerfile
FROM nginx:1.30-alpine
# At start, nginx's entrypoint fills ${...} in the template from the environment and writes /etc/nginx/conf.d/default.conf.
COPY default.conf.template /etc/nginx/templates/default.conf.template
```

One stage, one file: there is nothing to build. The image is nginx plus your configuration template.

Create `Shortly.Proxy/default.conf.template`:

```nginx
# Reverse proxy in front of Shortly. HTTPS on one port per public URL:
#   8000  the app: Angular (web) and /api/ (Admin API)
#   8001  short links (Redirect API, all replicas)
#   8002  Keycloak
# ${...} values come from the environment the AppHost defines (module 11).

# The certificate and key, mounted from Shortly.Proxy/certs.
ssl_certificate     /etc/nginx/certs/localhost.pem;
ssl_certificate_key /etc/nginx/certs/localhost.key;

# Docker's DNS server. Names are looked up again every 10 seconds, so replicas added with
# `docker compose up --scale` get requests without restarting the proxy. Using a variable in
# proxy_pass makes nginx resolve the name at request time instead of once at startup.
resolver 127.0.0.11 valid=10s ipv6=off;

proxy_set_header Host $http_host;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
proxy_set_header X-Forwarded-Host $http_host;

server {
    listen 8000 ssl;

    location /api/ {
        set $admin_api ${ADMIN_API_URL};
        proxy_pass $admin_api;
    }

    location / {
        set $web ${WEB_URL};
        proxy_pass $web;
    }
}

# Access log line with the replica that answered: upstream=<its IP address>:<port>.
log_format upstreamlog '$remote_addr "$request" $status upstream=$upstream_addr';

server {
    listen 8001 ssl;
    access_log /dev/stdout upstreamlog;

    location / {
        set $redirect_api ${REDIRECT_API_URL};
        proxy_pass $redirect_api;
    }
}

server {
    listen 8002 ssl;

    # Keycloak's sign-in responses have large headers (cookies).
    proxy_buffer_size 128k;
    proxy_buffers 4 256k;
    proxy_busy_buffers_size 256k;

    location / {
        set $keycloak ${KEYCLOAK_URL};
        proxy_pass $keycloak;
    }
}
```

### What matters in this file

**Three `server` blocks, one per public URL.** Each listens on its own port with `ssl`, which is nginx's word for TLS. `proxy_pass` forwards the request to the address that follows it. On port 8000, paths that start with `/api/` go to the Admin API and everything else goes to the `web` container from section 11.3. This is what the Angular dev proxy did in module 10, now done by a real proxy.

**`${ADMIN_API_URL}`, `${WEB_URL}`, `${REDIRECT_API_URL}`, `${KEYCLOAK_URL}`** are filled in by `envsubst` when the container starts, as in the `web` image. The AppHost will set them to addresses on the Compose network, such as `http://redirect-api:8080`. The proxy image contains no address either.

**`resolver` and the `set $variable` lines** exist for scaling. If you write a host name directly in `proxy_pass`, nginx looks it up once when it starts and keeps the answer for as long as it runs. It would never notice new replicas, and it would refuse to start if a service didn't exist yet. With the address in a variable, nginx resolves the name while handling requests, through the DNS server named in `resolver`. `127.0.0.11` is the address of Docker's built-in DNS server, the same inside every container. `valid=10s` makes nginx ask again every 10 seconds. When a service has three replicas, Docker's DNS answers with three addresses, and nginx spreads the requests over them.

**The four `proxy_set_header` lines** tell the service behind the proxy what the original request looked like. After forwarding, the service sees a plain HTTP request from the proxy's address. The headers carry what was lost:

| Header | Carries |
|---|---|
| `Host` and `X-Forwarded-Host` | The host name and port the browser used, for example `localhost:8002` |
| `X-Forwarded-Proto` | `https`: the scheme the browser used |
| `X-Forwarded-For` | The browser's IP address |

Keycloak needs these to build correct links on its pages and to set its cookies correctly. The .NET services use them to see the original scheme, host and client address. A service must only trust these headers when it sits behind a proxy that sets them. You switch that trust on for Keycloak in the AppHost (11.8), and Aspire switches it on for the .NET services in the Compose file (11.9).

**`log_format upstreamlog … upstream=$upstream_addr`** adds the address of the container that answered to every access log line of the short-link port. You use it in 11.12 to see which replica took a request.

**The `proxy_buffer` lines** on the Keycloak port give nginx room for Keycloak's large response headers. Without them some sign-in responses fail with `upstream sent too big header`.

## 11.6 The certificate

The proxy terminates TLS, so it needs a certificate and its private key. On a real server that is a certificate for the server's host names, issued by a certificate authority. On your machine you use the ASP.NET Core development certificate: it is issued for `localhost`, and your browser already trusts it.

The two `ssl_certificate` lines in the proxy's configuration expect two files in PEM format, the text format nginx reads. Export them. In the `Shortly` folder:

```powershell
New-Item -ItemType Directory Shortly.Proxy/certs
```

```powershell
dotnet dev-certs https --export-path Shortly.Proxy/certs/localhost.pem --format Pem --no-password
```

- `--export-path` is where the certificate goes. The private key is written next to it with the extension `.key`.
- `--format Pem` selects the format. The default is a `.pfx` file, which nginx can't read.
- `--no-password` writes the key unencrypted. nginx must be able to read it without anyone typing a password.

The command prints `A valid HTTPS certificate is already present.` That is expected: the message says that the command found your development certificate and didn't have to create one. It says nothing about the export, which happened anyway. List the folder to see the two files:

```powershell
Get-ChildItem Shortly.Proxy/certs | Select-Object Name
```

Expected: `localhost.key` and `localhost.pem`.

### Keep secrets out of git and out of the image

`localhost.key` is a private key. Two rules follow:

- **It must not go into git.** The same holds for the folder `aspire-output`, which `aspire deploy` will create: it contains a file with generated passwords.
- **It must not go into the image.** An image is meant to be copied to registries and servers, and everyone who has the image has every file in it. That is why `Shortly.Proxy/Dockerfile` doesn't copy the certificate. The AppHost will mount the `certs` folder into the container when it starts.

Open `.gitignore` in the `Shortly` folder and add these lines at the very end, after one empty line:

```text
# Module 11: deployment output (contains generated passwords) and the proxy's TLS key
aspire-output/
Shortly.Proxy/certs/
```

Check that git ignores the key:

```powershell
git check-ignore -v Shortly.Proxy/certs/localhost.key
```

> **✅ Checkpoint:** `git check-ignore` prints one line that names `.gitignore`, the rule `Shortly.Proxy/certs/` and the file `Shortly.Proxy/certs/localhost.key`. If it prints nothing, the rule is missing or misspelled. Fix it before you continue.

## 11.7 The realm file: the app's public URL

In [module 9](09-secure-the-admin-api.md) you put the realm into `Shortly.AppHost/Realms/shortly-realm.json`. The `shortly-web` client in it accepts only `http://localhost:4200` as redirect URI. The deployed app lives at `https://localhost:8000`, and Keycloak would answer its sign-in request with **Invalid parameter: redirect_uri**.

Keycloak replaces `${NAME:default}` in a realm import file with the value of the environment variable `NAME`, or with `default` if the variable doesn't exist. With that, one file serves both environments.

Open `Shortly.AppHost/Realms/shortly-realm.json` and change three lines inside the `shortly-web` client.

Find:

```json
      "rootUrl": "http://localhost:4200",
```

Replace it with:

```json
      "rootUrl": "${SHORTLY_APP_URL:http://localhost:4200}",
```

Find:

```json
      "redirectUris": [ "http://localhost:4200/*" ],
```

Replace it with:

```json
      "redirectUris": [ "${SHORTLY_APP_URL:http://localhost:4200}/*" ],
```

Find:

```json
        "post.logout.redirect.uris": "http://localhost:4200/*"
```

Replace it with:

```json
        "post.logout.redirect.uris": "${SHORTLY_APP_URL:http://localhost:4200}/*"
```

Check:

```powershell
Select-String Shortly.AppHost/Realms/shortly-realm.json -Pattern 'localhost:4200' | ForEach-Object { $_.Line.Trim() }
```

> **✅ Checkpoint:** Exactly three lines, and each contains `${SHORTLY_APP_URL:http://localhost:4200}`:
>
> ```text
> "rootUrl": "${SHORTLY_APP_URL:http://localhost:4200}",
> "redirectUris": [ "${SHORTLY_APP_URL:http://localhost:4200}/*" ],
> "post.logout.redirect.uris": "${SHORTLY_APP_URL:http://localhost:4200}/*"
> ```

- **Under `aspire run`** nobody sets `SHORTLY_APP_URL`, so the values stay `http://localhost:4200`. Your development Keycloak already has the realm, and the import skips a realm that exists (module 9), so nothing changes there.
- **In the deployment** the AppHost sets `SHORTLY_APP_URL` to the app's public URL. The `webOrigins` value `+` means "the origins of the redirect URIs", so it follows along.

## 11.8 The AppHost: run mode and publish mode

This is the largest change of the module. Replace the complete content of `Shortly.AppHost/AppHost.cs` with:

```csharp
var builder = DistributedApplication.CreateBuilder(args);

// ---------------------------------------------------------------------------
// Deployment target: aspire publish and aspire deploy write a Docker Compose file (module 11).
// aspire run ignores it.
// ---------------------------------------------------------------------------

builder.AddDockerComposeEnvironment("shortly")
    .WithDashboard(dashboard => dashboard.WithHostPort(18888));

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

// The Keycloak admin user: "admin" in run mode, the keycloak-admin parameter in a deployment.
var keycloakAdmin = builder.ExecutionContext.IsPublishMode
    ? builder.AddParameter("keycloak-admin")
    : null;

// Fixed host port so the token issuer URL (https://localhost:8080/realms/shortly) stays the same between runs.
// The realm import creates the "shortly" realm on the first start (module 9).
var keycloak = builder.AddKeycloak("keycloak", port: 8080, adminUsername: keycloakAdmin)
    .WithDataVolume()
    .WithRealmImport("./Realms")
    .WithLifetime(ContainerLifetime.Persistent);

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

if (builder.ExecutionContext.IsRunMode)
{
    // -----------------------------------------------------------------------
    // aspire run: the Angular dev server (module 10)
    // -----------------------------------------------------------------------

    builder.AddJavaScriptApp("web", "../shortly-web", "start")
        .WithHttpEndpoint(port: 4200, isProxied: false) // fixed: Keycloak redirects back to http://localhost:4200 (module 8)
        .WithReference(adminApi)
        .WaitFor(adminApi)
        .WithExternalHttpEndpoints();
}
else
{
    // -----------------------------------------------------------------------
    // aspire publish / aspire deploy: production setup (module 11)
    // -----------------------------------------------------------------------

    // The addresses users open. Values: "Parameters" in appsettings.json.
    var appUrl = builder.AddParameter("app-url");
    var shortUrl = builder.AddParameter("short-url");
    var authUrl = builder.AddParameter("auth-url");

    // Keycloak's own database. Production mode doesn't support Keycloak's built-in development database.
    var keycloakDb = builder.AddPostgres("keycloak-db")
        .WithDataVolume()
        .WithEnvironment("POSTGRES_DB", "keycloak");

    keycloak
        .WithEnvironment("KC_DB", "postgres")
        .WithEnvironment("KC_DB_URL", ReferenceExpression.Create(
            $"jdbc:postgresql://{keycloakDb.Resource.PrimaryEndpoint.Property(EndpointProperty.HostAndPort)}/keycloak"))
        .WithEnvironment("KC_DB_USERNAME", keycloakDb.Resource.UserNameReference)
        .WithEnvironment("KC_DB_PASSWORD", keycloakDb.Resource.PasswordParameter)
        // The proxy terminates HTTPS and forwards plain HTTP. Browsers and tokens use the public URL;
        // the Admin API fetches metadata and signing keys from the internal one (backchannel).
        .WithEnvironment("KC_HTTP_ENABLED", "true")
        .WithEnvironment("KC_HOSTNAME", authUrl)
        .WithEnvironment("KC_HOSTNAME_BACKCHANNEL_DYNAMIC", "true")
        .WithEnvironment("KC_PROXY_HEADERS", "xforwarded")
        // Fills ${SHORTLY_APP_URL} in the realm import file (the shortly-web client's URLs).
        .WithEnvironment("SHORTLY_APP_URL", appUrl)
        .WaitFor(keycloakDb);

    // SQL Server is healthy when every database is online. After a restart it recovers them first, and the
    // migration service must not start before that: it would see no database and try to create it again.
    sql.PublishAsDockerComposeService((_, service) => service.Healthcheck = new()
    {
        Test = ["CMD-SHELL", "/opt/mssql-tools18/bin/sqlcmd -C -S localhost -U sa -P \"$$MSSQL_SA_PASSWORD\" -b -Q \"IF EXISTS (SELECT 1 FROM sys.databases WHERE state_desc <> 'ONLINE') RAISERROR('Not online yet', 16, 1)\""],
        Interval = "5s",
        Timeout = "10s",
        Retries = 30,
        StartPeriod = "10s",
    });
    migrations.PublishAsDockerComposeService((_, service) => service.DependsOn["sql"] = new() { Condition = "service_healthy" });

    // Only the proxy is reachable from the host. Replicas can't share a host port anyway.
    redirectApi.PublishAsDockerComposeService((_, service) => service.Ports.Clear());

    // The Angular app, built and served by nginx (shortly-web/Dockerfile).
    var web = builder.AddDockerfile("web", "../shortly-web")
        .WithHttpEndpoint(targetPort: 8080)
        .WithEnvironment("KEYCLOAK_AUTHORITY", ReferenceExpression.Create($"{authUrl}/realms/shortly"))
        .WithEnvironment("SHORT_URL_BASE", shortUrl);

    // The reverse proxy (Shortly.Proxy/Dockerfile): one HTTPS host port per public URL.
    // The certificate and key are mounted from Shortly.Proxy/certs, so they're in neither the image nor git.
    builder.AddDockerfile("proxy", "../Shortly.Proxy")
        .WithBindMount("../Shortly.Proxy/certs", "/etc/nginx/certs", isReadOnly: true)
        .WithHttpsEndpoint(name: "app", port: 8000, targetPort: 8000)
        .WithHttpsEndpoint(name: "short", port: 8001, targetPort: 8001)
        .WithHttpsEndpoint(name: "auth", port: 8002, targetPort: 8002)
        .WithExternalHttpEndpoints()
        .WithEnvironment("WEB_URL", web.GetEndpoint("http"))
        .WithEnvironment("ADMIN_API_URL", adminApi.GetEndpoint("http"))
        .WithEnvironment("REDIRECT_API_URL", redirectApi.GetEndpoint("http"))
        .WithEnvironment("KEYCLOAK_URL", keycloak.GetEndpoint("http"));
}

builder.Build().Run();
```

Then give the new parameters their values. Replace the complete content of `Shortly.AppHost/appsettings.json` with:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Aspire.Hosting.Dcp": "Warning"
    }
  },
  "Parameters": {
    "keycloak-admin": "admin",
    "app-url": "https://localhost:8000",
    "short-url": "https://localhost:8001",
    "auth-url": "https://localhost:8002"
  }
}
```

The `Logging` section is unchanged. The `Parameters` section is new.

Build the AppHost to catch typing mistakes:

```powershell
dotnet build Shortly.AppHost/Shortly.AppHost.csproj
```

> **✅ Checkpoint:** The build ends with `Build succeeded.` and `0 Error(s)`.

Now the walk-through, from top to bottom. Compared with module 10, three places changed above the `if`, and everything inside the `else` is new.

### The deployment target

```csharp
builder.AddDockerComposeEnvironment("shortly")
    .WithDashboard(dashboard => dashboard.WithHostPort(18888));
```

This one call makes Docker Compose the deployment target. Every resource in the AppHost becomes a Compose service, without marking them one by one. `"shortly"` is the name of the environment. It shows up in the Compose project name.

`WithDashboard` adds the Aspire dashboard to the deployment as a container of its own, with its web page on host port 18888. Aspire also points every service's telemetry at it, as in development. So the deployed system keeps its structured logs, traces and metrics, although no AppHost runs.

### Parameters and secrets

```csharp
var keycloakAdmin = builder.ExecutionContext.IsPublishMode
    ? builder.AddParameter("keycloak-admin")
    : null;
```

A **parameter** is a value the AppHost needs from outside: something that differs per environment or must not be in the source code. `AddParameter("app-url")` declares one without giving a value. Aspire looks the value up in configuration under `Parameters:app-url`. The usual .NET configuration sources apply, so the value can come from:

- `appsettings.json` of the AppHost, as you just did. This is fine for values that are not secret, such as URLs.
- An environment variable, where `:` is written as `__`: `Parameters__app-url`. This is how a build server would pass values.

Shortly's parameters:

| Parameter | Declared by | Value |
|---|---|---|
| `app-url`, `short-url`, `auth-url` | your `AddParameter` calls | `appsettings.json` |
| `keycloak-admin` | your `AddParameter` call (publish mode only) | `appsettings.json` |
| `sql-password`, `redis-password`, `keycloak-password`, `keycloak-db-password` | `AddSqlServer`, `AddRedis`, `AddKeycloak`, `AddPostgres` | generated |

The four passwords are **secret parameters** that the hosting integrations declare for you, with a rule for generating a random value. In development Aspire generated them on the first `aspire run` and stored them in the AppHost's user secrets. For a deployment, `aspire deploy` generates new ones and stores them elsewhere (11.10). The deployment never shares a password with your development setup.

In run mode `keycloakAdmin` is `null`, which keeps the default user name `admin`, so your development Keycloak is not touched.

### The Angular app: dev server or image

```csharp
if (builder.ExecutionContext.IsRunMode)
{
    builder.AddJavaScriptApp("web", "../shortly-web", "start") // ...
}
else
{
    // ...
    var web = builder.AddDockerfile("web", "../shortly-web")
        .WithHttpEndpoint(targetPort: 8080)
        .WithEnvironment("KEYCLOAK_AUTHORITY", ReferenceExpression.Create($"{authUrl}/realms/shortly"))
        .WithEnvironment("SHORT_URL_BASE", shortUrl);
```

The resource `web` exists in both modes with different content: the `npm start` script under `aspire run`, and a container built from `shortly-web/Dockerfile` in a deployment. `AddDockerfile(name, contextPath)` is a container resource whose image Aspire builds from the Dockerfile in that folder.

`WithHttpEndpoint(targetPort: 8080)` says that the container listens on 8080. There is no `port:` argument and no `WithExternalHttpEndpoints()`, so the endpoint stays inside the Compose network.

The two `WithEnvironment` calls set the variables the nginx template in 11.3 waits for. `ReferenceExpression.Create($"{authUrl}/realms/shortly")` builds a string from a parameter **without reading the parameter's value now**. The Compose file will contain `"${AUTH_URL}/realms/shortly"`, and the value is filled in when the containers start. If you wrote ordinary string interpolation with the value, the URL would be baked into the generated file.

### Keycloak in production mode

```csharp
    var keycloakDb = builder.AddPostgres("keycloak-db")
        .WithDataVolume()
        .WithEnvironment("POSTGRES_DB", "keycloak");
```

A PostgreSQL container for Keycloak's data. `POSTGRES_DB` makes the PostgreSQL image create a database named `keycloak` on its first start. Because this is in the `else` branch, `aspire run` doesn't start it.

The block that follows adds environment variables to the `keycloak` resource you already had. You don't choose production mode yourself: the Keycloak integration starts Keycloak with `start` instead of `start-dev` whenever the AppHost is in publish mode.

| Setting | Why |
|---|---|
| `KC_DB`, `KC_DB_URL`, `KC_DB_USERNAME`, `KC_DB_PASSWORD` | Keycloak stores its data in the `keycloak` database on `keycloak-db`. The URL, user and password come from the PostgreSQL resource, not from typed text: `PrimaryEndpoint.Property(EndpointProperty.HostAndPort)` becomes `keycloak-db:5432`, and `PasswordParameter` is the generated `keycloak-db-password`. |
| `KC_HTTP_ENABLED=true` | Production mode expects HTTPS on Keycloak itself. Here the proxy terminates TLS, so Keycloak must accept plain HTTP from it. |
| `KC_HOSTNAME` = the `auth-url` parameter | The public address. It appears in sign-in pages, in redirects and as the issuer in tokens: `https://localhost:8002/realms/shortly`. |
| `KC_HOSTNAME_BACKCHANNEL_DYNAMIC=true` | Lets the Admin API talk to Keycloak over the private network, as explained under [The issuer behind a proxy](#what-production-needs-that-development-didnt). |
| `KC_PROXY_HEADERS=xforwarded` | Keycloak trusts the proxy's `X-Forwarded-*` headers. Without it Keycloak believes the request was plain HTTP and its `Secure` cookies never reach the browser. |
| `SHORTLY_APP_URL` = the `app-url` parameter | Fills the placeholder you put into the realm file in 11.7. |
| `.WaitFor(keycloakDb)` | Start order: the database first. |

The Admin API needs no change for any of this. In module 9 you wrote `AddKeycloakJwtBearer("keycloak", realm: "shortly", …)`, which finds Keycloak through service discovery under the resource name `keycloak`. In the deployment that name resolves to `http://keycloak:8080`.

### Fitting the Compose services

`PublishAsDockerComposeService` gives you the generated Compose service of one resource, so you can adjust what Aspire's defaults don't cover. It has an effect only when a Compose file is generated. The AppHost uses it three times.

```csharp
    sql.PublishAsDockerComposeService((_, service) => service.Healthcheck = new()
    {
        Test = ["CMD-SHELL", "/opt/mssql-tools18/bin/sqlcmd -C -S localhost -U sa -P \"$$MSSQL_SA_PASSWORD\" -b -Q \"IF EXISTS (SELECT 1 FROM sys.databases WHERE state_desc <> 'ONLINE') RAISERROR('Not online yet', 16, 1)\""],
        // ...
    });
    migrations.PublishAsDockerComposeService((_, service) => service.DependsOn["sql"] = new() { Condition = "service_healthy" });
```

**A health check for SQL Server.** Under `aspire run`, `WaitFor(db)` waits until Aspire's own health check can open the database. Compose has no such knowledge. In the generated file, `WaitFor` only means "the container has been started", and a started SQL Server container needs several seconds before it accepts connections. After a restart it is worse: SQL Server first recovers its databases. A migration service that connects in that window sees no `shortlydb`, tries to create it, and fails with SQL Server error 1801, `Database 'shortlydb' already exists`.

A Compose **health check** is a command that Docker runs inside the container at an interval. Exit code 0 means healthy. This one runs `sqlcmd`, a command-line client that is part of the SQL Server image, and fails as long as any database is not `ONLINE`. The second line makes `migrations` wait until `sql` is healthy and not merely started.

`$$MSSQL_SA_PASSWORD` is not a typo. Compose replaces `$NAME` in the file with values from its environment file. `$$` is how you write a literal `$`. So the shell inside the container receives `$MSSQL_SA_PASSWORD` and reads the password from the container's own environment.

```csharp
    redirectApi.PublishAsDockerComposeService((_, service) => service.Ports.Clear());
```

**No host port for the Redirect API.** Since module 2 the Redirect API has `WithExternalHttpEndpoints()`. In a Compose file that becomes a port published on the host. Two things speak against it: the proxy should be the only way in, and three replicas cannot share one host port. `Ports.Clear()` removes the mapping.

### The proxy

```csharp
    builder.AddDockerfile("proxy", "../Shortly.Proxy")
        .WithBindMount("../Shortly.Proxy/certs", "/etc/nginx/certs", isReadOnly: true)
        .WithHttpsEndpoint(name: "app", port: 8000, targetPort: 8000)
        .WithHttpsEndpoint(name: "short", port: 8001, targetPort: 8001)
        .WithHttpsEndpoint(name: "auth", port: 8002, targetPort: 8002)
        .WithExternalHttpEndpoints()
        .WithEnvironment("WEB_URL", web.GetEndpoint("http"))
        // ...
```

- **`WithBindMount`** makes the `certs` folder on your machine visible inside the container at `/etc/nginx/certs`, read-only. A **bind mount** attaches a folder of the host. A volume, which you know from module 2, is storage that Docker manages. The certificate is neither in git nor in the image. It exists only on the machine that runs the deployment.
- **Three endpoints with `port:` and `WithExternalHttpEndpoints()`**: the only resource whose ports are published on the host.
- **`web.GetEndpoint("http")`** and the three lines like it are the same idea as `WithReference`: you don't type an address, you point at a resource. In the Compose file they become `http://web:8080`, `http://redirect-api:8080` and so on. These are the values for the `${…}` placeholders in the proxy's nginx template.

## 11.9 Publish, and read the Compose file

`aspire publish` runs the AppHost in publish mode and writes the files. It builds no image and starts nothing, so it is quick. In the `Shortly` folder:

```powershell
aspire publish
```

The output lists the steps of a **pipeline**. Among them are two warnings:

```text
[WRN] Resource 'keycloak' has a bind mount with host-specific source path '…\Shortly.AppHost\Realms'. …
[WRN] Resource 'proxy' has a bind mount with host-specific source path '…\Shortly.Proxy\certs'. …
```

They are correct and expected: the realm folder and the certificate folder are paths on *your* machine. For a deployment on the machine you publish from, that is fine. For a server, those two folders would have to exist there.

The output ends with `✓ Pipeline succeeded`. List what was written:

```powershell
Get-ChildItem -Force Shortly.AppHost/aspire-output | Select-Object Name
```

```powershell
Select-String Shortly.AppHost/aspire-output/docker-compose.yaml -Pattern '^  [a-z-]+:$' | ForEach-Object { $_.Line.Trim() }
```

> **✅ Checkpoint:** The folder contains `.env` and `docker-compose.yaml`. The second command lists the ten services `shortly-dashboard:`, `sql:`, `redis:`, `keycloak:`, `migrations:`, `admin-api:`, `redirect-api:`, `keycloak-db:`, `web:` and `proxy:`, followed by the network `aspire:`.

### Anatomy of the Compose file

Open `Shortly.AppHost/aspire-output/docker-compose.yaml` in your editor. Aspire wrote all of it. The excerpts below are shortened, and your file has the same parts. Read them next to your own file.

**A service that runs a public image, with a volume and a health check:**

```yaml
services:
  sql:
    image: "mcr.microsoft.com/mssql/server:2022-latest"
    environment:
      ACCEPT_EULA: "Y"
      MSSQL_SA_PASSWORD: "${SQL_PASSWORD}"
    expose:
      - "1433"
    volumes:
      - type: "volume"
        target: "/var/opt/mssql"
        source: "shortly.apphost-2fb025e46c-sql-data"
        read_only: false
    networks:
      - "aspire"
    healthcheck:
      test:
        - "CMD-SHELL"
        - "/opt/mssql-tools18/bin/sqlcmd -C -S localhost -U sa -P \"$$MSSQL_SA_PASSWORD\" -b -Q \"IF EXISTS (…) RAISERROR('Not online yet', 16, 1)\""
      interval: "5s"
      timeout: "10s"
      retries: 30
      start_period: "10s"
```

| Key | Meaning | Where it comes from in the AppHost |
|---|---|---|
| `services:` → `sql:` | The service name. Also its DNS name on the network. | `AddSqlServer("sql")` |
| `image` | The image to run. | The SQL Server integration |
| `environment` | Environment variables of the container. `${SQL_PASSWORD}` is **not** the password: Compose replaces it with a value from an environment file when it starts the containers. | The generated parameter `sql-password` |
| `expose` | Names the port the service listens on **inside the Compose network**. Nothing is published on the host. | The integration's endpoint, not external |
| `volumes` with `type: "volume"` | A named volume mounted at SQL Server's data folder. | `WithDataVolume()` |
| `networks` | Every service joins the network `aspire`. | Automatic |
| `healthcheck` | The command from 11.8, with the interval, timeout and number of retries. | `PublishAsDockerComposeService` on `sql` |

**A service built from your code, and its dependencies:**

```yaml
  migrations:
    image: "${MIGRATIONS_IMAGE}"
    environment:
      ConnectionStrings__shortlydb: "Server=sql,1433;User ID=sa;Password=${SQL_PASSWORD};TrustServerCertificate=true;Initial Catalog=shortlydb"
      OTEL_EXPORTER_OTLP_ENDPOINT: "http://shortly-dashboard:18889"
      OTEL_SERVICE_NAME: "migrations"
      # ...
    depends_on:
      sql:
        condition: "service_healthy"
    networks:
      - "aspire"
  admin-api:
    image: "${ADMIN_API_IMAGE}"
    environment:
      ASPNETCORE_FORWARDEDHEADERS_ENABLED: "true"
      HTTP_PORTS: "${ADMIN_API_PORT}"
      ConnectionStrings__shortlydb: "Server=sql,1433;User ID=sa;Password=${SQL_PASSWORD};TrustServerCertificate=true;Initial Catalog=shortlydb"
      ConnectionStrings__redis: "redis:6379,password=${REDIS_PASSWORD}"
      services__keycloak__http__0: "http://keycloak:8080"
      OTEL_EXPORTER_OTLP_ENDPOINT: "http://shortly-dashboard:18889"
      # ...
    expose:
      - "${ADMIN_API_PORT}"
    depends_on:
      migrations:
        condition: "service_completed_successfully"
      redis:
        condition: "service_started"
      keycloak:
        condition: "service_started"
    networks:
      - "aspire"
```

- **`image: "${ADMIN_API_IMAGE}"`**: the image name is a variable too. `aspire deploy` builds the image, gives it a tag, and writes the full name into the environment file. Compose itself could also build images (a service can have a `build:` key instead of `image:`), but Aspire does the building and gives Compose finished images.
- **The connection strings** are the ones `WithReference` produced in [module 2](02-model-the-apphost.md), with one difference: `Server=sql,1433` and `redis:6379`. In development they pointed to `localhost` and a mapped port. Here they use the **service name**, which Docker's DNS resolves on the `aspire` network.
- **`services__keycloak__http__0: "http://keycloak:8080"`** is service discovery for the Admin API: where the resource `keycloak` is. This is the backchannel address from the Concepts section.
- **`ASPNETCORE_FORWARDEDHEADERS_ENABLED: "true"`** makes ASP.NET Core trust the proxy's `X-Forwarded-*` headers. Aspire adds it to both APIs in a Compose deployment, so they need no code change.
- **`OTEL_EXPORTER_OTLP_ENDPOINT`** sends logs, traces and metrics to the dashboard container.
- **`depends_on`** is the start order, and each `condition` is the translation of an AppHost call:

  | AppHost | Compose condition | Meaning |
  |---|---|---|
  | `WaitFor(x)` | `service_started` | x's container has been started |
  | `WaitForCompletion(x)` | `service_completed_successfully` | x has exited with code 0 |
  | your `PublishAsDockerComposeService` on `migrations` | `service_healthy` | x's health check passes |

**The only service with host ports, and a bind mount:**

```yaml
  proxy:
    image: "${PROXY_IMAGE}"
    environment:
      WEB_URL: "http://web:8080"
      ADMIN_API_URL: "http://admin-api:${ADMIN_API_PORT}"
      REDIRECT_API_URL: "http://redirect-api:${REDIRECT_API_PORT}"
      KEYCLOAK_URL: "http://keycloak:8080"
    ports:
      - "8000:8000"
      - "8001:8001"
      - "8002:8002"
    volumes:
      - type: "bind"
        target: "/etc/nginx/certs"
        source: "${PROXY_BINDMOUNT_0}"
        read_only: true
    networks:
      - "aspire"
```

- **`ports` versus `expose`** is the most important distinction in the file. `ports: "8000:8000"` is the `-p` option of `docker run`: host port 8000 leads to container port 8000. `expose` publishes nothing on the host. It only documents the port: containers on the same network can reach each other's ports with or without it. Search the file for `ports:`: only `proxy` and `shortly-dashboard` have it. SQL Server, Redis, PostgreSQL, Keycloak and both APIs cannot be reached from outside the Compose network.
- **`type: "bind"`** is the certificate folder. Its path on your machine is the variable `${PROXY_BINDMOUNT_0}`.

**The end of the file** declares what the services share:

```yaml
networks:
  aspire:
    driver: "bridge"
volumes:
  shortly.apphost-2fb025e46c-sql-data:
    driver: "local"
  # ... one volume each for redis, keycloak and keycloak-db
```

A `bridge` network is a private network on one Docker host. The named volumes are created on the first start and survive when containers are removed.

Look at two more things in your file:

- `keycloak` has `command:` with `start` and `--import-realm`: production mode. Its `environment` has the `KC_*` variables from 11.8, and it mounts the `Realms` folder as a bind mount.
- `redirect-api` has neither `ports` nor `expose` (you cleared its ports) and no `container_name`. The proxy still reaches it at `http://redirect-api:8080` over the network. Nothing ties the service to a fixed container name or host port, which is what makes it possible to run several of it.

### The `.env` file

Open `Shortly.AppHost/aspire-output/.env`. It lists every variable the Compose file refers to, with a comment, and all values are empty:

```text
# Parameter app-url
APP_URL=

# Parameter sql-password
SQL_PASSWORD=
```

An **environment file** is how Compose separates the description of a system from the values of one installation. The Compose file says `${SQL_PASSWORD}`, and the environment file says what that is here. The parameter `app-url` became the variable `APP_URL`.

After `aspire publish` the values are empty: publish doesn't decide values and doesn't build images, so this output cannot be started yet. `aspire deploy` writes a second file, `.env.Production`, with every value filled in, **including the four passwords in clear text**. That file is the reason `aspire-output/` is in your `.gitignore`. A password that has been committed must be considered leaked, even in a private repository, because every clone and every backup has it. In a real setup the values would come from the build server's secret store at deploy time.

## 11.10 Deploy

Now the real thing. In the `Shortly` folder:

```powershell
aspire deploy
```

The first run can take several minutes: Docker downloads the images that are not on your machine yet, such as PostgreSQL and the dashboard, and five images are built. When the images are already there and the build cache has the layers, it is done in less than a minute. `aspire deploy` runs one pipeline, and you can follow its steps in the output:

1. **`process-parameters`**: reads the parameter values from configuration, generates the four passwords, and saves all eight values as the **deployment state** in your user profile (`%USERPROFILE%\.aspire\deployments\<hash>\production.json`). Look for `8 parameter values saved to deployment state.`
2. **`build-…`**, one per image: `migrations`, `admin-api` and `redirect-api` are built by the .NET SDK, `web` and `proxy` by Docker from your Dockerfiles.
3. **`push-…`**: gives all five images the same tag, `aspire-deploy-<date and time>`. With a registry configured this step would upload them. Here it says `Tagging … for local use`.
4. **`publish-shortly`** and **`prepare-shortly`**: write `docker-compose.yaml`, `.env` and `.env.Production`.
5. **`docker-compose-up-shortly`**: runs `docker compose up` with those files.

> **✅ Checkpoint:** The output ends with `✓ Pipeline succeeded` and a list of endpoints. Most services say `No public endpoints`, and two lines have addresses:
>
> ```text
>   shortly-dashboard: http://localhost:18888
>   proxy: https://localhost:8000, https://localhost:8001, https://localhost:8002
> ```

### A wrapper for `docker compose`

From here on you manage the deployment with `docker compose`. Every command for this deployment needs three things: the project name, the Compose file and the environment file. `aspire deploy` chose the project name `aspire-shortly-<hash>`, from the environment name and a hash of the AppHost's path. Typing all of that each time is error-prone, so you add a small script.

Create `compose.ps1` in the `Shortly` folder:

```powershell
# Runs docker compose for the deployment that `aspire deploy` created (module 11).
# Example: ./compose.ps1 ps
$projects = @(docker compose ls -a --format json | ConvertFrom-Json | Where-Object Name -like 'aspire-shortly-*')
if ($projects.Count -ne 1) { throw "Expected one aspire-shortly-* Compose project, found $($projects.Count). Run aspire deploy first." }
$output = Join-Path $PSScriptRoot 'Shortly.AppHost/aspire-output'
docker compose -p $projects[0].Name -f "$output/docker-compose.yaml" --env-file "$output/.env.Production" @args
```

What the four lines do:

1. `docker compose ls -a` lists all Compose projects on the machine, also stopped ones. The line keeps those whose name starts with `aspire-shortly-`.
2. If that is not exactly one project, the script stops with a message.
3. `$PSScriptRoot` is the folder the script is in, so the script finds the output folder from any current folder.
4. The real command: `-p` is the project name, `-f` the Compose file, `--env-file` the file with the values. `@args` passes on everything you typed after `./compose.ps1`.

So `./compose.ps1 ps` is `docker compose -p aspire-shortly-… -f … --env-file … ps`.

> **Why:** Running a plain `docker compose up` inside `aspire-output` would not work. Compose would read the empty `.env`, and it would name the project after the folder (`aspire-output`), which makes it a second, separate copy that fights for the same ports.

List the services:

```powershell
./compose.ps1 ps -a --format 'table {{.Service}}\t{{.Status}}\t{{.Ports}}'
```

`-a` includes containers that have exited. The `--format` option picks three columns, because the full table is too wide to read.

```text
SERVICE             STATUS                     PORTS
admin-api           Up 9 seconds               8080/tcp
keycloak            Up 31 seconds              8080/tcp, 8443/tcp, 9000/tcp
keycloak-db         Up 32 seconds              5432/tcp
migrations          Exited (0) 9 seconds ago
proxy               Up 32 seconds              0.0.0.0:8000-8002->8000-8002/tcp, [::]:8000-8002->8000-8002/tcp
redirect-api        Up 9 seconds               8080/tcp
redis               Up 31 seconds              6379/tcp
shortly-dashboard   Up 31 seconds              0.0.0.0:18888->18888/tcp, [::]:18888->18888/tcp
sql                 Up 32 seconds (healthy)    1433/tcp
web                 Up 33 seconds              80/tcp, 8080/tcp
```

> **✅ Checkpoint:** Ten services. `migrations` is `Exited (0)`: it applied the migrations and finished, as under `aspire run`. The other nine are `Up`, and `sql` has `(healthy)` after it. In the `PORTS` column, an entry with an arrow (`0.0.0.0:8000-8002->8000-8002/tcp`) is published on your machine, and only `proxy` and `shortly-dashboard` have one. An entry without an arrow (`8080/tcp`) is only reachable inside the network.

Notice the order of the times: `admin-api` and `redirect-api` are younger than the rest. They waited for `migrations`, which waited for `sql` to become healthy. That is `depends_on` at work.

### The images

```powershell
docker images web
```

The same image ID appears under more than one tag: a tag that is a long hash, which Aspire used while building, and `web:aspire-deploy-<date and time>`, the tag from step 3. Open `Shortly.AppHost/aspire-output/.env.Production` and find `WEB_IMAGE=`: it holds that second name. This is how the Compose file's `image: "${WEB_IMAGE}"` gets its value.

Now one of the .NET images, for which you wrote no Dockerfile:

```powershell
docker history admin-api:latest
```

`latest` is the tag an image gets when a build names no other. `aspire deploy` also moves the `latest` tag of each image it builds to the new build, so `admin-api:latest` is always the most recent one. The deployment doesn't depend on it: `.env.Production` names the `aspire-deploy-…` tag, which stays on the image it was given to. Keep in mind that names such as `admin-api` and `web` are not unique to Shortly. If another project on the same machine builds images with these names, `latest` points to whichever was built last.

The top layer says `.NET SDK Container Tooling, version 11.0.100…` in the `CREATED BY` column. That layer is your published application. Everything below it is Microsoft's ASP.NET Core runtime image, `mcr.microsoft.com/dotnet/aspnet:11.0`. The SDK did what your multi-stage Dockerfile does for Angular: build with the full toolset on one side, and put only the output on a small runtime image.

> **Note:** `.env.Production` is now on your disk with real passwords in it. `git status --short` should not list anything under `aspire-output`. If it does, go back to 11.6.

## 11.11 Use the deployed app

Keycloak in production mode needs up to a minute after `Up` before it answers: it creates its database tables and imports the realm. Ask until the realm is there:

```powershell
curl.exe -s -o NUL -w "%{http_code}`n" https://localhost:8002/realms/shortly
```

`502` or `503` means that Keycloak is still starting. Repeat the command until it prints `200`.

### In the browser

Open `https://localhost:8000`.

The app loads from the `web` container, reads `/config.json`, sees that you are not signed in, and sends you to Keycloak. Look at the address bar: you are on `https://localhost:8002/realms/shortly/protocol/openid-connect/auth?…`. That is the `auth-url`, through the proxy. The page shows the realm's display name in capitals, **SHORTLY**, above **Sign in to your account**, with the fields **Username or email** and **Password** and the **Sign In** button. It looks exactly like the development sign-in page from [module 10](10-angular-frontend.md). Only the address tells you that this is the deployment's Keycloak.

![Keycloak's sign-in page for the Shortly realm, reached through the proxy on port 8002](images/m11-keycloak-sign-in.png)

Sign in as `alice` with the password `alice`. You land on `https://localhost:8000/links`. The header says **Signed in as alice**, and under **My links** the page says **No links yet.**

The list is empty although alice had links in development, and alice exists although you never created her here. Both follow from the fact that the deployment is a separate environment. It has its own SQL Server volume, so there are no links. It has its own Keycloak, which imported `shortly-realm.json` on its first start, so the realm and the users alice and bob are there.

Create a link: click **New link**, enter `https://aspire.dev` as **Target URL** and `aspire-docs` as **Custom alias (optional)**, and click **Save**. The list shows the short link `https://localhost:8001/aspire-docs` with `0` in the **Clicks** column. The address starts with the `short-url` parameter: the app got it from `/config.json`.

![The deployed Shortly app with one link whose short URL is on port 8001](images/m11-deployed-app.png)

Click the short link. A new tab opens `https://aspire.dev`: the request went to the proxy on port 8001, on to the Redirect API, and came back as a redirect.

### Where the app's settings come from

```powershell
curl.exe -s https://localhost:8000/config.json
```

Expected:

```json
{"authority":"https://localhost:8002/realms/shortly","clientId":"shortly-web","shortUrlBase":"https://localhost:8001"}
```

These are not the values in `shortly-web/public/config.json`. nginx in the `web` container produced them from the environment variables `KEYCLOAK_AUTHORITY` and `SHORT_URL_BASE`, which the AppHost built from the parameters `auth-url` and `short-url`.

The proxy's configuration was filled in the same way. Print the lines that nginx's `envsubst` step produced inside the running container:

```powershell
./compose.ps1 exec proxy cat /etc/nginx/conf.d/default.conf | Select-String 'set \$'
```

`docker compose exec <service> <command>` runs a command in a service's container, like the `docker exec` you used in module 2. Expected:

```text
        set $admin_api http://admin-api:8080;
        set $web http://web:8080;
        set $redirect_api http://redirect-api:8080;
        set $keycloak http://keycloak:8080;
```

Where your template says `${ADMIN_API_URL}`, the running container has `http://admin-api:8080`: a service name on the Compose network.

### The API behind the proxy

```powershell
curl.exe -s -o NUL -w "%{http_code}`n" https://localhost:8000/api/links
```

Expected: `401`. The proxy forwarded `/api/links` to the Admin API, and the Admin API refuses a request without a token, as in [module 9](09-secure-the-admin-api.md). In the browser the same call succeeds, because the app sends alice's token. That token was issued by `https://localhost:8002/realms/shortly`, and the Admin API accepted it. The next two commands show why that works.

### The issuer, from outside and from inside

Ask Keycloak for its discovery document the way the browser does, through the proxy:

```powershell
Invoke-RestMethod https://localhost:8002/realms/shortly/.well-known/openid-configuration | Select-Object issuer, jwks_uri | Format-List
```

```text
issuer   : https://localhost:8002/realms/shortly
jwks_uri : https://localhost:8002/realms/shortly/protocol/openid-connect/certs
```

Now ask the way the Admin API does, from inside the Compose network at `http://keycloak:8080`. The `proxy` container has the small download tool `wget`, so run the request from there:

```powershell
./compose.ps1 exec proxy wget -qO- http://keycloak:8080/realms/shortly/.well-known/openid-configuration | ConvertFrom-Json | Select-Object issuer, jwks_uri | Format-List
```

```text
issuer   : https://localhost:8002/realms/shortly
jwks_uri : http://keycloak:8080/realms/shortly/protocol/openid-connect/certs
```

> **✅ Checkpoint:** `issuer` is `https://localhost:8002/realms/shortly` in **both** answers. `jwks_uri` starts with `https://localhost:8002` in the first answer and with `http://keycloak:8080` in the second.

This is the picture from the Concepts section, in real output:

- The issuer is the same from both sides (`KC_HOSTNAME`). The token in the browser says `iss = https://localhost:8002/realms/shortly`, the discovery document the Admin API reads says the same, so issuer validation passes.
- The address of the signing keys depends on who asks (`KC_HOSTNAME_BACKCHANNEL_DYNAMIC`). The Admin API is told to fetch them from `http://keycloak:8080`, which it can reach. If Keycloak had answered `https://localhost:8002/…` there, the Admin API would have looked for the keys inside its own container and every API call would have failed.

### Keycloak's admin console (optional)

The admin console of this Keycloak is at `https://localhost:8002/admin`. The user name and the generated password are in the environment file:

```powershell
Select-String Shortly.AppHost/aspire-output/.env.Production -Pattern '^KEYCLOAK_(ADMIN|PASSWORD)='
```

Sign in with those two values and switch to the `shortly` realm as you did in [module 8](08-oauth-oidc-and-keycloak.md). Under **Clients** → **shortly-web**, the field **Valid redirect URIs** contains `https://localhost:8000/*`: the realm import replaced `${SHORTLY_APP_URL}` with the `app-url` parameter. Sign out of the admin console when you are done.

## 11.12 Scale the Redirect API

Every click on a short link goes through the Redirect API, so it is the part of Shortly that has to handle the most traffic. It is also easy to scale, because you built it without any state of its own: the cache is in Redis (module 6), and clicks are written to a Redis Stream (module 7). Any replica can answer any request.

The Compose file describes one `redirect-api` container. `--scale` overrides that number:

```powershell
./compose.ps1 up -d --scale redirect-api=3
```

`up` brings the project to the state the Compose file describes, and `-d` returns to the prompt instead of following the logs. Compose reports that the existing containers are `Running`, creates `…-redirect-api-2` and `…-redirect-api-3`, and starts them. It also starts `migrations` once more, because the new replicas depend on it. It finds nothing to migrate and exits.

```powershell
./compose.ps1 ps redirect-api --format 'table {{.Name}}\t{{.Status}}'
```

```text
NAME                                     STATUS
aspire-shortly-d3800734-redirect-api-1   Up 51 seconds
aspire-shortly-d3800734-redirect-api-2   Up 1 second
aspire-shortly-d3800734-redirect-api-3   Up Less than a second
```

Your project name has a different hash. Here you see the naming rule from the Concepts section: project, service, replica number.

### How the proxy finds the replicas

Ask Docker's DNS server for `redirect-api`, from inside the proxy container:

```powershell
./compose.ps1 exec proxy nslookup redirect-api
```

The answer comes from the server `127.0.0.11`, the address in the proxy's `resolver` line, and it contains **three** addresses, one per replica. These are the lines that matter:

```text
Name:	redirect-api
Address: 172.22.0.9
Name:	redirect-api
Address: 172.22.0.11
Name:	redirect-api
Address: 172.22.0.12
```

Around them `nslookup` prints the lines `Server:` and `Address:` for the DNS server, and the heading `Non-authoritative answer:` twice, one of them with nothing below it. That is normal. Your addresses differ. The proxy does this same lookup at most every 10 seconds and spreads the requests over the addresses it gets. You didn't restart or reconfigure the proxy.

### Send requests and see who answers

One request first:

```powershell
curl.exe -s -o NUL -w "%{http_code} %{redirect_url}`n" https://localhost:8001/aspire-docs
```

Expected: `302 https://aspire.dev/`. Then thirty more, counting the status codes:

```powershell
1..30 | ForEach-Object { curl.exe -s -o NUL -w "%{http_code}`n" https://localhost:8001/aspire-docs } | Group-Object | Select-Object Count, Name
```

Expected: one row with `Count` 30 and `Name` 302.

The proxy wrote one access log line per request, ending with the address of the replica that answered. That is the `upstreamlog` format from 11.5. Look at the last lines:

```powershell
./compose.ps1 logs --no-log-prefix proxy | Select-String 'upstream=' | Select-Object -Last 5
```

```text
172.22.0.1 "GET /aspire-docs HTTP/1.1" 302 upstream=172.22.0.11:8080
172.22.0.1 "GET /aspire-docs HTTP/1.1" 302 upstream=172.22.0.12:8080
172.22.0.1 "GET /aspire-docs HTTP/1.1" 302 upstream=172.22.0.9:8080
```

And count the requests per replica:

```powershell
./compose.ps1 logs proxy | Select-String 'upstream=(\S+)' | ForEach-Object { $_.Matches[0].Groups[1].Value } | Group-Object | Select-Object Count, Name
```

```text
Count Name
----- ----
    8 172.22.0.11:8080
   13 172.22.0.12:8080
   10 172.22.0.9:8080
```

If the `Name` column is cut off (`172…`), the terminal window is too narrow for the table. Make it wider and run the command again.

> **✅ Checkpoint:** Three different addresses, the same ones `nslookup` printed, each with a share of the requests. The shares are not equal and yours will differ. If you see only one address, the proxy last resolved the name before the new replicas existed: wait 10 seconds and send the thirty requests again.

Now go back to the browser tab with the app on `https://localhost:8000/links` and reload it. The **Clicks** column shows the number of requests you sent: 31 from this section, plus one for each time you clicked the link in 11.11.

Three replicas each wrote clicks to the same Redis Stream, and the consumer in the Admin API counted every one of them exactly once. This is what the consumer group in [module 7](07-click-analytics.md) was for.

### The dashboard of the deployment

The dashboard container protects its page with a login token, which it prints in its log:

```powershell
./compose.ps1 logs shortly-dashboard | Select-String 'login\?t=' | Select-Object -Last 1
```

Open the `http://localhost:18888/login?t=…` address from that line in the browser. `-Last 1` matters once the container has been started more than once: it makes a new token at every start, the log keeps the old lines, and only the newest token is valid.

It is the dashboard you know, with one difference: there are only **Structured logs**, **Traces** and **Metrics**. The Overview and Console logs pages are missing, because they are fed by a running AppHost, and there is none. For the state and the console output of the containers you use `./compose.ps1 ps` and `./compose.ps1 logs <service>`.

Click **Traces**, then **redirect-api** in the list of telemetry sources on the left.

![The Traces page of the deployment's dashboard with the GET {code} traces of redirect-api](images/m11-dashboard-traces.png)

`redirect-api` is selected on the left, next to the other two telemetry sources, `admin-api` and `migrations`. The list is full of `redirect-api: GET {code}` traces, one per request you sent, and the line below it shows the total (`Showing 32 traces` in the picture). Almost all of them have `redirect-api (3)` in the **Spans** column: three spans, all from the Redirect API. Two banners may be above the list: the **Endpoint is unsecured** warning, which the note at the end of this section explains, and an invitation to give feedback about the dashboard, which you can close.

Click one of the traces with three spans. It is a cache hit, and it has the spans you know from [module 6](06-redirect-api.md) and [module 7](07-click-analytics.md): the request itself (`GET {code}`), below it `DATA redis GET` for the cache lookup, and `DATA redis XADD`, which writes the click to the stream. No SQL span: the link came from Redis. The oldest trace in the list is your first click from 11.11. It was a cache miss, so it has more spans: a SQL `SELECT` that reads the link, and a Redis `SETEX` that puts it into the cache.

![One GET {code} trace of the deployed Redirect API with its two Redis spans](images/m11-dashboard-trace-detail.png)

The header of the trace detail says `Resources 1` and `Total spans 3`, and every span has `redirect-api` in the **Resource** column.

All three replicas report under the one name `redirect-api`, because they are the same service with the same `OTEL_SERVICE_NAME`. The dashboard shows what the service did. Which replica did it is in the proxy's log.

> **Note:** The dashboard shows a warning that its telemetry endpoint is unsecured. That endpoint is only reachable inside the Compose network (`expose`, not `ports`), so only Shortly's own containers can send to it. The dashboard *page* on port 18888 is published on your machine and protected only by the login token. On a real server you would not publish it to the internet.

## 11.13 Operate the deployment

Read this section completely before you run anything. You run only the commands of the first part.

### Stop and start

`stop` stops the containers and keeps them, with their data:

```powershell
./compose.ps1 stop
```

```powershell
./compose.ps1 start
```

Watch the order in the output of `start`: `…-sql-1` goes from `Waiting` to `Healthy`, then `…-migrations-1` starts and is `Exited`, and only then do `admin-api` and the three `redirect-api` containers start. This is the case the health check in 11.8 was written for: SQL Server recovers its databases after a restart, and the migration service waits for that.

Wait until Keycloak answers again, as in 11.11:

```powershell
curl.exe -s -o NUL -w "%{http_code}`n" https://localhost:8002/realms/shortly
```

> **✅ Checkpoint:** After `start`, the command above prints `200` within about a minute, and `./compose.ps1 ps redirect-api --format 'table {{.Name}}\t{{.Status}}'` lists three containers that are `Up`. Reload `https://localhost:8000/links` in the browser: the `aspire-docs` link is still there with its clicks. The data is in the volumes, and the containers only stopped.

### Deploy a new version (for reference)

After a code change you would run:

```powershell
aspire deploy
./compose.ps1 up -d --scale redirect-api=3
```

`aspire deploy` builds the images again and gives them a new tag. Compose sees that the image names of `admin-api`, `redirect-api`, `web`, `proxy` and `migrations` changed, recreates those containers and runs `migrations` again. SQL Server, Redis, Keycloak and PostgreSQL keep running, because nothing about them changed. The second command is needed because `aspire deploy` runs `docker compose up` without `--scale`, which brings the Redirect API back to the one replica in the Compose file.

The parameter values are not decided again. Aspire reads them from the deployment state it saved on the first deploy. That matters for the passwords: the SQL Server volume was initialised with the first `sql-password`, and a newly generated one would lock every service out. The other side of this rule is that a value you change later in `appsettings.json` is ignored. To deploy with your own values, set them **before the first deploy**.

### Remove the deployment (for reference, don't run this now)

Module 12 uses this deployment again, so keep it. For later:

| Command | Removes | Keeps |
|---|---|---|
| `./compose.ps1 stop` | nothing, the containers only stop | containers, network, volumes |
| `./compose.ps1 down` | containers and network | volumes (links, clicks, Keycloak's data) |
| `./compose.ps1 down -v` | containers, network **and volumes** | nothing |

After `down` no Compose project is left, so `./compose.ps1` reports `Expected one aspire-shortly-* Compose project, found 0`. `aspire deploy` creates it again and finds the data in the volumes.

> **Note:** The Aspire CLI also has `aspire destroy`, which asks for confirmation first. With Aspire 17.0.1 it removed the containers and the network, kept the volumes, and **deleted the saved deployment state**, which includes the generated passwords. The next `aspire deploy` then generates new passwords that don't match the old volumes, and the services can't log in to their databases. To start completely from scratch, with new parameter values and new passwords, run `./compose.ps1 down -v` first and `aspire destroy` after it.

## 11.14 Development still works

The AppHost changed a lot, so check that run mode is what it was. In the `Shortly` folder:

```powershell
aspire run
```

The deployment and `aspire run` can be up at the same time. They use different ports, different containers and different volumes.

The start takes as long as usual. The development Keycloak container is persistent ([module 2](02-model-the-apphost.md)), and `aspire run` uses the container that is already there. The realm file you changed in 11.7 has no effect on it: Keycloak looks at the import file only when it starts, and it imports a realm only when that realm doesn't exist yet ([module 9](09-secure-the-admin-api.md)). So your development realm is still the one you imported in module 9, and its `shortly-web` client still has the redirect URI `http://localhost:4200/*`. The changed file would give the same result in development, because nobody sets `SHORTLY_APP_URL` there and the placeholder falls back to `http://localhost:4200`. Sign-in in development works as before, in both cases.

> **Note:** To make an existing Keycloak take a changed realm file, you delete the realm and restart Keycloak: the procedure in [section 9.4](09-secure-the-admin-api.md#94-delete-the-hand-made-realm-and-import-the-file). You don't need it here. The same rule holds if Aspire creates the Keycloak container again, for example after a restart of Docker Desktop: the realm is in the data volume, it exists, and the import skips it.

Open the dashboard from the link `aspire run` prints. The resources are the ones from module 10: `sql`, `shortlydb`, `redis`, `keycloak`, `migrations`, `admin-api`, `redirect-api` and `web` (with its helper `web-installer`). There is no `proxy`, no `keycloak-db` and nothing called `shortly`. Those belong to publish mode.

Open `http://localhost:4200`. Sign-in goes to `https://localhost:8080/realms/shortly`, the development Keycloak. After you sign in as `alice` / `alice` you see the list you left at the end of module 10: the development data.

> **✅ Checkpoint:** The development app on `http://localhost:4200` works as at the end of module 10. Sign-in happens on port 8080, not 8002, and no short link in the list starts with `https://localhost:8001`.

Stop the AppHost with Ctrl+C.

The deployment is still running, with its three Redirect API replicas. Decide now what happens to it. You have two choices, and [module 12](12-verify.md) works with both:

- **Leave it running.** Do nothing. This costs memory and CPU for eleven containers while you work on the first part of module 12, which uses only the development setup.
- **Stop it** to free those resources. The containers, the three replicas and the data are kept:

  ```powershell
  ./compose.ps1 stop
  ```

Don't remove the deployment with `down`. Module 12 uses it for the load test, and section 12.11 begins with `./compose.ps1 up -d --scale redirect-api=3`. That command starts stopped containers and leaves running ones alone, so you don't have to remember which choice you made here.

> **✅ Checkpoint:** The module ends in this state: the AppHost is stopped, and `docker compose ls -a` lists one project whose name starts with `aspire-shortly-`. Its status contains `running` if you left the deployment running, and only `exited` if you stopped it.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `aspire publish` or `aspire deploy` fails with `MSB3027` or `MSB3021: Could not copy … Shortly.AppHost.exe` | The AppHost is still running under `aspire run` and its `.exe` is locked. Stop it with Ctrl+C and run the command again. |
| `aspire deploy` fails with `Bind for 0.0.0.0:8000 failed: port is already allocated` | Another program uses 8000, 8001, 8002 or 18888 (11.1). A plain `docker compose up` in the output folder also causes this: it starts a second copy under another project name. Always use `./compose.ps1`. |
| `./compose.ps1` fails with `cannot be loaded because running scripts is disabled on this system` | PowerShell's execution policy blocks scripts. Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once. |
| `./compose.ps1` says `Expected one aspire-shortly-* Compose project, found 0` | There is no deployment (never deployed, or removed with `down`). Run `aspire deploy`. |
| `docker compose up` fails with `pull access denied for admin-api` | The images named in `.env.Production` don't exist: they were built by a different run than the one that wrote the file. Run `aspire deploy`, which builds, tags and writes in one run. `aspire publish` alone builds nothing. |
| The `build-web` step fails in `npm ci` | `shortly-web/.dockerignore` is missing or misspelled, so your local `node_modules` was sent into the build. Or `package-lock.json` doesn't match `package.json`: run `npm install` in `shortly-web` and deploy again. |
| `proxy` is `Restarting` or `Exited`, and `./compose.ps1 logs proxy` says `cannot load certificate "/etc/nginx/certs/localhost.pem"` | The certificate files are missing. Do 11.6, then `./compose.ps1 restart proxy`. |
| The browser warns about the certificate on `https://localhost:8000` | The development certificate isn't trusted. Run `dotnet dev-certs https --trust`, export it again (the second command in 11.6) and run `./compose.ps1 restart proxy`. |
| `502 Bad Gateway`, or `503` on port 8002, shortly after `aspire deploy` or `start` | The service behind the proxy is still starting. Keycloak needs up to a minute. Wait and retry, or look at `./compose.ps1 logs <service>`. |
| Keycloak shows **Invalid parameter: redirect_uri** | The realm was imported with another app URL, or 11.7 was not done before the first deploy. The import skips a realm that exists. Remove the deployment's data with `./compose.ps1 down -v` and run `aspire deploy` again, or correct **Valid redirect URIs** of the `shortly-web` client in the admin console (11.11). |
| Sign-in shows **Cookie not found. Please make sure cookies are enabled in your browser.** | Keycloak's cookies are `Secure` and need HTTPS from the browser's point of view. Open the app with `https://`, and check that `KC_PROXY_HEADERS` is `xforwarded` in `AppHost.cs` and that the proxy template has the `X-Forwarded-Proto` line. |
| Every `/api/` call returns `401`, also from the app after sign-in, and the response header `WWW-Authenticate` says `The issuer '…' is invalid` | The issuer in the token is not the issuer in the discovery document the Admin API read. Run the two commands under "The issuer, from outside and from inside" in 11.11 and compare with the expected output. `KC_HOSTNAME` must be the `auth-url` parameter and `KC_HOSTNAME_BACKCHANNEL_DYNAMIC` must be `true`. |
| `./compose.ps1 start` fails with `service "migrations" didn't complete successfully: exit 1`, and `./compose.ps1 logs migrations` contains `Error Number:1801` | The migration service connected while SQL Server was still recovering `shortlydb`. The health check on `sql` or the `service_healthy` condition on `migrations` is missing in `AppHost.cs` (11.8). Fix it and run `aspire deploy`. |
| `upstream sent too big header` in `./compose.ps1 logs proxy` | The `proxy_buffer` lines are missing in the server block for port 8002 (11.5). |
| All short-link requests go to one replica | The proxy resolved `redirect-api` before the other replicas existed, and fewer than 10 seconds have passed. Or a `proxy_pass` line names the host directly instead of using a variable, so nginx resolved it only once at start. |
| Services can't log in to SQL Server or Redis after you removed and redeployed | The volumes hold data that was created with other passwords than the ones in `.env.Production` (see the note about `aspire destroy` in 11.13). Remove the volumes with `./compose.ps1 down -v` and run `aspire deploy`. |
| A value changed in `appsettings.json` doesn't reach `.env.Production` | Aspire uses the values saved in the deployment state on the first deploy (11.13). To start over, run `./compose.ps1 down -v`, then `aspire destroy`, then `aspire deploy`. This deletes the deployment's data. |

## Recap

You deployed Shortly as ten containers with Docker Compose, without writing a Compose file.

What you built:

- A multi-stage `Dockerfile` that builds the Angular app with Node.js and ships it in an nginx image without Node.js, configured at start through an `envsubst` template.
- A reverse proxy image with one HTTPS port per public URL. The development certificate is mounted into it, not built in.
- A realm file that serves development and deployment through `${SHORTLY_APP_URL:…}`.
- An AppHost with a Docker Compose environment, a run-mode branch (the dev server) and a publish-mode branch (nginx images, PostgreSQL for Keycloak, production settings, adjusted Compose services).
- A running deployment with the Redirect API scaled to three replicas.

What you learned:

- **Docker:** a Dockerfile is a list of instructions, each producing a layer. The build cache reuses layers until the first change, so the order of instructions matters. Multi-stage builds keep build tools out of the final image. `.dockerignore` keeps unwanted files out of the build. .NET projects become images through the SDK, without a Dockerfile.
- **Compose:** services, images, environment variables with `${…}` substitution from an environment file, `ports` (published on the host) versus `expose` (network only), `depends_on` with three conditions, health checks, named volumes versus bind mounts, and a network on which service names are DNS names.
- **Aspire:** the AppHost runs in run mode or publish mode. `aspire publish` writes the files. `aspire deploy` also decides parameter values, builds and tags images and starts the Compose project. Parameters come from configuration, secrets are generated and saved in the deployment state, and `PublishAsDockerComposeService` adjusts single services.
- **OAuth/OIDC and Keycloak:** behind a proxy, the issuer must be the public URL while the API fetches the signing keys over the internal network. `KC_HOSTNAME`, `KC_HOSTNAME_BACKCHANNEL_DYNAMIC` and `KC_PROXY_HEADERS` do that. Production mode needs a real database.

## Check your understanding

1. The `web` image is about 69 MB, although building the Angular app needs Node.js and a large `node_modules` folder. Where did those go?

   <details><summary>Answer</summary>

   They only ever existed in the first stage of the Dockerfile (`FROM node:24-alpine AS build`). The final image starts from the second `FROM nginx:1.30-alpine` and receives only the build output through `COPY --from=build`. Stages other than the last are not part of the image.

   </details>

2. You change one line in a TypeScript file and build the `web` image again. Which instructions of the build stage run again and which come from the cache? Why are `package.json` and `package-lock.json` copied separately?

   <details><summary>Answer</summary>

   `COPY package.json package-lock.json ./` and `RUN npm ci` come from the cache, because those two files didn't change. `COPY . .` sees changed content, so it runs again, and so does everything after it: `RUN npx ng build` and the `COPY --from=build` in the second stage. If the dependency files were copied together with the source, every source change would invalidate the layer before `npm ci` and reinstall all packages.

   </details>

3. In the generated Compose file, `sql` has `expose: "1433"` and `proxy` has `ports: "8000:8000"`. What is the difference, and how does `admin-api` reach SQL Server?

   <details><summary>Answer</summary>

   `ports` publishes a container port on the host, so your browser can reach the proxy on `localhost:8000`. `expose` publishes nothing on the host: SQL Server is reachable only from other containers on the same Compose network. `admin-api` is on that network and uses the service name as host name: its connection string says `Server=sql,1433`, and Docker's DNS resolves `sql` to the container's address.

   </details>

4. A token from the deployed Keycloak has `iss = https://localhost:8002/realms/shortly`. The Admin API can only reach Keycloak at `http://keycloak:8080`. Why does it still accept the token?

   <details><summary>Answer</summary>

   The Admin API downloads the discovery document from `http://keycloak:8080/realms/shortly/.well-known/openid-configuration`. Because `KC_HOSTNAME` is the public URL, the `issuer` in that document is `https://localhost:8002/realms/shortly`, equal to `iss` in the token. Because `KC_HOSTNAME_BACKCHANNEL_DYNAMIC` is `true`, the `jwks_uri` in the same document is `http://keycloak:8080/…`, which the Admin API can reach to download the signing keys and check the signature.

   </details>

5. What is the difference between `aspire publish` and `aspire deploy`, and why must `.env.Production` not be committed?

   <details><summary>Answer</summary>

   `aspire publish` only writes `docker-compose.yaml` and an `.env` file with empty values. It builds no images and starts nothing. `aspire deploy` reads and generates the parameter values, builds and tags the images, writes `.env.Production` with all values, and runs `docker compose up`. `.env.Production` contains the generated passwords for SQL Server, Redis, Keycloak's admin user and PostgreSQL in clear text. Anything committed is copied to every clone of the repository.

   </details>

6. After `./compose.ps1 up -d --scale redirect-api=3` you never touched the proxy. How did it learn about the two new replicas?

   <details><summary>Answer</summary>

   The proxy's configuration puts the address in a variable (`set $redirect_api …; proxy_pass $redirect_api;`) and names Docker's DNS server in `resolver 127.0.0.11 valid=10s`. nginx therefore resolves `redirect-api` while it handles requests and repeats the lookup every 10 seconds. Docker's DNS answers with the addresses of all replicas of the service, and nginx spreads the requests over them.

   </details>

## Commit

In the `Shortly` folder:

```powershell
git add .gitignore compose.ps1 Shortly.AppHost Shortly.Proxy shortly-web
git status
```

`git status` lists eleven files under "Changes to be committed":

- modified: `.gitignore`, `Shortly.AppHost/AppHost.cs`, `Shortly.AppHost/Realms/shortly-realm.json`, `Shortly.AppHost/Shortly.AppHost.csproj`, `Shortly.AppHost/appsettings.json`
- new: `compose.ps1`, `Shortly.Proxy/Dockerfile`, `Shortly.Proxy/default.conf.template`, `shortly-web/.dockerignore`, `shortly-web/Dockerfile`, `shortly-web/nginx/default.conf.template`

Nothing under `Shortly.AppHost/aspire-output` and nothing under `Shortly.Proxy/certs` may be in the list. If one of them is, run `git reset`, repair `.gitignore` (11.6) and start this section again.

```powershell
git commit -m "Deploy with Docker Compose: nginx images, reverse proxy, Keycloak in production mode, scaled Redirect API"
```

---

Next: [Module 12: Verify](12-verify.md)
