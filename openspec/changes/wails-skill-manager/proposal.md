## Why

Developers using multiple coding agents struggle to keep agent-specific files (skills, `AGENTS.md`, `CLAUDE.md`, and similar assets) consistent across global and per-repository locations. A desktop manager is needed now to discover what already exists on disk, reduce setup mistakes, and make installation decisions visible before files are changed.

## What Changes

- Create a Wails 3.0 desktop application with a Vite + Svelte frontend for local AI configuration asset management.
- Add discovery workflows that scan the user home directory and tracked repositories for known managed files.
- Add repository tracking so users can register and remove repositories inside the app.
- Add agent-aware placement rules so each coding agent can map files to different destination paths.
- Add install/remove planning so users can apply files to either global scope or selected repositories and preview affected files before applying.
- Add user environment indicators on the main screen (e.g., GitHub username availability, SSH presence) for setup visibility.

## Non-goals

- Cloud sync or multi-device profile synchronization.
- Editing repository Git settings beyond reading minimal metadata for discovery.
- Supporting Wails versions earlier than 3.0.

## Capabilities

### New Capabilities
- `agent-placement-profiles`: Define and resolve destination path rules per coding agent for global and repository scopes.
- `workspace-discovery-registry`: Discover managed files from `$HOME`, register repositories, and maintain local repository records.
- `configuration-installation-plans`: Generate and apply add/remove plans that show impacted files before changing disk state.

### Modified Capabilities
- None.

## Impact

- New Wails 3.0 backend services for discovery, path resolution, and install planning.
- New Svelte UI for the main window layout and selection-driven file impact panel.
- Local persistence layer for repository registry, discovered file metadata, and install history.
- File system operations for scanning, writing, and removing managed assets under user-controlled scope.
