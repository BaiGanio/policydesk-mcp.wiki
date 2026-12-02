# Issue #14 — Deploy and teardown workflows (OIDC)

> Phase 1 · ADRs: 0016, 0040 (Azure OpenAI may stay — later), 0041, 0050, **0054**.
>
> **Decision (owner): option A.** `rg-policydesk` and its role assignments stay. Teardown deletes only the resources inside it. Do **not** use `azd down` for teardown — it deletes the group and the deploy rights with it.

## 1. What you build

```
infra/bootstrap/github-oidc.sh     run once by the owner (az CLI)
.github/workflows/
  deploy.yml                       workflow_dispatch → azd provision + deploy
  teardown.yml                     workflow_dispatch + schedule → delete resources
```

```mermaid
sequenceDiagram
  participant GH as GitHub Actions (environment: azure)
  participant E as Entra ID
  participant AZ as Azure
  GH->>GH: request OIDC token (id-token: write)
  GH->>E: exchange GitHub OIDC token (federated credential:<br/>repo:<owner>/policydesk-mcp:environment:azure)
  E-->>GH: Azure access token for app "policydesk-github-deploy"
  GH->>AZ: azd provision / deploy (rights: rg-policydesk only)
  Note over GH,AZ: nightly 02:00 UTC → teardown deletes resources
```

## 2. Steps

### Step 1 — Bootstrap (once, by you)

```bash
# infra/bootstrap/github-oidc.sh  (option A)
set -euo pipefail
SUB=$(az account show --query id -o tsv)
RG=rg-policydesk
REPO="<owner>/policydesk-mcp"

az group create -n $RG -l westeurope
APP_ID=$(az ad app create --display-name policydesk-github-deploy --query appId -o tsv)
az ad sp create --id $APP_ID
az ad app federated-credential create --id $APP_ID --parameters "{
  \"name\": \"github-azure-env\",
  \"issuer\": \"https://token.actions.githubusercontent.com\",
  \"subject\": \"repo:$REPO:environment:azure\",
  \"audiences\": [\"api://AzureADTokenExchange\"]
}"
SCOPE=/subscriptions/$SUB/resourceGroups/$RG
az role assignment create --assignee $APP_ID --role Contributor --scope $SCOPE
az role assignment create --assignee $APP_ID --role "User Access Administrator" --scope $SCOPE
# Entra objects (#12) need Graph rights: grant Application.ReadWrite.OwnedBy (admin consent) — or keep entra.bicep a manual, owner-run step.
echo "AZURE_CLIENT_ID=$APP_ID  AZURE_TENANT_ID=$(az account show --query tenantId -o tsv)  AZURE_SUBSCRIPTION_ID=$SUB"
```

Then in GitHub: Settings → Environments → **azure** → add **variables** (not secrets): `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`, `AZURE_ENV_NAME=policydesk`, `AZURE_LOCATION=westeurope`. Add a protection rule "only `main`".

> **Subject format:** GitHub may use a newer subject format with repository ids for new setups. Check the subject shown in a failed login log and adjust.

### Step 2 — `deploy.yml`

```yaml
name: deploy
on:
  workflow_dispatch:
    inputs:
      version: { description: "Image tag to deploy (e.g. 0.1.0)", required: true }

permissions:
  id-token: write      # OIDC
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: azure
    env:
      AZURE_CLIENT_ID: ${{ vars.AZURE_CLIENT_ID }}
      AZURE_TENANT_ID: ${{ vars.AZURE_TENANT_ID }}
      AZURE_SUBSCRIPTION_ID: ${{ vars.AZURE_SUBSCRIPTION_ID }}
      AZURE_ENV_NAME: ${{ vars.AZURE_ENV_NAME }}
      AZURE_LOCATION: ${{ vars.AZURE_LOCATION }}
      IMAGE_TAG: ${{ inputs.version }}
    steps:
      - uses: actions/checkout@v4
      - uses: Azure/setup-azd@v2
      - name: azd login (OIDC, no secret)
        run: azd auth login --client-id "$AZURE_CLIENT_ID" --federated-credential-provider "github" --tenant-id "$AZURE_TENANT_ID"
      - run: azd provision --no-prompt
      - run: azd deploy --no-prompt          # or skip if images come from GHCR by tag (#11 option A)
      - name: Smoke check
        run: curl -fsS "$(azd env get-value GATEWAY_URL)/alive"
```

### Step 3 — `teardown.yml` (option A: keep the group, delete what is inside)

```yaml
name: teardown
on:
  workflow_dispatch:
  schedule:
    - cron: "0 2 * * *"      # nightly safety net (ADR-0050)

permissions:
  id-token: write
  contents: read

jobs:
  teardown:
    runs-on: ubuntu-latest
    environment: azure
    steps:
      - uses: azure/login@v2
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}
      - name: Delete every resource in rg-policydesk (keep the group and its role assignments)
        run: |
          az deployment group create -g rg-policydesk --mode Complete \
            --template-uri https://raw.githubusercontent.com/<owner>/policydesk-mcp/main/infra/empty.json \
            --name teardown-$(date +%s)
      - name: Purge soft-deleted APIM (name is reused next deploy)
        run: |
          for n in $(az apim deletedservice list --query "[?contains(serviceId,'rg-policydesk')].name" -o tsv); do
            az apim deletedservice purge --service-name "$n" --location westeurope; done
```

`infra/empty.json` = an ARM template with no resources. **Complete mode** removes every resource in the group that the template does not list. *Check:* role assignments at the group scope must survive (they did in the Microsoft docs' examples; verify once, write the result in the issue).

## 3. Tests (budget: 0)

Run both workflows once by hand. Check Cost Management the next day: €0.00.

## 4. Done when

- [ ] Acceptance criteria ticked; decision A/B written in the issue.
- [ ] A forgotten deploy is gone the next morning.

## 5. Carry-forward ideas

- `azd provision --preview` (what-if) in PRs that touch `infra/`.
- Slack/email notice when the nightly teardown deletes something.

## 6. Commit message

```
ci: add OIDC deploy and nightly teardown workflows

Manual deploy of a chosen version with azd and GitHub OIDC (no stored
secrets); teardown by hand and every night at 02:00 UTC deletes all
resources in rg-policydesk and purges soft-deleted APIM.

Closes #14
```
