# Getting Started with SSH Pilot

Welcome to SSH Pilot! This guide will walk you through the installation process and your first steps with the application.

## 1. Installation

SSH Pilot is available across all major Linux distributions and macOS. Choose the installation method that works best for your system.

### Ubuntu (PPA)
For automatic updates on Ubuntu and derivatives (like Linux Mint or Pop!_OS), use our official PPA:
```bash
sudo add-apt-repository ppa:mfat/sshpilot
sudo apt update
sudo apt install sshpilot
```

### Debian (APT Repository)
If you're using Debian directly, you can add our repository:
```bash
# Add the GPG key
curl -fsSL https://mfat.github.io/sshpilot-ppa/pubkey.gpg | sudo gpg --dearmor -o /usr/share/keyrings/sshpilot-ppa.gpg

# Add the repository
echo "deb [signed-by=/usr/share/keyrings/sshpilot-ppa.gpg] https://mfat.github.io/sshpilot-ppa any main" | sudo tee /etc/apt/sources.list.d/sshpilot-ppa.list

# Install
sudo apt update
sudo apt install sshpilot
```

### Fedora & RHEL (COPR)
For RPM-based distributions, we maintain a COPR repository:
```bash
dnf copr enable mahdif62/sshpilot
dnf install sshpilot
```

### Flatpak (Recommended for other Linux distributions)
Flatpak provides a sandboxed, universal Linux experience. If your distro supports Flatpak (like elementary OS, Manjaro, etc.), install it from Flathub:
```bash
flatpak install flathub io.github.mfat.sshpilot
```

### Arch Linux (AUR)
Arch users can use their favorite AUR helper:
```bash
yay -S sshpilot
```
*(For the cutting-edge nightly build, use `sshpilot-git` instead).*

### macOS (Homebrew)
On macOS (Sonoma 14+), SSH Pilot relies on Homebrew. It will install all the required GTK4 dependencies automatically.
```bash
brew tap mfat/sshpilot
brew install sshpilot
```
Alternatively, download the `.dmg` file from the [Releases page](https://github.com/mfat/sshpilot/releases).

---

## 2. First Launch

When you open SSH Pilot for the first time, you don't need to manually recreate all your servers!

**Automatic Discovery:**
SSH Pilot automatically reads your existing `~/.ssh/config` file. Any hosts defined there will instantly appear in the left sidebar.

**Adding New Connections:**
If your sidebar is empty, or you want to add a new server:
1. Click the **+** (New Connection) button at the top of the sidebar.
2. Enter a **Name** (e.g., "My Web Server").
3. Enter the **Hostname** or IP address (e.g., `192.168.1.100`).
4. Enter your **Username**.
5. Save the connection. It will be appended to your list and (optionally) saved to your SSH config.

## 3. Your First Connection

1. Double-click any host in the sidebar, or select it and press `Enter`.
2. A new terminal tab will open in the main window.
3. If the server requires a password or passphrase, SSH Pilot will prompt you securely using its built-in credential manager (Askpass).

Congratulations! You are now connected. Head over to the [Interface & Navigation](Interface-&-Navigation) page to learn how to master the UI.
