# Interface & Navigation

SSH Pilot features a highly productive, minimalist interface built with GTK4. It is designed to be easily navigable using either a mouse or keyboard shortcuts.

---

## 1. The Main Window Components

### The Sidebar (Host List)
On the left side of the window is your connection list. 
- **Filtering & Search**: Use the search bar at the top (`Ctrl+F` / `Cmd+F`) to instantly filter your hosts by name, hostname, or tags.
- **Grouping**: Right-click on a host to assign it to a group or give it a custom color. Groups behave like folders, allowing you to organize hundreds of servers cleanly.
- **Context Menu**: Right-clicking a host provides quick access to actions like opening the SFTP manager, copying keys via `ssh-copy-id`, or editing connection details.

### The Terminal Area
The large pane on the right is your terminal workspace.
- **Tabs**: Each connection opens in its own tab at the top. You can cycle through tabs using `Alt+Left/Right` or `Ctrl+Tab`.
- **Local Terminal**: You can open a local shell tab at any time by pressing `Ctrl+Shift+T` (`Cmd+Shift+T` on macOS).

---

## 2. Split View (Multi-Terminal)

For advanced users, SSH Pilot supports splitting the terminal view so you can see multiple servers simultaneously.

**How to use Split View:**
1. Connect to your first server.
2. Right-click on the tab header and select **Split Right** or **Split Down**.
3. Alternatively, drag and drop a tab to the edge of the window to split the view.

This is extremely useful when tailing logs on one server while issuing commands on another.

---

## 3. Keyboard Navigation

SSH Pilot is designed for efficient keyboard navigation. You can view all shortcuts in the application by pressing `Ctrl+Shift+/` (`Cmd+Shift+/` on macOS).

> [!TIP]
> If you use text expanders (like Espanso) or a tiling window manager and experience conflicts, you can enable **Terminal Passthrough Mode** in the Preferences. This disables most GUI shortcuts and passes keys directly to the terminal.

### Essential Shortcuts

| Action | Linux/Windows | macOS |
|--------|---------------|-------|
| **Preferences** | `Ctrl+,` | `Cmd+,` |
| **New Connection** | `Ctrl+N` | `Cmd+N` |
| **Search/Filter Sidebar** | `Ctrl+F` | `Cmd+F` |
| **Focus Sidebar List** | `Ctrl+L` | `Cmd+L` |
| **Quick Connect** | `Ctrl+Alt+C` | `Cmd+Alt+C` |
| **Open in New Tab** | `Ctrl+Enter` | `Cmd+Enter` |
| **Open Local Terminal** | `Ctrl+Shift+T` | `Cmd+Shift+T` |
| **Toggle Sidebar** | `F9` or `Ctrl+B` | `F9` or `Cmd+B` |
| **Next / Previous Tab** | `Alt+Right / Left`| `Alt+Right / Left`|
| **Close Tab** | `Ctrl+F4` | `Cmd+F4` |
| **Zoom In / Out** | `Ctrl+= / -` | `Cmd+= / -` |
| **Copy / Paste** | `Ctrl+Shift+C / V`| `Cmd+C / V` |

---

## 4. Broadcast Mode

If you have multiple tabs open and need to run the same command on all of them simultaneously (e.g., updating packages across a cluster):
1. Press `Ctrl+Shift+B` (`Cmd+Shift+B` on macOS).
2. A broadcast bar will appear at the bottom.
3. Type your command and press `Enter`. The command will be sent to all active terminal tabs.
