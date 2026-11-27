# Plain Terminal Mode

Use SSH Pilot more like a normal terminal: open a session, then get the connection list out of the way so the terminal fills the window.

---

## Hide the sidebar right now

1. Open a terminal tab
2. Press `F9` (`Cmd+B` on macOS), or click the **sidebar toggle** in the header bar
3. Press the same again when you need the connection list back

While it is hidden, rest the pointer on the header bar's sidebar button to **peek**: the list floats over the terminal without resizing it, and slides away when you move off. `Ctrl+F` opens it with the search field ready.

---

## Pick a layout

**Settings → General → Layout** offers three ready-made layouts:

| Layout | What you get |
|--------|--------------|
| **Sidebar** | The default: connection list beside your tabs |
| **Start Page Only** | Sidebar hidden; the start page with its search box |
| **Terminal Only** | Sidebar hidden; opens a local shell |

A layout only sets the startup options below, so you can fine-tune it afterwards.

---

## Hide the sidebar automatically

In **Settings → Sidebar → Behavior**:

- **Hide Sidebar on Startup**: start with the list hidden
- **Hide Sidebar When a Terminal Tab Opens**: full-width terminal after any session opens, including local terminals
- **Show When No Tab Is Open**: bring the list back when you close the last tab
- **Peek at the Hidden Sidebar**: shows how to peek (above)

Bring the sidebar back any time with `F9` / `Cmd+B`, the header toggle, or the rail's **Connections** button.

---

## A slimmer list instead

If you want the list visible but smaller, set **Settings → Sidebar → Sidebar Mode** to **Compact** (a title-only flat list).

Fullscreen (`F11`) is separate: it hides the window's chrome, not only the sidebar.

---

## Related

- [Sidebar](Sidebar): the connection list and its settings
- [Terminal](Terminal): tabs, split view, and terminal tips
- [Main Window](Main-Window): overall layout
- [Settings](Settings#sidebar)
