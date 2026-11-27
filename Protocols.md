# Protocols

Besides SSH, SSH Pilot can open other connection types through built-in protocol plugins. Create them from the connection editor by choosing a **Protocol**, then fill in the fields for that type.

---

## Creating a Non-SSH Connection

1. Click **+** in the sidebar (or press `Ctrl+Shift+N` / `Cmd+N` on macOS)
2. In the connection editor, open the **Protocol** dropdown
3. Select **RDP**, **Telnet**, **Serial**, **Mosh**, **Docker/Podman**, or **Kubernetes**
4. Fill in the protocol-specific fields and a display name
5. Click **Save**

Each protocol shows only the fields and pages it uses; SSH-only pages (Authentication, Routing, Port Forwarding, Extra Options) are hidden for the others.

If you connect to something that is not saved (for example by typing a target in the search box), SSH Pilot offers to save it, for every protocol, not only SSH.

---

## RDP

Remote desktops on Windows machines, or Linux machines running `xrdp`, through **FreeRDP 3**.

- **Open in**: **Tab when possible** (the default) shows the desktop inside an SSH Pilot tab, **Tab** always does, **FreeRDP window** uses FreeRDP's own window. A connection that uses an option the tab does not support opens in FreeRDP's window.
- **Login**: **Username**, **Domain** and **Password**. A saved password is never put on the command line, where other local users could see it.
- **Display**: **Scale mode** (Resize desktop, Fit window, Original size or Full screen), **Window size**, **Remote desktop scaling**, **Use all monitors**.
- **Sharing**: **Share clipboard**, **Play remote audio locally**, **Share microphone**, **Share printers**, and a **Shared folder**.
- **Security**: **Security** (Negotiate, NLA, TLS or legacy RDP), how the **Server certificate** is checked (**Ask when unknown or changed** by default, Trust on first use, or Ignore), **Connect to the console session**, and an **RD Gateway** with its own username and domain.
- **FreeRDP client**: Automatic, **SDL** (Wayland, macOS) or **X11**. **Extra FreeRDP arguments** passes anything else.

**Requirements:** FreeRDP 3 (`xfreerdp3` or `sdl-freerdp3` on Debian, Ubuntu and Arch; `xfreerdp` / `sdl-freerdp` on Fedora and Homebrew). The in-tab view is included in the Flatpak, AppImage and distribution packages.

---

## Telnet

Plain Telnet sessions for devices and legacy hosts that still speak Telnet.

Typical fields:
- **Hostname** / address
- **Port** (often `23`)

Use only on trusted networks -- Telnet is not encrypted.

---

## Serial

Local serial console sessions (USB-serial adapters, BMC consoles, etc.).

Typical fields:
- **Device** -- path such as `/dev/ttyUSB0` or `/dev/ttyACM0`
- **Baud rate** -- e.g. `115200`

SSH Pilot uses tools available on your system (such as `picocom` or `screen`) to open the port. **Backspace key sends** picks what Backspace sends (DEL or BS), for devices that expect one or the other.

---

## Mosh

[Mosh](https://mosh.org/) (Mobile Shell) is useful on unreliable or roaming networks. It bootstraps over SSH, then keeps a UDP session that survives IP changes and brief disconnects.

Requirements:
- `mosh` client on your machine
- `mosh-server` on the remote host
- Working SSH access to start the session

Fill in the usual host/user details; Mosh uses SSH to launch the server side.

---

## Docker / Podman

Opens an interactive shell inside a running container with `docker exec` or `podman exec` (not the full [Docker Console](Docker-Console) GUI).

Typical fields:
- **Container** -- name or ID (required)
- **Command** -- shell to run (default `sh`)
- **Runtime** -- `docker` or `podman`
- **Daemon host** (advanced) -- e.g. `ssh://user@host` or `tcp://host:2375`
- **User** / **Working directory** (advanced)

Requires the chosen runtime on the machine where the command runs.

---

## Kubernetes

Opens a shell in a pod with `kubectl exec`.

Typical fields:
- **Pod** (required)
- **Container** -- optional; default container if omitted
- **Namespace**
- **Context** / **Kubeconfig**
- **Command** -- default `sh`

Requires `kubectl` configured for your cluster.

---

## Docker Console vs Docker Protocol

| | Docker Console | Docker/Podman protocol |
|-|----------------|------------------------|
| **What it is** | Management GUI for Local or SSH hosts (containers, images, logs, compose) | A saved connection that execs into one container |
| **Where** | Tools menu / connection right-click / host picker (**Local** or SSH) | Connection editor → Protocol |
| **Default** | Disabled until you enable the plugin | Protocol plugin on by default |

See [Docker Console](Docker-Console) for the console, and [Plugins](Plugins) to enable it.

---

## Tips

- Keep protocol plugins enabled only if you use them -- disable unused ones in **Settings > Plugins**
- Non-SSH connections still appear in the sidebar, groups, Omni-search, and start page pins
- File manager, key copy, and many SSH-only actions stay hidden for protocols that do not support them

---

## Next Steps

- [Connections](Connections) -- Connection editor and organization
- [Plugins](Plugins) -- Enable or disable protocol plugins
- [Docker Console](Docker-Console) -- Full container management GUI
- [Terminal](Terminal) -- Work with sessions after you connect
