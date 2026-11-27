# File Manager

SSH Pilot includes a built-in two-pane SFTP file manager, so you can browse, edit and move files without leaving the app. Each pane can show your own computer or any saved server, so it also copies files directly between two servers.

<p align="center">
<img src="https://raw.githubusercontent.com/mfat/sshpilot/main/screenshots/file-manager.webp" alt="Two-pane SFTP file manager" width="90%" />
</p>

---

## Opening the File Manager

- **Keyboard:** `Ctrl+Shift+O` (`Cmd+Shift+O` on macOS) while a connection is selected or focused
- **Sidebar:** right-click a server and choose **Manage Files**, or click the folder button on its row
- **Terminal tab:** right-click the tab and choose **Manage Files**. This also works for a terminal you opened by typing `ssh user@host` in the search box.
- **Main menu:** **Manage Files**

The file manager opens as a tab. To open it in a window of its own every time, turn on **Settings → File Management → Open File Manager in Separate Window**.

---

## The Layout

By default the **left pane** shows this computer and the **right pane** shows the server you opened it for.

- **Choose what a pane shows:** click the title at the top of a pane and pick **This Computer** or any saved server. With two servers you can copy straight from one to the other.
- **One pane or two:** use the one/two-pane switch in the toolbar, press `F3`, or right-click the tab and choose **Hide Left Pane** / **Show Left Pane**. **Settings → File Management → Start With One Pane** opens new file managers with just the remote pane.
- **View options:** the pane's view menu switches between list and grid view, sets the icon size and sort order, and has **Show Hidden Files** (`Ctrl+H`; `Shift+Cmd+.` on macOS). Each pane remembers its own setting.

### Terminals under the panes

A file manager tab can show a terminal under each pane: a remote shell under the server pane, a local one under your computer's pane. The terminal button under a pane shows or hides its terminal.

In **Settings → File Management → Terminal Panes**:

| Setting | What it does |
|---------|--------------|
| **Visible Terminals** | Which terminals open with a new file manager tab: None, Remote, Local, or Local and Remote |
| **Follow Folder Navigation** | When you open a folder in a pane, the terminal under it changes to that folder too |

### Its own window

Right-click the tab and choose **Open in New Window** to move the file manager, with its terminals and running transfers, into a separate window. **Move Back to Tab** returns it. Nothing reconnects in either direction.

---

## Navigating

- Double-click a folder to open it; **Back**, **Forward** and **Parent Folder** are in the toolbar
- Type a path in the path bar (`Ctrl+L` / `Cmd+L` focuses it)
- `Tab` switches between the panes
- `F5` or `Ctrl+R` (`Cmd+R`) refreshes
- **Select Items Matching** selects by pattern, for example `*.log`

---

## Copying and Moving Files

### Drag and drop

Where you drag to decides whether a drag **copies** or **moves**. The pointer shows which one will happen before you let go.

| Drag | Default | To do the other |
|------|---------|-----------------|
| Between this computer and a server (upload / download) | Copy | — |
| Between two different servers | Copy | Hold `Shift` to move |
| Within one pane, or between two panes on the same server | Move | Hold `Ctrl` to copy |

### Copy, cut and paste

Select files, press `Ctrl+C` (copy) or `Ctrl+X` (cut), switch to the other pane and press `Ctrl+V`. When both panes show servers, **Copy to Other Pane** copies the selection across in one step.

### Moving within one server is instant

A move within one server is a simple rename on the server, as `mv` does. Even multi-gigabyte files and large folders move in a moment, and nothing is downloaded. The file manager only copies and deletes when the server cannot rename across the two locations (different disks).

### Existing files are never silently replaced

If files with the same names already exist at the destination, you are asked whether to **Skip Existing** or **Replace All**. A file that appears at the destination while a transfer is running is never overwritten.

---

## Transfers

Transfers run in the background, so you can keep browsing while they run.

- A **transfer button** appears at the end of the toolbar with the first transfer. Its progress ring fills as the work goes on, and the file manager's **tab** shows the same ring, so you can follow a transfer from another tab.
- Click it for the list of transfers: the current file, progress, speed and time left, with **Cancel**. Finished downloads offer **Show in Files**, and failures offer **Details**. **Clear Finished** tidies the list.
- **Settings → File Management → Concurrent Transfers** sets how many transfers run at once.
- Closing a file manager (or quitting) while transfers run asks first. If you choose **Cancel Transfers and Close**, the transfers stop cleanly and partial files are removed from the destination. **Keep Transferring** leaves everything running.

---

## File Operations

Right-click a file or folder:

| Action | What it does |
|--------|--------------|
| **Open** | Open a folder, or a local file in its default app |
| **Edit** | Open a text file in SSH Pilot's editor and save it straight back to the server |
| **Download** / **Upload…** / **Copy to Other Pane** | Transfer the selection |
| **Cut** / **Copy** / **Paste** | As in any file manager |
| **Rename…** | Rename the item (`F2`) |
| **Delete** | Remove it (`Delete`) |
| **Copy Location** | Copy the item's path |
| **Properties…** | Size, dates, owner and group (shown by name), and permissions, which you can change there (`Ctrl+I`) |

Right-click an empty area for **New Folder** (`Ctrl+Shift+N`), **New File**, **Open in Terminal** (a terminal in the current folder), **Paste** and **Select All**.

---

## Flatpak: access to your files

In the Flatpak version, the left pane can only see folders you give it access to. Use **Request Access** to pick a folder; the access is remembered.

---

## Quick SCP Transfers

For a one-off transfer without the file manager, there is a **legacy SCP** dialog: open Omni-search (`Shift` twice), type `scp`, choose **Transfer Files with SCP** and a connection, then **Upload** or **Download**.

---

## Permissions Note

The file manager works with the permissions of the user you connected as. A standard user cannot change files in `/etc/` or other system folders through it; use the terminal and `sudo` for that.

---

## Next Steps

- [Connections](Connections): set up servers
- [Key Management](Key-Management): deploy SSH keys for passwordless login
- [Terminal](Terminal): work with multiple terminals
- [Keyboard Shortcuts](Keyboard-Shortcuts)
