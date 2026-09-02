# Main Window

This page explains the layout of SSH Pilot's main window and how to navigate it.

<p align="center">
<img src="https://raw.githubusercontent.com/mfat/sshpilot/main/screenshots/main-window.png" alt="Main window" width="90%" />
</p>

---

## Window Layout

SSH Pilot's window has three main areas:

### 1. Header Bar (Top)

The bar at the very top of the window contains quick-access buttons. You can customize which buttons appear in **Preferences > Interface**.

By default, you will see:

| Button | What it does |
|--------|--------------|
| **Sidebar toggle** | Show or hide the sidebar |
| **Split view** | Open a split-view tab |
| **Snippets** | Toggle the command snippets panel |
| **Terminal theme** | Change the terminal color scheme |
| **Local terminal** | Open a local shell tab |
| **Theme menu** | Switch between light, dark, or system theme |

### 2. Sidebar (Left Panel)

The sidebar lists all your SSH connections. You can:

- **Search** -- Click the search bar or press `Ctrl+F` to filter connections by name or hostname
- **Connect** -- Double-click a server or press `Enter` to open a terminal tab
- **Organize** -- Right-click to create groups, assign colors, or edit connections
- **Toggle** -- Press `F9` (or `Cmd+B` on macOS) to show or hide the sidebar

The sidebar has two display modes:
- **Full** -- Shows connection names, hostnames, and status (default)
- **Minimal** -- A narrow icon-only strip showing initials or icons

You can configure the sidebar mode in **Preferences > Interface > Sidebar**.

### 3. Tab Area (Center)

The large center area is your workspace. It uses a tabbed interface where each tab holds:

- A terminal session (SSH or local)
- A split view with multiple terminals
- A file manager
- A plugin page (e.g., Docker manager)

---

## The Welcome Page

When you first open SSH Pilot (or close all tabs), you will see the welcome page. It provides:

- A prominent **New Connection** button
- Quick action buttons for local terminal and SSH config editor
- Keyboard shortcut hints
- Links to documentation and help

---

## Opening Tabs

There are several ways to open new tabs:

| Action | Shortcut |
|--------|----------|
| Connect to a server | Double-click in sidebar, or `Enter` |
| Force open in new tab | `Ctrl+Enter` (even if a tab already exists) |
| Local terminal | `Ctrl+Shift+T` |
| Split view | Header bar button, or drag a tab to the edge |
| File manager | `Ctrl+Shift+O` |
| Snippets panel | Header bar button |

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

The first tab (labeled "Start") is pinned and cannot be closed. It always shows the welcome page. You can switch back to it at any time by clicking it.

---

## Next Steps

- [Connections](Connections) -- How to create, edit, and organize your servers
- [Terminal](Terminal) -- Tabs, split view, and terminal features
- [Keyboard Shortcuts](Keyboard-Shortcuts) -- Complete shortcut reference
