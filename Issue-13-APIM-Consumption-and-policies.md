# Issue #13 — APIM Consumption and policies

> Phase 1 · ADRs: 0014, 0016, 0018, 0020, 0042.

## 1. What you build

```
infra/
  modules/apim.bicep
  apim/policies/
    global.xml                 correlation header, header cleanup
    policydesk-api.xml         validate-jwt (Entra), basic rate limit
    operations/
      get-claim.xml            role Claims.Read
```

```mermaid
sequenceDiagram
  participant M as MCP server (Azure)
  participant P as APIM Consumption
  participant A as API (Container App)
  M->>P: GET /api/v1/claims/{id} (OBO token)
  P->>P: global.xml: keep traceparent
  P->>P: policydesk-api.xml: validate-jwt (iss, aud, sig)
  P->>P: get-claim.xml: roles contains Claims.Read? else 403
  P->>A: forward
  A-->>P: 200
  P-->>M: 200 + X-Correlation-Id, no Server header
```

## 2. Bicep (`apim.bicep`)

```bicep
param location string
param apiBackendUrl string                    // https://api.<env>.azurecontainerapps.io
param tenantId string = tenant().tenantId
param apiAudience string = 'api://policydesk-api'

resource apim 'Microsoft.ApiManagement/service@2023-09-01-preview' = {
  name: 'apim-policydesk-${uniqueString(resourceGroup().id)}'
  location: location
  sku: { name: 'Consumption', capacity: 0 }
  properties: { publisherEmail: 'owner@example.test', publisherName: 'PolicyDesk demo' }
}

resource nvTenant 'Microsoft.ApiManagement/service/namedValues@2023-09-01-preview' = {
  parent: apim
  name: 'tenant-id'
  properties: { displayName: 'tenant-id', value: tenantId }
}
resource nvAudience 'Microsoft.ApiManagement/service/namedValues@2023-09-01-preview' = {
  parent: apim
  name: 'api-audience'
  properties: { displayName: 'api-audience', value: apiAudience }
}

resource globalPolicy 'Microsoft.ApiManagement/service/policies@2023-09-01-preview' = {
  parent: apim
  name: 'policy'
  properties: { format: 'rawxml', value: loadTextContent('../apim/policies/global.xml') }
}

resource api 'Microsoft.ApiManagement/service/apis@2023-09-01-preview' = {
  parent: apim
  name: 'policydesk-api'
  properties: {
    displayName: 'PolicyDesk API'
    path: 'api'
    protocols: [ 'https' ]
    serviceUrl: apiBackendUrl
    subscriptionRequired: false                // identity, not keys (ADR-0020)
  }
}

resource getClaim 'Microsoft.ApiManagement/service/apis/operations@2023-09-01-preview' = {
  parent: api
  name: 'get-claim'
  properties: {
    displayName: 'GetClaim'
    method: 'GET'
    urlTemplate: '/v1/claims/{id}'
    templateParameters: [ { name: 'id', type: 'string', required: true } ]
  }
}

resource apiPolicy 'Microsoft.ApiManagement/service/apis/policies@2023-09-01-preview' = {
  parent: api
  name: 'policy'
  properties: { format: 'rawxml', value: loadTextContent('../apim/policies/policydesk-api.xml') }
}

resource getClaimPolicy 'Microsoft.ApiManagement/service/apis/operations/policies@2023-09-01-preview' = {
  parent: getClaim
  name: 'policy'
  properties: { format: 'rawxml', value: loadTextContent('../apim/policies/operations/get-claim.xml') }
}
```

`loadTextContent` reads the XML at build time → the files in Git **are** the policy (ADR-0018 rule 1). Phase 2 replaces hand-written operations with an OpenAPI import.

## 3. Policies

`global.xml`:

```xml
<policies>
  <inbound><base /></inbound>
  <backend><base /></backend>
  <outbound>
    <base />
    <set-header name="X-Correlation-Id" exists-action="override">
      <value>@(context.Request.Headers.GetValueOrDefault("traceparent","").Split('-').ElementAtOrDefault(1) ?? context.RequestId.ToString())</value>
    </set-header>
    <set-header name="Server" exists-action="delete" />
    <set-header name="X-Powered-By" exists-action="delete" />
  </outbound>
  <on-error><base /></on-error>
</policies>
```

`policydesk-api.xml`:

```xml
<policies>
  <inbound>
    <base />
    <validate-jwt header-name="Authorization" failed-validation-httpcode="401" require-scheme="Bearer"
                  failed-validation-error-message="Missing or invalid token.">
      <openid-config url="https://login.microsoftonline.com/{{tenant-id}}/v2.0/.well-known/openid-configuration" />
      <audiences><audience>{{api-audience}}</audience></audiences>
      <issuers><issuer>https://login.microsoftonline.com/{{tenant-id}}/v2.0</issuer></issuers>
    </validate-jwt>
    <!-- Check: on Consumption without subscriptions, does rate-limit apply? Note the result in the issue. -->
    <rate-limit calls="60" renewal-period="60" />
  </inbound>
  <backend><base /></backend>
  <outbound><base /></outbound>
  <on-error><base /></on-error>
</policies>
```

`operations/get-claim.xml`:

```xml
<policies>
  <inbound>
    <base />
    <validate-jwt header-name="Authorization" failed-validation-httpcode="403" require-scheme="Bearer"
                  failed-validation-error-message="Role Claims.Read is required.">
      <openid-config url="https://login.microsoftonline.com/{{tenant-id}}/v2.0/.well-known/openid-configuration" />
      <audiences><audience>{{api-audience}}</audience></audiences>
      <required-claims>
        <claim name="roles" match="any"><value>Claims.Read</value></claim>
      </required-claims>
    </validate-jwt>
  </inbound>
  <backend><base /></backend>
  <outbound><base /></outbound>
  <on-error><base /></on-error>
</policies>
```

**Why two `validate-jwt`:** the API-level one returns **401** for bad tokens; the operation-level one returns **403** for a valid token without the role. (Token issuer `v2.0` needs `accessTokenAcceptedVersion: 2` on the API app — set it in `entra.bicep`.)

## 4. Wire it

- MCP server in Azure: `ClaimsApiClient` base address = `https://<apim>.azure-api.net/api` (env var from Bicep output).
- Local stays: MCP server → YARP → API (#10).

## 5. Tests (budget: 0 automated)

Manual checks with a `.http` file (kept for #15):

```http
### 401 — no token
GET https://{{apim}}/api/v1/claims/CLM-2026-000123

### 403 — carol's token (no Claims.Read)
GET https://{{apim}}/api/v1/claims/CLM-2026-000123
Authorization: Bearer {{carolApiToken}}
```

(The automated matrix test over XML files comes in Phase 2.)

## 6. Done when

- [ ] Acceptance criteria ticked; results of the two "note" items written in the issue.

## 7. Carry-forward ideas

- Import operations from `openapi-v1.json` (Phase 2).
- APIM logger to App Insights if Consumption supports it.
- Fallback rate limit in the API itself (ADR-0020 rule 2).

## 8. Commit message

```
build(apim): add APIM Consumption with policies from XML files

APIM Consumption fronts the MCP server to API hop. validate-jwt
against Entra (401), role check per operation (403), correlation
header, header cleanup. Policies loaded from infra/apim/policies.

Closes #13
```
