# PolicyDesk MCP — Wiki

Implementation guides, one page per GitHub issue. **The owner writes the code**; each page explains what to build, every class and interface, code hints, diagrams, the 3–5 tests, "done when", and the commit message.

- Plan: [docs/plan.md](https://github.com/BaiGanio/policydesk-mcp/blob/main/docs/plan.md)
- Decisions: [ADR index](https://github.com/BaiGanio/policydesk-mcp/blob/main/docs/architecture/adr/README.md)
- Architecture: [README → Architecture at a glance](https://github.com/BaiGanio/policydesk-mcp#architecture-at-a-glance)

## Phase 1 — Walking skeleton (v0.1.0)

| Issue | Guide |
|---|---|
| [#1](https://github.com/BaiGanio/policydesk-mcp/issues/1) | [[Spike] S1 — Platform check](Spike-S1-Platform-check) |
| [#2](https://github.com/BaiGanio/policydesk-mcp/issues/2) | [[Spike] S2 — MCP login with Keycloak, token exchange, elicitation](Spike-S2-MCP-auth-with-Keycloak) |
| [#3](https://github.com/BaiGanio/policydesk-mcp/issues/3) | [chore: repo foundation — solution, SDK pin, shared build settings](Issue-03-Repo-foundation) |
| [#4](https://github.com/BaiGanio/policydesk-mcp/issues/4) | [chore: GitHub setup — labels, milestones, templates, board, Dependabot, branch rules](Issue-04-GitHub-setup) |
| [#5](https://github.com/BaiGanio/policydesk-mcp/issues/5) | [ci: pull request checks — build, tests, PR title, secret scan, CodeQL](Issue-05-CI-pull-request-checks) |
| [#6](https://github.com/BaiGanio/policydesk-mcp/issues/6) | [feat(apphost): Aspire AppHost, ServiceDefaults, SQL Server and Keycloak realm](Issue-06-AppHost-ServiceDefaults-SQL-Keycloak) |
| [#7](https://github.com/BaiGanio/policydesk-mcp/issues/7) | [feat(claims): Claims module and GET /v1/claims/{id}](Issue-07-Claims-module-GET-claim) |
| [#8](https://github.com/BaiGanio/policydesk-mcp/issues/8) | [feat(mcp): MCP server skeleton — resource metadata, JWT validation, insufficient_scope](Issue-08-MCP-server-skeleton) |
| [#9](https://github.com/BaiGanio/policydesk-mcp/issues/9) | [feat(mcp): get_claim_status tool with token exchange and Claims API client](Issue-09-get_claim_status-and-token-exchange) |
| [#10](https://github.com/BaiGanio/policydesk-mcp/issues/10) | [feat(gateway): YARP gateway — JWT, role per route, rate limit, correlation id](Issue-10-YARP-gateway) |
| [#11](https://github.com/BaiGanio/policydesk-mcp/issues/11) | [infra: Bicep + azd base — Container Apps, SQL free offer, identities, monitoring, budget](Issue-11-Bicep-and-azd-base) |
| [#12](https://github.com/BaiGanio/policydesk-mcp/issues/12) | [infra(identity): Entra app registrations and On-Behalf-Of with managed identity](Issue-12-Entra-apps-and-On-Behalf-Of) |
| [#13](https://github.com/BaiGanio/policydesk-mcp/issues/13) | [infra(apim): APIM Consumption in front of the API, policies as XML](Issue-13-APIM-Consumption-and-policies) |
| [#14](https://github.com/BaiGanio/policydesk-mcp/issues/14) | [ci: deploy and teardown workflows with OIDC (manual deploy, nightly teardown)](Issue-14-Deploy-and-teardown-workflows) |
| [#15](https://github.com/BaiGanio/policydesk-mcp/issues/15) | [docs(demo): Phase 1 demo script, prepare script and carry-forward issue](Issue-15-Phase-1-demo-and-carry-forward) |

## How to use a guide

1. Read the guide before you start the issue.
2. Branch: `<type>/<issue>-<short-name>`.
3. Write the listed tests first (where marked), then the code.
4. Tick "Done when", use the commit message at the end.
