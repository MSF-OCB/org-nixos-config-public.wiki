# NixOS Installation using `nixos-anywhere` (Step-by-Step)

**⚠️ Caution:**
This installation will **format and delete all data** from the target machine disk.
Use only for a new machine installation or when you don’t care about the existing data.

---

## Assumptions & Requirements

<details>
<summary><strong>View assumptions</strong></summary>

* The target must be running **x86-64 Linux with kexec support** and you must be able to SSH into the machine as root.
* One way to do this is to boot using the [[NixOS installer ISO image](https://github.com/MSF-OCB/org-nixos-config-public/wiki/Build-ISO)](https://github.com/MSF-OCB/org-nixos-config-public/wiki/Build-ISO).

</details>

<details>
<summary><strong>View installation machine requirements</strong></summary>

* Any machine with **Nix** installed (e.g., NixOS).
* Able to build nix derivations for the target platform (or use `--build-on-remote`).

</details>

---

## Quick Start (Checklist)

* [ ] Boot target from NixOS ISO
* [ ] Identify target disk(s)
* [ ] Set `disko.diskDevice` in `<host>.nix` (and Data disk if Azure)
* [ ] Start `ssh-agent` & add your private key
* [ ] Open repo root (contains `install.sh`)
* [ ] Run `install.sh` (relay or direct)
* [ ] Commit generated tunnel + secrets changes

---

## Step-by-Step

<details open>
<summary><strong>Step 1 — Boot the target from [NixOS ISO](https://github.com/MSF-OCB/org-nixos-config-public/wiki/Build-ISO)</strong></summary>

1. Boot the target machine using the latest [NixOS ISO](https://github.com/MSF-OCB/org-nixos-config-public/wiki/Build-ISO).
2. Ensure you can SSH into the target from your installation machine.

</details>

<details>
<summary><strong>Step 2 — Identify the disk(s)</strong></summary>

SSH into the target and list disks by ID:

```bash
ls -al /dev/disk/by-id
```

**Azure note:** OS disk and Data disk are **separate**; you’ll partition each accordingly.

</details>

<details>
<summary><strong>Step 3 — Configure <code>disko.diskDevice</code> in &lt;host&gt;.nix</strong></summary>

Set the target disk in your host definition:

```nix
disko.diskDevice = "/dev/disk/by-id/<disk-id>";
```

**Azure with separate Data disk:** also define the Data disk partition configuration in the host’s disko config.

</details>

<details>
<summary><strong>Step 4 — Start ssh-agent and add your key</strong></summary>

On the **installation machine**:

```bash
eval $(ssh-agent)
ssh-add /home/nixos/.ssh/id_ed25519
```

* The corresponding **public key must be on the target**.
* If using a **rescue ISO**, embed the key when building the ISO.
* If using a **cloud provider rescue environment**, ensure the key is present before boot.

</details>

<details>
<summary><strong>Step 5 — Go to your configuration repo root</strong></summary>

This directory should contain the installation script `install.sh`:

```bash
cd org-nixos-config-public
```

</details>

<details>
<summary><strong>Step 6 — Run the installer (relay or direct)</strong></summary>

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

</details>

<details>
<summary><strong>Step 7 — Let the installation complete</strong></summary>

The script will provision the machine. No action needed here until it finishes.

</details>

<details>
<summary><strong>Step 8 — Post-install actions</strong></summary>

If successful, the script will:

1. Add a **new tunnel key** to `tunnels.json`.
2. Add **new encryption keys** to the secrets store.

**Final required action:**
Commit these changes to the `main` branch of `org-nixos-config-public` so the new machine links to the repo configuration.

</details>

---

## (Optional) Verify After Install

<details>
<summary><strong>Basic health checks</strong></summary>

SSH to the new host (via relay or direct) and run:

```bash
nixos-version
systemctl status
```

Confirm expected services are active and the hostname matches `<new_host_name_of_target>`.

</details>

---