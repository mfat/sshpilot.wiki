## General

**What is SSH Pilot?**  
SSH Pilot is a modern, lightweight SSH connection manager for Linux and macOS that includes an integrated terminal and productivity features such as tabbed sessions, SFTP file management, connection grouping, broadcast commands, port forwarding, SCP transfers, keypair workflows, privacy controls, theming, and SSH config integration.

**Which operating systems and packages are supported?**  
Pre-built packages are available for Debian/Ubuntu (DEB), Fedora/RHEL/CentOS (RPM), Flatpak, Arch Linux via AUR, and macOS (aarch64).

## Installation & Startup

**How do I install the Flatpak build?**  
Install the Flatpak release from Flathub by running:  
```
flatpak install flathub io.github.mfat.sshpilot
```

**How do I install packages on Debian/Ubuntu or Fedora-based systems?**  
Download the DEB or RPM package from the Releases section.

**How do I run SSH Pilot from source?**  
Install the Python modules from `requirements.txt`, ensure modern GNOME libraries are available, then launch:  
```
python3 run.py
```  
Append `--verbose` for detailed logging when needed.

## Working with Connections

**How do I open or search for connections from the keyboard?**  
Use `Ctrl/Cmd+N` to create a connection, `Ctrl/Cmd+F` to search, `Ctrl/Cmd+L` to focus the list, and `Enter` to open or focus the highlighted connection. `Ctrl/Cmd+Alt+N` or mouse middle-click forces a new tab for the selected entry and `Ctrl/Cmd+Alt+C` opens Quick Connect.

**How do I manage tabs purely with the keyboard?**  
Switch tabs with `Alt+Left/Right`, close the current tab with `Ctrl/Cmd+F4`, and open the overview via `Ctrl/Cmd+Shift+Tab`. Use `F9` or `Ctrl/Cmd+B` to toggle the sidebar when focusing on tab content.

**Does SSH Pilot support loading my existing `~/.ssh/config` entries?**  
Yes. Hosts from standard SSH configs can be loaded, while parser rules treat wildcard or multi-label host definitions as configuration rules rather than connectable entries.

## Terminal & File Management

**What terminal features are available?**  
You can open local terminal tabs, broadcast commands, and use standard copy/paste/select-all/zoom shortcuts directly from the keyboard for efficient workflows.

**How do I work with remote files?**  
SSH Pilot includes an SFTP file manager with shortcuts for focusing path entries, refreshing directories, copying, cutting, pasting, moving, and deleting selections entirely from the keyboard.
If you use Linux, SSH Pilot opens remote servers in linux file managers (Nautilus, Dolphin, etc.) using GIO/GVFS. 

## Key Management & Authentication

**How do I generate a new SSH key from the app?**  
The key manager uses `ssh-keygen` to create `ed25519` or `rsa` keys, validates file names, ensures existing keys are not overwritten, applies passphrases if provided, and fixes permissions after generation. 
**Will existing keys show up in the key picker?**  
Yes. Keys with matching `.pub` files in your SSH directory are discovered and listed so they can be reused without regeneration.

**How do I copy a key to a remote server?**  
Just select a server and press the key icon on the bottom toolbar or select a server and press `Ctrl/Cmd+Shift+K` shortcut, which can either reuse a discovered key or generate a new one before installing it on the target host.

## Security & Privacy

**How does SSH Pilot protect my credentials?**  
Secrets are never copied to the clipboard or stored in plain text; libsecret handles secure credential storage on Linux through the Secret Service API.

**Is the application open source?**  
Yes. SSH Pilot is distributed as free software under the GPL v3 license.

**Where can I find askpass debug logs?**  
The askpass helper logs to `sshpilot-askpass.log` in `SSHPILOT_ASKPASS_LOG_DIR` when set, otherwise in `XDG_RUNTIME_DIR`, falling back to the system temporary directory. These messages do not appear in the main application log.

## Customization & Appearance

**Can I adjust the interface to my preferences?**  
Yes. SSH Pilot offers a privacy toggle for hiding hostnames, light and dark themes, and configurable terminal fonts and color schemes to match your environment.

## Troubleshooting & Support

**Where can I ask questions or follow updates?**  
Use the Issues or Discussions sections on the Github page to report bugs and make feature requests.
You can also join the official Telegram channel for announcements and community support.
