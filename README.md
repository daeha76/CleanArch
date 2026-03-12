# Daeha.CleanArch

Clean Architecture base packages for .NET 10.

## Packages

| Package | Description |
|---------|-------------|
| `Daeha.CleanArch.Domain` | Result pattern, BaseEntity, AggregateRoot, ValueObject, DomainEvent |
| `Daeha.CleanArch.Application` | MediatR pipeline behaviors (Logging, Validation, Authorization, Transaction) |
| `Daeha.CleanArch.Infrastructure` | BaseDbContext, CurrentUserService, DI extensions |
| `Daeha.CleanArch.Api` | JWT auth, Azure Key Vault, Serilog extensions |

## Installation

```bash
dotnet add package Daeha.CleanArch.Domain
dotnet add package Daeha.CleanArch.Application
dotnet add package Daeha.CleanArch.Infrastructure
dotnet add package Daeha.CleanArch.Api
```

## Publishing

```powershell
git tag v1.0.1
git push --tags
```

GitHub Actions automatically builds, tests, and publishes to NuGet.org on tag push.
