# Proposal: ansible-home-server-setup

## Why

The home server for the family home does not exist yet: it has to go from a bare Debian 13 install with SSH only to a running smart-home and video-surveillance system. Doing that by hand is slow and cannot be repeated, so the whole setup is captured as one Ansible playbook that installs and configures everything.

## What Changes

- A new Ansible project that prepares a fresh Debian 13 server: timezone, NTP time sync, Docker with its compose plugin, and SSH access as a configurable regular user with sudo.
- Static network configuration for the two used Ethernet ports: the LAN and an isolated subnet for the NVR.
- nftables rules that keep the NVR from reaching the LAN or the internet, with a toggle that allows or bans NVR internet access.
- Home Assistant from the official container image, with Zigbee (ZHA, through a network coordinator) and the MyHeat boiler integration (`vooon/hass-myheat`).
- A Mosquitto MQTT broker for the Frigate integration in Home Assistant.
- Frigate from the official container image, with object detection by OpenVINO on the CPU, using the cameras through an NVR that speaks ONVIF and RTSP.
- nginx as a reverse proxy, with TLS certificates issued by Certbot through the DNS challenge.
- Two custom Python modules for the Selectel DNS API version 2: `selectel_dns_zones_v2` and `selectel_dns_rrsets_v2`.
- An inventory where every address is a variable that environment variables can override, with secrets in Ansible Vault.
- A testing setup that runs lint, syntax, and tests in containers and virtual machines. Docker, Multipass, and Taskfile are already installed on the working machine; the testing environment installs and changes nothing else there. Taskfile is the task runner.
- Two levels of testing. Docker over Docker runs the static checks and the service roles. A virtual machine managed by Multipass runs the full playbook, including the network and firewall parts, with its disk in memory.
- Cloud-init prepares the virtual machine before each test run, so that the playbook always starts from a fresh Debian 13 install with SSH only.
- The playbook depends on protocols, not on specific hardware: Zigbee, OpenTherm, RTSP, and ONVIF. The actual devices are examples and are set through variables.

## Capabilities

### New Capabilities

- `server-base`: Debian 13 preparation, including timezone and time sync, Docker with the compose plugin, and user access with sudo.
- `network-isolation`: Static addresses on both used ports and the nftables rules that isolate the NVR, with the internet-access toggle.
- `home-assistant`: The Home Assistant container, the Zigbee network through the network coordinator, and the MyHeat boiler integration.
- `mqtt`: The Mosquitto broker and its use by Home Assistant and Frigate.
- `video-surveillance`: Frigate with OpenVINO object detection and the cameras reached through the NVR.
- `reverse-proxy`: nginx as a reverse proxy for the services, with TLS certificates from Certbot. It uses `selectel-dns` to create the DNS records and to answer the DNS challenge.
- `selectel-dns`: The two Selectel DNS API version 2 modules and the DNS challenge used for certificate issuance.
- `project-configuration`: Inventory variables, overrides from environment variables, and secrets in Ansible Vault.
- `testing`: Lint, syntax, and test runs in containers and virtual machines, driven by Taskfile. Docker over Docker covers the static checks and the service roles; a Multipass virtual machine prepared by cloud-init covers the full playbook run.

### Modified Capabilities

None. There are no existing specs.

## Impact

- **New code:** the playbook, roles, inventory, vault-encrypted secrets, two Python modules under `library/`, a `Taskfile.yml`, and the cloud-init configuration for the test virtual machine.
- **External systems:** the Selectel DNS API version 2 (token flow and base URL still to be confirmed), the Home Assistant, Frigate, Mosquitto, nginx, and Certbot container images, and the `vooon/hass-myheat` integration.
- **Hardware:** the playbook is written against protocols. The devices it is written for are the SMLIGHT SLZB-06 Zigbee coordinator, the Tiandy TC-R3108 NVR with its cameras, and the MyHeat PRO controller.
- **Manual steps:** ZHA and the MyHeat integration are set up in the Home Assistant UI, not in YAML.
- **First run:** the server does not exist yet, so the first real run of the playbook happens on it.
