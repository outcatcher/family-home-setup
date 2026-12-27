## ADDED Requirements

### Requirement: MQTT broker
The playbook SHALL deploy a Mosquitto broker as a container.

#### Scenario: Broker is running
- **WHEN** the `mqtt` role has run
- **THEN** the Mosquitto broker accepts MQTT connections

### Requirement: Broker credentials
The broker SHALL require authentication, with credentials stored in Ansible Vault.

#### Scenario: Anonymous connection is refused
- **WHEN** a client connects to the broker without credentials
- **THEN** the connection is refused

### Requirement: Home Assistant and Frigate use the broker
Home Assistant and Frigate SHALL be configured to use the deployed broker.

#### Scenario: Frigate events reach Home Assistant
- **WHEN** Frigate publishes an event to the broker
- **THEN** Home Assistant receives that event through its MQTT integration
