````markdown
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
To allow installed devices to pull the latest changes (NixOS version, flake, secrets, and configs) from GitHub, you first need to create a **non-personal GitHub account (NPA)**. This account will serve as a robot user with access to:

- `org-nixos-config-public` repository  
- Any other repositories hosting applications you wish to deploy  

### Checklist
- [ ] Create NPA GitHub Account  
- [ ] Create Token in NPA GitHub Account → `NIXOS_DEMO_KEY_MGMT_API_TOKEN`  
- [ ] Create SSH Key Pair → `NIXOS_PUBLIC_COMMIT_KEY`  
- [ ] Create strong secrets encryption key → `NIXOS_SECRET_MANAGEMENT_VAULT_KEY`  
- [ ] Create SSH Key Pair (ED25519) for Robot User  

---

### Create NPA GitHub Account
A Non-Personal Account (NPA) is a shared GitHub account created with a generic, role-based email.  
It is used to automate repository tasks. Each host you add stores its SSH key here, allowing it to pull the latest copy of the code.

---

### Create Token in NPA GitHub Account → `NIXOS_DEMO_KEY_MGMT_API_TOKEN`
1. On the NPA account, create a **Personal Access Token (PAT)**.  
2. Grant the token the **`admin:public_key`** scope.  
3. Save the token as a GitHub repository secret under the name `NIXOS_DEMO_KEY_MGMT_API_TOKEN`.  

⚠️ If you choose a different secret name, you must also update the `build_deploy_config.yml` workflow to reflect the change.  
This token allows each host to add its SSH key to the NPA account.

---

### Create SSH Key Pair → `NIXOS_PUBLIC_COMMIT_KEY`
1. Create an ED25519 SSH key pair.  
2. Add the **public key** as a **Deploy Key** in the `org-nixos-config-public` repository.  
3. Save the **private key** as a GitHub secret under the name `NIXOS_PUBLIC_COMMIT_KEY`.  

This allows the `build_deploy_config` action to commit generated configs and secrets back to the repository.

---

### Create Secrets Encryption Key → `NIXOS_SECRET_MANAGEMENT_VAULT_KEY`
Generate a strong symmetric encryption key to protect host drives and secrets.  
Save it as a GitHub secret with the name `NIXOS_SECRET_MANAGEMENT_VAULT_KEY`.  
This enables GitHub Actions to decrypt encrypted secret files.

---

### Create SSH Key Pair (ED25519) for Robot User
1. Create an ED25519 SSH key pair.  
2. Add the **public key** to `org-config/json/keys.json` under the name `robot`.  
3. Save the **private key** as a GitHub secret → `DEMO_ROBOT_KEY`.  

This allows the `build_deploy_config` action to connect to your hosts and rebuild NixOS with the latest changes.

---

## Repository Structure

```plaintext
.
├── command-not-found.sh      # UX helper for missing commands
├── CONTRIBUTING.md           # Contribution guidelines
├── dev.sh                    # Setup dev environment
├── directory_structure.txt   # Static snapshot of repo tree
├── flake.lock                # Locked flake dependencies
├── flake.nix                 # Main flake entrypoint
├── host-config.nix           # Shared host config
├── install.sh                # Automated install script
├── lib.nix                   # Common library functions
├── LICENSE                   # License file
├── modules/                  # Reusable NixOS modules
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
├── org-config/               # Org-wide overlays & secrets
│   ├── app_configs/
│   ├── default.nix
│   ├── deployment_services.nix
│   ├── hosts/                # Host configs (excluded here)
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
````
