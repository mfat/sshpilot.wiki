# FAQ & Troubleshooting

Sometimes things don't go as planned. Here are solutions to the most common issues users encounter.

---

### Q: Why is my connection failing in SSH Pilot when typing `ssh user@host` in a normal terminal works perfectly?

**A:** 99% of the time, this is an issue with the graphical **Askpass** helper not being able to display on your screen. When OpenSSH realizes it needs a password or SSH key passphrase, it tries to open the SSH Pilot Askpass dialog. If your Wayland/X11 environment variables aren't passed correctly to the daemon, the dialog silently fails, and the connection drops.

**How to fix:**
1. Open a local terminal and run `sshpilot --verbose`.
2. Connect to the failing host.
3. Look at the log output for lines starting with `ASKPASS:`. It will usually tell you exactly why it failed (e.g., `Cannot open display`).
4. You can also view the raw askpass log located at `$XDG_RUNTIME_DIR/sshpilot-askpass.log` (usually `/run/user/1000/sshpilot-askpass.log`).

---

### Q: My text expander (like Espanso) isn't working inside the SSH Pilot terminal!

**A:** SSH Pilot captures many keyboard shortcuts at the application level before they reach the terminal widget (VTE). This can interfere with background text expanders that rely on seeing every keystroke.
**How to fix:** Go to **Preferences > Behavior** and enable **Terminal Passthrough Mode**. This acts as a master switch that disables all SSH Pilot keyboard shortcuts while you are typing in the terminal, passing everything through.

---

### Q: I changed the Hostname in my `~/.ssh/config` but SSH Pilot still shows the old IP?

**A:** SSH Pilot uses a strict "Source of Truth" model. It runs `ssh -G <your_host>` to ask the actual OpenSSH binary what the final resolved hostname is, factoring in all global `Include` directives and `Match` blocks. 
If your edit isn't showing up, it means OpenSSH itself isn't parsing it the way you think it is. Check your config for syntax errors, or run `ssh -G <your_host> | grep hostname` in a local terminal to see what OpenSSH actually evaluates.

---

### Q: Does SSH Pilot run natively on Windows?

**A:** No. Currently, SSH Pilot is highly optimized for the Linux desktop (using GTK4 and Wayland/X11) and macOS (using native Homebrew dependencies). 
You *can* run it on Windows using WSL2 (Windows Subsystem for Linux), as WSL2 natively supports running graphical Linux apps (WSLg), but there is no native `.exe` installer.

---

### Q: How do I backup or export my configuration?

**A:** See the [Configuration & Backup](Configuration-&-Backup) page. You can export a `.json` file from Preferences, or sync directly to Bitwarden/Vaultwarden.

---

### Q: The app crashed! How do I report a bug?

**A:** We want to fix it! 
1. Run the application from a terminal with the diagnostics flag: `sshpilot --diagnostics`.
2. This will generate a `.zip` bundle containing sanitized logs and system information (it does *not* contain your passwords or private keys).
3. Open an issue on our [GitHub repository](https://github.com/mfat/sshpilot/issues) and attach the bundle.
