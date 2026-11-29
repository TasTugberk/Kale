# Connecting your application to Kale

**English** · [Türkçe](guide.tr.md)

> **New here?** The [quick start](quickstart.en.md) protects an API in five steps. This guide explains everything in depth.

This guide is for developers who want their application to use **Kale** for signing users in and for deciding who may do what. It starts from zero: you don't need to know Kale, OpenID Connect or OAuth before reading it. Every code sample in it was run against a real Kale.

The examples build a small application called **Orders**. It has two parts:

- **Orders.Api**, an ASP.NET Core API whose endpoints are protected by Kale.
- **Orders.Web**, the server of a web front end (e.g. React): it signs users in through Kale with the `Kale.Auth.Web` package and calls the API.

Your own application may have only an API, or a different front end; take the parts you need.

## Contents

1. [What Kale does for your application](#1-what-kale-does-for-your-application)
2. [The words you'll meet](#2-the-words-youll-meet)
3. [How the pieces talk to each other](#3-how-the-pieces-talk-to-each-other)
4. [Before you start](#4-before-you-start)
5. [Step 1: Register your application in Kale](#5-step-1-register-your-application-in-kale)
6. [Step 2: Add the Kale.Auth.Client package](#6-step-2-add-the-kaleauthclient-package)
7. [Step 3: List what users can do (operations)](#7-step-3-list-what-users-can-do-operations)
8. [Step 4: Protect your API](#8-step-4-protect-your-api)
9. [Step 5: Run it](#9-step-5-run-it)
10. [Step 6: Give people access](#10-step-6-give-people-access)
11. [Step 7: Sign users in from your web front end](#11-step-7-sign-users-in-from-your-web-front-end)
12. [Other front ends and languages (plain HTTP)](#12-other-front-ends-and-languages-plain-http)
13. [Desktop (WPF) applications](#13-desktop-wpf-applications)
14. [How Kale behaves (what to expect)](#14-how-kale-behaves-what-to-expect)
15. [Going to production](#15-going-to-production)
16. [Troubleshooting](#16-troubleshooting)
17. [Reference](#17-reference)

---

## 1. What Kale does for your application

Kale is a central sign-in and permission service. Instead of every application keeping its own users, passwords and permission rules, they all ask Kale.

- **Kale handles:** user accounts and passwords, the sign-in page (Turkish and English), roles, groups, who can use which application, and sessions (including stopping them).
- **Your application handles:** saying *what* can be done in it (its **operations**, e.g. "read orders", "approve orders") and marking each endpoint with the operation it needs.

An administrator then decides in Kale's admin UI which people get which operations, through roles. Your code never changes when permissions change, and a change takes effect at once, even for users who are signed in at the time.

## 2. The words you'll meet

| Word | Meaning | In the Orders example |
|---|---|---|
| **Application** | Your application as Kale knows it. It has a **key** (a short, permanent name), a **client secret** (its password towards Kale) and the addresses Kale may send users back to. | key `orders` |
| **Operation** | One thing a user can do in your application. You declare them in code; Kale stores them as `{key}.{Name}`. | `orders.OrderRead`, `orders.OrderCreate` |
| **Role** | A named set of operations in one application, made by an administrator. | `Clerk` = `orders.OrderCreate` |
| **Group** | A set of users who all get the same roles (handy for teams). | `Warehouse team` |
| **Access** | Whether a user may use your application at all. Signing in needs active access **and** a role. | |
| **Session** | One sign-in of one user to one application, with one chosen role. It lasts at most 8 hours. | |
| **Access token** | What your front end sends to your API on each request (`Authorization: Bearer …`). It lasts 10 minutes and names the user and the session, nothing else. | |
| **Refresh token** | Used by your front end to get a new access token without asking the user again. Each refresh answer has a new one: always keep the newest. | |

## 3. How the pieces talk to each other

```
 Browser                 Orders.Web                   Kale (AuthService)              Orders.Api
    |   open the site        |                                |                             |
    |----------------------->|  not signed in: go to Kale     |                             |
    |<-----------------------|------------------------------->|                             |
    |   Kale's sign-in page (user name, password; role if several)                          |
    |<------------------------------------------------------->|                             |
    |   back to Orders.Web with a one-time code               |                             |
    |----------------------->|  code + secret -> tokens       |                             |
    |                        |------------------------------->|                             |
    |                        |  GET /orders  (Bearer access token)                          |
    |                        |------------------------------------------------------------->|
    |                        |                                |  is this session active?    |
    |                        |                                |  which operations has its   |
    |                        |                                |  role? (gRPC, cached)       |
    |                        |                                |<----------------------------|
    |                        |  200 with the orders, or 401 / 403 / 503                     |
    |                        |<-------------------------------------------------------------|
```

- Orders.Api checks each token's signature itself, and asks Kale (over gRPC) whether the session is still active and which operations its role has. The answers are cached for a short time.
- When an administrator stops a session or edits a role, Kale tells your API at once (over a gRPC stream that `Kale.Auth.Client` keeps open, on the same connection as its questions), and your API forgets its cached answer within about a second. While that stream is interrupted, the cached answers simply run out: at most 20 seconds for a session, 5 minutes for a role's operations. (While the stream is up, a session's answer is kept for 2 minutes: its "session stopped" event removes it at once anyway.)

## 4. Before you start

You need:

- **.NET 10 SDK** (`dotnet --version` shows `10.x`).
- **A running Kale** and its address:
  - **For local development** run the stack from the Kale repository: `podman machine start`, then `./scripts/dev-stack.sh`. Kale is then at `http://auth.kale.localhost:8080/` (sign-in and tokens) and `http://localhost:8081/` (gRPC, local development only). The admin UI is at `http://localhost:8083/`.
  - **In a shared environment** ask the Kale team for its `https://` address.
- **A Kale administrator account** (to register your application and give people roles). Locally that's the user `admin`; its password is shown by `podman secret inspect --showsecret --format '{{.SecretData}}' kale_admin_password`.

## 5. Step 1: Register your application in Kale

Your application needs a **key**, a **name** and the addresses Kale may send users back to.

- **Key:** 2 to 63 characters: lowercase letters, digits and `-`, starting with a letter (e.g. `orders`). It is permanent: it's the client id, the token audience and the prefix of your operations.
- **Sign-in return address:** where your web front end receives users after sign-in. With ASP.NET Core's OpenID Connect handler (step 7) that's `https://<your-site>/signin-oidc`.
- **Sign-out return address:** `https://<your-site>/signout-callback-oidc`.
- Addresses must be `https://`. Plain `http://` is accepted only for `localhost`, and only by a Kale running for local development; a shared Kale accepts `https://` only.

**On a shared Kale** (test, production), ask the Kale team, or register in the admin UI: open **Applications**, press **New application**, fill in the form and press **Create**. The dialog then shows the **client secret once**: copy it now and store it safely. Kale keeps only a hash of it, so it can't show it again; if it's lost, open the application and use **New secret**. The old secret keeps working for a while (7 days by default), so your running instances don't fail before they get the new one (§15).

**On the local Kale**, create your projects first (for now `dotnet new web -n Orders.Api` and `dotnet new web -n Orders.Web` are enough; steps 2 and 7 fill them in), then register once for all of them, in the Kale repository:

```bash
./scripts/register-app.sh orders --web http://localhost:5199 <Orders.Api folder> <Orders.Web folder>
```

It registers the application and writes every setting (the secret included) into the .NET user secrets of each listed project, so you can skip the `dotnet user-secrets` commands in steps 4 and 7. List every project of the application in that one command: running it again later needs `--new-secret`, which writes a new secret into the projects you list (the old one keeps working for a while, like a new secret from the admin UI). The script needs a checkout of the Kale repository (and Podman and `jq`); without one, register in the admin UI (above) and set the settings with `dotnet user-secrets` (steps 4 and 7). See also the [quick start](quickstart.en.md).

> The same registration without the script: `podman exec -i kale-authservice dotnet AuthService.dll admin create-application orders "Orders" http://localhost:5199/signin-oidc http://localhost:5199/signout-callback-oidc`. It prints only the client secret, so you can pipe it straight into a secret store (step 4).

> The client secret is a password. Never commit it, never put it in `appsettings.json`, an environment variable in a compose file, or a log. Locally use .NET user secrets; in containers use a Podman secret mounted as a file (step 4).

## 6. Step 2: Add the Kale.Auth.Client package

`Kale.Auth.Client` is the package your API uses. It isn't on nuget.org: the Kale team publishes it to your company's NuGet feed with `scripts/publish-client.sh <feed>` (the feed's API key on standard input). From a feed, add the source in your project's folder (`dotnet new nugetconfig`, then `dotnet nuget add source <feed> --name kale --configfile nuget.config`) and the package, and skip the build below. Without a feed, build it from the Kale repository:

**Build the packages** (in the Kale repository):

```bash
dotnet pack src/Auth.Contracts -c Release -o ./packages
dotnet pack src/Auth.Client -c Release -o ./packages
```

This produces `Kale.Auth.Client.<version>.nupkg` and `Kale.Auth.Contracts.<version>.nupkg` (the client needs both).

**Point your solution at them** with a `nuget.config` next to your solution:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <add key="kale" value="/path/to/kale/packages" />
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
  </packageSources>
</configuration>
```

**Create the API project and add the package:**

```bash
dotnet new web -n Orders.Api
cd Orders.Api
dotnet add package Kale.Auth.Client
```

> NuGet caches a package version on your machine. When the Kale team ships a change, they raise the version; if you build the packages yourself after a change, raise `VersionPrefix` in Kale's `Directory.Build.props` first, or NuGet keeps using the copy it already has.

## 7. Step 3: List what users can do (operations)

Write one `enum` with everything a user can do in your application. Each member becomes an operation in Kale (`orders.OrderRead`, ...).

```csharp
// OrderOperations.cs
using Auth.Client;

namespace Orders.Api;

/// <summary>Everything a user can be allowed to do in this application.</summary>
public enum OrderOperations
{
    OrderRead,

    // Whoever may create orders may also read them.
    [Implies(OrderRead)] OrderCreate,

    OrderApprove,
}
```

- **`[Implies(...)]`:** holding this operation also gives the listed ones. Endpoints then only name the lowest operation they need. Implications may chain, but not loop.
- **Names:** English letters (A–Z, a–z), digits and `_`, starting with a letter or `_`, at most 100 characters. Don't add the `orders.` prefix yourself. Turkish letters (ç, ğ, ı, ö, ş, ü) compile, but Kale refuses the whole list: your application then runs with no operations registered, and its log says `AuthService rejected this application's operations: …`.
- **Changing the list:** your application sends the list to Kale when it starts and again every 5 minutes while it runs. New members are added at once. A member you removed becomes **obsolete** once no running instance has sent it for 30 minutes (Kale's setting `Operations:ObsoleteAfter`): roles can't be given it any more, and checks for it fail. The wait is for deployments: while old and new versions run side by side (or after a rollback), both versions' operations keep working. `[Implies]` follows the version that sent the operation last, and role caches in your application are refreshed when a change affects what a role holds.
- **Don't rename members.** A rename is a new operation; the old one becomes obsolete (30 minutes after the last instance that knew it stopped) and every role loses it. Add the new name, ask an administrator to give it to the roles, then remove the old one.
- **A member that comes back can get its old grants back.** Kale keeps an obsolete operation's role grants. If the member is declared again later (even months later), every role that still held it holds it again, without anyone granting it. A role whose operations were changed in the meantime has lost it: the admin UI drops obsolete grants on every change to a role. Check the roles after bringing a member back.

## 8. Step 4: Protect your API

### Program.cs

```csharp
using Auth.Client;
using Orders.Api;

var builder = WebApplication.CreateBuilder(args);

// Every setting comes from the "Kale" configuration section (appsettings, user secrets, environment). In a
// container, Kale:ClientSecretFile points at the mounted secret file instead.
builder.AddKaleAuth<OrderOperations>();

var app = builder.Build();

app.UseAuthentication();
app.UseAuthorization();

var orders = new List<Order> { new(1, "Coffee beans", Approved: false) };

// Anyone (no [Authorize]).
app.MapGet("/health", () => "OK");

// Users holding orders.OrderRead (or orders.OrderCreate, which implies it).
app.MapGet("/orders", [Authorize(OrderOperations.OrderRead)] () => orders);

app.MapPost("/orders", [Authorize(OrderOperations.OrderCreate)] (NewOrder input) =>
{
    var order = new Order(orders.Count + 1, input.Item, Approved: false);
    orders.Add(order);
    return Results.Created($"/orders/{order.Id}", order);
});

// Both attributes must pass (AND): OrderApprove, and OrderRead (directly or through OrderCreate).
app.MapPost("/orders/{id:int}/approve",
    [Authorize(OrderOperations.OrderApprove)] [Authorize(OrderOperations.OrderRead)] (int id) =>
    {
        var index = orders.FindIndex(o => o.Id == id);
        if (index < 0)
        {
            return Results.NotFound();
        }

        orders[index] = orders[index] with { Approved = true };
        return Results.Ok(orders[index]);
    });

// Any signed-in user whose Kale session is active, whatever their role holds (ASP.NET Core's plain check).
// Who is calling: the user's id ("sub") and their Kale session ("sid").
app.MapGet("/me", (HttpContext context) => new
{
    UserId = context.User.FindFirst("sub")?.Value,
    SessionId = context.User.FindFirst("sid")?.Value,
}).RequireAuthorization();

app.Run();

record Order(int Id, string Item, bool Approved);
record NewOrder(string Item);
```

**Rules for `[Authorize]`:**

- Use `Auth.Client`'s `[Authorize(...)]` with members of **your** operations enum. (Startup fails if an endpoint uses another enum.)
- **One attribute with several operations means OR:** `[Authorize(OrderOperations.OrderCreate, OrderOperations.OrderApprove)]` lets in users with either.
- **Several attributes mean AND:** every one of them must pass.
- **No attribute means public:** anyone can call the endpoint, even without a token.
- **ASP.NET Core's plain `[Authorize]` (or `RequireAuthorization()`) means any signed-in user:** a valid token whose Kale session is still active, whatever operations the role holds. It answers like `[Authorize(...)]`: **401** when the session has ended (also while the token itself is still valid), **503** when Kale can't be reached. `AddKaleAuth` adds the session check to ASP.NET Core's default policy, and to a fallback policy (`options.FallbackPolicy`, for endpoints without any attribute) if yours is only `RequireAuthenticatedUser()`. A default or fallback policy that checks anything else is left alone: add `.RequireKaleSession()` to it yourself, e.g. `options.DefaultPolicy = new AuthorizationPolicyBuilder().RequireAuthenticatedUser().RequireClaim("department").RequireKaleSession().Build();`
- It works the same on controllers and actions (`samples/SampleApp/MyNotesController.cs` is a runnable one):

```csharp
[ApiController]
[Route("orders")]
[Authorize(OrderOperations.OrderRead)]           // every action needs OrderRead...
public class OrdersController : ControllerBase
{
    [HttpGet]
    public IActionResult List() => Ok();

    [HttpPost("{id:int}/approve")]
    [Authorize(OrderOperations.OrderApprove)]    // ...and this one OrderApprove too (AND)
    public IActionResult Approve(int id) => Ok();
}
```

- **Name clash:** ASP.NET Core has its own `[Authorize]` in `Microsoft.AspNetCore.Authorization`. If a file imports that namespace too, the compiler can't tell them apart (error CS0104); leave that `using` out, or write `[Auth.Client.Authorize(...)]` (and `[Microsoft.AspNetCore.Authorization.Authorize]` for the plain one).
- **`[AllowAnonymous]` makes an endpoint public:** it skips Kale's check too. Use it only for endpoints that really need no sign-in.

**Who is calling:** the access token has only two claims about the user: `sub` (the user's id in Kale) and `sid` (the session id). It has no name, e-mail, roles or operations. Store your own data about users keyed by `sub`. Kale decides the operations, not the token, so a role change applies at once. The user's name comes with the sign-in instead: the **ID token** carries `name` (the display name) and `preferred_username` (the user name), current as of the sign-in or the latest refresh. A web front end with `Kale.Auth.Web` reads them from `GET /auth/me` (section 11); a desktop application from `KaleDesktopSignIn.User` (`Name`, `UserName`; section 13); other front ends from the ID token itself (section 12). Pass them on to your API yourself if it needs them.

**Checking in code, and "what may this user do?":** `AddKaleAuth` also registers `KaleAccess<YourOperations>`, for what an attribute can't express: a decision inside a method, or telling a front end which buttons to show. It asks exactly what `[Authorize(...)]` asks (the session must be active; the role's operations, implications included), from the same caches.

```csharp
// In Program.cs above (with using System.Security.Claims; at the top).
app.MapGet("/me/operations", async (ClaimsPrincipal user, KaleAccess<OrderOperations> access) =>
    (await access.GetOperationsAsync(user)).Select(operation => operation.ToString())).RequireAuthorization();

// Inside a method: everyone who may read orders sees open ones; approved ones only those who may approve.
app.MapGet("/orders/{id:int}", [Authorize(OrderOperations.OrderRead)] async (
    int id, ClaimsPrincipal user, KaleAccess<OrderOperations> access) =>
{
    var order = orders.Find(o => o.Id == id);
    if (order is null)
    {
        return Results.NotFound();
    }

    if (order.Approved && !await access.HasAsync(user, OrderOperations.OrderApprove))
    {
        return Results.Forbid();
    }

    return Results.Ok(order);
});
```

`HasAsync` is `false`, and `GetOperationsAsync` empty, for a user without an active Kale session (no `sid`, or the session ended). When Kale can't be reached and nothing cached can stand in, both throw `AuthServiceUnreachableException`: answer 503 (or show the buttons as unavailable), never guess. `samples/SampleApp`'s `GET /me` returns the caller's `sub` and operations this way.

**Calling another application's API:** Kale's tokens are made for one application. A user's access token has `aud` = your key, so only your application's API accepts it: if Orders.Api passes it on to Billing.Api, Billing refuses it (401). Your API's own client-credentials token (the one `Kale.Auth.Client` uses) is made for Kale (`aud` = `urn:kale:auth-api`) and works only there, not on another application's API. Kale can't turn either one into a token for another application today. What works:

- **The front end calls each API itself**, signed in to each application with that application's own sign-in (its own key, so its own tokens). Kale's own sign-in cookie means the user types the password only once.
- **Or the two API teams agree on a server-to-server path of their own**, outside Kale (e.g. a separate endpoint protected with mutual TLS or a secret they share). Billing then sees no Kale session: it has to trust Orders about who the user is and what they may do.

### Settings for local development (appsettings.Development.json)

```json
{
  "Kale": {
    "Authority": "http://auth.kale.localhost:8080/",
    "ApplicationKey": "orders",
    "GrpcAddress": "http://localhost:8081/",
    "AllowInsecureHttpDevOnly": true
  }
}
```

`scripts/register-app.sh` (step 1) writes all of these, the secret included, into the project's user secrets. To set them by hand, the client secret goes into .NET user secrets (on your machine, outside the project folder):

```bash
dotnet user-secrets init
dotnet user-secrets set "Kale:ClientSecret" "<the secret from step 1>"   # not needed if register-app.sh wrote it
```

> `AllowInsecureHttpDevOnly` allows plain `http://` addresses. Your application refuses to start with it outside the `Development` and `Testing` environments.

## 9. Step 5: Run it

```bash
dotnet run --urls http://localhost:5198
```

In the log you should see your operations arriving in Kale (later starts, and the sending every 5 minutes, log this at Information level only when operations were added, reactivated or made obsolete):

```
info: Auth.Client.OperationRegistrationService[...]
      Operations registered with AuthService: 3 added, 0 reactivated, 0 obsoleted, 0 unchanged.
```

If Kale isn't reachable yet, the application keeps trying in the background (with growing waits, up to 30 seconds) and serves requests meanwhile. Until it has loaded Kale's signing keys, users' tokens can't be checked (**401**); if Kale stops answering later, checks fail closed with **503**. Calling the API now gives **401** without a token. Users get in once an administrator has given them access (next step).

**Health check:** `AddKaleAuth` adds a health check named `kale` (`KaleAuthSetup.HealthCheckName`, also its tag), reported by `app.MapHealthChecks("/health")`. It is **Healthy** once Kale has accepted your operations, **Degraded** until then (Kale not reached yet; it keeps trying), and **Unhealthy** when Kale rejected them (see the names rule in step 3): then every protected request is refused until you fix the enum and deploy again. A default `/health` answers 200 for Degraded and 503 for Unhealthy, so a container whose Kale starts after it isn't marked unhealthy, but one whose operations were rejected is, and the deployment shows it. To keep Kale out of a liveness probe, map that probe with a filter, e.g. `app.MapHealthChecks("/alive", new HealthCheckOptions { Predicate = check => !check.Tags.Contains(KaleAuthSetup.HealthCheckName) })`. A failed re-registration later (every 5 minutes) keeps it Healthy: the operations registered earlier stay.

`AddKaleAuth` registers its own `IAuthorizationMiddlewareResultHandler` (`KaleAuthorizationResultHandler`), which turns Kale's refusals into 401 and 503. If your application needs its own result handler, derive it from `KaleAuthorizationResultHandler` and call `base.HandleAsync` for what it doesn't handle; any other result handler stops startup with a message saying so (it would turn those refusals back into 403).

## 10. Step 6: Give people access

An administrator does this in Kale's admin UI, once your operations are registered:

1. **Roles:** open **Applications**, then **Roles** on your application's row. Create a role with **New role** (e.g. `Clerk`), then open it from the list: **Add operations** lets you pick the operations it should have (e.g. `orders.OrderCreate`), and **Remove** takes one away.
2. **Users:** open **Users**, then the user. Under **Roles (direct)**, **Assign roles** lets you pick the role. That also gives the user access to your application (shown under **Access to applications**), unless their access there was turned off before: that stays off until an administrator turns it on.
3. **Optionally, groups:** under **Groups**, add the role and the users to a group (**Add roles**, **Add members**), instead of assigning roles one by one. Members get access the same way.

A user can sign in to your application only with **active access** and at least **one role** (direct or through a group). With several roles, the user picks one at sign-in, unless their access has a **default role** (set under **Access to applications**). Taking a role away leaves the access; turn access off there to stop someone signing in.

## 11. Step 7: Sign users in from your web front end

Your front end signs users in with **OpenID Connect** (authorization code + PKCE). Kale's applications are *confidential*: exchanging the code for tokens needs the client secret. That's why this must happen on a **server**: a server-side web app, or a backend for frontend. A browser-only app (SPA, e.g. React) can't keep the secret: the ASP.NET Core project that serves it, or sits in front of it, signs the user in and keeps the tokens, and the browser only holds a cookie.

The **`Kale.Auth.Web`** package does all of that with two lines. Below is **Orders.Web**, the server of a React front end. It uses the same Kale application as Orders.Api (key `orders`), because Kale's tokens are made for one audience: the application key.

```bash
dotnet new web -n Orders.Web
cd Orders.Web
dotnet add package Kale.Auth.Web
dotnet user-secrets init
dotnet user-secrets set "Kale:ClientSecret" "<the secret from step 1>"   # not needed if register-app.sh wrote it
```

(Without a NuGet feed, build it next to the others in the Kale repository: `dotnet pack src/Auth.Web -c Release -o ./packages`, with `Kale.Auth.Contracts` from step 2 in the same folder. It doesn't need `Kale.Auth.Client`.)

`appsettings.Development.json` (the same `Kale` section as an API's; `GrpcAddress` is where the sign-out ends the Kale session):

```json
{
  "Kale": {
    "Authority": "http://auth.kale.localhost:8080/",
    "GrpcAddress": "http://localhost:8081/",
    "ApplicationKey": "orders",
    "AllowInsecureHttpDevOnly": true
  },
  "OrdersApi": "http://localhost:5198/"
}
```

`Program.cs`:

```csharp
using Auth.Web;

var builder = WebApplication.CreateBuilder(args);

// Sign-in through Kale: every setting from the "Kale" section (in a container, Kale:ClientSecretFile).
builder.AddKaleSignIn();

// Orders.Api, called as the signed-in user: AddKaleAccessToken attaches their access token.
builder.Services.AddHttpClient("orders", http => http.BaseAddress = builder.Configuration.GetValue<Uri>("OrdersApi"))
    .AddKaleAccessToken();

var app = builder.Build();

app.UseDefaultFiles();   // the React build in wwwroot
app.UseStaticFiles();
// If you call app.UseRouting() yourself, call it before UseAuthentication(): /auth/login's check reads the endpoint.
app.UseAuthentication();
app.UseAuthorization();

// GET /auth/login, POST /auth/logout, GET /auth/me
app.MapKaleSignIn();

// The front end's API: passes Orders.Api's answer on.
app.MapGet("/api/orders", async (IHttpClientFactory httpClients) =>
{
    using var response = await httpClients.CreateClient("orders").GetAsync("orders");
    return Results.Content(await response.Content.ReadAsStringAsync(), "application/json", statusCode: (int)response.StatusCode);
}).RequireAuthorization();

app.Run();
```

Run both (`dotnet run --urls http://localhost:5198` in Orders.Api, `dotnet run --urls http://localhost:5199` in Orders.Web), with `http://localhost:5199` registered as the web address (`register-app.sh ... --web http://localhost:5199`, step 1). `samples/SampleWeb` in the Kale repository is the same thing, with a small page standing in for React.

**What the front end uses:**

| Request | What it does |
|---|---|
| `GET /auth/login?returnUrl=/orders` | **Open** it (a link, `location.href`): Kale's sign-in, then back to `returnUrl`, a path on this site (anything else gets 400). |
| `POST /auth/logout?returnUrl=/` | **A form** on your pages (not `fetch`: the browser has to go to Kale): signs out here, ends the Kale session from your server, then sends the browser to Kale to end its own sign-in too. A post from another site gets 403. |
| `GET /auth/me` | `{"sub": …, "name": …, "preferred_username": …}` for the signed-in user (their id in Kale, display name and user name, as of the sign-in), or **401**. |

```ts
// React, for example: who is signed in, and what to do on a 401
const me = await fetch("/auth/me");
if (me.status === 401) {
  location.href = "/auth/login?returnUrl=" + encodeURIComponent(location.pathname);
}
```

```html
<form method="post" action="/auth/logout"><button>Sign out</button></form>
```

**What the package does for you:**

- **Sign-in:** authorization code + PKCE with scopes `openid offline_access`, claim names as Kale writes them (`sub`, `sid`). The sign-in lasts at most **8 hours from sign-in**, like a Kale session, however often tokens are renewed. The cookie is httpOnly, SameSite=Lax, and Secure outside Development/Testing.
- **Fresh tokens:** a minute before the access token expires, the next request renews it with the refresh token and keeps the new refresh token. Parallel requests of one user share one renewal.
- **Session ended** (stopped by an administrator, the user signed in on another device, access or role removed): the user is signed out **of this application only**. What they see: a `fetch` gets **401** (often from your API's `[Authorize]` check, before the renewal notices), and the next page they open goes to Kale's sign-in, which asks for the password instead of signing them straight back in (that would end their session on the other device in turn). Their other applications keep signing them in without a password. To make someone enter the password everywhere, disable the user or change their password.
  - How: `/auth/login` asks Kale before trusting a sign-in (it renews the token even while it's fresh), and a cookie (`kale.<key>.ask-password`) makes the next sign-in ask for the password. That cookie is a convenience, not a security guarantee: without it, the sign-in is a plain one. It also keeps, encrypted, what the user's own sign-out (`POST /auth/logout`) needs to sign out at Kale after the session ended.
- **Sign-out:** your server ends the Kale session itself (Kale's gRPC `EndSession`, with your application's own credentials), so its tokens stop working even if the browser never gets to Kale's sign-out page (e.g. a closed tab). If Kale can't be reached for that, the sign-out still goes on (logged as a warning), and the session ends at Kale's sign-out page or when it expires.
- **Kale unreachable:** the user stays signed in; the next request tries again. Only a refusal from Kale signs anyone out.
- **Not signed in:** a protected endpoint answers a `fetch` with **401**, and sends a page that's being opened to Kale's sign-in. Signed in but not allowed: **403**.
- **Sign-in refused by Kale** (e.g. the user has no access to your application): the browser comes back to `returnUrl` with `?kaleError=access_denied`, so your front end shows its own message. If that page needs sign-in itself, it answers **401** instead of sending the browser to Kale again (which would refuse again at once).
- **Against cross-site requests:** a request that changes something (POST, PUT, PATCH, DELETE) counts as signed in only when it comes from your own site (its `Origin`). Logout checks the same.

**The user's token in your own code:** `await HttpContext.GetKaleAccessTokenAsync()` gives the current access token (null when nobody is signed in). An `HttpClient` with `.AddKaleAccessToken()` sends it by itself; use that client while handling the user's request.

**Where the tokens are kept:** on the server, encrypted with ASP.NET Core Data Protection; the cookie holds only a key (with the tokens in it, it would be about 7 KB on every request). By default they're in memory: restarting the application signs its users out of it (opening a page signs them back in through Kale, without a password while their Kale session lasts). **With several instances**, register a shared `IDistributedCache` (e.g. Valkey) and share the Data Protection keys between them (section 15).

**One project for the API and the front end:** call both `builder.AddKaleAuth<OrderOperations>()` and `builder.AddKaleSignIn()`, in either order. Each request is then checked with what it carries: an `Authorization: Bearer` token as before, otherwise the browser's cookie. `[Authorize(OrderOperations.OrderRead)]` works for both, with the same session and operation checks, so your React code calls your API with plain `fetch("/orders")`, no token in the browser.

**Things to keep in mind:**

- **Return addresses must match exactly** what's registered in Kale (step 1), including the port.
- **Behind a reverse proxy** that terminates TLS, your server sees `http` (and maybe the proxy's host name), while the return address and the same-origin checks are built from the request's scheme and host. Tell ASP.NET Core which proxy to believe, then call `app.UseForwardedHeaders()` first. On its own, `app.UseForwardedHeaders()` changes nothing: by default it reads no header.

```csharp
using System.Net;
using Microsoft.AspNetCore.HttpOverrides;

builder.Services.Configure<ForwardedHeadersOptions>(options =>
{
    // The scheme the browser used. Add ForwardedHeaders.XForwardedHost (with AllowedHosts) only if your proxy
    // doesn't pass the public Host header on as it is.
    options.ForwardedHeaders = ForwardedHeaders.XForwardedProto;
    options.KnownProxies.Add(IPAddress.Parse("10.0.0.5"));   // your proxy's address: only its headers count
});

var app = builder.Build();
app.UseForwardedHeaders();   // first, before everything else
```

- **What your API's refusals mean:** **401**: not signed in, or the Kale session has ended (stopped, signed in elsewhere, user disabled, access or role removed); open the sign-in page. **403**: signed in, but the role lacks the operation; show a "not allowed" message, don't retry in a loop. **503**: Kale couldn't be reached to check the session; nobody gets in meanwhile, try again in a moment.

## 12. Other front ends and languages (plain HTTP)

Kale speaks standard OpenID Connect, so any language can sign users in. Its discovery document is at `<Kale address>/.well-known/openid-configuration`. Most OpenID Connect libraries need only the Kale address, your key and your secret, set to "authorization code + PKCE", with scopes `openid offline_access`.

The same flow by hand, for the local Kale. Use your own key and return address in place of `orders` and `http://localhost:5199`; the return address must be registered (`register-app.sh ... --web <address>`).

**1. Make a PKCE pair** (a random secret and its SHA-256 hash), and a random `state`:

```bash
verifier="$(openssl rand -base64 48 | tr -d '=+/\n' | cut -c1-64)"
challenge="$(printf '%s' "$verifier" | openssl dgst -sha256 -binary | openssl base64 -A | tr '+/' '-_' | tr -d '=')"
state="$(openssl rand -hex 8)"
```

**2. Send the browser to Kale's sign-in:**

```
http://auth.kale.localhost:8080/connect/authorize
  ?client_id=orders
  &response_type=code
  &scope=openid%20offline_access
  &redirect_uri=http%3A%2F%2Flocalhost%3A5199%2Fsignin-oidc
  &code_challenge=<challenge>
  &code_challenge_method=S256
  &state=<state>
```

After sign-in Kale sends the browser to `http://localhost:5199/signin-oidc?code=...&state=...`. Check that `state` is yours.

**3. Exchange the code for tokens** (on your server; the secret goes in Basic authentication):

```bash
curl -s http://auth.kale.localhost:8080/connect/token -u "orders:<client secret>" \
  -d grant_type=authorization_code -d "code=<code>" \
  --data-urlencode "redirect_uri=http://localhost:5199/signin-oidc" -d "code_verifier=$verifier"
```

The answer has `access_token` (10 minutes), `refresh_token`, `id_token`, `expires_in` (600) and `token_type`.

The session starts here, not in step 2: Kale checks the user's access and role again, ends their earlier session in your application and creates the new one. If the user lost access (or the role) in between, the answer is `invalid_grant`: start the sign-in again. A code you never exchange changes nothing.

**4. Call your API** with `Authorization: Bearer <access_token>`.

**5. Refresh** before the access token expires (keep the new refresh token from the answer; the old one stops working after 30 seconds):

```bash
curl -s http://auth.kale.localhost:8080/connect/token -u "orders:<client secret>" \
  -d grant_type=refresh_token -d "refresh_token=<refresh_token>"
```

**6. Sign out:** send the browser to `connect/endsession` with `id_token_hint=<id_token>` and `post_logout_redirect_uri=<a registered sign-out return address>`. Kale ends the session the ID token names (with or without its own sign-in cookie), and signs the browser out of Kale too if it's signed in there as that user. A browser that never gets there (a closed tab) leaves the session open, so also end it from your server first: gRPC `kale.auth.v1.SessionService/EndSession` with `session_id` = the ID token's `sid`, authenticated with your application's client-credentials token (`grant_type=client_credentials`; the contract is `sessions.proto` in `Kale.Auth.Contracts`). Ending a session that has ended already succeeds; another application's session is `NOT_FOUND`.

**Errors at sign-in** come back to your return address as `?error=...`:

| `error` | Meaning |
|---|---|
| `access_denied` | The user has no active access to your application, or no role in it, or it is deactivated. |
| `login_required` | You sent `prompt=none` and the user isn't signed in at Kale. |
| `account_selection_required` | You sent `prompt=none` and the user has to choose a role. |
| `interaction_required` | You sent `prompt=none` and the user has to set up two-step sign-in first (Kale requires it there). |

**Optional sign-in parameters:**

- **`prompt=login`:** always ask for the password.
- **`prompt=none`:** never show a page; return one of the errors above instead.
- **`max_age=<seconds>`:** ask for the password again if the last sign-in is older than that.
- **`kale_role=<role id>`:** sign in with that role instead of the default role or the role picker, e.g. to let a user switch roles: while the user's Kale sign-in lasts, they aren't asked for the password, and the new session (with the new role) ends the old one. A role the user doesn't hold is ignored: Kale then uses the default role, or asks, as without the parameter. The role id is in the address of the role's page in the admin UI.

**An API in another language:** `Kale.Auth.Client` is for .NET. For an API written in another language:

- Validate the JWT yourself: the signature against Kale's JWKS (from the discovery document), `iss` = Kale's address (the discovery document's `issuer`), `aud` = your key, `typ` = `at+jwt`, and the lifetime (`exp`, `nbf`).
- Call Kale's gRPC services (`src/Auth.Contracts/Protos`) with a client-credentials token: `SessionService.GetSession` for whether the session is active, and `RoleService.GetEffectiveOperations` for its role's operations.
- `GetSession` also returns `expires_at` and `user_id`. `Kale.Auth.Client` uses only `status` and `role_id`; the others are for you, e.g. to stop asking about a session once `expires_at` has passed.
- Talk to the Kale team before doing this.

## 13. Desktop (WPF) applications

A desktop application (WPF, or any .NET app on a user's computer) can't keep a client secret: anyone with the installed program can read it. So it signs users in differently:

- **In the system browser**, never in a browser window inside the app, and never by asking for the password itself. The user types the password only into Kale's own page, where the address bar shows it's really Kale; someone already signed in to Kale in that browser isn't asked again.
- **As a public client** `<key>.desktop` (e.g. `orders.desktop`): no secret, authorization code + PKCE, then the browser comes back to the app on `http://127.0.0.1:<a free port>/callback`.
- **For the same application as its API:** the tokens have `aud` = your key, so **Orders.Api accepts them as they are**; nothing changes in the API.

The **`Kale.Auth.Desktop`** package does all of it. It has no dependencies and targets plain `net10.0`, so it works in WPF, WinForms, console apps and on any OS.

**1. Turn on desktop sign-in** for your application (it's off by default): in the admin UI open **Applications**, then your key, and choose **Turn on desktop sign-in**. Locally, `./scripts/register-app.sh orders --desktop <project>...` does it while registering, and later `podman exec kale-authservice dotnet AuthService.dll admin desktop-sign-in orders on`.

**2. Add the package** to the desktop project:

```bash
dotnet add package Kale.Auth.Desktop
```

(Without a NuGet feed, build it in the Kale repository like the others: `dotnet pack src/Auth.Desktop -c Release -o ./packages`. It needs no other Kale package.)

**3. Sign in and call your API.** One `KaleDesktopSignIn` for the whole app (it keeps the tokens):

```csharp
using Auth.Desktop;

var signIn = new KaleDesktopSignIn(new KaleDesktopOptions
{
    Authority = new Uri("https://auth.example.com/"),   // Kale's address
    ApplicationKey = "orders",                          // the same key as Orders.Api
});

await signIn.SignInAsync();        // opens the browser and waits until the user is back (up to 5 minutes)

// Every call to Orders.Api carries the user's access token, renewed a minute before it expires.
var api = new HttpClient(new KaleBearerHandler(signIn) { InnerHandler = new HttpClientHandler() })
{
    BaseAddress = new Uri("https://orders.example.com/"),
};
var orders = await api.GetStringAsync("orders");
```

In a **WPF** window (with `using System.ComponentModel;`, `using System.Net;` and `using System.Net.Http.Json;`):

```csharp
public partial class MainWindow : Window
{
    private readonly KaleDesktopSignIn _signIn = App.SignIn;   // created once, e.g. in App.xaml.cs
    private readonly HttpClient _api = App.Api;                 // with KaleBearerHandler, as above

    // WPF closes the app when an exception leaves an async void handler: every handler goes through methods that
    // catch what Kale.Auth.Desktop throws.
    private async void SignIn_Click(object sender, RoutedEventArgs e)
    {
        if (await TrySignInAsync())
        {
            await LoadOrdersAsync();
        }
    }

    private async void Refresh_Click(object sender, RoutedEventArgs e) => await LoadOrdersAsync();

    private async void SignOut_Click(object sender, RoutedEventArgs e)
    {
        try
        {
            await _signIn.SignOutAsync();   // forgets the tokens here, then opens Kale's sign-out in the browser
        }
        catch (Exception error) when (error is Win32Exception or IOException)
        {
            // Signed out here; the browser couldn't be opened (or your RefreshTokenStore failed).
            MessageBox.Show(error.Message);
        }
    }

    private async Task LoadOrdersAsync(bool signInIfNeeded = true)
    {
        try
        {
            Orders.ItemsSource = await _api.GetFromJsonAsync<List<Order>>("orders");
        }
        catch (Exception error) when (signInIfNeeded
            && (error is KaleSignInRequiredException || error is HttpRequestException { StatusCode: HttpStatusCode.Unauthorized }))
        {
            // Not signed in, or the session ended (an admin stopped it, the user signed in elsewhere): sign in, try once more.
            if (await TrySignInAsync())
            {
                await LoadOrdersAsync(signInIfNeeded: false);
            }
        }
        catch (Exception error) when (error is HttpRequestException or KaleSignInRequiredException)
        {
            MessageBox.Show(error.Message);      // Kale or the API unreachable, or refused again
        }
    }

    private async Task<bool> TrySignInAsync()
    {
        try
        {
            await _signIn.SignInAsync();
            UserName.Text = _signIn.User?.Name;
            return true;
        }
        catch (Exception error) when (error is KaleSignInException or TimeoutException or HttpRequestException or Win32Exception)
        {
            // Kale refused (e.g. no access), the user didn't finish in the browser, Kale is unreachable, or no browser
            // could be opened.
            MessageBox.Show(error.Message);
            return false;
        }
    }
}
```

`samples/SampleDesktop` is a small console version you can run against the local Kale: `dotnet run --project samples/SampleDesktop` (it signs in to `sample` and lists SampleApp's notes; the user needs access to `sample` with a role that has `sample.NoteRead`).

**What to know:**

| | |
|---|---|
| The browser after sign-in | Shows "you can close this window", in Turkish or English, following the computer's language. |
| Tokens | In memory: closing the app forgets them, and the user signs in again at the next start (often without a password, while their Kale sign-in in the browser lasts). |
| Staying signed in between starts | Give the options a `RefreshTokenStore` (`IRefreshTokenStore`: load and save one string). Store it protected for the current Windows user, e.g. with DPAPI: `ProtectedData.Protect(Encoding.UTF8.GetBytes(token), null, DataProtectionScope.CurrentUser)` from the `System.Security.Cryptography.ProtectedData` package, written to a file under `%LOCALAPPDATA%`. The package itself doesn't depend on it. |
| One session per application | A desktop sign-in and a web sign-in are the **same application**: signing in on the desktop ends the user's web session of that application, and the other way round. |
| The session ends (admin, expiry, signed in elsewhere) | Calls get `KaleSignInRequiredException` from the next renewal, and your API refuses the old token (401). Call `SignInAsync()` again. |
| Kale unreachable | `GetAccessTokenAsync()` throws `HttpRequestException`; the tokens stay and the next call tries again. |
| Signing out | `SignOutAsync()` forgets the tokens and opens Kale's sign-out in the browser, which ends the session and the browser's Kale sign-in. |
| Firewall | During a sign-in (until the browser comes back, at most `SignInTimeout`, 5 minutes) the app listens on `127.0.0.1` only: other computers can't reach it, but programs and web pages on the same computer can. That's why it checks `state` and the code needs the PKCE verifier only the app knows. |
| Local development | Kale's local address is plain http: set `AllowInsecureHttpDevOnly = true` there, and never in a build you ship. |

## 14. How Kale behaves (what to expect)

| Situation | What happens |
|---|---|
| Access token lifetime | 10 minutes. Refresh it a minute before. |
| Session lifetime | At most 8 hours from sign-in (configurable in Kale), however often you refresh. Then the user signs in again. |
| How long one password entry lasts | Kale's own sign-in lasts 8 hours from the password, and a session started near its end runs its own 8 hours: one password entry can cover up to 16 hours in one application. |
| When the session starts | When your application exchanges the code for tokens, not when Kale shows the sign-in page or sends the code. |
| The user signs in again (another device, another browser) | Their earlier session **in your application** ends once the new sign-in's code is exchanged; its tokens are refused. Sessions in other applications stay. |
| An administrator stops a session, disables the user, removes their access or role | The session ends. Your API refuses its token within about a second (within 20 seconds if its event stream from Kale is interrupted). Refreshing is refused at once. |
| An administrator deactivates your application | Nobody can sign in to it, and every open session in it ends. After it is reactivated, users sign in again: the old sessions don't come back. |
| An administrator changes a role's operations | Applies to signed-in users within about a second (within 5 minutes if its stream to Kale is interrupted). |
| Kale doesn't answer | Answers already cached are used until they run out (a session's: 2 minutes while the event stream from Kale is up, 20 seconds while it's down; a role's operations: 5 minutes). Then your API asks Kale again. If Kale doesn't answer within 5 seconds, the last answer stays usable for up to 5 more minutes; after that your API refuses (503). It never lets people in without an answer from Kale, and an answer that an event has already removed (a stopped session, an edited role) isn't used again. |
| The user has several roles | Kale asks which one at sign-in, unless their access has a default role. One session has one role. To use another role, the user signs in again and picks it. |

## 15. Going to production

- **Kale's address** is `https://` (`Kale:Authority`). Remove `AllowInsecureHttpDevOnly`: your application refuses to start with it outside Development/Testing.
- **gRPC** goes to the same `https://` address by default; leave `Kale:GrpcAddress` unset unless the Kale team gives you another one.
- **The network:** your servers need outbound HTTPS with HTTP/2 to Kale (port 443, or the port in Kale's address). Each instance keeps one gRPC stream open for Kale's events for as long as it runs: a proxy or firewall on the way must allow HTTP/2 and must not cut long-lived connections or buffer them. When the stream drops, the log says `The invalidation stream ended; reconnecting in …` (section 16).
- **Kale's certificate from your own (internal) CA:** your application must trust that CA, like any other https client on the machine. Put the CA certificate in the machine's trust store: on Windows the "Trusted Root Certification Authorities" store; in a Linux container mount it and set `SSL_CERT_FILE` to it (as Kale's production example does for its sample application; that file then replaces the system's list, so give it every CA your application needs), or add it with `update-ca-certificates`. Never switch certificate checks off. (`KaleAuthOptions.BackchannelHandler` could carry a check of its own, but such a handler sends no HTTP/2 keep-alive pings on the event stream, so prefer the trust store.)
- **Secrets as files:** the client secret is a mounted file (a Podman secret), read through `Kale:ClientSecretFile`, never an environment variable.
- **A new secret without downtime:** when Kale gives you a new client secret, the old one keeps working for a while (7 days by default; the Kale team sees the exact time). Replace your Podman secret and restart your instances one by one (the secret is read at startup); tell the Kale team when all of them run with the new one, so they can retire the old one. After a leak they can stop the old one at once instead.
- **Register your production addresses** in Kale (`https://…/signin-oidc`, `https://…/signout-callback-oidc`). Each environment can have its own Kale application and secret.
- **A web front end (`Kale.Auth.Web`)** keeps its users' sign-ins encrypted with ASP.NET Core Data Protection. Persist its keys (e.g. `builder.Services.AddDataProtection().PersistKeysToFileSystem(...)` on a mounted volume): in a container they are otherwise lost on every restart, and every user is signed out. With several instances, share those keys and register a shared `IDistributedCache` (e.g. Valkey), so every instance knows every sign-in. Behind a reverse proxy, configure forwarded headers (section 11, "Behind a reverse proxy") so return addresses use the public `https://` address.

Example `appsettings.Production.json` (with no secrets in it):

```json
{
  "Kale": {
    "Authority": "https://auth.example.com/",
    "ApplicationKey": "orders",
    "ClientSecretFile": "/run/secrets/orders_client_secret"
  }
}
```

## 16. Troubleshooting

| Symptom | Likely cause |
|---|---|
| Startup fails: "Kale isn't configured: set Kale:Authority, Kale:ApplicationKey and Kale:ClientSecret …" (with `services.AddKaleAuth(options => …)`: "Set KaleAuthOptions.ApplicationKey and ClientSecret.") | A setting is missing, usually the secret. Locally, `scripts/register-app.sh` writes them all (step 1), or set the secret yourself: `dotnet user-secrets set "Kale:ClientSecret" ...` in the project's folder. (With `dotnet run --no-build`, user secrets set up after the last build aren't seen; run a normal `dotnet run`.) |
| Startup fails: "...must use https (AllowInsecureHttpDevOnly is for local development only)." | An `http://` address without `AllowInsecureHttpDevOnly`. |
| Startup fails about an endpoint's `[Authorize]` | It uses members of another enum than the one given to `AddKaleAuth<T>`. |
| Startup fails: "KaleAuthOptions.AllowInsecureHttpDevOnly is only allowed in Development and Testing." | `AllowInsecureHttpDevOnly` is set outside Development/Testing. Remove it and use `https://` addresses. |
| Log: `AuthService rejected this application's operations: …` | An operation name is invalid (e.g. a Turkish letter, or longer than 100 characters), or `[Implies]` loops. The log says which. No operation is registered until you fix it, and the `kale` health check is Unhealthy (`/health` answers 503). |
| Log, repeating: `Couldn't register operations with AuthService; retrying in …` | Kale isn't reachable (check `Kale:GrpcAddress`, locally `http://localhost:8081/`, and that the stack runs), or the client secret is wrong (Kale refuses the application's own sign-in). |
| 401 on every call | No token, an expired one, or one made for another application (its `aud` isn't your key). |
| 401 for a user who was signed in | Their Kale session ended (stopped by an administrator, signed in on another device, user disabled, access or role removed). They sign in again. |
| 403 for a user who should be allowed | Their role lacks the operation (check **Roles** in the admin UI). |
| Log warning, repeating: `The invalidation stream ended; reconnecting in …` | Your instance lost its event stream from Kale: Kale restarted, or a proxy or firewall cuts long-lived HTTP/2 connections (section 15). Meanwhile cached answers run out sooner (20 seconds for a session). Once in a while is normal; every few minutes is a network setting to fix. |
| 503 from your API | Kale isn't reachable from your API (check `Kale:GrpcAddress` and that Kale runs), and no answer it cached earlier can stand in. |
| Sign-in ends at your site with `error=access_denied` (with `Kale.Auth.Web`: `?kaleError=access_denied`) | The user has no active access or no role in your application (step 6), or the application is deactivated. |
| Log of a web front end: `Couldn't end the user's Kale session from the server` | Kale's gRPC isn't reachable from it (check `Kale:GrpcAddress`, locally `http://localhost:8081/`). The sign-out still worked here; the session ends at Kale's sign-out page or when it expires. |
| Users of a web front end are signed out after every restart or deployment | Its Data Protection keys or its sign-ins are kept in memory or in the container (section 15). |
| Log: `The SSL connection could not be established`, with `PartialChain` or `UntrustedRoot` | Your machine doesn't trust the CA that issued Kale's certificate (section 15, internal CA). |
| Kale shows an error instead of the sign-in page | The `redirect_uri` doesn't exactly match a registered sign-in return address. |
| `invalid_grant` when refreshing | An old refresh token (replaced more than 30 seconds ago), or the session ended. Sign in again. |

## 17. Reference

**`KaleAuthOptions`** (configuration section `Kale`):

| Setting | Required | Meaning |
|---|---|---|
| `Authority` | yes | Kale's address, e.g. `https://auth.example.com/`. |
| `ApplicationKey` | yes | Your application's key in Kale. |
| `ClientSecret` | yes | Your client secret (from user secrets locally). |
| `ClientSecretFile` | in containers | A file holding the client secret (a mounted Podman secret); read at startup, instead of `ClientSecret`. |
| `GrpcAddress` | no | Kale's gRPC address when it's not `Authority` (locally `http://localhost:8081/`). |
| `AllowInsecureHttpDevOnly` | no | Allows `http://` addresses; Development/Testing only. |

`Kale.Auth.Web` (`AddKaleSignIn`) reads `Authority`, `ApplicationKey`, `ClientSecret` (or `ClientSecretFile`), `GrpcAddress` (for the sign-out) and `AllowInsecureHttpDevOnly` from the same section.

**Ending a session from your API's server** (`Kale.Auth.Client`): `AddKaleAuth` registers `KaleSessions`. `await kaleSessions.EndAsync(sid)` ends one of your application's sessions (`sid` is the token's claim): its tokens are refused at once, by this instance right away and by your other instances through Kale's event. It returns `true` when the session is ended (also when it had ended already) and `false` when Kale doesn't know it or it belongs to another application. It throws `AuthServiceUnreachableException` when Kale can't be reached. `Kale.Auth.Web`'s sign-out does this for you.

**Kale's endpoints** (relative to its address):

| Path | Used for |
|---|---|
| `.well-known/openid-configuration` | Discovery (endpoints, keys). |
| `connect/authorize` | Starting sign-in in the browser. |
| `connect/token` | Code → tokens, refresh. |
| `connect/endsession` | Sign-out. |

**Token contents** (the ones to use; tokens also carry standard claims such as `iss`, `iat` and `jti`): access token: `sub` (user id), `sid` (session id), `aud` (your key), `exp`, `client_id`, `scope`; type `at+jwt`. ID token: `sub`, `sid`, `name` (display name), `preferred_username` (user name), `auth_time` (when the user signed in) and `amr` (how: `["pwd"]`, or `["pwd", "otp"]` when they also entered a two-step sign-in code).
