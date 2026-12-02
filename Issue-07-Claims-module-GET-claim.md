# Issue #7 — Claims module and `GET /v1/claims/{id}`

> Phase 1 · ADRs: 0006, 0008, 0009, 0010, 0014, 0026, 0027, 0045 (test-first), 0052 (4 tests).

## 1. What you build

```
src/
  PolicyDesk.Api/                         host program
    Program.cs
  Modules/Claims/
    PolicyDesk.Claims/
      ClaimsModule.cs                     AddClaimsModule(), MapClaimsEndpoints()
      Domain/
        ClaimId.cs                        value object, format CLM-YYYY-NNNNNN
        Claim.cs                          aggregate root
        ClaimNote.cs
        ClaimStatus.cs                    enum
        Money.cs                          value object (amount + currency)
      Data/
        ClaimsDbContext.cs                schema "claims"
        ClaimConfiguration.cs             EF mapping (no attributes in Domain)
        ClaimsSeeder.cs                   fake data
        Migrations/                       dotnet ef output
      Features/GetClaim/
        GetClaimEndpoint.cs               MapGet + typed results
        GetClaimHandler.cs                query, AsNoTracking + Select
        ClaimDto.cs                       response record
    PolicyDesk.Claims.Contracts/          empty for now (events in Phase 4)
tests/
  PolicyDesk.Claims.Tests/
    ClaimIdTests.cs                       unit
    GetClaimTests.cs                      integration (Testcontainers + WebApplicationFactory)
```

```mermaid
sequenceDiagram
  participant C as Caller (token aud=policydesk-api)
  participant E as GetClaimEndpoint
  participant H as GetClaimHandler
  participant D as ClaimsDbContext
  C->>E: GET /v1/claims/CLM-2026-000123
  E->>E: RequireAuthorization("Claims.Read") → 403 if missing
  E->>E: ClaimId.TryParse → 400 if bad format
  E->>H: Handle(id)
  H->>D: Claims.AsNoTracking().Where(id).Select(→ ClaimDto)
  D-->>H: ClaimDto or null
  H-->>E: result
  E-->>C: 200 ClaimDto | 404 ProblemDetails
```

## 2. Classes and interfaces

| Type | Kind | Job |
|---|---|---|
| `ClaimId` | `readonly record struct` | Holds and validates `CLM-YYYY-NNNNNN`. `TryParse`, `ToString`. |
| `Money` | `readonly record struct` | `decimal Amount`, `string Currency` (ISO 4217). |
| `ClaimStatus` | `enum` | `Open, InReview, Paid, Rejected` |
| `Claim` | `sealed class` (aggregate) | Id, PolicyId, IncidentDate, Amount, Status, Notes, Version. Business rules live here (Phase 4 adds `AddNote`). |
| `ClaimNote` | `sealed class` | Id (Guid), Text, CreatedAt, CreatedBy |
| `ClaimsDbContext` | `DbContext` | `DbSet<Claim> Claims`; default schema `claims` |
| `ClaimConfiguration` | `IEntityTypeConfiguration<Claim>` | Maps value objects, owned notes, rowversion |
| `ClaimsSeeder` | `static class` | Inserts fake claims if empty (Development + demo) |
| `ClaimDto` | `sealed record` | What the API returns (small, ADR-0023 style) |
| `GetClaimHandler` | `sealed class` | `Task<ClaimDto?> Handle(ClaimId id, CancellationToken ct)` |
| `GetClaimEndpoint` | `static class` | `MapGetClaim(this RouteGroupBuilder)` |
| `ClaimsModule` | `static class` | `AddClaimsModule(this IHostApplicationBuilder)`, `MapClaimsEndpoints(this IEndpointRouteBuilder)` |

## 3. Steps

### Step 1 — Tests first (ADR-0045)

Write these 4 tests, see them fail, then write the code.

```csharp
// tests/PolicyDesk.Claims.Tests/ClaimIdTests.cs
public sealed class ClaimIdTests
{
    [Theory]
    [InlineData("CLM-2026-000123", true)]
    [InlineData("CLM-123", false)]
    public void TryParse_checks_the_format(string input, bool ok) =>
        Assert.Equal(ok, ClaimId.TryParse(input, out _));
}
```

```csharp
// tests/PolicyDesk.Claims.Tests/GetClaimTests.cs  (3 tests)
public sealed class GetClaimTests(ApiFactory api) : IClassFixture<ApiFactory>
{
    [Fact]
    public async Task Known_claim_returns_200_with_small_dto()
    {
        var client = api.CreateClientWithRoles("Claims.Read");
        var dto = await client.GetFromJsonAsync<ClaimDto>("/v1/claims/CLM-2026-000123");
        Assert.Equal("POL-0042", dto!.PolicyId);
    }

    [Fact]
    public async Task Unknown_claim_returns_404_problem()
    {
        var res = await api.CreateClientWithRoles("Claims.Read").GetAsync("/v1/claims/CLM-2026-999999");
        Assert.Equal(HttpStatusCode.NotFound, res.StatusCode);
        Assert.Equal("application/problem+json", res.Content.Headers.ContentType!.MediaType);
    }

    [Fact]
    public async Task Missing_role_returns_403()
    {
        var res = await api.CreateClientWithRoles(/* none */).GetAsync("/v1/claims/CLM-2026-000123");
        Assert.Equal(HttpStatusCode.Forbidden, res.StatusCode);
    }
}
```

`ApiFactory` = `WebApplicationFactory<Program>` + `IAsyncLifetime`: starts a `MsSqlContainer` (image `2025-latest`), sets `ConnectionStrings:policydesk-api`, and replaces JWT auth with a **test auth handler** that reads roles from a header (`X-Test-Roles`). `CreateClientWithRoles(params string[] roles)` sets that header. This keeps Keycloak out of integration tests.

### Step 2 — Domain (pure C#, ADR-0008 rule 2)

```csharp
namespace PolicyDesk.Claims.Domain;

using System.Text.RegularExpressions;

public readonly partial record struct ClaimId(string Value)
{
    [GeneratedRegex(@"^CLM-\d{4}-\d{6}$")]
    private static partial Regex Format();

    public static bool TryParse(string? input, out ClaimId id)
    {
        id = default;
        if (input is null || !Format().IsMatch(input)) return false;
        id = new ClaimId(input);
        return true;
    }

    public override string ToString() => Value;
}

public readonly record struct Money(decimal Amount, string Currency);

public enum ClaimStatus { Open, InReview, Paid, Rejected }

public sealed class Claim
{
    private readonly List<ClaimNote> _notes = [];
    private Claim() { }                                         // EF

    public Claim(ClaimId id, string policyId, DateOnly incidentDate, Money amount)
    { Id = id; PolicyId = policyId; IncidentDate = incidentDate; Amount = amount; Status = ClaimStatus.Open; }

    public ClaimId Id { get; private set; }
    public string PolicyId { get; private set; } = "";
    public DateOnly IncidentDate { get; private set; }
    public Money Amount { get; private set; }
    public ClaimStatus Status { get; private set; }
    public IReadOnlyList<ClaimNote> Notes => _notes;
    public byte[] Version { get; private set; } = [];          // rowversion, used for ordering (ADR-0032)
}

public sealed class ClaimNote
{
    private ClaimNote() { }
    public ClaimNote(string text, string createdBy, DateTimeOffset createdAt)
    { Id = Guid.NewGuid(); Text = text; CreatedBy = createdBy; CreatedAt = createdAt; }
    public Guid Id { get; private set; }
    public string Text { get; private set; } = "";
    public string CreatedBy { get; private set; } = "";
    public DateTimeOffset CreatedAt { get; private set; }
}
```

### Step 3 — EF Core mapping

```csharp
namespace PolicyDesk.Claims.Data;

public sealed class ClaimsDbContext(DbContextOptions<ClaimsDbContext> options) : DbContext(options)
{
    public DbSet<Claim> Claims => Set<Claim>();

    protected override void OnModelCreating(ModelBuilder b)
    {
        b.HasDefaultSchema("claims");
        b.ApplyConfiguration(new ClaimConfiguration());
    }
}

internal sealed class ClaimConfiguration : IEntityTypeConfiguration<Claim>
{
    public void Configure(EntityTypeBuilder<Claim> e)
    {
        e.ToTable("Claims");
        e.HasKey(c => c.Id);
        e.Property(c => c.Id).HasConversion(id => id.Value, v => new ClaimId(v)).HasMaxLength(15);
        e.Property(c => c.PolicyId).HasMaxLength(20).IsRequired();
        e.Property(c => c.Status).HasConversion<string>().HasMaxLength(20);
        e.ComplexProperty(c => c.Amount, m =>
        {
            m.Property(x => x.Amount).HasColumnName("Amount").HasPrecision(18, 2);
            m.Property(x => x.Currency).HasColumnName("Currency").HasMaxLength(3);
        });
        e.Property(c => c.Version).IsRowVersion();
        e.OwnsMany(c => c.Notes, n =>
        {
            n.ToTable("ClaimNotes");
            n.WithOwner().HasForeignKey("ClaimId");
            n.HasKey(x => x.Id);
            n.Property(x => x.Text).HasMaxLength(2000);
        });
        e.Navigation(c => c.Notes).UsePropertyAccessMode(PropertyAccessMode.Field);
    }
}
```

Migrations:

```bash
dotnet ef migrations add Initial -p src/Modules/Claims/PolicyDesk.Claims -s src/PolicyDesk.Api -o Data/Migrations
```

For the demo the API applies migrations at start (`db.Database.MigrateAsync()`) and then runs `ClaimsSeeder`. *(Production would use a migration bundle in the deploy — carry-forward.)*

### Step 4 — The slice

```csharp
namespace PolicyDesk.Claims.Features.GetClaim;

public sealed record ClaimDto(string Id, string PolicyId, string Status, DateOnly IncidentDate,
                              decimal Amount, string Currency, int NotesCount);

public sealed class GetClaimHandler(ClaimsDbContext db)
{
    public Task<ClaimDto?> Handle(ClaimId id, CancellationToken ct) =>
        db.Claims.AsNoTracking()
          .Where(c => c.Id == id)
          .Select(c => new ClaimDto(c.Id.Value, c.PolicyId, c.Status.ToString(), c.IncidentDate,
                                    c.Amount.Amount, c.Amount.Currency, c.Notes.Count))
          .SingleOrDefaultAsync(ct);
}

public static class GetClaimEndpoint
{
    public static RouteGroupBuilder MapGetClaim(this RouteGroupBuilder group)
    {
        group.MapGet("/{id}", async Task<Results<Ok<ClaimDto>, NotFound<ProblemDetails>, ValidationProblem>>
            (string id, GetClaimHandler handler, CancellationToken ct) =>
        {
            if (!ClaimId.TryParse(id, out var claimId))
                return TypedResults.ValidationProblem(new Dictionary<string, string[]>
                    { ["id"] = ["Claim id must look like CLM-2026-000123."] });

            var dto = await handler.Handle(claimId, ct);
            return dto is null
                ? TypedResults.NotFound(new ProblemDetails { Title = "Claim not found", Detail = $"No claim {id}." })
                : TypedResults.Ok(dto);
        })
        .WithName("GetClaim")
        .RequireAuthorization("Claims.Read");
        return group;
    }
}
```

### Step 5 — Module + host

```csharp
public static class ClaimsModule
{
    public static IHostApplicationBuilder AddClaimsModule(this IHostApplicationBuilder b)
    {
        b.AddSqlServerDbContext<ClaimsDbContext>("policydesk-api");
        b.Services.AddScoped<GetClaimHandler>();
        return b;
    }

    public static IEndpointRouteBuilder MapClaimsEndpoints(this IEndpointRouteBuilder app)
    {
        app.MapGroup("/v1/claims").WithTags("Claims").MapGetClaim();
        return app;
    }
}
```

```csharp
// src/PolicyDesk.Api/Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.AddServiceDefaults();
builder.Services.AddProblemDetails();
builder.Services.AddOpenApi("v1");
builder.Services.AddAuthentication().AddJwtBearer(o =>
{
    builder.Configuration.Bind("Auth", o);         // Auth:Authority, Auth:Audience = policydesk-api
    o.MapInboundClaims = false;
    o.TokenValidationParameters.RoleClaimType = "roles";
});
builder.Services.AddAuthorizationBuilder()
    .AddPolicy("Claims.Read", p => p.RequireRole("Claims.Read"));
builder.AddClaimsModule();

var app = builder.Build();
app.MapDefaultEndpoints();
app.UseExceptionHandler();
app.UseStatusCodePages();
app.UseAuthentication();
app.UseAuthorization();
app.MapOpenApi();
app.MapClaimsEndpoints();
await app.MigrateAndSeedClaimsAsync();            // extension in ClaimsModule (Development + demo)
app.Run();

public partial class Program;                      // for WebApplicationFactory
```

AppHost (#6) gets:

```csharp
builder.AddProject<Projects.PolicyDesk_Api>("api")
       .WithReference(apiDb).WaitFor(apiDb)
       .WithReference(keycloak)
       .WithEnvironment("Auth__Authority", "http://localhost:8080/realms/policydesk")
       .WithEnvironment("Auth__Audience", "policydesk-api");
```

> Role claim mapping in one place (ADR-0011 rule 3) comes in #12 when Entra joins. Locally Keycloak already sends a flat `roles` claim (realm mapper from S2).

### Step 6 — Seed data (fake)

`ClaimsSeeder` inserts 5 claims for `POL-0042` and `POL-0007`, including `CLM-2026-000123` (InReview, 1250.00 EUR, 3 notes). Use fake names only.

## 4. Done when

- [ ] 4 tests green.
- [ ] `aspire run` → `GET /v1/claims/CLM-2026-000123` with a Keycloak token for alice (audience `policydesk-api`) → 200.
- [ ] `/openapi/v1.json` lists `GetClaim` with 200/400/404 responses.
- [ ] DoD: contracts → commit `openapi-v1.json` only from Phase 2 (n/a now); permissions ✔ (Claims.Read).

## 5. Carry-forward ideas

- Tests: bad id → 400 message text; `notesCount` correct; OpenAPI snapshot.
- Migration bundle instead of migrate-at-start.
- Architecture test: Domain has no EF/ASP.NET reference (Phase 2).

## 6. Commit message

```
feat(claims): add Claims module with GET /v1/claims/{id}

Pure domain (ClaimId, Claim, ClaimNote, Money), EF Core mapping in the
claims schema, fake seed data, no-tracking query to a small DTO,
typed results with Problem Details, Claims.Read policy, OpenAPI v1.

Closes #7
```
