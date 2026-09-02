# Preferences

SSH Pilot's preferences let you customize every aspect of the application. Open them with `Ctrl+,` (`Cmd+,` on macOS) or from the header bar menu.

The preferences window has a sidebar with categories on the left and settings on the right.

---

## Interface

### Language
Choose your display language. Select "System Default" to follow your operating system's language setting.

### App Startup
Choose what happens when SSH Pilot starts:
- **Show terminal** -- Open a local terminal tab
- **Show start page** -- Show the welcome page
- **Restore previous session** -- Reopen the tabs from your last session
- **Open a saved session** -- Open a specific saved session

### Appearance
- **Theme** -- Choose Light, Dark, or System (follows your OS setting)
- **Accent color** -- Pick a custom accent color with the color picker, or reset to default

### Window
- **Remember window size** -- Save and restore window dimensions across sessions

### Sidebar

#### Display options
- **Mode** -- Full (traditional) or Minimal (icon-only strip)
- **Maximum width** -- Slider from 100 to 800 pixels
- **Flat rows** -- Show connections without indentation
- **Display user@hostname** -- Show the username and hostname under each connection name
- **Display connection count** -- Show the number of connections in each group
- **Display status indicator** -- Show connection status (connected/disconnected)
- **Display port forwarding labels** -- Show L/R/D labels for port forwards
- **Display icons** -- Show connection and group icons

#### Behavior
- **Hide on startup** -- Start with the sidebar hidden
- **When terminal opens** -- What to do when a terminal tab opens:
  - Do nothing
  - Minimize sidebar to icon strip
  - Hide sidebar completely
- **Show when no tab is open** -- Auto-show the sidebar when all tabs are closed

### Header Bar Buttons
Toggle which buttons appear in the header bar:
- Sidebar toggle
- Split view
- Command snippets
- Terminal theme
- Theme menu
- Local terminal

### Tips
- **Show terminal tips banner** -- Display helpful tips at the top of the terminal

---

## Terminal

### Appearance
- **Font** -- Click to choose your preferred monospace font
- **Color scheme** -- Pick from a visual palette of built-in themes (dark, light, dracula, monokai, solarized, and more)
- **Encoding** -- Choose the character encoding (UTF-8 is the default and recommended)

### Backend
Choose the terminal technology:
- **VTE** -- Native GTK terminal widget (default on macOS)
- **PyXterm.js** -- xterm.js in a WebKit view (default on Linux, better compatibility)

### Keyboard
- **Terminal shortcut pass-through** -- Disable all keyboard shortcuts and pass keys directly to the terminal. Enable this if you use text expanders, tiling window managers, or terminal apps that need function keys.
- **Command autocomplete** -- Show completions from local history and snippets as you type
- **Suggest from remote history** -- Include SSH shell history in autocomplete suggestions

### Mouse
- **Copy on selection** -- Automatically copy selected text to clipboard
- **Paste on right-click** -- Paste clipboard content on right-click (auto-disables when the remote app uses mouse input, like htop or vim)

### Preferred Terminal
- **Built-in** -- Use SSH Pilot's integrated terminal (default)
- **External terminal** -- Open connections in an external terminal application
  - Select your terminal from the dropdown, or enter a custom path

---

## File Management

- **Open in separate window** -- Open the file manager in its own window instead of a tab
- **SFTP keepalive interval** -- How often to send keepalive packets (prevents timeout on slow connections)
- **SFTP keepalive retry limit** -- How many keepalive failures before disconnecting
- **SFTP connection timeout** -- How long to wait for the SFTP connection to establish

---

## Shortcuts

This page shows all keyboard shortcuts. Click any shortcut to reassign it.

See [Keyboard Shortcuts](Keyboard-Shortcuts) for the complete reference.

---

## Groups

### Appearance
- **Color display mode** -- How group colors appear in the sidebar:
  - Colored rows -- Entire row has a colored background
  - Color badges -- Small colored dot next to the name
  - Accent bars -- Colored bar on the left edge
  - Color dots -- Circular colored badge
- **Use group color for child rows** -- Connections inherit their group's color
- **Show group color in tabs** -- Terminal tabs show a colored indicator matching the group
- **Use group color in terminal backgrounds** -- Tint the terminal background with the group color

### Layout
- **Fullwidth** -- Groups and connections stretch the full sidebar width
- **Nested** -- Connections are indented under their group

A live preview shows how your choices look.

---

## SSH Options

These settings apply to all connections and override your `~/.ssh/config`:

| Setting | What it does | Default |
|---------|--------------|---------|
| **Connect Timeout** | Seconds to wait for connection | 30 |
| **Connection Attempts** | How many times to retry | 3 |
| **Apply default keepalive** | Auto-detect dropped connections | On |
| **ServerAlive Interval** | Seconds between keepalive checks | 60 |
| **ServerAlive CountMax** | Failed checks before disconnecting | 3 |
| **StrictHostKeyChecking** | How to handle unknown host keys | accept-new |
| **BatchMode** | Disable interactive prompts | Off |
| **Enable Compression** | Compress data in transit (-C) | Off |
| **SSH Multiplexing** | Reuse connections for speed (ControlMaster) | Off |
| **SSH Verbosity** | Verbose logging (-v) | Off |
| **SSH Debug Logging** | Extra debug output | Off |

Click **Reset to Defaults** to restore all SSH options.

---

## Security & Credentials

See [Credentials](Credentials) for detailed setup instructions.

- **Secret Storage Backend** -- Choose where passwords are stored
- **Bitwarden setup** -- Configure Bitwarden/Vaultwarden connection
- **rbw setup** -- Configure the rbw Bitwarden agent
- **KeePass setup** -- Set database path and key file
- **Vault lock timeout** -- Auto-lock after inactivity
- **SSH Identity provider** -- Choose between system agent, 1Password, or custom socket

---

## Updates

- **Check for updates on startup** -- SSH Pilot will check GitHub for new versions when it launches

---

## Plugins

View and manage installed plugins:
- Enable or disable plugins with the toggle switch
- Install new plugins from file
- View plugin information
- Remove plugins

See [Plugins](Plugins) for more details.

---

## Command Snippets

Configure snippet behavior:

- **Open on Startup** -- Automatically open the snippets panel when the window starts
- **Insert Only (no execute)** -- Paste the command into the terminal without running it
- **Close After Sending** -- Close the snippets panel after sending a command

See [Snippets](Snippets) for how to create and manage snippets (done in the snippets panel itself, not in Preferences).

---

## Advanced

### Operation Mode

SSH Pilot supports two operation modes. Select one by clicking the radio button.

#### Default Mode (recommended)

SSH Pilot reads and modifies your `~/.ssh/config` file directly. All hosts defined there appear in the sidebar. This is the standard mode for most users.

Files used:
- `~/.ssh/config` -- your SSH configuration
- `~/.ssh/known_hosts` -- host key fingerprints
- `~/.ssh/` -- your existing SSH keys

#### Isolated Mode

SSH Pilot uses its own separate SSH configuration, connections, folders, and host keys. Your `~/.ssh/config` is not touched.

Files used (all owned by SSH Pilot):
- Its own SSH config file
- Its own known_hosts file
- Its own connection list and groups

**What is shared with Default Mode:**
- Saved passwords and passphrases (stored in your credential manager)

**When to use Isolated Mode:**
- You want to keep SSH Pilot's configuration completely separate from your terminal SSH config
- You are testing SSH Pilot and don't want it to modify your real SSH setup
- You manage different sets of servers in SSH Pilot vs. the command line

You can expand each mode row to see the exact file paths it uses.

### Application Behavior
- **Confirm before disconnecting** -- Ask for confirmation before closing a terminal with an active connection

### Logging
- **Log level** -- Choose Info (normal) or Debug (verbose, for troubleshooting)

---

## Next Steps

- [Keyboard Shortcuts](Keyboard-Shortcuts) -- Complete shortcut reference
- [Credentials](Credentials) -- Set up password storage
- [Backup](Backup) -- Save and restore your settings
