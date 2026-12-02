# Issue #4 — GitHub setup

> Phase 1 · ADRs: 0044, 0046, 0047, 0048, 0050, 0052. Repo is public (free rulesets).

## 1. What you build

```
.github/
  ISSUE_TEMPLATE/
    config.yml            no blank issues
    feature.yml
    bug.yml
    spike.yml
    carry-forward.yml
  pull_request_template.md
  dependabot.yml
```

Plus settings made with `gh`: labels, milestones, project board, ruleset.

```mermaid
flowchart LR
  T["Issue template"] --> I["Issue + labels + milestone"] --> Bo["Board: Todo"]
  I --> Br["Branch feat/N-name"] --> PR["PR (template = DoD)"] --> Bo2["Board: In review"]
  PR -->|"required check + squash"| M["main (ruleset)"] --> Bo3["Board: Done"]
```

## 2. Steps

### Step 1 — Labels (gh CLI)

```bash
R=BaiGanio/policydesk-mcp
for l in feat bug spike docs chore ci build; do gh label create "$l" -R $R -c "1d76db" --force; done
for l in mcp api worker gateway infra identity events rag ui; do gh label create "area:$l" -R $R -c "c5def5" --force; done
gh label create cost          -R $R -c "d93f0b" -d "May touch Azure money (€0 rule)" --force
gh label create carry-forward -R $R -c "fbca04" -d "Deferred tests and tasks (ADR-0052)" --force
```

### Step 2 — Milestones

```bash
for m in "v0.1.0 Walking skeleton" "v0.2.0 Read path" "v0.3.0 Desk app" "v0.4.0 Writes and events" "v0.5.0 Documents and RAG" "v1.0.0 Polish"; do
  gh api repos/$R/milestones -f title="$m"
done
for i in $(seq 1 15); do gh issue edit $i -R $R --milestone "v0.1.0 Walking skeleton"; done
```

### Step 3 — Issue templates (issue forms)

`.github/ISSUE_TEMPLATE/config.yml`:

```yaml
blank_issues_enabled: false
```

`.github/ISSUE_TEMPLATE/feature.yml`:

```yaml
name: Feature
description: A new capability
labels: [feat]
body:
  - type: textarea
    id: what
    attributes: { label: What, description: "What do we build?" }
    validations: { required: true }
  - type: textarea
    id: why
    attributes: { label: Why, description: "Which goal, quality attribute or ADR?" }
    validations: { required: true }
  - type: textarea
    id: acceptance
    attributes: { label: Acceptance criteria, description: "Testable. These become the 3–5 tests (ADR-0052).", value: "- [ ] " }
    validations: { required: true }
  - type: textarea
    id: out
    attributes: { label: Out of scope }
  - type: input
    id: guide
    attributes: { label: Wiki guide, placeholder: "https://github.com/<owner>/policydesk-mcp/wiki/..." }
```

`bug.yml` — fields: Steps, Expected, Actual, **Correlation id** (from `X-Correlation-Id`, ADR-0042), Environment (local/Azure).
`spike.yml` — fields: Question, Time limit, Pass checks, Decides (ADR), Result.
`carry-forward.yml` — label `carry-forward`; fields: Milestone, Items (checklist with link to the PR each came from).

### Step 4 — PR template

`.github/pull_request_template.md` — copy the checklist from `docs/guidelines/definition-of-done.md` and add on top:

```markdown
## What
## Why
Closes #

## How to test

## Definition of done
<!-- paste the checklist; tick or write "n/a: reason" -->
```

### Step 5 — Project board

```bash
gh project create --owner BaiGanio --title "PolicyDesk"
# In the web UI: add a Status field (Todo, In progress, In review, Done),
# turn on built-in workflows: "Item added → Todo", "PR opened → In review", "Item closed → Done".
```

### Step 6 — Dependabot

`.github/dependabot.yml`:

```yaml
version: 2
updates:
  - package-ecosystem: nuget
    directory: "/"
    schedule: { interval: weekly }
    groups:
      all-nuget: { patterns: ["*"] }
  - package-ecosystem: github-actions
    directory: "/"
    schedule: { interval: weekly }
```

### Step 7 — Ruleset on `main` (after #5 has run once)

Settings → Rules → Rulesets → New branch ruleset:
- Target: default branch.
- **Require a pull request** (0 approvals — you are the only reviewer; GitHub does not let you approve your own PR).
- **Require status checks**: the job names from `pr.yml` (#5), e.g. `build-test`, `pr-title`, `secret-scan`.
- **Require linear history**, **Block force pushes**, **Restrict deletions**.
- Settings → General → Pull Requests: allow **squash merge only**, "Default to PR title" for the commit message, auto-delete head branches.

## 3. Tests (budget: 0)

Configuration only. Check by opening a test issue and a test PR.

## 4. Done when

- [ ] All acceptance criteria ticked.
- [ ] A test PR shows the template and is blocked until checks pass; then closed without merge.

## 5. Carry-forward ideas

- `CODEOWNERS` (not needed with one owner).
- Issue form for "ADR proposal".

## 6. Commit message

```
chore(github): add issue forms, PR template and Dependabot

Feature, bug, spike and carry-forward issue forms; PR template with
the definition-of-done checklist; weekly Dependabot for NuGet and
GitHub Actions. Labels, milestones, board and ruleset set via gh/UI.

Closes #4
```
