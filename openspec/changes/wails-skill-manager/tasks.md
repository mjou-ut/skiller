## 1. Project scaffolding and persistence

- [ ] 1.1 Initialize a Wails 3.0 project configured with Vite + Svelte frontend tooling
- [ ] 1.2 Create backend module structure for discovery, profile resolution, planning, installation, and registry storage
- [ ] 1.3 Add SQLite schema and repository layer for repositories, profiles, assignments, discovered files, and install history

## 2. Agent profiles and placement resolution

- [ ] 2.1 Implement built-in agent profile definitions with global and repository destination templates
- [ ] 2.2 Implement profile validation for invalid templates and out-of-scope path resolution
- [ ] 2.3 Implement deterministic placement resolver with precedence: repository assignment > global assignment > agent defaults

## 3. Discovery and repository registry workflows

- [ ] 3.1 Implement home discovery scanner for managed files with fingerprint metadata
- [ ] 3.2 Implement repository registry commands to add, list, and remove repositories
- [ ] 3.3 Implement user info discovery for GitHub username availability and SSH configured indicator

## 4. Plan and apply workflows

- [ ] 4.1 Implement plan generation that classifies per-file operations as add, update, remove, or skip
- [ ] 4.2 Implement safe apply pipeline with backup creation, per-file result logging, and failure reporting
- [ ] 4.3 Enforce removal guardrails so unmanaged files are skipped with explicit reason

## 5. Main screen and interaction wiring

- [ ] 5.1 Build the Svelte main window sections for user info, global setup, repositories, and files affected
- [ ] 5.2 Wire selection-driven updates so Files affected panel refreshes for global or repository context
- [ ] 5.3 Add add/remove UI actions for global setup entries, repositories, and planned file changes

## 6. Verification

- [ ] 6.1 Add unit tests for pure functions in profile resolution, planning, and precedence logic
- [ ] 6.2 Add mock-based tests for filesystem mutation and discovery side effects
- [ ] 6.3 Run end-to-end smoke checks for startup discovery, planning, apply, and remove flows
