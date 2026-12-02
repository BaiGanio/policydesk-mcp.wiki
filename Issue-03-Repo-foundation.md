# Issue #3 — Repo foundation

> Phase 1 · ADRs: 0004 (.NET 11), 0010 (one solution, layout), 0017/0035/0053 (extra folders).

## 1. What you build

```
policydesk-mcp/
  PolicyDesk.slnx                 solution (XML format)
  global.json                     pins the SDK
  Directory.Build.props           settings for every project
  Directory.Packages.props        every NuGet version, in one place
  .editorconfig                   code style
  src/        (empty, .gitkeep)   programs and modules
  tests/      (empty, .gitkeep)
  infra/      (empty, .gitkeep)   Bicep (#11), Keycloak realm (#6), APIM policies (#13)
  demo/       (empty, .gitkeep)
  fakes/      (empty, .gitkeep)   simulated external systems (Phase 5)
  ui/         (empty, .gitkeep)   Angular desk app (Phase 3)
```

```mermaid
flowchart TD
  G["global.json<br/>which SDK"] --> B["dotnet build"]
  P["Directory.Build.props<br/>shared MSBuild settings"] --> B
  V["Directory.Packages.props<br/>shared NuGet versions"] --> B
  E[".editorconfig<br/>style + analyzer severity"] --> B
  B --> S["PolicyDesk.slnx<br/>all projects"]
```

MSBuild reads `Directory.Build.props` and `Directory.Packages.props` automatically from the folder tree — no project has to import them.

## 2. Steps

### Step 1 — Solution and SDK pin

```bash
cd ~/Projects/BaiGanio/policydesk-mcp
dotnet new sln -n PolicyDesk          # on .NET 10+ this creates PolicyDesk.slnx (check in S1)
dotnet new globaljson --sdk-version 11.0.100 --roll-forward latestPatch
mkdir -p src tests infra demo fakes ui && touch src/.gitkeep tests/.gitkeep infra/.gitkeep demo/.gitkeep fakes/.gitkeep ui/.gitkeep
```

`global.json` should look like:

```json
{
  "sdk": { "version": "11.0.100", "rollForward": "latestPatch" }
}
```

`latestPatch` = use the newest 11.0.1xx patch installed, never a new feature band by surprise.

### Step 2 — `Directory.Build.props`

```xml
<Project>
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <LangVersion>latest</LangVersion>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <AnalysisLevel>latest-recommended</AnalysisLevel>
    <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
    <GenerateDocumentationFile>false</GenerateDocumentationFile>
    <InvariantGlobalization>false</InvariantGlobalization>   <!-- we format dd.MM.yyyy and Bulgarian text -->
    <Deterministic>true</Deterministic>
  </PropertyGroup>
</Project>
```

| Setting | Why |
|---|---|
| `TargetFramework` here | One place to move to .NET 12 later (ADR-0004) |
| `Nullable` + `TreatWarningsAsErrors` | Null bugs fail the build, not production |
| `AnalysisLevel` | Built-in .NET analyzers, no extra packages |
| `EnforceCodeStyleInBuild` | `.editorconfig` rules run in CI too |

### Step 3 — `Directory.Packages.props` (central package management)

```xml
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
    <CentralPackageTransitivePinningEnabled>true</CentralPackageTransitivePinningEnabled>
  </PropertyGroup>
  <ItemGroup>
    <!-- Filled by later issues. Use the versions that worked in spike S1. Example: -->
    <!-- <PackageVersion Include="ModelContextProtocol.AspNetCore" Version="2.4.0" /> -->
  </ItemGroup>
</Project>
```

From now on a project writes `<PackageReference Include="X" />` **without** `Version`. The version lives only here (ADR-0010, rule 2). One PR = one place to update a library everywhere.

### Step 4 — `.editorconfig`

Start from the .NET template and add a few rules:

```bash
dotnet new editorconfig
```

Then append:

```ini
[*.cs]
csharp_style_namespace_declarations = file_scoped:warning
csharp_style_var_for_built_in_types = true:suggestion
dotnet_style_require_accessibility_modifiers = for_non_interface_members:warning
dotnet_diagnostic.CA2007.severity = none     # no ConfigureAwait noise in ASP.NET Core
dotnet_diagnostic.CA1848.severity = suggestion # LoggerMessage delegates: nice, not required

[*.{json,yml,yaml,bicep,xml}]
indent_size = 2
```

### Step 5 — Prove central versions work (acceptance criterion 3)

Temporary check, then delete it:

```bash
dotnet new classlib -n Probe -o /tmp/probe && cp -r /tmp/probe src/Probe
dotnet add src/Probe package Newtonsoft.Json --version 13.0.3   # adds Version= → should fail the build (NU1008)
dotnet build PolicyDesk.slnx    # expect an error about central package management
rm -rf src/Probe
```

## 3. Tests (budget: 0)

No code yet. The build is the test.

## 4. Done when

- [ ] `dotnet build PolicyDesk.slnx` is green.
- [ ] The probe check failed as expected and the probe is removed.
- [ ] Definition of done: n/a for most items (no behaviour yet) — write "n/a: skeleton only".

## 5. Carry-forward ideas

- A `Directory.Build.targets` for test-project defaults (when tests exist).
- `dotnet format --verify-no-changes` in CI (#5).

## 6. Commit message

```
build: add solution skeleton and shared build settings

PolicyDesk.slnx, global.json (SDK 11.0.100, latestPatch),
Directory.Build.props (net11.0, nullable, warnings as errors),
central package management, .editorconfig, empty top-level folders.

Closes #3
```
