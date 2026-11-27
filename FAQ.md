# FAQ

Short answers to common questions. For deeper guides, follow the links. For failure fixes, see [Troubleshooting](Troubleshooting).

---

## General

**Why use a GUI for SSH?**  
Because it’s convenient to see and manage all your servers from one clean, unified interface. No more memorizing aliases or long commands—click, connect, done.

**What is SSH Pilot?**  
SSH Pilot is a modern, lightweight SSH connection manager for Linux, macOS and Windows that includes an integrated terminal and productivity features such as tabbed sessions, SFTP file management, connection grouping, broadcast commands, port forwarding, SCP transfers, keypair workflows, theming, and SSH config integration.

**I don’t want a third-party app touching my SSH config!**  
Turn on **Isolated Mode**. SSH Pilot then uses its own SSH config, known_hosts, and keys under the app config directory, and leaves your `~/.ssh/config` intact. See [Isolated Mode](Isolated-Mode).

**Which operating systems and packages are supported?**  
Pre-built packages are available for Debian/Ubuntu (PPA/DEB), Fedora/RHEL/CentOS Stream (COPR/RPM), Flatpak, AppImage, Arch Linux (AUR), macOS (Homebrew and DMG for Apple Silicon and Intel), and Windows 10/11 (installer, and a portable zip). See [Installation](Installation).

---

## Installation & Startup

**How do I install the Flatpak build?**  
```bash
flatpak install flathub io.github.mfat.sshpilot
```
Or install from [Flathub](https://flathub.org/en/apps/io.github.mfat.sshpilot). See [Installation](Installation#flatpak-all-linux-distributions).

**Can the Flatpak use IdentityFile keys outside `~/.ssh`?**  
No — not by default. The Flatpak sandbox only grants access to `~/.ssh`, so an `IdentityFile` (or key picker path) outside that directory is not readable by the app or by OpenSSH inside the sandbox. Keep keys under `~/.ssh`, or grant extra filesystem access with [Flatseal](https://flathub.org/apps/com.github.tchx84.Flatseal) / `flatpak override` (for example `--filesystem=home` or a specific directory). Native packages (DEB, RPM, AUR, etc.) do not have this restriction.

**How do I install packages on Debian/Ubuntu or Fedora-based systems?**  
Use the PPA (Ubuntu) or COPR (Fedora/RHEL), or download packages from [Releases](https://github.com/mfat/sshpilot/releases/). Details: [Installation](Installation).

**How do I run SSH Pilot from source?**  
Install dependencies for your distro, then launch from a checkout (for example `python3 run.py`). Append `--verbose` for detailed logging. See the project’s [running from source](https://github.com/mfat/sshpilot/blob/main/docs/running-from-source.md) docs.

---

## Working with Connections

**How do I open or search for connections using the keyboard?**  
- `Ctrl+Shift+N` / `Cmd+N` — new connection  
- `Ctrl+F` / `Cmd+F` — search the sidebar  
- `Enter` — connect to the selected host  
- `Ctrl+Enter` / `Cmd+Enter` or middle-click — force a new tab  
- Double-tap `Shift` — [Omni-search](Omni-search)  

More: [Keyboard Quick Reference](Keyboard-Quick-Reference).

**How do I manage tabs with the keyboard?**  
Next/previous tab: `Ctrl+Page Down` / `Ctrl+Page Up`. Close tab: `Ctrl+Shift+W` / `Cmd+Shift+W`. Tab overview: `Ctrl+Shift+Tab`. Toggle sidebar: `F9` or `Cmd+B`. See [Keyboard Shortcuts](Keyboard-Shortcuts).

**Can I organize servers into groups?**  
Yes. Create groups from the sidebar, drag connections onto a group, or use **Move to Group** / **Copy to Group** from the right-click menu. See [Groups](Groups).

**Does SSH Pilot load my existing `~/.ssh/config` entries?**  
Yes, in default mode. Connectable `Host` entries appear in the sidebar. Wildcard / pattern-only hosts are treated as config rules, not as servers to click. See [Connections](Connections).

**How can I import my SSH config in Flatpak or Isolated Mode?**  
Open the application menu → **SSH Config Editor**, then paste or edit the config SSH Pilot uses in that mode. Changes apply to that mode’s config, not necessarily your system `~/.ssh/config`.

**Will edits in SSH Pilot change my `~/.ssh/config`?**  
In default mode, yes — that keeps the CLI and the app in sync. Use [Isolated Mode](Isolated-Mode) if you want them separate.

---

## Terminal & File Management

**What terminal features are available?**  
Local terminals, split view, broadcast mode, find, zoom, copy/paste (including optional copy-on-select and paste-on-right-click). See [Terminal](Terminal).

**How do I get a plain / full-width terminal?**  
Hide the sidebar with `F9` / `Cmd+B`, or turn on **Settings → Sidebar → Hide Sidebar When a Terminal Tab Opens**. **Settings → General → Layout → Terminal Only** does it in one click. See [Plain Terminal Mode](Plain-Terminal-Mode).

**How do I work with remote files?**  
Use the two-pane SFTP [File Manager](File-Manager), which can also copy directly between two servers (`Ctrl+Shift+O` / `Cmd+Shift+O`, or **Manage Files**). Legacy SCP is still available for quick one-off transfers. On Linux you can also open a host in your system file manager when supported.

---

## Key Management & Authentication

**How do I generate a new SSH key from the app?**  
Open **Copy Key to Server** (`Ctrl+Shift+K` / `Cmd+Shift+K`), choose **Generate new key**, pick `ed25519` or `rsa` (3072-bit), optionally encrypt with a passphrase, then **OK**. See [Key Management](Key-Management).

**Will existing keys show up in the key picker?**  
Yes. Keys with matching `.pub` files under your SSH directory are discovered and listed.

**How do I copy a key to a remote server?**  
Select a server and use **Copy Key to Server** (toolbar or `Ctrl+Shift+K` / `Cmd+Shift+K`). You can reuse an existing key or generate one first.

**How do I manage authorized_keys?**  
Local: application menu → **Manage Local authorized_keys…**. Remote: right-click a connection → **Manage authorized_keys…**. See [Authorized Keys](Authorized-Keys).

**I'm still being prompted for a passphrase even though it's saved!**  
If your SSH config disables the agent, or **BatchMode** is on, OpenSSH may keep prompting. Prefer loading keys into `ssh-agent` (**Add keys to agent** on the connection), or adjust those options. See [Credentials](Credentials) and [Key Management](Key-Management).

**My private key isn't being used for authentication!**  
Non-default key names often need to be selected explicitly in the connection editor (Authentication), rather than relying on automatic discovery.

**Host key verification failed — what now?**  
Remove the old fingerprint in the [Known Hosts](Known-Hosts) editor, save, reconnect, and accept the new key.

**Can I reuse the same login credentials and keys across multiple servers?**  
Yes. Use **Login Profiles** (application menu → **Login Profiles**). You can define a reusable bundle with your username, private keys, agent options, login password, and sudo password, then assign it to individual connections or entire groups. See [Login Profiles](Login-Profiles).

**What happens if I edit a server's config in my terminal after assigning a login profile?**  
SSH Pilot includes automatic drift detection. If you edit a host block in `~/.ssh/config` using an external editor so that its authentication settings differ from its profile, SSH Pilot safely detaches the connection and preserves your edits. See [Login Profiles](Login-Profiles#drift-detection-external-edits).

---

## Security & Privacy

**Does it store passwords or passphrases in plain text?**  
No. Secrets go into a credential backend (system keyring / libsecret, KeePass, Bitwarden/Vaultwarden, or `pass`). See [Security](Security) and [Credentials](Credentials).

**How does SSH Pilot protect my credentials?**  
Connect-time secrets are supplied to OpenSSH through askpass — not typed into the terminal stream or written into preference files as plaintext. See [Security](Security).

**Is the application open source?**  
Yes. SSH Pilot is free software under the GPL v3 license.

**Where can I find askpass debug logs?**  
`sshpilot-askpass.log` under `$XDG_RUNTIME_DIR` (or `SSHPILOT_ASKPASS_LOG_DIR` if set). You can also run `sshpilot --verbose` and look for `ASKPASS:` lines. See [Troubleshooting](Troubleshooting#connection-issues).

---

## Customization & Appearance

**Can I adjust the interface to my preferences?**  
Yes — themes, accent color, terminal fonts/schemes, sidebar Full vs Compact, Cards vs Flat rows, group color styles, and what the sidebar shows. See [Settings](Settings) and [Sidebar](Sidebar).

**Default shortcuts interfere with another app I use in the terminal.**  
Open **Settings → Shortcuts** (or `Ctrl+?` / `Cmd+?`) and change or clear the shortcut. Or enable **Terminal Shortcut Pass-through** under **Settings → Terminal → Keyboard**. See [Keyboard Shortcuts](Keyboard-Shortcuts).

---

## Troubleshooting & Support

**CLI `ssh` works, but SSH Pilot won’t connect?**  
Usually the graphical askpass prompt failed. Run `sshpilot --verbose` and check `ASKPASS:` logs. See [Troubleshooting](Troubleshooting#connection-issues).

**`~`, `^` or accented characters don't type at all (Danish, Swedish, German, French... layouts)?**  
A Wayland input-method problem, not an SSH Pilot one -- it hits every GTK terminal on the session. Install `ibus` or `fcitx5` and select it as the virtual keyboard, or run with `GTK_IM_MODULE=simple`. See [Troubleshooting](Troubleshooting#dead-keys-and-altgr-produce-nothing-tilde-caret-accents).

**Does it support feature X/Y/Z?**  
If OpenSSH supports it, SSH Pilot usually does — it uses your config and the system `ssh`. Common options such as `Host` patterns, `IdentityFile`, `ProxyJump`, and port forwarding are supported. See [Connections](Connections) and [Protocols](Protocols) for non-SSH connection types.

**How do I report a bug?**  
Run `sshpilot --diagnostics` and attach the sanitized zip to a [GitHub Issue](https://github.com/mfat/sshpilot/issues). See [Troubleshooting](Troubleshooting#reporting-bugs).

**Where can I ask questions or follow updates?**  
[GitHub Issues](https://github.com/mfat/sshpilot/issues) for bugs and requests, and the Telegram channel [t.me/sshpilot](https://t.me/sshpilot) for announcements and community chat.

---

## Related

- [Login Profiles](Login-Profiles) -- Reusable authentication bundles
- [Troubleshooting](Troubleshooting) -- Step-by-step fixes  
- [Quick Start](Quick-Start) -- First connection  
- [Security](Security) -- Storage and autofill design  
- [Keyboard Quick Reference](Keyboard-Quick-Reference) -- Everyday shortcuts  
