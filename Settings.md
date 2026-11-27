# Settings

Open Settings with `Ctrl+,` (`Cmd+,` on macOS), the **Settings** button at the bottom of the window's [rail](Main-Window#1-the-rail-left-edge), or the main menu. Settings opens in its own window, so you can keep working while it is open.

The window has a list of pages on the left. The **search field** at the top finds any setting by name or keyword (for example "font", "dark mode" or "keepalive"). [Omni-search](Omni-search) can open a single setting too.

---

## General

| Setting | What it does |
|---------|--------------|
| **Layout** | Ready-made layouts: **Sidebar** (default), **Start Page Only** or **Terminal Only**. See [Plain Terminal Mode](Plain-Terminal-Mode). |
| **App Startup** | **Show Terminal**, **Show Start Page**, **Restore previous session**, or **Open a saved session** |
| **Interface Language** | The display language, or the system's |
| **Header Bar Buttons** | Which buttons appear in the header bar: sidebar toggle, split view, tab overview, snippets, terminal theme, theme menu, local terminal |
| **Show Tips** | Tips at the top of the terminal |
| **Remember Window Size** | Restore the window's size next time |
| **Ask before closing a tab** / **Ask before quitting** | Confirmations |

---

## Appearance

| Setting | What it does |
|---------|--------------|
| **Application Theme** | Follow System, Light or Dark |
| **Monospace Font** | The app's monospace font |
| **Accent Color** | A custom accent color, or **Reset to Default** |
| **Sidebar Group Colors** | How group colors show in the sidebar: Colored Grips, Colored Rows, Color Badges, Accent Bars, Color Dots or Colored Text ([Groups](Groups#group-colors)) |
| **Use Group Color for Child Rows** / **in Tabs** / **in Terminals** | Where else group colors appear |

---

## Sidebar

| Group | Settings |
|-------|----------|
| Layout | **Sidebar Mode** (Full or Compact), **Row Style** (Cards or Flat), **Local Terminal Row** |
| Row Details | user@hostname, connection count in groups, connection status, port forwarding icon, connection and group icons, **Display Drag Handles** |
| Row Buttons | File Manager, Dashboard and Split View buttons on rows |
| Behavior | **Hide Sidebar on Startup**, **Hide Sidebar When a Terminal Tab Opens**, **Show When No Tab Is Open**, **Peek at the Hidden Sidebar** |

See [Sidebar](Sidebar).

---

## Terminal

| Group | Settings |
|-------|----------|
| | **Preferred Terminal**: the built-in terminal, or an external terminal app |
| | **Color Scheme**: built-in schemes and your own ([Terminal](Terminal#color-schemes)) |
| Appearance | **Font**, **Encoding** |
| Cursor | **Cursor Shape** (Block, I-Beam, Underline), **Cursor Blinking** |
| Highlighting | **Highlight Network Output** and its **Highlight Profile** (Generic, Cisco IOS, Junos, Huawei VRP) |
| Backend | **Terminal Backend** ([Terminal](Terminal#terminal-backend)); on Windows also **Local Shell** |
| Keyboard | **Terminal Shortcut Pass-through**, **Command autocomplete**, **Suggest from remote history** |
| Mouse | **Copy on selection**, **Paste on right-click**, **Mouse wheel scroll lines** |
| Remote Clipboard | **Allow remote programs to copy** (Never, Ask Each Time, Always) and a **Maximum copy size** |

---

## File Management

| Setting | What it does |
|---------|--------------|
| **Open File Manager in Separate Window** | A window instead of a tab |
| **Start With One Pane** | Open with only the remote pane; `F3` shows the other |
| **Concurrent Transfers** | How many transfers run at once |
| **Visible Terminals** | Terminals under the panes of a new file manager tab: None, Remote, Local, or Local and Remote |
| **Follow Folder Navigation** | Terminals follow the folder you open above them |

See [File Manager](File-Manager).

---

## Shortcuts

Every keyboard shortcut. Click one to assign new keys. See [Keyboard Shortcuts](Keyboard-Shortcuts).

---

## SSH Options

Options set here are added to **every** SSH command, on top of your SSH configuration. Leave a setting at **Not set** to let your configuration decide.

| Setting | What it does |
|---------|--------------|
| **Connect Timeout (s)** | Seconds to wait for a connection |
| **Keepalive** | Detect dropped connections, with **ServerAlive Interval** and **ServerAlive CountMax** |
| **StrictHostKeyChecking** | How unknown host keys are handled |
| **Compression** | Force compression on or off |
| **AddressFamily** | Force IPv4 only or IPv6 only |
| **Additional Options** | Any other OpenSSH option, as keyword and value |
| **Enable SSH connection multiplexing** | Reuse one connection for several tabs (off by default) |
| **Legacy device compatibility** | Allow the older, weaker algorithms some old network devices need |
| **SSH Verbosity (-v)** / **Enable SSH Debug Logging** | More detail for troubleshooting |

**Reset Advanced SSH Settings** restores the defaults. How these combine with your configuration: [Configuration Precedence](Configuration-Precedence). The connection editor and [Advanced Configuration](Advanced-Configuration) show when one of these options overrides a host's own setting.

---

## Security & Credentials

- **Secret storage backend**: where passwords are stored (system keyring, pass, Bitwarden/Vaultwarden through the `bw` CLI or `rbw`, a KeePass database, or SSH Agent Only), with the setup for each
- **Vault lock timeout** and **Saved master password**
- **Default SSH agent** and **Custom agent socket (IdentityAgent)**

See [Credentials](Credentials) and [Security](Security).

---

## Updates

- **Check for updates on startup**: SSH Pilot checks GitHub for a new release when it starts

---

## Plugins

Enable or disable plugins, install one from a file, or remove a user-installed one. **Docker Console** is off by default. See [Plugins](Plugins), [Docker Console](Docker-Console) and [Protocols](Protocols).

---

## Command Snippets

- **Insert Only (no execute)**: paste a snippet into the terminal without running it

Snippets themselves are managed in the snippets panel. See [Snippets](Snippets).

---

## Advanced

| Setting | What it does |
|---------|--------------|
| **Operation Mode** | **Default Mode** uses `~/.ssh/config`; **Isolated Mode** keeps SSH Pilot's connections separate ([Isolated Mode](Isolated-Mode)) |
| **Background Service** | the background service that runs your sessions and transfers while SSH Pilot is open: its status, **Restart**, and the **Idle shutdown** time |
| **Log Level** | Info, or Debug for troubleshooting |

---

## Next Steps

- [Keyboard Shortcuts](Keyboard-Shortcuts): complete shortcut reference
- [Credentials](Credentials): set up password storage
- [Isolated Mode](Isolated-Mode): operation modes
- [Backup](Backup): save and restore your settings
