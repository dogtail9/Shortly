# Module 10: Angular frontend

> **Time:** about 120 minutes · **You need:** Module 9 finished

Until now you have signed in to Shortly with hand-made requests and pasted tokens into `.http` files. In this module Shortly gets a real user interface: a single-page application (SPA) that signs the user in at Keycloak, keeps the tokens, and calls the Admin API with them.

Angular is the tool, not the topic. You get every Angular file complete, with a short explanation. The time goes into what the course is about: how a browser app runs the authorization code flow with PKCE, how its settings must line up with the Keycloak client, and how Aspire runs and wires a JavaScript app.

## What you'll learn

- How a browser app runs the authorization code flow with PKCE, step by step, and how each step matches what you did by hand in [Module 8](08-oauth-oidc-and-keycloak.md)
- Why a SPA is a public client, where its tokens live, and what that costs
- What a route guard and an HTTP interceptor do, and why neither of them is the security boundary
- Which Keycloak client settings must match which setting in the app, and which error you get for each mismatch
- How Aspire runs a JavaScript app: `AddJavaScriptApp`, a fixed port, and the environment variables the dev proxy uses to find the Admin API
- How to follow one click in the browser through the Network tab and into a trace in the Aspire dashboard

## Where you are

You have the solution from Module 9: the `shortly` realm is imported from `Shortly.AppHost/Realms/shortly-realm.json`, the Admin API only accepts access tokens with the audience `shortly-api`, and `shortly-web` is still the empty Angular app that `ng new` created in [Module 1](01-scaffold-the-solution.md).

If the AppHost is still running, stop it now with `Ctrl+C` in the terminal where `aspire run` runs. You are going to change `AppHost.cs`.

Run these three commands in the `Shortly` folder:

```powershell
Select-String -Path Shortly.AppHost/AppHost.cs -Pattern 'WithHttpEndpoint'
Select-String -Path Shortly.AppHost/Realms/shortly-realm.json -Pattern '"clientId"'
Get-NetTCPConnection -LocalPort 4200 -State Listen -ErrorAction SilentlyContinue
```

You should see:

- one line from `AppHost.cs`: `.WithHttpEndpoint(targetPort: 4200)`
- two lines from the realm file: `"clientId": "shortly-web"` and `"clientId": "shortly-api"`
- **no output** from the third command: nothing listens on port 4200. If there is output, a dev server (`ng serve`) is still running somewhere. Stop it before you continue.

## Concepts

### The picture

```text
                       ┌──────────────────────────── your browser ────────────────────────────┐
                       │  Shortly SPA (JavaScript, loaded from http://localhost:4200)         │
                       │  tokens in sessionStorage                                            │
                       └───┬──────────────────────────┬───────────────────────────────┬───────┘
                           │ 1. page, scripts,        │ 2. sign-in: code flow + PKCE  │ 4. short links
                           │    /config.json          │    (redirects and POST /token)│    (plain links)
                           │ 3. /api/... + Bearer     │                               │
                           ▼                          ▼                               ▼
              ┌─────────────────────────┐   ┌───────────────────────────────┐   ┌──────────────┐
              │ web: ng serve :4200     │   │ keycloak :8080                │   │ redirect-api │
              │ (started by Aspire)     │   │ realm shortly                 │   └──────────────┘
              │  /api/* ──dev proxy──┐  │   │ client shortly-web (public)   │
              └──────────────────────┼──┘   └───────────────────────────────┘
                                     ▼                        ▲
                              ┌────────────┐   signing keys   │
                              │ admin-api  │──────────────────┘
                              │ validates  │   (JWKS, Module 9)
                              │ the token  │
                              └────────────┘
```

Three things in this picture are new:

1. **The SPA talks to Keycloak directly.** The browser is redirected to Keycloak to sign in, and the SPA itself sends the token request. No server of yours sits in between.
2. **The SPA never calls the Admin API directly.** It calls `/api/...` on its own address, `http://localhost:4200`. The dev server forwards those calls to the Admin API. This forwarding is the **dev proxy**.
3. **Aspire starts the dev server** and tells it where the Admin API is.

### A SPA is a public client

In Module 8 you learned the difference between a confidential client (it can keep a secret) and a public client (it cannot). A SPA is the textbook public client: all of its code is downloaded to the browser, and anyone can read it with the developer tools. A client secret in that code would not be a secret.

That is why the `shortly-web` client has **Client authentication** set to **Off**, and why **PKCE** is required for it. PKCE does the job a secret cannot do here. The app that starts the sign-in invents a random code verifier and sends only its hash (the code challenge). To exchange the authorization code for tokens, the app must present the verifier. Someone who steals the code from the redirect URL has no verifier and gets nothing.

### The flow you did by hand, now done by a library

You will not write the flow yourself. The library [`angular-auth-oidc-client`](https://www.npmjs.com/package/angular-auth-oidc-client) does it. It is certified by the OpenID Foundation, and it supports the code flow with PKCE, refresh tokens, a route guard and an HTTP interceptor. PKCE, token validation and renewal are easy to get subtly wrong, so in real projects you use a maintained library too.

It does exactly what you did by hand in Module 8:

| By hand (Module 8) | What the library does | What you will see in the browser's Network tab |
|---|---|---|
| Read the discovery document to find the endpoints | Downloads `<authority>/.well-known/openid-configuration` when the app starts | `openid-configuration` |
| Make a code verifier and its S256 code challenge | Generates a random verifier, keeps it in the browser's storage, and computes the challenge. It also generates `state` and `nonce` (see the note below) | `code_challenge=…` in the next request |
| Open the authorization endpoint in the browser | Redirects the whole page to Keycloak's authorization endpoint | `auth?client_id=shortly-web&…` |
| Sign in on Keycloak's page | Nothing. The page belongs to Keycloak, and the app never sees the password | `authenticate?…` (the sign-in form posted to Keycloak) |
| Copy the `code` from the address Keycloak redirects to | The app starts again on `http://localhost:4200/?…&code=…`, reads the code from the address and checks `state` | `?state=…&code=…` |
| Send the code and the verifier to the token endpoint | Sends `POST …/token` with `grant_type=authorization_code`, the code and the `code_verifier`. No client secret | `token` |
| Decode the tokens and look at the claims | Validates the ID token: signature (with the keys from the JWKS endpoint), issuer, audience, `nonce`, expiry. Then asks the userinfo endpoint for the profile | `certs`, `userinfo` |
| Paste the access token into the `.http` file | An HTTP interceptor adds `Authorization: Bearer <access token>` to every request to `/api/` | `links?take=200` |
| The token expired after 5 minutes: do it all again | Uses the refresh token to get a new access token 30 seconds before the old one expires | `token` (with `grant_type=refresh_token`) |
| (not done) | Sign-out: revokes the tokens and ends the Keycloak session | `revoke`, `logout?…` |

> **Note:** `state` and `nonce` are two more random values. The app sends `state` with the authorization request and Keycloak returns it unchanged with the code. If the values differ, the response does not belong to a sign-in this browser started, and the library rejects it. Keycloak copies `nonce` into the ID token, which ties the token to this sign-in in the same way.

### Where the tokens live

A browser app has to keep its tokens somewhere. There are three places, and none is perfect:

| Place | Survives a page reload | Survives closing the tab | Who can read it |
|---|---|---|---|
| A JavaScript variable (memory) | No | No | Scripts running in the page |
| `sessionStorage` | Yes | No (one store per tab) | Scripts running in the page |
| `localStorage` | Yes | Yes (shared by all tabs) | Scripts running in the page |

The library uses `sessionStorage` by default, and Shortly keeps that default: a reload doesn't sign you out, and closing the tab removes the tokens.

The last column is the weakness of every SPA that handles tokens itself. If an attacker manages to run a script in your page (cross-site scripting, XSS, for example through a compromised npm package), that script can read the tokens and use them from anywhere. Shortly limits the damage in four ways:

- The access token lives for 5 minutes (`accessTokenLifespan` in the realm).
- The refresh token stops working when the Keycloak session ends, at the latest after 30 idle minutes (`ssoSessionIdleTimeout`).
- Sign-out revokes the tokens at Keycloak.
- The app attaches the access token only to calls to the Admin API. No other site ever receives it.

> **Note:** Applications with higher security demands keep tokens out of the browser altogether. A small server-side component signs in, stores the tokens and gives the browser only a session cookie. This is called the backend-for-frontend (BFF) pattern. It is outside the scope of this course, but now you know what it solves.

### Route guard and interceptor

Two small pieces connect sign-in to the rest of the app:

- A **route guard** runs before the Angular router shows a page. Shortly's guard asks: is the user signed in? If not, it starts the sign-in. If so, the page is shown.
- An **HTTP interceptor** runs for every request the app sends. Shortly's interceptor adds the `Authorization` header when the URL starts with `/api/`, and leaves all other requests alone. It is the browser version of a `DelegatingHandler` in .NET.

Neither of them protects data. They run in the browser, where the user controls the code. The guard only spares a signed-out user from looking at an empty page. The protection is the token validation in the Admin API that you built in [Module 9](09-secure-the-admin-api.md): without a valid token for the audience `shortly-api`, the API answers `401`, whatever the JavaScript does.

### The dev proxy and the same-origin rule

An **origin** is scheme + host + port, for example `http://localhost:4200`. A browser lets scripts from one origin read responses from another origin only if that other server allows it with CORS headers (cross-origin resource sharing).

The app has two kinds of calls:

- **To the Admin API.** The app calls `/api/links` on its own origin, and the dev server forwards the call. For the browser this is a same-origin request, so the Admin API needs no CORS configuration, and the app needs no API address.
- **To Keycloak.** The token request goes from `http://localhost:4200` straight to `https://localhost:8080`. That is cross-origin, so Keycloak must allow it. This is what the client setting **Web origins** is for.

### Angular in two minutes

You only need these words to follow along:

| Angular | What it is | Closest thing you know from ASP.NET Core |
|---|---|---|
| Component | A class plus an HTML template. One piece of the screen | A Razor page or view |
| Template | HTML with `{{ value }}` for output and `@if` / `@for` for logic | Razor syntax |
| Service | A class that Angular creates once and hands to whoever asks for it with `inject(...)` | A singleton in dependency injection |
| `app.config.ts` | The list of providers: what is registered at startup | `builder.Services…` in `Program.cs` |
| Router and routes | Map a URL path to a component, without loading a new page from the server | Endpoint routing |
| `HttpClient` | Sends HTTP requests. It returns an `Observable`; `.subscribe(...)` starts the request and receives the result | `HttpClient` with `await` |
| Signal | A value the screen follows: change it with `.set(...)` and the template updates | — |

## 10.1 Install the OIDC library

Add the library to the Angular project. Start in the `Shortly` folder. The commands change to the `shortly-web` folder, install the library and change back:

```powershell
cd shortly-web
npm install angular-auth-oidc-client@22.0.3 --save-exact
cd ..
```

`--save-exact` writes the version as `"22.0.3"` instead of `"^22.0.3"`, so a later `npm install` cannot pick a newer version.

**✅ Checkpoint:** the output contains `added 2 packages`, and `shortly-web/package.json` has this line under `dependencies`:

```json
    "angular-auth-oidc-client": "22.0.3",
```

> **Note:** Lines that start with `npm warn install-scripts` are harmless. npm 11 does not run install scripts of dependencies unless you approve them, and the Angular tools work without them.

## 10.2 The dev proxy

The browser will call `/api/...` on `http://localhost:4200`. Now you tell the dev server to forward those calls to the Admin API.

The dev server needs a fallback address for when it runs without Aspire. Your Admin API's ports are your own (`dotnet new` chose them in Module 1), so look yours up. In the `Shortly` folder:

```powershell
(Get-Content Shortly.Admin.Api/Properties/launchSettings.json | ConvertFrom-Json).profiles.https.applicationUrl
```

The output looks like `https://localhost:7207;http://localhost:5053`, with your ports. You need the first part, the `https` address.

Create `shortly-web/proxy.conf.mjs` (next to `angular.json`, not in `src`). Replace `https://localhost:<admin-api-https-port>` with the `https` address you just looked up, for example `https://localhost:7207`:

```javascript
// Dev-server proxy: the browser calls /api/... on http://localhost:4200, and ng serve
// forwards the call to the Admin API. Aspire injects the Admin API's URLs into this
// process because of WithReference(adminApi) in the AppHost.
const target =
  process.env['ADMIN_API_HTTPS'] ??
  process.env['services__admin-api__https__0'] ??
  'https://localhost:<admin-api-https-port>'; // the Admin API's launchSettings.json, when ng serve runs without Aspire

console.log(`[proxy] /api -> ${target}`);

export default {
  '/api': {
    target,
    // The Admin API uses the ASP.NET Core development certificate, which Node.js doesn't trust.
    secure: false,
    changeOrigin: true,
  },
};
```

What the file does, line by line:

| Part | Why |
|---|---|
| `process.env['ADMIN_API_HTTPS']` | The dev server is a Node.js process, and `process.env` holds its environment variables. In Module 2 you wrote `.WithReference(adminApi)` on the `web` resource. Because of that line, Aspire starts the dev server with the Admin API's addresses in environment variables. The name is the resource name in upper case with `-` replaced by `_`, plus the endpoint name: `ADMIN_API_HTTPS` and `ADMIN_API_HTTP`. |
| `process.env['services__admin-api__https__0']` | The same address in the format that .NET service discovery reads (`services:admin-api:https:0`, Module 2). Aspire sets both. The file checks it as a second choice. |
| The fallback address | Only used when you start `ng serve` yourself, without Aspire. Under Aspire the environment variable wins. |
| The `https` address, not `http` | The Admin API redirects `http` to `https` (`UseHttpsRedirection`), and a redirect would send the browser away from the proxy. |
| `secure: false` | The Admin API uses the ASP.NET Core development certificate. `secure: false` tells the proxy not to verify it. This only affects the hop from the dev server to the Admin API, both on your machine. Development only: in Module 11 nginx replaces the dev server. |
| `changeOrigin: true` | Sends the Admin API's own host name in the `Host` header instead of `localhost:4200`. |
| `console.log(...)` | Prints the chosen address when the dev server starts. You will look for this line in the Aspire dashboard in 10.12. |

Now tell `ng serve` to use the file. Open `shortly-web/angular.json` and find the `"serve"` section. It ends with this line (it is the only line in the file with this exact text):

```json
          "defaultConfiguration": "development"
```

Replace that one line with:

```json
          "defaultConfiguration": "development",
          "options": {
            "port": 4200,
            "proxyConfig": "proxy.conf.mjs"
          }
```

The complete `"serve"` section is now:

```json
        "serve": {
          "builder": "@angular/build:dev-server",
          "configurations": {
            "production": {
              "buildTarget": "shortly-web:build:production"
            },
            "development": {
              "buildTarget": "shortly-web:build:development"
            }
          },
          "defaultConfiguration": "development",
          "options": {
            "port": 4200,
            "proxyConfig": "proxy.conf.mjs"
          }
        },
```

`"port": 4200` is `ng serve`'s default, but writing it down changes one thing. If the port is taken, the dev server now stops with an error instead of quietly choosing another port. The next step explains why a different port would break sign-in.

**✅ Checkpoint:** in the `Shortly` folder, this prints `True` (the file is still valid JSON and has the new setting):

```powershell
(Get-Content shortly-web/angular.json | ConvertFrom-Json).projects.'shortly-web'.architect.serve.options.proxyConfig -eq 'proxy.conf.mjs'
```

## 10.3 AppHost: a fixed port for the web app

In Module 2 you registered the Angular app like this:

```csharp
builder.AddJavaScriptApp("web", "../shortly-web", "start")
    .WithHttpEndpoint(targetPort: 4200)
```

`AddJavaScriptApp` runs `npm run start` (which is `ng serve`) in the `shortly-web` folder, after a helper resource called `web-installer` has run `npm install`. With `targetPort: 4200` alone, Aspire put its own proxy in front of the dev server on a **random** port, and the dashboard showed an address such as `http://localhost:51234`.

That was fine for a welcome page. It is not fine for sign-in. The `shortly-web` client in Keycloak has exactly one allowed address:

```json
      "redirectUris": [ "http://localhost:4200/*" ],
```

Keycloak sends an authorization code only to an address on that list. This is a security feature: if any address were accepted, an attacker could craft a sign-in link that delivers the code to a site of theirs. The list has to be known in advance, so the app must run on a known address.

Open `Shortly.AppHost/AppHost.cs`, find this line near the end of the file:

```csharp
    .WithHttpEndpoint(targetPort: 4200)
```

and replace it with:

```csharp
    .WithHttpEndpoint(port: 4200, isProxied: false) // fixed: Keycloak redirects back to http://localhost:4200 (module 8)
```

The Angular block now reads:

```csharp
builder.AddJavaScriptApp("web", "../shortly-web", "start")
    .WithHttpEndpoint(port: 4200, isProxied: false) // fixed: Keycloak redirects back to http://localhost:4200 (module 8)
    .WithReference(adminApi)
    .WaitFor(adminApi)
    .WithExternalHttpEndpoints();
```

| Argument | Meaning |
|---|---|
| `port: 4200` | The address the outside world uses is `http://localhost:4200`. The same on every run and on every machine. |
| `isProxied: false` | Aspire does **not** put its own proxy in front of this endpoint. `ng serve` itself listens on 4200. With a proxy, two processes would need the same port: the proxy (the address users open) and the dev server behind it. |

This is the second fixed port in the AppHost. The first is Keycloak's `8080`, which you fixed in Module 2 for a related reason: the issuer URL inside every token must stay the same from run to run. Everything else keeps the ports it was given.

> **Note:** A fixed port has a price: only one copy of the app can run on your machine at a time. For an address that an identity provider must know, that price is normal.

**✅ Checkpoint:** in the `Shortly` folder:

```powershell
dotnet build Shortly.AppHost
```

ends with `Build succeeded.` and `0 Error(s)`.

## 10.4 Runtime configuration

The app needs three settings that are different on your machine and in production (Module 11): the Keycloak address, the client id, and the public address of the short links. If they were compiled into the JavaScript, every environment would need its own build. Instead the app downloads a small JSON file when it starts, and a deployment can replace that file without rebuilding anything.

The short links are served by the Redirect API. Look up its `https` address, in the `Shortly` folder:

```powershell
(Get-Content Shortly.Redirect.Api/Properties/launchSettings.json | ConvertFrom-Json).profiles.https.applicationUrl
```

The output looks like `https://localhost:7208;http://localhost:5005`, with your ports. Again you need the `https` part.

Create `shortly-web/public/config.json`. Replace `https://localhost:<redirect-api-https-port>` with the `https` address you just looked up, for example `https://localhost:7208`:

```json
{
  "authority": "https://localhost:8080/realms/shortly",
  "clientId": "shortly-web",
  "shortUrlBase": "https://localhost:<redirect-api-https-port>"
}
```

| Setting | Meaning |
|---|---|
| `authority` | The realm's URL. The library adds `/.well-known/openid-configuration` to it to find the discovery document. It is also the issuer (`iss`) that the library expects in the tokens, character for character. |
| `clientId` | The public client you created in Module 8 and put in the realm file in Module 9. |
| `shortUrlBase` | Where short links live. The app shows a link as `<shortUrlBase>/<code>`. |

Nothing in this file is secret. It cannot be: the browser downloads it. Files in the `public` folder are served from the root of the site, so this one becomes `http://localhost:4200/config.json`.

Now the service that downloads the file. Create the folder `shortly-web/src/app/config` and in it the file `shortly-web/src/app/config/runtime-config.ts`:

```typescript
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { Observable, shareReplay, tap } from 'rxjs';

/** Settings that differ per environment. Served as /config.json, so a deployment can replace them. */
export interface RuntimeConfig {
  /** Keycloak realm URL (the token issuer). */
  authority: string;
  /** Public client of the realm. */
  clientId: string;
  /** Base URL of the Redirect API: a short link is `${shortUrlBase}/${code}`. */
  shortUrlBase: string;
}

@Injectable({ providedIn: 'root' })
export class RuntimeConfigService {
  private readonly http = inject(HttpClient);
  private loaded?: RuntimeConfig;

  /** Downloads /config.json once; later subscribers get the same result. */
  readonly config$: Observable<RuntimeConfig> = this.http.get<RuntimeConfig>('/config.json').pipe(
    tap((config) => (this.loaded = config)),
    shareReplay(1),
  );

  /** The settings, for code that runs after startup. Sign-in waits for config$, so it's loaded by then. */
  get current(): RuntimeConfig {
    if (!this.loaded) {
      throw new Error('config.json is not loaded yet.');
    }
    return this.loaded;
  }
}
```

`RuntimeConfigService` is an Angular service. `config$` downloads `/config.json` once, however many parts of the app ask for it (`shareReplay(1)`). `current` returns the settings to code that runs later, when the download is certainly finished.

> **Note:** Save the files in this module as UTF-8, the default in VS Code and Visual Studio. Some of them contain characters such as `·`, `…` and `←`.

> **Note:** From here until 10.10 the Angular app does not compile, because the files refer to each other and some do not exist yet. That is expected. You build and test in 10.11.

## 10.5 Sign-in configuration

This file is the heart of the module. It is the app's half of an agreement, and the `shortly-web` client in Keycloak is the other half.

Create the folder `shortly-web/src/app/auth` and in it the file `shortly-web/src/app/auth/auth-config.ts`:

```typescript
import { LogLevel, OpenIdConfiguration, StsConfigHttpLoader, StsConfigLoader } from 'angular-auth-oidc-client';
import { map } from 'rxjs';
import { RuntimeConfigService } from '../config/runtime-config';

/** Builds the OpenID Connect settings from /config.json. */
export function authConfigLoader(runtimeConfig: RuntimeConfigService): StsConfigLoader {
  return new StsConfigHttpLoader(
    runtimeConfig.config$.pipe(
      map(
        (config): OpenIdConfiguration => ({
          authority: config.authority,
          clientId: config.clientId,
          // Must match the realm's redirectUris and post.logout.redirect.uris (http://localhost:4200/*).
          redirectUrl: `${window.location.origin}/`,
          postLogoutRedirectUri: `${window.location.origin}/`,
          // Authorization code flow. The library always adds PKCE (S256) to it.
          responseType: 'code',
          scope: 'openid profile email',
          // Renew the 5-minute access token with the refresh token, 30 seconds before it expires.
          silentRenew: true,
          useRefreshToken: true,
          renewTimeBeforeTokenExpiresInSeconds: 30,
          // The interceptor adds the access token only to these URLs.
          secureRoutes: ['/api/'],
          logLevel: LogLevel.Warn,
        }),
      ),
    ),
  );
}
```

The Angular part is small: `authConfigLoader` waits for `config.json` and turns it into the library's settings object. (The library calls the authorization server an STS, a security token service. That is where the names `StsConfigLoader` and `StsConfigHttpLoader` come from.)

The settings are what matters:

| Setting | What it does |
|---|---|
| `authority`, `clientId` | Which realm and which client. From `config.json`. |
| `redirectUrl` | Where Keycloak sends the browser after sign-in. `window.location.origin` is the address the app was loaded from, so on your machine the value is `http://localhost:4200/`. |
| `postLogoutRedirectUri` | Where Keycloak sends the browser after sign-out. |
| `responseType: 'code'` | The authorization code flow. The library always adds PKCE with the S256 method to it. |
| `scope: 'openid profile email'` | `openid` makes it OpenID Connect and gives an ID token. `profile` and `email` add the name and email claims. `preferred_username`, which the header will show, comes with `profile`. |
| `silentRenew`, `useRefreshToken`, `renewTimeBeforeTokenExpiresInSeconds: 30` | Renew the access token in the background with the refresh token, 30 seconds before it expires. With the realm's 5-minute access tokens, that is every 4.5 minutes. |
| `secureRoutes: ['/api/']` | The interceptor adds the access token only to requests whose URL starts with `/api/`. |
| `logLevel: LogLevel.Warn` | The library writes warnings and errors to the browser console. Change it to `LogLevel.Debug` if you want to watch every step it takes. |

### How the two halves line up

Every row below is one agreement between the app and Keycloak. The third column is the name in the Keycloak admin console (Module 8), with the key in `Shortly.AppHost/Realms/shortly-realm.json` (Module 9) in parentheses. The last column is what happens when the two sides disagree.

| App | Value | Keycloak client `shortly-web` | If they don't match |
|---|---|---|---|
| `authority` | `https://localhost:8080/realms/shortly` | The realm name `shortly`, and Keycloak's fixed port 8080 | The discovery document can't be downloaded (`404`, `Realm does not exist`). The page stays empty and the browser console shows the error. |
| `clientId` | `shortly-web` | **Client ID** (`clientId`) | Keycloak shows **We are sorry... Client not found.** |
| `redirectUrl` | `http://localhost:4200/` | **Valid redirect URIs**: `http://localhost:4200/*` (`redirectUris`) | Keycloak shows **We are sorry... Invalid parameter: redirect_uri**, and sends no code anywhere. |
| The app's origin | `http://localhost:4200` | **Web origins**: `+` (`webOrigins`). `+` means: every origin in Valid redirect URIs | The redirects work, but the browser blocks the response of the token request (a CORS error in the console). The app never gets its tokens. |
| `responseType: 'code'` with PKCE | S256 | **Standard flow** on, **Require PKCE** on, **PKCE Method** `S256` (`standardFlowEnabled`, `pkce.code.challenge.method`) | Keycloak refuses an authorization request without a code challenge (`Missing parameter: code_challenge_method`). The library always sends one. |
| No client secret anywhere | | **Client authentication** off (`publicClient: true`) | With client authentication on, Keycloak refuses the token request, because the app has no secret to send. |
| `postLogoutRedirectUri` | `http://localhost:4200/` | **Valid post logout redirect URIs**: `http://localhost:4200/*` (`post.logout.redirect.uris`) | Sign-out ends on a Keycloak error page instead of returning to the app. |
| `secureRoutes` → the Admin API | | The audience mapper that adds `shortly-api` to `aud` (Module 8) | The Admin API answers `401` to every call (Module 9). |

You will provoke the redirect URI error on purpose in 10.13.

### Why `sessionStorage` isn't in the file

The file doesn't say where tokens are stored, because Shortly uses the library's default: `sessionStorage`. See [Where the tokens live](#where-the-tokens-live) above.

## 10.6 Register the providers

`app.config.ts` is the Angular counterpart of the service registrations in `Program.cs`. `ng new` created it with the router only. Now it also gets the HTTP client with the interceptor, and the sign-in library.

Replace the content of `shortly-web/src/app/app.config.ts` with:

```typescript
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { ApplicationConfig, provideBrowserGlobalErrorListeners } from '@angular/core';
import { provideRouter, withComponentInputBinding } from '@angular/router';
import { StsConfigLoader, authInterceptor, provideAuth, withAppInitializerAuthCheck } from 'angular-auth-oidc-client';
import { routes } from './app.routes';
import { authConfigLoader } from './auth/auth-config';
import { RuntimeConfigService } from './config/runtime-config';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    // Adds "Authorization: Bearer <token>" to requests that match secureRoutes ('/api/').
    provideHttpClient(withInterceptors([authInterceptor()])),
    // withComponentInputBinding: route parameters such as :id arrive as component inputs.
    provideRouter(routes, withComponentInputBinding()),
    // Loads the settings from /config.json, and before the first page is shown, handles the
    // ?code=... that Keycloak sends back after sign-in (withAppInitializerAuthCheck).
    provideAuth(
      { loader: { provide: StsConfigLoader, useFactory: authConfigLoader, deps: [RuntimeConfigService] } },
      withAppInitializerAuthCheck(),
    ),
  ],
};
```

| Provider | What it does |
|---|---|
| `provideHttpClient(withInterceptors([authInterceptor()]))` | Registers `HttpClient` and puts the library's interceptor in front of every request. The interceptor compares the request URL with `secureRoutes`. On a match it adds `Authorization: Bearer <access token>`. |
| `provideRouter(routes, withComponentInputBinding())` | Registers the router. `withComponentInputBinding` hands route parameters such as `:id` to the page component as inputs. |
| `provideAuth(…, withAppInitializerAuthCheck())` | Registers the library with the loader from 10.5. `withAppInitializerAuthCheck` makes the app, **before it shows anything**, check how it was started: with `?code=…` in the address (coming back from Keycloak: finish the flow), with tokens in `sessionStorage` (a reload: stay signed in), or with neither (not signed in). |

> **Why only `/api/`:** An access token is a credential. Whoever receives it can use it until it expires. If the interceptor added it to every request, the first call to another site (a font, a map, an analytics script) would hand that site a working token for your API. Listing the routes that get the token is a small habit that prevents a large mistake.

## 10.7 Routes and the route guard

The route table maps addresses to pages. Every page gets the guard.

Replace the content of `shortly-web/src/app/app.routes.ts` with:

```typescript
import { Routes } from '@angular/router';
import { autoLoginPartialRoutesGuard } from 'angular-auth-oidc-client';

export const routes: Routes = [
  { path: '', pathMatch: 'full', redirectTo: 'links' },
  {
    path: 'links',
    canActivate: [autoLoginPartialRoutesGuard],
    title: 'My links · Shortly',
    loadComponent: () => import('./links/link-list').then((m) => m.LinkList),
  },
  {
    path: 'links/new',
    canActivate: [autoLoginPartialRoutesGuard],
    title: 'New link · Shortly',
    loadComponent: () => import('./links/link-form').then((m) => m.LinkForm),
  },
  {
    path: 'links/:id/edit',
    canActivate: [autoLoginPartialRoutesGuard],
    title: 'Edit link · Shortly',
    loadComponent: () => import('./links/link-form').then((m) => m.LinkForm),
  },
  {
    path: 'links/:id/stats',
    canActivate: [autoLoginPartialRoutesGuard],
    title: 'Stats · Shortly',
    loadComponent: () => import('./links/link-stats').then((m) => m.LinkStatsPage),
  },
  { path: '**', redirectTo: 'links' },
];
```

`canActivate: [autoLoginPartialRoutesGuard]` puts the library's guard on a route. When a signed-out user opens the route, the guard remembers the address the user asked for, and redirects the browser to Keycloak. After sign-in the library brings the user back to exactly that address. A signed-in user passes straight through.

The rest is plain Angular: `loadComponent` downloads a page's code the first time the page is opened, `title` sets the browser tab's title, and the first and last routes send `/` and any unknown address to `/links`.

Remember what the guard is not: it is not access control. Access control is the Admin API answering `401` and `404`.

## 10.8 The Admin API client

One class holds all calls to the Admin API, plus the TypeScript shapes of its JSON.

Create the folder `shortly-web/src/app/links` and in it the file `shortly-web/src/app/links/links-api.ts`:

```typescript
import { HttpClient, HttpErrorResponse } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { Observable } from 'rxjs';

/** LinkResponse from the Admin API (module 5). */
export interface Link {
  id: number;
  code: string;
  targetUrl: string;
  isCustomAlias: boolean;
  createdAt: string;
  clickCount: number;
}

/** LinkStatsResponse from the Admin API (module 7). */
export interface LinkStats {
  linkId: number;
  code: string;
  totalClicks: number;
  days: number;
  clicksInPeriod: number;
  daily: DailyClicks[];
  topReferrers: ReferrerClicks[];
}

export interface DailyClicks {
  /** UTC day, yyyy-MM-dd. */
  date: string;
  clicks: number;
}

export interface ReferrerClicks {
  referrer: string;
  clicks: number;
}

/** Calls the Admin API through the dev proxy. The interceptor adds the access token. */
@Injectable({ providedIn: 'root' })
export class LinksApi {
  private readonly http = inject(HttpClient);

  list(): Observable<Link[]> {
    return this.http.get<Link[]>('/api/links', { params: { take: 200 } });
  }

  get(id: number): Observable<Link> {
    return this.http.get<Link>(`/api/links/${id}`);
  }

  create(targetUrl: string, alias: string | null): Observable<Link> {
    return this.http.post<Link>('/api/links', { targetUrl, alias });
  }

  update(id: number, targetUrl: string): Observable<Link> {
    return this.http.put<Link>(`/api/links/${id}`, { targetUrl });
  }

  delete(id: number): Observable<void> {
    return this.http.delete<void>(`/api/links/${id}`);
  }

  stats(id: number, days: number): Observable<LinkStats> {
    return this.http.get<LinkStats>(`/api/links/${id}/stats`, { params: { days } });
  }
}

/**
 * Turns an error from the Admin API into messages for the user:
 * the validation errors of a 400, or the detail/title of a problem response (such as 409).
 */
export function errorMessages(error: unknown): string[] {
  if (!(error instanceof HttpErrorResponse)) {
    return ['Something went wrong.'];
  }

  const problem = error.error as { errors?: Record<string, string[]>; detail?: string; title?: string } | null;
  if (problem?.errors) {
    return Object.values(problem.errors).flat();
  }
  if (problem?.detail) {
    return [problem.detail];
  }
  // The API's 404 only has the generic title "Not Found".
  if (error.status === 404) {
    return ['This link does not exist, or it is not yours.'];
  }
  if (problem?.title) {
    return [problem.title];
  }
  return [error.status === 0 ? 'The server could not be reached.' : `The request failed (HTTP ${error.status}).`];
}
```

Notice what is **not** in this file: no API host name, no port and no token. The URLs are relative (`/api/links`), so the requests go to the app's own origin and through the dev proxy. The interceptor adds the token. `LinksApi` only knows the API's routes, which you built in Modules 5 and 7.

`errorMessages` turns an error response into text for the user. The Admin API answers with problem details (Module 5): a `400` carries an `errors` object with messages per field, and a `409` (alias taken) carries a `detail`. The pages show these messages as they are, so the rules live in one place: the API.

## 10.9 The pages

Three pages, each one component in one file, with the HTML template inside the file. Create all three in `shortly-web/src/app/links`.

**The link list.** Create `shortly-web/src/app/links/link-list.ts`:

```typescript
import { DatePipe, DecimalPipe } from '@angular/common';
import { Component, inject, signal } from '@angular/core';
import { RouterLink } from '@angular/router';
import { RuntimeConfigService } from '../config/runtime-config';
import { Link, LinksApi, errorMessages } from './links-api';

@Component({
  selector: 'app-link-list',
  imports: [RouterLink, DatePipe, DecimalPipe],
  template: `
    <div class="page-title">
      <h1>My links</h1>
      <a class="button" routerLink="/links/new">New link</a>
    </div>

    @for (message of errors(); track message) {
      <p class="error" role="alert">{{ message }}</p>
    }

    @if (links(); as links) {
      @if (links.length === 0) {
        <p class="empty">No links yet. <a routerLink="/links/new">Create your first short link.</a></p>
      } @else {
        <table class="links">
          <thead>
            <tr>
              <th>Short link</th>
              <th>Target</th>
              <th class="num">Clicks</th>
              <th>Created</th>
              <th><span class="visually-hidden">Actions</span></th>
            </tr>
          </thead>
          <tbody>
            @for (link of links; track link.id) {
              <tr>
                <td><a [href]="shortUrl(link)" target="_blank" rel="noopener">{{ shortUrl(link) }}</a></td>
                <td class="target" [title]="link.targetUrl">{{ link.targetUrl }}</td>
                <td class="num">{{ link.clickCount | number }}</td>
                <td>{{ link.createdAt | date: 'short' }}</td>
                <td class="actions">
                  <a [routerLink]="['/links', link.id, 'stats']">Stats</a>
                  <a [routerLink]="['/links', link.id, 'edit']">Edit</a>
                  <button type="button" class="link-button danger" (click)="remove(link)">Delete</button>
                </td>
              </tr>
            }
          </tbody>
        </table>
      }
    } @else if (errors().length === 0) {
      <p>Loading…</p>
    }
  `,
})
export class LinkList {
  private readonly api = inject(LinksApi);
  private readonly config = inject(RuntimeConfigService);

  protected readonly links = signal<Link[] | undefined>(undefined);
  protected readonly errors = signal<string[]>([]);

  constructor() {
    this.api.list().subscribe({
      next: (links) => this.links.set(links),
      error: (error) => this.errors.set(errorMessages(error)),
    });
  }

  protected shortUrl(link: Link): string {
    return `${this.config.current.shortUrlBase}/${link.code}`;
  }

  protected remove(link: Link): void {
    if (!confirm(`Delete ${link.code}? The short link stops working right away.`)) {
      return;
    }
    this.errors.set([]);
    this.api.delete(link.id).subscribe({
      next: () => this.links.update((links) => links?.filter((l) => l.id !== link.id)),
      error: (error) => this.errors.set(errorMessages(error)),
    });
  }
}
```

The constructor asks `LinksApi` for the links and puts the answer in the `links` signal. The template draws a table row per link. `shortUrl` builds the address from `shortUrlBase` in `config.json`.

**Create and edit.** One component serves both `/links/new` and `/links/:id/edit`. Create `shortly-web/src/app/links/link-form.ts`:

```typescript
import { Component, OnInit, inject, input, signal } from '@angular/core';
import { NonNullableFormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
import { Router, RouterLink } from '@angular/router';
import { Observable } from 'rxjs';
import { Link, LinksApi, errorMessages } from './links-api';

@Component({
  selector: 'app-link-form',
  imports: [ReactiveFormsModule, RouterLink],
  template: `
    <h1>{{ id() ? 'Edit link' : 'New link' }}</h1>

    <form [formGroup]="form" (ngSubmit)="save()" novalidate>
      <label for="targetUrl">Target URL</label>
      <input id="targetUrl" formControlName="targetUrl" type="url" placeholder="https://example.com/a/long/page" autocomplete="off" />
      @if (form.controls.targetUrl.touched && form.controls.targetUrl.invalid) {
        <p class="field-error">Enter an absolute http:// or https:// URL.</p>
      }

      @if (id()) {
        <p class="hint">Short code: <strong>{{ code() }}</strong>. The code can't be changed.</p>
      } @else {
        <label for="alias">Custom alias <span class="optional">(optional)</span></label>
        <input id="alias" formControlName="alias" placeholder="my-alias" autocomplete="off" />
        <p class="hint">3–32 characters: letters, digits, - and _. Leave it empty for a random code.</p>
        @if (form.controls.alias.invalid) {
          <p class="field-error">Only letters, digits, - and _.</p>
        }
      }

      @for (message of errors(); track message) {
        <p class="error" role="alert">{{ message }}</p>
      }

      <div class="form-buttons">
        <button type="submit" [disabled]="saving()">{{ saving() ? 'Saving…' : 'Save' }}</button>
        <a routerLink="/links">Cancel</a>
      </div>
    </form>
  `,
})
export class LinkForm implements OnInit {
  /** Route parameter :id. Empty on /links/new. */
  readonly id = input<string>();

  private readonly api = inject(LinksApi);
  private readonly router = inject(Router);

  protected readonly form = inject(NonNullableFormBuilder).group({
    targetUrl: ['', [Validators.required, Validators.pattern(/^https?:\/\/\S+$/i)]],
    alias: ['', Validators.pattern(/^[A-Za-z0-9_-]*$/)],
  });
  protected readonly code = signal('');
  protected readonly errors = signal<string[]>([]);
  protected readonly saving = signal(false);

  ngOnInit(): void {
    const id = this.id();
    if (id) {
      this.api.get(Number(id)).subscribe({
        next: (link) => {
          this.code.set(link.code);
          this.form.controls.targetUrl.setValue(link.targetUrl);
        },
        error: (error) => this.errors.set(errorMessages(error)),
      });
    }
  }

  protected save(): void {
    this.form.markAllAsTouched();
    if (this.form.invalid) {
      return;
    }

    const { targetUrl, alias } = this.form.getRawValue();
    const id = this.id();
    const request: Observable<Link> = id
      ? this.api.update(Number(id), targetUrl.trim())
      : this.api.create(targetUrl.trim(), alias.trim() || null);

    this.saving.set(true);
    this.errors.set([]);
    request.subscribe({
      next: () => this.router.navigate(['/links']),
      error: (error) => {
        this.errors.set(errorMessages(error));
        this.saving.set(false);
      },
    });
  }
}
```

When the route has an `id`, the form loads that link and only the target URL can be changed. Without an `id` it shows the alias field. The form itself checks only what helps while typing: that the target looks like a URL, and which characters the alias has. Everything else (alias length, reserved words, an alias that is taken) is decided by the Admin API, and its message is shown in the form, above the **Save** button.

**Stats.** Create `shortly-web/src/app/links/link-stats.ts`:

```typescript
import { DatePipe, DecimalPipe } from '@angular/common';
import { Component, OnInit, computed, inject, input, signal } from '@angular/core';
import { RouterLink } from '@angular/router';
import { RuntimeConfigService } from '../config/runtime-config';
import { DailyClicks, LinkStats, LinksApi, errorMessages } from './links-api';

export interface Column extends DailyClicks {
  /** Height in percent of the busiest day. Days with clicks get at least 2% so they stay visible. */
  heightPercent: number;
}

/** Scales the daily counts to column heights. */
export function toColumns(daily: DailyClicks[]): Column[] {
  const max = Math.max(0, ...daily.map((d) => d.clicks));
  return daily.map((d) => ({
    ...d,
    heightPercent: d.clicks === 0 ? 0 : Math.max(2, Math.round((d.clicks / max) * 100)),
  }));
}

@Component({
  selector: 'app-link-stats',
  imports: [RouterLink, DatePipe, DecimalPipe],
  template: `
    <p><a routerLink="/links">← My links</a></p>

    @for (message of errors(); track message) {
      <p class="error" role="alert">{{ message }}</p>
    }

    @if (stats(); as stats) {
      <h1>Stats for <a [href]="shortUrl(stats.code)" target="_blank" rel="noopener">{{ stats.code }}</a></h1>

      <div class="period" role="group" aria-label="Period">
        @for (option of periods; track option) {
          <button type="button" [class.selected]="days() === option" [attr.aria-pressed]="days() === option" (click)="load(option)">
            {{ option }} days
          </button>
        }
      </div>

      <div class="tiles">
        <div class="tile">
          <span class="tile-value">{{ stats.totalClicks | number }}</span>
          <span class="tile-label">clicks in total</span>
        </div>
        <div class="tile">
          <span class="tile-value">{{ stats.clicksInPeriod | number }}</span>
          <span class="tile-label">in the last {{ stats.days }} days</span>
        </div>
      </div>

      <h2>Clicks per day (UTC)</h2>
      <figure class="chart">
        <div class="plot" [style.--columns]="columns().length">
          @for (column of columns(); track column.date) {
            <div class="slot" tabindex="0" [attr.aria-label]="column.clicks + ' clicks on ' + column.date">
              <div class="column" [style.height.%]="column.heightPercent"></div>
              <span class="tip"><strong>{{ column.clicks | number }}</strong> {{ column.date | date: 'mediumDate' }}</span>
            </div>
          }
        </div>
        <figcaption class="axis">
          <span>{{ stats.daily[0].date | date: 'mediumDate' }}</span>
          <span>max {{ maxPerDay() | number }} per day</span>
          <span>{{ stats.daily[stats.daily.length - 1].date | date: 'mediumDate' }}</span>
        </figcaption>
      </figure>

      <details>
        <summary>Show as table</summary>
        <table>
          <thead><tr><th>Day (UTC)</th><th class="num">Clicks</th></tr></thead>
          <tbody>
            @for (day of stats.daily; track day.date) {
              <tr><td>{{ day.date }}</td><td class="num">{{ day.clicks | number }}</td></tr>
            }
          </tbody>
        </table>
      </details>

      <h2>Top referrers</h2>
      @if (stats.topReferrers.length === 0) {
        <p class="empty">No referrers in this period. Clicks from a typed address, an app or a privacy-minded browser have none.</p>
      } @else {
        <table class="referrers">
          <thead><tr><th>Referrer</th><th class="num">Clicks</th></tr></thead>
          <tbody>
            @for (row of stats.topReferrers; track row.referrer) {
              <tr><td class="target">{{ row.referrer }}</td><td class="num">{{ row.clicks | number }}</td></tr>
            }
          </tbody>
        </table>
      }
    } @else if (errors().length === 0) {
      <p>Loading…</p>
    }
  `,
  styles: `
    .chart { margin: 0; }
    .plot {
      display: grid;
      grid-template-columns: repeat(var(--columns), minmax(0, 1fr));
      column-gap: 2px;
      align-items: end;
      height: 180px;
      border-bottom: 1px solid var(--border);
    }
    .slot { position: relative; height: 100%; display: flex; align-items: flex-end; justify-content: center; outline: none; }
    .column { width: 100%; max-width: 24px; background: var(--series-1); border-radius: 4px 4px 0 0; }
    .slot:hover .column, .slot:focus-visible .column { background: var(--series-1-strong); }
    .tip {
      display: none; position: absolute; bottom: calc(100% + 4px); left: 50%; transform: translateX(-50%);
      white-space: nowrap; padding: 4px 8px; border-radius: 4px; font-size: 0.8rem;
      background: var(--surface-raised); color: var(--text); border: 1px solid var(--border); z-index: 1;
    }
    .slot:hover .tip, .slot:focus-visible .tip { display: block; }
    .axis { display: flex; justify-content: space-between; color: var(--text-secondary); font-size: 0.8rem; margin-top: 4px; }
    .tiles { display: flex; gap: 1rem; margin: 1rem 0; }
    .tile { display: flex; flex-direction: column; padding: 0.75rem 1rem; border: 1px solid var(--border); border-radius: 8px; min-width: 10rem; }
    .tile-value { font-size: 1.75rem; font-weight: 600; font-variant-numeric: tabular-nums; }
    .tile-label { color: var(--text-secondary); }
    .period { display: flex; gap: 0.5rem; }
    .period .selected { background: var(--accent); color: var(--on-accent); }
  `,
})
export class LinkStatsPage implements OnInit {
  /** Route parameter :id. */
  readonly id = input.required<string>();

  private readonly api = inject(LinksApi);
  private readonly config = inject(RuntimeConfigService);

  protected readonly periods = [7, 30, 90];
  protected readonly days = signal(30);
  protected readonly stats = signal<LinkStats | undefined>(undefined);
  protected readonly errors = signal<string[]>([]);
  protected readonly columns = computed(() => toColumns(this.stats()?.daily ?? []));
  protected readonly maxPerDay = computed(() => Math.max(0, ...this.columns().map((c) => c.clicks)));

  ngOnInit(): void {
    this.load(this.days());
  }

  protected load(days: number): void {
    this.days.set(days);
    this.errors.set([]);
    this.api.stats(Number(this.id()), days).subscribe({
      next: (stats) => this.stats.set(stats),
      error: (error) => this.errors.set(errorMessages(error)),
    });
  }

  protected shortUrl(code: string): string {
    return `${this.config.current.shortUrlBase}/${code}`;
  }
}
```

The page shows the numbers from `GET /api/links/{id}/stats` (Module 7): two totals, a column chart with one column per UTC day, and the top referrers. The chart is plain HTML and CSS. `toColumns` scales each day to a percentage of the busiest day, and **Show as table** lists the same numbers as text.

## 10.10 The app shell and the styles

The shell is the frame around every page: a header with the user's name and a **Sign out** button, and below it the place where the router puts the current page.

Replace the content of `shortly-web/src/app/app.ts` with:

```typescript
import { Component, computed, inject } from '@angular/core';
import { RouterLink, RouterOutlet } from '@angular/router';
import { OidcSecurityService } from 'angular-auth-oidc-client';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet, RouterLink],
  templateUrl: './app.html',
  styleUrl: './app.scss',
})
export class App {
  private readonly oidc = inject(OidcSecurityService);

  protected readonly signedIn = computed(() => this.oidc.authenticated().isAuthenticated);
  protected readonly userName = computed(() => this.oidc.userData().userData?.preferred_username ?? '');

  protected signOut(): void {
    this.oidc.logoffAndRevokeTokens().subscribe();
  }
}
```

`OidcSecurityService` is the library's main service. The shell uses three things from it:

- `authenticated()`: is there a signed-in user?
- `userData()`: the claims from the userinfo endpoint. The header shows `preferred_username`.
- `logoffAndRevokeTokens()`: sign-out, in three steps. It asks Keycloak's revocation endpoint to invalidate the refresh token and the access token, removes the tokens from `sessionStorage`, and then redirects the browser to Keycloak's end-session endpoint so that the Keycloak session ends too. Keycloak redirects back to `postLogoutRedirectUri`.

> **Why sign-out needs Keycloak:** If the app only deleted its own tokens, the Keycloak session would still be alive. The next visit would redirect to Keycloak, find the session, and sign the user in again without asking for a password. That is single sign-on doing its job, and a surprise for a user who clicked **Sign out** on a shared computer.

Replace **everything** in `shortly-web/src/app/app.html` (the long Angular welcome page from Module 1) with:

```html
<header class="app-header">
  <a class="brand" routerLink="/links">Shortly</a>
  @if (signedIn()) {
    <span class="user">Signed in as <strong>{{ userName() }}</strong></span>
    <button type="button" class="secondary" (click)="signOut()">Sign out</button>
  }
</header>
<main>
  <router-outlet />
</main>
```

`<router-outlet />` is where the router shows the current page.

`shortly-web/src/app/app.scss` exists and is empty. Give it this content:

```scss
.app-header {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 0.75rem 1.5rem;
  border-bottom: 1px solid var(--border);
  background: var(--surface-raised);
}
.brand { font-weight: 700; font-size: 1.25rem; text-decoration: none; color: var(--text); margin-right: auto; }
.user { color: var(--text-secondary); }
main { max-width: 64rem; margin: 0 auto; padding: 1.5rem; }
```

Replace the content of `shortly-web/src/styles.scss` (one comment line) with the global styles: a few color variables for light and dark mode, and plain CSS for tables, forms and buttons:

```scss
:root {
  color-scheme: light;
  --surface: #ffffff;
  --surface-raised: #f6f7f9;
  --text: #191919;
  --text-secondary: #666666;
  --border: #d9dce1;
  --accent: #2370cd;
  --on-accent: #ffffff;
  --danger: #c4314b;
  --series-1: #257de0;
  --series-1-strong: #1b64be;
}
@media (prefers-color-scheme: dark) {
  :root {
    color-scheme: dark;
    --surface: #191919;
    --surface-raised: #232323;
    --text: #efefef;
    --text-secondary: #9c9c9c;
    --border: #3a3a3a;
    --accent: #338ced;
    --on-accent: #0b0b0b;
    --danger: #f0647c;
    --series-1: #338ced;
    --series-1-strong: #6aabf1;
  }
}

body { margin: 0; font-family: system-ui, -apple-system, 'Segoe UI', sans-serif; background: var(--surface); color: var(--text); line-height: 1.5; }
a { color: var(--accent); }
h1 { font-size: 1.5rem; margin: 0 0 1rem; }
h2 { font-size: 1.1rem; margin: 1.5rem 0 0.5rem; }

button, .button {
  font: inherit; cursor: pointer; padding: 0.4rem 0.9rem; border-radius: 6px;
  border: 1px solid var(--accent); background: var(--accent); color: var(--on-accent); text-decoration: none; display: inline-block;
}
button.secondary, .period button { background: transparent; color: var(--accent); }
button:disabled { opacity: 0.6; cursor: default; }
.link-button { border: none; background: none; padding: 0; color: var(--accent); text-decoration: underline; }
.link-button.danger { color: var(--danger); }

.page-title { display: flex; align-items: center; justify-content: space-between; }
table { border-collapse: collapse; width: 100%; }
th, td { text-align: left; padding: 0.4rem 0.6rem; border-bottom: 1px solid var(--border); }
th { color: var(--text-secondary); font-weight: 500; }
.num { text-align: right; font-variant-numeric: tabular-nums; }
.target { max-width: 22rem; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.actions { display: flex; gap: 0.75rem; white-space: nowrap; }

form { display: flex; flex-direction: column; gap: 0.35rem; max-width: 36rem; }
label { font-weight: 500; margin-top: 0.75rem; }
input { font: inherit; padding: 0.45rem 0.6rem; border: 1px solid var(--border); border-radius: 6px; background: var(--surface); color: var(--text); }
.optional, .hint { color: var(--text-secondary); font-weight: normal; }
.hint { margin: 0; font-size: 0.9rem; }
.form-buttons { display: flex; align-items: center; gap: 1rem; margin-top: 1rem; }
.error, .field-error { color: var(--danger); margin: 0.25rem 0; }
.empty { color: var(--text-secondary); }
.visually-hidden { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); white-space: nowrap; }
details { margin-top: 0.75rem; }
```

Finally the browser tab title. In `shortly-web/src/index.html`, find:

```html
  <title>ShortlyWeb</title>
```

and replace it with:

```html
  <title>Shortly</title>
```

## 10.11 Unit tests and a build

`ng new` created `shortly-web/src/app/app.spec.ts`, a test for the welcome page. The welcome page is gone, so the test would fail.

Delete `shortly-web/src/app/app.spec.ts`.

Create `shortly-web/src/app/links/links.spec.ts`, with tests for the two functions that have logic worth testing, `errorMessages` and `toColumns`:

```typescript
import { HttpErrorResponse } from '@angular/common/http';
import { toColumns } from './link-stats';
import { errorMessages } from './links-api';

describe('errorMessages', () => {
  it('lists the validation errors of a 400', () => {
    const error = new HttpErrorResponse({
      status: 400,
      error: { title: 'One or more validation errors occurred.', errors: { Alias: ["'admin' is a reserved word."] } },
    });
    expect(errorMessages(error)).toEqual(["'admin' is a reserved word."]);
  });

  it('uses the detail of a problem response', () => {
    const error = new HttpErrorResponse({
      status: 409,
      error: { title: 'Alias already taken', detail: "The alias 'docs' is already in use." },
    });
    expect(errorMessages(error)).toEqual(["The alias 'docs' is already in use."]);
  });

  it('explains a 404 without a body', () => {
    expect(errorMessages(new HttpErrorResponse({ status: 404 }))).toEqual(['This link does not exist, or it is not yours.']);
  });

  it('explains a 404 with the generic problem title', () => {
    const error = new HttpErrorResponse({ status: 404, error: { title: 'Not Found', status: 404 } });
    expect(errorMessages(error)).toEqual(['This link does not exist, or it is not yours.']);
  });
});

describe('toColumns', () => {
  it('scales to the busiest day and keeps small days visible', () => {
    const columns = toColumns([
      { date: '2026-12-01', clicks: 0 },
      { date: '2026-12-02', clicks: 1 },
      { date: '2026-12-03', clicks: 200 },
    ]);
    expect(columns.map((c) => c.heightPercent)).toEqual([0, 2, 100]);
  });

  it('handles a period without clicks', () => {
    expect(toColumns([{ date: '2026-12-01', clicks: 0 }])[0].heightPercent).toBe(0);
  });
});
```

Before you build, check that every file is in its place. In the `Shortly` folder:

```powershell
Get-ChildItem shortly-web/src/app -Recurse -File -Name
```

**✅ Checkpoint:** exactly these twelve files:

```text
app.config.ts
app.html
app.routes.ts
app.scss
app.ts
auth\auth-config.ts
config\runtime-config.ts
links\link-form.ts
links\link-list.ts
links\link-stats.ts
links\links-api.ts
links\links.spec.ts
```

Now run the tests and a production build of the Angular app, and then build the .NET solution. Start in the `Shortly` folder. The commands change to `shortly-web` for the two `ng` commands and back again for `dotnet build`:

```powershell
cd shortly-web
npx ng test --watch=false
npx ng build
cd ..
dotnet build Shortly.sln
```

**✅ Checkpoint:**

- `ng test` ends with `Test Files  1 passed (1)` and `Tests  6 passed (6)`.
- `ng build` ends with `Application bundle generation complete.` and lists the lazy chunk files `link-form`, `link-stats` and `link-list`, without errors or warnings.
- `dotnet build` ends with `Build succeeded.`, `0 Warning(s)` and `0 Error(s)`.

If `ng build` reports an error, it names the file and the line. Compare that file with the text in this module. The usual causes are a file in the wrong folder or a file that was not completely replaced.

## 10.12 Run it and look at `web` in the dashboard

Start the application from the `Shortly` folder and leave the terminal open:

```powershell
aspire run
```

Open the dashboard with the `Dashboard:` link that `aspire run` prints. On the **Overview** page, wait until `web` is **Running**. The first start takes a little longer, because `web-installer` runs `npm install` and `ng serve` compiles the app.

The `web` row now shows the address `http://localhost:4200`: the fixed port from 10.3, no longer a random one. Click **web** in the resource list to open its details.

![The web resource in the Aspire dashboard with the endpoint http://localhost:4200 and the console output of ng serve](images/m10-dashboard-web-resource.png)

Look at three things:

1. **Status.** The type is **JavaScript** and the source is `npm`. Aspire did not containerize anything. It runs `npm run start` as a normal process on your machine, the same command you could type yourself, and watches it like any other resource.

2. **Console logs.** Everything `ng serve` prints ends up here (in the **Console** panel, or on the **Console logs** tab with `web` selected). Find these two lines:

   ```text
   [proxy] /api -> https://localhost:7207
     ➜  Local:   http://localhost:4200/
   ```

   The first line is the `console.log` from your `proxy.conf.mjs`, with your Admin API's port (`7167` in the picture). The second line says the dev server listens on 4200.

3. **Environment variables.** Scroll down in the details: the **Environment variables** panel is below the part the picture shows. In that panel, type `admin` in the filter box. You see four variables:

   ```text
   ADMIN_API_HTTP
   ADMIN_API_HTTPS
   services__admin-api__http__0
   services__admin-api__https__0
   ```

   Click **Show value** next to `ADMIN_API_HTTPS`. It is the address from the `[proxy]` line. This is how the dev proxy finds the Admin API: `WithReference(adminApi)` in the AppHost became environment variables on the `web` process, and `proxy.conf.mjs` read one of them. No address was typed anywhere, and if the Admin API's port changes, the proxy follows.

> **Note:** Most of the other variables on the resource start with `OTEL_`. Aspire gives every resource the settings it would need to send telemetry to the dashboard. The .NET services use them through ServiceDefaults. `ng serve` ignores them, which is why `web` has console logs but no structured logs and no traces of its own.

Now two quick checks from a second terminal, in the `Shortly` folder:

```powershell
Invoke-RestMethod http://localhost:4200/config.json
```

**✅ Checkpoint:** the three settings, with **your** Redirect API address as `shortUrlBase`. Compare it with the `https` address of `redirect-api` in the dashboard. They must be the same.

```text
authority                             clientId    shortUrlBase
---------                             --------    ------------
https://localhost:8080/realms/shortly shortly-web https://localhost:7208
```

```powershell
curl.exe -i http://localhost:4200/api/links
```

**✅ Checkpoint:** the response headers include these three lines:

```text
HTTP/1.1 401 Unauthorized
server: Kestrel
www-authenticate: Bearer
```

Read that answer carefully, because it proves the proxy works. You asked the dev server on port 4200, but `server: Kestrel` shows that the Admin API answered. And it answered `401` with `www-authenticate: Bearer`, exactly as in Module 9: no token, no data. The route guard and the interceptor are not involved here at all. `curl.exe` doesn't run them, and the API is protected anyway.

## 10.13 Sign in and watch the flow

Now the main event. You are going to watch the browser do what you did by hand in Module 8.

1. Open a new tab in Edge or Chrome. Press `F12` to open the developer tools and select the **Network** tab.
2. Tick **Preserve log**. Without it, the list is emptied at every redirect, and this flow has several.
3. In the address bar of that tab, go to `http://localhost:4200`.

The page changes to Keycloak's sign-in page for the `shortly` realm. Look at the address bar of your own browser: you are on `https://localhost:8080/realms/shortly/protocol/openid-connect/auth?…`, no longer on the app. (The picture below shows only the page itself, without the browser's address bar.)

![Keycloak's sign-in page for the shortly realm](images/m10-keycloak-sign-in.png)

> **Note:** If you land on the link list at once, without seeing this page, Keycloak still has a session for you in this browser from an earlier module. Click **Sign out** in the app's header. You then get the sign-in page, and you can continue from here.

Notice **SHORTLY** above **Sign in to your account**: that is the realm's display name, `Shortly`, which Keycloak's sign-in page shows in capitals. Below it are the fields **Username or email** and **Password** and the **Sign In** button. The page is served by Keycloak. The Angular app is not running at this moment. It was unloaded when the browser left `localhost:4200`.

Before you sign in, look at what happened so far. In the Network list, find these three entries (type part of the name in the **Filter** box if the list is long):

| Entry | What it is |
|---|---|
| `config.json` | The app downloaded its runtime settings (10.4). |
| `openid-configuration` | The library downloaded the realm's discovery document from the `authority`. |
| `auth?client_id=shortly-web&…` | The route guard found no signed-in user, and the library redirected the browser to the authorization endpoint. |

Click the `auth?…` entry and open the **Payload** tab. These are the parameters of the authorization request:

| Parameter | Value | Where it comes from |
|---|---|---|
| `client_id` | `shortly-web` | `config.json` |
| `redirect_uri` | `http://localhost:4200/` | `redirectUrl` in `auth-config.ts` |
| `response_type` | `code` | `responseType` |
| `scope` | `openid profile email` | `scope` |
| `code_challenge` | 43 random-looking characters | The S256 hash of the code verifier the library just generated |
| `code_challenge_method` | `S256` | Always, with this library |
| `state`, `nonce` | Random values | Generated by the library |

It is the same request you built by hand in Module 8.

4. Sign in: type `alice` in **Username or email** and `alice` in **Password**, and click **Sign In**.

You land on `http://localhost:4200/links`, and the header says **Signed in as alice**. The list shows the links alice created in Module 9, or **No links yet.** if she has none.

Now find the rest of the flow in the Network list, in this order:

| Entry | What it is | What to look at |
|---|---|---|
| `authenticate?session_code=…` | The sign-in form, posted to Keycloak. The password went to Keycloak and nowhere else. | **Headers** → Response Headers → `location`: Keycloak answers with a redirect to `http://localhost:4200/?state=…&code=…`. |
| `?state=…&session_state=…&iss=…&code=…` | The browser loads the Angular app again, with the **authorization code** in the address. | **Payload**: `code`, and the same `state` as in the authorization request. |
| `token` | The library exchanges the code for tokens: `POST https://localhost:8080/realms/shortly/protocol/openid-connect/token`. | **Payload**: `grant_type=authorization_code`, `client_id`, `code`, `redirect_uri` and `code_verifier`. There is no client secret. **Response**: `access_token`, `id_token`, `refresh_token`, `expires_in: 300`, `refresh_expires_in: 1800`. **Headers** → Response Headers: `access-control-allow-origin: http://localhost:4200`. That header is the **Web origins** setting at work. |
| `certs` | The library downloads the realm's public keys (JWKS) to check the ID token's signature. | |
| `userinfo` | The library asks Keycloak for the user's profile. | **Response**: `preferred_username: alice`, the name in the header. |
| `links?take=200` | The first call to the Admin API, through the dev proxy. | **Headers** → Request Headers: `Authorization: Bearer eyJ…`. The interceptor added it. |

**✅ Checkpoint:** you found the `auth?…` request with `code_challenge_method=S256`, the `token` request with a `code_verifier` and without a secret, and the `Authorization: Bearer` header on `links?take=200`.

Two more observations make the rules visible:

- Click one of the `config.json` entries and look at its Request Headers. There is **no** `Authorization` header. `/config.json` doesn't start with `/api/`, so the interceptor left it alone (`secureRoutes`).
- The `token` request went to `localhost:8080` and the `links` request went to `localhost:4200`. The browser never called the Admin API's own address. Type the Admin API's port in the Filter box to check: nothing.

> **Note:** The browser console (and the `web` console log in the dashboard, because the dev server copies browser warnings to its own output) shows this warning: ``When using silent renew and refresh tokens the `offline_access` scope is often required.`` You can ignore it. Keycloak returns a refresh token for the code flow without that scope. `offline_access` would ask for a refresh token that outlives the Keycloak session, which Shortly doesn't want.

### Look at the stored tokens

In the developer tools, open the **Application** tab → **Session storage** → `http://localhost:4200`. There is one key, `0-shortly-web`. Its value is a JSON object with, among other things:

| Field | Content |
|---|---|
| `authnResult` | The complete token response: access token, ID token and refresh token |
| `authzData` | The access token |
| `access_token_expires_at` | When the library considers the access token expired |
| `userData` | The claims from the userinfo endpoint |
| `codeVerifier`, `authNonce`, `authStateControl` | The PKCE verifier, the nonce and the state of the sign-in |

Now switch to the **Console** tab of the developer tools and paste this line. (If the console asks you to confirm pasting, follow its instruction first.)

```javascript
JSON.parse(atob(JSON.parse(sessionStorage.getItem('0-shortly-web')).authzData.split('.')[1].replace(/-/g, '+').replace(/_/g, '/')))
```

It prints the payload of the access token. You know these claims from Modules 8 and 9: `iss` is `https://localhost:8080/realms/shortly`, `aud` is `shortly-api`, `azp` is `shortly-web`, `sub` is alice's user id, and `exp` is five minutes after `iat`.

This one line is also the trade-off from [Where the tokens live](#where-the-tokens-live) in practice: any script that runs in this page can do what you just did.

### Reload, and open a second tab

Two short experiments show the difference between the app's tokens and Keycloak's session:

1. **Reload the page** (`F5`). You stay signed in and there is no redirect to Keycloak: the Network list shows no new `auth?…` entry. The tokens were still in `sessionStorage`, and `withAppInitializerAuthCheck` found them.
2. **Open a second tab** and go to `http://localhost:4200/links/new`. This tab has its own, empty `sessionStorage`, so the guard redirects to Keycloak. But Keycloak still has its own session for this browser (a cookie on `localhost:8080`), so it answers with a new authorization code at once, without showing the sign-in page. You land on **New link**, the page you asked for. This is single sign-on (SSO): one sign-in at the identity provider, any number of apps and tabs. Close the second tab.

### Break it on purpose: the redirect URI

See for yourself what Keycloak does with an address that is not on the client's list. Open a new tab and paste this address. It is an authorization request for `shortly-web`, but with port `4201` in the `redirect_uri`:

```text
https://localhost:8080/realms/shortly/protocol/openid-connect/auth?client_id=shortly-web&response_type=code&scope=openid&redirect_uri=http%3A%2F%2Flocalhost%3A4201%2F
```

**✅ Checkpoint:** Keycloak shows **We are sorry...** and **Invalid parameter: redirect_uri**.

Keycloak does not redirect anywhere, not even with an error, because the redirect address itself is what it doesn't trust. You would get this page if the app ran on any other port than 4200. That is why you fixed the port in 10.3. Close the tab.

## 10.14 Use the app

Go back to the tab where alice is signed in. Now use what you built in Modules 5 to 9 through its user interface.

**Create a link with a random code.** Click **New link**. Enter `https://aspire.dev` as the target URL, leave the alias empty and click **Save**. The list shows a new link `<shortUrlBase>/<7 characters>` with 0 clicks.

**Let the API reject an alias.** Click **New link** again. Enter `https://angular.dev` as the target URL and `admin` as the custom alias, and click **Save**. In red, below the alias field and above the **Save** button, appears: **'admin' is a reserved word.** That text is not in the Angular code. It is the validation message of the Admin API (Module 5), delivered in a `400` response and shown by `errorMessages`.

**Create a link with a custom alias.** Change the alias to `from-angular`. The message **'admin' is a reserved word.** is still there, as in the picture: the app removes it when you save again, not while you type.

![The New link form with a target URL and a custom alias](images/m10-create-form.png)

Click **Save**. The message disappears and you are back on the list.

![The My links page with the links alice created](images/m10-link-list.png)

**✅ Checkpoint:** the list has a row `<shortUrlBase>/from-angular` with the target `https://angular.dev` and 0 clicks, and a row with a random 7-character code for `https://aspire.dev`. Both are at the top. Below them are the links alice already had from Module 9, if any (two in the picture), with the click counts they had.

> **Note:** If saving answers **The alias 'from-angular' is already in use.**, you have created it before. Aliases are unique across all users. Pick another one and use it in the rest of this module.

**Follow the short link.** Click the `<shortUrlBase>/from-angular` link in the list three times. Each click opens angular.dev in a new tab; close those tabs. Wait a few seconds, then reload the list: `from-angular` has **3** clicks. The count is not instant, because each click travels through the Redis Stream to the click consumer first (Module 7).

**Look at the stats.** Click **Stats** in the `from-angular` row.

![The stats page for from-angular with the totals, the column chart and the top referrers](images/m10-stats.png)

**✅ Checkpoint:** the tiles say **3** clicks in total and **3** in the last 30 days. The chart has 30 columns, and only the last one (today, in UTC) has a height. **Top referrers** lists `http://localhost:4200/` with 3 clicks: the browser told the Redirect API which page the click came from.

**Edit.** Click **← My links**, then **Edit** in the `from-angular` row. The page shows **Short code: from-angular. The code can't be changed.** and no alias field. Change the target to `https://angular.dev/overview` and click **Save**. Click the short link once more: it now opens the new target. The Admin API removed the old target from the Redis cache when you saved (Module 5).

**Delete.** Click **Delete** in the row of the random-code link and confirm. The row disappears.

**Another user.** Each user only sees their own links. That rule lives in the Admin API (Module 9), and now you can see it through the UI.

1. Note the number in the address of alice's stats page, `http://localhost:4200/links/<id>/stats`. Click **Stats** on `from-angular` again if you need to see it.
2. Open an **InPrivate** window (Edge) or an **Incognito** window (Chrome). The shortcut is `Ctrl+Shift+N` in both. A normal window won't do: Keycloak's session cookie would sign you in as alice again without asking.
3. Go to `http://localhost:4200` and sign in with user name `bob` and password `bob`.

**✅ Checkpoint:** the header says **Signed in as bob**, and bob's list does not contain `from-angular`.

4. Still in bob's window, go to `http://localhost:4200/links/<id>/stats` with alice's number.

**✅ Checkpoint:** the page says **This link does not exist, or it is not yours.**

The guard let bob in, because bob is signed in. The interceptor sent bob's token. The Admin API looked for a link with that id **and** bob's user id as owner, found none, and answered `404`. This is what "the guard is not the security boundary" means in practice. Close bob's window.

## 10.15 Find the browser's request in the dashboard

You saw the API calls from the browser's side in the Network tab. Now find the same calls from the server's side.

1. In the Aspire dashboard, open the **Traces** tab.
2. Click **admin-api** in the resource list.
3. The list is full of `XREADGROUP` traces from the click consumer (Module 7). Type `api/links` in the **Filter** box above the trace list (top right, next to the **Type** list, not the box above the resource list on the left).

You now see one trace for every call the Angular app made: `admin-api: GET api/links`, `admin-api: POST api/links`, `admin-api: GET api/links/{id:int}/stats`, and so on.

4. Click an `admin-api: POST api/links` trace whose **Spans** column lists `shortlydb` and `redis`. (A `POST` that failed validation, such as the one with the `admin` alias, lists only `admin-api`.)

![A trace of POST api/links in the Aspire dashboard with spans for admin-api, the database and Redis](images/m10-trace-browser-api-call.png)

The trace has three spans: `POST api/links` in `admin-api`, an `INSERT` to `shortlydb`, and an `UNLINK` to `redis` (the span's name is `DATA redis UNLINK`). You have seen this trace before, in Module 5, when the request came from an `.http` file.

The picture shows the trace after the next step as well: the three spans in the middle, and the details of the first span in the panel on the right. It also shows what the wrong filter box does. The box on the left contains `api/links` there, and the resource list under it says **No resources found**, because that box filters resources, not traces. Leave that box empty.

5. Click the first span, `POST api/links`, to open its details, and find these attributes. When the details panel is narrow, the dashboard cuts long names short, as in the picture: `http.response.sta…` and `user_agent.origin…`.

| Attribute | Value | What it tells you |
|---|---|---|
| `url.path` | `/api/links` | The same path the browser called on port 4200. |
| `http.response.status_code` | `201` | The same status the Network tab showed. |
| `user_agent.original` | `Mozilla/5.0 (Windows NT 10.0; …` | Your browser. The dev proxy passed the browser's headers on, including `Authorization`. |

**✅ Checkpoint:** you found a `POST api/links` trace whose first span has your browser's name in `user_agent.original`.

Two things are worth noticing:

- **The trace starts at `admin-api`.** There is no span for the browser or for `web`. A trace can only include the parts of a system that send telemetry, and neither the browser nor `ng serve` does. If you select `web` in the resource list of the Traces tab, the list is empty.
- **The first API call with a token is different.** Go back to the trace list (the filter `api/links` is still there) and look at the oldest `admin-api: GET api/links` traces. Find the one whose **Spans** column lists `keycloak`. It is the only one, and it is the first call that carried a token: the browser's call right after you signed in in 10.13. It is not the oldest trace in the list. The `GET api/links` trace before it is your `curl.exe` check from 10.12. That call had no token, so the Admin API answered `401` without having anything to validate, and its trace lists only `admin-api`. Open the trace with `keycloak`: it has two extra spans that go to `keycloak`, and it took much longer than the later ones. This is the Admin API downloading the realm's discovery document and signing keys the first time it has to validate a token (Module 9). After that it keeps them in memory, and the later traces have no Keycloak spans. The Admin API validates tokens on its own, without asking Keycloak about each one.

## 10.16 Token renewal and sign-out

**Renewal.** An access token lives 5 minutes, yet a user who works for an hour is never interrupted. See why:

1. In alice's tab, open the Network tab of the developer tools again and type `token` in the Filter box.
2. Leave the tab open and in front for 5 minutes. (Browsers slow down timers in background tabs, so a hidden tab may renew late.)

**✅ Checkpoint:** about 4.5 minutes after sign-in (or after the previous renewal) a new `token` entry appears, without any redirect and without the page reloading. Its **Payload** shows `grant_type=refresh_token`, the `client_id` and the refresh token. Its **Response** has a new `access_token`.

This is the refresh token grant. The library traded the refresh token for a fresh access token, in the background. It works as long as the Keycloak session lives. After 30 idle minutes (`ssoSessionIdleTimeout`) Keycloak refuses the refresh token, and the next page change sends the user to the sign-in page.

**Sign-out.**

3. Remove the filter text, make sure **Preserve log** is still ticked, and click **Sign out** in the app's header.

**✅ Checkpoint:** you are on Keycloak's sign-in page again, and the Network list shows, in this order:

| Entry | What it is |
|---|---|
| `revoke` (twice) | `logoffAndRevokeTokens` asked Keycloak's revocation endpoint to invalidate the refresh token and the access token. |
| `logout?id_token_hint=…&post_logout_redirect_uri=…` | The browser was sent to Keycloak's end-session endpoint. The Keycloak session is over. The ID token tells Keycloak whose session to end, so it doesn't have to ask. |
| `localhost` (the app, loaded from `http://localhost:4200/`) | Keycloak redirected back to `postLogoutRedirectUri`. |
| `auth?client_id=shortly-web&…` | The route guard found no signed-in user and started a new sign-in. This time Keycloak has no session, so it shows the sign-in page. |

4. Press the browser's **Back** button. You do not get the link list back. The app loads, finds no tokens, and sends you to the sign-in page again.

Stop the application: press `Ctrl+C` in the terminal where `aspire run` is running.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Keycloak shows **Invalid parameter: redirect_uri** | The app was not opened on `http://localhost:4200`. | Use exactly `http://localhost:4200` (not `127.0.0.1`, not another port). Check `.WithHttpEndpoint(port: 4200, isProxied: false)` in `AppHost.cs` and `"port": 4200` in `angular.json`. |
| Keycloak shows **Client not found.** | `clientId` in `shortly-web/public/config.json` is not `shortly-web`. | Fix the file and reload the page. No restart is needed. |
| The page stays empty and the browser console shows a failed request to `…/.well-known/openid-configuration` | `authority` in `config.json` is wrong (the answer is `404`), Keycloak is not running, or the browser doesn't trust Keycloak's certificate. | Compare `authority` with `https://localhost:8080/realms/shortly`. Check that `keycloak` is Running in the dashboard. Open `https://localhost:8080/realms/shortly` in the browser: if you get a certificate warning, trust the development certificate again ([Module 0](00-introduction.md)). |
| After signing in you are sent to Keycloak again and again, or the page stays empty, and the console shows a CORS error for `…/token` | The client's **Web origins** does not allow `http://localhost:4200`. | Check `"webOrigins": [ "+" ]` and `"redirectUris"` in `Shortly.AppHost/Realms/shortly-realm.json` (Module 9). |
| `web` fails to start, and its console log says `Port 4200 is already in use` | Another `ng serve` or another program uses the port. | Find it with `Get-NetTCPConnection -LocalPort 4200 -State Listen`, look up the process with `Get-Process -Id <OwningProcess>`, and stop it. Then start `web` again from the dashboard. |
| `web` fails to start with a TypeScript or template error in its console log | A file differs from this module. | The error names the file and line. Run `npx ng build` in `shortly-web` to see the same error in your terminal. |
| The list says **The request failed (HTTP 404).**, and `[proxy]` is not in the `web` console log | `proxyConfig` is missing in `angular.json`, so the dev server answers `/api/...` itself. | Redo the `angular.json` change in 10.2 and restart the `web` resource. |
| `/api/...` calls answer `500`, and the `web` console log says `http proxy error` | The Admin API is not running, or `secure: false` is missing in `proxy.conf.mjs`. | Check `admin-api` in the dashboard, and compare `proxy.conf.mjs` with 10.2. |
| Every `/api/` call answers `401` although you are signed in | The Admin API refuses the token. | The reason is in the `WWW-Authenticate` response header: in the developer tools, open the **Network** tab, click the failed `links?take=200` request and read the header under **Headers** → Response Headers (for example `error_description="The audience ... is invalid"`). Then go through the troubleshooting of [Module 9](09-secure-the-admin-api.md) (audience, issuer, signature key). At the default log levels the `admin-api` structured logs contain nothing about a refused token; section 9.16 of Module 9 shows how to turn those log entries on. |
| A short link shows **localhost refused to connect** | `shortUrlBase` in `config.json` has a port the Redirect API doesn't use. | Compare it with the `https` address of `redirect-api` in the dashboard, fix `config.json` and reload the page. |
| `ng test` fails with an error in `app.spec.ts` | The test for the old welcome page still exists. | Delete `shortly-web/src/app/app.spec.ts` (10.11). |
| The stats show today's clicks on yesterday's or tomorrow's column | The chart uses UTC days, like the API (Module 7). | Nothing to fix. |

## Recap

You built the Shortly user interface, and with it the last piece of the sign-in story:

- The Angular app is a **public client**. It has no secret. PKCE protects the code exchange instead.
- A certified library runs the **authorization code flow with PKCE**: the redirect to Keycloak, the code in the callback address, the token request with the code verifier, and validation of the ID token. You watched every step in the Network tab and matched it to what you did by hand in Module 8.
- The tokens live in `sessionStorage`. That is convenient, and readable by any script in the page. Short-lived access tokens, a refresh token bound to the Keycloak session, revocation at sign-out and sending the token only to `/api/` keep the risk small.
- The **route guard** starts the sign-in, and the **interceptor** attaches the token. Both are convenience. The Admin API's token validation is the protection, and it held when you called the API with `curl.exe` and when bob asked for alice's link.
- The app's sign-in settings and the Keycloak client are two halves of one agreement: redirect URIs, web origins, PKCE, post-logout redirect URIs. Each mismatch has its own recognizable error.
- **Aspire** runs the dev server as a JavaScript resource with `AddJavaScriptApp`, on a fixed, unproxied port because Keycloak must know the address. `WithReference(adminApi)` became environment variables that the dev proxy reads, so the browser only ever talks to its own origin and to Keycloak.
- A call from the browser shows up in the dashboard as a trace that starts at `admin-api`, with the browser's user agent on the first span.

## Check your understanding

**1. The Angular app has no client secret. What stops someone who intercepts the authorization code from exchanging it for tokens?**

<details><summary>Answer</summary>

PKCE. The token request must include the code verifier, and Keycloak checks that its S256 hash equals the code challenge from the authorization request. The verifier never leaves the browser tab that started the sign-in (it is kept in `sessionStorage`), so a stolen code alone is worthless. The code is also short-lived and can be used only once.

</details>

**2. A colleague changes the dev server port to 4300 in `angular.json` and in `AppHost.cs`, and changes nothing else. What happens when they open the app, and what else must change?**

<details><summary>Answer</summary>

The app loads and redirects to Keycloak with `redirect_uri=http://localhost:4300/`. Keycloak shows **Invalid parameter: redirect_uri**, because the `shortly-web` client only allows `http://localhost:4200/*`. The client must be updated too: **Valid redirect URIs** and **Valid post logout redirect URIs** (`redirectUris` and `post.logout.redirect.uris` in the realm file). **Web origins** is `+`, so it follows the redirect URIs by itself.

</details>

**3. Someone removes `canActivate: [autoLoginPartialRoutesGuard]` from the `links` route. Can a user who is not signed in now see other people's links?**

<details><summary>Answer</summary>

No. Without the guard the page is shown, but its call to `/api/links` has no token (there is none to attach), and the Admin API answers `401`. The page shows an error instead of data. The guard is a convenience that starts the sign-in. The data is protected by the token validation in the Admin API.

</details>

**4. The Admin API has no CORS configuration, yet the browser app can call it. Keycloak needed the Web origins setting. Why the difference?**

<details><summary>Answer</summary>

The app calls the Admin API through the dev proxy, on its own origin (`http://localhost:4200/api/...`). To the browser that is a same-origin request, so CORS does not apply. The token request goes directly from `http://localhost:4200` to `https://localhost:8080`, a different origin. The browser only lets the app read that response if Keycloak sends an `Access-Control-Allow-Origin` header for the app's origin, which is what **Web origins** controls.

</details>

**5. How does the dev proxy know the Admin API's address, and where can you see the value?**

<details><summary>Answer</summary>

`WithReference(adminApi)` on the `web` resource makes Aspire start the dev server with the Admin API's endpoints in environment variables: `ADMIN_API_HTTPS`, `ADMIN_API_HTTP`, and the same in the `services__admin-api__…` format. `proxy.conf.mjs` reads `ADMIN_API_HTTPS`. You can see the variables in the dashboard on the `web` resource, under **Environment variables**, and the chosen address in the `[proxy] /api -> …` line of the console log.

</details>

## Commit

In the `Shortly` folder:

```powershell
git add Shortly.AppHost/AppHost.cs shortly-web
git status
```

`git status` should list, as changes to be committed: `Shortly.AppHost/AppHost.cs`, and in `shortly-web`: `angular.json`, `package.json`, `package-lock.json`, `src/index.html`, `src/styles.scss`, `src/app/app.config.ts`, `src/app/app.html`, `src/app/app.routes.ts`, `src/app/app.scss` and `src/app/app.ts` as modified; `proxy.conf.mjs`, `public/config.json`, `src/app/auth/auth-config.ts`, `src/app/config/runtime-config.ts` and the five files in `src/app/links` as new; and `src/app/app.spec.ts` as deleted.

```powershell
git commit -m "Angular frontend: Keycloak sign-in with PKCE, link list, create/edit with alias, stats; dev proxy to the Admin API"
```

---

Next: [Module 11: Deploy with Docker Compose](11-deploy-with-docker-compose.md)
