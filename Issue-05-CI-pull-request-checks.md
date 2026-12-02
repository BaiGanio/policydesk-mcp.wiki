# Issue #5 — CI pull request checks

> Phase 1 · ADRs: 0015, 0046, 0047, 0050. Open question I3: test split per workflow.

## 1. What you build

```
.github/workflows/
  pr.yml       on: pull_request → pr-title, build-test, secret-scan, codeql
  main.yml     on: push to main → build-test, secret-scan, codeql (later: slow tests)
```

```mermaid
flowchart LR
  PR["pull_request"] --> T["pr-title<br/>Conventional Commits"]
  PR --> B["build-test<br/>dotnet build + test"]
  PR --> S["secret-scan<br/>gitleaks CLI"]
  PR --> C["codeql<br/>C#"]
  T & B & S --> R{"ruleset:<br/>required checks"}
  R -->|green| M["squash merge allowed"]
```

## 2. Steps

### Step 1 — `pr.yml`

```yaml
name: pr
on:
  pull_request:
    types: [opened, edited, synchronize, reopened]

permissions:
  contents: read

concurrency:
  group: pr-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  pr-title:
    runs-on: ubuntu-latest
    permissions: { pull-requests: read }
    steps:
      - uses: amannn/action-semantic-pull-request@v5      # pin to SHA (Step 3)
        env: { GITHUB_TOKEN: "${{ secrets.GITHUB_TOKEN }}" }
        with:
          types: |
            feat
            fix
            docs
            test
            refactor
            perf
            build
            ci
            chore
          requireScope: false

  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with: { global-json-file: global.json }
      - run: dotnet restore PolicyDesk.slnx
      - run: dotnet build PolicyDesk.slnx --no-restore -c Release
      - run: dotnet test PolicyDesk.slnx --no-build -c Release --logger "trx" --results-directory TestResults
      - uses: actions/upload-artifact@v4
        if: always()
        with: { name: test-results, path: TestResults }

  secret-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - name: gitleaks (CLI, MIT license)
        run: |
          GL=8.21.2   # check the latest release
          curl -sSL https://github.com/gitleaks/gitleaks/releases/download/v${GL}/gitleaks_${GL}_linux_x64.tar.gz | tar xz gitleaks
          ./gitleaks git --redact --verbose --log-opts="${{ github.event.pull_request.base.sha }}..${{ github.event.pull_request.head.sha }}"

  codeql:
    runs-on: ubuntu-latest
    permissions: { security-events: write, contents: read }
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with: { global-json-file: global.json }
      - uses: github/codeql-action/init@v3
        with: { languages: csharp, build-mode: manual }
      - run: dotnet build PolicyDesk.slnx -c Release
      - uses: github/codeql-action/analyze@v3
```

**Why these choices:**
- `permissions: contents: read` at the top = least privilege; jobs ask for more only where needed.
- `concurrency` cancels old runs when you push again.
- gitleaks scans **only the PR's commits** (`base..head`), so old history does not block you.
- `--redact` keeps found secrets out of the log.

### Step 2 — `main.yml`

Same `build-test`, `secret-scan` (scan the pushed range: `${{ github.event.before }}..${{ github.sha }}`) and `codeql` jobs, `on: push: branches: [main]`. Later (I3) it gets the slow end-to-end tests.

### Step 3 — Pin actions to a SHA (ADR-0050, rule 4)

Tags like `@v4` can move. A SHA cannot. For each `uses:`:

```bash
gh api repos/actions/checkout/git/ref/tags/v4.2.2 --jq .object.sha   # example; use the latest tag
```

Write it as `uses: actions/checkout@<sha> # v4.2.2`. Dependabot (#4) keeps SHAs updated and reads the comment.

### Step 4 — Try the failure cases (acceptance)

1. Open a PR titled `added stuff` → `pr-title` red. Rename to `ci: add pull request checks` → green.
2. On a throwaway branch add `tests/leak.txt` with a fake key such as `AKIA` + 16 upper-case letters/digits → `secret-scan` red. Delete the branch.

## 3. Tests (budget: 0)

The two failure cases in Step 4 are the tests.

## 4. Done when

- [ ] All acceptance criteria ticked.
- [ ] Job names written in #4 so the ruleset can require them.

## 5. Carry-forward ideas

- `dotnet format --verify-no-changes`.
- Test result summary in the PR (a test-reporter action).
- Cache NuGet packages (`actions/setup-dotnet` cache option).

## 6. Commit message

```
ci: add pull request and main checks

Conventional-commit PR title check, build and test with the pinned
SDK, gitleaks CLI scan of the PR commit range, CodeQL for C#.
Actions pinned to commit SHAs; least-privilege permissions.

Closes #5
```
