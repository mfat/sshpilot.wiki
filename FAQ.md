### 1) Why use a GUI for SSH?

Because it’s great to see and manage all your servers in one clean interface. No more memorizing aliases or long commands—click, connect, done.

### 2) What exactly does this app do?

sshPilot is both an SSH connection manager (it can read/write your ssh_config) and an SSH terminal. It has a built-in file manager (not used by default on linux) for managing files and download/uploads. It is designed to make managing servers fast, hassle-free and fun!

### 3) I don’t want a third-party app touching my SSH config!

Turn on Isolated Mode. When enabled, sshPilot won’t read or modify ~/.ssh/config. It maintains its own SSH config under your app config directory (e.g. ~/.config/sshpilot/) and leaves your system config alone.

### 4) Does it store passwords or passphrases in plain text?

No. sshPilot uses your operating system’s keychain (e.g. macOS Keychain, GNOME Keyring). At runtime it securely supplies credentials to OpenSSH (via askpass/sshpass when needed). Nothing is saved in plain text.

### 5) Can I organize servers into groups?

Yes. Right-click a server and choose Add to Group.

### 6) Does it support feature X/Y/Z?

If OpenSSH supports it, sshPilot likely does. It parses your ~/.ssh/config and executes the system ssh (not a Python SSH library), so it behaves like running ssh <host> in your terminal. Common options—Host patterns, IdentityFile, ProxyJump, and local/remote/dynamic port forwarding—are supported.

### 7) How can I import my existing ssh/config if I use the Flatpak version or the Isolated Mode?

If you want to import your existing ssh/config file, just copy its contents, open sshPilot's main menu, select SSH Config Editor and paste your configuration. It will be automatically picked up by the application.

### 8) Default shortcuts interfere with an app I use in terminal

You can go to Help>Shortcut Editor and modify/disable the problematic shortcut. 

