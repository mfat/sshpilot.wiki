# Main Window

This page explains the layout of SSH Pilot's main window and how to navigate it.

<p align="center">
<img src="https://raw.githubusercontent.com/mfat/sshpilot/main/screenshots/main-window.png" alt="Main window" width="90%" />
</p>

---

## Window Layout

SSH Pilot's window has four areas:

### 1. The rail (left edge)

A narrow strip of buttons at the window's left edge switches what the window shows:

| Button | What it shows |
|--------|---------------|
| **Connections** | The connection list and your tabs and terminals |
| **Configuration** | [Advanced Configuration](Advanced-Configuration): every block of your SSH configuration, in place of the tabs |
| **Settings** (at the bottom) | Opens [Settings](Settings) |

The rail stays visible when the sidebar is hidden. Clicking the view you are already in hides or shows the sidebar, as `F9` does. Your terminals keep running while you are in the Configuration view; select any tab to come back. A dot on **Configuration** means there are unsaved configuration changes.

### 2. Header Bar (top)

Quick-access buttons. Choose which ones appear in **Settings → General → Header Bar Buttons**:

| Button | What it does |
|--------|--------------|
| **Sidebar toggle** | Show or hide the sidebar. Rest the pointer on it while the sidebar is hidden to float the sidebar over the terminal for a moment. |
| **Split view** | Open a split-view tab |
| **Tab overview** | Show all tabs as thumbnails |
| **Snippets** | Toggle the command snippets panel |
| **Terminal theme** | Change the terminal color scheme |
| **Local terminal** | Open a local shell tab |
| **Theme menu** | Switch between light, dark, or system theme |

The main menu (the button with three lines) has **New Connection**, **New Group**, **New Host Rule…**, **New Local Terminal**, **New Split View**, the SSH tools (**SSH Config Editor**, **Advanced Configuration**, **Known Hosts Editor**, **Login Profiles**, **Manage Local authorized_keys…**), **Sessions**, **Backup/Restore**, **View**, **Tools** (plugin pages) and Settings.

### 3. Sidebar (left panel)

Your connections. Search, connect, organize into groups, or hide it for a wider terminal.

- Hide or show: `F9` (`Cmd+B` on macOS), the header **sidebar toggle**, or the rail
- When the window is too narrow, the sidebar collapses by itself

Full guide: [Sidebar](Sidebar). For a wider terminal, see [Plain Terminal Mode](Plain-Terminal-Mode).

### 4. Tab Area (center)

Your workspace. Each tab holds one of:

- A terminal session (SSH, local, or another [protocol](Protocols))
- A split view with several terminals
- A [file manager](File-Manager)
- A [dashboard](Dashboard) of a server
- A remote desktop ([RDP](Protocols#rdp))
- A plugin page (for example the [Docker Console](Docker-Console))

---

## The Start Page

When you first open SSH Pilot (or close all tabs), you will see the Start Page (accessed with the "home" icon). It provides:

- **Omni-search** -- a search box that finds connections, tools, and settings, and can run SSH commands
- Recently used connections
- Pinned connections
- Links to documentation and help

### Start typing immediately

When the welcome page is visible, the search box is already focused. You can start typing right away:

1. Type a connection name, hostname, or keyword
2. The connection list below filters to show matching entries
3. Press `Enter` to connect to the first match
4. Use `Arrow Up` / `Arrow Down` to navigate through the results
5. Press `Enter` on any result to open it

This means you can launch a connection without touching the mouse -- just type and press Enter.

---

## Opening Tabs

There are several ways to open new tabs:

| Action | Shortcut |
|--------|----------|
| Connect to a server | Double-click in sidebar, or `Enter` |
| Force open in new tab | `Ctrl+Enter` (even if a tab already exists) |
| Local terminal | `Ctrl+Shift+T` |
| Split view | Header bar button, main menu **New Split View**, or drag a tab to the edge |
| File manager | `Ctrl+Shift+O` |
| Snippets panel | Header bar button |

---

## Omni-search

The omni-search is a global search that finds connections, commands, and actions all at once.

### Opening omni-search

- **Double-tap Shift** (`Shift+Shift`) -- the default shortcut
- Or assign a custom shortcut in **Settings > Shortcuts > Omni-search**

When the start page is visible, the omni-search is already docked in the center -- just start typing.

### What it searches

| Type | Examples |
|------|----------|
| **Connections** | By nickname, hostname, or username |
| **Commands** | Settings, SSH config editor, local terminal, new connection |
| **SSH commands** | Type `ssh user@host` to connect directly |
| **Transfer intents** | Type `sftp`, `scp`, or `ssh-copy-id` to open a file transfer for a connection |

### Keyboard navigation

- `Arrow Up` / `Arrow Down` -- Navigate through results
- `Enter` -- Open the selected result
- `Escape` -- Close omni-search

### Examples

- Type `web` to find connections with "web" in the name
- Type `ssh root@192.168.1.1` to connect using a raw SSH command
- Type `sftp my` to open SFTP for a connection named "my-server"
- Type `settings` to open the Settings window

---

## Tab Management

### Switching tabs
- Click any tab in the tab bar at the top
- Press `Ctrl+Page Down` / `Ctrl+Page Up` to cycle through tabs
- Press `Ctrl+Shift+Tab` to open the tab overview (shows all tabs as thumbnails)

### Moving tabs
- Drag a tab to reorder it
- Press `Ctrl+Shift+Page Up` / `Ctrl+Shift+Page Down` to move the current tab left or right

### Closing tabs
- Click the **x** on any tab
- Press `Ctrl+Shift+W` to close the current tab

### Renaming tabs
- Right-click a tab and select **Rename** to give it a custom name

---

## Fullscreen Mode

Press `F11` to toggle fullscreen mode. The header bar will auto-hide when you move your mouse to the top edge of the screen.

Press `F11` or `Escape` to exit fullscreen.

---

## The Start Tab

The **Start** tab shows the welcome page while no other tab is open. It steps aside once you open a connection, and comes back when you close the last tab.

---

## Next Steps

- [Sidebar](Sidebar) -- The connection list
- [Advanced Configuration](Advanced-Configuration) -- The Configuration view
- [Plain Terminal Mode](Plain-Terminal-Mode) -- Hide the list for a wider terminal
- [Connections](Connections) -- How to create, edit, and organize your servers
- [Login Profiles](Login-Profiles) -- Reusable authentication bundles for servers and groups
- [Terminal](Terminal) -- Tabs, split view, and terminal features
- [Omni-search](Omni-search) -- Global search for connections and actions
- [Keyboard Shortcuts](Keyboard-Shortcuts) -- Complete shortcut reference
