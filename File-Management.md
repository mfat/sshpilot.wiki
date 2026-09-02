# File Management (SFTP & SCP)

SSH Pilot isn't just a terminal emulator; it’s a complete remote management tool. It includes robust file management features via SFTP and SCP, saving you from typing long paths in the terminal.

---

## 1. The Dual-Pane SFTP Manager

When you need to browse, upload, or download multiple files, the graphical SFTP File Manager is your best friend.

### How to access it
- Right-click any server in your sidebar and select **Remote File Manager**.
- Or, while connected in a terminal tab, press `Ctrl+Shift+O` (`Cmd+Shift+O` on macOS) to instantly open the file manager for that active connection.

### Features of the SFTP Manager
The file manager uses a classic "Dual-Pane" layout (like Midnight Commander).
- **Left Pane**: Usually your local filesystem (e.g., your Downloads or Home folder).
- **Right Pane**: The remote server's filesystem.

**Actions you can perform:**
- **Drag and Drop**: Simply drag files from your local desktop file browser into the remote pane to upload them.
- **Context Menus**: Right-click files to Rename, Delete, Create Directory, or change Permissions (chmod).
- **Keyboard Navigation**: 
  - `Tab` switches between the left and right panes.
  - `F5` or `Ctrl+R` refreshes the current directory.
  - `Ctrl+C` (Copy), `Ctrl+X` (Cut), and `Ctrl+V` (Paste) work seamlessly between the local and remote panes.

---

## 2. Quick SCP Transfers

Sometimes you just need to grab one quick file without opening a full dual-pane manager. SSH Pilot integrates SCP directly into the UI.

**Downloading a file:**
1. Right-click the server in the sidebar.
2. Select **Download File (SCP)**.
3. Type the remote path (e.g., `/var/log/nginx/error.log`).
4. Select where to save it locally.

**Uploading a file:**
1. Right-click the server.
2. Select **Upload File (SCP)**.
3. Pick the local file you want to send.
4. Type the destination path on the server (e.g., `/home/user/`).

---

## 3. Permissions and Ownership

Because SSH Pilot leverages the native SSH protocol, the file manager operates with the permissions of the user you connected as. 
- If you connect as a standard user, you cannot modify `/etc/` files through the SFTP GUI unless you have write permissions. 
- If you need `sudo` to edit a file, you must use the terminal tab instead, or connect via an SSH alias that elevates privileges.
