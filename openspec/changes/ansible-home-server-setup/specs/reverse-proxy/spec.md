## ADDED Requirements

### Requirement: Reverse proxy
The playbook SHALL deploy nginx as a reverse proxy in front of the services.

#### Scenario: Services are reachable through the proxy
- **WHEN** the `reverse-proxy` role has run
- **THEN** each configured service is reachable through nginx

### Requirement: nginx from the publisher's image
nginx SHALL be taken from the official container image, not from the distribution package.

#### Scenario: Image source
- **WHEN** the `reverse-proxy` role has run
- **THEN** the running nginx container uses the official image

### Requirement: TLS certificates
The playbook SHALL obtain TLS certificates for a configurable list of addresses, using Certbot with the DNS challenge.

#### Scenario: Certificates are issued
- **WHEN** the `reverse-proxy` role has run with the address list set in the inventory
- **THEN** nginx serves each listed address over HTTPS with a valid certificate

### Requirement: Certbot image version
The Certbot image version SHALL be a variable that defaults to `latest`.

#### Scenario: Version is pinned
- **WHEN** the Certbot image version variable is set to a specific tag
- **THEN** the role uses the image with that tag

### Requirement: DNS records before issuance
The reverse proxy SHALL use the `selectel-dns` capability to create the DNS records for its addresses and to answer the DNS challenge.

#### Scenario: Record is created before the challenge
- **WHEN** a certificate is requested for an address that has no DNS record yet
- **THEN** the DNS record is created before the DNS challenge is answered
