## Context

This change introduces a desktop manager for AI agent configuration assets using Wails 3.0 (Go backend) and Vite + Svelte (frontend). Users need one place to discover existing files in `$HOME`, track local repositories, and install agent-specific files to global or repository scope without manually managing paths. Current state is ad hoc file management with no visibility into what is already installed or what an install action will change.

Constraints:
- Must use Wails 3.0 (no earlier versions).
- Must work offline on local machine data.
- Must support multiple coding agents with different destination paths.

## Goals / Non-Goals

**Goals:**
- Provide deterministic path resolution per agent and scope (global vs repository).
- Discover managed files in `$HOME` and tracked repositories.
- Persist repository registry and discovery metadata locally.
- Show install/remove plans before filesystem changes.
- Expose user setup signals on main screen (GitHub username availability, SSH configured indicator).

**Non-Goals:**
- Cloud profile sync.
- Editing Git repository settings.
- Supporting Wails versions lower than 3.0.

## Decisions

1. Use a layered architecture: `DiscoveryService`, `ProfileResolver`, `PlanService`, `InstallerService`, and `RegistryStore`.
   - Rationale: Separates read-only scan logic from mutating install logic and keeps Wails bindings thin.
   - Alternatives considered:
     - Single monolithic service: simpler initially, but hard to test and evolve.
     - Frontend-heavy orchestration: increases trust and duplication in UI layer.

2. Persist metadata in SQLite with normalized tables for repositories, profiles, assignments, and install history.
   - Rationale: Queryable state, transactional updates, and future-proofing for filters/history.
   - Alternatives considered:
     - JSON file persistence: easy to start but weak for integrity and complex querying.

3. Treat installs as plan-first operations with explicit preview objects (`add`, `update`, `remove`, `skip`).
   - Rationale: Matches the UI's "Files affected" panel and reduces destructive surprises.
   - Alternatives considered:
     - Direct apply without preview: faster but higher risk and poorer UX.

4. Resolve placement with deterministic precedence: repository assignment > global assignment > agent defaults.
   - Rationale: Predictable and debuggable behavior when same logical file exists in multiple scopes.
   - Alternatives considered:
     - Last-write-wins timestamps: non-deterministic from user perspective.

5. Perform discovery on app start and manual refresh (no background filesystem watcher in v1).
   - Rationale: Simpler cross-platform behavior and fewer race conditions.
   - Alternatives considered:
     - Continuous watcher: fresher state but more complexity and edge cases.

## Risks / Trade-offs

- [Agent path conventions change over time] -> Store profile definitions as data with versioning and allow profile updates without schema rewrite.
- [Accidental deletion of user-managed files] -> Only remove files marked as managed by recorded ownership metadata and require explicit plan confirmation.
- [Large repository sets increase scan time] -> Cache file fingerprints and perform incremental scans where possible.
- [User confusion on scope precedence] -> Surface resolved destination and precedence source in plan details.

## Migration Plan

1. First launch creates local database and default built-in agent profiles.
2. Initial discovery scans `$HOME` and all registered repositories, recording unmanaged vs managed states.
3. Existing matching files are imported as discovered entries; no file mutation occurs until user applies a plan.
4. Rollback strategy: keep per-operation backups before apply; restore from backup if apply fails.

## Open Questions

- Should v1 include only built-in profiles for known agents, or also a custom profile editor?
- Should repository add require `.git` presence, or allow generic folders with a warning?
