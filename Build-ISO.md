# Build a new NixOS Rescue ISO

### 1. Create an SSH Key Pair
- Generate an **ED25519** SSH key pair.  
- Save the private key somewhere safe — you’ll need it to create a rescue ISO from the repo.  
- Add the **public key** to the repository at:  
```

org-nixos-config-public/org-config/json/tunnels.d/tunnels.json

````

This allows the rescue ISO to connect to any SSH relay you might have.

⚠️ **Note:** You only need to add the Rescue-ISO public key to your repository once. After that, the same key can be reused. For safekeeping, it’s recommended to store the key in a password manager such as KeePass or Bitwarden.

---

### 2. Transfer the Private Key
- Move the private key to a secure/restricted directory in your NixOS development environment.  
- Replace the placeholders `<private_key_file_directory>` and `<private_key_name>` with your actual directory path and key filename in the following commands:

```bash
git clone git@github.com:MSF-OCB/ocb-nixos-config-public.git ocb-nixos-config-public
cd ocb-nixos-config-public
nix shell '.#devShells.x86_64-linux.default'
./scripts/build_iso.sh <private_key_file_directory>/<private_key_name>
````

---

### 3. Build and Locate the ISO

* The script **`build_iso.sh`** will:

  * Generate the NixOS configuration for the special host `rescue-iso`.
  * Build the ISO image.
  * Print the path to the generated ISO file if successful.
    Example output:

    ```
    rescue-nixos-23.05.20230718.08700de.1f8232a-x86_64-linux.iso
    ```

    (saved in the base directory `ocb-nixos-config-public`).

⚠️ **Security Note:** It is best practice to securely delete any copy of the private key once it is no longer needed.

---

### 4. Boot with the Rescue ISO

* You can now use the generated **rescue ISO** to boot any system you wish to install NixOS on.

