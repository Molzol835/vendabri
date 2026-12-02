\# Vendabri



\[!\[CI](https://github.com/Molzol835/vendabri/actions/workflows/ci.yml/badge.svg)](https://github.com/Molzol835/vendabri/actions/workflows/ci.yml)



\*\*Order. Split. Pay.\*\* — A multi-tenant restaurant management platform.



Vendabri is a SaaS application that serves multiple restaurants from a single

platform. Each restaurant's business data is stored in its own SQL Server

database, while users, memberships and configuration live in a central

master database.



> \*\*Status:\*\* Phase 1 in progress — central administration, restaurant

> onboarding, database provisioning and role-based access control.

> Ordering, payments and the guest-facing QR experience are planned for later phases.



\## Tech stack



| Area | Technology |

|---|---|

| Language | C# / .NET 10 (LTS) |

| Web | ASP.NET Core, Blazor Web App (Interactive Server) |

| UI | MudBlazor |

| Data | Microsoft SQL Server, Entity Framework Core |

| Auth | ASP.NET Core Identity, policy-based authorization |

| CI | GitHub Actions |



\## Architecture



The solution follows a modular monolith with Clean Architecture layers:



```

src/

&#x20; Vendabri.Domain          Entities, enums and business rules (no dependencies)

&#x20; Vendabri.Application     Use cases, interfaces, DTOs, validation

&#x20; Vendabri.Infrastructure  EF Core, SQL Server, provisioning, external services

&#x20; Vendabri.Web             Blazor UI, layouts, authentication pages

tests/

&#x20; Vendabri.Tests           Unit, integration, authorization and multi-tenant tests

```



Dependencies point inward: `Web → Application → Domain`, and

`Infrastructure` implements the interfaces defined in `Application`.



\### Multi-tenancy



\- \*\*Vendabri\_Master\*\* — central database: users, restaurants, memberships,

&#x20; permissions, database connections, audit logs.

\- \*\*Vendabri\_{Restaurant}\*\* — one database per restaurant for its business data.



The tenant database is always resolved on the server from the authenticated

user's verified restaurant membership — never from client input alone.



\## Getting started



\### Prerequisites



\- \[.NET 10 SDK](https://dotnet.microsoft.com/download) (version pinned in `global.json`)

\- SQL Server (Express or Developer edition)

\- Visual Studio 2026 or the `dotnet` CLI



\### Run locally



```powershell

git clone https://github.com/Molzol835/vendabri.git

cd vendabri

dotnet build

dotnet run --project src/Vendabri.Web

```



Database setup instructions will be added with milestone M1.



\## Roadmap



\- \[x] \*\*M0\*\* – Solution structure, CI, branch protection

\- \[ ] \*\*M1\*\* – Master database, Identity, Super Admin, 2FA

\- \[ ] \*\*M2\*\* – Restaurant management

\- \[ ] \*\*M3\*\* – Database connection management (encrypted credentials, connection test)

\- \[ ] \*\*M4\*\* – Tenant database provisioning and restaurant onboarding wizard

\- \[ ] \*\*M5\*\* – Restaurant admin area: staff, invitations, permissions

\- \[ ] \*\*M6\*\* – Dashboard, audit log, health checks, test coverage



\## Development workflow



\- `main` is protected: changes go through pull requests with a passing CI build.

\- Commit messages follow \[Conventional Commits](https://www.conventionalcommits.org/).

\- Secrets are never committed; local configuration uses .NET User Secrets.

