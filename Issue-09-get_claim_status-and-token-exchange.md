# Issue #9 — `get_claim_status` with token exchange

> Phase 1 · ADRs: 0010, 0012, 0013, 0023, 0043, 0052.

## 1. What you build

```
src/PolicyDesk.McpServer/
  Auth/
    IApiTokenProvider.cs            interface (ADR-0013 rule 1)
    KeycloakTokenExchangeProvider.cs implementation (RFC 8693)
    TokenExchangeOptions.cs
    IncomingToken.cs                reads the caller's bearer token from HttpContext
  Clients/
    ClaimsApiClient.cs              typed HttpClient
    ApiTokenHandler.cs              DelegatingHandler: adds the exchanged token
    ClaimStatusDto.cs               MCP server's own copy (ADR-0010)
  Tools/
    ClaimTools.cs                   get_claim_status
tests/PolicyDesk.McpServer.Tests/
  GetClaimStatusToolTests.cs        4 tests (WireMock.Net fakes the API and the token endpoint)
```

```mermaid
sequenceDiagram
  participant T as ClaimTools.get_claim_status
  participant C as ClaimsApiClient
  participant H as ApiTokenHandler
  participant P as IApiTokenProvider (Keycloak)
  participant K as Keycloak
  participant A as API
  T->>T: ClaimId format check → isError + hint
  T->>C: GetClaimAsync(id)
  C->>H: HTTP GET /v1/claims/{id}
  H->>P: GetTokenAsync(audience: policydesk-api)
  P->>P: cache hit? (key = user sub + audience)
  P->>K: token exchange (subject_token = incoming user token)
  K-->>P: access_token (aud=policydesk-api), expires_in
  P-->>H: token
  H->>A: GET … Authorization: Bearer <exchanged>
  A-->>C: 200 ClaimDto / 404
  C-->>T: ClaimStatusDto / null
  T-->>T: structuredContent + short text
```

## 2. Classes and interfaces

| Type | Kind | Job |
|---|---|---|
| `IApiTokenProvider` | interface | `ValueTask<string> GetTokenAsync(string audience, CancellationToken ct)` — token **for the current user** for one downstream audience |
| `KeycloakTokenExchangeProvider` | sealed class | RFC 8693 call, `IMemoryCache` per `sub`+audience, expiry − 60 s |
| `TokenExchangeOptions` | options | `TokenEndpoint`, `ClientId`, `ClientSecret` (user-secrets locally, ADR-0015) |
| `IncomingToken` | sealed class | `string Get()` — the raw bearer token of the current request; `string Subject` |
| `ApiTokenHandler` | `DelegatingHandler` | Adds `Authorization: Bearer <exchanged>` to every API call |
| `ClaimsApiClient` | sealed class (typed client) | `Task<ClaimStatusDto?> GetClaimAsync(ClaimId id, CancellationToken)`; 404 → null |
| `ClaimStatusDto` | record | Only fields the tool needs: id, policyId, status, notesCount, amount, currency |
| `ClaimTools` | `[McpServerToolType]` | `get_claim_status` |

## 3. Steps

### Step 1 — Tests first (4)

Use **WireMock.Net** for two fakes: Keycloak's token endpoint and the API.

```csharp
[Fact] public async Task Uses_exchanged_token_not_the_incoming_one()
{
    // token endpoint returns "exchanged-123"; API stub only matches Authorization: Bearer exchanged-123
    var result = await CallTool("get_claim_status", new { claimId = "CLM-2026-000123" }, userToken: "user-abc");
    Assert.False(result.IsError);
    Assert.Empty(api.LogEntries.Where(e => e.RequestMessage.Headers!["Authorization"].Contains("Bearer user-abc")));
}

[Fact] public async Task Second_call_reuses_cached_token() { /* 2 calls → token endpoint hit once */ }

[Fact] public async Task Bad_id_returns_fix_hint_without_calling_api()
{
    var r = await CallTool("get_claim_status", new { claimId = "CLM-123" });
    Assert.True(r.IsError);
    Assert.Contains("CLM-2026-000123", r.Text);        // the example in the hint
    Assert.Empty(api.LogEntries);
}

[Fact] public async Task Not_found_returns_actionable_error() { /* API 404 → hint about listing claims */ }
```

### Step 2 — Token provider

```csharp
public interface IApiTokenProvider
{
    ValueTask<string> GetTokenAsync(string audience, CancellationToken ct);
}

public sealed class KeycloakTokenExchangeProvider(
    HttpClient http, IncomingToken incoming, IMemoryCache cache, IOptions<TokenExchangeOptions> options)
    : IApiTokenProvider
{
    public async ValueTask<string> GetTokenAsync(string audience, CancellationToken ct)
    {
        var key = $"tx:{incoming.Subject}:{audience}";
        if (cache.TryGetValue(key, out string? cached)) return cached!;

        var o = options.Value;
        using var res = await http.PostAsync(o.TokenEndpoint, new FormUrlEncodedContent(new Dictionary<string, string>
        {
            ["grant_type"] = "urn:ietf:params:oauth:grant-type:token-exchange",
            ["client_id"] = o.ClientId,
            ["client_secret"] = o.ClientSecret,
            ["subject_token"] = incoming.Get(),
            ["subject_token_type"] = "urn:ietf:params:oauth:token-type:access_token",
            ["requested_token_type"] = "urn:ietf:params:oauth:token-type:access_token",
            ["audience"] = audience
        }), ct);
        res.EnsureSuccessStatusCode();

        var body = await res.Content.ReadFromJsonAsync<TokenResponse>(ct);
        cache.Set(key, body!.AccessToken, TimeSpan.FromSeconds(Math.Max(10, body.ExpiresIn - 60)));
        return body.AccessToken;
    }

    private sealed record TokenResponse(
        [property: JsonPropertyName("access_token")] string AccessToken,
        [property: JsonPropertyName("expires_in")] int ExpiresIn);
}
```

**Rule (ADR-0013 rule 3):** never store refresh tokens; the cache holds access tokens only, in memory.

### Step 3 — API client + handler

```csharp
public sealed class ApiTokenHandler(IApiTokenProvider tokens) : DelegatingHandler
{
    public const string ApiAudience = "policydesk-api";
    protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage req, CancellationToken ct)
    {
        req.Headers.Authorization = new("Bearer", await tokens.GetTokenAsync(ApiAudience, ct));
        return await base.SendAsync(req, ct);
    }
}

public sealed record ClaimStatusDto(string Id, string PolicyId, string Status, int NotesCount, decimal Amount, string Currency);

public sealed class ClaimsApiClient(HttpClient http)
{
    public async Task<ClaimStatusDto?> GetClaimAsync(ClaimId id, CancellationToken ct)
    {
        using var res = await http.GetAsync($"/v1/claims/{id}", ct);
        if (res.StatusCode == HttpStatusCode.NotFound) return null;
        res.EnsureSuccessStatusCode();
        return await res.Content.ReadFromJsonAsync<ClaimStatusDto>(ct);   // tolerant reader: extra fields ignored
    }
}
```

Registration:

```csharp
builder.Services.AddMemoryCache();
builder.Services.AddScoped<IncomingToken>();
builder.Services.Configure<TokenExchangeOptions>(builder.Configuration.GetSection("TokenExchange"));
builder.Services.AddHttpClient<IApiTokenProvider, KeycloakTokenExchangeProvider>();
builder.Services.AddTransient<ApiTokenHandler>();
builder.Services.AddHttpClient<ClaimsApiClient>(c => c.BaseAddress = new("https+http://api"))   // via gateway after #10
       .AddHttpMessageHandler<ApiTokenHandler>();
       // resilience comes from ServiceDefaults (ADR-0043: 10 s total, 3 retries for GET)
```

`ClaimId`: the MCP server **does not reference** `PolicyDesk.Claims` (ADR-0010 rule 4). Copy a tiny `ClaimIdFormat` regex helper into the MCP server.

### Step 4 — The tool

```csharp
[McpServerToolType]
public sealed class ClaimTools(ClaimsApiClient api)
{
    [McpServerTool(Name = "get_claim_status", ReadOnly = true, Idempotent = true, Destructive = false)]
    [Description("Get the current status of one insurance claim. Use when the user asks about a specific claim id. " +
                 "Returns status, amount and the number of notes.")]
    [RequiresRole("Claims.Read")]
    public async Task<CallToolResult> GetClaimStatus(
        [Description("Claim id, format CLM-YYYY-NNNNNN, for example CLM-2026-000123.")] string claimId,
        CancellationToken ct)
    {
        if (!ClaimIdFormat.IsValid(claimId))
            return Error($"Claim id must look like CLM-2026-000123. You sent '{claimId}'.");

        var claim = await api.GetClaimAsync(new(claimId), ct);
        if (claim is null)
            return Error($"Claim {claimId} was not found. Check the id or list the claims for the policy first.");

        return new CallToolResult
        {
            StructuredContent = JsonSerializer.SerializeToNode(claim),
            Content = [new TextContentBlock { Text = $"{claim.Id} is {claim.Status}, {claim.Amount:0.00} {claim.Currency}, {claim.NotesCount} notes." }]
        };
    }

    private static CallToolResult Error(string text) =>
        new() { IsError = true, Content = [new TextContentBlock { Text = text }] };
}
```

> Exact type names (`CallToolResult`, `TextContentBlock`, `StructuredContent`) follow the SDK 2.x protocol types — check IntelliSense; the shape matches the MCP spec.

### Step 5 — Config (user-secrets, ADR-0015)

```bash
dotnet user-secrets --project src/PolicyDesk.McpServer set "TokenExchange:ClientSecret" "dev-only-not-a-secret"
```

AppHost passes `TokenExchange__TokenEndpoint` and `TokenExchange__ClientId` as environment values.

## 4. Done when

- [ ] 4 tests green.
- [ ] MCP Inspector (alice) → "What is the status of CLM-2026-000123?" path works; the API log shows `sub` = alice.
- [ ] One trace: MCP server → Keycloak token call → API → SQL.

## 5. Carry-forward ideas

- Test: API 500 → circuit breaker message with correlation id.
- Test: token endpoint down → clear error.
- `ClaimStatusDto` contract test against the API's committed OpenAPI (Phase 2).

## 6. Commit message

```
feat(mcp): add get_claim_status with Keycloak token exchange

IApiTokenProvider with RFC 8693 token exchange and per-user cache,
DelegatingHandler that adds the exchanged token (no passthrough),
typed Claims API client with its own DTO, task-shaped tool with input
validation and actionable errors.

Closes #9
```
