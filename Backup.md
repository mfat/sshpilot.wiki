# Backup & Restore

SSH Pilot lets you back up your settings, connections, snippets, and credentials. You can export them to a file or sync them to Bitwarden/Vaultwarden.

---

## What Gets Backed Up

| Item | Included |
|------|----------|
| App settings (UI preferences, shortcuts, themes) | Yes |
| Connections and groups | Yes |
| Snippets library | Yes |
| SSH config file | Yes |
| Known hosts file | Yes |
| Private keys | Optional (off by default) |
| Passwords and passphrases | Yes |

**Note:** Your `~/.ssh/config` and private keys are managed by OpenSSH. SSH Pilot backs up its own copy and settings.

---

## Local Backup

### Export your settings

1. Open the **application menu** (hamburger menu on Linux, **File** menu on macOS)
2. Go to **Import/Export**
3. Click **Export Configuration**
4. Choose a location to save the backup file
5. The backup is saved as an archive

### Import settings

1. Open the **application menu**
2. Go to **Import/Export**
3. Click **Import Configuration**
4. Select your backup file
5. SSH Pilot applies the settings and restarts if needed

---

## Cloud Sync with Bitwarden / Vaultwarden

If you use SSH Pilot on multiple machines, you can keep settings in sync using Bitwarden or Vaultwarden. Backups are stored as secure notes in your vault -- separate from your credential entries.

> For detailed setup, the rbw backend, and performance notes, see [Bitwarden & Vaultwarden](Bitwarden).

### Step 1 -- Set up Bitwarden

1. Open **Settings > Security**
2. Select **Bitwarden / Vaultwarden** as your credential backend
3. If using self-hosted Vaultwarden, enter your server URL
4. Enter your API credentials:
   - Go to your Bitwarden Web Vault
   - Navigate to **Settings > Security > API Key**
   - Copy your **Client ID** and **Client Secret**
5. Click **Test Connection** to verify

### Step 2 -- Back up to Bitwarden

1. Open the backup settings
2. Click **Sync Now** (or **Upload to Bitwarden**)
3. Your settings are saved as a secure note in your vault

### Step 3 -- Restore on another machine

1. Install SSH Pilot on the new machine
2. Set up Bitwarden with the same vault
3. Open the backup settings
4. Click **Download from Bitwarden** (or **Pull Settings**)
5. Your settings are restored

---

## What You Can Back Up To

| Destination | How it works |
|-------------|--------------|
| **Local file** | Export to a file on your computer |
| **Bitwarden/Vaultwarden** | Sync to your password vault as a secure note |
| **Remote server** | Upload backup files over SCP to another server |

---

## Backup Features

### Home path rebasing
If you restore a backup on a different machine, SSH Pilot automatically adjusts file paths to match the new system.

### SSH config tree handling
If your `~/.ssh/config` uses `Include` directives, SSH Pilot backs up the entire config tree, not just the main file.

### Encryption
Backup archives can be encrypted for extra security.

### Version tracking
Backups include version information so SSH Pilot knows what format they are in.

---

## Tips

> **Tip:** Back up regularly, especially before upgrading SSH Pilot or making big changes to your configuration.

> **Tip:** If you use Bitwarden on multiple machines, cloud sync is the easiest way to stay in sync. Set it up once and your settings are always available.

> **Tip:** Your snippets library is included in backups, so you don't lose your saved commands.

---

## Next Steps

- [Credentials](Credentials) -- Set up the credential backend for your backups
- [Settings](Settings) -- Customize SSH Pilot
- [Troubleshooting](Troubleshooting) -- Solutions to common problems
