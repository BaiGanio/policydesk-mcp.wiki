# Spike S1 — Platform check

> Issue: **#1** · Time limit: **3 hours** · Code is **thrown away** (never merged).
> Related ADRs: 0004 (.NET 11), 0005 (Aspire), 0006 (SQL Server + vectors), 0016 (€0), 0021 (MCP SDK), 0029 (Service Bus), 0041 (azd).

## 1. What you build

A throwaway solution with **two small programs** and one test project:

```mermaid
flowchart LR
  subgraph AppHost["Spike.AppHost (aspire run)"]
    api["Spike.Api<br/>minimal API + EF Core<br/>+ MCP tool 'ping'"]
    sql[("SQL Server 2025<br/>container")]
    bus[["Service Bus<br/>emulator"]]
    kc["Keycloak<br/>container"]
  end
  insp["MCP Inspector"] -->|Streamable HTTP| api
  api --> sql
  api --> bus
  test["Spike.Tests<br/>(Testcontainers)"] --> sql2[("SQL Server 2025<br/>test container")]
```

Folder (outside the repo, e.g. `~/spikes/s1`):

```
s1/
  Spike.slnx
  Spike.AppHost/          Aspire start file
  Spike.ServiceDefaults/  OpenTelemetry, health (Aspire template)
  Spike.Api/              minimal API, EF Core, Service Bus, MCP tool
  Spike.Tests/            one Testcontainers test
```

## 2. Before you start (15 min)

| Tool | Check | Why |
|---|---|---|
| .NET SDK 10 or 11 | `dotnet --version` → `10.0.x` or `11.0.x`. All projects target **`net10.0`** | ADR-0004 (owner: .NET 10 for the spike) |
| Aspire CLI | `aspire --version` | ADR-0005 |
| Docker Desktop | Settings → General → **"Use Rosetta for x86/amd64 emulation"** ON | SQL Server images are amd64 only |
| Node.js | `npx --version` | MCP Inspector |
| Azure CLI + azd | `az version`, `azd version` | P8, P9 |
| xUnit v3 templates | `dotnet new list xunit3` | Step 1 (tests) |
| Budget alert | Azure portal → Cost Management → Budgets → **€1**, alert at 100% | €0 rule — do this **before** P8/P9 |

Install what is missing (macOS):

```bash
brew tap azure/azd && brew install azd                # azd → /opt/homebrew/bin/azd
curl -sSL https://aspire.dev/install.sh | bash        # aspire → ~/.aspire/bin/aspire
source ~/.zshrc                                       # or open a new terminal
dotnet new install xunit.v3.templates                 # once per machine
```

> Checked on 2026-12-03 with **Aspire CLI 17.0.0** and **.NET SDK 11.0.100**. Exact template and command names change between Aspire versions. If a command below fails, run `aspire --help` / `aspire new --help` and note the difference in the issue result. That is part of the spike.

**What changed in Aspire 17 (vs. older guides):**
- `aspire-empty` now makes a **single file** (`apphost.cs`). No `.slnx`, no AppHost project, no ServiceDefaults. Use `aspire-starter` and delete the demo projects (Step 1).
- `aspire new` fails if the output folder has files in it. Let it make the folder.
- The starter makes `Spike.sln`, not `.slnx`. Step 1 converts it to `Spike.slnx` and **deletes `Spike.sln`**. After Step 1, use only `Spike.slnx` (for example `dotnet build Spike.slnx`).
- The AppHost finds projects by **path**: `AddDotnetProject("api", "../Spike.Api/Spike.Api.csproj")`. No project reference from AppHost to the API.
- All projects target `net10.0`. The templates for the API and tests need `-f net10.0`; with SDK 11 they would default to `net11.0`.
- `Aspire.Hosting.Keycloak` is preview only: add it with `--prerelease`.

## 3. Steps

### Step 1 — Create the solution (P10 starts here)

```bash
mkdir -p ~/spikes && cd ~/spikes
aspire new aspire-starter -n Spike -o s1 --suppress-agent-init   # "no" to Redis / test project if asked
cd s1

# remove the demo projects of the starter template
rm -rf Spike.Web Spike.ApiService
dotnet sln Spike.sln remove Spike.Web/Spike.Web.csproj Spike.ApiService/Spike.ApiService.csproj
dotnet sln Spike.sln migrate && rm Spike.sln                      # Spike.sln → Spike.slnx; Spike.sln is gone from here on

# our API
dotnet new web -n Spike.Api -f net10.0
dotnet add Spike.Api reference Spike.ServiceDefaults

# our tests (xUnit v3)
dotnet new xunit3 -n Spike.Tests -f net10.0                        # also writes global.json (test runner)
rm Spike.Tests/UnitTest1.cs
dotnet add Spike.Tests reference Spike.Api

dotnet sln Spike.slnx add Spike.Api Spike.Tests
```

Replace `Spike.AppHost/AppHost.cs` with a minimal version for now:

```csharp
var builder = DistributedApplication.CreateBuilder(args);

builder.AddDotnetProject("api", "../Spike.Api/Spike.Api.csproj");

builder.Build().Run();
```

Check: `dotnet build Spike.slnx` → `Build succeeded`, 0 errors.

> From here on, the solution file is **`Spike.slnx`**. `dotnet build Spike.sln` fails with `MSB1009: Project file does not exist`, because Step 1 deleted that file.

### Step 2 — The AppHost (P1, P10)

Packages (AppHost):

```bash
dotnet add Spike.AppHost package Aspire.Hosting.SqlServer
dotnet add Spike.AppHost package Aspire.Hosting.Azure.ServiceBus
dotnet add Spike.AppHost package Aspire.Hosting.Keycloak --prerelease   # no stable version yet
```

```csharp
// Spike.AppHost/AppHost.cs
var builder = DistributedApplication.CreateBuilder(args);

// SQL Server 2025 — needed for the VECTOR type (ADR-0006)
var sql = builder.AddSqlServer("sql")
                 .WithImageTag("2025-latest")      // check the current tag on the image registry
                 .AddDatabase("spikedb");

// Service Bus emulator, one queue (ADR-0029: queues only)
var bus = builder.AddAzureServiceBus("bus").RunAsEmulator();
bus.AddServiceBusQueue("claim-events");

// Keycloak — only "does it start?" in this spike
builder.AddKeycloak("keycloak", 8080);

builder.AddDotnetProject("api", "../Spike.Api/Spike.Api.csproj")
       .WithReference(sql).WaitFor(sql)
       .WithReference(bus).WaitFor(bus);

builder.Build().Run();
```

**Explain to yourself (P10):**
- `AddSqlServer` → a container resource. `AddDatabase` → a database inside it, plus a connection string named `spikedb`.
- `WithReference(sql)` → Aspire injects `ConnectionStrings__spikedb` into the API.
- `WaitFor` → the API starts only when SQL is healthy.
- `RunAsEmulator()` → locally a container; in Azure it would be a real namespace (**do not deploy this AppHost to Azure** — see Step 9).

Run: `aspire run` → open the dashboard link → all resources green = **P1**.

### Step 3 — EF Core with a vector column (P3)

Package (Api). It brings EF Core SqlServer 10 and Microsoft.Data.SqlClient 7.x with it:

```bash
dotnet add Spike.Api package Aspire.Microsoft.EntityFrameworkCore.SqlServer
```

```csharp
// Spike.Api/Chunk.cs
using Microsoft.Data.SqlTypes;            // SqlVector<float> (Microsoft.Data.SqlClient 6.1+)

public sealed class Chunk
{
    public int Id { get; set; }
    public string Text { get; set; } = "";
    public SqlVector<float> Embedding { get; set; }
}
```

```csharp
// Spike.Api/SpikeDb.cs
using Microsoft.EntityFrameworkCore;

public sealed class SpikeDb(DbContextOptions<SpikeDb> options) : DbContext(options)
{
    public DbSet<Chunk> Chunks => Set<Chunk>();

    protected override void OnModelCreating(ModelBuilder b) =>
        b.Entity<Chunk>().Property(c => c.Embedding).HasColumnType("vector(3)");
}
```

```csharp
// Spike.Api/Program.cs (part 1)
using Microsoft.Data.SqlTypes;
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateBuilder(args);
builder.AddServiceDefaults();                                   // OpenTelemetry, health
builder.AddSqlServerDbContext<SpikeDb>("spikedb");              // name = AppHost database name

var app = builder.Build();
app.MapDefaultEndpoints();

using (var scope = app.Services.CreateScope())                  // spike only: create + seed
{
    var db = scope.ServiceProvider.GetRequiredService<SpikeDb>();
    db.Database.EnsureCreated();
    if (!db.Chunks.Any())
    {
        db.Chunks.AddRange(
            new() { Text = "lost luggage",   Embedding = new(new float[] { 1f, 0f, 0f }) },
            new() { Text = "car accident",   Embedding = new(new float[] { 0f, 1f, 0f }) },
            new() { Text = "delayed flight", Embedding = new(new float[] { 0.9f, 0.1f, 0f }) });
        db.SaveChanges();
    }
}

app.MapGet("/vector-test", async (SpikeDb db) =>
{
    var q = new SqlVector<float>(new float[] { 1f, 0f, 0f });
    return await db.Chunks
        .OrderBy(c => EF.Functions.VectorDistance("cosine", c.Embedding, q))
        .Take(2)
        .Select(c => c.Text)
        .ToListAsync();                                          // expect: lost luggage, delayed flight
});

app.Run();                                                        // keep this the last line; parts 2-3 go above it
```

Call `GET /vector-test` → `["lost luggage","delayed flight"]` = **P3**.
Open the trace in the dashboard → one trace with the HTTP span and the SQL span = **P2**.

### Step 4 — Service Bus round trip (P4)

Package (Api):

```bash
dotnet add Spike.Api package Aspire.Azure.Messaging.ServiceBus
```

```csharp
// Program.cs (part 2) — before builder.Build()
builder.AddAzureServiceBusClient("bus");

// after app is built
app.MapPost("/bus-test", async (Azure.Messaging.ServiceBus.ServiceBusClient client) =>
{
    await using var sender = client.CreateSender("claim-events");
    await sender.SendMessageAsync(new("hello") { MessageId = Guid.NewGuid().ToString() });

    await using var receiver = client.CreateReceiver("claim-events");   // peek-lock (ADR-0030)
    var msg = await receiver.ReceiveMessageAsync(TimeSpan.FromSeconds(10));
    if (msg is null) return Results.Problem("no message");
    await receiver.CompleteMessageAsync(msg);
    return Results.Ok(msg.Body.ToString());                               // expect "hello"
});
```

`POST /bus-test` → `"hello"` = **P4**.

### Step 5 — One MCP tool (P5)

Package (Api), 2.x:

```bash
dotnet add Spike.Api package ModelContextProtocol.AspNetCore
```

```csharp
// Spike.Api/PingTool.cs
using System.ComponentModel;
using ModelContextProtocol.Server;

[McpServerToolType]
public static class PingTool
{
    [McpServerTool(Name = "ping"), Description("Returns pong and the server time. Use to test the connection.")]
    public static string Ping() => $"pong {DateTimeOffset.UtcNow:O}";
}
```

```csharp
// Program.cs (part 3)
builder.Services.AddMcpServer()
       .WithHttpTransport()          // stateless is the default in 2.x (ADR-0022) — confirm
       .WithTools(typeof(PingTool)); // or WithToolsFromAssembly()

app.MapMcp("/mcp");
```

Run MCP Inspector: `npx @modelcontextprotocol/inspector` → transport **Streamable HTTP** → URL `http://localhost:<api-port>/mcp` → List tools → call `ping` = **P5**.

### Step 6 — Testcontainers test (P6)

Package (Tests). EF Core comes through the `Spike.Api` reference from Step 1:

```bash
dotnet add Spike.Tests package Testcontainers.MsSql
```

```csharp
// Spike.Tests/VectorQueryTests.cs
using Microsoft.Data.SqlTypes;
using Microsoft.EntityFrameworkCore;
using Testcontainers.MsSql;

public sealed class VectorQueryTests : IAsyncLifetime
{
    private readonly MsSqlContainer _sql = new MsSqlBuilder("mcr.microsoft.com/mssql/server:2025-latest")
        .Build();

    public async ValueTask InitializeAsync() => await _sql.StartAsync();
    public async ValueTask DisposeAsync() => await _sql.DisposeAsync();

    [Fact]
    public async Task Nearest_chunk_is_returned_first()
    {
        var ct = TestContext.Current.CancellationToken;          // xUnit v3: lets the runner cancel the test
        var options = new DbContextOptionsBuilder<SpikeDb>()
            .UseSqlServer(_sql.GetConnectionString()).Options;
        await using var db = new SpikeDb(options);
        await db.Database.EnsureCreatedAsync(ct);
        db.Chunks.AddRange(
            new() { Text = "lost luggage", Embedding = new(new float[] { 1f, 0f, 0f }) },
            new() { Text = "car accident", Embedding = new(new float[] { 0f, 1f, 0f }) });
        await db.SaveChangesAsync(ct);

        var q = new SqlVector<float>(new float[] { 1f, 0f, 0f });
        var first = await db.Chunks
            .OrderBy(c => EF.Functions.VectorDistance("cosine", c.Embedding, q))
            .Select(c => c.Text).FirstAsync(ct);

        Assert.Equal("lost luggage", first);
    }
}
```

`dotnet test --solution Spike.slnx` green = **P6**. (One test is enough: spike, ADR-0052.)

### Step 7 — Compose export (P7)

Add the Docker Compose publisher to the AppHost, then publish:

```bash
dotnet add Spike.AppHost package Aspire.Hosting.Docker
```

```csharp
builder.AddDockerComposeEnvironment("compose");   // in AppHost.cs
```

```bash
aspire publish -o ./compose-out
cd compose-out && docker compose up
```

All containers start = **P7**. Note anything you had to fix by hand.
Check also: is the Service Bus emulator in `docker-compose.yaml`? (A first try also wrote `main.bicep` and a `bus` folder next to it. Write down what you see.)

### Step 8 — Free Azure SQL with a vector (P8)

> **€0 check:** free offer only. If the CLI asks to create a paid database, stop.

```bash
az group create -n rg-policydesk-spike -l westeurope
az sql server create -g rg-policydesk-spike -n <unique-server-name> \
   --enable-ad-only-auth --external-admin-principal-type User \
   --external-admin-name <your-upn> --external-admin-sid $(az ad signed-in-user show --query id -o tsv)
az sql db create -g rg-policydesk-spike -s <unique-server-name> -n spikedb \
   --edition GeneralPurpose --compute-model Serverless --family Gen5 --capacity 2 \
   --use-free-limit --free-limit-exhaustion-behavior AutoPause
```

Then in the Azure portal **Query editor** (Entra login):

```sql
CREATE TABLE dbo.Chunks (Id int IDENTITY PRIMARY KEY, Text nvarchar(200), Embedding vector(3));
INSERT dbo.Chunks (Text, Embedding) VALUES (N'lost luggage', '[1,0,0]'), (N'car accident', '[0,1,0]');
SELECT TOP 1 Text FROM dbo.Chunks ORDER BY VECTOR_DISTANCE('cosine', Embedding, CAST('[1,0,0]' AS vector(3)));
```

Result `lost luggage` = **P8**. Then delete: `az group delete -n rg-policydesk-spike --yes`.

### Step 9 — azd hello app (P9)

> **Do not** `azd up` the Step 2 AppHost: it would create a real SQL server and a real Service Bus namespace (not free). Use a **separate** mini AppHost with only one project.

```bash
mkdir ~/spikes/s1-azd && cd ~/spikes/s1-azd
aspire new aspire-starter -n Hello -o . --suppress-agent-init   # then delete Hello.Web as in Step 1
# Aspire 17: if azd init does not detect the AppHost, try "aspire deploy --help" and note it
azd init                           # detects the AppHost
azd up                             # pick your subscription, region westeurope
```

Open the URL azd prints → page answers = **P9**. Check the portal: only a Container Apps environment, the app, a registry (*note: if azd creates Azure Container Registry, write down its tier and delete fast — ADR-0019 wants GHCR later*), and log resources.
Then: `azd down --purge`.

### Step 10 — Explain it (P10)

Write 5–10 lines in the issue result: what `AddDotnetProject`, `WithReference`, `WaitFor`, `RunAsEmulator` and `AddServiceDefaults` do. If you can, P10 passes.

## 4. Tests (budget: 1)

Only the Testcontainers test in Step 6. Spikes prove facts, not features.

## 5. Done when

- [ ] Result table in the issue is filled in (P1–P10, pass/fail, notes).
- [ ] `rg-policydesk-spike` and the azd resource group are deleted.
- [ ] ADR follow-ups are clear (see the issue's "Decides" table).

## 6. Carry-forward ideas (not now)

- Pin the exact package versions that worked → Phase 1 issue #3 (`Directory.Packages.props`).
- Note the Aspire commands that differed from this guide → fix this guide.
## 7. After the spike — commit message

Spike code is not committed. For the doc updates (ADR statuses, guide fixes):

```
docs(adr): record spike S1 results

ADR-0005 accepted/rejected, ADR-0004 and ADR-0006 confirmed or
replaced, based on spike S1 pass checks P1-P10.
```
