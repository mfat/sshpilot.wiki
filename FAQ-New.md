
## General
--
 
**What is SSH Pilot?**
SSH Pilot is a modern, lightweight SSH connection manager for Linux and macOS that includes an integrated terminal and productivity features such as tabbed sessions, SFTP file management, connection grouping, broadcast commands, port forwarding, SCP transfers, keypair workflows, login hooks, privacy controls, theming, and SSH config integration.【F:README.md†L9-L55】
 
**Which operating systems and packages are supported?**
Pre-built packages are available for Debian/Ubuntu (DEB), Fedora/RHEL/CentOS (RPM), Flatpak, Arch Linux via AUR, and macOS (aarch64) in addition to running from source on Linux with recent GNOME components.【F:README.md†L65-L140】
 
## Installation & Startup
 
**How do I install the Flatpak build?**
Install the Flatpak release from Flathub by running `flatpak install flathub io.github.mfat.sshpilot` or by using the Flathub page linked in the README.【F:README.md†L68-L81】
 
**How do I install packages on Debian/Ubuntu or Fedora-based systems?**
Use the listed package commands to pull GTK4, libadwaita, VTE, libsecret, Paramiko, Cryptography, and askpass dependencies via `apt` on Debian/Ubuntu or `dnf` on Fedora/RHEL/CentOS before running SSH Pilot.【F:README.md†L107-L134】
 
**How do I run SSH Pilot from source?**
Install the Python modules from `requirements.txt`, ensure modern GNOME libraries are available, then launch `python3 run.py`. Append `--verbose` for detailed logging when needed.【F:README.md†L89-L147】
 
## Working with Connections
 
**How do I open or search for connections from the keyboard?**
Use `Ctrl/Cmd+N` to create a connection, `Ctrl/Cmd+F` to search, `Ctrl/Cmd+L` to focus the list, and `Enter` to open or focus the highlighted connection. `Ctrl/Cmd+Alt+N` forces a new tab for the selected entry and `Ctrl/Cmd+Alt+C` opens Quick Connect.【F:documentation/keyboard-shortcuts.md†L15-L35】【F:documentation/keyboard-shortcuts.md†L113-L128】
 
**How do I manage tabs purely with the keyboard?**
Switch tabs with `Alt+Left/Right`, close the current tab with `Ctrl/Cmd+F4`, and open the overview via `Ctrl/Cmd+Shift+Tab`. Use `F9` or `Ctrl/Cmd+B` to toggle the sidebar when focusing on tab content.【F:documentation/keyboard-shortcuts.md†L69-L85】
 
**Does SSH Pilot support loading my existing `~/.ssh/config` entries?**
Yes. Hosts from standard SSH configs can be loaded, while parser rules treat wildcard or multi-label host definitions as configuration rules rather than connectable entries.【F:README.md†L54-L54】【F:documentation/SSH-config-parsing.md†L1-L130】
 
## Terminal & File Management
 
**What terminal features are available?**
You can open local terminal tabs, broadcast commands, and use standard copy/paste/select-all/zoom shortcuts directly from the keyboard for efficient workflows.【F:README.md†L44-L45】【F:documentation/keyboard-shortcuts.md†L49-L66】【F:documentation/keyboard-shortcuts.md†L122-L128】
 
**How do I work with remote files?**
SSH Pilot includes an SFTP file manager with shortcuts for focusing path entries, refreshing directories, copying, cutting, pasting, moving, and deleting selections entirely from the keyboard.【F:README.md†L42-L42】【F:documentation/keyboard-shortcuts.md†L88-L99】
 
## Key Management & Authentication
 
**How do I generate a new SSH key from the app?**
The key manager uses `ssh-keygen` to create `ed25519` or `rsa` keys, validates file names, ensures existing keys are not overwritten, applies passphrases if provided, and fixes permissions after generation before emitting a `key-generated` signal.【F:sshpilot/key_manager.py†L29-L151】
 
**Will existing keys show up in the key picker?**
Yes. Keys with matching `.pub` files in your SSH directory are discovered and listed so they can be reused without regeneration.【F:sshpilot/key_manager.py†L51-L70】
 
**How do I copy a key to a remote server?**
Use the SSH Copy ID workflow, accessible via the `Ctrl/Cmd+Shift+K` shortcut, which can either reuse a discovered key or generate a new one before installing it on the target host.【F:README.md†L48-L48】【F:documentation/keyboard-shortcuts.md†L40-L45】【F:sshpilot/sshcopyid_window.py†L12-L104】
 
## Security & Privacy
 
**How does SSH Pilot protect my credentials?**
Secrets are never copied to the clipboard or stored in plain text; libsecret handles secure credential storage on Linux through the Secret Service API.【F:README.md†L50-L51】【F:README.md†L134-L134】
 
**Is the application open source?**
Yes. SSH Pilot is distributed as free software under the GPL v3 license.【F:README.md†L55-L55】
 
**Where can I find askpass debug logs?**
The askpass helper logs to `sshpilot-askpass.log` in `SSHPILOT_ASKPASS_LOG_DIR` when set, otherwise in `XDG_RUNTIME_DIR`, falling back to the system temporary directory. These messages do not appear in the main application log.【F:documentation/askpass.md†L1-L8】
 
## Customization & Appearance
 
**Can I adjust the interface to my preferences?**
Yes. SSH Pilot offers a privacy toggle for hiding hostnames, light and dark themes, and configurable terminal fonts and color schemes to match your environment.【F:README.md†L51-L53】
 
## Troubleshooting & Support
 
**Where can I ask questions or follow updates?**
Join the official Telegram channel listed in the README for announcements and community support.【F:README.md†L149-L150

