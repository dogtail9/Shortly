# Module 9: Secure the Admin API

> **Time:** about 75 minutes · **You need:** Module 8 finished

## What you'll learn

- Why a realm that was clicked together is not good enough, and how to describe it in a file that lives in the repository
- How Aspire hands that file to the Keycloak container, and why Keycloak imports it only once
- How an ASP.NET Core API validates access tokens with the JWT bearer handler: where it gets Keycloak's keys from, and what it checks on every request
- The difference between `401 Unauthorized` and `403 Forbidden`
- How the owner of a link comes from the `sub` claim of the token
- How to get a real access token for manual tests without weakening the realm, and how to see a rejected request in the Aspire dashboard

## Where you are

You finished [module 8](08-oauth-oidc-and-keycloak.md): Keycloak has a `shortly` realm that you built by hand, with the clients `shortly-web` and `shortly-api`, an audience mapper and the users `alice` and `bob`. You walked the authorization code flow and read the tokens. The repository has not changed since module 7: the Admin API still accepts every request and treats everybody as `dev-user`.

Check your starting point. In the `Shortly` folder:

```powershell
git status --short
(Invoke-RestMethod https://localhost:8080/realms/shortly/.well-known/openid-configuration).issuer
```

The first command prints nothing. The second prints the issuer of your hand-made realm:

```text
https://localhost:8080/realms/shortly
```

> **Note:** If the second command fails because nothing answers on port 8080, the Keycloak container isn't running, for example after a restart of Windows. That is fine. `aspire run` in 9.3 starts it, and the realm is still in its data volume.

This module has two halves. In 9.1 to 9.5 the realm becomes a file. In 9.6 to 9.16 the Admin API starts to demand tokens.

## Concepts

The theory of tokens and their validation is in [module 8](08-oauth-oidc-and-keycloak.md#how-an-api-validates-a-token-without-calling-keycloak). This section adds what you need to put it into code.

### Configuration as code

Your realm works, but it has three problems:

- **Nobody else has it.** A colleague who clones the repository and runs `aspire run` gets a Keycloak without a `shortly` realm. So does a build server, and so do you after you reset your Docker volumes.
- **Nobody can review it.** Was PKCE required? Was the password grant off? The answers are behind fifty clicks in an admin console, not in a pull request.
- **It can drift.** One click in the wrong place changes the security of the system, and no history shows it.

The fix is the same as for database schemas (migrations, [module 3](03-data-layer.md)) and for the infrastructure (the AppHost, [module 2](02-model-the-apphost.md)): describe the wanted state in a file, keep the file in git, and let a tool apply it. For Keycloak the file is a **realm import file**: a JSON document with the realm's settings, clients and users.

### How the file gets into Keycloak

Keycloak can import realm files when it starts. Aspire's Keycloak integration connects the two ends with one method, `WithRealmImport`:

```text
 Shortly.AppHost/Realms/shortly-realm.json                 (in git)
        │
        │  WithRealmImport("./Realms"): when Aspire creates the container,
        │  it copies the files of the folder into it
        ▼
 /opt/keycloak/data/import/shortly-realm.json              (in the container)
        │
        │  Keycloak starts with the argument --import-realm
        ▼
 Is there a realm named "shortly" in Keycloak's database?
        ├── no  ──► create it from the file     log: Realm 'shortly' imported
        └── yes ──► do nothing                  log: Realm 'shortly' already exists. Import skipped
```

Two consequences that surprise people:

- **The file is the initial state, not a live configuration.** Keycloak reads it only when the realm doesn't exist. Later edits to the file change nothing in a Keycloak that already has the realm. To apply the file again, you delete the realm and restart Keycloak. You do exactly that in 9.4.
- **Nothing flows back.** What you change in the admin console stays in Keycloak's database, which is in the data volume. If a change should survive, you must also write it into the file.

### How ASP.NET Core validates a bearer token

Two pieces of middleware sit in front of the controllers. They answer two different questions:

```text
 request ──► UseAuthentication ─────────► UseAuthorization ─────────► controller
             "Who is calling?"            "May this caller do this?"

             Reads "Authorization:        Looks at the endpoint's requirements.
             Bearer <token>", validates   Shortly has one: an authenticated user.
             the token and fills          No user        ──► 401
             HttpContext.User.            Not allowed    ──► 403
             Never rejects a request.     Otherwise      ──► on to the controller
```

**Authentication** is done by a **handler**. For access tokens it is the **JWT bearer handler**, which is part of ASP.NET Core. You give it two facts: the **authority** (the address of the realm) and the **audience** (the name of this API). Everything else it finds out by itself:

1. The first time a request arrives with a token, the handler downloads the realm's discovery document from `<authority>/.well-known/openid-configuration`.
2. From it, it takes the `issuer` and the `jwks_uri`, and downloads the signing keys (the JWKS).
3. It keeps both in memory. It fetches them again from time to time, and earlier when a token names a signing key that it doesn't know.

On every request it then checks the token locally, exactly as module 8 described: signature (with the cached keys), issuer (`iss` equals the issuer from the discovery document), audience (`aud` contains the configured audience) and lifetime (`exp`).

> **Note:** The lifetime check has a tolerance, the **clock skew**. Two machines never have exactly the same time, so ASP.NET Core accepts a token for 5 more minutes after its `exp`. With Keycloak's 5-minute access tokens, a token is therefore usable for up to 10 minutes after it was issued. You measure this in 9.15.

The package `Aspire.Keycloak.Authentication` adds one thing on top of the standard handler: it sets the authority from the name of the Keycloak **resource** in the AppHost, and lets service discovery ([module 2](02-model-the-apphost.md)) turn that name into a real address. The API's code contains no URL of Keycloak.

### 401 and 403

| Status | Name | Means | In Shortly |
|---|---|---|---|
| `401` | Unauthorized | "I don't know who you are." No token, or a token that failed validation. The answer carries a `WWW-Authenticate: Bearer` header that says how to authenticate, and for a bad token also why it failed | Every request to `/api/...` without a valid token for `shortly-api` |
| `403` | Forbidden | "I know who you are, and you may not do this." The token is valid, but the user lacks a role, scope or other requirement | Never. Shortly has only one requirement: be signed in |

The name of `401` is misleading: it is about *authentication*. A client can fix a `401` by signing in again. It cannot fix a `403`, because signing in again gives the same user.

Shortly would return `403` if it had, for example, an endpoint only for administrators:

```csharp
// Not part of Shortly. Only an illustration: do not add it.
app.MapGet("/api/admin/all-links", ...).RequireAuthorization(policy => policy.RequireRole("admin"));
```

Alice with a valid token and without that role would get `403` there.

> **Note:** "Bob may not read Alice's link" is *not* a `403` in Shortly. Every query is filtered by the owner, so for Bob the link doesn't exist, and he gets `404`. A `403` would tell him that a link with this ID exists.

### Three ways to require a signed-in user

ASP.NET Core only demands authentication where an endpoint asks for it:

| Way | Effect |
|---|---|
| `[Authorize]` on a controller or action | That controller or action requires a user. Easy to forget on a new controller |
| `app.MapControllers().RequireAuthorization()` | Every controller action requires a user, as if each controller had `[Authorize]`. A new controller is protected from the start. `[AllowAnonymous]` on an action opens an exception |
| A fallback policy in `AddAuthorization` | *Every* endpoint of the application requires a user, also those that are not controllers |

Shortly uses the second way. The third would also lock the health endpoints `/health` and `/alive`. Their callers are Aspire, Docker and load balancers, which have no user and no token, so those endpoints must stay open. The Redirect API stays open as a whole: a short link that asked visitors to sign in would be useless. It doesn't get any authentication code.

## 9.1 Write the realm file

You describe the realm from module 8 in a JSON file. In 8.14 you saw Keycloak's own export: about 2,500 lines, because it contains every default. An import file only needs what you care about. Keycloak fills in the rest.

Create the folder `Shortly.AppHost/Realms`, and in it the file `shortly-realm.json`:

```json
{
  "realm": "shortly",
  "displayName": "Shortly",
  "enabled": true,
  "sslRequired": "external",
  "registrationAllowed": false,
  "loginWithEmailAllowed": true,
  "duplicateEmailsAllowed": false,
  "resetPasswordAllowed": false,
  "bruteForceProtected": true,
  "accessTokenLifespan": 300,
  "ssoSessionIdleTimeout": 1800,
  "clients": [
    {
      "clientId": "shortly-web",
      "name": "Shortly web app",
      "enabled": true,
      "protocol": "openid-connect",
      "publicClient": true,
      "standardFlowEnabled": true,
      "implicitFlowEnabled": false,
      "directAccessGrantsEnabled": false,
      "serviceAccountsEnabled": false,
      "frontchannelLogout": true,
      "rootUrl": "http://localhost:4200",
      "baseUrl": "/",
      "redirectUris": [ "http://localhost:4200/*" ],
      "webOrigins": [ "+" ],
      "attributes": {
        "pkce.code.challenge.method": "S256",
        "post.logout.redirect.uris": "http://localhost:4200/*"
      },
      "protocolMappers": [
        {
          "name": "shortly-api audience",
          "protocol": "openid-connect",
          "protocolMapper": "oidc-audience-mapper",
          "consentRequired": false,
          "config": {
            "included.client.audience": "shortly-api",
            "access.token.claim": "true",
            "id.token.claim": "false",
            "introspection.token.claim": "true"
          }
        }
      ]
    },
    {
      "clientId": "shortly-api",
      "name": "Shortly Admin API",
      "enabled": true,
      "protocol": "openid-connect",
      "bearerOnly": true,
      "publicClient": false,
      "standardFlowEnabled": false,
      "implicitFlowEnabled": false,
      "directAccessGrantsEnabled": false,
      "serviceAccountsEnabled": false
    }
  ],
  "users": [
    {
      "id": "a11ce000-0000-4000-8000-000000000001",
      "username": "alice",
      "enabled": true,
      "email": "alice@shortly.test",
      "emailVerified": true,
      "firstName": "Alice",
      "lastName": "Developer",
      "credentials": [ { "type": "password", "value": "alice", "temporary": false } ]
    },
    {
      "id": "b0b00000-0000-4000-8000-000000000002",
      "username": "bob",
      "enabled": true,
      "email": "bob@shortly.test",
      "emailVerified": true,
      "firstName": "Bob",
      "lastName": "Developer",
      "credentials": [ { "type": "password", "value": "bob", "temporary": false } ]
    }
  ]
}
```

Every part of the file is something you clicked in module 8:

| In the file | In the admin console (module 8) |
|---|---|
| `"realm"`, `"displayName"` | **Realm name** and **Display name** (8.2) |
| `"sslRequired": "external"` | **Require SSL**: External requests (8.2) |
| `"registrationAllowed"`, `"resetPasswordAllowed"`, `"loginWithEmailAllowed"`, `"duplicateEmailsAllowed"` | **Realm settings** → **Login**: User registration Off, Forgot password Off, Login with email On (8.2), and on the same tab Duplicate emails Off |
| `"bruteForceProtected": true` | **Brute Force Mode**: Lockout temporarily (8.2) |
| `"accessTokenLifespan": 300` | **Access Token Lifespan**: 5 minutes, written in seconds (8.2) |
| `"ssoSessionIdleTimeout": 1800` | **SSO Session Idle**: 30 minutes, written in seconds (8.2) |
| `"publicClient": true` | **Client authentication** Off (8.3) |
| `"standardFlowEnabled"`, `"implicitFlowEnabled"`, `"directAccessGrantsEnabled"`, `"serviceAccountsEnabled"` | The boxes under **Authentication flow**: Standard flow, Implicit flow, Direct access grants, Service account roles (8.3) |
| `"pkce.code.challenge.method": "S256"` | **Require PKCE** On, **PKCE Method** S256 (8.3) |
| `"rootUrl"`, `"baseUrl"`, `"redirectUris"`, `"post.logout.redirect.uris"`, `"webOrigins"` | **Root URL**, **Home URL**, **Valid redirect URIs**, **Valid post logout redirect URIs**, **Web origins** (8.3) |
| `"protocolMappers"` with `"oidc-audience-mapper"` | The mapper of type **Audience** in `shortly-web-dedicated` (8.5). `"included.client.audience"` is **Included Client Audience**, and the three `...token.claim` entries are the switches **Add to access token**, **Add to ID token** and **Add to token introspection** |
| The second client | `shortly-api` (8.4) |
| `"users"` with `"emailVerified": true` and `"temporary": false` | The users with **Email verified** On and a password with **Temporary** Off (8.6) |

Some settings are Keycloak's defaults and would not have to be in the file, for example the two lifetimes. They are written out on purpose: the file then *states* the security-relevant settings, and a later change of Keycloak's defaults cannot change them silently.

Three things in the file differ from what you built by hand:

- **`"bearerOnly": true` on `shortly-api`.** The admin console has no switch for it. It says in one word what you approximated in 8.4 by turning every flow off: this client never signs anybody in, it only receives tokens.
- **Fixed user IDs.** In 8.6 Keycloak generated a random GUID for each user. Here the IDs are in the file. The ID becomes the `sub` claim, and from this module on it is stored as the `OwnerId` of every link. With fixed IDs, Alice is the same user on every machine and after every new import, and her links stay hers.
- **Passwords in clear text.** Keycloak hashes them during the import, but the file in your repository shows them to everybody who can read the repository. That is acceptable for exactly two development users whose passwords equal their names. Real users never belong in a realm file. They are created in Keycloak, or they register themselves.

The file has no roles and doesn't give the users any. The users you created by hand had Keycloak's default roles, which is why their tokens carried `account` as a second audience (8.10). You will see the difference in 9.13.

> **✅ Checkpoint:** `Shortly.AppHost/Realms/shortly-realm.json` exists, and your editor shows no JSON syntax error in it. It is 83 lines long.

## 9.2 Tell the AppHost to import the file

Open `Shortly.AppHost/AppHost.cs` and find the Keycloak block:

```csharp
// Fixed host port so the token issuer URL stays the same between runs (module 9).
var keycloak = builder.AddKeycloak("keycloak", port: 8080)
    .WithDataVolume()
    .WithLifetime(ContainerLifetime.Persistent);
```

Replace these four lines with:

```csharp
// Fixed host port so the token issuer URL (https://localhost:8080/realms/shortly) stays the same between runs.
// The realm import creates the "shortly" realm on the first start (module 9).
var keycloak = builder.AddKeycloak("keycloak", port: 8080)
    .WithDataVolume()
    .WithRealmImport("./Realms")
    .WithLifetime(ContainerLifetime.Persistent);
```

Nothing else in the file changes.

What `WithRealmImport("./Realms")` does:

- The path is relative to the AppHost project folder, so it means `Shortly.AppHost/Realms`. Every `.json` file in the folder is offered to Keycloak.
- When Aspire **creates** the Keycloak container, it copies the files into the container's folder `/opt/keycloak/data/import`, and it starts Keycloak with the extra argument `--import-realm`.
- The files are *copied*, not mounted. A running container doesn't see later edits to the file. It gets the current files the next time Aspire starts it, which is why changing a realm always ends with a restart of the `keycloak` resource (9.4).
- Adding `WithRealmImport` changes the container's configuration, and when the configuration changes, Aspire replaces the container on the next run ([module 2](02-model-the-apphost.md#the-lifetime-of-a-container-and-the-lifetime-of-its-data)). You see that in 9.3. Editing the realm file later does not replace the container.

The Admin API needs no change in the AppHost. It has had `.WithReference(keycloak)` and `.WaitFor(keycloak)` since module 2. You use that reference in 9.8.

> **✅ Checkpoint:** The Keycloak block has six lines: two comment lines and four code lines, and the third code line is `.WithRealmImport("./Realms")`.

## 9.3 Start, and watch Keycloak skip the import

Before you remove the hand-made realm, watch what Keycloak does when a realm with the same name already exists.

In the `Shortly` folder, start the AppHost in a terminal that you leave open:

```powershell
aspire run
```

Open the dashboard and wait until `keycloak` is **Running**. This takes about 30 seconds longer than usual: `WithRealmImport` changed the container's configuration, so Aspire removes the old Keycloak container and creates a new one. The data volume stays, and with it your hand-made realm.

Open a **second terminal** in the `Shortly` folder and look at the new container with Docker:

```powershell
$keycloak = docker ps --filter "name=^keycloak-" --format "{{.Names}}"
docker ps --filter "name=$keycloak" --format "table {{.Names}}\t{{.Status}}"
docker inspect $keycloak --format "{{json .Args}}"
docker exec $keycloak ls /opt/keycloak/data/import
```

Expected, with your own container name:

```text
NAMES               STATUS
keycloak-ed5afc8a   Up About a minute
["start-dev","--import-realm"]
shortly-realm.json
```

- **STATUS** shows a container that is about a minute old, while `sql` and `redis` (run `docker ps`) may have been up for hours. It is a new container.
- **`--import-realm`** is the argument Aspire added. `start-dev` was there before: it starts Keycloak in development mode.
- **`shortly-realm.json`** is your file, inside the container.

Now ask Keycloak what it did with the file:

```powershell
aspire logs keycloak | Select-String "Realm 'shortly'"
```

Expected: one line that ends like this:

```text
... Realm 'shortly' already exists. Import skipped
```

Keycloak found your file, found a realm with the same name in its database, and left the realm alone. If the import overwrote existing realms, every restart would throw away the users who registered and the settings an administrator changed. So it never does.

> **Note:** If the line says `Realm 'shortly' imported` instead, your Keycloak had no `shortly` realm, for example because you reset the volumes after module 8. Then the file has already been imported. Read 9.4 without doing it, and continue with 9.5.

> **✅ Checkpoint:** The import folder in the container contains `shortly-realm.json`, and the Keycloak log says `Realm 'shortly' already exists. Import skipped`.

## 9.4 Delete the hand-made realm and import the file

You now replace the realm you clicked together with the one from the file. This is also the procedure for applying a changed realm file later.

**Delete the realm:**

1. Open **https://localhost:8080** and sign in as `admin` if Keycloak asks. The password is the value of `KC_BOOTSTRAP_ADMIN_PASSWORD` in the dashboard (8.1), or run `aspire secret get Parameters:keycloak-password` in the second terminal.
2. Click **Manage realms** in the menu on the left, then click **shortly** in the list. The top of the menu says **Shortly** / **Current realm**.
3. Click **Realm settings** in the menu on the left.
4. Open the **Action** dropdown at the top right of the page and choose **Delete**.
5. Keycloak asks **Delete realm?** and warns: *If you delete a realm, all associated data will be removed.* Click **Delete**.

![The Delete realm confirmation dialog on the Realm settings page](images/m09-delete-realm.png)

Keycloak shows *The realm has been deleted* and switches to the `master` realm. Everything from module 8 is gone: both clients, the mapper, Alice and Bob, their sessions and the recorded events. Confirm it in the second terminal:

```powershell
curl.exe -s https://localhost:8080/realms/shortly/.well-known/openid-configuration
```

```text
{"error":"Realm does not exist"}
```

> **Note:** Make sure you delete `shortly` and not `master`. Check the name at the top of the menu before step 4.

**Restart Keycloak.** The import runs only when Keycloak starts.

1. In the Aspire dashboard, on the **Overview** page, find the `keycloak` row.
2. Click the **…** button at the end of the row and choose **Restart**.
3. Wait until `keycloak` is **Running** again. This takes about 20 seconds.

> **Tip:** The same from the second terminal: `aspire resource keycloak restart`.

Ask Keycloak again what it did:

```powershell
aspire logs keycloak | Select-String "Realm 'shortly'"
```

Expected: the last line that the command prints ends with

```text
... Realm 'shortly' imported
```

If the line isn't there yet, Keycloak is still starting. Wait a few seconds and run the command again.

> **✅ Checkpoint:** The Keycloak log contains `Realm 'shortly' imported`, and this prints `https://localhost:8080/realms/shortly`:
>
> ```powershell
> (Invoke-RestMethod https://localhost:8080/realms/shortly/.well-known/openid-configuration).issuer
> ```

## 9.5 Look at the imported realm

The realm now comes from 83 lines of JSON. Check that it is what you built by hand, and find the differences.

Go back to the admin console and reload the page. Sign in again if Keycloak asks. Click **Manage realms**, then **shortly**.

**The user IDs are the ones from the file.** Click **Users** in the menu on the left, then **alice**.

![The details of the imported user alice with the fixed ID](images/m09-imported-user.png)

The **ID** is `a11ce000-0000-4000-8000-000000000001`, exactly as in the file. **Email verified** is **On**, and **Required user actions** is empty.

**Go through the rest.** Each line names a place to look and what you should find there:

| Where | What you find |
|---|---|
| **Clients** → **shortly-web** → **Settings** tab | **Valid redirect URIs** `http://localhost:4200/*`, **Web origins** `+`. Under **Capability config**: **Client authentication** Off, only **Standard flow** checked, **Require PKCE** On, **PKCE Method** S256 |
| **Clients** → **shortly-web** → **Client scopes** tab → **shortly-web-dedicated** | One mapper: `shortly-api audience`, type *Audience* |
| **Clients** → **shortly-api** | The **Settings** tab has no **Capability config** section, and the client has no **Client scopes** tab. That is how the console shows a bearer-only client: there is nothing to configure about flows and tokens |
| **Users** → **alice** → **Role mapping** tab | *No roles for this user*. The file assigns none |
| **Realm settings** → **Security defenses** → **Brute force detection** | **Brute Force Mode** is **Lockout temporarily** |
| **Realm settings** → **Events** → **User events settings** | **Save events** is **Off**. You turned it on by hand in 8.7, the file doesn't mention it, and so it is gone |

The last row shows the rule from Concepts once more: the realm now contains what the file says, and nothing else. A setting that should survive must be in the file.

> **Note:** A realm that is created again also gets **new signing keys**. Tokens from module 8, if you still had one, are worthless now: no key of the new realm matches their signature.

Stop the AppHost with `Ctrl+C` in the first terminal. The next steps change code.

> **✅ Checkpoint:** In the `shortly` realm, alice's **ID** is `a11ce000-0000-4000-8000-000000000001`, and `shortly-web-dedicated` has the mapper `shortly-api audience`.

## 9.6 Add the Keycloak authentication package

Now the second half: the Admin API. It needs one package. Run in the `Shortly` folder:

```powershell
dotnet add Shortly.Admin.Api package Aspire.Keycloak.Authentication --version 17.0.1-preview.1.26602.2
```

This is a **client integration**, like the ones for SQL Server and Redis that you added in [module 5](05-admin-api.md): a package for a service that *uses* a resource. Its counterpart in the AppHost is the hosting integration `Aspire.Hosting.Keycloak` from [module 2](02-model-the-apphost.md), which has the same version. Both are still previews, which is why the version is pinned exactly: a preview may change its API in a later release. The package is small. It brings ASP.NET Core's JWT bearer handler and the extension method `AddKeycloakJwtBearer`, which you use in 9.8.

> **✅ Checkpoint:** `Shortly.Admin.Api/Shortly.Admin.Api.csproj` contains the line `<PackageReference Include="Aspire.Keycloak.Authentication" Version="17.0.1-preview.1.26602.2" />`.

## 9.7 The current user comes from the token

In module 5 you gave the controllers an abstraction, `ICurrentUser`, and a placeholder implementation that always answered `dev-user`. Now you write the real one.

Replace the whole content of `Shortly.Admin.Api/Links/CurrentUser.cs` with:

```csharp
using System.Security.Claims;

namespace Shortly.Admin.Api.Links;

/// <summary>The user the request is made for. Links are always scoped to this id.</summary>
public interface ICurrentUser
{
    string Id { get; }
}

/// <summary>
/// The signed-in user: the "sub" claim of the validated access token, which is the Keycloak user id.
/// Only used by controllers that require authorization, so the claim is always there.
/// </summary>
public sealed class HttpContextCurrentUser(IHttpContextAccessor httpContextAccessor) : ICurrentUser
{
    public string Id =>
        httpContextAccessor.HttpContext?.User.FindFirstValue("sub")
        ?? throw new InvalidOperationException("The request has no authenticated user with a 'sub' claim.");
}
```

What changed:

- The interface is the same. `LinksController` and `LinkStatsController` depend only on the interface, so neither of them changes. That was the reason for the abstraction.
- `DevelopmentCurrentUser` is gone. `HttpContextCurrentUser` reads the user of the current request. The authentication middleware puts the claims of the validated token into `HttpContext.User`, and `FindFirstValue("sub")` picks the user's Keycloak ID from them.
- **Why `sub`, and not the user name or the email address?** Both can change, and then the user would lose their links. The `sub` of a user never changes (module 8).
- The `throw` can only happen if a controller is reachable without authentication, which would be a bug. Failing loudly is better than storing a link without an owner.

The project doesn't build at the moment: `Program.cs` still registers `DevelopmentCurrentUser`. You fix that next.

> **✅ Checkpoint:** `CurrentUser.cs` contains the interface `ICurrentUser` and the class `HttpContextCurrentUser`, and no class named `DevelopmentCurrentUser`.

## 9.8 Validate tokens in `Program.cs`

Open `Shortly.Admin.Api/Program.cs` and make four changes.

**1.** Directly below the line

```csharp
builder.AddRedisClient("redis");
```

add an empty line and this block:

```csharp
// Access tokens from the "shortly" realm. "keycloak" is the AppHost resource name:
// the authority becomes https+http://keycloak/realms/shortly, resolved by service discovery.
builder.Services.AddAuthentication()
    .AddKeycloakJwtBearer("keycloak", realm: "shortly", options =>
    {
        // Only tokens meant for this API (added by the audience mapper on the shortly-web client).
        options.Audience = "shortly-api";

        // Keep the claim names from the token ("sub" instead of ClaimTypes.NameIdentifier).
        options.MapInboundClaims = false;

        // The check only sees the literal "https+http://" scheme and would throw on every request.
        // Service discovery picks the https endpoint, so the metadata is still fetched over HTTPS.
        options.RequireHttpsMetadata = false;
    });
builder.Services.AddAuthorization();
builder.Services.AddHttpContextAccessor();
```

**2.** Replace the line

```csharp
builder.Services.AddScoped<ICurrentUser, DevelopmentCurrentUser>();
```

with

```csharp
builder.Services.AddScoped<ICurrentUser, HttpContextCurrentUser>();
```

**3.** Directly above the line `app.UseAuthorization();` add this line:

```csharp
app.UseAuthentication();
```

**4.** Replace the line

```csharp
app.MapControllers();
```

with

```csharp
// Every controller requires a valid token. /health, /alive and /openapi stay anonymous.
app.MapControllers().RequireAuthorization();
```

The complete file now looks like this. Compare it with yours:

```csharp
using Shortly.Admin.Api.Clicks;
using Shortly.Admin.Api.Links;
using Shortly.Data;

var builder = WebApplication.CreateBuilder(args);

builder.AddServiceDefaults();

// SQL Server via EF Core and Redis, both configured from the AppHost references.
builder.AddSqlServerDbContext<ShortlyDbContext>("shortlydb");
builder.AddRedisClient("redis");

// Access tokens from the "shortly" realm. "keycloak" is the AppHost resource name:
// the authority becomes https+http://keycloak/realms/shortly, resolved by service discovery.
builder.Services.AddAuthentication()
    .AddKeycloakJwtBearer("keycloak", realm: "shortly", options =>
    {
        // Only tokens meant for this API (added by the audience mapper on the shortly-web client).
        options.Audience = "shortly-api";

        // Keep the claim names from the token ("sub" instead of ClaimTypes.NameIdentifier).
        options.MapInboundClaims = false;

        // The check only sees the literal "https+http://" scheme and would throw on every request.
        // Service discovery picks the https endpoint, so the metadata is still fetched over HTTPS.
        options.RequireHttpsMetadata = false;
    });
builder.Services.AddAuthorization();
builder.Services.AddHttpContextAccessor();

builder.Services.Configure<ShortLinkOptions>(builder.Configuration.GetSection(ShortLinkOptions.SectionName));
builder.Services.AddSingleton<ShortCodeGenerator>();
builder.Services.AddSingleton<LinkCache>();
builder.Services.AddScoped<ICurrentUser, HttpContextCurrentUser>();

// Writes clicks from the Redis Stream to SQL. Can move to its own worker later.
builder.Services.AddHostedService<ClickConsumer>();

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

app.UseAuthentication();
app.UseAuthorization();

// Every controller requires a valid token. /health, /alive and /openapi stay anonymous.
app.MapControllers().RequireAuthorization();

app.Run();
```

This is the code that connects the Admin API to everything you configured in Keycloak, so take it line by line.

**`AddAuthentication().AddKeycloakJwtBearer("keycloak", realm: "shortly", ...)`** registers the JWT bearer handler under the scheme name `Bearer`. It is the only authentication scheme of the application, so ASP.NET Core uses it for every request.

- `"keycloak"` is the **resource name** from `AddKeycloak("keycloak", ...)` in the AppHost, in the same way as `"shortlydb"` and `"redis"` two lines above.
- The package builds the authority `https+http://keycloak/realms/shortly` from the two arguments. That is not a real address. `keycloak` is a logical name, and `https+http` means "use the resource's `https` endpoint if it has one, otherwise `http`".
- Service discovery replaces the name when the handler downloads the discovery document. It looks for the environment variable `services__keycloak__https__0`, which the AppHost has been injecting since module 2 because of `.WithReference(keycloak)`. Its value is `https://localhost:8080`. You look at it in the dashboard in 9.10.
- So the handler fetches `https://localhost:8080/realms/shortly/.well-known/openid-configuration`, the document you read in 8.8, and from it the keys. No address of Keycloak is written in the API's code or configuration. In the deployment of [module 11](11-deploy-with-docker-compose.md) Keycloak has another address, and this code stays the same.

**`options.Audience = "shortly-api"`** is the audience check from module 8. A token is accepted only if its `aud` claim contains `shortly-api`, which is the name you gave the API with the `shortly-api` client, and which the audience mapper puts into the access tokens of `shortly-web`. Signature, issuer and lifetime need no line of code: the handler checks them by default.

**`options.MapInboundClaims = false`** switches off an old habit of ASP.NET Core. By default, the handler renames some claims to long names from an older standard, and `sub` would become `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/nameidentifier`. With `false`, the claims keep the names they have in the token, and `FindFirstValue("sub")` in `CurrentUser.cs` works.

**`options.RequireHttpsMetadata = false`** is needed because of the authority's unusual scheme. The handler refuses to download keys over plain HTTP, and it decides that by looking at the authority text: it accepts only text that starts with `https://`. The text `https+http://keycloak/...` fails that test, although the download does go over HTTPS after service discovery has resolved the name. Without this line, the handler throws on every request, and *every* endpoint of the API answers `500`, `/health` included.

> **Note:** In an application where you write the authority yourself as a normal `https://` address, leave `RequireHttpsMetadata` at its default `true`. If an attacker can change what the API downloads as "Keycloak's keys", the attacker can sign tokens that the API accepts.

**`AddAuthorization()`** registers the authorization services. **`AddHttpContextAccessor()`** registers `IHttpContextAccessor`, which `HttpContextCurrentUser` needs in order to reach the current request.

**`app.UseAuthentication()` before `app.UseAuthorization()`.** The order matters: authentication fills `HttpContext.User`, and authorization then decides on the basis of that user. In the wrong order, authorization would always see an anonymous user.

**`app.MapControllers().RequireAuthorization()`** makes every controller action require an authenticated user (Concepts, "Three ways to require a signed-in user"). The health endpoints come from `app.MapDefaultEndpoints()` and the OpenAPI document from `app.MapOpenApi()`. Both are mapped separately, so they stay open.

Nothing else in the Admin API needs a user. The click consumer from module 7 runs in the background, outside any request.

> **✅ Checkpoint:** `Program.cs` has the same content as the complete file above. `app.UseAuthentication();` stands directly above `app.UseAuthorization();`.

## 9.9 Update the `.http` file

From now on, every request to `/api/...` needs a token. You give the `.http` file a variable for the token, and you switch it to the API's `https` address.

Open `Shortly.Admin.Api/Shortly.Admin.Api.http`.

**The first line.** Change it to the `https` address of your Admin API. To find the address, open `Shortly.Admin.Api/Properties/launchSettings.json`, find the profile named `https`, and look at its `applicationUrl`. It holds two addresses separated by `;`. Use the one that starts with `https://`. The line then looks like this, with your own port number in place of `<port>`:

```http
@Shortly.Admin.Api_HostAddress = https://localhost:<port>
```

> **Why https now:** Until now the file used the `http` address, and the API answered with a `307` redirect to `https` (module 5). When an HTTP client follows a redirect to another address, it usually leaves out the `Authorization` header, so that a token is not handed to a server it wasn't meant for. The request would arrive at the `https` address without its token and get `401`. Going straight to `https` avoids the redirect.

**The rest of the file.** Delete everything below the first line. Leave one empty line after it, and put this there:

```http
# Paste an access token here. 9.11 shows how to get one with Get-AccessToken.
# Tokens expire after 5 minutes.
@token = paste-an-access-token-here

### List my links
GET {{Shortly.Admin.Api_HostAddress}}/api/links
Accept: application/json
Authorization: Bearer {{token}}

### Create a link with a generated code
POST {{Shortly.Admin.Api_HostAddress}}/api/links
Content-Type: application/json
Authorization: Bearer {{token}}

{
  "targetUrl": "https://learn.microsoft.com/dotnet/aspire"
}

### Create a link with a custom alias
POST {{Shortly.Admin.Api_HostAddress}}/api/links
Content-Type: application/json
Authorization: Bearer {{token}}

{
  "targetUrl": "https://angular.dev",
  "alias": "ng-docs"
}

### Get one link (use an id from the list)
GET {{Shortly.Admin.Api_HostAddress}}/api/links/2
Accept: application/json
Authorization: Bearer {{token}}

### Change the target URL
PUT {{Shortly.Admin.Api_HostAddress}}/api/links/2
Content-Type: application/json
Authorization: Bearer {{token}}

{
  "targetUrl": "https://aspire.dev"
}

### Delete a link
DELETE {{Shortly.Admin.Api_HostAddress}}/api/links/2
Authorization: Bearer {{token}}

### Click stats for a link (last 7 days)
GET {{Shortly.Admin.Api_HostAddress}}/api/links/2/stats?days=7
Accept: application/json
Authorization: Bearer {{token}}

### Health (SQL + Redis), no token needed
GET {{Shortly.Admin.Api_HostAddress}}/health

### Without a token: 401
GET {{Shortly.Admin.Api_HostAddress}}/api/links
```

What is new:

- `@token = ...` defines a second variable. Lines that start with `#` are comments.
- Every request to `/api/...` has the header `Authorization: Bearer {{token}}`. This is how an access token travels: in the `Authorization` header, after the word `Bearer`. "Bearer" means: whoever bears (holds) this token may use it.
- The last two requests have no such header on purpose: the health check, which doesn't need one, and a request that shows the `401`.

> **✅ Checkpoint:** The file starts with your `https` address, then defines `@token`, and has nine requests. The first seven have an `Authorization` line, and the last two don't.

## 9.10 Build and run

Make sure the AppHost is not running (you stopped it in 9.5). In the `Shortly` folder:

```powershell
dotnet build Shortly.sln
```

> **✅ Checkpoint:** The output ends with `Build succeeded.`, `0 Warning(s)` and `0 Error(s)`.

Start the system in the first terminal:

```powershell
aspire run
```

Open the dashboard and wait until `admin-api` and `redirect-api` are **Running**.

**See where the API will find Keycloak.** Click the name **admin-api** in the resource list, stay on the **Overview** tab, scroll to **Environment variables**, and type `keycloak` into the **Filter** box of that card. Find this variable:

```text
services__keycloak__https__0
```

Click the eye icon at the end of the row. The value is `https://localhost:8080`. This is what `.WithReference(keycloak)` in the AppHost produced, and what service discovery uses to resolve the name `keycloak` in the authority `https+http://keycloak/realms/shortly`. (The list also shows `KEYCLOAK_HTTP`. It holds the same address in a simpler format, for programs that don't use service discovery.)

> **✅ Checkpoint:** `admin-api` is **Running**, and its environment has `services__keycloak__https__0` with the value `https://localhost:8080`.

## 9.11 A helper that signs in for you

To call the API you need access tokens, again and again, because each lives five minutes. This step gives you a repeatable way to get one.

**Why not the quick way?** Many tutorials fetch a test token with the password grant: one request with user name and password to the token endpoint. Your realm refuses that. `directAccessGrantsEnabled` is `false` for `shortly-web`, and in 8.13 Keycloak answered such a request with `unauthorized_client`. You could switch the grant on to make testing easier. Don't: a development convenience would then be part of the realm file, and the realm would allow a flow in which applications see passwords. Keep the realm strict and get the token the proper way.

**The proper way** is the flow you walked by hand in 8.9. Its steps can be automated, because none of them needs a human: Keycloak's sign-in page is an HTML form, and submitting a form is an HTTP request. The helper below plays the browser and the user.

Create the file `shortly-helpers.ps1` in your **home folder**, not in the `Shortly` folder. Your home folder is what `$HOME` prints in PowerShell, for example `C:\Users\<your name>`.

> **Tip:** `code $HOME\shortly-helpers.ps1` opens the new file in VS Code.

```powershell
# Helpers for trying out the Shortly Admin API by hand (course module 9).
# Load them into a terminal with:   . $HOME\shortly-helpers.ps1

# The https addresses of YOUR admin-api and redirect-api (Aspire dashboard, Overview page).
$admin    = 'https://localhost:<port of admin-api>'
$redirect = 'https://localhost:<port of redirect-api>'

# Signs in the way you did by hand in module 8: authorization code flow with PKCE, client shortly-web.
# Returns the whole token response (access_token, id_token, refresh_token, expires_in, ...).
function Get-Tokens([string]$user, [string]$password) {
    $oidc = 'https://localhost:8080/realms/shortly/protocol/openid-connect'
    $redirectUri = 'http://localhost:4200/'

    # Step 1. PKCE: a random code verifier, and its SHA-256 hash as the code challenge.
    $verifier  = [Convert]::ToBase64String([Security.Cryptography.RandomNumberGenerator]::GetBytes(32)).TrimEnd('=').Replace('+', '-').Replace('/', '_')
    $challenge = [Convert]::ToBase64String([Security.Cryptography.SHA256]::HashData([Text.Encoding]::ASCII.GetBytes($verifier))).TrimEnd('=').Replace('+', '-').Replace('/', '_')

    # Step 2. The authorization request. Keycloak answers with its sign-in page. $session keeps Keycloak's cookies.
    $authorizeUrl = "$oidc/auth?client_id=shortly-web&response_type=code&scope=openid" +
        "&redirect_uri=$([uri]::EscapeDataString($redirectUri))&code_challenge=$challenge&code_challenge_method=S256"
    $signInPage = Invoke-WebRequest $authorizeUrl -SessionVariable session

    # Steps 3 and 4. Fill in the sign-in form: post user name and password to the form's address.
    $formUrl = [Net.WebUtility]::HtmlDecode([regex]::Match($signInPage.Content, 'action="([^"]+)"').Groups[1].Value)
    $answer = Invoke-WebRequest $formUrl -Method Post -WebSession $session -Body @{ username = $user; password = $password } `
        -MaximumRedirection 0 -AllowInsecureRedirect -SkipHttpErrorCheck -ErrorAction Ignore
    if ($answer.StatusCode -ne 302) { throw "Sign-in as '$user' failed (HTTP $($answer.StatusCode))." }

    # Step 5. Keycloak redirects to http://localhost:4200/?...&code=... Don't follow it: read the code from the Location header.
    $code = [Web.HttpUtility]::ParseQueryString(([uri]$answer.Headers.Location[0]).Query)['code']

    # Step 6. The token request: exchange the code, together with the verifier, for tokens.
    Invoke-RestMethod -Method Post "$oidc/token" -Body @{
        grant_type = 'authorization_code'; client_id = 'shortly-web'; code = $code
        redirect_uri = $redirectUri; code_verifier = $verifier
    }
}

# The usual case: only the access token.
function Get-AccessToken([string]$user, [string]$password) { (Get-Tokens $user $password).access_token }

# Decodes one part of a JWT (0 = header, 1 = payload). It does not check the signature. Same as in module 8.
function Show-Claims([string]$jwt, [int]$part = 1) {
    $text = $jwt.Split('.')[$part].Replace('-', '+').Replace('_', '/')
    $text += '=' * ((4 - $text.Length % 4) % 4)
    [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($text)) | ConvertFrom-Json
}
```

**Before you save,** replace `<port of admin-api>` and `<port of redirect-api>` near the top, angle brackets included, with your own port numbers, so that the lines read for example `$admin    = 'https://localhost:7207'`. You find the two `https` addresses on the `admin-api` and `redirect-api` rows of the dashboard's **Overview** page. They are the same ones you used as `$admin` and `$redirect` in module 7.

How `Get-Tokens` maps to what you did by hand in 8.9. The step numbers are those of the flow diagram in module 8:

| In the helper | By hand in module 8 |
|---|---|
| Step 1: `$verifier`, `$challenge` | The same two lines you typed in "Step 1" |
| Step 2: `Invoke-WebRequest $authorizeUrl` | You pasted the authorization address into the browser, and Keycloak showed the sign-in page. `-SessionVariable session` stores the cookies that Keycloak sets, as a browser would. Keycloak uses them to connect the form to this sign-in attempt |
| Steps 3 and 4: the `POST` to `$formUrl` | You typed `alice` / `alice` and clicked **Sign In**. The sign-in page is an HTML form. The regular expression finds the form's `action` address in the page, and the request posts the two fields to it |
| Step 5: `$answer.Headers.Location` | The browser followed Keycloak's redirect to `http://localhost:4200/`, and you copied `code` from the address bar. A redirect is an answer with status `302` and the target in the `Location` header. `-MaximumRedirection 0` tells PowerShell *not* to follow it, so the helper can read the header. Nothing has to listen on port 4200 |
| Step 6: `Invoke-RestMethod ... /token` | The token request you ran in "Step 6", unchanged |

The other switches on the `POST`: `-AllowInsecureRedirect` is needed because the redirect goes from `https` (Keycloak) to `http` (port 4200), which PowerShell otherwise treats as an error. `-SkipHttpErrorCheck` and `-ErrorAction Ignore` keep PowerShell from reporting the `302` as a failure. If the password is wrong, Keycloak answers `200` with the sign-in page again, and the helper stops with *Sign-in as '...' failed*.

> **Note:** This helper sees the user's password. That is what OAuth exists to prevent, and it is acceptable here for one reason only: `alice` and `bob` are test users on your machine, and the helper is a test tool. Keycloak cannot tell it from a browser. That is also the point: the token it returns is exactly the kind the Angular app will get in [module 10](10-angular-frontend.md), through the same client and with the same PKCE check.

> **Why outside the repository:** The file contains your own port numbers, and it is a personal test tool, not a part of Shortly.

**Try it.** Use the second terminal. The first line loads the helpers into the terminal. The dot and the space at its start mean "run this script in the current session", so that its functions and variables stay available:

```powershell
. $HOME\shortly-helpers.ps1
$token = Get-AccessToken alice alice
$token.Length
"$admin  $redirect"
```

Expected: a number above 1000, and your two addresses.

Every code block from here on starts with the line `. $HOME\shortly-helpers.ps1` and fetches the tokens it needs. A block therefore works in any terminal, also in a new one, and never fails because a token from an earlier block has expired.

**Put one token aside** for an experiment in 9.15, where it has to be old:

```powershell
. $HOME\shortly-helpers.ps1
Get-AccessToken alice alice | Set-Content $HOME\shortly-old-token.txt
```

> **✅ Checkpoint:** `$token.Length` is greater than 1000, and the file `shortly-old-token.txt` exists in your home folder.

## 9.12 Without a token: 401

First the most important check: the API is closed.

```powershell
. $HOME\shortly-helpers.ps1
curl.exe -s -i "$admin/api/links"
```

`-i` prints the response headers. Expected:

```text
HTTP/1.1 401 Unauthorized
Content-Length: 0
Date: ...
Server: Kestrel
WWW-Authenticate: Bearer
```

- **`401 Unauthorized`**: the API doesn't know who is calling.
- **`WWW-Authenticate: Bearer`** is the API's instruction for the caller: "authenticate with a bearer token". Every `401` must carry this header. When a token was sent and refused, the header also says why. You see that in 9.15.
- **`Content-Length: 0`**: there is no body. The controller never ran, and no query was sent to SQL Server.

The same from the `.http` file: send the last request, **Without a token: 401**.

Now check what must stay open:

```powershell
. $HOME\shortly-helpers.ps1
curl.exe -s -w "  %{http_code}`n" "$admin/health"
curl.exe -s -o NUL -w "%{http_code}`n" "$admin/openapi/v1.json"
curl.exe -s -o NUL -w "%{http_code} -> %{redirect_url}`n" "$redirect/aspire"
```

`-w` prints the status code after the response, and `-o NUL` throws the body away. Expected:

```text
Healthy  200
200
302 -> https://aspire.dev/
```

- `/health` answers without a token, so Aspire, Docker and a load balancer can keep asking it.
- The OpenAPI document describes the API and contains no data. It is only mapped in development.
- The Redirect API has no authentication at all. The seeded link `aspire` from [module 4](04-migration-service.md) still redirects, for everybody.

> **✅ Checkpoint:** `/api/links` answers `401` with the header `WWW-Authenticate: Bearer`. `/health` answers `200`, and the redirect answers `302`.

## 9.13 With a token: 200

Get a token for Alice, look at it, and send it:

```powershell
. $HOME\shortly-helpers.ps1
$alice = Get-AccessToken alice alice
Show-Claims $alice | Select-Object iss, aud, azp, sub, preferred_username | Format-List
curl.exe -s -w "`n%{http_code}`n" -H "Authorization: Bearer $alice" "$admin/api/links"
```

Expected:

```text
iss                : https://localhost:8080/realms/shortly
aud                : shortly-api
azp                : shortly-web
sub                : a11ce000-0000-4000-8000-000000000001
preferred_username : alice

[]
200
```

The API answered `200`. It checked the four things from module 8, and you can see three of them in the claims:

| Check | In this token |
|---|---|
| Signature | Made with a key of the `shortly` realm. The API downloaded the realm's public keys a moment ago |
| Issuer | `iss` is the realm's address, the same value as `issuer` in the discovery document |
| Audience | `aud` is `shortly-api`: the audience mapper from the realm file at work |
| Lifetime | The token is a few seconds old |

Compare the token with the one you read in 8.10:

- **`aud`** is now the single value `shortly-api`. In module 8 it was a list, `shortly-api` and `account`. The `account` entry came from the default roles of the hand-made users. The imported users have no roles (9.5).
- **`sub`** is the fixed ID from the realm file, not a random GUID.

**The list is empty.** The links you created in modules 5 to 7 are still in the database, but they belong to `dev-user`, and the seeded link belongs to `seed`. Alice's ID is neither, so she owns nothing yet. Those old links keep redirecting. No user can list or change them any more.

**The same from the `.http` file.** Copy a fresh token to the clipboard:

```powershell
. $HOME\shortly-helpers.ps1
Get-AccessToken alice alice | Set-Clipboard
```

In `Shortly.Admin.Api.http`, replace the text `paste-an-access-token-here` with the token (one long line, no quotes). Send **List my links**: `200 OK` with `[]`. Send **Create a link with a generated code**: `201 Created`. Send **List my links** again: the new link is there.

Then put the placeholder back, so that the line reads `@token = paste-an-access-token-here` again, and save the file. A token doesn't belong in a file that you commit, even if it is expired by then.

> **Note:** If a request from the `.http` file answers `401`, the token is older than a few minutes. Copy a new one.

**See the API fetch Keycloak's keys.** Open the dashboard, click **admin-api** in the resource list, then the **Traces** tab. Type `GET api/links` into the **Filter** box above the table, at the top right of the page next to the **Type** list. Click into that box first: the page has a second box labelled *Filter...*, above the resource list on the left. That one searches the resource names, and text typed there gives *No resources found*. Find the earliest row whose **Spans** column also lists `keycloak`, and click it.

![The trace of the first request with a token, with two calls to Keycloak](images/m09-trace-first-token.png)

This is the first request that carried a token since the API started. Below the `GET api/links` span of `admin-api` there are two rows that read `HTTP GET 200` with an arrow to `keycloak`: two outgoing HTTP requests from the API to Keycloak, each answered with `200`. (The span details show their **Name** as plain `GET`.) Click each of them and find the attribute `url.full` in the details:

```text
https://localhost:8080/realms/shortly/.well-known/openid-configuration
https://localhost:8080/realms/shortly/protocol/openid-connect/certs
```

The discovery document, then the JWKS: exactly the two downloads from Concepts, and the two documents you opened in the browser in 8.8. Go back to the list and open any later `GET api/links` trace that answered `200`: it has a span for `shortlydb` and none for `keycloak`. The API validates every further token with the keys it has in memory. Keycloak could be stopped now, and the API would keep accepting tokens until they expire.

> **✅ Checkpoint:** The request with Alice's token answers `200`. One `GET api/links` trace contains two calls to `keycloak`, and the later ones contain none.

## 9.14 Links belong to the signed-in user

Now the reason for all of this: each user has their own links.

Alice creates a link:

```powershell
. $HOME\shortly-helpers.ps1
$alice = Get-AccessToken alice alice
curl.exe -s -X POST "$admin/api/links" -H "Authorization: Bearer $alice" -H "Content-Type: application/json" -d '{"targetUrl":"https://www.keycloak.org","alias":"alice-link"}'
```

Expected, with your own `id` and time:

```json
{"id":5,"code":"alice-link","targetUrl":"https://www.keycloak.org","isCustomAlias":true,"createdAt":"2026-12-06T12:08:05.985583+00:00","clickCount":0}
```

> **Note:** If you run this block a second time, the answer is a `409` problem document, because the alias is taken. That is fine: the link from the first run is still there.

Bob tries everything he can think of. The fourth line looks up the `id` of `alice-link` in Alice's list, and the lines after it use that ID:

```powershell
. $HOME\shortly-helpers.ps1
$alice = Get-AccessToken alice alice
$bob = Get-AccessToken bob bob
$id = (curl.exe -s -H "Authorization: Bearer $alice" "$admin/api/links" | ConvertFrom-Json | Where-Object code -eq 'alice-link').id
"alice sees:"; curl.exe -s -H "Authorization: Bearer $alice" "$admin/api/links"
""
"bob sees:"; curl.exe -s -H "Authorization: Bearer $bob" "$admin/api/links"
""
"bob reads alice's link:   " + (curl.exe -s -o NUL -w "%{http_code}" -H "Authorization: Bearer $bob" "$admin/api/links/$id")
"bob reads its stats:      " + (curl.exe -s -o NUL -w "%{http_code}" -H "Authorization: Bearer $bob" "$admin/api/links/$id/stats")
"bob deletes alice's link: " + (curl.exe -s -o NUL -w "%{http_code}" -X DELETE -H "Authorization: Bearer $bob" "$admin/api/links/$id")
"bob takes the same alias: " + (curl.exe -s -o NUL -w "%{http_code}" -X POST "$admin/api/links" -H "Authorization: Bearer $bob" -H "Content-Type: application/json" -d '{"targetUrl":"https://example.com","alias":"alice-link"}')
```

Expected (Alice's list also contains the link you created from the `.http` file):

```text
alice sees:
[{"id":5,"code":"alice-link","targetUrl":"https://www.keycloak.org","isCustomAlias":true,"createdAt":"...","clickCount":0}, ...]
bob sees:
[]
bob reads alice's link:   404
bob reads its stats:      404
bob deletes alice's link: 404
bob takes the same alias: 409
```

- Bob's token is as valid as Alice's, so he never gets `401`.
- He gets `404`, not `403`, for Alice's link. The controllers filter every query by `OwnerId == currentUser.Id`, so for Bob this link doesn't exist (Concepts, "401 and 403").
- He gets `409` for the alias. Short codes are unique for the whole system, not per user, because `https://<redirect>/alice-link` can only lead to one place.

The controllers didn't change in this module. They were written against `ICurrentUser` in module 5, and now a different implementation answers.

**See the owner in the database.** The `sa` password is in an environment variable of the SQL Server container, so the query can read it there ([module 2](02-model-the-apphost.md)):

```powershell
$sql = docker ps --filter "name=^sql-" --format "{{.Names}}"
docker exec $sql sh -c '/opt/mssql-tools18/bin/sqlcmd -C -W -S localhost -U sa -P "$MSSQL_SA_PASSWORD" -d shortlydb -Q "SELECT Id, Code, OwnerId FROM ShortLinks"'
```

Expected: your links from the earlier modules with the owner `dev-user`, the seeded link, and Alice's new links with her ID. The `Id` numbers are your own:

```text
Id Code OwnerId
-- ---- -------
1 aspire seed
...
5 alice-link a11ce000-0000-4000-8000-000000000001
```

The value in `OwnerId` is the `sub` claim of the token that created the link. SQL Server knows nothing about Keycloak, and Keycloak knows nothing about links. The token's `sub` is the only thing that connects them.

**Following a link needs no token:**

```powershell
. $HOME\shortly-helpers.ps1
curl.exe -s -o NUL -w "%{http_code} -> %{redirect_url}`n" "$redirect/alice-link"
```

```text
302 -> https://www.keycloak.org/
```

> **✅ Checkpoint:** Alice sees `alice-link`, Bob sees `[]` and gets `404`, `404`, `404` and `409`, and the `OwnerId` of `alice-link` in the database is `a11ce000-0000-4000-8000-000000000001`.

## 9.15 Tokens the API refuses

A valid signature alone is not enough, and neither is a token that merely looks right. You send three tokens that the API must refuse, and read the reason from the `WWW-Authenticate` header each time.

### The wrong audience

The best "wrong" token you have is Alice's **ID token**. It is signed by the same realm with the same key, it has the right issuer, and it is fresh. Only the audience differs: an ID token is meant for the client.

```powershell
. $HOME\shortly-helpers.ps1
$tokens = Get-Tokens alice alice
Show-Claims $tokens.id_token | Select-Object iss, aud, azp, typ | Format-List
curl.exe -s -i -H "Authorization: Bearer $($tokens.id_token)" "$admin/api/links" | Select-String "HTTP/|WWW-Authenticate"
```

Expected:

```text
iss : https://localhost:8080/realms/shortly
aud : shortly-web
azp : shortly-web
typ : ID

HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer error="invalid_token", error_description="The audience '(null)' is invalid"
```

`error="invalid_token"` says that a token arrived and was refused. `error_description` names the check that failed: the audience. (The handler doesn't repeat the token's audience in the message. `(null)` stands in its place.)

This is the line `options.Audience = "shortly-api"` at work. Without it, the API would have accepted this token, and every other token that the realm issues for any client and any purpose.

### A changed token

Anyone can read a JWT, and anyone can write one. What nobody can do without Keycloak's private key is produce a matching signature. Build a token from Bob's header and payload and the signature of Alice's token:

```powershell
. $HOME\shortly-helpers.ps1
$a = (Get-AccessToken alice alice).Split('.')
$b = (Get-AccessToken bob bob).Split('.')
$forged = "$($b[0]).$($b[1]).$($a[2])"
curl.exe -s -i -H "Authorization: Bearer $forged" "$admin/api/links" | Select-String "HTTP/|WWW-Authenticate"
```

Expected:

```text
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer error="invalid_token", error_description="The signature is invalid"
```

Both halves are genuine, and both were signed by Keycloak. But a signature is valid only for the exact header and payload it was computed over. Changing a single character of the payload, for example the `sub`, has the same effect.

### An expired token

Use the token you put aside in 9.11:

```powershell
. $HOME\shortly-helpers.ps1
$old = Get-Content $HOME\shortly-old-token.txt
$exp = [DateTimeOffset]::FromUnixTimeSeconds((Show-Claims $old).exp).LocalDateTime
"now: $(Get-Date)   expired: $exp   refused from: $($exp.AddMinutes(5))"
curl.exe -s -i -H "Authorization: Bearer $old" "$admin/api/links" | Select-String "HTTP/|WWW-Authenticate"
```

The first output line shows three times: the current time, the time in the token's `exp` claim, and that time plus 5 minutes.

If **now** is later than **refused from**, the answer is:

```text
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer error="invalid_token", error_description="The token expired at '12/06/2026 11:43:58'"
```

The time in the message is the token's `exp`, in UTC.

If **now** is earlier than **refused from**, the answer is `HTTP/1.1 200 OK`. Before the **expired** time that is no surprise: the token is still valid. Between **expired** and **refused from** the token has expired and is accepted all the same. This is the **clock skew** from Concepts: the handler tolerates 5 minutes of difference between Keycloak's clock and its own. Wait until the **refused from** time has passed, and run the block again to see the `401`.

So an access token of this realm opens the API for up to 10 minutes: 5 minutes of lifetime from Keycloak plus 5 minutes of tolerance in the API. Remember this when you think about what a stolen token is worth.

> **Note:** Nothing in this step asked Keycloak anything. The API refused all three tokens by itself. The reverse is also true: Keycloak cannot take back a token it has issued. Signing Alice out in the admin console ends her session and her refresh token, but an access token she already holds works until it expires. Short lifetimes are the answer to that.

For reference, these are the messages for other failures:

| `WWW-Authenticate` | Cause |
|---|---|
| `Bearer` | No `Authorization` header arrived |
| `Bearer error="invalid_token"` | The text after `Bearer` is not a JWT at all |
| `... "The audience '(null)' is invalid"` or `... "The audience 'empty' is invalid"` | The token is not meant for `shortly-api`, or it has no `aud` claim |
| `... "The signature is invalid"` | Header or payload were changed after signing |
| `... "The signature key was not found"` | The token was signed with a key the API doesn't know, for example by a realm that has been deleted and imported again since the API fetched its keys |
| `... "The issuer '...' is invalid"` | The token comes from another realm, or from Keycloak under another address |
| `... "The token expired at '...'"` | `exp` is more than 5 minutes in the past |

> **✅ Checkpoint:** The ID token is refused with *The audience ... is invalid*, the forged token with *The signature is invalid*, and the old token with *The token expired at ...*.

## 9.16 A rejected request in the dashboard

Clients see the status code and the `WWW-Authenticate` header. What do *you* see, as the operator of the API?

**The trace.** In the dashboard, click **admin-api**, then the **Traces** tab, and type `GET api/links` into the **Filter** box above the table (top right, next to the **Type** list, as in 9.13). Compare the rows:

| Row looks like | What it was |
|---|---|
| `admin-api` and `shortlydb` in **Spans** | An accepted request: the controller ran and queried the database |
| Only `admin-api`, one span, a duration of a few milliseconds or less | A rejected request |

![The Traces list with accepted and rejected GET api/links requests](images/m09-traces-401.png)

Click one of the one-span rows, then click its span, and find the attribute `http.response.status_code`: it is `401`. Notice two things:

- **The trace ends at the API.** There is no `shortlydb` span. The request was turned away before any of your code ran. A rejected request costs almost nothing.
- **It isn't marked as an error.** For the server, answering `401` is correct behaviour and not a failure. That is also why you cannot find rejected requests by looking for red marks.

> **Note:** The rejected request with the forged token may show two calls to `keycloak`. When a signature doesn't verify, the handler suspects that Keycloak has new keys, downloads them again and tries once more before it refuses.

**The log.** Click the **Structured logs** tab and type `Bearer` into the **Filter** box above the table (top right, next to the **Level** list, not the box above the resource list on the left). The list is empty. The API refused several requests and logged nothing about them.

The reason is in `Shortly.Admin.Api/appsettings.json`, and it has been there since the project was created:

```json
"Microsoft.AspNetCore": "Warning"
```

ASP.NET Core writes authentication failures at the level `Information`, because for the server they are normal events. This setting hides everything below `Warning` from the framework's own log categories. When you investigate why tokens are refused, you make an exception for the authentication category:

1. Stop the AppHost with `Ctrl+C`.
2. Open `Shortly.Admin.Api/appsettings.Development.json`. Add a comma at the end of the line `"Microsoft.AspNetCore": "Warning"`, and add one line below it, so that the file reads:

   ```json
   {
     "Logging": {
       "LogLevel": {
         "Default": "Information",
         "Microsoft.AspNetCore": "Warning",
         "Microsoft.AspNetCore.Authentication": "Information"
       }
     }
   }
   ```

3. Start the AppHost again with `aspire run`, and wait until `admin-api` is **Running**.
4. Send one request without a token and one with the wrong token:

   ```powershell
   . $HOME\shortly-helpers.ps1
   curl.exe -s -o NUL -w "%{http_code}`n" "$admin/api/links"
   curl.exe -s -o NUL -w "%{http_code}`n" -H "Authorization: Bearer $((Get-Tokens alice alice).id_token)" "$admin/api/links"
   ```

   Both print `401`.

5. In the dashboard, click **admin-api** → **Structured logs** and type `Bearer` into the **Filter** box above the table, as before.

![Structured logs of admin-api with the authentication failures](images/m09-structured-logs-rejected.png)

Now the list has entries:

| Message | Meaning |
|---|---|
| `AuthenticationScheme: Bearer was challenged.` | The API answered `401` and sent the `WWW-Authenticate` header. This is called a **challenge**. There is one entry per rejected request |
| `Bearer was not authenticated. Failure message: IDX10214: Audience validation failed. ...` | A token arrived, and this is why it was refused. `IDX10214` is the audience check. Other codes: `IDX10511` signature, `IDX10223` lifetime, `IDX10205` issuer |

The request without a token produced only the first message: there was no token to complain about. Clear the filter and type `Failed to validate` instead: this entry belongs to the same request as the `IDX10214` message, and when you click it, its details contain the full exception. Its **Trace** column has a link. Click it, and you are at the one-span trace of that request. Logs and traces are connected, as in [module 5](05-admin-api.md).

6. **Undo the change.** Stop the AppHost with `Ctrl+C`, and restore the file from git. In the `Shortly` folder:

   ```powershell
   git restore Shortly.Admin.Api/appsettings.Development.json
   ```

   The setting was an aid for this step and is not part of the solution.

> **✅ Checkpoint:** You saw a `Bearer was not authenticated` entry with `IDX10214` in the structured logs. Afterwards, `git status --short Shortly.Admin.Api/appsettings.Development.json` prints nothing.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `https://localhost:8080/realms/shortly/...` answers `{"error":"Realm does not exist"}` after the restart in 9.4 | The realm was not imported | Run `aspire logs keycloak \| Select-String "import"`. No line with `Importing from directory`: check `.WithRealmImport("./Realms")` in `AppHost.cs` and that the file is in `Shortly.AppHost/Realms`. An error about the file: the JSON is invalid, compare it with 9.1 |
| The Keycloak log still says `Import skipped` after 9.4 | The realm was not deleted, or `master` was the current realm when you looked | **Manage realms** must list only `master` before you restart Keycloak |
| You changed `shortly-realm.json`, and nothing changed in Keycloak | The realm exists, and the import skips it | Delete the realm and restart Keycloak (9.4) |
| Every request to the Admin API answers `500`, also `/health`. The console log of `admin-api` says `The MetadataAddress or Authority must use HTTPS unless disabled for development by setting RequireHttpsMetadata=false` | `options.RequireHttpsMetadata = false;` is missing | Compare `Program.cs` with 9.8 |
| Build error `CS0246` for `DevelopmentCurrentUser` | `Program.cs` still registers the old class | Change 2 in 9.8 |
| Build fails with `MSB3027` or `MSB3021` (file is locked) | The AppHost is still running | Stop it with `Ctrl+C` and build again |
| `. $HOME\shortly-helpers.ps1` fails with *running scripts is disabled on this system* | PowerShell's execution policy | See the troubleshooting of [module 0](00-introduction.md): `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| `Get-AccessToken` fails with *Sign-in as '...' failed (HTTP 200)* | Wrong user name or password: Keycloak showed the sign-in page again. After many failures, brute force detection locks the user for a while | Use `alice` / `alice` or `bob` / `bob`. Wait a minute if the user is locked |
| `Get-AccessToken` fails with a `404` error | The realm doesn't exist | Do 9.4 |
| `Get-AccessToken` fails with *Cannot follow an insecure redirection* | `-AllowInsecureRedirect` is missing in the helper | Compare the helper with 9.11 |
| A request with a token answers `401`, and `curl.exe -i` shows `WWW-Authenticate: Bearer` without `error=` | The token didn't arrive. The request went to the `http` address and was redirected, or the header is misspelled | Use the `https` address. The header is `Authorization: Bearer <token>`, with one space |
| `401` with *The token expired at ...* | The token is older than about 10 minutes | Get a new one. Every block in this module does that in its first lines |
| `401` with *The audience ... is invalid* for an **access** token | The token has no `shortly-api` in `aud` | `Show-Claims` the token. Check the `protocolMappers` part of the realm file, and that the realm was imported from it (9.5) |
| `401` with *The signature key was not found* | The realm was deleted and imported again while the Admin API was running. The new realm has new keys, and the API looks for new keys at most every 5 minutes | Restart `admin-api` in the dashboard, or stop and start the AppHost. Then get a new token |
| `401` with *The issuer '...' is invalid* | The token was requested under another address than `https://localhost:8080`, for example `127.0.0.1`. Keycloak writes the address it was called on into `iss` | Always use `https://localhost:8080` |
| The console log of `admin-api` says `IDX20803: Unable to obtain configuration from ...` | The API cannot reach Keycloak, or the realm doesn't exist | Check that `keycloak` is **Running**, and open the discovery document in a browser |
| A request from the `.http` file fails with a certificate error | The editor doesn't trust the development certificate | Run `dotnet dev-certs https --trust` ([module 0](00-introduction.md)) and restart the editor. The `curl.exe` commands of this module do the same checks |
| Alice's list doesn't show the links from modules 5 to 7 | They belong to `dev-user` | Expected (9.13) |

## Recap

**What you built.** The `shortly` realm is now a file in the repository, `Shortly.AppHost/Realms/shortly-realm.json`, and the AppHost hands it to Keycloak with `WithRealmImport`. Anyone who clones the repository and runs `aspire run` gets the same realm, the same clients and the same two users with the same IDs. The Admin API validates access tokens, answers `401` to everything else, and stores the token's `sub` as the owner of each link.

**What you learned.**

- **Realm as code:** an import file states the settings you care about. Keycloak imports it only when the realm doesn't exist. To apply a changed file: delete the realm and restart Keycloak.
- **Aspire and Docker:** `WithRealmImport` copies the files into the container and adds `--import-realm`. A changed container configuration makes Aspire replace a persistent container, and the data volume keeps the data.
- **JWT bearer validation:** the handler needs an authority and an audience. It downloads the discovery document and the keys once, and then checks signature, issuer, audience and lifetime of every token locally. You saw the two downloads in a trace.
- **Service discovery again:** the authority `https+http://keycloak/realms/shortly` contains a resource name, and `services__keycloak__https__0` turns it into `https://localhost:8080`.
- **`401` and `403`:** not authenticated, and authenticated but not allowed. `WWW-Authenticate` tells the client why a token was refused.
- **Ownership:** `ICurrentUser` returns the `sub` claim. Another user's link is a `404`.
- **Testing with real tokens:** the realm stays strict (no password grant), and a short helper runs the authorization code flow with PKCE.
- **Observing:** a rejected request is a one-span trace without an error mark, and the reason appears in the log only when the authentication category logs at `Information`.

The API is protected, but the only client is a PowerShell helper that knows passwords. In the next module the Angular app signs users in properly, in the browser, with the same flow.

## Check your understanding

1. You add a third user, `carol`, to `shortly-realm.json` and start the AppHost again. Carol cannot sign in. Why, and what do you do?

   <details><summary>Answer</summary>

   Editing the file changes nothing in the running Keycloak, and even when the container gets the new file at its next start, the import does nothing: Keycloak's database is in the data volume, the `shortly` realm exists there, and the import skips realms that exist (`Realm 'shortly' already exists. Import skipped`). Delete the realm in the admin console and restart Keycloak, as in 9.4. Alice and Bob keep their links, because their IDs are fixed in the file. Alternatively, create Carol in the admin console as well, so that the file and the running realm agree.

   </details>

2. Bob sends `DELETE /api/links/5` with a valid token. Link 5 belongs to Alice. Why does the API answer `404` and not `403` or `401`?

   <details><summary>Answer</summary>

   Not `401`: Bob's token is valid, so the API knows who he is. Not `403`: Shortly has no rule that could forbid something to an authenticated user. The controller looks for a link with ID 5 *and* `OwnerId` equal to Bob's `sub`, finds none, and answers `404`. That is also the safer answer: a `403` would confirm that link 5 exists.

   </details>

3. A token's `exp` was two minutes ago, and the Admin API still accepts it. Is that a bug?

   <details><summary>Answer</summary>

   No. The JWT bearer handler allows a clock skew of 5 minutes by default, because the clocks of the server that issues tokens and the server that validates them are never exactly equal. The practical lifetime of a 5-minute token is therefore up to 10 minutes. It can be reduced with `TokenValidationParameters.ClockSkew`, at the risk of refusing fresh tokens when clocks differ.

   </details>

4. A colleague wants to replace `app.MapControllers().RequireAuthorization()` with a fallback policy that requires an authenticated user for every endpoint, "to be safe". What happens?

   <details><summary>Answer</summary>

   The controllers are protected as before, but so are `/health`, `/alive` and the OpenAPI document. Health checks are called by Aspire, Docker and load balancers, which have no token. They would get `401`, and the service would count as unhealthy. Endpoints for infrastructure must stay anonymous. They are protected in other ways, for example by not exposing them outside the network.

   </details>

5. How can you tell from the dashboard that the Admin API does not ask Keycloak about every token? And what follows from that when an administrator deletes Alice's account in Keycloak?

   <details><summary>Answer</summary>

   Only the first request with a token has spans that go to `keycloak`: the discovery document and the JWKS. All later traces contain only the API's own span and the database. The API validates tokens with the cached public keys. Consequently, Keycloak cannot revoke an access token: Alice's last token keeps working until it expires, at most 10 minutes with the clock skew. No new tokens are issued for her after that. If that window is too long for a system, the access tokens must be shorter-lived, or the API must check with Keycloak (token introspection), which costs a call per request.

   </details>

## Commit

Stop the AppHost with `Ctrl+C` if it is still running. Check two things first: `Shortly.Admin.Api/Shortly.Admin.Api.http` contains the line `@token = paste-an-access-token-here` and not a real token, and `appsettings.Development.json` is restored (9.16).

Then, in the `Shortly` folder:

```powershell
git add Shortly.AppHost Shortly.Admin.Api
git status
```

`git status` lists six files: the new `Shortly.AppHost/Realms/shortly-realm.json`, and five modified ones: `Shortly.AppHost/AppHost.cs` and, in `Shortly.Admin.Api`, `Links/CurrentUser.cs`, `Program.cs`, `Shortly.Admin.Api.csproj` and `Shortly.Admin.Api.http`.

```powershell
git commit -m "Authentication: Keycloak realm import, JWT bearer validation in the Admin API, owner from token"
```

The token you put aside is no longer needed:

```powershell
Remove-Item $HOME\shortly-old-token.txt
```

Keep `shortly-helpers.ps1`. It is useful whenever you want to call the Admin API by hand.

---

Next: [Module 10: Angular frontend](10-angular-frontend.md)
