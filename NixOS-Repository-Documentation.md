# NixOS Repository Documentation

## Overview
This repository contains the configuration, modules, and tooling used to install and manage **NixOS** across the organization.  
It enables:

- **Reproducible builds** → all systems are provisioned the same way.  
- **Declarative configuration** → services, users, and packages are defined as code.  
- **Secure automation** → secrets and metadata are centrally managed.  
- **Scalability** → works for laptops, servers, field devices, and cloud environments.  

---

## Initial Setup

To allow installed devices to pull the latest changes (NixOS version, flake, secrets, and configs) from GitHub, you first need to create a **non-personal GitHub account (NPA)**.  

This account acts as a robot user with access to:
- `org-nixos-config-public` repository  
- Any other repositories hosting applications you wish to deploy  

---

### Setup Flow (Diagram)

```mermaid
flowchart TD
    A[Create NPA GitHub Account] --> B[Generate Personal Access Token<br/>NIXOS_DEMO_KEY_MGMT_API_TOKEN]
    A --> C[Generate SSH Key Pair<br/>NIXOS_PUBLIC_COMMIT_KEY]
    A --> D[Generate Secrets Encryption Key<br/>NIXOS_SECRET_MANAGEMENT_VAULT_KEY]
    A --> E[Generate Robot SSH Key Pair<br/>DEMO_ROBOT_KEY]

    B --> F[Save Token in Repo Secrets]
    C --> F
    D --> F
    E --> F[Configured GitHub Secrets]

    F --> G[Hosts Pull Configs + Secrets using SSH KEY IN NPA ACCOUNT<br/> or Pushed via GitHub Actions using ROBOT KEY]
```

---

### Checklist
- [ ] Create NPA GitHub Account  
- [ ] Create Token in NPA GitHub Account → `NIXOS_DEMO_KEY_MGMT_API_TOKEN`  
- [ ] Create SSH Key Pair → `NIXOS_PUBLIC_COMMIT_KEY`  
- [ ] Create strong secrets encryption key → `NIXOS_SECRET_MANAGEMENT_VAULT_KEY`  
- [ ] Create SSH Key Pair (ED25519) for Robot User  

---

## Repository Structure

```plaintext
.
├── command-not-found.sh
├── CONTRIBUTING.md
├── dev.sh
├── directory_structure.txt
├── flake.lock
├── flake.nix
├── host-config.nix
├── install.sh
├── lib.nix
├── LICENSE
├── modules/
│   ├── auto_shutdown.nix
│   ├── aws.nix
│   ├── azure.nix
│   ├── boot.nix
│   ├── crypto.nix
│   ├── disko.nix
│   ├── docker.nix
│   ├── hardware-configs.nix
│   ├── live_system.nix
│   ├── maintenance.nix
│   ├── network.nix
│   ├── nfs*.nix
│   ├── org*.nix
│   ├── packages.nix
│   ├── reverse-tunnel.nix
│   ├── server-lock.nix
│   ├── sshd.nix
│   ├── swap.nix
│   ├── traefik.nix
│   ├── users.nix
│   ├── vim-config.nix
│   ├── virtualbox.nix
│   ├── vmware.nix
│   └── zabbixagent.nix
├── org-config/
│   ├── app_configs/
│   ├── default.nix
│   ├── deployment_services.nix
│   ├── hosts/
│   ├── json/
│   │   ├── keys.json
│   │   ├── org-metadata.json
│   │   ├── relay-servers.json
│   │   ├── tunnels.d/
│   │   ├── users.json
│   │   └── waves-and-staging-hosts.json
│   └── secrets/
│       ├── generated/
│       └── master/
├── README.md
├── scripts/
│   ├── build_iso.sh
│   ├── dev_environment/
│   └── python_nixostools/
│       ├── dump_roles_for_audit.py
│       └── nixostools/
├── test.nix
└── tests/
    ├── data/
    ├── docker-opt.nix
    ├── sshrelay.nix
    └── traefik.nix
```

---

### Repo Structure (Diagram)

```mermaid
graph TD
    R[Root Repo] --> M[modules/]
    R --> O[org-config/]
    R --> S[scripts/]
    R --> T[tests/]

    M --> m1[network.nix]
    M --> m2[docker.nix]
    M --> m3[traefik.nix]
    M --> m4[zabbixagent.nix]

    O --> o1[app_configs/]
    O --> o2[json/]
    O --> o3[secrets/]

    S --> s1[build_iso.sh]
    S --> s2[dev_environment/]
    S --> s3[python_nixostools/]

    T --> t1[docker-opt.nix]
    T --> t2[sshrelay.nix]
    T --> t3[traefik.nix]
```

---

## How Hosts Pull Configs (Diagram)

```mermaid
sequenceDiagram
    participant Host
    participant GitHub Actions
    participant NPA Account
    participant Repo[org-nixos-config-public]

    Host->>Repo: Request latest config using SSH Key
    GitHub Actions->>NPA Account: Use Token & Keys
    GitHub Actions->>Repo: Fetch configs & secrets
    Repo->>GitHub Actions: Provide latest build
    GitHub Actions->>Host: Deploy configs using Robot User SSH Key, rebuild NixOS
```

---
## How GitHub Actions Push Configs to Host

```mermaid
sequenceDiagram
    participant Host
    participant GitHub Actions
    participant NPA Account
    participant Repo[org-nixos-config-public]

    GitHub Actions->>NPA Account: Use Token & Keys
    GitHub Actions->>Repo: Fetch configs & secrets
    Repo->>GitHub Actions: Provide latest build
    GitHub Actions->>Host: Deploy configs using Robot User SSH Key, rebuild NixOS
```

---

## Directory Breakdown

### Root Files
- **flake.nix / flake.lock** → Define reproducible builds & dependencies  
- **install.sh** → Bootstrap installer  
- **host-config.nix** → Shared host logic  
- **lib.nix** → Utility functions  
- **dev.sh** → Developer quick-start script  
- **README.md** → High-level repo overview  

### `modules/`
Reusable NixOS building blocks:
- `network.nix` → Networking stack  
- `docker.nix` → Docker runtime  
- `traefik.nix` → Reverse proxy with TLS  
- `zabbixagent.nix` → Monitoring agent  

### `org-config/`
Organization-wide overlays:
- `app_configs/` → Application configs  
- `json/` → Metadata (users, keys, servers)  
- `secrets/` → Encrypted secrets storage  
- `deployment_services.nix` → Service orchestration  

### `scripts/`
Helper scripts:
- `build_iso.sh` → Build reproducible installation media  
- `dev_environment/` → VM automation for Hyper-V, VirtualBox, WSL2  
- `python_nixostools/` → Python auditing tools  

### `tests/`
Validation and integration tests:
- `docker-opt.nix` → Docker config test  
- `sshrelay.nix` → Relay server validation  
- `traefik.nix` → Proxy test  
- `data/` → Fixtures for test environments  

---
