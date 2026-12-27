# Design: ansible-home-server-setup

## Context

A new home server (Intel N150, 16 GB RAM, four 1 Gbit Ethernet ports, no GPU) has to be set up from a bare Debian 13 install with SSH only. It runs Home Assistant, Zigbee, a Mosquitto broker, Frigate, and an nginx reverse proxy with TLS certificates, all in containers. A Tiandy NVR connects directly to one server port, on a private subnet. The full requirements are in `proposal.md` and `ansible-plan.md`.

Constraints:

- The playbook depends on protocols (Zigbee, OpenTherm, RTSP, ONVIF), not on specific hardware. Devices are set through variables.
- Ansible connects as a regular user with sudo. Privileged users are avoided where possible.
- Docker, Multipass, and Taskfile are already on the working machine. The testing environment installs nothing else there.
- The server does not exist yet, so nothing can be tried on it before the first real run.

## Goals / Non-Goals

**Goals:**

- One command takes a fresh Debian 13 install to a fully configured server.
- Every address, device, and name is a variable in the inventory, overridable from environment variables.
- Secrets are in Ansible Vault, with the vault password outside the repository.
- Lint, syntax, and role-level tests run in a container within seconds.
- The full playbook can be run against a throwaway virtual machine.
- The NVR cannot reach the LAN or the internet unless a toggle allows it.

**Non-Goals:**

- Setting up ZHA and the MyHeat integration outside the Home Assistant UI.
- Running Docker rootless (see decision 2).
- Testing against real hardware before the first run on the server.
- Firewall rules other than the NVR isolation.

## Decisions

### 1. One Ansible role per capability

Each capability in the proposal maps to one role, with the inventory in `group_vars` and a single playbook that lists the roles in order.

*Why:* The roles change independently, and the spec files already split the system the same way.

*Alternative considered:* one large playbook. It would be shorter at first but harder to test role by role.

### 2. Rootful Docker, unprivileged containers where possible

Docker runs as a system service with root, as the official install does. Containers run as a non-root user and without extra capabilities wherever the image allows it.

*Why:* Rootless Docker does not work well with the host networking that Home Assistant and Frigate need for device discovery, and it complicates bind mounts. The plan asks to avoid privileged users "where possible", and container-level restriction covers most of that.

*Trade-off:* the Docker daemon itself runs as root.

### 3. systemd-networkd for addresses, one nftables file for isolation

Static addresses on the two used ports are configured with systemd-networkd, which is already part of Debian 13. The NVR isolation is a single nftables rules file, loaded through `/etc/nftables.conf`, that drops forwarding between the NVR subnet and everything else. A boolean variable opens internet access from the NVR subnet when set.

*Why:* Both tools ship with the system, so nothing extra is installed. The isolation lives in one file, which is easy to read and to test.

*Alternative considered:* a general firewall role such as `firewall`. It would add a dependency for two rules.

### 4. Containers are defined in compose files managed by Ansible

Each service role writes a compose file from a template and brings it up with the compose plugin. Images are pinned by a variable that defaults to the version chosen at implementation time.

*Why:* One way to manage all containers, and the compose plugin is already installed by `server-base`.

### 5. Certbot image with a hook script for the Selectel DNS challenge

The plain `certbot/certbot` image is used, with the image version as a variable that defaults to `latest`. Certificates are issued for the list of addresses from the inventory. The DNS challenge is answered by a hook script that calls the two custom modules: `selectel_dns_rrsets_v2` creates and removes the challenge TXT records, and `selectel_dns_zones_v2` finds the zone for a name.

*Why:* There is no Certbot DNS plugin for the Selectel API version 2. A hook script with the custom modules fills that gap without adding a dependency.

*Trade-off:* the hook script runs outside the container, on the server, and talks to Certbot through its manual hook mechanism. This needs Python on the server, which Debian 13 already has.

### 6. Devices are described by protocol and variables

- **Zigbee:** the coordinator is addressed by a variable that defaults to its mDNS name, with the IP address as a fallback.
- **Boiler:** the MyHeat integration is used, with the controller's address as a variable.
- **Cameras:** Frigate is given ONVIF and RTSP addresses as variables. The address format for each camera is a variable too, because it differs between NVR brands.

*Why:* The server should keep working when a device of the same kind is replaced.

### 7. Testing in two levels, driven by Taskfile

- **Level 1, Docker over Docker:** a Debian 13 container with systemd and its own Docker daemon runs lint, syntax checks, unit tests for the Selectel modules, and the service roles.
- **Level 2, virtual machine:** a Multipass virtual machine prepared by cloud-init runs the complete playbook from a fresh Debian 13 install with SSH only. Its storage directory is placed on a RAM-backed location, so the disk never touches the real disk.

*Why:* Level 1 is fast and covers most roles. Only a virtual machine has its own kernel and network stack, which the network and firewall roles need.

*Alternative considered:* Docker over Docker only. It cannot test static addresses on physical ports, the nftables rules as the server will run them, or host networking as the real server has it.

## Risks / Trade-offs

- [The Selectel API version 2 base URL and token flow are not confirmed] → Research it first, and keep both in variables so that a correction is a one-line change.
- [The coordinator's mDNS name may not resolve inside the Home Assistant container] → The IP address is the fallback, set in the inventory.
- [The camera RTSP address format is assumed and may be wrong] → The format is a variable per camera, checked on the server at first run.
- [The first real run happens on the new server, with no earlier trial on hardware] → The virtual-machine run checks that the playbook completes from a fresh install; device-specific values are checked on the server.
- [Multipass has no built-in RAM-backed disk] → The storage directory is set to a RAM-backed location by the testing setup, and the available memory is checked before a run.
- [A Debian 13 image may not be offered by Multipass by default] → If it is missing, the image is imported once as part of the testing setup.
- [Without hardware virtualisation the virtual machine is very slow] → Level 2 stays a separate task, so Level 1 remains the fast everyday check.
- [Certbot image version defaults to `latest`] → The version is a variable, so it can be pinned later.
