# Issue #10 — YARP gateway

> Phase 1 · ADRs: 0012, 0014, 0017, 0020, 0042, 0043 (gateway never retries), 0052.

## 1. What you build

```
src/PolicyDesk.Gateway/
  Program.cs
  appsettings.json            YARP routes + clusters
  permissions.json            route → role (first version of the permission matrix, ADR-0014)
  Auth/
    MultiAudienceJwt.cs       two JwtBearer schemes: mcp audience, api audience
    PermissionMatrix.cs       loads permissions.json, builds authorization policies
  RateLimiting/
    PerUserRateLimiter.cs     partition by token "sub"
tests/PolicyDesk.Gateway.Tests/
  GatewayTests.cs             4 tests with stub destinations
```

```mermaid
flowchart LR
  c["Client"] --> g
  subgraph g["PolicyDesk.Gateway (YARP)"]
    direction TB
    a["Authenticate<br/>scheme by route"] --> z["Authorize<br/>policy = role from permissions.json"]
    z --> r["Rate limit<br/>30/min per sub"]
    r --> t["Transforms<br/>traceparent kept · Server removed"]
  end
  g -->|"/mcp (stream, no buffer)"| m["MCP server"]
  g -->|"/api/v1/claims/{id} → /v1/claims/{id}"| api["API"]
```

**Locally both hops go through this gateway**: agent → gateway → MCP server → gateway → API. In Azure the second hop goes through APIM (#13).

## 2. Classes and files

| Type / file | Kind | Job |
|---|---|---|
| `appsettings.json` → `ReverseProxy` | YARP config | Routes, clusters, `AuthorizationPolicy`, `RateLimiterPolicy` per route |
| `permissions.json` | data | `{ "route": "claims-get", "role": "Claims.Read" }` rows |
| `PermissionMatrix` | sealed class | Reads the file; `AddPolicies(AuthorizationOptions)` creates one policy per role |
| `MultiAudienceJwt` | static class | Schemes `mcp` (aud = policydesk-mcp-server) and `api` (aud = policydesk-api) |
| `PerUserRateLimiter` | static class | `AddPolicyDeskRateLimiter()`: fixed window 30/min partitioned by `sub` |

## 3. Steps

### Step 1 — Tests first (4)

Start the gateway with `WebApplicationFactory` and point clusters at **stub destinations** (a tiny in-process `WebApplication` or WireMock.Net) that record calls. Mint test tokens with a test signing key (like #8).

```csharp
[Fact] public async Task No_token_401() { … Assert.Equal(401, …); Assert.Empty(apiStub.Calls); }
[Fact] public async Task Carol_without_role_403_and_api_not_called() { … }
[Fact] public async Task Thirty_first_call_429() { for 31 calls as alice → last is 429 }
[Fact] public async Task Correlation_header_present_and_server_header_removed() { … }
```

### Step 2 — YARP config

```json
{
  "ReverseProxy": {
    "Routes": {
      "mcp": {
        "ClusterId": "mcp",
        "AuthorizationPolicy": "mcp-user",
        "RateLimiterPolicy": "per-user",
        "Match": { "Path": "/mcp/{**rest}" }
      },
      "claims-get": {
        "ClusterId": "api",
        "AuthorizationPolicy": "Claims.Read",
        "RateLimiterPolicy": "per-user",
        "Match": { "Path": "/api/v1/claims/{id}", "Methods": [ "GET" ] },
        "Transforms": [ { "PathRemovePrefix": "/api" } ]
      }
    },
    "Clusters": {
      "mcp": { "Destinations": { "d1": { "Address": "https+http://mcp" } } },
      "api": { "Destinations": { "d1": { "Address": "https+http://api" } } }
    }
  }
}
```

- `https+http://mcp` = Aspire service discovery name (needs `AddServiceDiscoveryDestinationResolver()`).
- **No retries in the gateway** (ADR-0043): YARP does not retry by default — keep it that way. Set an activity timeout instead (`"HttpRequest": { "ActivityTimeout": "00:00:30" }` on clusters; MCP may need longer for streams).
- SSE: YARP streams responses without buffering by default. Do **not** add response-body transforms on `/mcp`.

### Step 3 — `permissions.json` and policies

```json
[
  { "route": "mcp",        "scheme": "mcp", "role": null },
  { "route": "claims-get", "scheme": "api", "role": "Claims.Read" }
]
```

```csharp
public sealed record Permission(string Route, string Scheme, string? Role);

public sealed class PermissionMatrix(IReadOnlyList<Permission> rows)
{
    public static PermissionMatrix Load(string path) =>
        new(JsonSerializer.Deserialize<List<Permission>>(File.ReadAllText(path), JsonSerializerOptions.Web)!);

    public void AddPolicies(AuthorizationBuilder auth)
    {
        auth.AddPolicy("mcp-user", p => p.AddAuthenticationSchemes("mcp").RequireAuthenticatedUser());
        foreach (var row in rows.Where(r => r.Role is not null).DistinctBy(r => r.Role))
            auth.AddPolicy(row.Role!, p => p.AddAuthenticationSchemes(row.Scheme).RequireRole(row.Role!));
    }
}
```

> The gateway cannot see which MCP **tool** is called (it is inside the JSON-RPC body). So on `/mcp` it only requires a valid user; the tool's role is checked by the MCP server (#8). On `/api/**` it checks the role per route. That is ADR-0014's "three places".

### Step 4 — Program

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.AddServiceDefaults();

var auth = builder.Configuration.GetSection("Auth");   // Authority, McpAudience, ApiAudience
builder.Services.AddAuthentication()
    .AddJwtBearer("mcp", o => { o.Authority = auth["Authority"]; o.Audience = auth["McpAudience"]; o.MapInboundClaims = false; o.TokenValidationParameters.RoleClaimType = "roles"; o.RequireHttpsMetadata = !builder.Environment.IsDevelopment(); })
    .AddJwtBearer("api", o => { o.Authority = auth["Authority"]; o.Audience = auth["ApiAudience"]; o.MapInboundClaims = false; o.TokenValidationParameters.RoleClaimType = "roles"; o.RequireHttpsMetadata = !builder.Environment.IsDevelopment(); });

var matrix = PermissionMatrix.Load(Path.Combine(builder.Environment.ContentRootPath, "permissions.json"));
matrix.AddPolicies(builder.Services.AddAuthorizationBuilder());

builder.Services.AddRateLimiter(o =>
{
    o.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    o.AddPolicy("per-user", ctx => RateLimitPartition.GetFixedWindowLimiter(
        ctx.User.FindFirst("sub")?.Value ?? ctx.Connection.RemoteIpAddress?.ToString() ?? "anon",
        _ => new FixedWindowRateLimiterOptions { PermitLimit = 30, Window = TimeSpan.FromMinutes(1) }));
});

builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"))
    .AddServiceDiscoveryDestinationResolver()
    .AddTransforms(t => t.AddResponseTransform(ctx =>
    {
        ctx.HttpContext.Response.Headers.Remove("Server");
        ctx.HttpContext.Response.Headers.Remove("X-Powered-By");
        return ValueTask.CompletedTask;
    }));

var app = builder.Build();
app.MapDefaultEndpoints();          // X-Correlation-Id (#6)
app.UseAuthentication();
app.UseAuthorization();
app.UseRateLimiter();
app.MapReverseProxy();
app.Run();
public partial class Program;
```

`traceparent` is forwarded automatically (YARP + HttpClient instrumentation), so the trace continues (ADR-0042).

### Step 5 — Re-wire the AppHost

```csharp
var gateway = builder.AddProject<Projects.PolicyDesk_Gateway>("gateway")
    .WithReference(mcp).WithReference(api).WithReference(keycloak)
    .WithExternalHttpEndpoints();
```

- MCP server: `McpAuth__PublicUrl` = **gateway** URL + `/mcp` (the URL clients see).
- MCP server's `ClaimsApiClient` base address → the gateway with `/api` prefix (both hops through the gateway locally).

## 4. Done when

- [ ] 4 tests green.
- [ ] MCP Inspector points at the **gateway**; alice works; carol gets 403; a quick loop shows 429.
- [ ] One trace shows gateway → MCP → gateway → API → SQL.

## 5. Carry-forward ideas

- Permission matrix test across gateway, MCP tools, API endpoints (Phase 2, ADR-0014 rule 2).
- Strip `X-Correlation-Id` from incoming requests (callers must not set our trace id).
- Rate-limit headers (`Retry-After`) on 429.

## 6. Commit message

```
feat(gateway): add YARP gateway with auth, roles and rate limits

Routes /mcp and /api/** via Aspire service discovery. Two JWT schemes
(MCP and API audiences), role per route from permissions.json, 30/min
per-user rate limit, Server header removed, streaming kept, no retries.

Closes #10
```
