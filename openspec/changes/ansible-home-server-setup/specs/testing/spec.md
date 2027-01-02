## ADDED Requirements

### Requirement: Taskfile as the task runner
All lint, syntax, and test commands SHALL be available as Taskfile tasks.

#### Scenario: Tasks are listed
- **WHEN** `task --list` is run in the project directory
- **THEN** the lint, syntax, and test tasks are shown

### Requirement: Nothing else is installed on the working machine
The testing environment SHALL install and change nothing on the working machine beyond Docker, Multipass, and Taskfile, which are assumed to be present.

#### Scenario: Test run leaves no trace
- **WHEN** a test run has finished
- **THEN** no additional software is installed on the working machine

### Requirement: Level 1 tests in Docker over Docker
Lint, syntax checks, unit tests for the Selectel modules, and the service roles SHALL run in a Debian 13 container with systemd and its own Docker daemon.

#### Scenario: Level 1 run
- **WHEN** the Level 1 test task is run
- **THEN** lint, syntax, and unit tests pass or report failures without touching the host system

### Requirement: Level 2 tests in a virtual machine
The complete playbook SHALL be testable against a Multipass virtual machine, including the network and firewall roles.

#### Scenario: Full playbook run
- **WHEN** the Level 2 test task is run
- **THEN** the playbook runs from start to finish on the virtual machine

### Requirement: Virtual machine is prepared by cloud-init
Each Level 2 run SHALL start from a fresh Debian 13 virtual machine with SSH only, prepared by cloud-init.

#### Scenario: Fresh machine per run
- **WHEN** the Level 2 test task is run twice
- **THEN** the second run starts from a newly created virtual machine

### Requirement: Virtual machine disk in memory
The virtual machine's disk SHALL be kept in memory, so that test runs do not write to the working machine's disk.

#### Scenario: Disk is RAM-backed
- **WHEN** a Level 2 virtual machine is created
- **THEN** its disk files are stored on a RAM-backed location
