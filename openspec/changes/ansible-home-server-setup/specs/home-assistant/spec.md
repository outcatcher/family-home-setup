## ADDED Requirements

### Requirement: Home Assistant container
The playbook SHALL deploy Home Assistant from the official container image.

#### Scenario: Home Assistant is running
- **WHEN** the `home-assistant` role has run
- **THEN** the Home Assistant container is running and its web interface answers

### Requirement: Zigbee through a network coordinator
The playbook SHALL configure ZHA for a network coordinator addressed by a variable that defaults to the coordinator's mDNS name, with the IP address as the fallback.

#### Scenario: Coordinator is addressed by name
- **WHEN** the coordinator variable is left at its default
- **THEN** ZHA uses the coordinator's mDNS name

#### Scenario: Coordinator is addressed by IP
- **WHEN** the coordinator variable is set to an IP address
- **THEN** ZHA uses that IP address

### Requirement: Fresh Zigbee network
The Zigbee network SHALL start fresh, with no devices paired in advance.

#### Scenario: No devices are paired
- **WHEN** the Zigbee network is first started
- **THEN** it contains no paired devices

### Requirement: Boiler integration
The playbook SHALL provide the community integration `vooon/hass-myheat` for the boiler controller, with the controller's address taken from a variable.

#### Scenario: Integration is available
- **WHEN** the `home-assistant` role has run
- **THEN** the `vooon/hass-myheat` integration is available in Home Assistant

### Requirement: UI setup for ZHA and MyHeat
ZHA and the MyHeat integration SHALL be set up in the Home Assistant UI, not in YAML.

#### Scenario: Setup is left to the user
- **WHEN** the `home-assistant` role has run
- **THEN** ZHA and the MyHeat integration are not configured in YAML and are set up by the user in the UI
