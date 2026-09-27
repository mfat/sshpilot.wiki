# Welcome to SSH Pilot

**SSH Pilot** is a modern SSH and SFTP client for Linux and macOS. It is gives you a user-friendly graphical interface for managing your servers. SSH Profile is a terminal, a SSH config editor, and an SFTP file manager, with a lot of features.

> These docs describe the current SSH Pilot release. For release notes, see [GitHub Releases](https://github.com/mfat/sshpilot/releases).

<p align="center">
<img src="https://raw.githubusercontent.com/mfat/sshpilot/12106ced085fb249cf86fb060679a54cf82c7299/screenshots/main.webp" alt="SSH Pilot main window" width="90%" /><br/>
<em>Sidebar, terminal, and SFTP panes in one window</em>
</p>

---

## Why SSH Pilot? I can use SSH from the commandline!

SSH Pilot is designed to work with your existing SSH workflow, not replace it. It uses your ssh_config file as the authoritative source of truth, ensuring full compatibility with standard SSH tools. Edits made in SSH Pilot are written back to `~/.ssh/config`. Changes you make directly in the file are picked up by SSH Pilot's config watcher (you may need to wait a moment, or reconnect, for the sidebar to refresh).

Here is a practical example:

Imagine you manage several servers and already have them defined in your ~/.ssh/config file:

```
Host web-prod
    HostName 203.0.113.10
    User admin

Host db-prod
    HostName 203.0.113.20
    User postgres
```

SSH Pilot discovers these entries and displays them in its interface. If you later add a new host using your favorite text editor, SSH Pilot reloads the config and shows the new host. Likewise, if you change the username or hostname from within SSH Pilot, the corresponding entry in ~/.ssh/config is updated automatically.

This means you can seamlessly switch between SSH Pilot and the commandline, while benefiting from SSH Pilot's graphical management, organization, and productivity features. There is no separate database to maintain and no need to keep multiple configurations in sync—your existing SSH configuration remains the single source of truth.

---

## Features at a Glance

| Feature | What it does |
|---------|--------------|
| **SSH Config Integration** | Reads your existing `~/.ssh/config` automatically -- no re-entering servers |
| **Password/Passphrase autofill** | Secure askpass autofill from your credential vault ([Security](Security)) |
| **Tabbed Terminal** | Open multiple SSH sessions in tabs, just like a web browser |
| **Split View** | View multiple terminals side by side in a resizable grid |
| **SFTP File Manager** | Dual-pane file browser for drag-and-drop uploads and downloads |
| **SCP Transfers** | Legacy quick upload or download of individual files |
| **Key Management** | Generate SSH keys and copy them to servers (ssh-copy-id) |
| **Credential Storage** | Choose between libsecret, KeePass, Bitwarden, and pass |
| **Login Profiles** | Reusable authentication bundles (keys, passwords, agent settings) for connections and groups |
| **Docker Console** | Manage local or remote Docker/Podman containers |
| **Command Snippets** | Save and reuse frequently run commands |
| **Groups & Colors** | Organize servers into color-coded groups |
| **Keyboard Shortcuts** | Fully customizable shortcuts for power users |
| **Plugin System** | Extend SSH Pilot with new protocols and features |
| **Backup & Restore** | Export settings/secrets/keys locally or sync to Bitwarden/Vaultwarden |

---

## Where to Start

**New users -- start here:**

1. **[Installation](Installation)** -- Install SSH Pilot on your system
2. **[Quick Start](Quick-Start)** -- Make your first connection in under a minute
3. **[Keyboard Quick Reference](Keyboard-Quick-Reference)** -- The fastest way to get productive

**Explore more:**

- [Main Window](Main-Window) -- Layout, start page, and tabs
- [Sidebar](Sidebar) -- Full and Minimal connection list
- [Connections](Connections) -- Create, edit, and organize your servers
- [Login Profiles](Login-Profiles) -- Reusable authentication bundles for servers and groups
- [Commands & Port Knocking](Connection-Commands) -- Pre-connect hooks, port knocking, local & remote commands
- [Groups](Groups) -- Color-coded folders and nested groups
- [Terminal](Terminal) -- Tabs, split view, broadcast mode
- [File Manager](File-Manager) -- Browse and transfer files visually
- [Credentials](Credentials) -- Store passwords securely
- [Key Management](Key-Management) -- Generate and deploy SSH keys
- [Known Hosts](Known-Hosts) -- View and remove server host-key entries
- [Authorized Keys](Authorized-Keys) -- Edit local or remote authorized_keys
- [Keyboard Quick Reference](Keyboard-Quick-Reference) -- The fastest way to get productive
- [Omni-search](Omni-search) -- Find connections, commands, and actions
- [Snippets](Snippets) -- Save and run common commands
- [Keyboard Shortcuts](Keyboard-Shortcuts) -- Every shortcut at your fingertips
- [Plain Terminal Mode](Plain-Terminal-Mode) -- Hide the list for a wider terminal
- [Docker Console](Docker-Console) -- Manage local or remote containers
- [Protocols](Protocols) -- Telnet, Serial, Mosh, Docker exec, and Kubernetes
- [Security](Security) -- Why storage and autofill are designed to be safe
- [Bitwarden & Vaultwarden](Bitwarden) -- Cloud credentials and backup sync
- [Settings](Settings) -- Customize SSH Pilot to your liking
- [Isolated Mode](Isolated-Mode) -- Keep SSH Pilot separate from `~/.ssh`
- [Backup](Backup) -- Save and restore your settings
- [Plugins](Plugins) -- Extend SSH Pilot with add-ons
- [FAQ](FAQ) -- Common questions, short answers
- [Troubleshooting](Troubleshooting) -- Solutions to common problems

---

## System Requirements

| Platform | Minimum Version |
|----------|-----------------|
| Ubuntu | 24.04 (Noble) |
| Debian | 13 (Trixie) |
| Linux Mint | 22 |
| Fedora | 43 |
| RHEL / CentOS Stream | 10 |
| Arch Linux | Rolling |
| macOS | 14 (Sonoma) |

On other Linux distributions, install the [Flatpak version](Installation#flatpak) -- it works everywhere Flatpak does.

---

## Get Involved

- **Bug Reports**: [GitHub Issues](https://github.com/mfat/sshpilot/issues)
- **Telegram Channel**: [t.me/sshpilot](https://t.me/sshpilot)
- **Source Code**: [github.com/mfat/sshpilot](https://github.com/mfat/sshpilot)
- **Support Development**: [Ko-fi](https://ko-fi.com/newmfat)
