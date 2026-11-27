# Login Profiles

A **Login Profile** is a named, reusable bundle of authentication and identity settings that can be shared across multiple SSH connections and groups.

Instead of re-entering the same username, private keys, agent options, login password, and sudo password on every server you manage, you create a login profile once and link it to as many connections as you like. When you update the profile — such as rotating an SSH key or changing a password — every linked connection updates automatically.

---

## Why Use Login Profiles?

- **Centralized management:** Update your credentials, keys, or agent options in one place.
- **Group inheritance:** Assign a profile to a group, and every server in that group inherits the authentication settings automatically.
- **Native OpenSSH compatibility:** SSH Pilot renders the effective profile options directly into each host's block in `~/.ssh/config`, so your command-line `ssh` continues to work seamlessly without the GUI running.
- **Secure secrets:** Login and sudo passwords are saved once in your configured credential vault (libsecret, KeePass, Bitwarden, or `pass`) and shared securely across all linked connections.
- **Safe external edits:** If you edit a connection's configuration in an external editor, SSH Pilot automatically detects the change and detaches the profile so your custom edits are never overwritten.

---

## What a Login Profile Contains

| Category | Setting | Description |
|---|---|---|
| **Profile** | **Name** | Friendly name (e.g. `Production Admin`, `AWS DevOps`, `Homelab`) |
| | **Username** | The default remote username (e.g. `ubuntu`, `admin`, `root`) |
| **Authentication** | **Authentication methods** | Which login methods to try and in what order (keys, keyboard-interactive, password, Kerberos, host-based), the same list as in the [connection editor](Connections#authentication). **Reset** leaves the order to each linked connection. |
| **Keys & Certificates** | **Identity files** | One or more private keys with per-key passphrase support, reordering, and key chooser |
| | **Certificates** | OpenSSH certificate files to present alongside keys |
| **Key handling** | **Only offer listed identities** | `IdentitiesOnly` |
| | **Add keys to agent** | Maps to OpenSSH `AddKeysToAgent` (`Default`, `Yes`, `No`, `Ask`, `Confirm`) |
| | **Forward agent** | Forward your local SSH agent to the remote host, with an optional **Agent socket to forward** |
| **Agent & Hardware** | **IdentityAgent** | Path or socket for SSH agent (e.g. system agent, 1Password, or custom path) |
| | **PKCS#11 provider** | Shared library path for smart cards / YubiKey hardware tokens |
| | **FIDO security key provider** | Library path for FIDO2/U2F security tokens |
| **Routing** | **Proxy command** | A `ProxyCommand` shared by the profile's connections |
| **Secrets** | **Login password** | Saved securely in your credential vault for automatic askpass login |
| | **Sudo password** | Saved securely in your credential vault for privileged SFTP and root operations |
| **Extra SSH options** | **Directives** | Additional custom `ssh_config` directives (one per line, e.g. `ServerAliveInterval 30`) |

---

## Managing Login Profiles

To open the Login Profiles management window:

1. Open the **application menu** (hamburger menu on Linux, **Tools** menu on macOS)
2. Select **Login Profiles**

You can also search for **Login Profiles** in [Omni-search](Omni-search) (`Shift+Shift`).

<p align="center">
<em>The Login Profiles window displays all saved profiles, showing their username, keys, and how many connections and groups currently use each profile.</em>
</p>

### Creating a Profile

1. In the **Login Profiles** window, click the **+** (Add) button in the header bar
2. Give the profile a **Name** and enter a **Username**
3. Set up authentication as in the connection editor: tick and order the **authentication methods**, add **identity files** with the key chooser (which lists keys under `~/.ssh` and in your agent, or lets you browse), and enter a **login password** if the profile's servers use one.
4. Optionally enter a **Sudo password** if you need privileged SFTP file operations on servers using this profile.
5. Add any extra SSH directives if needed.
6. Click **Save**.

### Editing a Profile

1. Click any profile row in the **Login Profiles** window.
2. Modify the settings.
   - To replace a stored login or sudo password, type the new password into the field.
   - To delete a stored password, toggle **Remove stored login password** or **Remove stored sudo password**.
3. Click **Save**.

All connections and groups linked to this profile will be updated immediately.

A profile only applies the settings it actually sets; anything you leave empty stays as each connection has it. If an edit makes the profile set something that linked connections had set themselves, SSH Pilot asks once, listing what will be replaced on how many connections. The profile wins. A connection that needs to be different should use **Don't use a profile**.

### Deleting a Profile

When you delete a profile that is currently in use:

1. Click the **Delete** (trash icon) button on the profile row.
2. SSH Pilot displays an interactive reassignment dialog showing every connection and group that currently uses the profile.
3. For each affected item (or for all of them at once), choose:
   - **Another profile** to switch them to, or
   - **Detach**: Detached connections retain their current settings in `~/.ssh/config` as standalone configurations, so nothing breaks.
4. Confirm the deletion.

---

## Assigning a Profile to Connections

There are three ways to link connections to a login profile:

### 1. In the Connection Editor

When creating or editing a single connection:

1. Open **Edit Connection** (or `Ctrl+Shift+N` for a new connection).
2. On the **Authentication** page:
   - In the **Profile** dropdown, choose:
     - **Don't use a profile** — Server uses standalone authentication settings.
     - **Inherit from group** — Inherits the profile set on its parent group (if one is configured).
     - Select an existing profile from the list.
3. Alternatively, on the **Connection** (General) tab, click the **people icon** button beside the **Username** field to quickly pick a login profile.
4. When a profile is linked:
   - The username field reflects the profile's username and becomes locked (if the profile sets one).
   - The settings the profile sets (authentication methods, keys, agent options and so on) are locked. Settings the profile leaves empty stay editable.
   - A **Manage profiles** button (people icon) next to the picker lets you open the profile editor directly if you need to create or edit a profile without closing the connection dialog.
5. Click **Save** to commit your changes.

> **Tip:** If you switch back to **Don't use a profile**, the username you originally had is restored and the authentication fields are unlocked for custom editing.

### 2. Batch Assignment (Multi-Select)

To assign a profile to multiple servers at once:

1. Select multiple connections in the sidebar using `Ctrl+click` (or `Cmd+click` on macOS), or `Shift+click` for a range.
2. Right-click any selected connection and choose **Assign Login Profile…**.
3. Choose the profile to apply.
4. A preview dialog shows a clear summary of which settings will change across the selected hosts before anything is saved.
5. Click **Apply**.

---

## Group Profiles & Inheritance

You can assign a login profile to an entire group so that every server in that group automatically uses the same authentication settings.

### Setting a Group Profile

1. Right-click any group header in the sidebar.
2. Select **Set Login Profile…**.
3. Pick a profile from the dropdown.
4. A dialog lists all member connections in the group:
   - Connections that currently inherit or have no explicit profile are selected by default.
   - Connections that have an **explicitly assigned profile** remain unchecked by default so you don't accidentally override intentional customizations (you can check them if you want to overwrite).
5. Click **Save**.

### Inheritance Rules

- **Precedence:** An explicit profile assigned to a connection always wins over a group profile.
- **Nested groups:** Connections in subgroups inherit their parent group's profile unless the subgroup has its own profile assigned.
- **Primary group:** If a connection belongs to multiple groups, it inherits from its primary (first) group.
- **Unlinking:** If a group profile is removed, member connections that were inheriting it remain intact with their existing settings preserved.

---

## OpenSSH Compatibility & Drift Detection

SSH Pilot is designed around your `~/.ssh/config` as the source of truth:

### Direct Config Rendering

(How profile lines combine with the rest of your configuration: [Configuration Precedence](Configuration-Precedence).)

When you assign a login profile to a connection, SSH Pilot compiles the effective profile options (such as `User`, `IdentityFile`, `IdentitiesOnly`, `PKCS11Provider`, and extra directives) directly into the connection's `Host` block in `~/.ssh/config`. 

This means:
- Standard `ssh <hostname>` from your terminal continues to work without needing SSH Pilot open.
- Scripts, Git commands, and other tools that rely on OpenSSH will use the exact same authentication options.

### Drift Detection (External Edits)
If you open `~/.ssh/config` in a text editor (like `vim`, `nano`, or VS Code) and manually edit authentication settings on a server that was linked to a login profile:

1. SSH Pilot's config watcher detects that the file on disk no longer matches the profile's rendered directives.
2. Rather than overwriting your manual edits, SSH Pilot **automatically detaches** the connection from the profile.
3. Your manual edits are preserved exactly as you typed them.
4. A toast notification informs you that the connection was detached due to external changes.

---

## Passwords and Privileged Operations

### Shared Vault Storage
Login profiles integrate with SSH Pilot's credential manager:
- Passwords are encrypted and stored in your active credential backend (system keyring/libsecret, KeePass, Bitwarden, or `pass`).
- Storing a password on a profile stores it under a single vault entry, eliminating duplicate passwords across dozens of servers.

### Sudo Passwords for SFTP & Admin Tools
Many servers require `sudo` for administrative file access or Docker management:
- A profile can store both a standard **Login password** and a **Sudo password**.
- When performing privileged SFTP file operations (e.g. editing `/etc/` files as root) or remote commands, SSH Pilot automatically checks the linked profile's sudo password before prompting or checking per-host credentials.
- If a profile's sudo password fails, it is not erased from your vault, ensuring other servers using the same profile are not disrupted.

---

## Backup & Restore

- **Full backup inclusion:** Login profiles and group profile assignments are automatically included in local backup archives and Bitwarden/Vaultwarden configuration backups.
- **Secrets backup:** Profile passwords and passphrases are exported whenever you include **Passwords and passphrases** in your backup.
- **Order of restore:** When restoring a backup, SSH Pilot imports login profiles *before* restoring connections, ensuring all linked servers find their corresponding profiles immediately.

---

## Tips & Best Practices

> **Tip:** Create profiles by role or provider (for example, `AWS EC2`, `Hetzner Cloud`, `Homelab Raspberry Pi`, `Client X`). When you need to rotate a private key or update a default user, you only have to do it once.

> **Tip:** Use **Groups** for logical server clusters and assign the profile to the group. Any new server you drag into that group will immediately inherit the group's profile.

> **Tip:** Need a one-off difference on a specific server? You can explicitly assign a different profile to that server, or detach it from the group profile by selecting **Don't use a profile** in its connection editor.

---

## Next Steps

- [Connections](Connections) — Creating and configuring individual servers
- [Groups](Groups) — Organizing servers into folders and hierarchies
- [Credentials](Credentials) — Choosing and configuring credential vaults
- [Key Management](Key-Management) — Generating and deploying SSH keys
- [Security](Security) — Understanding how secrets and askpass are protected
- [Backup](Backup) — Saving and exporting your profiles and settings
