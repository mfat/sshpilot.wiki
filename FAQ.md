# FAQ

Short answers to common questions. For step-by-step fixes, see [Troubleshooting](Troubleshooting).

---

## Getting started

### Does SSH Pilot replace the `ssh` command or my `~/.ssh/config`?

No. SSH Pilot uses your system OpenSSH and, in the default mode, your real `~/.ssh/config`. You can keep using the terminal, scripts, and other SSH tools as usual. See [Home](Home) and [Isolated Mode](Isolated-Mode).

### How do I make my first connection?

Install SSH Pilot, launch it, then either pick a host already listed from your SSH config or add one with **+**. See [Installation](Installation) and [Quick Start](Quick-Start).

### Where are my servers coming from?

In default mode they come from `~/.ssh/config` (plus anything you add in the app, which is written back there). In [Isolated Mode](Isolated-Mode), SSH Pilot uses its own config file instead.

### Flatpak or distro package — which should I use?

Prefer your distro package (PPA, COPR, AUR, …) when available — updates and system integration are usually smoother. Use Flatpak when your distro is not listed or you want a sandbox. See [Installation](Installation).

---

## Connections and SSH config

### Will edits in SSH Pilot change my `~/.ssh/config`?

Yes, in default mode. Saving a connection updates the matching `Host` block. That is intentional so the CLI and SSH Pilot stay in sync. Use [Isolated Mode](Isolated-Mode) if you want SSH Pilot to leave `~/.ssh/config` alone.

### Do `Include`, `ProxyJump`, and advanced OpenSSH options work?

Yes. Connections go through native OpenSSH, so options that work with `ssh` generally work in SSH Pilot. Configure jumps in the connection editor’s **Proxy** tab, or keep them in your config file. See [Connections](Connections).

### I edited `~/.ssh/config` in vim — why doesn’t the sidebar update instantly?

SSH Pilot reloads config after a short delay. Wait a moment, reconnect, or restart the app if the list still looks stale. See [Troubleshooting](Troubleshooting#ssh-config-issues).

### What is Isolated Mode for?

A separate SSH config, known_hosts, and keys for SSH Pilot — useful for testing or keeping a private inventory. Passwords still use the same credential backend. See [Isolated Mode](Isolated-Mode).

### How do I see the effective config (like `ssh -G`)?

Right-click a connection → **Verify Configuration**. That shows the resolved OpenSSH settings. See [Connections](Connections#viewing-effective-ssh-config).

---

## Passwords, keys, and security

### Are saved passwords stored in plaintext?

No. They go into a credential backend you choose (system keyring, KeePass, Bitwarden/Vaultwarden, or `pass`) — not into preferences as plain text. See [Security](Security) and [Credentials](Credentials).

### How does password autofill work?

OpenSSH asks for a secret via askpass. SSH Pilot looks it up in your vault (or prompts you) and returns it once. It does not fake-type the password into the terminal. See [Security](Security).

### System keyring, KeePass, Bitwarden, or `pass`?

- **System keyring** — best default on a single trusted desktop  
- **KeePass** — encrypted file you control  
- **Bitwarden / Vaultwarden** — sync across machines (slower cold start)  
- **pass** — GPG-based Unix store  

Details: [Credentials](Credentials), [Bitwarden](Bitwarden).

### How do I copy my key to a server or manage authorized_keys?

Use **Copy Key to Server** (`Ctrl+Shift+K` / `Cmd+Shift+K`) for a quick install. Use [Authorized Keys](Authorized-Keys) to review or edit the full list (local or remote). See [Key Management](Key-Management).

### Host key verification failed — what now?

The server’s fingerprint changed (or is new). Remove the old entry in the [Known Hosts](Known-Hosts) editor, save, connect again, and accept the new key.

---

## Terminal and UI

### How do I get a plain / full-width terminal?

Hide the sidebar with `F9` (`Cmd+B` on macOS), or set **When a Terminal Opens → Hide Sidebar** in Settings. See [Plain Terminal Mode](Plain-Terminal-Mode).

### Full vs Minimal sidebar?

**Full** shows names and details. **Minimal** is a narrow icon strip. Switch in **Settings → Interface → Sidebar Mode**, or use the minimize control on the sidebar. See [Sidebar](Sidebar).

### Why don’t Espanso, F9, or F10 work in the terminal?

SSH Pilot may capture some shortcuts. Enable **Terminal Shortcut Pass-through** in **Settings → Terminal → Keyboard**, or unassign conflicting shortcuts. F10 is left free for apps like `htop`. See [Troubleshooting](Troubleshooting#terminal-issues) and [Keyboard Shortcuts](Keyboard-Shortcuts).

### VTE vs PyXterm.js?

Two terminal backends. VTE is the native GTK terminal (default on macOS). PyXterm.js (Linux) runs xterm.js in WebKitGTK and often works better with complex TUI apps. Switch in **Settings → Terminal → Backend**. See [Terminal](Terminal#terminal-backend).

---

## Files and extras

### SFTP vs legacy SCP?

Use the dual-pane [File Manager](File-Manager) for browsing and drag-and-drop. SCP is a legacy single-transfer dialog (toolbar / Omni-search `scp`). Prefer SFTP for everyday work.

### Can I manage Docker over SSH?

Yes. Enable the **Docker Console** plugin in **Settings → Plugins**, then open it from Tools or a connection’s right-click menu. See [Docker](Docker).

### Telnet, Serial, Mosh, Kubernetes?

Create a connection and change **Protocol** in the editor. See [Protocols](Protocols).

---

## Help and packaging

### `ssh user@host` works, but SSH Pilot won’t connect?

Often the graphical password prompt (askpass) is failing. Run `sshpilot --verbose` and check for `ASKPASS:` lines, or read `$XDG_RUNTIME_DIR/sshpilot-askpass.log`. See [Troubleshooting](Troubleshooting#connection-issues).

### How do I report a bug?

Run `sshpilot --diagnostics` and attach the sanitized zip to a [GitHub Issue](https://github.com/mfat/sshpilot/issues). Do not include real passwords or private keys. See [Troubleshooting](Troubleshooting#reporting-bugs).

### Does Flatpak change behavior?

Yes, slightly. The sandbox can affect external terminals and some host integrations. Prefer the native package when you need tight system integration. See [Installation](Installation#flatpak-all-linux-distributions).

---

## Related

- [Troubleshooting](Troubleshooting) -- Fixes for specific failures
- [Quick Start](Quick-Start) -- First connection
- [Keyboard Quick Reference](Keyboard-Quick-Reference) -- Everyday shortcuts
- [Security](Security) -- How secrets are handled
