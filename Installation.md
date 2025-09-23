# NixOS Installation using `nixos-anywhere` (Step-by-Step)

**⚠️ Caution:**
This installation will **format and delete all data** from the target machine disk.  
Use only for a new machine installation or when you don’t care about the existing data.

---

## Assumptions & Requirements

* The target must be running **any Linux-based x86-64 environment with kexec support**, and you must be able to SSH into the machine as root.
* If you do **not** have a Linux environment with kexec support, boot the target using the [rescue ISO created from this repo](https://github.com/MSF-OCB/org-nixos-config-public/wiki/Build-ISO).
* Any machine with **Nix** installed (e.g., NixOS) can act as the installation machine.
* The installation machine must be able to build nix derivations for the target platform (or use `--build-on-remote`).

---

## Quick Start (Checklist)

* [ ] Boot target from Linux w/ kexec support **or** NixOS ISO
* [ ] Identify target disk(s)
* [ ] Set `disko.diskDevice` in `<host>.nix` (and Data disk if Azure)
* [ ] Start `ssh-agent` & add your private key
* [ ] Open repo root (contains `install.sh`)
* [ ] Run `install.sh` (relay or direct)
* [ ] Commit generated tunnel + secrets changes

---

## Step 1 — Boot the Target

1. Boot the target machine using **any Linux x86-64 environment with kexec support**, or alternatively the [NixOS rescue ISO](https://github.com/MSF-OCB/org-nixos-config-public/wiki/Build-ISO).
2. Ensure you can SSH into the target from your installation machine.

---

## Step 2 — Identify the Disk(s)

SSH into the target and list disks by ID:

```bash
ls -al /dev/disk/by-id
````

**Azure note:** OS disk and Data disk are **separate**; you’ll partition each accordingly.

---

## Step 3 — Configure `disko.diskDevice` in `<host>.nix`

Set the target disk in your host definition:

```nix
disko.diskDevice = "/dev/disk/by-id/<disk-id>";
```

**Azure with separate Data disk:** also define the Data disk partition configuration in the host’s disko config.

---

## Step 4 — Start ssh-agent and Add Your Key

On the **installation machine**:

```bash
eval $(ssh-agent)
ssh-add /home/nixos/.ssh/id_ed25519
```

* The corresponding **public key must be on the target**.
* If using a **rescue ISO**, embed the key when building the ISO.
* If using a **cloud provider rescue environment**, ensure the key is present before boot.

---

## Step 5 — Go to Your Configuration Repo Root

This directory should contain the installation script `install.sh`:

```bash
cd org-nixos-config-public
```

---

## Step 6 — Run the Installer (Relay or Direct)

**Via relay:**

```bash
./install.sh -r -u <user_name> -H <new_host_name_of_target> -p <relay_port>
```

**Via IP/DNS (direct):**

```bash
./install.sh -u <user_name> -H <new_host_name_of_target> -s <ip_or_dns_name>
```

Show all options:

```bash
./install.sh
```

---

## Step 7 — Let the Installation Complete

The script will provision the machine.
No action needed here until it finishes.

---

## Step 8 — Post-install Actions

If successful, the script will:

1. Add a **new tunnel key** to `tunnels.json`.
2. Add **new encryption keys** to the secrets store.

**Final required action:**
Commit these changes to the `main` branch of `org-nixos-config-public` so the new machine links to the repo configuration.

---

## (Optional) Verify After Install

SSH to the new host (via relay or direct) and run:

```bash
nixos-version
systemctl status
```

Confirm expected services are active and the hostname matches `<new_host_name_of_target>`.

```

---
