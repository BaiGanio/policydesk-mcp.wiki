# Issue #8 — MCP server skeleton

> Phase 1 · ADRs: 0003, 0012, 0014, 0021, 0022, 0023, 0052. Use the API names you confirmed in spike S2.

## 1. What you build

```
src/PolicyDesk.McpServer/
  Program.cs
  Auth/
    McpAuthExtensions.cs          AddPolicyDeskMcpAuth(): JWT + resource metadata
    ToolPermission.cs             attribute [RequiresRole("Claims.Read")]
    ToolAuthorizationFilter.cs    checks the attribute → 403 insufficient_scope
  Tools/
    WhoAmITool.cs                 first tool (diagnostic)
tests/PolicyDesk.McpServer.Tests/
  McpAuthTests.cs                 4 tests
```

```mermaid
flowchart TD
  R["POST /mcp"] --> A{"JWT valid?<br/>iss · sig · exp · aud=policydesk-mcp-server"}
  A -->|no| U["401 + WWW-Authenticate:<br/>Bearer resource_metadata=…"]
  A -->|yes| T{"tool's required role<br/>in token 'roles'?"}
  T -->|no| F["403 + WWW-Authenticate:<br/>Bearer error=insufficient_scope, scope=…"]
  T -->|yes| X["run tool"]
```

## 2. Classes and interfaces

| Type | Kind | Job |
|---|---|---|
| `McpAuthExtensions` | static class | `AddPolicyDeskMcpAuth(this IHostApplicationBuilder)`: JwtBearer (authority, audience from config) + MCP challenge scheme + `ResourceMetadata` |
| `McpAuthOptions` | sealed class (options) | `Authority`, `Audience`, `PublicUrl` (the URL clients see — later the gateway URL) |
| `RequiresRoleAttribute` | attribute on tool methods | Declares the role a tool needs (mirrors the permission matrix, ADR-0014) |
| `ToolAuthorizationFilter` | SDK call-tool filter | Reads the attribute, checks `roles`, returns 403 `insufficient_scope` |
| `WhoAmITool` | `[McpServerToolType]` class | Returns user name and roles (read-only, idempotent) |

## 3. Steps

### Step 1 — Tests first (4 tests)

```csharp
public sealed class McpAuthTests(McpFactory mcp) : IClassFixture<McpFactory>
{
    [Fact] public async Task No_token_gets_401_with_resource_metadata()
    {
        var res = await mcp.CreateClient().PostAsync("/mcp", JsonRpc("tools/list"));
        Assert.Equal(HttpStatusCode.Unauthorized, res.StatusCode);
        Assert.Contains("resource_metadata=", res.Headers.WwwAuthenticate.ToString());
    }

    [Fact] public async Task Metadata_lists_the_issuer() { /* GET /.well-known/oauth-protected-resource → authorization_servers[0] */ }

    [Fact] public async Task Wrong_audience_gets_401() { /* token signed by test key, aud = policydesk-api */ }

    [Fact] public async Task Missing_role_gets_403_insufficient_scope()
    {
        var client = mcp.CreateClientWithToken(roles: []);
        var res = await client.PostAsync("/mcp", JsonRpc("tools/call", new { name = "whoami" }));
        Assert.Equal(HttpStatusCode.Forbidden, res.StatusCode);
        Assert.Contains("insufficient_scope", res.Headers.WwwAuthenticate.ToString());
    }
}
```

`McpFactory`: `WebApplicationFactory<Program>` that replaces the JwtBearer **signing key and issuer** with a test RSA key, so tests can mint tokens (`CreateClientWithToken(aud, roles)`) without Keycloak.

> If the SDK returns tool errors inside a `200` JSON-RPC response instead of HTTP 403: keep the HTTP 403 for "no permission" by checking it **before** the SDK runs the tool (see Step 4, option B). The spec asks for the HTTP challenge so the client can step up.

### Step 2 — Options + auth

```csharp
public sealed class McpAuthOptions
{
    public const string Section = "McpAuth";
    public required string Authority { get; init; }   // http://localhost:8080/realms/policydesk
    public required string Audience { get; init; }    // policydesk-mcp-server
    public required Uri PublicUrl { get; init; }      // http://localhost:5100/mcp (gateway URL after #10)
}

public static class McpAuthExtensions
{
    public static IHostApplicationBuilder AddPolicyDeskMcpAuth(this IHostApplicationBuilder b)
    {
        var o = b.Configuration.GetRequiredSection(McpAuthOptions.Section).Get<McpAuthOptions>()!;

        b.Services.AddAuthentication(a =>
        {
            a.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
            a.DefaultChallengeScheme = McpAuthenticationDefaults.AuthenticationScheme;
        })
        .AddJwtBearer(j =>
        {
            j.Authority = o.Authority;
            j.Audience = o.Audience;                         // ADR-0012 rule 2
            j.MapInboundClaims = false;
            j.RequireHttpsMetadata = !b.Environment.IsDevelopment();
            j.TokenValidationParameters.RoleClaimType = "roles";
        })
        .AddMcp(m => m.ResourceMetadata = new()
        {
            Resource = o.PublicUrl,
            AuthorizationServers = { new Uri(o.Authority) },
            ScopesSupported = ["openid", "profile"]
        });

        b.Services.AddAuthorization();
        return b;
    }
}
```

### Step 3 — Server + first tool

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.AddServiceDefaults();
builder.AddPolicyDeskMcpAuth();
builder.Services.AddHttpContextAccessor();
builder.Services.AddMcpServer()
       .WithHttpTransport()                 // stateless (ADR-0022): no session ids
       .WithToolsFromAssembly()
       .AddCallToolFilter(ToolAuthorizationFilter.Create);   // name per SDK 2.x — check

var app = builder.Build();
app.MapDefaultEndpoints();
app.UseAuthentication();
app.UseAuthorization();
app.MapMcp("/mcp").RequireAuthorization();
app.Run();
public partial class Program;
```

```csharp
[McpServerToolType]
public sealed class WhoAmITool(IHttpContextAccessor ctx)
{
    [McpServerTool(Name = "whoami", ReadOnly = true, Idempotent = true, Destructive = false)]
    [Description("Show the signed-in user and their roles. Use to check the connection and permissions.")]
    [RequiresRole("Claims.Read")]
    public WhoAmIResult WhoAmI()
    {
        var u = ctx.HttpContext!.User;
        return new(u.FindFirst("preferred_username")?.Value ?? "?", u.FindAll("roles").Select(r => r.Value).ToArray());
    }
}
public sealed record WhoAmIResult(string User, string[] Roles);
```

### Step 4 — The 403 `insufficient_scope`

```csharp
[AttributeUsage(AttributeTargets.Method)]
public sealed class RequiresRoleAttribute(string role) : Attribute { public string Role { get; } = role; }
```

Two ways — pick the one that works with SDK 2.x (spike S2 notes):

- **A. SDK call-tool filter**: find the tool's method, read `RequiresRole`, and if the user lacks it, set HTTP 403 + header on `HttpContext.Response` and stop.
- **B. ASP.NET middleware before `MapMcp`**: read the JSON-RPC body (`method == "tools/call"`, `params.name`), look up the required role in a dictionary built at startup from the attributes, and short-circuit:

```csharp
context.Response.StatusCode = StatusCodes.Status403Forbidden;
context.Response.Headers.WWWAuthenticate =
    $"Bearer error=\"insufficient_scope\", scope=\"{role}\", resource_metadata=\"{metadataUrl}\"";
```

Option B also works for `resources/read` and `prompts/get` later (ADR-0024). Remember: enable request buffering (`context.Request.EnableBuffering()`) and rewind the body after reading.

### Step 5 — AppHost + config

```csharp
builder.AddProject<Projects.PolicyDesk_McpServer>("mcp")
       .WithReference(keycloak)
       .WithEnvironment("McpAuth__Authority", "http://localhost:8080/realms/policydesk")
       .WithEnvironment("McpAuth__Audience", "policydesk-mcp-server")
       .WithEnvironment("McpAuth__PublicUrl", "http://localhost:5100/mcp");
```

Try it with MCP Inspector (like spike S2): alice → `whoami` works; carol → 403.

## 4. Done when

- [ ] 4 tests green; MCP Inspector login works through Keycloak.
- [ ] DoD: Security ✔ (no token passthrough yet — nothing is forwarded), Observability ✔ (trace per call).

## 5. Carry-forward ideas

- Tests: expired token → 401; `tools/list` snapshot (Phase 2).
- Hide tools the user cannot call from `tools/list` (nice-to-have; spec allows either).

## 6. Commit message

```
feat(mcp): add MCP server with resource metadata and role checks

Stateless Streamable HTTP server at /mcp. JWT validation with the MCP
server as audience, 401 challenge with resource_metadata, 403
insufficient_scope from a per-tool role attribute, whoami tool.

Closes #8
```
