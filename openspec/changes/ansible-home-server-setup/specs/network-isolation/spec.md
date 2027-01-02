## ADDED Requirements

### Requirement: Static addresses on both used ports
The playbook SHALL assign a static address to the LAN port and to the NVR port, both taken from inventory variables.

#### Scenario: Addresses are assigned
- **WHEN** the `network-isolation` role has run
- **THEN** the LAN port has the configured LAN address and the NVR port has the configured address of the private subnet

### Requirement: NVR cannot reach the LAN
The firewall SHALL block traffic from the NVR subnet to the LAN.

#### Scenario: NVR to LAN is blocked
- **WHEN** a device on the NVR subnet sends traffic to an address on the LAN
- **THEN** the traffic is dropped

### Requirement: NVR internet access is banned by default
The firewall SHALL block traffic from the NVR subnet to the internet by default.

#### Scenario: Default state
- **WHEN** the `network-isolation` role has run with the internet-access toggle unset
- **THEN** traffic from the NVR subnet to the internet is dropped

### Requirement: NVR internet access toggle
The playbook SHALL provide a boolean variable that allows or bans internet access from the NVR subnet.

#### Scenario: Access is allowed
- **WHEN** the toggle is set to true and the role runs
- **THEN** traffic from the NVR subnet to the internet is forwarded

#### Scenario: Access is banned again
- **WHEN** the toggle is set to false and the role runs again
- **THEN** traffic from the NVR subnet to the internet is dropped

### Requirement: No other firewall rules
The playbook SHALL NOT add firewall rules other than those needed for the NVR isolation.

#### Scenario: Only isolation rules exist
- **WHEN** the `network-isolation` role has run
- **THEN** the firewall configuration contains only the NVR isolation rules
