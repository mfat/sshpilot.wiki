# Installation

SSH Pilot is available for all major Linux distributions, macOS and Windows. Choose the method that works best for your system.

Check the [system requirements](Home#system-requirements) first.

---

## Ubuntu / Linux Mint / Pop!_OS (PPA)

The recommended way for Ubuntu-based distributions. This gives you automatic updates.

```bash
sudo add-apt-repository ppa:mfat/sshpilot
sudo apt update
sudo apt install sshpilot
```

**Step by step:**
1. Open a terminal
2. Copy and paste the first line (`sudo add-apt-repository...`) and press Enter
3. Enter your password when prompted
4. When asked to confirm, press Enter again
5. Copy and paste the second line (`sudo apt update`) and press Enter
6. Copy and paste the third line (`sudo apt install sshpilot`) and press Enter
7. SSH Pilot is now installed -- find it in your application menu

---

## Debian (APT Repository)

For Debian users who want automatic updates.

**Step 1 -- Add the GPG key:**
```bash
curl -fsSL https://mfat.github.io/sshpilot-ppa/pubkey.gpg | sudo gpg --dearmor -o /usr/share/keyrings/sshpilot-ppa.gpg
```

**Step 2 -- Add the repository:**
```bash
echo "deb [signed-by=/usr/share/keyrings/sshpilot-ppa.gpg] https://mfat.github.io/sshpilot-ppa any main" | sudo tee /etc/apt/sources.list.d/sshpilot-ppa.list
```

**Step 3 -- Install:**
```bash
sudo apt update
sudo apt install sshpilot
```

More info: https://mfat.github.io/sshpilot-ppa/

---

## Fedora / RHEL / CentOS Stream (COPR)

For RPM-based distributions.

```bash
dnf copr enable mahdif62/sshpilot
dnf install sshpilot
```

**Step by step:**
1. Open a terminal
2. Run `sudo dnf copr enable mahdif62/sshpilot` and confirm when prompted
3. Run `sudo dnf install sshpilot`
4. SSH Pilot is now installed

**A downloaded `.rpm` file:** the `.rpm` files on the Releases page are not signed. Install one with dnf, which also pulls in its dependencies:

```bash
sudo dnf install ./sshpilot-*.rpm
```

Plain `rpm -i` refuses it on Fedora 45 and later ("does not verify: no signature").

---

## Flatpak (All Linux Distributions)

Flatpak works on any Linux distribution that supports it. This is the recommended option if your distribution is not listed above.

```bash
flatpak install flathub io.github.mfat.sshpilot
```

Or install it graphically from [Flathub](https://flathub.org/en/apps/io.github.mfat.sshpilot).

**Note:** The Flatpak version runs in a sandbox. Some features like external terminal integration may behave slightly differently, and the file manager can only see the local folders you give it access to.

---

## AppImage (any Linux distribution, x86-64)

A single self-contained file. It includes everything SSH Pilot needs (GTK 4, libadwaita, VTE, WebKitGTK, the RDP tab) and uses your system's `ssh`.

1. Download `sshpilot-<version>-linux-x86_64.AppImage` from the [Releases page](https://github.com/mfat/sshpilot/releases/)
2. Make it executable and run it:

```bash
chmod +x sshpilot-*-linux-x86_64.AppImage
./sshpilot-*-linux-x86_64.AppImage
```

There are no automatic updates: download a new file when a release comes out. The AppImage needs FUSE 3, which every supported distribution ships. Without it, run the file with `--appimage-extract-and-run`.

---

## Arch Linux (AUR)

For Arch Linux and derivatives (Manjaro, EndeavourOS, etc.).

**Stable release:**
```bash
yay -S sshpilot
```

**Nightly build (latest changes):**
```bash
yay -S sshpilot-git
```

Replace `yay` with your AUR helper of choice (e.g., `paru`).

---

## macOS

SSH Pilot supports macOS 14 (Sonoma) and later.

### Option 1 -- Homebrew

```bash
brew tap mfat/sshpilot
brew install sshpilot
```

This installs all required GTK4 dependencies automatically. The first install may take a few minutes as it compiles dependencies. The same formula works with Homebrew on Linux.

### Option 2 -- DMG Installer (Recommended)

1. Go to the [Releases page](https://github.com/mfat/sshpilot/releases/)
2. Download the `.dmg` file for your architecture (aarch64 for Apple Silicon, x86-64 for Intel)
3. Open the DMG and drag SSH Pilot to your Applications folder
4. Launch SSH Pilot from your Applications folder

### macOS Notes

- On macOS, the xterm.js terminal backend is not available; SSH Pilot uses VTE (gtkghostty is offered as an experimental alternative)
- You may need to allow the app in **System Settings > Privacy & Security** on first launch and after each update.

---

## Windows

SSH Pilot runs on Windows 10 (version 1809 or later) and Windows 11, 64-bit. Windows support is newer than Linux and macOS support: please [report](https://github.com/mfat/sshpilot/issues) anything that does not work.

### Option 1 -- Installer (Recommended)

1. Download `SSHPilot-<version>-windows-x64-setup.exe` from the [Releases page](https://github.com/mfat/sshpilot/releases/)
2. Run it. It installs for your user only and needs no administrator rights.
3. Start **SSH Pilot** from the Start menu

The installer is code-signed.

### Option 2 -- Portable

*Available from the first release after 6.5.1.*

1. Download `SSHPilot-<version>-windows-x64-portable.zip`
2. Unpack it anywhere, for example on a USB stick
3. Run `sshPilot.exe`

The portable build adds no Start-menu shortcut, no entry in Apps and no registry keys. Your settings are still kept in your user profile, as with the installed app. It is not signed, so Windows may warn you the first time you run it.

### Windows Notes

- SSH Pilot uses the OpenSSH client built into Windows (`C:\Windows\System32\OpenSSH\ssh.exe`). If it is missing, add **OpenSSH Client** under **Optional features** in Windows Settings.
- Local terminal tabs can run PowerShell 7, Windows PowerShell, Command Prompt or WSL (**Settings → Terminal → Local Shell**).
- Passwords are stored in the Windows Credential Manager by default; KeePass is also available.
- Serial connections use PuTTY's `plink`. RDP uses FreeRDP 3 or Windows' own Remote Desktop client.
- Not available on Windows: the xterm.js terminal backend and SSH connection multiplexing.

---

**Next step:** [Quick Start](Quick-Start) -- Make your first connection
