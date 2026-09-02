# Authorized Keys

SSH Pilot includes an **Authorized Keys** editor for OpenSSH `authorized_keys` files — both on **this computer** (local) and on a **remote server**. Use it to review installed public keys, add or remove entries, and edit advanced OpenSSH options without hand-editing the file in a terminal.

The same window is used for local and remote; only the target and how you open it differ.

---

## Local vs Remote

| | Local | Remote |
|-|-------|--------|
| **Title** | **Authorized keys — this computer** | **Authorized keys — user@host** |
| **File** | Your local `authorized_keys` (normally `~/.ssh/authorized_keys`) | The remote user’s `~/.ssh/authorized_keys` |
| **Transport** | Daemon local file access | Over the SSH/SFTP connection to that host |
| **Open from** | Application menu / Omni-search / start page | Connection right-click menu |

---

## Opening the Editor

### Local authorized_keys

| Method | How |
|--------|-----|
| Application menu | Hamburger (Linux) or **File** (macOS) → **SSH** → **Manage Local authorized_keys…** |
| Omni-search | `Shift+Shift`, type `authorized keys` |
| Start page | **Authorized keys** tool link (when shown) |

### Remote authorized_keys

1. Right-click an SSH connection in the sidebar
2. Select **Manage authorized_keys…**

Requires a connection that supports key deployment / file access. SSH Pilot connects as needed to load and save the remote file.

---

## Window Overview

Header actions:

| Control | What it does |
|---------|----------------|
| **Add key** (＋ menu) | **Add from local keys…** or **Paste public key…** |
| **Reload** | Reload the file (tooltip may say “Reload from server”; for local it reloads this computer’s file) |
| **Open raw editor…** | Edit the raw `authorized_keys` text |
| **Save** | Write pending changes (`Ctrl+S` / `Cmd+S`) |

The status line shows load/save progress (for example “Loaded N entries”).

Each list row shows:

- Comment (or “(no comment)”)
- Key type, SHA256 fingerprint, and a short options summary
- **Edit entry** and **Delete entry** buttons

---

## Adding a Key

### From local keys

1. Open the **Add key** menu → **Add from local keys…**
2. Pick a local private key whose **public** counterpart should be installed
3. Confirm **Add**

SSH Pilot reads the matching `.pub` material and appends an entry.

### Paste a public key

1. **Add key** → **Paste public key…**
2. Paste a single OpenSSH public key line
3. Confirm **Add**

Invalid paste input is rejected with a toast instead of corrupting the file.

---

## Editing an Entry

Click **Edit entry** on a row. You can change:

### Key metadata
- **Comment**
- Key type / fingerprint (informational)

### Restrictions
- **Apply ‘restrict’** — when on, forwardings / PTY / user-rc are denied unless re-enabled below
- **cert-authority** — treat the entry as a CA for user certificates
- Allow / disable: PTY, agent forwarding, port forwarding, `~/.ssh/rc`, X11 forwarding

### Source / identity
- **from=** — client address patterns (e.g. `10.0.0.0/8,!10.0.0.5`)
- **principals=** — comma-separated certificate principals

### Command, environment, expiry
- Forced **command=**
- **expiry-time**
- **environment=** lines (often ignored unless `sshd` allows `PermitUserEnvironment`)

### Tunneling
- **permitopen=** / **permitlisten=**
- **tunnel=**

### FIDO (when relevant)
- **verify-required** / **no-touch-required**

Save the entry dialog, then click **Save** on the main window to write the file.

---

## Deleting an Entry

1. Click **Delete entry** on the row
2. Confirm **Delete**
3. Click **Save** on the main window

Closing with unsaved changes prompts you to discard or cancel.

---

## Local vs Copy Key to Server

| Goal | Use |
|------|-----|
| Install *your* public key on a remote host quickly | [Key Management](Key-Management) → **Copy Key to Server** |
| Inspect, restrict, or surgically edit `authorized_keys` (local or remote) | This **Authorized Keys** editor |
| Manage keys that unlock *your* machine for others | **Manage Local authorized_keys…** |

---

## Tips

- Prefer comments that identify the device or person (`laptop-mahdi`, `ci-deploy`) so rows stay readable
- Use **from=** and **restrict** / forced **command=** for break-glass or automation keys
- After editing a remote file, test a new SSH session before closing your only working login
- Host key problems (“Host key verification failed”) are handled in [Known Hosts](Known-Hosts), not here

---

## Next Steps

- [Known Hosts](Known-Hosts) -- View and remove server host-key entries
- [Key Management](Key-Management) -- Generate keys and ssh-copy-id
- [Connections](Connections) -- Per-connection authentication
- [Security](Security) -- How secrets and prompts are handled
- [Troubleshooting](Troubleshooting) -- Common SSH problems
