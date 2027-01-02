# Ansible plan: requirements

Agreed facts and key requirements only. Implementation details are decided step by step.

## Server

- Intel N150 CPU, 16 GB RAM, 128 GB SSD for the system. A separate disk holds the video recordings; its device path is the variable `RECORDINGS_PATH`, with the default `/dev/sda1`.
- Four 1 Gbit Ethernet ports: one to the LAN, one directly to the NVR, two unused.
- No GPU and no expansion cards. The server has internet access.
- All devices (Zigbee coordinator, NVR, boiler controller) connect over the network, not USB.

## Network and firewall

- Static IP addresses on both used ports. The LAN is 192.168.88.0/24 behind a MikroTik.
- The NVR port is an isolated subnet. The NVR talks only to the server; it must not reach the LAN or the internet.
- nftables enforces the NVR isolation, with a toggle that allows or bans NVR internet access.
- No other firewall rules.

## Operating system and access

- Debian 13, freshly installed with SSH only. The playbook assumes nothing else is present and installs everything else itself, including Docker and its compose plugin.
- Timezone is Europe/Moscow, with NTP time sync.
- Ansible connects as a regular user with sudo. The user is configurable, and root SSH login is disabled.
- Privileged users are avoided where possible.
- When a service publishes its own repository (for example nginx), it is preferred over the distro package, so that security patches are not missed.
- When a service is available as a container, that option is considered first, especially for Alpine-based images.

## Services

- Home Assistant: official container image.
- Zigbee: The coordinator is a SMLIGHT SLZB-06 on the network, addressed by its mDNS name by default. The Zigbee network starts fresh.
- Boiler: MyHeat PRO controller over Wi-Fi, through the community integration `vooon/hass-myheat`.
- MQTT: a Mosquitto broker is deployed, required for the Frigate integration in Home Assistant.
- Frigate: official container image, with object detection by OpenVINO on the CPU.
- Cameras: reached only through the NVR. Four now, six later, each with a 1080p main stream and a 720p substream.
- NVR: Tiandy TC-R3108, 8 channels, ONVIF and RTSP, H.265+. It connects directly to one server port, on a private subnet.
- Reverse proxy: nginx, with TLS certificates from Certbot.
- Certbot: the plain `certbot/certbot` image without a DNS plugin. The image version is a variable that defaults to `latest`.

## DNS and certificates

- DNS provider: Selectel. The API is version 2, described at <https://docs.selectel.ru/api/dns-actual.json>.
- No Ansible modules are known for version 2 of this API, so two are written in Python: `selectel_dns_zones_v2` and `selectel_dns_rrsets_v2`.
- Certificates are issued for a configurable list of addresses, using the DNS challenge through Selectel.

## Configuration and secrets

- Every address is an Ansible variable in the inventory. Environment variables can override them.
- Secrets (such as the DNS token and the NVR account) are stored in Ansible Vault. The vault password stays outside the repository.

## Testing

- No local tooling. Nothing is installed or run on the working machine; all lint, syntax, and test commands run in containers.
- The server does not exist yet, so the first real run happens on it.

## Open points

- Selectel's base URL and token flow for version 2 are not confirmed. Research points to `https://api.selectel.ru/domains/v2` and an IAM token in the `X-Auth-Token` header, which differs from the expectation that DNS avoids OpenStack-style authentication.
- ZHA and the MyHeat integration are set up in the Home Assistant UI, not in YAML.
- Whether the coordinator's mDNS name resolves inside the Home Assistant container is unverified. The fallback is its IP address. This is not a priority.
- The Tiandy RTSP address format is assumed to be Dahua-style and must be confirmed on the server.
