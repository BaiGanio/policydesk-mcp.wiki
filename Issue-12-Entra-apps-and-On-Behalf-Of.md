# Issue #12 — Entra app registrations and On-Behalf-Of

> Phase 1 · ADRs: 0011, 0012, 0013, 0014, 0015, 0039, 0041.

## 1. What you build

```
infra/
  bicepconfig.json                 enables the Microsoft Graph extension
  modules/entra.bicep              apps, roles, scopes, groups, federated credential
src/PolicyDesk.McpServer/Auth/
  EntraOnBehalfOfProvider.cs       IApiTokenProvider (Azure)
  TokenProviderSelection.cs        picks Keycloak or Entra from config
src/PolicyDesk.ServiceDefaults/Auth/
  RoleClaimsTransformation.cs      IClaimsTransformation: "roles" in one shape
tests/
  PolicyDesk.ServiceDefaults.Tests/RoleClaimsTransformationTests.cs
  PolicyDesk.McpServer.Tests/TokenProviderSelectionTests.cs
```

```mermaid
sequenceDiagram
  participant M as MCP server (Container App, id-mcp)
  participant MI as Managed identity endpoint
  participant E as Entra ID
  participant A as API
  M->>MI: token for api://AzureADTokenExchange
  MI-->>M: MI assertion (JWT)
  M->>E: OBO: client_id=mcp-app, client_assertion=MI JWT,<br/>assertion=user token, scope=api://policydesk-api/.default
  E->>E: trust check: federated credential on mcp-app<br/>(issuer = tenant, subject = id-mcp principal)
  E-->>M: token for API, sub = user
  M->>A: GET /v1/claims/{id} (via APIM after #13)
```

## 2. Entra objects (`entra.bicep`)

| Object | Key settings |
|---|---|
| App `policydesk-api` | `identifierUris: ['api://policydesk-api']`; app roles `Claims.Read`, `Claims.Write`, `Policies.Read`, `Documents.Read` (allowedMemberTypes User); scope `access_as_user`; `groupMembershipClaims: 'ApplicationGroup'` (ADR-0039) |
| App `policydesk-mcp-server` | `identifierUris: ['api://policydesk-mcp-server']`; **same app roles** (the MCP server checks them, ADR-0014); scope `access_as_user`; `requiredResourceAccess` → API scope; **federatedIdentityCredential** for `id-mcp` |
| App `policydesk-mcp-client` | public client; `isFallbackPublicClient: true`; redirect URIs for MCP Inspector / chat apps; `requiredResourceAccess` → MCP server scope |
| Groups | `desk-de`, `desk-bg`, `travel-specialists` (assigned to the API app) |

Snippet:

```bicep
// infra/bicepconfig.json → { "extensions": { "microsoftGraphV1": "br:mcr.microsoft.com/bicep/extensions/microsoftgraph/v1.0:<latest>" } }
extension microsoftGraphV1

param mcpIdentityPrincipalId string

resource mcpApp 'Microsoft.Graph/applications@v1.0' = {
  uniqueName: 'policydesk-mcp-server'
  displayName: 'PolicyDesk MCP server'
  signInAudience: 'AzureADMyOrg'
  identifierUris: [ 'api://policydesk-mcp-server' ]
  appRoles: [ for r in roles: {
    id: guid('policydesk-mcp-server', r)
    value: r
    displayName: r
    description: r
    allowedMemberTypes: [ 'User' ]
    isEnabled: true
  } ]

  resource fic 'federatedIdentityCredentials@v1.0' = {
    name: '${mcpApp.uniqueName}/id-mcp'
    issuer: '${environment().authentication.loginEndpoint}${tenant().tenantId}/v2.0'
    subject: mcpIdentityPrincipalId
    audiences: [ 'api://AzureADTokenExchange' ]
  }
}
```

> Property names follow the Graph Bicep reference for `Microsoft.Graph/applications`. Check them with the Bicep extension's IntelliSense; write differences in the issue.

**Demo users** (alice, bob, carol) are created once with `az ad user create` (+ app role assignments and group membership) by a script `infra/scripts/entra-demo-users.sh`. Passwords are generated and printed once, never committed.

## 3. Code

### `EntraOnBehalfOfProvider`

```csharp
public sealed class EntraOnBehalfOfProvider(IncomingToken incoming, IMemoryCache cache, IOptions<EntraOboOptions> options)
    : IApiTokenProvider
{
    private readonly ManagedIdentityCredential _mi =
        new(ManagedIdentityId.FromUserAssignedClientId(options.Value.ManagedIdentityClientId));

    public async ValueTask<string> GetTokenAsync(string audience, CancellationToken ct)
    {
        var key = $"obo:{incoming.Subject}:{audience}";
        if (cache.TryGetValue(key, out string? cached)) return cached!;

        var o = options.Value;
        var obo = new OnBehalfOfCredential(
            o.TenantId, o.ClientId,
            async c => (await _mi.GetTokenAsync(new(["api://AzureADTokenExchange/.default"]), c)).Token,   // client assertion
            incoming.Get(),
            new OnBehalfOfCredentialOptions());

        var token = await obo.GetTokenAsync(new([$"{audience}/.default"]), ct);   // audience = api://policydesk-api
        cache.Set(key, token.Token, token.ExpiresOn.AddMinutes(-1));
        return token.Token;
    }
}
```

> If `OnBehalfOfCredential` has no client-assertion overload in your `Azure.Identity` version, use MSAL: `ConfidentialClientApplicationBuilder.Create(clientId).WithClientAssertion(...)` + `AcquireTokenOnBehalfOf`. Both are fine; note which one in the issue.

### `RoleClaimsTransformation` (ADR-0011 rule 3)

Keycloak (our realm mapper) and Entra both send `roles` as an array, so mostly nothing to do. The class makes it **explicit and tested**, and maps groups:

```csharp
public sealed class RoleClaimsTransformation : IClaimsTransformation
{
    public const string GroupClaim = "policydesk_group";

    public Task<ClaimsPrincipal> TransformAsync(ClaimsPrincipal p)
    {
        if (p.Identity is not ClaimsIdentity id || id.HasClaim(c => c.Type == GroupClaim)) return Task.FromResult(p);

        // Entra: "groups" (object ids → names via config map); Keycloak: "groups" with "/desk-bg" paths
        foreach (var g in id.FindAll("groups").ToList())
            id.AddClaim(new Claim(GroupClaim, g.Value.TrimStart('/')));
        return Task.FromResult(p);
    }
}
```

### Provider selection

```csharp
builder.Services.AddScoped<IApiTokenProvider>(sp =>
    builder.Configuration["Identity:Provider"] == "Entra"
        ? ActivatorUtilities.CreateInstance<EntraOnBehalfOfProvider>(sp)
        : ActivatorUtilities.CreateInstance<KeycloakTokenExchangeProvider>(sp));
```

## 4. Tests (budget: 3)

1. Keycloak-style token (`groups: ["/desk-bg"]`) → `policydesk_group = desk-bg`.
2. Entra-style token → same result.
3. `Identity:Provider = Entra` → `EntraOnBehalfOfProvider` is resolved; otherwise Keycloak.

## 5. Done when

- [ ] Acceptance criteria ticked.
- [ ] `az ad app credential list --id <each app>` shows **no** password credentials.

## 6. Carry-forward ideas

- Test: realm file names == Entra role names (ADR-0041 rule 7).
- Group object-id → name mapping from Bicep outputs.

## 7. Commit message

```
feat(identity): add Entra apps and On-Behalf-Of with managed identity

Graph Bicep extension creates API, MCP server and public client apps
with the same roles as Keycloak, app-assigned groups, and a federated
credential trusting id-mcp. EntraOnBehalfOfProvider uses the managed
identity as client assertion (no secrets). Role/group claims mapped
in one place.

Closes #12
```
