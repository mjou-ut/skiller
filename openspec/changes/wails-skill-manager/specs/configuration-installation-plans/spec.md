## ADDED Requirements

### Requirement: File operations are planned before apply
The system SHALL generate an installation plan for selected scope and targets, and each plan MUST classify file operations as `add`, `update`, `remove`, or `skip` before execution.

#### Scenario: Build plan for selected repository
- **WHEN** the user selects a repository and requests install planning
- **THEN** the system returns a plan listing all affected files with operation type and resolved destination paths

### Requirement: Main screen shows affected files for current selection
The system SHALL expose plan results to the UI so the Files panel always reflects affected files for the selected global or repository context.

#### Scenario: Update affected files after scope change
- **WHEN** the user changes selection from global setup to a tracked repository
- **THEN** the system returns the corresponding affected-file plan for that repository selection

### Requirement: Apply operations are safe and auditable
The system MUST record apply results per file and create recoverable backups before mutating existing managed files.

#### Scenario: Backup before file update
- **WHEN** an apply operation updates an existing managed file
- **THEN** the system creates a backup entry and records operation success or failure in install history

### Requirement: Remove only managed targets
The system MUST restrict remove operations to files that are tracked as managed by the application.

#### Scenario: Skip unmanaged file on remove plan
- **WHEN** remove planning encounters a matching path that is not owned by application metadata
- **THEN** the system marks the item as `skip` and reports reason as unmanaged
