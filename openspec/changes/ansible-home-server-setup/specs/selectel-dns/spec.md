## ADDED Requirements

### Requirement: Zone lookup module
The playbook SHALL provide a Python module `selectel_dns_zones_v2` that finds DNS zones through the Selectel DNS API version 2.

#### Scenario: Zone is found for a name
- **WHEN** the module is called with a record name
- **THEN** it returns the zone that contains that name

### Requirement: Record management module
The playbook SHALL provide a Python module `selectel_dns_rrsets_v2` that creates, updates, and removes DNS records through the Selectel DNS API version 2.

#### Scenario: TXT record is created
- **WHEN** the module is called to create a TXT record with a given name and value
- **THEN** the record exists in the zone

#### Scenario: TXT record is removed
- **WHEN** the module is called to remove that record with state absent
- **THEN** the record no longer exists in the zone

#### Scenario: Unchanged record
- **WHEN** the module is called for a record that already exists with the same value
- **THEN** it reports no change

### Requirement: API endpoint and token are configurable
The API base URL and the token SHALL be variables, and the token SHALL come from Ansible Vault.

#### Scenario: Token is not in plain text
- **WHEN** the repository is inspected
- **THEN** the Selectel token appears only in vault-encrypted files
