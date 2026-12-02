# Issue #11 — Bicep + azd base

> Phase 1 · ADRs: 0006, 0015, 0016, 0019, 0020, 0041, 0042. Use spike S1 notes (P8, P9) for exact commands.

## 1. What you build

```
azure.yaml
infra/
  main.bicep                    subscription scope: resource group + modules
  main.parameters.json          azd parameters (env name, location, owner object id)
  modules/
    monitoring.bicep            Log Analytics + App Insights, caps
    identity.bicep              4 user-assigned identities
    sql.bicep                   server (Entra-only) + database (free offer)
    containerapps.bicep         environment + gateway, mcp, api apps
    budget.bicep                €1 budget on the resource group
.github/workflows/pr.yml        + job "bicep" (paths: infra/**)
```

```mermaid
flowchart TB
  subgraph RG["rg-policydesk (deleted after each session)"]
    LAW["Log Analytics<br/>cap 0.15 GB/day"] --- AI["App Insights<br/>cap 0.15 GB/day"]
    subgraph ENV["Container Apps env (Consumption)"]
      gw["gateway<br/>external ingress"]
      mcp["mcp<br/>internal ingress"]
      api["api<br/>external ingress (APIM in #13)"]
    end
    SQL[("Azure SQL server<br/>Entra-only")] --> DB[("policydesk-api<br/>free offer")]
    ID["id-gateway · id-mcp · id-api · id-worker"]
    BUD["Budget €1"]
  end
  api -->|"managed identity"| DB
  ENV --> LAW
```

## 2. Modules and what each declares

| Module | Resources | Key settings |
|---|---|---|
| `monitoring` | `Microsoft.OperationalInsights/workspaces`, `Microsoft.Insights/components` | workspace `workspaceCapping.dailyQuotaGb: 0.15`; App Insights daily cap 0.15 GB, sampling in code |
| `identity` | 4× `Microsoft.ManagedIdentity/userAssignedIdentities` | outputs `principalId`, `clientId` |
| `sql` | `Microsoft.Sql/servers`, `/databases` | `administrators.azureADOnlyAuthentication: true`; DB `useFreeLimit: true`, `freeLimitExhaustionBehavior: 'AutoPause'`, serverless GP Gen5 |
| `containerapps` | `Microsoft.App/managedEnvironments`, 3× `Microsoft.App/containerApps` | Consumption; `minReplicas: 0`; `cpu: '0.25'`, `memory: '0.5Gi'`; identity attached |
| `budget` | `Microsoft.Consumption/budgets` | amount 1 (EUR via billing currency), alert at 100% to owner email |

## 3. Steps

### Step 1 — Start from azd + Aspire

```bash
azd init                 # detects the AppHost; environment name: policydesk
azd infra gen            # (or the command spike S1 found) → writes Bicep for the apps
```

Then **own** the generated files (ADR-0041 rule 2): move app definitions into `modules/containerapps.bicep`, delete anything that is not free (e.g. an Azure Container Registry — see Step 5), and add the modules below.

### Step 2 — `sql.bicep` (free offer, Entra only)

```bicep
param location string
param serverName string
param adminObjectId string            // owner's Entra object id (parameter, not hard-coded)
param adminLogin string

resource server 'Microsoft.Sql/servers@2023-08-01-preview' = {
  name: serverName
  location: location
  properties: {
    minimalTlsVersion: '1.2'
    publicNetworkAccess: 'Enabled'                     // ADR-0020: identity is the perimeter
    administrators: {
      administratorType: 'ActiveDirectory'
      azureADOnlyAuthentication: true                  // SQL logins off
      login: adminLogin
      sid: adminObjectId
      tenantId: tenant().tenantId
      principalType: 'User'
    }
  }
}

resource allowAzure 'Microsoft.Sql/servers/firewallRules@2023-08-01-preview' = {
  parent: server
  name: 'AllowAzureServices'
  properties: { startIpAddress: '0.0.0.0', endIpAddress: '0.0.0.0' }
}

resource db 'Microsoft.Sql/servers/databases@2023-08-01-preview' = {
  parent: server
  name: 'policydesk-api'
  location: location
  sku: { name: 'GP_S_Gen5_2', tier: 'GeneralPurpose' }
  properties: {
    useFreeLimit: true
    freeLimitExhaustionBehavior: 'AutoPause'           // never bill: pause when the free amount is used
    autoPauseDelay: 60
  }
}
```

> API versions: pick the newest the Bicep extension suggests. Check that `useFreeLimit` is accepted (spike S1 P8).

### Step 3 — Give the API identity access to SQL

Entra-only SQL needs a **database user** for the managed identity. Bicep cannot run T-SQL, so add a post-provision hook in `azure.yaml`:

```yaml
hooks:
  postprovision:
    shell: sh
    run: ./infra/scripts/sql-grant.sh
```

```bash
# infra/scripts/sql-grant.sh — runs as the signed-in owner (SQL admin)
sqlcmd -S "$SQL_SERVER_FQDN" -d policydesk-api --authentication-method ActiveDirectoryDefault -Q "
IF USER_ID('id-api') IS NULL CREATE USER [id-api] FROM EXTERNAL PROVIDER;
ALTER ROLE db_datareader ADD MEMBER [id-api];
ALTER ROLE db_datawriter ADD MEMBER [id-api];
ALTER ROLE db_ddladmin  ADD MEMBER [id-api];   -- migrate-at-start (#7); remove when migration bundles exist
"
```

The API connection string has **no password**: `Server=tcp:<fqdn>;Database=policydesk-api;Authentication=Active Directory Managed Identity;User Id=<id-api clientId>`.

### Step 4 — `containerapps.bicep` (one app shown)

```bicep
resource api 'Microsoft.App/containerApps@2024-03-01' = {
  name: 'api'
  location: location
  identity: { type: 'UserAssigned', userAssignedIdentities: { '${apiIdentityId}': {} } }
  properties: {
    managedEnvironmentId: env.id
    configuration: {
      ingress: { external: true, targetPort: 8080, transport: 'auto' }
      registries: []                                    // GHCR public images need no credentials
    }
    template: {
      containers: [ {
        name: 'api'
        image: 'ghcr.io/<owner>/policydesk-api:${imageTag}'
        resources: { cpu: json('0.25'), memory: '0.5Gi' }
        env: [
          { name: 'ConnectionStrings__policydesk-api', value: sqlConnectionString }
          { name: 'AZURE_CLIENT_ID', value: apiIdentityClientId }
          { name: 'APPLICATIONINSIGHTS_CONNECTION_STRING', value: appInsightsConnectionString }
        ]
      } ]
      scale: { minReplicas: 0, maxReplicas: 1 }
    }
  }
}
```

`mcp`: `ingress.external: false` (internal only, ADR-0020). `gateway`: external.

### Step 5 — Images and the registry (€0)

azd normally builds images and pushes them to an **Azure Container Registry** (has a fixed daily fee). Options, decide in this issue and note the result:
- **A (target):** build and push to **GHCR** in CI (release workflow, ADR-0049) and deploy by tag; azd only provisions.
- **B (fallback for Phase 1 only):** let azd use ACR Basic for one session, then `azd down --purge`. Costs a few cents → needs your explicit OK (€0 rule).

### Step 6 — Budget

```bicep
targetScope = 'resourceGroup'
param ownerEmail string
param startDate string        // first day of the current month, e.g. '2026-12-01'

resource budget 'Microsoft.Consumption/budgets@2023-11-01' = {
  name: 'budget-policydesk'
  properties: {
    category: 'Cost'
    amount: 1
    timeGrain: 'Monthly'
    timePeriod: { startDate: startDate }
    notifications: {
      actual100: { enabled: true, operator: 'GreaterThanOrEqualTo', threshold: 100, contactEmails: [ ownerEmail ] }
    }
  }
}
```

> The budget on the resource group disappears with `azd down`. Keep a **subscription-level** €1 budget too (create it once by hand) — it survives teardown.

### Step 7 — CI check

Add to `pr.yml`:

```yaml
  bicep:
    if: contains(github.event.pull_request.labels.*.name, 'area:infra') || true
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: az bicep build --file infra/main.bicep
```

(Use a paths filter with `dorny/paths-filter` or split into its own workflow with `on.pull_request.paths: [infra/**]`.)

## 4. Tests (budget: 0)

Infra: the checks are `az bicep build`, `azd up`, the portal checks in the acceptance list, and `azd down --purge`.

## 5. Done when

- [ ] Acceptance criteria ticked.
- [ ] Cost Management shows €0.00 the next day.

## 6. Carry-forward ideas

- `what-if` in CI (needs Azure login → after #14).
- Test: Keycloak realm names == Entra definitions (ADR-0041 rule 7) after #12.

## 7. Commit message

```
build(infra): add Bicep and azd base for Azure

Container Apps (Consumption, scale to zero, 0.25 vCPU), Azure SQL free
offer with Entra-only auth and managed-identity users, four user-
assigned identities, Log Analytics and App Insights with 0.15 GB caps,
€1 budget, bicep build in CI.

Closes #11
```
