# Module 8: OAuth 2.0, OpenID Connect and Keycloak

> **Time:** about 90 minutes · **You need:** Module 7 finished

## What you'll learn

- Why modern apps don't handle passwords themselves, and what OAuth 2.0 and OpenID Connect do instead
- The four roles of OAuth, and which part of Shortly plays each one
- What access tokens, ID tokens and refresh tokens are for, what is inside a JWT, and how an API can trust a token without asking the server that issued it
- How the authorization code flow with PKCE works, step by step, because you run every step yourself in a browser and a terminal
- How to work in the Keycloak admin console: create a realm, clients, a protocol mapper and users, and find sessions, events and keys
- How to read a token and explain where each claim comes from in the Keycloak configuration

This module changes **no source code**. You configure Keycloak by hand and watch the protocol work. In [module 9](09-secure-the-admin-api.md) you turn the same configuration into a file and make the Admin API validate the tokens.

## Where you are

Shortly creates links, redirects and counts clicks. The Admin API has no sign-in: every link belongs to the placeholder user `dev-user` from [module 5](05-admin-api.md). Keycloak has been running as a container since [module 2](02-model-the-apphost.md), on the fixed port 8080, but nothing uses it yet.

Check your starting point. In the `Shortly` folder:

```powershell
git status --short
docker ps --filter name=keycloak --format "{{.Image}}  {{.Ports}}"
```

The first command prints nothing. The second prints one line like this (if it prints nothing, the container isn't running yet, and `aspire run` in 8.1 starts it):

```text
quay.io/keycloak/keycloak:26.8  127.0.0.1:8080->8443/tcp, ...
```

Host port 8080 is mapped to the container's port 8443, which is Keycloak's HTTPS port. So Keycloak's address on your machine is **`https://localhost:8080`**: port 8080, but `https`.

## Concepts

### The problem: passwords don't belong in apps

Shortly needs to know who is calling the Admin API, so that everyone sees only their own links. The obvious solution is a `Users` table with password hashes and a login endpoint. It has real costs:

- **Every app that sees a password can leak it.** The Angular app would collect the password, the Admin API would check it, and both would have to be written, stored and logged without a single mistake.
- **Every app builds the same features again:** password reset, lockout after wrong attempts, multi-factor sign-in, "sign in with Google".
- **There is no good way to give limited access.** If a second app (a mobile app, a browser extension, a partner's tool) should create links for you, it needs your password, and with it everything your password can do, forever.

The answer the industry settled on is **delegated access**. One specialised server handles sign-in. Apps never see the password. Instead they get a **token**: a short-lived, signed statement that says who the user is and what the app may do. APIs accept the token instead of a password.

Two standards describe how this works: **OAuth 2.0** and **OpenID Connect**. Keycloak is a server that implements both.

### The four roles

OAuth 2.0 names four roles. Every explanation of OAuth uses these words, so learn them with their Shortly meaning:

| Role | What it is | In Shortly |
|---|---|---|
| **Resource owner** | The person who owns the data and can grant access to it | The user (you will create `alice` and `bob`) |
| **Client** | The application that wants to access the data on the user's behalf | The Angular app ([module 10](10-angular-frontend.md)). In this module, you play the client yourself with a browser and PowerShell |
| **Authorization server** | The server that signs the user in and issues tokens | Keycloak |
| **Resource server** | The API that holds the data and accepts tokens | The Admin API |

```text
   Resource owner                     Authorization server
   (alice, at her browser)            (Keycloak)
        │                                   ▲
        │ uses                              │ 1. sends alice here to sign in
        ▼                                   │ 2. gets tokens back
   Client  ─────────────────────────────────┘
   (Angular app)
        │
        │ 3. calls the API with an access token
        ▼
   Resource server
   (Admin API)
```

> **Note:** "Client" is easy to misread. It is not the user and not the browser as such. It is the *application* that asks for tokens. Keycloak keeps a registration for every client, and you will create two of them.

The Redirect API is not in the picture. Anyone may follow a short link, so it needs no tokens and stays anonymous.

### OAuth 2.0 and OpenID Connect

The two standards answer different questions.

- **OAuth 2.0 is about authorization:** *what may this client do?* Its result is an **access token** that the client sends to an API. OAuth alone says nothing about who the user is. An access token is a key, not an identity card.
- **OpenID Connect (OIDC) is about authentication:** *who is the user?* It is a thin layer on top of OAuth 2.0. It uses the same flows and adds an **ID token** that describes the signed-in user, a standard set of user fields, and a standard way for apps to discover the server's addresses.

A client turns OIDC on by asking for the scope `openid` (scopes are explained below). Shortly uses both: the Angular app wants to know who signed in (OIDC), and it wants to call the Admin API for that user (OAuth).

### Three tokens

After a successful sign-in, the client holds three tokens. They have different audiences and different lifetimes.

| Token | Who reads it | What it is for | Lifetime in Shortly |
|---|---|---|---|
| **Access token** | The resource server (Admin API) | Sent with every API call in the header `Authorization: Bearer <token>`. The API decides from this token alone whether to answer | 5 minutes |
| **ID token** | The client (Angular app) | Tells the client who signed in: name, email, user id. It is never sent to an API | 5 minutes |
| **Refresh token** | Only the authorization server (Keycloak) | The client sends it back to Keycloak to get a new access token without asking the user to sign in again | 30 minutes without use |

> **Why:** Access tokens are short-lived because nobody can take one back. An API validates the token by itself, without asking Keycloak (next section), so a stolen access token works until it expires. Five minutes limits the damage. The refresh token makes the short lifetime bearable: the app quietly gets a new access token every few minutes. Keycloak *can* cancel a refresh token, because every use goes through Keycloak.

"Bearer" means: whoever *bears* (holds) the token can use it. There is no further proof of identity. That is why tokens must only travel over HTTPS and should never be written to logs.

### What a JWT is

Keycloak issues its tokens as **JWTs** (JSON Web Tokens, pronounced "jot"). A JWT is three pieces of text joined by dots:

```text
eyJhbGciOiJSUzI1NiIsInR5cCIgOiAiSldUIiwia2lkIiA6ICJLcGpv...   ← header
.eyJleHAiOjE3OTY1NTczMzcsImlhdCI6MTc5NjU1NzAzNywianRpIjoib...   ← payload
.CRVMey-LblRgWU4860LL2rDhzzPy76UZe5fBYEMl55yQzFORJDqTdFaiQW...   ← signature
```

- The **header** is JSON, encoded as base64url (base64 with `-` and `_` instead of `+` and `/`, and without `=` padding). It says how the token is signed (`alg`) and with which key (`kid`, the key id).
- The **payload** is JSON too, encoded the same way. Its fields are called **claims**: statements about the user and the token, such as `sub` (the user id) or `exp` (the expiry time).
- The **signature** is computed over the first two parts with the authorization server's **private key**.

Two consequences are easy to get wrong:

1. **A JWT is not encrypted.** Base64url is an encoding, not a secret. Anyone who holds the token can read every claim. You will do that in 8.10. Never put secrets into claims.
2. **A JWT cannot be changed.** If someone edits the payload (say, replaces the user id), the signature no longer matches, and every API rejects the token.

### How an API validates a token without calling Keycloak

The Admin API will check four things on every request. None of them needs a call to Keycloak:

| Check | Claim | Question |
|---|---|---|
| **Signature** | (the third part of the JWT) | Was this token really signed by our Keycloak realm, and is it unchanged? |
| **Issuer** | `iss` | Does the token come from the realm we trust: `https://localhost:8080/realms/shortly`? |
| **Audience** | `aud` | Is the token meant for *this* API? It must contain `shortly-api`. |
| **Lifetime** | `exp` | Is the token still valid right now? |

The signature check works with **asymmetric keys**. Keycloak signs with a private key that never leaves Keycloak. It publishes the matching **public keys** at a public URL, as a document called the **JWKS** (JSON Web Key Set). A public key can verify a signature but cannot create one. The API downloads the JWKS once, keeps it in memory, and from then on verifies every token locally, in microseconds.

```text
 First use (once, then cached)                 On every request
 ──────────────────────────────                ───────────────────────────────────────
 Admin API ──GET discovery document──► Keycloak   client ──Bearer token──► Admin API
 Admin API ──GET JWKS (public keys)──► Keycloak                              │ signature ok? (cached public key)
                                                                             │ iss, aud, exp ok?
                                                                             ▼
                                                                       200 or 401, no call to Keycloak
```

> **Why the audience matters:** One Keycloak realm usually serves several APIs. Without the audience check, a token that some other app obtained for some other API would also open yours, because the signature and the issuer are the same for all of them. The audience says which API a token was issued for.

### Scopes and claims

A **claim** is one field in a token's payload. Some are defined by the standards (`iss`, `sub`, `aud`, `exp`, `iat`), some by OIDC (`name`, `email`, `preferred_username`), and some by the server (Keycloak adds `azp`, `sid`, `realm_access` and more).

A **scope** is a name the client puts into its request to say what it wants. The server answers with tokens whose claims match the granted scopes. The OIDC standard scopes are:

| Scope | Effect |
|---|---|
| `openid` | Turns on OpenID Connect: the answer contains an ID token |
| `profile` | Adds `name`, `given_name`, `family_name`, `preferred_username` |
| `email` | Adds `email` and `email_verified` |

So scopes are what the client *asks for*, and claims are what the tokens *contain*.

### Public and confidential clients

The authorization server wants to know which client it is talking to. There are two kinds:

- A **confidential client** can keep a secret. It runs on a server, and it proves its identity to the authorization server with a client secret (or a certificate). A server-rendered web app is a typical example.
- A **public client** cannot keep a secret. An Angular app is downloaded to the browser as JavaScript, where anyone can read every byte of it. A "secret" inside it would be public. Mobile and desktop apps have the same problem.

The Angular app is a public client: it has a client id (`shortly-web`) but no secret. That raises a question: if anyone can claim to be `shortly-web`, what stops an attacker from completing a sign-in that someone else started? The answer is PKCE, which is part of the flow below.

### The authorization code flow with PKCE

A **flow** (the standard says *grant type*) is a defined sequence of messages that ends with tokens. Shortly uses one flow: **authorization code with PKCE** (Proof Key for Code Exchange, pronounced "pixy"). It is the recommended flow for every app that has a user in front of it.

```text
 Browser / Angular app (client)                Keycloak                    Admin API
 ─────────────────────────────                 ────────                    ─────────
 1. Make up a random secret: the code verifier.
    Hash it (SHA-256): the code challenge.
    Keep the verifier. Nobody else sees it yet.

 2. Redirect the browser to Keycloak ─────────►
    GET /auth?client_id=shortly-web
        &response_type=code
        &scope=openid
        &redirect_uri=http://localhost:4200/
        &state=<random>
        &code_challenge=<the hash>
        &code_challenge_method=S256
                                               3. Check client_id and redirect_uri
                                                  against the client registration.
                                                  Remember the code challenge.
                                                  Show the sign-in page.
 4. The user types user name and
    password INTO KEYCLOAK'S PAGE ────────────►
                                               5. Check the password.
    ◄───────────────────────────────────────── Redirect the browser back:
    302 http://localhost:4200/?code=<one-time code>&state=<same random>

 6. The app reads the code from the URL
    and calls Keycloak directly ──────────────►
    POST /token
        grant_type=authorization_code
        code=<the code>
        redirect_uri=http://localhost:4200/
        client_id=shortly-web
        code_verifier=<the secret from step 1>
                                               7. Hash the verifier. Does it equal
                                                  the challenge from step 2?
                                                  Is the code unused and fresh?
    ◄───────────────────────────────────────── access token, ID token, refresh token

 8. Call the API ──────────────────────────────────────────────────────────►
    GET /api/links
    Authorization: Bearer <access token>                                   9. Validate signature,
    ◄────────────────────────────────────────────────────────────────────────  iss, aud, exp. Answer.
```

Why each part exists:

- **The password goes only to Keycloak (step 4).** The app sends the browser away and gets it back signed in. It never sees the password.
- **The redirect carries a code, not a token (step 5).** Everything in a redirect URL is exposed: it appears in the address bar, in the browser history and possibly in logs. So the URL only carries an **authorization code**: valid once, for about a minute, and useless without the verifier from step 1.
- **The redirect URI is checked against a list (step 3).** Keycloak sends codes only to addresses registered for the client. An attacker cannot have the code sent to their own site.
- **PKCE ties the two halves together (steps 1, 2, 6, 7).** The token request must contain the verifier whose hash was sent at the start. Someone who steals the code from the URL does not have the verifier, and the hash cannot be reversed. This is what replaces the client secret for a public client.
- **`state` protects the app (steps 2 and 5).** The app sends a random value and checks that the same value comes back, so it only accepts answers to requests it started itself.

The two kinds of requests have names you will meet again:

- The **front channel** is everything that goes through the browser's address bar as redirects: steps 2 to 5. It is visible to the user and to browser extensions.
- The **back channel** is a direct HTTPS request from the client to the server: step 6. Tokens only ever travel here.

### Flows Shortly does not use

Two older flows still show up in tutorials. OAuth 2.1, the current revision of the standard, removes both:

- **Implicit flow.** Keycloak would put the access token directly into the redirect URL of step 5, with no code and no token request. That exposes the token in exactly the places listed above. It existed because browsers once could not make the cross-origin request of step 6. They can now.
- **Password grant** (*resource owner password credentials*; Keycloak calls it *direct access grants*). The app shows its own login form and sends user name and password to the token endpoint. This brings back the original problem: the app handles passwords. It also cannot work with multi-factor sign-in or external identity providers, because there is no browser page where they could happen.

You will keep both switched off in Keycloak, and in 8.13 you will see Keycloak refuse them.

### The discovery document

A client and an API need a handful of addresses: where to send the user, where to exchange the code, where the public keys are. OIDC requires every server to publish them as JSON at a fixed path below the issuer URL:

```text
<issuer>/.well-known/openid-configuration
```

This is the **discovery document**. Libraries need only the issuer URL (in ASP.NET Core it is called the *authority*) and find everything else there. You read Shortly's discovery document in 8.8.

### Keycloak vocabulary

Keycloak has its own words for some of these things:

| Keycloak term | Meaning |
|---|---|
| **Realm** | An isolated space with its own users, clients, keys and settings. Users of one realm do not exist in another. Every realm is its own issuer: `https://localhost:8080/realms/<realm name>` |
| **`master` realm** | The built-in realm for administering Keycloak itself. The `admin` user lives there. You never put application users or application clients into it |
| **Client** | The registration of one application in a realm. It covers OAuth clients (the Angular app) and also resource servers (the Admin API), which get a client entry so that tokens can name them as audience |
| **Client scope** | A named, reusable bundle of protocol mappers, for example `profile` or `email`. A client has **default** client scopes (always applied) and **optional** ones (applied only when the request's `scope` parameter names them) |
| **Protocol mapper** | A rule that puts one piece of information into tokens: "add the user's email as claim `email`", or "add `shortly-api` to `aud`". Mappers live in client scopes or directly on a client |
| **User** | An account in a realm. Its **ID** (a GUID) becomes the `sub` claim of every token |
| **Role** | A named permission that can be assigned to users, either for the whole realm (**realm role**) or for one client (**client role**). Shortly does not use roles yet: every signed-in user may manage their own links |
| **Session** | A user's sign-in at Keycloak. While it lasts, further sign-in requests from the same browser succeed without a password (single sign-on) |

### What you will build

By the end of 8.6 the realm contains this. Realm name, client ids, audience and users are a contract: the Admin API (module 9) and the Angular app (module 10) use the same values.

| Thing | Value | Why |
|---|---|---|
| Realm | `shortly`, display name `Shortly` | Shortly's own space, separate from `master` |
| Client `shortly-web` | Public, standard flow only, PKCE `S256` required, redirect URIs `http://localhost:4200/*` | The Angular app, which will run on port 4200 |
| Client `shortly-api` | No flows at all | Stands for the Admin API. It never asks for tokens. It gives the audience a name |
| Protocol mapper on `shortly-web` | Audience mapper that adds `shortly-api` | Access tokens issued to the web app are meant for the Admin API |
| Users | `alice` / `alice` and `bob` / `bob` | Two development users, so you can later test that each sees only their own links |

## 8.1 Sign in to the admin console

You start the application and sign in to Keycloak's **admin console**, the web UI for configuring Keycloak.

In the `Shortly` folder, start the AppHost and leave this terminal open for the whole module:

```powershell
aspire run
```

Open the dashboard with the link that `aspire run` prints, and wait until `keycloak` shows **Running**.

Aspire created the admin account when it first started the container. The user name is `admin`. Aspire generated the password and stored it as the parameter `keycloak-password` in the AppHost's user secrets ([module 2](02-model-the-apphost.md)). It passes both to the container as environment variables. To find the password:

1. In the dashboard, on the **Overview** page, click `keycloak` in the resource list. (If a banner **Welcome to the new Aspire dashboard** is in the way, close it first.) The dashboard switches to that resource, as in [module 5](05-admin-api.md): the page now shows the details of `keycloak` as a set of cards (**Status**, **Endpoints**, **Console**, **Properties**, **Environment variables** and more).
2. Scroll down to the **Environment variables** card and find `KC_BOOTSTRAP_ADMIN_PASSWORD`. If you don't see it, type `KC_BOOTSTRAP` into the card's **Filter** box. Every value in the card is hidden behind dots.
3. Click the eye icon (**Show value**) at the end of that row, and copy the value. (The eye icon next to the **Filter** box reveals all values at once.)

![The keycloak resource details in the dashboard with the admin password variable](images/m08-dashboard-keycloak-password.png)

> **Tip:** The same from a second terminal in the `Shortly` folder: `aspire secret get Parameters:keycloak-password`.

Now sign in:

1. Open **https://localhost:8080** in your browser. Keycloak redirects to its sign-in page, **Sign in to your account**, with the Keycloak logo above the form.
2. Enter the user name `admin` and the password you copied, and click **Sign In**.

![The admin console after sign-in, showing the master realm](images/m08-admin-console-master.png)

What you see:

- The top of the menu on the left says **Keycloak** with the label **Current realm**. "Keycloak" is the display name of the `master` realm, and the page title confirms it: **master realm**. You signed in *to* the `master` realm, and you are also looking *at* it.
- The menu has two groups. **Manage** (Clients, Client scopes, Realm roles, Users, Groups, Sessions, Events) holds the things inside the current realm. **Configure** (Realm settings, Authentication, ...) holds the realm's own settings. Every menu item always refers to the current realm.
- The yellow bar says *You are logged in as a temporary admin user*. The account from the two `KC_BOOTSTRAP_ADMIN_...` variables is meant for the first sign-in only. That is fine for development. [Module 11](11-deploy-with-docker-compose.md) deals with the admin account for a deployment.

> **✅ Checkpoint:** You see the admin console with **master realm** as the page title.

## 8.2 Create the `shortly` realm

Application users and clients don't belong in `master`. You create a realm for Shortly, and set the two options in which it differs from Keycloak's defaults.

**Create the realm:**

1. Click **Manage realms** in the menu on the left. The list has one entry, `master`.
2. Click **Create realm**.
3. In **Realm name**, type `shortly` (lower case). Leave **Resource file** empty and **Enabled** on.
4. Click **Create**.

![The Create realm dialog with the realm name shortly](images/m08-create-realm.png)

Keycloak shows *Realm created successfully* and switches to the new realm: the top of the menu now says **shortly** / **Current realm**.

> **Note:** The realm name is part of every URL of the realm and of the `iss` claim of every token: `https://localhost:8080/realms/shortly`. It is case-sensitive. The Admin API and the Angular app will depend on exactly this name.

**Set the display name:**

1. Click **Realm settings** in the menu on the left. The **General** tab is open.
2. In **Display name**, type `Shortly`.
3. Leave **Require SSL** on **External requests**. It means: HTTPS is required for requests from other machines, but not from `localhost`.
4. Click **Save** at the bottom. Keycloak shows *Realm successfully updated*.

![Realm settings, General tab, with the display name](images/m08-realm-settings-general.png)

The display name is what users see on the sign-in page. The admin console now also shows **Shortly** at the top of the menu. The realm name stays `shortly`.

**Turn on brute force detection:**

1. Still in **Realm settings**, click the **Security defenses** tab. (If the browser window is narrow, some tabs are hidden: use the arrow at the right end of the tab row.)
2. Click the sub-tab **Brute force detection**.
3. In **Brute Force Mode**, choose **Lockout temporarily**. More fields appear. Leave their values.
4. Click **Save**.

![Brute force detection set to Lockout temporarily](images/m08-brute-force.png)

> **Why:** Without this, an attacker can try passwords for `alice` as fast as Keycloak answers. With it, Keycloak locks an account for a while after repeated failures, and for longer each time. This is one of the features you would otherwise have to build yourself.

**Look at three defaults, without changing them.** They matter later:

- **Realm settings** → **Login** tab: **User registration** is **Off** (nobody can sign up; you create the users), **Forgot password** is **Off**, **Login with email** is **On** (alice can also type her email address as user name).
- **Realm settings** → **Tokens** tab → section **Access tokens**: **Access Token Lifespan** is **5 Minutes**. This becomes the `exp` claim.
- **Realm settings** → **Sessions** tab: **SSO Session Idle** is **30 Minutes**. A sign-in that isn't used for 30 minutes ends, and its refresh token with it.

![The Tokens tab with the access token lifespan of 5 minutes](images/m08-tokens-tab.png)

> **✅ Checkpoint:** The top of the menu says **Shortly** / **Current realm**. Under **Manage realms**, the list shows two realms: `master` (display name Keycloak) and `shortly` (display name Shortly), with the label **Current realm** next to `shortly`. This list is also how you switch realms: click the name of the realm you want to work in. Whenever something you created seems to be missing, look at the top of the menu first.

## 8.3 Create the client for the web app

You register the Angular app as a public client that may only use the authorization code flow, and only with PKCE. Make sure **Shortly** is the current realm.

1. Click **Clients** in the menu on the left. The list already has six clients. Keycloak created them for its own tools (the admin console and the account console are OAuth clients too). Leave them alone.
2. Click **Create client**.

**Page 1, General settings:**

3. Leave **Client type** on **OpenID Connect**.
4. **Client ID**: `shortly-web`
5. **Name**: `Shortly web app`
6. Click **Next**.

![Create client, general settings for shortly-web](images/m08-client-web-general.png)

**Page 2, Capability config:**

This page has more switches and check boxes than the steps below name. **Leave everything that is not named here exactly as it is.** You change one thing on this page: **Require PKCE**.

7. Leave **Client authentication** **Off**. Off means *public client*: there is no client secret. Leave **Authorization**, the switch below it, **Off** too.
8. Under **Authentication flow**, only **Standard flow** must be checked. Make sure **Direct access grants**, **Implicit flow** and **OAuth 2.0 Device Authorization Grant** are *not* checked. (The remaining boxes are greyed out for a public client.)
9. Switch **Require PKCE** to **On**. A field **PKCE Method** appears. Leave it on **S256**. Directly below it is one more switch, **Require DPoP bound tokens**. It looks like the one you just clicked and is easy to hit by mistake: it must stay **Off**. (You may have to scroll down to see it.)
10. Click **Next**.

![Create client, capability config: public client, standard flow, PKCE required](images/m08-client-web-capability.png)

Keycloak's names map to what you read in Concepts:

| Keycloak label | Standard term |
|---|---|
| Client authentication Off / On | Public client / confidential client |
| Standard flow | Authorization code flow |
| Direct access grants | Password grant |
| Implicit flow | Implicit flow |
| Service account roles | Client credentials flow (an app signs in as itself, without a user) |
| Require PKCE, method S256 | Keycloak rejects every authorization request without a SHA-256 code challenge |
| OAuth 2.0 Device Authorization Grant | Device flow: sign-in for devices without a browser, such as a TV. Not used in Shortly |
| Require DPoP bound tokens | DPoP (*demonstrating proof of possession*): the client must prove with every request that it holds a private key. Not used in Shortly. If it is on, the token request in 8.9 fails with *DPoP proof is missing* |

> **Why "Require PKCE":** Keycloak accepts PKCE from any client that sends it. With this switch, Keycloak *refuses* requests that leave it out. A public client has no other protection for its codes, so it should not be possible to skip it.

**Page 3, Login settings:**

11. **Root URL**: `http://localhost:4200`
12. **Home URL**: `/`
13. **Valid redirect URIs**: `http://localhost:4200/*`
14. **Valid post logout redirect URIs**: `http://localhost:4200/*`
15. **Web origins**: `+`
16. Click **Save**.

![Create client, login settings with the redirect URIs](images/m08-client-web-login-settings.png)

Keycloak shows *Client created successfully* and opens the client's **Settings** tab, where you can change all of this later.

| Field | Meaning |
|---|---|
| **Valid redirect URIs** | The only addresses Keycloak sends authorization codes to. `*` at the end allows any path below `http://localhost:4200/`. This is the check in step 3 of the flow diagram. The Angular dev server will run on port 4200 for this reason |
| **Valid post logout redirect URIs** | Where Keycloak may send the browser after sign-out |
| **Web origins** | The origins whose JavaScript may call Keycloak's token endpoint (CORS). `+` means "the origins of all valid redirect URIs", here `http://localhost:4200`. Without it, the browser blocks step 6 of the flow |
| **Root URL**, **Home URL** | Only used by Keycloak to build links to the app, for example the client's link in the client list |

> **Note:** The redirect URI is `http`, not `https`, because the Angular dev server in module 10 serves plain HTTP on `localhost`. That is acceptable only on `localhost`. A deployed client must use `https` redirect URIs.

> **✅ Checkpoint:** The page title is **shortly-web**, with the label **OpenID Connect** next to it. On the **Settings** tab, under **Capability config**, **Client authentication** is **Off**, only **Standard flow** is checked, **Require PKCE** is **On**, **PKCE Method** is **S256** and **Require DPoP bound tokens** is **Off**.

## 8.4 Create the client for the Admin API

The Admin API never asks Keycloak for tokens. It only receives them. It still gets a client entry, for one reason: tokens need a name for it, so they can say "I am meant for `shortly-api`". Later, API-specific roles would also live on this client.

1. Click **Clients** in the menu on the left (or in the breadcrumb at the top), then **Create client**.
2. **Client ID**: `shortly-api`. **Name**: `Shortly Admin API`. Click **Next**.
3. On **Capability config**:
   - Switch **Client authentication** to **On**.
   - *Uncheck* **Standard flow**. No box under **Authentication flow** is checked now.
   - Leave every other switch on the page **Off**: **Authorization**, **Require PKCE** and **Require DPoP bound tokens**.
   - Click **Next**.
4. On **Login settings**, leave **Root URL** and **Home URL** empty. Click **Save**.

![Create client, capability config for shortly-api: no flow enabled](images/m08-client-api-capability.png)

A client with no flow enabled cannot obtain a token in any way. That is the point: `shortly-api` is only a name that other clients' tokens refer to.

Click **Clients** in the menu on the left to see the result:

![The client list with shortly-api and shortly-web](images/m08-clients-list.png)

> **✅ Checkpoint:** The client list has eight entries. The last two are `shortly-api` (Shortly Admin API) and `shortly-web` (Shortly web app, with the home URL `http://localhost:4200/`).

## 8.5 Put the API's audience into the access token

By default, a token that Keycloak issues to `shortly-web` does not mention `shortly-api` anywhere. The Admin API will insist on finding `shortly-api` in the `aud` claim. You add a **protocol mapper** of the type **Audience** to the `shortly-web` client.

Mappers that belong to a single client live in that client's **dedicated scope**, a client scope that only this client has.

1. Click **Clients**, then click **shortly-web** in the list.
2. Click the **Client scopes** tab.

![The Client scopes tab of shortly-web with the dedicated scope in the first row](images/m08-client-scopes-tab.png)

   The table lists the client scopes assigned to this client. **Default** scopes are always applied. **Optional** ones are applied only when the client's request names them in the `scope` parameter. Each scope brings its own mappers: `profile` adds the name claims, `email` adds the email claims.

3. Click **shortly-web-dedicated** in the first row. The page says **No mappers**.
4. Click **Configure a new mapper**. A list of mapper types opens.
5. Click **Audience** in the list. Take the row that is named exactly *Audience*, not *Audience Resolve* and not *Admin API Audience*.

![The list of mapper types with Audience](images/m08-mapper-pick-audience.png)

6. Fill in the **Add mapper** form:
   - **Name**: `shortly-api audience`
   - **Included Client Audience**: click **Select client**, select the round button in the `shortly-api` row, and click **Add**.
   - **Included Custom Audience**: leave empty.
   - **Add to ID token**: **Off**
   - **Add to access token**: **On**
   - **Add to lightweight access token**: **Off**
   - **Add to token introspection**: **On**
7. Click **Save**. Keycloak shows *Mapping successfully created*.

![The audience mapper form, filled in](images/m08-audience-mapper.png)

> **Why not in the ID token:** The ID token is for the client itself, and its audience is always the client that asked for it (`shortly-web`). Only the access token is sent to the API, so only the access token needs the API's name.

> **Note:** "Admin API Audience" in the mapper list refers to *Keycloak's* admin REST API, not to Shortly's Admin API. The names are a coincidence.

> **✅ Checkpoint:** After **Save**, Keycloak returns to the page **shortly-web-dedicated** by itself. (If you still see the mapper form, click **Dedicated scopes** in the breadcrumb at the top.) The **Mappers** tab lists one mapper: `shortly-api audience`, category *Token mapper*, type *Audience*.

## 8.6 Create the users

You create two users with fixed passwords. Development users should be boring: no email verification, no forced password change.

**Create `alice`:**

1. Click **Users** in the menu on the left. The list is empty.
2. Click **Create new user**.
3. Fill in the form:
   - **Required user actions**: leave empty.
   - **Email verified**: **On**
   - **Username**: `alice`
   - **Email**: `alice@shortly.test`
   - **First name**: `Alice`
   - **Last name**: `Developer`
4. Click **Create**. Keycloak shows *The user has been created* and opens the user's details.

![The Create user form for alice](images/m08-create-user.png)

The **Details** tab now shows an **ID**, a GUID that Keycloak generated. This is the value of the `sub` claim in alice's tokens, and from module 9 on, the `OwnerId` of her links. A user name or an email address can change. The ID never does.

| Field | Why this value |
|---|---|
| **Required user actions** empty | A required action is something the user must do at the next sign-in, such as *Update Password* or *Verify Email*. Each one adds a page to the sign-in. Development users should sign in without detours |
| **Email verified** On | Tells Keycloak the address is confirmed, so it never asks alice to verify it. It becomes the claim `email_verified` |
| **Email**, **First name**, **Last name** | Keycloak's default user profile requires them. If one is missing, the user's first sign-in stops at an *Update Account Information* page |

**Set the password.** A new user has no password and cannot sign in:

1. On alice's page, click the **Credentials** tab. It says **No credentials**.
2. Click **Set password**.
3. **Password**: `alice`. **Password confirmation**: `alice`.
4. Switch **Temporary** to **Off**.
5. Click **Save**, then confirm with **Save password**. Keycloak shows *The password has been set successfully.*

![The Set password dialog with Temporary off](images/m08-set-password.png)

> **Why "Temporary" off:** A temporary password must be changed at the first sign-in. Keycloak implements that as the required action *Update Password*. That is right for a real user who gets a starter password from an administrator, and wrong for a test user whose password should stay `alice`.

**Create `bob`** the same way:

1. Click **Users** in the menu on the left. The button is now called **Add user**. Click it.
2. **Email verified**: **On**. **Username**: `bob`. **Email**: `bob@shortly.test`. **First name**: `Bob`. **Last name**: `Developer`. Click **Create**.
3. **Credentials** tab → **Set password** → `bob` twice → **Temporary** **Off** → **Save** → **Save password**.

Click **Users** in the menu again:

![The user list with alice and bob](images/m08-user-list.png)

> **Note:** A password equal to the user name is acceptable for exactly one thing: users that exist only on a development machine. Keycloak stores a salted hash of it, never the password itself.

**Preview a token.** The admin console can show which claims a token *would* contain, without anyone signing in:

1. Click **Clients** → **shortly-web** → **Client scopes** tab → sub-tab **Evaluate**.
2. In **Users**, type `alice` and pick her from the list.
3. Click the **Generated access token** tab. It is one of a group of tabs that starts with **Effective protocol mappers** and **Effective role scope mappings**. Depending on the width of the window, the group is a row of tabs or a list at the right edge of the page.

The console shows the payload of an access token for alice. Find `"aud"`: it lists `shortly-api`. That is your mapper from 8.5 at work.

> **✅ Checkpoint:** The user list shows `alice` and `bob`. The generated access token for alice contains `"aud": [ "shortly-api", "account" ]` and `"azp": "shortly-web"`.

## 8.7 Record sign-in events

Keycloak can keep a record of every sign-in, token request and failure. Storing these **events** is off by default. Turn it on now, so that the next steps leave a trail you can read in 8.12.

1. Click **Realm settings** in the menu on the left, then the **Events** tab.
2. Click the sub-tab **User events settings**.
3. Switch **Save events** to **On**. Leave **Expiration** empty.
4. Click **Save**. Keycloak shows *Successfully saved configuration*.

![User events settings with Save events switched on](images/m08-save-events.png)

> **Note:** This is a development aid for this module. It is not part of the realm definition you write in module 9.

> **✅ Checkpoint:** **Save events** is **On**. Under **Events** in the menu on the left, the **User events** tab no longer shows the note *Saving user events turned off*.

## 8.8 Read the discovery document and the keys

Before any token exists, look at what the realm publishes about itself. Everything in this step is public: no sign-in is needed.

Open this address in a new browser tab:

```text
https://localhost:8080/realms/shortly/.well-known/openid-configuration
```

The browser shows a long JSON document (Edge and Chrome offer a **Pretty-print** checkbox at the top). This is the discovery document. To read the important fields, open a **second terminal** and run:

```powershell
$discovery = Invoke-RestMethod "https://localhost:8080/realms/shortly/.well-known/openid-configuration"
$discovery | Select-Object issuer, authorization_endpoint, token_endpoint, jwks_uri, end_session_endpoint | Format-List
```

Expected:

```text
issuer                 : https://localhost:8080/realms/shortly
authorization_endpoint : https://localhost:8080/realms/shortly/protocol/openid-connect/auth
token_endpoint         : https://localhost:8080/realms/shortly/protocol/openid-connect/token
jwks_uri               : https://localhost:8080/realms/shortly/protocol/openid-connect/certs
end_session_endpoint   : https://localhost:8080/realms/shortly/protocol/openid-connect/logout
```

| Field | Used in the flow diagram |
|---|---|
| `issuer` | The value of `iss` in every token. An API compares the two |
| `authorization_endpoint` | Step 2: where the browser is sent to sign in |
| `token_endpoint` | Step 6: where the code is exchanged for tokens |
| `jwks_uri` | Where an API downloads the public keys for the signature check |
| `end_session_endpoint` | Where the browser is sent to sign out |

> **Note:** The issuer contains the scheme, host and port under which you *called* Keycloak. Ask for the document at `https://127.0.0.1:8080/...` and the issuer says `127.0.0.1`. A token's `iss` follows the same rule, and an API compares it as plain text. This is why Keycloak has a fixed port in the AppHost, and why this course always uses `https://localhost:8080`.

Now the keys. Run:

```powershell
(Invoke-RestMethod $discovery.jwks_uri).keys | Select-Object kid, kty, alg, use | Format-Table
```

Expected: two keys. Your `kid` values differ, because every realm generates its own keys, and the two rows can come in either order:

```text
kid                                         kty alg      use
---                                         --- ---      ---
KpjorB91UxkMaur-A5_cU0pWKn8BS9MCrttUnGbMBng RSA RS256    sig
5L8KSaJLY2PoDYRSQ6XqZFU1-P2RN2VtaxZ7OEJhmPE RSA RSA-OAEP enc
```

Find the row with `use` = `sig` and `alg` = `RS256`, whichever position it has. It is the public half of the key that signs tokens. (The `enc` key is for encryption and is not used in Shortly.) Note the first characters of the `sig` key's `kid`. You will see them again in the token's header.

The private half never leaves Keycloak. In the admin console, click **Realm settings** → **Keys** tab:

![The Keys tab of the realm settings](images/m08-realm-keys.png)

The tab lists four keys, and the order of the rows on your screen can differ from the picture, so go by the **Algorithm** column. The row with **Algorithm** `RS256` and **Use** `SIG` has the same **Kid** as the JWKS entry. The `AES` and `HS512` rows are symmetric keys that Keycloak uses only for itself, which is why they are not in the JWKS. The console offers only **Public key** and **Certificate** buttons for it: even an administrator cannot export the private key here.

> **✅ Checkpoint:** `issuer` is exactly `https://localhost:8080/realms/shortly`, and the `kid` of the `RS256` key in the terminal equals the **Kid** of the `RS256` row on the **Keys** tab.

## 8.9 Walk the authorization code flow by hand

No client application can sign in yet (the Angular app is still the empty starter from module 1), so you play the client. The step numbers in the headings below refer to the flow diagram in Concepts.

Use the second terminal, and **keep it open until the end of 8.13**: the variables you create here are used again.

### Step 1: the PKCE verifier and challenge

```powershell
$verifier = [Convert]::ToBase64String([Security.Cryptography.RandomNumberGenerator]::GetBytes(32)).TrimEnd('=').Replace('+', '-').Replace('/', '_')
$challenge = [Convert]::ToBase64String([Security.Cryptography.SHA256]::HashData([Text.Encoding]::ASCII.GetBytes($verifier))).TrimEnd('=').Replace('+', '-').Replace('/', '_')
"verifier:  $verifier"
"challenge: $challenge"
```

Expected: two different lines of 43 characters each, for example:

```text
verifier:  oZBBsRKxNjugwgwejIzvjI8GZe8xXK8zqHl5BlAJg9w
challenge: km0Z_w_BZTY4YJ-ls3Oglr6OIUf6H7CpIrm-ghMpwiE
```

What the lines do:

- **Line 1, the code verifier.** `RandomNumberGenerator.GetBytes(32)` produces 32 cryptographically random bytes. `ToBase64String` turns them into text. The three calls at the end convert base64 into base64url: remove the `=` padding, replace `+` with `-` and `/` with `_`. These are the characters that are safe in a URL.
- **Line 2, the code challenge.** `SHA256.HashData` hashes the verifier's characters, and the result is base64url-encoded the same way. This is what the `S256` method of PKCE prescribes: `challenge = base64url(sha256(verifier))`.

The challenge is safe to show to anyone: nobody can compute the verifier from it. The verifier stays in this terminal until step 6.

### Step 2: the authorization request

Build the address that an app would redirect the browser to:

```powershell
$authorizeUrl = "https://localhost:8080/realms/shortly/protocol/openid-connect/auth" +
    "?client_id=shortly-web" +
    "&response_type=code" +
    "&scope=openid" +
    "&redirect_uri=http%3A%2F%2Flocalhost%3A4200%2F" +
    "&state=abc123" +
    "&code_challenge=$challenge" +
    "&code_challenge_method=S256"
$authorizeUrl
```

| Parameter | Meaning |
|---|---|
| The path | The `authorization_endpoint` from the discovery document |
| `client_id=shortly-web` | Which client is asking |
| `response_type=code` | "Answer with an authorization code": this selects the authorization code flow |
| `scope=openid` | "This is an OpenID Connect request, I also want an ID token" |
| `redirect_uri=...` | Where to send the code: `http://localhost:4200/`, URL-encoded (`%3A` is `:`, `%2F` is `/`). It must match the client's **Valid redirect URIs** |
| `state=abc123` | A value that Keycloak returns unchanged. A real app uses a random value per request |
| `code_challenge`, `code_challenge_method` | The PKCE challenge from step 1, and how it was computed |

Copy the printed address (one long line) and paste it into the address bar of your browser.

> **Tip:** `Start-Process $authorizeUrl` opens the address in your default browser.

### Steps 3 to 5: sign in, and catch the redirect

Keycloak shows the realm's sign-in page. It says **SHORTLY** at the top: the display name from 8.2. This is the page every Shortly user will see, and it is served by Keycloak, not by your app.

![The sign-in page of the shortly realm](images/m08-shortly-sign-in.png)

Before you sign in, read on to the end of step 6, because **the code you are about to receive is valid for 60 seconds**.

Sign in as `alice` with the password `alice`. Keycloak checks the password and redirects the browser to `http://localhost:4200/`. **Don't look at the page that appears. Look at the address bar.** It contains an address like this (one line):

```text
http://localhost:4200/?state=abc123&session_state=xcec3QJ-JFf65cXAwpn8Yf9H&iss=https%3A%2F%2Flocalhost%3A8080%2Frealms%2Fshortly&code=28bc770d-258f-14fe-33ca-37556a3e3f3d.xcec3QJ-JFf65cXAwpn8Yf9H.a6cf343c-afbc-41db-83e0-328bc2556492
```

| Parameter | Meaning |
|---|---|
| `state=abc123` | Your value from step 2, returned unchanged |
| `session_state` | The id of alice's new session at Keycloak |
| `iss` | The issuer that answered, so that a client that works with several servers can tell them apart |
| `code` | The **authorization code**: everything after `code=` up to the end of the address |

Copy the value of `code`. Click into the address bar first: some browsers shorten the address until you do.

**What the page itself shows does not matter.** Port 4200 is where the `web` resource of your AppHost runs the Angular dev server ([module 2](02-model-the-apphost.md)), so you most likely see the placeholder page of the new Angular app, with the browser tab titled `ShortlyWeb`. If `web` is not running, you see an error page such as **This site can't be reached** / *localhost refused to connect* instead. Both are fine, for the same reason: Keycloak's part ended when it answered the sign-in with a redirect, and the code is in the address of that redirect. Whatever answers at that address is the client's side of the flow. A real client reads the code from the address and exchanges it for tokens. The empty Angular app ignores it, and an error page does too, so the code is still unused and you can redeem it yourself in step 6.

> **Tip:** If you can't get the full address from the address bar, find it in the browser's developer tools: press F12 before signing in, open the **Network** tab, and after the sign-in look for the request to `localhost:4200` whose name starts with `?state=abc123`. Its URL is the redirect address.

This is the front channel of the flow, and you have just seen why it must not carry tokens: the code sat in the address bar, it is now in your browser history, and the browser handed it to whatever program listens on port 4200. That last point is why Keycloak sends codes only to registered redirect URIs.

### Step 6: exchange the code for tokens

Within 60 seconds of the redirect, run this in the second terminal. Replace `PASTE-THE-CODE-HERE` with the code you copied, and keep the single quotes:

```powershell
$code = 'PASTE-THE-CODE-HERE'
$tokens = Invoke-RestMethod -Method Post "https://localhost:8080/realms/shortly/protocol/openid-connect/token" -Body @{
    grant_type    = 'authorization_code'
    client_id     = 'shortly-web'
    code          = $code
    redirect_uri  = 'http://localhost:4200/'
    code_verifier = $verifier
}
$tokens | Select-Object token_type, expires_in, refresh_expires_in, scope | Format-List
```

Expected:

```text
token_type         : Bearer
expires_in         : 300
refresh_expires_in : 1800
scope              : openid profile email
```

`Invoke-RestMethod` sends the hashtable after `-Body` as a form post (`application/x-www-form-urlencoded`), which is the format the token endpoint requires. The request goes straight from PowerShell to Keycloak: this is the back channel.

| Field of the request | Meaning |
|---|---|
| `grant_type=authorization_code` | "I am redeeming an authorization code" |
| `client_id` | The same client as in step 2. There is no client secret, because the client is public |
| `code` | The one-time code from the redirect |
| `redirect_uri` | Must be identical to the one in step 2. Keycloak compares them |
| `code_verifier` | The PKCE secret from step 1. Keycloak hashes it and compares the result with the challenge from step 2 |

| Field of the answer | Meaning |
|---|---|
| `expires_in` 300 | The access token is valid for 300 seconds: the **Access Token Lifespan** from 8.2 |
| `refresh_expires_in` 1800 | The refresh token is valid for 1800 seconds: the **SSO Session Idle** time |
| `scope` | The scopes Keycloak granted. You asked for `openid`. `profile` and `email` were added because they are *default* client scopes of `shortly-web` (8.5). The order of the names has no meaning, and yours may differ |

`$tokens` also contains `access_token`, `id_token` and `refresh_token`. Each is one long line of text. You read them in the next step.

> **Note:** If the command fails with `invalid_grant` and *Code not valid*, the code was older than 60 seconds or had been used before. Start again at step 2: paste `$authorizeUrl` into the browser again. Keycloak remembers alice's session, so this time it redirects at once, without the sign-in page. Copy the new code and run the token request again. The verifier and the challenge can stay the same.

> **Note:** `$verifier`, `$authorizeUrl` and `$tokens` exist only in this terminal. If your commands run in separate shell sessions, replace `$verifier` in the token request with the verifier text that step 1 printed, in single quotes.

> **✅ Checkpoint:** The command prints `token_type : Bearer` and `expires_in : 300`, and `$tokens.access_token.Length` is greater than 1000.

## 8.10 Read the tokens

You decode the three tokens and connect every claim to the Keycloak setting that produced it.

A JWT's parts are base64url-encoded JSON. This small function decodes one part. Paste it into the second terminal:

```powershell
function Show-Claims([string]$jwt, [int]$part = 1) {
    $text = $jwt.Split('.')[$part].Replace('-', '+').Replace('_', '/')
    $text += '=' * ((4 - $text.Length % 4) % 4)
    [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($text)) | ConvertFrom-Json
}
```

- `Split('.')[$part]` takes one of the three parts of the token: `0` is the header, `1` (the default) is the payload.
- The two `Replace` calls and the next line turn base64url back into normal base64: restore `+` and `/`, and add the `=` padding that was removed.
- The last line decodes the bytes to text and parses the JSON.

The function does **not** check the signature. Reading a token and trusting a token are different things. Trusting it is the API's job in module 9.

> **Tip:** The website [jwt.io](https://jwt.io) shows the same when you paste a token into it. Only ever paste tokens from a development machine there: a token is a credential.

### The access token

Start with the header:

```powershell
Show-Claims $tokens.access_token 0 | Format-List
```

```text
alg : RS256
typ : JWT
kid : KpjorB91UxkMaur-A5_cU0pWKn8BS9MCrttUnGbMBng
```

`kid` is the id of the `RS256` signing key you saw in 8.8, in the JWKS and on the **Keys** tab. This is how an API knows which public key to verify the signature with.

Now the payload:

```powershell
Show-Claims $tokens.access_token | ConvertTo-Json -Depth 5
```

Your output has the same shape as this one, with your own ids and times (and possibly `"acr": "0"`, see the table below):

```json
{
  "exp": 1796557337,
  "iat": 1796557037,
  "auth_time": 1796557025,
  "jti": "onrtac:011f7d9c-76c1-1b00-5b71-38dc490bfc85",
  "iss": "https://localhost:8080/realms/shortly",
  "aud": [
    "shortly-api",
    "account"
  ],
  "sub": "af334904-8aea-4d57-b91d-3e7373e721eb",
  "typ": "Bearer",
  "azp": "shortly-web",
  "sid": "xcec3QJ-JFf65cXAwpn8Yf9H",
  "acr": "1",
  "allowed-origins": [
    "http://localhost:4200"
  ],
  "realm_access": {
    "roles": [
      "offline_access",
      "default-roles-shortly",
      "uma_authorization"
    ]
  },
  "resource_access": {
    "account": {
      "roles": [
        "manage-account",
        "manage-account-links",
        "view-profile"
      ]
    }
  },
  "scope": "openid profile email",
  "email_verified": true,
  "name": "Alice Developer",
  "preferred_username": "alice",
  "given_name": "Alice",
  "family_name": "Developer",
  "email": "alice@shortly.test"
}
```

| Claim | Meaning | Where it comes from |
|---|---|---|
| `iss` | **Issuer**: who created the token | The realm's URL, the `issuer` of the discovery document |
| `aud` | **Audience**: which resource servers the token is meant for | `shortly-api` comes from your audience mapper (8.5). `account` is explained below |
| `sub` | **Subject**: the user, as a stable id | alice's **ID** on the **Details** tab of her user page |
| `exp` | **Expires**: the token is invalid after this time. Seconds since 1970-01-01 UTC | `iat` plus the **Access Token Lifespan** (300 seconds) |
| `iat` | **Issued at** | The time of the token request |
| `azp` | **Authorized party**: the client the token was issued to | The `client_id` of your requests |
| `scope` | The granted scopes | The request's `scope` parameter plus the client's default client scopes |
| `typ` | `Bearer` marks an access token | Keycloak |
| `sid` | The id of the Keycloak session this token belongs to | The `session_state` of the redirect |
| `jti` | A unique id of this token | Keycloak |
| `acr` | **Authentication context class reference**: how strongly the user was authenticated for this token | Keycloak writes `1` when alice typed her password for this request, and `0` when it answered from her existing session without showing the sign-in page (single sign-on). You get `0` if you had to fetch a second code in 8.9. Both are fine |
| `allowed-origins` | The client's web origins | **Web origins** of `shortly-web` (the `+` became `http://localhost:4200`) |
| `name`, `given_name`, `family_name`, `preferred_username` | Who the user is | The mappers of the default client scope `profile` |
| `email`, `email_verified` | The user's email address | The mappers of the default client scope `email` |
| `realm_access`, `resource_access` | The user's realm roles and client roles | The mappers of the default client scope `roles` |

Two details deserve a closer look.

**`aud` has two entries.** You added `shortly-api`. `account` was added by a built-in mapper called *audience resolve*: every user created in the admin console gets the realm's default role, which includes roles on Keycloak's own `account` client (the page where users edit their profile), and the mapper adds every client on which the user has a role. `aud` can be a single string or an array. An API must find its own name in it and ignore the rest.

**`azp` is not `aud`.** `azp` says who *asked for* the token (`shortly-web`). `aud` says who the token is *for* (`shortly-api`). The Admin API checks `aud`.

To see the times as dates:

```powershell
$claims = Show-Claims $tokens.access_token
[DateTimeOffset]::FromUnixTimeSeconds($claims.iat).LocalDateTime
[DateTimeOffset]::FromUnixTimeSeconds($claims.exp).LocalDateTime
```

The second time is exactly five minutes after the first.

### The ID token

```powershell
Show-Claims $tokens.id_token | ConvertTo-Json
```

```json
{
  "exp": 1796557337,
  "iat": 1796557037,
  "auth_time": 1796557025,
  "jti": "38f1b34f-db4f-14d1-cf5a-9811b86dee2e",
  "iss": "https://localhost:8080/realms/shortly",
  "aud": "shortly-web",
  "sub": "af334904-8aea-4d57-b91d-3e7373e721eb",
  "typ": "ID",
  "azp": "shortly-web",
  "sid": "xcec3QJ-JFf65cXAwpn8Yf9H",
  "at_hash": "DBzmhoaVN8ardrMWweEozw",
  "acr": "1",
  "email_verified": true,
  "name": "Alice Developer",
  "preferred_username": "alice",
  "given_name": "Alice",
  "family_name": "Developer",
  "email": "alice@shortly.test"
}
```

Compare it with the access token:

- **`aud` is `shortly-web`**, a single string. The ID token is addressed to the client. `shortly-api` is missing, because the mapper has **Add to ID token** off. An API that checks the audience rejects an ID token. That is intended: an ID token is not a key to anything.
- **`typ` is `ID`**, and there are no role claims.
- `sub`, `iss` and the profile claims are the same. The Angular app will show `name` from this token in its header.

### The refresh token

```powershell
Show-Claims $tokens.refresh_token 0 | Format-List
Show-Claims $tokens.refresh_token | Select-Object typ, iss, aud, exp, iat | Format-List
```

The header says `alg : HS512`, and the payload has `typ : Refresh` and an `aud` equal to the issuer. The refresh token is addressed to Keycloak itself, and it is signed with a *symmetric* key that only Keycloak has. Nobody else can validate it, and nobody else needs to. A client should treat a refresh token as an opaque string. `exp` minus `iat` is 1800 seconds.

> **✅ Checkpoint:** In your access token, `iss` is `https://localhost:8080/realms/shortly`, `aud` contains `shortly-api`, `azp` is `shortly-web` and `preferred_username` is `alice`. In your ID token, `aud` is `shortly-web`.

## 8.11 Renew with the refresh token

In five minutes the access token is worthless. A client does not send the user through the sign-in again. It trades the refresh token for new tokens:

```powershell
$renewed = Invoke-RestMethod -Method Post "https://localhost:8080/realms/shortly/protocol/openid-connect/token" -Body @{
    grant_type    = 'refresh_token'
    client_id     = 'shortly-web'
    refresh_token = $tokens.refresh_token
}
(Show-Claims $renewed.access_token).exp - (Show-Claims $tokens.access_token).exp
```

Expected: a positive number, the seconds between your two token requests. The new access token expires that much later than the first one. No browser, no password: the refresh token alone was enough, which is why it must be protected even better than an access token.

The answer also contains a new refresh token (`$renewed.refresh_token`). The Angular app in module 10 does this in the background, shortly before each access token expires.

> **✅ Checkpoint:** The command prints a number greater than 0.

## 8.12 See the sign-in in the admin console

Everything you just did left traces in Keycloak. Go back to the admin console tab (realm **Shortly**).

**Sessions.** Click **Sessions** in the menu on the left:

![The Sessions page with alice's session](images/m08-sessions.png)

One row: user `alice`, with `shortly-web` in the **Clients** column. This is the session that the redirect announced as `session_state` and the tokens carry as `sid`. As long as it exists, alice's browser gets new codes without a password, and her refresh token works. The **⋮** menu at the end of the row has **Sign out**, which ends the session at once. The **Action** menu at the top right has **Sign out all active sessions**. Don't click either yet.

**The user.** Click `alice` in the **User** column. You are on her user page. The tabs you have not used yet:

- **Sessions** shows only her sessions, with a **Logout all sessions** button.
- **Role mapping** shows `default-roles-shortly`, the reason for the `account` audience and the role claims.
- **Credentials** shows that she has a password, when it was set, and a **Reset password** button. It never shows the password.

**Events.** Click **Events** in the menu on the left:

![The Events page with the LOGIN and CODE_TO_TOKEN events](images/m08-events.png)

The **User events** tab lists, newest first:

- `CODE_TO_TOKEN`: your token request in step 6. The code was exchanged for tokens.
- `LOGIN`: alice signed in on the sign-in page.

(If a first token request failed, there is also a `CODE_TO_TOKEN_ERROR`, and a mistyped password leaves a `LOGIN_ERROR`.) Click the **>** at the start of a row to see its details, for example `grant_type authorization_code` for `CODE_TO_TOKEN`. When a sign-in "does nothing" in an application, this list usually says why.

> **✅ Checkpoint:** **Sessions** shows one session for `alice` with the client `shortly-web`, and **Events** shows at least one `LOGIN` and one `CODE_TO_TOKEN` event for the client `shortly-web`.

## 8.13 What Keycloak refuses

A configuration is only as good as what it rejects. Try four things that must not work.

**1. An authorization request without PKCE.** Paste this address into the browser (one line):

```text
https://localhost:8080/realms/shortly/protocol/openid-connect/auth?client_id=shortly-web&response_type=code&scope=openid&redirect_uri=http%3A%2F%2Flocalhost%3A4200%2F&state=abc123
```

The browser lands on `localhost:4200` again (the same page as in 8.9), but the address bar has no code:

```text
http://localhost:4200/?error=invalid_request&error_description=Missing+parameter%3A+code_challenge_method&state=abc123&iss=...
```

Keycloak reports protocol errors to the client the same way it delivers codes: as parameters on the redirect URI. This is **Require PKCE** from 8.3.

**2. A redirect URI that is not registered.** Paste this address:

```text
https://localhost:8080/realms/shortly/protocol/openid-connect/auth?client_id=shortly-web&response_type=code&scope=openid&redirect_uri=https%3A%2F%2Fevil.example%2F
```

![Keycloak's error page for an invalid redirect URI](images/m08-invalid-redirect-uri.png)

This time Keycloak does *not* redirect. It shows its own error page: **We are sorry...** / *Invalid parameter: redirect_uri*. An address outside **Valid redirect URIs** gets nothing from Keycloak, not even an error message. Otherwise an attacker could have codes sent to their own site.

**3. The password grant.** In the second terminal:

```powershell
curl.exe -s -X POST "https://localhost:8080/realms/shortly/protocol/openid-connect/token" -d grant_type=password -d client_id=shortly-web -d username=alice -d password=alice
```

Expected:

```json
{"error":"unauthorized_client","error_description":"Client not allowed for direct access grants"}
```

The user name and password are correct, and it doesn't matter: **Direct access grants** is off for `shortly-web`. No script and no app can turn alice's password into a token. The only way to a token is Keycloak's own sign-in page.

**4. Using the code a second time.** The `$code` from 8.9 has already been redeemed. Send the same token request again:

```powershell
curl.exe -s -X POST "https://localhost:8080/realms/shortly/protocol/openid-connect/token" -d grant_type=authorization_code -d client_id=shortly-web -d "code=$code" -d "redirect_uri=http://localhost:4200/" -d "code_verifier=$verifier"
```

Expected:

```json
{"error":"invalid_grant","error_description":"Code not valid"}
```

A code works once. Keycloak goes one step further. A code that shows up twice may have been stolen, so Keycloak also cancels what the first use produced. Try to use the newest refresh token:

```powershell
curl.exe -s -X POST "https://localhost:8080/realms/shortly/protocol/openid-connect/token" -d grant_type=refresh_token -d client_id=shortly-web -d "refresh_token=$($renewed.refresh_token)"
```

Expected:

```json
{"error":"invalid_grant","error_description":"Session doesn't have required client"}
```

Keycloak removed `shortly-web` from alice's session. In the admin console, click **Sessions**: `shortly-web` is no longer in the **Clients** column for alice (a session without clients may not be listed at all). Click **Events**: the refused requests are there as `LOGIN_ERROR` and `CODE_TO_TOKEN_ERROR`.

The access token you already hold is a different matter. Nobody asks Keycloak about it, so it stays valid until its `exp`. That is the price of validating tokens locally, and the reason for the five minutes.

> **✅ Checkpoint:** All four attempts fail as described: an `error=invalid_request` redirect, the *Invalid parameter: redirect_uri* page, `unauthorized_client`, and `invalid_grant`.

## 8.14 Export the realm

You built the realm with about fifty clicks. A colleague who clones the repository has none of it, and neither do you after you reset your Docker volumes: the realm exists only in the Keycloak container's data volume. Keycloak can write a realm's configuration to a file.

1. Click **Realm settings** in the menu on the left.
2. Open the **Action** dropdown at the top right of the page and choose **Partial export**.
3. Switch **Include clients** to **On**. Leave **Include groups and roles** **Off**.
4. Click **Export**. The browser downloads a file named `realm-export.json`.

![The Partial export dialog](images/m08-partial-export.png)

Open the downloaded file in your editor and look for three things:

- **It is long:** about 2,500 lines. It contains every setting of the realm, including all the defaults you never touched, and all eight clients.
- **Your work is in it.** Search for `"clientId": "shortly-web"`. Below it you find `"publicClient": true`, `"standardFlowEnabled": true`, `"directAccessGrantsEnabled": false`, `"redirectUris"`, the attribute `"pkce.code.challenge.method": "S256"` and, under `"protocolMappers"`, your audience mapper with `"included.client.audience": "shortly-api"`. Every switch you clicked has a name in JSON.
- **The users are not in it.** Search for `alice`: no match. It is called a *partial* export because it leaves out users and masks secrets.

This is the bridge to the next module. Keycloak can also *import* such a file when it starts. In [module 9](09-secure-the-admin-api.md) you write a realm file that contains only what differs from the defaults (about 80 lines, including the two users), put it into the AppHost project, and let Aspire hand it to Keycloak. The realm becomes part of the source code.

You don't need the downloaded file any more. Delete it, or keep it outside the `Shortly` folder for reference. **Don't copy it into the repository.**

Stop the AppHost with `Ctrl+C` in the first terminal. The Keycloak container keeps running, and your realm stays in its volume.

> **✅ Checkpoint:** `realm-export.json` contains `"realm": "shortly"` and a client with `"clientId": "shortly-web"`, and no user named `alice`.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| The browser warns about the certificate at `https://localhost:8080`, or `Invoke-RestMethod` fails with a certificate error | The ASP.NET Core development certificate, which Aspire also gives to Keycloak, is not trusted | Run `dotnet dev-certs https --trust` ([module 0](00-introduction.md)) and restart the browser |
| The admin console rejects the `admin` password | You copied the masked dots, or the password of another AppHost | Reveal the value with the eye icon first, or run `aspire secret get Parameters:keycloak-password` in the `Shortly` folder |
| `https://localhost:8080` doesn't answer | Keycloak is still starting, or the AppHost isn't running | Wait for **Running** next to `keycloak` in the dashboard. If the container failed with *port is already allocated*, another program uses port 8080 ([module 2](02-model-the-apphost.md)) |
| A new client or user doesn't show up where you expect it, or the discovery document answers `{"error":"Realm does not exist"}` | You created things in the `master` realm, or misspelled the realm name | Check the top of the menu on the left. Switch realms under **Manage realms**. The realm name must be `shortly`, lower case |
| The sign-in page says *Invalid username or password* | Wrong password, or the password was never set (**Credentials** tab) | Set the password again in 8.6. After many failures, brute force detection locks the user for a while: wait a minute |
| After signing in, Keycloak shows *Update password* or *Update Account Information* instead of redirecting | **Temporary** was left on, or email, first name or last name is missing | Open the user: set the password again with **Temporary** off, fill in the missing fields, and remove any entry under **Required user actions** |
| The authorization request shows *We are sorry... Invalid parameter: redirect_uri* | **Valid redirect URIs** of `shortly-web` is not exactly `http://localhost:4200/*`, or the address in the request was changed | Compare with 8.3. Scheme (`http`), host, port and the `*` must match |
| The authorization request shows *We are sorry... Client not found* | The client id in the address differs from the client's **Client ID** | Check the spelling `shortly-web` in **Clients** |
| The token request answers `invalid_grant`, *Code not valid* | The code is older than 60 seconds or was used before | Get a new code (8.9, the note after step 6) |
| The token request answers `invalid_grant`, *PKCE verification failed: Code mismatch* | `$verifier` is not the verifier that produced the `code_challenge` in the address, for example because step 1 was run again in between | Run steps 1 and 2 again, then request a new code |
| The access token's `aud` has no `shortly-api` | The audience mapper is missing, has **Add to access token** off, or is on the wrong client | Redo 8.5. The mapper belongs to `shortly-web-dedicated` |
| The token request answers `invalid_request`, *DPoP proof is missing* | **Require DPoP bound tokens** was switched on for `shortly-web`, probably by mistake in 8.3 | **Clients** → **shortly-web** → **Settings** tab → **Capability config**: switch **Require DPoP bound tokens** to **Off** and click **Save**. Then get a new code (8.9, the note after step 6) |
| After the sign-in, the page at `http://localhost:4200/` is not what you expected: the Angular placeholder page (`ShortlyWeb`), an error page such as *This site can't be reached*, or something else | The placeholder page comes from the `web` resource of your own AppHost, which runs the Angular dev server on port 4200. An error page means that `web` is not running. Any other page means that another program has taken port 4200 | Nothing to fix for this module. The flow works in all three cases, because the code is in the address bar and not in the page: copy it from there. If it is not the placeholder page, check the `web` row in the dashboard before module 10 ([module 2](02-model-the-apphost.md), Troubleshooting) |

## Recap

You built nothing in the repository, and a lot in your head and in Keycloak:

- **Delegated access:** apps don't handle passwords. An authorization server signs users in and issues tokens. OAuth 2.0 covers authorization (access tokens), OpenID Connect adds authentication (ID tokens, discovery).
- **Roles:** the user is the resource owner, the Angular app the client, Keycloak the authorization server, and the Admin API the resource server.
- **Tokens:** the access token goes to the API, the ID token stays with the client, and the refresh token goes back to Keycloak. All three are JWTs. Anyone can read them, and nobody can change them.
- **Validation:** an API checks signature (with public keys from the JWKS), issuer, audience and expiry, and never calls Keycloak for a request.
- **The flow:** authorization code with PKCE. The password goes only to Keycloak, the browser carries only a one-time code, and the verifier proves that the token request comes from whoever started the sign-in.
- **Keycloak:** a `shortly` realm with the public client `shortly-web` (standard flow, PKCE required, redirect URIs for port 4200), the client `shortly-api` as a name for the audience, an audience mapper, and the users `alice` and `bob`.
- **In the admin console** you know where to find realm settings, clients and their mappers, users and credentials, sessions, events and keys.

The realm lives only in your Keycloak volume. The next module makes it reproducible and puts the Admin API behind it.

## Check your understanding

1. Alice's access token is copied by an attacker one minute after it was issued. What can the attacker do with it, for how long, and what can you do about it in Keycloak?

   <details><summary>Answer</summary>

   The attacker can call the Admin API as alice until the token's `exp`, about four more minutes. An access token is a bearer token: holding it is enough. You cannot take it back, because the API validates it locally and never asks Keycloak. Ending alice's session in Keycloak stops the refresh token, so no *new* access tokens are issued, but the stolen one works until it expires. This is why access tokens are short-lived and must travel only over HTTPS.

   </details>

2. The Angular app is a public client, so it has no secret. An attacker manages to read the authorization code from a redirect URL. Why can't the attacker turn it into tokens?

   <details><summary>Answer</summary>

   Because of PKCE. The token request must contain the code verifier whose SHA-256 hash was sent as `code_challenge` when the sign-in started. The verifier never appeared in a URL. It exists only in the app that started the flow. The attacker has the code and perhaps the challenge, but a hash cannot be reversed. Keycloak requires PKCE for `shortly-web`, so a request without a matching verifier fails. The code is also valid only once and only for a minute.

   </details>

3. An API receives a token that is correctly signed by the `shortly` realm and not expired. Its `aud` is `shortly-web`, and its `typ` is `ID`. Should the API accept it? Why does it matter?

   <details><summary>Answer</summary>

   No. It is an ID token: it tells the *client* who signed in and is not meant for any API. Its audience is the client, not `shortly-api`. If APIs accepted every validly signed token of the realm, a token issued for one purpose or one API could be used at another. The audience check makes a token usable only where it was meant to be used.

   </details>

4. In the access token, what is the difference between `sub`, `azp` and `aud`? Give the values from this module.

   <details><summary>Answer</summary>

   `sub` is the user the token is about: alice's user ID in Keycloak (a GUID). `azp` is the client that requested the token: `shortly-web`. `aud` is who the token is intended for: `shortly-api` (from the audience mapper), plus `account` for users who have Keycloak's default roles. Three different questions: who is it about, who asked for it, who may accept it.

   </details>

5. You paste the authorization address into the browser a second time, a few minutes after signing in. Keycloak redirects at once, without showing the sign-in page. Why, and where in the admin console can you see the reason?

   <details><summary>Answer</summary>

   Alice's browser has a session at Keycloak (a cookie for the realm), created by the first sign-in. While the session lives (30 minutes without use, **SSO Session Idle**), Keycloak treats further authorization requests from that browser as already authenticated. This is single sign-on. The session is listed under **Sessions** in the menu, and on the **Sessions** tab of alice's user page. Signing her out there brings the sign-in page back.

   </details>

## Commit

This module changed no files in the repository. Confirm it in the `Shortly` folder:

```powershell
git status --short
```

The command prints nothing, so there is nothing to commit. Your realm is in the Keycloak data volume, and the next module puts it under version control.

---

Next: [Module 9: Secure the Admin API](09-secure-the-admin-api.md)
