# Welcome to SSH Pilot

**SSH Pilot** is a modern SSH and SFTP client for Linux and macOS. It gives you a beautiful graphical interface for managing your servers while using your system's native OpenSSH under the hood -- so every advanced SSH feature just works.

<p align="center">
<img src="https://raw.githubusercontent.com/mfat/sshpilot/main/screenshots/main-window.png" alt="SSH Pilot main window" width="90%" /><br/>
<em>Sidebar, terminal, and SFTP panes in one window</em>
</p>

---

## Why SSH Pilot?

Most graphical SSH clients ship their own outdated SSH implementations, meaning they break when you try to use advanced features like `ProxyJump`, hardware security keys (FIDO2/YubiKey), or complex `~/.ssh/config` rules.

**SSH Pilot is different.** It wraps your system's native OpenSSH client in a modern GTK4 interface. If you can do it in the terminal, you can do it in SSH Pilot -- but with the added benefits of point-and-click file management, saved passwords, and visual tab organization.

---

## Features at a Glance

| Feature | What it does |
|---------|--------------|
| **SSH Config Integration** | Reads your existing `~/.ssh/config` automatically -- no re-entering servers |
| **Tabbed Terminal** | Open multiple SSH sessions in tabs, just like a web browser |
| **Split View** | View multiple terminals side by side in a resizable grid |
| **SFTP File Manager** | Dual-pane file browser for drag-and-drop uploads and downloads |
| **SCP Transfers** | Quick upload or download of individual files |
| **Key Management** | Generate SSH keys and copy them to servers (ssh-copy-id) |
| **Credential Storage** | Integrates with libsecret, KeePass, Bitwarden, and pass |
| **Docker Manager** | Manage remote Docker containers over SSH |
| **Command Snippets** | Save and reuse frequently run commands |
| **Groups & Colors** | Organize servers into color-coded groups |
| **Keyboard Shortcuts** | Fully customizable shortcuts for power users |
| **Plugin System** | Extend SSH Pilot with new protocols and features |
| **Backup & Sync** | Export settings locally or sync to Bitwarden/Vaultwarden |

---

## Where to Start

**New users -- start here:**

1. **[Installation](Installation)** -- Install SSH Pilot on your system
2. **[Quick Start](Quick-Start)** -- Make your first connection in under a minute
3. **[Main Window](Main-Window)** -- Learn your way around the interface

**Explore more:**

- [Connections](Connections) -- Create, edit, and organize your servers
- [Terminal](Terminal) -- Tabs, split view, broadcast mode
- [File Manager](File-Manager) -- Browse and transfer files visually
- [Key Management](Key-Management) -- Generate and deploy SSH keys
- [Credentials](Credentials) -- Store passwords securely
- [Docker](Docker) -- Manage containers over SSH
- [Snippets](Snippets) -- Save and run common commands
- [Keyboard Shortcuts](Keyboard-Shortcuts) -- Every shortcut at your fingertips
- [Preferences](Preferences) -- Customize SSH Pilot to your liking
- [Backup](Backup) -- Save and restore your settings
- [Plugins](Plugins) -- Extend SSH Pilot with add-ons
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
