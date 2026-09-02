# Configuration & Backup

If you've spent time configuring your sidebar groups, colors, custom keyboard shortcuts, and saving passwords, you don't want to lose that data. SSH Pilot provides comprehensive backup and sync options.

---

## 1. What gets backed up?

SSH Pilot splits its data into two categories:
1. **App Configuration**: Your UI preferences, terminal font choices, custom keyboard shortcuts, snippet libraries, and sidebar groups/colors.
2. **Secrets**: The encrypted passwords and keys stored in your chosen Credential Manager (Askpass integration).

*Note: Your `~/.ssh/config` and `~/.ssh/` keys are managed by OpenSSH, not SSH Pilot's internal database. SSH Pilot backs up its own settings and GUI metadata.*

---

## 2. Local Backup and Restore

You can manually export your settings to a file and import them on another machine.

**To Export:**
1. Open **Preferences** (`Ctrl+,`).
2. Go to the **Backup** tab.
3. Click **Export Configuration**.
4. Choose a safe location to save the `.json` or `.tar.gz` archive.

**To Import:**
1. In the same menu, click **Import Configuration**.
2. Select your backup file. SSH Pilot will apply the settings and restart if necessary.

---

## 3. Cloud Sync (Bitwarden / Vaultwarden)

If you use SSH Pilot on multiple machines (e.g., a Linux desktop and a macOS laptop), keeping settings in sync manually is tedious. SSH Pilot can sync your configuration directly to your Bitwarden or Vaultwarden vault.

**Setting up Bitwarden Sync:**
1. Open **Preferences > Backup**.
2. Select **Bitwarden / Vaultwarden** as your sync provider.
3. Enter your server URL (if using self-hosted Vaultwarden) or leave default for Bitwarden's cloud.
4. Provide your API keys (Client ID and Client Secret, obtained from your Bitwarden Web Vault settings). 
   *Note: Do not enter your master password here; SSH Pilot uses the secure API.*
5. Click **Test Connection**.
6. Once connected, you can click **Sync Now** to push your current settings to a secure Secure Note in your vault, or pull settings down to a new machine.

---

## 4. Snippets Library

SSH Pilot allows you to save frequently used commands as **Snippets**. 
- Go to **Tools > Snippets Manager**.
- Create a new snippet (e.g., `Update Ubuntu: sudo apt update && sudo apt upgrade -y`).
- You can right-click any terminal tab and quickly insert a snippet without typing it.
- Your Snippets library is automatically included in all Configuration Backups!
