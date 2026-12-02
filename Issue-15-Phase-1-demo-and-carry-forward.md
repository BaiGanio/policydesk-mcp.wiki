# Issue #15 — Phase 1 demo, prepare script, carry-forward

> Phase 1 · ADRs: 0005, 0042, 0049, 0052. Plan: Phase 1 "Done when".

## 1. What you build

```
demo/
  README.md         the demo script (what to say, what to click)
  prepare.sh        run the day before / 10 minutes before
  phase1.http       401 · 403 · 429 calls (VS Code REST Client / Rider HTTP client)
  kql/
    one-trace.kql   App Insights query: one request end to end
```

```mermaid
flowchart LR
  P["prepare.sh"] --> L["Local demo<br/>aspire run"]
  P --> Z["Azure demo<br/>deploy workflow"]
  L --> S1["1 · MCP Inspector login (alice)"] --> S2["2 · get_claim_status"] --> S3["3 · carol → 403"] --> S4["4 · loop → 429"] --> S5["5 · trace in dashboard"]
  Z --> S6["same 1–4 in Azure"] --> S7["trace in App Insights"] --> T["teardown"]
```

## 2. Steps

### Step 1 — `prepare.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
echo "Pulling images…"
docker pull mcr.microsoft.com/mssql/server:2025-latest
docker pull quay.io/keycloak/keycloak:latest
echo "Restoring…"
dotnet restore PolicyDesk.slnx
if [[ "${1:-}" == "--azure" ]]; then
  GW=$(azd env get-value GATEWAY_URL)
  echo "Waking Azure apps (scale from zero)…"
  for p in /alive /mcp; do curl -s -o /dev/null -w "%{http_code} $p\n" "$GW$p" || true; done
fi
echo "Ready."
```

### Step 2 — `phase1.http`

```http
@gw = http://localhost:5000
@kc = http://localhost:8080/realms/policydesk/protocol/openid-connect/token

### 1 · No token → 401 at the gateway
GET {{gw}}/api/v1/claims/CLM-2026-000123

### 2 · Token for carol (no Claims.Read) → 403 at the gateway
#   Get carol's API token from MCP Inspector's auth tab, or a local-only demo client.
GET {{gw}}/api/v1/claims/CLM-2026-000123
Authorization: Bearer {{carolToken}}

### 3 · 31 calls as alice → the last one is 429 (run with a loop in the terminal)
```

Terminal loop for 429:

```bash
for i in $(seq 1 31); do curl -s -o /dev/null -w "%{http_code}\n" -H "Authorization: Bearer $ALICE" "$GW/api/v1/claims/CLM-2026-000123"; done | sort | uniq -c
```

> Tokens: the safest way is MCP Inspector's "Auth" view, which shows the access token after login. Do not add a password-grant client to Entra. A **local-only** Keycloak demo client is fine if you mark it dev-only.

### Step 3 — `demo/README.md` outline

1. **Story (30 s):** "An AI agent reads business data for a user, safely: the gateway checks the token and role, the MCP server swaps the token, the API sees the real user, one trace shows it all."
2. **Local:** `./demo/prepare.sh` → `aspire run` → MCP Inspector → gateway URL → login alice → `get_claim_status CLM-2026-000123`.
3. **Security:** carol → 403 at the gateway (API not called — show the trace has no API span). 31 calls → 429.
4. **Observability:** Aspire dashboard → Traces → one request: gateway → MCP → Keycloak (token exchange) → gateway → API → SQL.
5. **Azure:** run `deploy` workflow → `./demo/prepare.sh --azure` → same steps with Entra → App Insights → transaction search with `kql/one-trace.kql`.
6. **Cost:** show Cost Management = €0.00 → run `teardown`.

### Step 4 — `kql/one-trace.kql`

```kusto
let id = "<paste X-Correlation-Id>";
union requests, dependencies
| where operation_Id == id
| project timestamp, itemType, cloud_RoleName, name, resultCode, duration
| order by timestamp asc
```

### Step 5 — Carry-forward issue (ADR-0052)

Open a new issue with the **Carry-forward** template:
- Title: `Carry-forward v0.1.0`, label `carry-forward`, milestone `v0.1.0 Walking skeleton`.
- Copy every "Carry-forward ideas" item from issues #3–#14 that you did not do, each with a link to its PR.
- At the end of the phase, mark each one: **do now / move to v0.2.0 / drop**.

### Step 6 — Release (when you decide, ADR-0049)

```bash
git tag v0.1.0 && git push origin v0.1.0
gh release create v0.1.0 --generate-notes --title "v0.1.0 — Walking skeleton"
```

## 3. Tests (budget: 0)

The demo itself is the test. Run it once start to finish, locally and in Azure.

## 4. Done when

- [ ] Acceptance criteria ticked.
- [ ] README "Status" says v0.1.0 is done; link to `demo/README.md`.

## 5. Commit message

```
docs(demo): add Phase 1 demo script and prepare script

Step-by-step v0.1.0 demo for local and Azure, prepare.sh (pre-pull,
restore, wake apps), .http calls for 401/403/429, KQL query for one
trace end to end.

Closes #15
```
