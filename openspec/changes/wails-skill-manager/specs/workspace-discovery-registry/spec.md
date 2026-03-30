## ADDED Requirements

### Requirement: Home discovery catalogs managed files
The system SHALL scan configured home-directory targets and catalog discovered managed files with path, file fingerprint, and ownership classification.

#### Scenario: Discover known global file
- **WHEN** discovery runs and a known managed file exists in `$HOME`
- **THEN** the system records the file as a discovered global entry with current fingerprint metadata

### Requirement: Repository registry persists tracked repositories
The system SHALL allow users to add, list, and remove tracked repositories, and persist the registry across app restarts.

#### Scenario: Add repository to registry
- **WHEN** the user adds a repository path that exists on disk
- **THEN** the system stores the repository in the registry and includes it in subsequent discovery runs

#### Scenario: Remove repository from registry
- **WHEN** the user removes a tracked repository
- **THEN** the system deletes the registry entry and excludes it from future repository discovery

### Requirement: User environment indicators are surfaced
The system MUST provide user information indicators required by the main screen, including GitHub username availability and SSH configured status.

#### Scenario: Show SSH configured indicator
- **WHEN** user environment inspection detects at least one valid SSH key configuration
- **THEN** the system reports SSH status as configured for display in the user info panel
