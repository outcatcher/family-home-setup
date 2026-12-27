## ADDED Requirements

### Requirement: Addresses are inventory variables
Every address used by the playbook SHALL be an Ansible variable in the inventory.

#### Scenario: Address is changed
- **WHEN** an address variable is changed in the inventory and the playbook runs
- **THEN** the affected service uses the new address

### Requirement: Environment variable overrides
Inventory variables SHALL be overridable from environment variables.

#### Scenario: Override is applied
- **WHEN** an environment variable is set for an inventory variable
- **THEN** the playbook uses the value from the environment instead of the inventory value

### Requirement: Secrets in Ansible Vault
Secrets, including the DNS token and the NVR account, SHALL be stored in Ansible Vault, and the vault password SHALL stay outside the repository.

#### Scenario: Secrets are encrypted
- **WHEN** the repository is inspected
- **THEN** no secret appears in plain text

### Requirement: Devices are set through variables
The playbook SHALL depend on protocols (Zigbee, OpenTherm, RTSP, ONVIF) and not on specific hardware. Devices SHALL be set through variables.

#### Scenario: Device of the same kind is replaced
- **WHEN** a device variable is changed to another device that speaks the same protocol
- **THEN** the playbook configures the new device without a change to the roles
