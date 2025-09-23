# Automatic Deployment for Dockerised Projects on NixOS

## Introduction
This guide explains how to set up automatic deployment for a Dockerised project running on **NixOS**.  
It covers systemd services, GitHub Actions workflows, secret management, and production-safe practices.

---

## 1. Creating a Systemd Service

Modify the `org-config/deployment_services.nix` file in this repo to define an additional **deployment service**.  
You need to create a new option, and then implement the service so that it is created only when that option is set to `true`.

```nix
{ config, lib, ... }:

let
  cfg = config.settings.services.deployment_services;
in

with lib;
with (import ../../msf_lib.nix);

{
  options.settings.services.deployment_services = {
    auto_deploy_my_project.enable =
      mkEnableOption "enable the auto_deploy_my_project service";
  };

  config = {
    systemd.services = {
      auto_deploy_my_project = mkIf cfg.auto_deploy_my_project.enable (
        msf_lib.mkDeploymentService {
          inherit config;
          deploy_dir_name = "my-project";
          github_repo = "my-project";
          git_branch = "main";
        }
      );
    };
  };
}
````

Enable the service in your host file:

```nix
{ config, ... }:

{
  time.timeZone = <...>;
  settings = {
    # There will be other settings already here

    services = {
      deployment_services = {
        auto_deploy_my_project.enable = true;
      };
    };
  };

}
```

Run manually if needed:

```bash
sudo systemctl start auto_deploy_my_project
```

---

### Diagram: Service Deployment Flow

```mermaid
flowchart TD
  A[deployment_services.nix] -->|Define mkDeploymentService| B[Systemd Service]
  B -->|Enabled in host file| C[Target Host]
  C -->|systemctl start auto_deploy_my_project| D[Deployment Triggered]
```

---

## 2. Creating a GitHub Actions Workflow

In your project repo, create a workflow under `.github/workflows/`.
We will use the existing action [[demo-nixos-deploy](https://github.com/msf-ocb/demo-nixos-deploy)].

```yaml
name: my-project auto-deploy

on:
  workflow_dispatch:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy my project
        uses: msf-ocb/demo-nixos-deploy@main
        with:
          nixos_robot_key: ${{ secrets.ROBOT_KEY }}
          nixos_deploy_service: 'auto-deploy_my-project.service'
          nixos_deploy_fixed_tunnel_ports: 'XXXX'
```

---

### Diagram: GitHub Actions → NixOS Service

```mermaid
sequenceDiagram
  participant Dev as Developer
  participant GH as GitHub Actions
  participant Host as NixOS Host
  participant Service as Systemd Service

  Dev->>GH: Push to main / workflow_dispatch
  GH->>Host: SSH deploy via robot key
  Host->>Service: Start auto_deploy_my_project
  Service->>Service: Run pre-compose.sh (if any)
  Service->>Docker: Pull/Update containers
```

---

## 3. Making the Secret Accessible

Define `secrets.ROBOT_KEY` in GitHub.
This corresponds to the private key of the Robot User in [[keys.json](https://github.com/MSF-OCB/org-nixos-config-public/blob/main/org-config/json/keys.json)](https://github.com/MSF-OCB/org-nixos-config-public/blob/main/org-config/json/keys.json).

---

### Diagram: Secret Flow

```mermaid
flowchart LR
  A[GitHub Repo Secrets] -->|ROBOT_KEY| B[GitHub Actions Workflow]
  B -->|SSH Authentication| C[NixOS Host Robot User]
  C --> D[Systemd Deployment Service]
```

---

## 4. Giving the NPA Account Access

The NPA Account you set up with this repository needs repo access.
If not, you may get *repository not found* errors.

---

## 5. Ensure `pre-compose.sh` Is Executable

```bash
git update-index --chmod=+x deploy/pre-compose.sh
```

---

## 6. Automatic Config Rebuild

GitHub can automatically rebuild configs. See [[NixOS Repository Documentation](https://github.com/MSF-OCB/org-nixos-config-public/wiki/NixOS-Repository-Documentation)](https://github.com/MSF-OCB/org-nixos-config-public/wiki/NixOS-Repository-Documentation).

---

## 7. Manual Config Rebuild

```bash
ssh user@server
sudo systemctl start nixos-upgrade
```

---

## Troubleshooting

### Permission Denied for Robot

Make sure the service is enabled and host config updated.

### Dubious Ownership

```bash
chown -R root:root ${dir}
```

### Container Registry Access

Create secrets file `docker_private_repo_creds_{registryname}`.

### Empty Directory (`getcwd` error)

Delete the empty directory and retry.

---

## Making This Production-Safe

Avoid deploying directly from `main`. Instead, deploy from a protected `deploy` branch.

---

### Diagram: Production-Safe Branching

```mermaid
sequenceDiagram
  autonumber
  participant Dev as Developer
  participant GH as GitHub Actions
  participant Relay as SSH Relay (optional)
  participant Host as NixOS Host
  participant Svc as systemd auto_deploy_my_project
  participant Docker as Docker/Compose

  Dev->>GH: Push to main or trigger workflow_dispatch
  GH->>GH: Load secrets (ROBOT_KEY, tunnel ports)
  GH->>Relay: SSH connect using robot key
  alt via relay
    Relay->>Host: SSH to host (robot user)
  else direct
    GH->>Host: SSH to host (robot user)
  end
  Host->>Svc: systemctl start auto_deploy_my_project
  Svc->>Svc: Run pre-compose.sh (if present)
  Svc->>Docker: docker compose pull
  Docker-->>Svc: Images updated
  Svc->>Docker: docker compose up -d
  Docker-->>Svc: Services running
  Svc-->>GH: Exit status and logs
```


---

### Protecting Branches

* Settings → Branches → Add Rule
* Pattern: `deploy`
* Options: PR reviews, restrict pushes

---

### Merging Main → Deploy

```bash
git checkout main
git pull
git checkout deploy
git merge main
git push
git checkout main
```

---
