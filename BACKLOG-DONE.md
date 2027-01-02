# Completed backlog items

Newest first. Open work is in [BACKLOG.md](BACKLOG.md).

### CORE-002 Release stable 3.1

Completed: 2027-01-02 · Tag `v3.1.2` · PRs #39, #41

The first stable 3.1 release on nuget.org is 3.1.2, on .NET 10 and without the vulnerable dependencies. 3.1.0 and 3.1.1 are on MyGet only, because nuget.org rejected the API key; releases now use trusted publishing instead. 3.1.x is released from the `release-3.1` branch.

### CORE-013 Redesign the `Result` types with union types

Completed: 2027-01-02 · PR #38 (first reviewed as #24)

Reworked the `Result` types with C# 15 unions. Decided 2026-11-24 (see also Milan Jovanović, "Can C# 15 Union Types Replace the Result Pattern?"):

1. Core ships `QueryResult<T>(T, NotFoundResult)`, `CreateResult<T>(CreatedResult<T>, BadRequestResult)`, `UpdateResult(NoContentResult, NotFoundResult, BadRequestResult)` and `CommandResult<T, TError>(T, TError, BadRequestResult)` for use cases with their own failure records. Apps can declare their own unions.
2. Case types keep their `*Result` names (no clash with ASP.NET `HttpResults`) and become sealed records. Drop `IResult`, `IValueResult<T>`, `IErrorResult<T>` and `SuccessResult<T>`; keep the `Result.*` factory.
3. `BadRequestResult` carries a core-owned `ValidationError(PropertyName, Message, Code?)`; FluentValidation leaves `Core` and stays in `Core.MediatR` and `AspNetCore`.
4. Remove OneOf completely. `ValidationBehavior` builds the `BadRequestResult` case through the union's constructor (`IUnion`).
5. `Core.AspNetCore` ships `ToMinimalApiResult` helpers for the three standard unions; endpoints `switch` over `CommandResult<T, TError>` themselves.
6. Caching: a JSON converter makes unions round-trip through the distributed cache. Failure cases are not cached by default; configuration (`DefaultFailureCases`, per entry `FailureCases`) can cache them per query type with their own expiration.

Breaking for consumers, will ship in 4.0.0; the reference architecture migration is RA-016.

### CORE-012 4.0.0: move to .NET 11

Completed: 2027-01-02 · PR #23

`main` targets `net11.0` only, with EF Core 11 and Aspire 17. 4.0.0 is not released yet; .NET 10 users stay on 3.1.x (`release-3.1` branch).

### CORE-003 A MyGet failure must not block the NuGet push

Completed: 2026-11-30 · PR #22

The MyGet step can fail without blocking NuGet, and `push.ps1` uses `--skip-duplicate`, so a release can be re-run.

### CORE-001 Fix vulnerable dependencies

Completed: 2026-11-22 · PR #21

Aspire 13.6.5, EF Core / ASP.NET Core 10.0.15 and other patch/minor bumps fix the audit failures (Aspire.Hosting, MessagePack, System.Security.Cryptography.Pkcs). Dependabot now ignores major versions of `Microsoft.*`, `System.*` and `Aspire.*` until CORE-012. Replaced Dependabot PRs #16–#18.

### CORE-006 Triage old pull requests and branches

Completed: 2026-11-22

Closed PRs #1–#3 (from 2024) and deleted their branches; the idea from #1 is now CORE-014. Closed Dependabot PR #19 (Aspire 17, see CORE-012). Deleted the merged `features/3.0` branch.

### CORE-010 Plan the next target framework

Completed: 2026-11-22 · Decision

Move to .NET 11 in 4.0.0, `net11.0` only; 3.1.x stays on .NET 10. Tracked as CORE-012.

### CORE-008 Reconsider the Autofac dependency

Completed: 2026-11-22 · Decision

Keep Autofac in core and the reference architecture.

### CORE-007 Remove the FluentValidation dependency from Core

Completed: 2026-11-22 · Decision

Folded into CORE-013 (`Result` redesign with union types).

### Release 3.1.0-preview.3

Completed: 2026-10-03 · Tag `v3.1.0-preview.3`

Published to MyGet and nuget.org from the cleaned-up `main`.

### Clean up dependencies and bump NuGets for 3.1

Completed: 2026-10-03 · PR #4

Fixed NuGet audit failures (SourceLink, MessagePack via Aspire), removed unused and deprecated packages, bumped to EF Core 10.0.12 / NUnit 5 / StackExchange.Redis 3, pinned MediatR 12.5.0, Verify 32.x and Roslyn 5.0.0, added `global.json` and Dependabot.
