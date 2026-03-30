## ADDED Requirements

### Requirement: Agent profiles define scoped destinations
The system SHALL define an agent profile model that maps each managed logical file to destination paths for `global` and `repository` scopes.

#### Scenario: Resolve global destination path
- **WHEN** the user selects a managed file and global scope for a specific agent
- **THEN** the system returns one deterministic destination path resolved from that agent profile

#### Scenario: Resolve repository destination path
- **WHEN** the user selects a managed file, repository scope, and a tracked repository
- **THEN** the system returns one deterministic destination path under the selected repository based on that agent profile

### Requirement: Placement precedence is deterministic
The system SHALL resolve placement conflicts using precedence order: repository assignment MUST override global assignment, and global assignment MUST override agent default.

#### Scenario: Repository assignment overrides global assignment
- **WHEN** both repository and global assignments exist for the same logical file and agent
- **THEN** the resolved destination uses repository assignment

### Requirement: Invalid profile definitions are rejected
The system MUST validate profile destination templates before they are used for planning or installation.

#### Scenario: Reject invalid destination template
- **WHEN** a profile template is missing required scope placeholders or resolves outside allowed filesystem roots
- **THEN** the system marks the profile invalid and blocks plan generation for affected files
