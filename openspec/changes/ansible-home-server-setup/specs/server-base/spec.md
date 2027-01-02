## ADDED Requirements

### Requirement: Base system preparation
The playbook SHALL prepare a fresh Debian 13 installation that has SSH only, installing everything else itself.

#### Scenario: Run on a fresh installation
- **WHEN** the playbook runs against a Debian 13 host with SSH only
- **THEN** the playbook completes without any manual step on the host

### Requirement: Timezone and time sync
The playbook SHALL set the timezone to a configurable value that defaults to Europe/Moscow, and SHALL enable NTP time sync.

#### Scenario: Timezone is applied
- **WHEN** the `server-base` role has run with the default timezone
- **THEN** the host timezone is Europe/Moscow and NTP time sync is active

### Requirement: Docker installation
The playbook SHALL install Docker and its compose plugin from the publisher's repository.

#### Scenario: Docker is available
- **WHEN** the `server-base` role has run
- **THEN** the Docker daemon is running and `docker compose` works on the host

### Requirement: Access as a regular user
Ansible SHALL connect as a configurable regular user with sudo, and root SSH login SHALL be disabled.

#### Scenario: User is configurable
- **WHEN** the Ansible user is set in the inventory
- **THEN** the playbook connects as that user and performs privileged tasks through sudo

#### Scenario: Root login is disabled
- **WHEN** the `server-base` role has run
- **THEN** an SSH login as root is refused

### Requirement: Containers run unprivileged
Containers SHALL run as a non-root user and without extra capabilities wherever the image allows it.

#### Scenario: Service containers are restricted
- **WHEN** a service container is started by its role
- **THEN** the container runs without extra capabilities unless the service cannot work without them
