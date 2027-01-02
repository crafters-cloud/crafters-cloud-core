# Backlog

Open work for `crafters-cloud-core`. Completed items are in [BACKLOG-DONE.md](BACKLOG-DONE.md).

**Conventions**

- Items are grouped by priority — **High** (next up: security, broken builds), **Medium** (soon), **Low** (nice to have, ideas) — and ordered by importance within each group.
- Each item has an ID (`CORE-nnn`, never reused), a title, the date it was added and a short description.
- When an item is done, move it to the top of `BACKLOG-DONE.md` and add `Completed: <date>` and a link to the PR.

## High

Nothing at the moment.

## Medium

### CORE-005 Create GitHub Releases on `v*` tags

Added: 2026-11-22

Releases are only tags plus packages; the last GitHub Release is v2.1.0. Have CI create a GitHub Release (pre-release for `-preview` tags) with generated notes.

## Low

### CORE-014 Authorization on commands and queries

Added: 2026-11-22

Permissions are only checked at HTTP endpoints (`UserHasPermission`). A MediatR behavior with per-request authorization rules would also protect commands sent from background jobs or message handlers. Closed PR #1 has a starting point (`AuthorizationBehavior`, `IAuthorizationRule`).

### CORE-004 Protect the `main` branch

Added: 2026-11-22

`main` allows direct pushes and force-pushes. Postponed while there is a single contributor; when that changes, require a PR with passing CI and block force-pushes.

### CORE-009 Revisit NSwag vs built-in OpenAPI

Added: 2026-11-22

Keep NSwag (`Swagger`, `SmartEnums.Swagger`). Revisit if NSwag stops supporting a new .NET version or limits us; the alternative is built-in OpenAPI with schema transformers.

### CORE-011 Revisit the Verify 32.x pin

Added: 2026-11-22

Verify 33+ adds a build-time SponsorCheck that fails builds, and `Tests.Shared` would pass it on to consumers. Decided to stay on 32.x; revisit if 32.x stops getting fixes or a 33+ feature is needed.
