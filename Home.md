# Welcome to the SSH Pilot Documentation

**SSH Pilot** is a modern, user-friendly SSH and SFTP client designed for Linux and macOS. It acts as an advanced connection manager with an integrated tabbed interface, split view, SFTP dual-pane file manager, Docker manager, and much more.

Whether you're managing a single Raspberry Pi at home or hundreds of production servers across multiple cloud providers, SSH Pilot provides a beautiful GUI without compromising on the power of the native Unix `ssh` protocol.

---

## 🌟 Why use SSH Pilot?

Most graphical SSH clients ship their own outdated SSH implementations, meaning they break when you try to use advanced features like `ProxyJump`, hardware security keys (FIDO2/YubiKey), or complex `~/.ssh/config` directives.

**SSH Pilot is different.** It wraps your system's native OpenSSH client in a GTK4 interface. If you can do it in the terminal, you can do it in SSH Pilot—but with the added benefits of point-and-click file management, saved passwords, and visual tab organization.

---

## 🚀 Key Features at a Glance

- **Zero Setup Required**: Instantly reads and respects your existing `~/.ssh/config`.
- **Modern Interface**: Tabbed terminals, horizontal/vertical split views, and fully customizable keyboard shortcuts.
- **Visual File Management**: Built-in dual-pane SFTP file manager. Just drag and drop to upload.
- **Docker Manager**: Start, stop, and view logs of remote Docker containers securely over your SSH tunnel.
- **Seamless Credentials**: Integrates directly with `libsecret`, `KeePass`, `Bitwarden`, and `pass` to automatically unlock your servers and keys.
- **Cloud Sync**: Backup and restore your app settings and snippets securely to Bitwarden/Vaultwarden.
- **Extensible**: Add new UI tabs or protocol backends using the Python Plugin SDK.
- **AI Ready**: Ships with Model Context Protocol (MCP) servers, allowing AI coding agents to interact with your environments securely.

---

## 📚 Where to Start

If you are new here, follow the links below to get up to speed:

1. **[Getting Started](Getting-Started)**: Learn how to install SSH Pilot on your OS.
2. **[Interface & Navigation](Interface-&-Navigation)**: Master the UI and essential keyboard shortcuts.
3. **[Connecting & Credentials](Connecting-&-Credentials)**: See how SSH Pilot manages passwords and keys.
4. **[FAQ & Troubleshooting](FAQ-&-Troubleshooting)**: Find solutions to common problems.
