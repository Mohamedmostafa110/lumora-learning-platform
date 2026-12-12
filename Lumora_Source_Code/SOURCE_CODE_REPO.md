# Lumora — Learn Beyond Limits (Source Code Repository)

This folder (`Lumora_Source_Code/`) contains the sanitized production source code of **Lumora — Learn Beyond Limits** (`.NET 10` / ASP.NET Core MVC N-Tier Solution).

---

## Active Development Repository (Full Git History & Branches)

- **GitHub Source Code Repository:** https://github.com/Mohamedmostafa110/Lumora-Learn-Beyond-Limits
- **Live Deployed Application:** http://lumora-lbl.runasp.net/

> **Note for Reviewers:** Full feature-branch workflow, pull/merge history, and commit logs across all 6 team members are maintained in the active development repository linked above (`Lumora-Learn-Beyond-Limits`).

---

## Solution Architecture (`Lumora.sln`)

- `Lumora.Core` — Domain Entities (31 models), Enums, DTOs, Constants, Exceptions, Repository & Service Interfaces
- `Lumora.Data` — `AppDbContext` (`IdentityDbContext<ApplicationUser>`), Fluent API Configurations, EF Core Migrations, `DbSeeder`, Repositories & `UnitOfWork`
- `Lumora.Services` — Business Services, Strategy Pattern (`DiscountStrategies`), Observer Pattern (`CourseCompletionObservers`), External Adapters (`Cloudinary`, `Brevo`, `OpenRouter`, `Stripe`, `iTextSharp`)
- `Lumora.Web` — MVC Controllers, Razor Views, ViewModels, Identity RBAC, Rate Limiting, `wwwroot` assets (`Bootstrap 5.3`, `Video.js`, `Chart.js`)

---

## Security & Configuration Notes

- Sensitive configuration files (`appsettings.Development.json`, `appsettings.Production.json`, `*.publishSettings`, `*.pubxml`, and `*.user`) are intentionally excluded from version control.
- `Lumora.Web/appsettings.json` is included as a clean template with empty secret placeholders.
- To run locally:
  1. Configure `ConnectionStrings:DefaultConnection` and service keys (`Cloudinary`, `EmailSettings`, `OpenRouter`) in `Lumora.Web/appsettings.Development.json` or `.NET User Secrets`.
  2. Run:
     ```powershell
     dotnet run --project "Lumora project/Lumora.Web/Lumora.Web.csproj"
     ```
  3. On startup, `Program.cs` applies EF Core migrations and seeds default roles & sample data automatically.
