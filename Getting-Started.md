# Getting Started

Installing SSH Pilot is straightforward. Follow the instructions for your platform below.

## Linux Installation

### Ubuntu PPA
```bash
sudo add-apt-repository ppa:mfat/sshpilot
sudo apt update
sudo apt install sshpilot
```

### Debian APT Repository
```bash
curl -fsSL https://mfat.github.io/sshpilot-ppa/pubkey.gpg | sudo gpg --dearmor -o /usr/share/keyrings/sshpilot-ppa.gpg
echo "deb [signed-by=/usr/share/keyrings/sshpilot-ppa.gpg] https://mfat.github.io/sshpilot-ppa any main" | sudo tee /etc/apt/sources.list.d/sshpilot-ppa.list
sudo apt update
sudo apt install sshpilot
```

### Fedora/RHEL COPR
```bash
dnf copr enable mahdif62/sshpilot
dnf install sshpilot
```

### Flatpak
Available on Flathub, providing a sandboxed and universal Linux experience:
```bash
flatpak install flathub io.github.mfat.sshpilot
```

### Arch Linux
```bash
yay -S sshpilot
# or for nightly: yay -S sshpilot-git
```

## macOS Installation

On macOS (Sonoma 14+), SSH Pilot relies on Homebrew for its dependencies.

```bash
brew tap mfat/sshpilot
brew install sshpilot
```
Alternatively, you can download the `.dmg` from the GitHub releases page.

## Initial Setup

Upon the first launch, SSH Pilot will automatically discover the connections defined in your `~/.ssh/config`. If you do not have any defined, you can add new hosts directly in the interface or edit your config file.
