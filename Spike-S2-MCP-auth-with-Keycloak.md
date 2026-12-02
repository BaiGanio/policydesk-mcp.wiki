# Spike S2 — MCP login with Keycloak, token exchange, elicitation

> Issue: **#2** · Time limit: **3 hours** · Code is thrown away, **except the realm file** (kept for #6).
> ADRs: 0011 (Keycloak/Entra), 0012 (MCP auth), 0013 (token exchange), 0014 (roles), 0022 (stateless), 0025 (confirmation).

## 1. What you build

```mermaid
sequenceDiagram
  actor U as alice
  participant I as MCP Inspector
  participant K as Keycloak (realm policydesk)
  participant M as Spike.Mcp
  participant A as Spike.EchoApi
  I->>M: POST /mcp (no token)
  M-->>I: 401 + WWW-Authenticate: resource_metadata=…
  I->>M: GET /.well-known/oauth-protected-resource
  M-->>I: { authorization_servers: [Keycloak] }
  I->>K: authorize (code + PKCE S256)
  U->>K: login alice / password
  K-->>I: access token (aud = policydesk-mcp-server)
  I->>M: POST /mcp tools/call whoami (Bearer)
  M->>K: token exchange (audience = policydesk-api)
  K-->>M: new token (aud = policydesk-api, sub = alice)
  M->>A: GET /echo (Bearer new token)
  A-->>M: { sub, aud, roles }
  M-->>I: "You are alice; API saw alice"
```

```
s2/
  Spike.AppHost/        Keycloak + realm import, Spike.Mcp, Spike.EchoApi
  Spike.ServiceDefaults/
  Spike.Mcp/            MCP server: JWT + resource metadata, tools whoami / confirm_demo
  Spike.EchoApi/        one endpoint /echo that returns the token's claims
  realms/policydesk-realm.json   ← KEEP (moves to infra/keycloak/ in #6)
```

## 2. Before you start

- Spike S1 passed P1 (Aspire + containers work).
- Know the Keycloak version you get: `docker run --rm quay.io/keycloak/keycloak:latest --version`. Standard token exchange needs **26.2 or newer**.

## 3. Steps

### Step 1 — The realm file (P1)

Create `realms/policydesk-realm.json`. Short version (add more fields if Keycloak asks):

```json
{
  "realm": "policydesk",
  "enabled": true,
  "roles": { "realm": [
    { "name": "Claims.Read" }, { "name": "Claims.Write" },
    { "name": "Policies.Read" }, { "name": "Documents.Read" } ] },
  "groups": [ { "name": "desk-de" }, { "name": "desk-bg" }, { "name": "travel-specialists" } ],
  "users": [
    { "username": "alice", "enabled": true, "firstName": "Alice", "lastName": "Demo", "email": "alice@example.test",
      "credentials": [ { "type": "password", "value": "dev-only-not-a-secret" } ],
      "realmRoles": [ "Claims.Read", "Claims.Write", "Policies.Read", "Documents.Read" ], "groups": [ "/desk-bg" ] },
    { "username": "bob", "enabled": true, "firstName": "Bob", "lastName": "Demo", "email": "bob@example.test",
      "credentials": [ { "type": "password", "value": "dev-only-not-a-secret" } ],
      "realmRoles": [ "Claims.Read", "Policies.Read" ], "groups": [ "/desk-de" ] },
    { "username": "carol", "enabled": true, "firstName": "Carol", "lastName": "Demo", "email": "carol@example.test",
      "credentials": [ { "type": "password", "value": "dev-only-not-a-secret" } ], "realmRoles": [] }
  ],
  "clientScopes": [ {
    "name": "policydesk-roles", "protocol": "openid-connect",
    "attributes": { "include.in.token.scope": "false" },
    "protocolMappers": [ {
      "name": "realm roles flat", "protocol": "openid-connect", "protocolMapper": "oidc-usermodel-realm-role-mapper",
      "config": { "claim.name": "roles", "multivalued": "true", "access.token.claim": "true", "jsonType.label": "String" } } ] } ],
  "clients": [
    { "clientId": "policydesk-mcp-client", "publicClient": true, "standardFlowEnabled": true,
      "redirectUris": [ "http://localhost:6274/*" ], "webOrigins": [ "+" ],
      "attributes": { "pkce.code.challenge.method": "S256" },
      "defaultClientScopes": [ "policydesk-roles", "profile" ],
      "protocolMappers": [ { "name": "aud mcp-server", "protocol": "openid-connect", "protocolMapper": "oidc-audience-mapper",
        "config": { "included.client.audience": "policydesk-mcp-server", "access.token.claim": "true" } } ] },
    { "clientId": "policydesk-mcp-server", "publicClient": false, "secret": "dev-only-not-a-secret",
      "standardFlowEnabled": false, "serviceAccountsEnabled": false,
      "attributes": { "standard.token.exchange.enabled": "true" },
      "defaultClientScopes": [ "policydesk-roles" ] },
    { "clientId": "policydesk-api", "publicClient": false, "bearerOnly": true,
      "secret": "dev-only-not-a-secret", "defaultClientScopes": [ "policydesk-roles" ] }
  ]
}
```

**Why each client exists:**

| Client | Kind | Job |
|---|---|---|
| `policydesk-mcp-client` | public, PKCE | MCP Inspector / chat apps log users in (ADR-0012) |
| `policydesk-mcp-server` | confidential | audience of the user token; **requester** of token exchange (ADR-0013) |
| `policydesk-api` | bearer-only | audience of the exchanged token |

> Check in the Keycloak admin UI (http://localhost:8080, admin/admin from Aspire) that the token-exchange switch is on for `policydesk-mcp-server`. The attribute name above is my best knowledge — **if the import ignores it, turn it on in the UI and export the realm again**. Also check the MCP Inspector callback URL it shows and fix `redirectUris`.

### Step 2 — AppHost (P1)

```csharp
var builder = DistributedApplication.CreateBuilder(args);

var keycloak = builder.AddKeycloak("keycloak", 8080)
                      .WithRealmImport("./realms");          // folder with policydesk-realm.json

var echo = builder.AddProject<Projects.Spike_EchoApi>("echo-api")
                  .WithReference(keycloak).WaitFor(keycloak);

builder.AddProject<Projects.Spike_Mcp>("mcp")
       .WithReference(keycloak).WaitFor(keycloak)
       .WithReference(echo);

builder.Build().Run();
```

### Step 3 — Echo API (P5)

```csharp
// Spike.EchoApi/Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.AddServiceDefaults();
builder.Services.AddAuthentication().AddJwtBearer(o =>
{
    o.Authority = "http://localhost:8080/realms/policydesk";
    o.Audience = "policydesk-api";                 // only exchanged tokens pass
    o.RequireHttpsMetadata = false;                // local only
    o.MapInboundClaims = false;                    // keep "sub", "roles" as they are
});
builder.Services.AddAuthorization();
var app = builder.Build();
app.MapDefaultEndpoints();
app.MapGet("/echo", (System.Security.Claims.ClaimsPrincipal u) => new
{
    sub = u.FindFirst("sub")?.Value,
    aud = u.FindAll("aud").Select(c => c.Value),
    roles = u.FindAll("roles").Select(c => c.Value)
}).RequireAuthorization();
app.Run();
```

### Step 4 — MCP server with resource metadata (P2, P4)

Package: `ModelContextProtocol.AspNetCore` 2.x, `Microsoft.AspNetCore.Authentication.JwtBearer`.

```csharp
// Spike.Mcp/Program.cs
using Microsoft.AspNetCore.Authentication.JwtBearer;
using ModelContextProtocol.AspNetCore.Authentication;

const string issuer = "http://localhost:8080/realms/policydesk";
var mcpUrl = new Uri("http://localhost:5100/mcp");         // use the port Aspire gives the mcp project

var builder = WebApplication.CreateBuilder(args);
builder.AddServiceDefaults();

builder.Services.AddAuthentication(o =>
{
    o.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    o.DefaultChallengeScheme = McpAuthenticationDefaults.AuthenticationScheme;   // sends the 401 + resource_metadata
})
.AddJwtBearer(o =>
{
    o.Authority = issuer;
    o.Audience = "policydesk-mcp-server";        // P4: other audiences → 401
    o.RequireHttpsMetadata = false;
    o.MapInboundClaims = false;
})
.AddMcp(o => o.ResourceMetadata = new()
{
    Resource = mcpUrl,
    AuthorizationServers = { new Uri(issuer) },
    ScopesSupported = ["openid", "profile"]
});

builder.Services.AddAuthorization();
builder.Services.AddHttpContextAccessor();
builder.Services.AddHttpClient("echo", c => c.BaseAddress = new Uri("https+http://echo-api"));  // Aspire service discovery
builder.Services.AddSingleton<TokenExchanger>();

builder.Services.AddMcpServer()
       .WithHttpTransport()                       // stateless default (check in SDK 2.x)
       .WithTools<SpikeTools>();

var app = builder.Build();
app.MapDefaultEndpoints();
app.UseAuthentication();
app.UseAuthorization();
app.MapMcp("/mcp").RequireAuthorization();
app.Run();
```

> The names `McpAuthenticationDefaults`, `AddMcp` and `ResourceMetadata` come from the SDK's protected-server sample. If they differ in 2.x, open the SDK repo sample "ProtectedMcpServer" and copy its setup. Note the difference in the issue.

Check P2 with curl:

```bash
curl -i -X POST http://localhost:5100/mcp            # expect 401 + WWW-Authenticate: Bearer resource_metadata="…"
curl http://localhost:5100/.well-known/oauth-protected-resource
```

### Step 5 — Token exchange (P5)

```csharp
// Spike.Mcp/TokenExchanger.cs — spike version of IApiTokenProvider (ADR-0013)
public sealed class TokenExchanger(IHttpClientFactory http)
{
    public async Task<string> ExchangeAsync(string userToken, CancellationToken ct)
    {
        using var client = http.CreateClient();
        var form = new Dictionary<string, string>
        {
            ["grant_type"] = "urn:ietf:params:oauth:grant-type:token-exchange",
            ["client_id"] = "policydesk-mcp-server",
            ["client_secret"] = "dev-only-not-a-secret",        // spike only; #9 reads it from config
            ["subject_token"] = userToken,
            ["subject_token_type"] = "urn:ietf:params:oauth:token-type:access_token",
            ["requested_token_type"] = "urn:ietf:params:oauth:token-type:access_token",
            ["audience"] = "policydesk-api"
        };
        var res = await client.PostAsync(
            "http://localhost:8080/realms/policydesk/protocol/openid-connect/token",
            new FormUrlEncodedContent(form), ct);
        res.EnsureSuccessStatusCode();
        using var doc = await System.Text.Json.JsonDocument.ParseAsync(await res.Content.ReadAsStreamAsync(ct), cancellationToken: ct);
        return doc.RootElement.GetProperty("access_token").GetString()!;
    }
}
```

### Step 6 — Tools (P3, P5, P6, P7)

```csharp
// Spike.Mcp/SpikeTools.cs
using System.ComponentModel;
using System.Net.Http.Headers;
using ModelContextProtocol.Server;

[McpServerToolType]
public sealed class SpikeTools(IHttpContextAccessor ctx, IHttpClientFactory http, TokenExchanger exchanger)
{
    [McpServerTool(Name = "whoami", ReadOnly = true), Description("Shows who you are and what the API sees.")]
    public async Task<string> WhoAmI(CancellationToken ct)
    {
        var user = ctx.HttpContext!.User;
        if (!user.HasClaim("roles", "Claims.Read"))                 // P6: in #8 this becomes a 403 insufficient_scope
            throw new UnauthorizedAccessException("Missing role Claims.Read");

        var userToken = ctx.HttpContext.Request.Headers.Authorization.ToString()["Bearer ".Length..];
        var apiToken = await exchanger.ExchangeAsync(userToken, ct);   // no passthrough (ADR-0012)

        using var client = http.CreateClient("echo");
        client.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", apiToken);
        var echo = await client.GetStringAsync("/echo", ct);
        return $"MCP saw {user.FindFirst("preferred_username")?.Value}; API saw {echo}";
    }

    [McpServerTool(Name = "confirm_demo"), Description("Asks the user to confirm, then answers.")]
    public async Task<string> ConfirmDemo(McpServer server, CancellationToken ct)
    {
        // P7 — elicitation. API names are my best guess for SDK 2.x; check the SDK "Elicitation" sample.
        var answer = await server.ElicitAsync(new()
        {
            Message = "Add the demo note to CLM-2026-000123?",
            RequestedSchema = new() { Properties = { ["confirm"] = new ElicitRequestParams.BooleanSchema { Description = "Yes, add it" } } }
        }, ct);
        return answer.Action == "accept" ? "Confirmed." : "Cancelled.";
    }
}
```

**P6 — what "insufficient scope" means:** the MCP spec wants `403` + `WWW-Authenticate: Bearer error="insufficient_scope", scope="…"`. In the spike, just check what the SDK does when a tool throws, and whether you can return a 403 from an authorization policy on `MapMcp`. Write down the cleanest way; #8 implements it.

### Step 7 — Try it with MCP Inspector (P3)

```bash
npx @modelcontextprotocol/inspector
```

- Transport: Streamable HTTP · URL: `http://localhost:5100/mcp` · Client ID: `policydesk-mcp-client`.
- Click **Connect** → it finds the metadata → Keycloak login → **alice / dev-only-not-a-secret**.
- Call `whoami` → both names are alice = P3 + P5. Log in as **carol** → error = P6.
- Call `confirm_demo` → the Inspector shows a yes/no form = P7.

## 4. Tests (budget: 0)

Spike: checks are manual. Write the results in the issue.

## 5. Done when

- [ ] Result table filled in (P1–P7).
- [ ] `policydesk-realm.json` saved for #6 (export from Keycloak if you changed settings in the UI).
- [ ] Notes on exact SDK API names (auth, elicitation) added to the issue.

## 6. Carry-forward ideas

- Real `IApiTokenProvider` with caching → #9.
- `insufficient_scope` responses → #8.

## 7. Commit message

Spike code is not committed. For doc updates after the spike:

```
docs(adr): record spike S2 results

Audience handling, Keycloak token exchange and elicitation results
for ADR-0012, ADR-0013 and ADR-0025.
```
