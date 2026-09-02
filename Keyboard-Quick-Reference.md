# Keyboard Quick Reference

SSH Pilot has been designed with streamlined keyboard navigation in mind. When you launch the app, here's how you can quickly connect to any server:

## The 3-Second Connection

1. Launch SSH Pilot
2. Start typing a server's alias, hostname or IP address. (You do NOT need to click search or type any shortcuts.)
3. Search is done automatically, and you can press Enter to connect to the first matching entry.

## Search from anywhere

To connect to another server, press Ctrl+F or the Shift key twice.
To access Settings, SSH config editor or any other tool, press Shift twice.

---

## The Core Flow

These five actions cover 90% of daily use:

| What you want | How to do it |
|---------------|--------------|
| **Connect to a server** | Start typing on the start page, or `Shift+Shift` + type + `Enter` |
| **Switch between servers** | Click tabs, or `Ctrl+Page Down` / `Ctrl+Page Up` |
| **Open the file manager** | `Ctrl+Shift+O` (while on a terminal tab) |
| **Copy a key to a server** | `Ctrl+Shift+K` |
| **Open a local terminal** | `Ctrl+Shift+T` |

---

## Connecting

| Action | Shortcut | Notes |
|--------|----------|-------|
| Connect (start page) | Type + `Enter` | Fastest method |
| Connect (omni-search) | `Shift+Shift` + type + `Enter` | Works from anywhere |
| Connect (sidebar) | `Enter` | On selected connection |
| Force new tab | `Ctrl+Enter` | Opens even if a tab exists |
| Middle-click connection | Middle mouse | Opens in new tab |
| Middle-click group | Middle mouse | Opens all connections in group |

---

## File Management

| Action | Shortcut |
|--------|----------|
| Open SFTP file manager | `Ctrl+Shift+O` |
| Upload file (SCP) | Right-click > Upload File (SCP) |
| Download file (SCP) | Right-click > Download File (SCP) |

In the file manager:
| Action | Shortcut |
|--------|----------|
| Switch panes | `Tab` |
| Refresh | `F5` |
| Copy | `Ctrl+C` |
| Cut | `Ctrl+X` |
| Paste | `Ctrl+V` |
| Go to path | `Ctrl+L` |

---

## Keys & Credentials

| Action | Shortcut |
|--------|----------|
| Copy key to server | `Ctrl+Shift+K` |
| Edit SSH config | Right-click > Edit Connection |
| Manage authorized_keys | Right-click > Manage authorized_keys |

---

## Terminal

| Action | Shortcut |
|--------|----------|
| Copy | `Ctrl+Shift+C` |
| Paste | `Ctrl+Shift+V` |
| Copy on selection | Enable in Settings > Terminal > Mouse |
| Paste on right-click | Enable in Settings > Terminal > Mouse |
| Search in terminal | `Ctrl+Shift+F` |
| Zoom in / out | `Ctrl+=` / `Ctrl+-` |
| Reset zoom | `Ctrl+0` |
| Open local terminal | `Ctrl+Shift+T` |
| Broadcast command | `Ctrl+Shift+B` |

---

## Split View

| Action | Shortcut |
|--------|----------|
| New split view | Header bar button, or drag a tab |
| Add connection to split | Drag from sidebar onto a terminal |
| Navigate panes | Assign keys in Settings > Shortcuts > Split View |
| Resize panes | Assign keys in Settings > Shortcuts > Split View |

---

## Navigation

| Action | Shortcut |
|--------|----------|
| Toggle sidebar | `F9` (or `Cmd+B` on macOS) |
| Search sidebar | `Ctrl+F` |
| Next / previous tab | `Ctrl+Page Down` / `Ctrl+Page Up` |
| Move tab left / right | `Ctrl+Shift+Page Up` / `Ctrl+Shift+Page Down` |
| Tab overview | `Ctrl+Shift+Tab` |
| Close tab | `Ctrl+Shift+W` |
| Fullscreen | `F11` |
| Settings | `Ctrl+,` |
| All shortcuts | `Ctrl+?` |

---

## Right-Click Menu

Right-click any connection in the sidebar for:

- **Open New Connection** -- new terminal tab
- **Edit Connection** -- change settings
- **Open in Split View** -- add to split view
- **Run Command on Host** -- execute a remote command
- **Duplicate Connection** -- copy the connection
- **Copy Address** -- copy hostname to clipboard
- **Copy SSH Command** -- copy `ssh user@host` to clipboard
- **Verify Configuration** -- check SSH config
- **Manage Files** -- open SFTP
- **Copy Key to Server** -- deploy SSH key
- **Manage authorized_keys** -- edit remote authorized_keys
- **Wake on LAN** -- wake a powered-off server
- **Open in System Terminal** -- open in your external terminal
- **Move to Group** / **Copy to Group** / **Ungroup** -- organize
- **Pin to Start Page** -- quick access from start page
- **Delete** -- remove the connection

---

## Omni-search

Open with `Shift+Shift` (double-tap Shift). Type to search:

- **Connection names** -- `web` finds "My Web Server"
- **Hostnames** -- `192.168` finds servers by IP
- **Commands** -- `settings` opens Settings
- **SSH commands** -- `ssh root@server.com` connects directly
- **File transfers** -- `sftp web` opens SFTP for a connection
- **Key deployment** -- `ssh-copy-id web` copies a key

Use `Arrow Up`/`Down` to navigate, `Enter` to select, `Escape` to close.

> **[Full Omni-search guide](Omni-search)** -- detailed examples, ranking, and tips.

---

## Tips for Speed

1. **Trust the search** -- You rarely need to scroll the sidebar. Just type and press Enter.
2. **Middle-click is your friend** -- Middle-click a group to open all its servers at once.
3. **Pin your favorites** -- Right-click important servers and pin them to the start page.
4. **Use omni-search for everything** -- It finds connections, opens settings, runs commands, and more.
5. **Customize shortcuts** -- Go to Settings > Shortcuts to assign your own keys for split view and other actions.
6. **Terminal pass-through** -- If you use text expanders or tiling window managers, enable pass-through in Settings > Terminal > Keyboard.
