# Welcome to SSH Pilot

**SSH Pilot** is a modern SSH and SFTP client for Linux, macOS and Windows. It gives you a user-friendly graphical interface for managing your servers: a terminal, an SSH configuration editor, an SFTP file manager and a server dashboard in one window.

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
| **Advanced Configuration** | Every Host and Match block, as OpenSSH reads it: what each host really gets and which line wins |
| **Password/Passphrase autofill** | Secure askpass autofill from your credential vault ([Security](Security)) |
| **Tabbed Terminal** | Open multiple SSH sessions in tabs, just like a web browser |
| **Split View** | View multiple terminals side by side in a resizable grid |
| **SFTP File Manager** | Two-pane file browser: upload, download, or copy straight between two servers, with background transfers |
| **Dashboard** | Live CPU, memory, disk, network and service status of a server |
| **Remote Desktop (RDP)** | Windows and xrdp desktops in a tab, through FreeRDP 3 |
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

- [Main Window](Main-Window) -- The rail, start page, and tabs
- [Sidebar](Sidebar) -- The connection list and its settings
- [Connections](Connections) -- Create, edit, and organize your servers
- [Advanced Configuration](Advanced-Configuration) -- Host patterns, Match blocks and the effective configuration
- [Configuration Precedence](Configuration-Precedence) -- Which value wins when an option is set in several places
- [Login Profiles](Login-Profiles) -- Reusable authentication bundles for servers and groups
- [Commands & Port Knocking](Connection-Commands) -- Pre-connect hooks, port knocking, local & remote commands
- [Groups](Groups) -- Color-coded folders and nested groups
- [Terminal](Terminal) -- Tabs, split view, broadcast mode
- [File Manager](File-Manager) -- Browse and transfer files visually
- [Dashboard](Dashboard) -- Live status of a server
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
- [Protocols](Protocols) -- RDP, Telnet, Serial, Mosh, Docker exec, and Kubernetes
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
| Windows | 10 (1809) or 11, 64-bit |

On other Linux distributions, install the [Flatpak](Installation#flatpak-all-linux-distributions) or the [AppImage](Installation#appimage-any-linux-distribution-x86-64).

---

## Get Involved

- **Bug Reports**: [GitHub Issues](https://github.com/mfat/sshpilot/issues)
- **Telegram Channel**: [t.me/sshpilot](https://t.me/sshpilot)
- **Source Code**: [github.com/mfat/sshpilot](https://github.com/mfat/sshpilot)
- **Support Development**: [Ko-fi](https://ko-fi.com/newmfat)
