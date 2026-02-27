# LOG_TRACE - Jarvis Agent Provisioner

## 2026-02-27 - Initial Project Setup

### Goal
Set up an Ansible project to provision a Proxmox server (Mini PC) with:
1. Home Assistant VM (restored from backup).
2. LXC container for Docker.
3. LXC container for OpenClaw AI.

### Actions Taken
- Created project structure: `inventory/`, `playbooks/`, `roles/`, `requirements.yml`.
- Defined resource distribution:
    - Host: N100 (4 Cores, 16GB RAM).
    - HA: 2 Cores, 4GB RAM.
    - Docker: 2 Cores, 4GB RAM.
    - OpenClaw: 4 Cores, 6GB RAM.
- Implemented Roles:
    - `proxmox_setup`: OS updates and template caching.
    - `ha_restore`: Automated VM restoration via `qmrestore`.
    - `lxc_docker`: Container creation and Docker installation.
    - `lxc_openclaw`: Container creation and AI dependency setup.
- Created `README.md` with installation and configuration guides.

### Decisions
- Used `pct exec` for internal LXC setup to simplify initial provisioning without requiring SSH keys to be pre-injected into containers.
- Standardized on Debian 12 LXC templates for consistency.
- Over-provisioned cores slightly (total 8 assigned to 4 physical) as these workloads are unlikely to be at 100% CPU simultaneously.

## 2026-02-27 - Mono-repo Reorganization

### Goal
Restructure the repository to support multiple interconnected sub-solutions (Infrastructure, Apps, Home Assistant config).

### Actions Taken
- Moved all Ansible playbooks, roles, inventory, and configuration into a dedicated `ansible/` directory.
- Scaffolded `apps/openclaw/` and `apps/bluebubbles/` directories for application logic and configuration.
- Scaffolded `home-assistant/` directory containing `blueprints/`, `dashboards/`, and `automations.yaml`.
- Completely rewrote `README.md` to introduce the "Master Plan", providing a high-level architecture diagram and explaining the new monorepo layout.
- Updated `ansible.cfg` to point to the new `inventory.yml` path.
