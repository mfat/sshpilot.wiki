# Connections

This guide covers everything about creating, editing, organizing, and managing your SSH connections in SSH Pilot.

---

## How Connections Work

SSH Pilot reads your existing `~/.ssh/config` file to discover servers. When you connect, it uses your system's native OpenSSH client. This means every SSH feature you use in the terminal -- `ProxyJump`, custom keys, port forwarding -- works automatically in SSH Pilot.

---

## Creating a New Connection

1. Click **+** at the top of the sidebar, press `Ctrl+Shift+N` (`Cmd+N` on macOS), or choose **New Connection** in the main menu.
2. On the **Connection** page, fill in at least:

| Field | What to enter | Example |
|-------|---------------|---------|
| **Protocol** | SSH, or another [protocol](Protocols) | `SSH` |
| **Name (optional)** | The alias you will use (`ssh <name>`); one word, no spaces | `web-prod` |
| **Hostname / IP address** | Server IP or domain | `192.168.1.100` |
| **Port** | Default 22 | `22` |
| **Username** | Your login name | `ubuntu` |

   Under **Organize** you can pick a **Group** and add **Tags**.
3. Click **Save** or press `Ctrl+S` (`Cmd+S`). The connection appears in your sidebar and as a `Host` block in `~/.ssh/config`.

---

## Editing a Connection

Right-click the connection and choose **Edit**, change what you need, and click **Save**.

The editor checks every change with OpenSSH before saving. It shows what a connection would really use, including settings it **inherits** from other blocks such as `Host *` or an included file. If a value you set here has no effect, because an earlier block sets it first, the field says so and names the line that wins. Your edit is kept; SSH Pilot never moves or rewrites other blocks for you. To change those other blocks, follow the **Advanced Configuration** button on the notice. [Configuration Precedence](Configuration-Precedence) explains the rules.

**Shared Host lines.** If a block names several hosts (`Host web1 web2`), the editor says so and offers **Edit for All** or **Edit Separately**. Separately gives this host a block of its own.

---

## The Connection Editor

The editor has a sidebar of pages, with a search field at the top that finds any setting. A mark on a page means a setting on it is overridden.

### Connection

Protocol, name, address, port and username, plus **Group** and **Tags**. The people button next to **Username** links a [Login Profile](Login-Profiles).

### Authentication

How SSH Pilot logs in. The page shows the block's own lines; nothing is hidden behind a "key or password" mode.

- **Profile**: link the connection to a [Login Profile](Login-Profiles), choose **Inherit from group**, or **Don't use a profile**. **Manage Profiles…** edits them in place.
- **Authentication methods**: the five methods OpenSSH knows: Keys (publickey), Keyboard-interactive (PAM, one-time codes), Password, Kerberos (GSSAPI) and Host-based. Tick the methods to try and drag them (or use the row menu, or `Alt+Up` / `Alt+Down`) into order. They are tried from the top. **Reset** goes back to the order your OpenSSH configuration sets.
- **OpenSSH will try:** appears when the order OpenSSH will actually use differs from the one set here, for example because `Host *` decides first. It turns red when no method can work.
- **SSH Keys**: the keys this host offers (`IdentityFile`). Pick from keys on disk or in your agent, or **Browse…**. **Certificates** works the same way for `CertificateFile`.
- **Key handling**: **Only offer listed identities** (`IdentitiesOnly`), **Add keys to agent**, and **Forward agent**.
- **Password**: a saved password, kept in your [credential store](Credentials). A saved password shows as dots: the eye button reveals it, typing replaces it, and erasing it removes it when you save.
- **Agent and hardware keys**: `IdentityAgent`, a **PKCS#11 provider** and a **FIDO security key provider**.

If a server refuses every method you allowed, the failed connection now tells you that your own settings left those methods out, instead of a generic error.

### Routing

Jump hosts (`ProxyJump`) and the proxy command (`ProxyCommand`), with a picture of the route: this computer, each jump host, then the destination. Drag the jump host cards to reorder them, or remove one. A route the host inherits from another block is shown dimmed, with where it comes from. OpenSSH uses only one of jump hosts and proxy command; the page tells you if one has no effect.

### Port Forwarding

Local, remote and dynamic (SOCKS) forwards. Each rule shows this computer on the left and the server on the right, with an arrow pointing the way the traffic goes and a mark on the side that listens. Also here: **X11 Forwarding**, and **Exit if port forwarding fails**.

### Commands

- **Port Knocking and Pre-Connect**: either a built-in **port knock sequence** (`7000,8000,9000`, `:udp` for UDP, no tool to install) or a **pre-connect command** run locally (`fwknop -n %h`, a VPN dial-up, a cloud firewall rule) with `%h`/`%p`/`%u` tokens, a **Test** button, a timeout, and an optional "do not connect if it fails".
- **SSH Commands**: **Local Command** (`LocalCommand`) and **Remote Command** (runs on the server at login, for example `tmux`).

Examples: [Commands & Port Knocking](Connection-Commands).

### Extra Options

Any other OpenSSH directive for this host, as keyword and value. **Inherited Options** lists what the host gets from other blocks.

### Wake on LAN

**MAC address**, optional **Broadcast IP** and **WoL port**, and **Wake before connecting**.

### Advanced Configuration

The last row of the sidebar opens [Advanced Configuration](Advanced-Configuration) at this host's block, for host patterns, `Match` blocks and everything else the editor does not cover.

---

## Middle-Click Shortcuts

You can use the middle mouse button for quick actions in the sidebar:

- **Middle-click a connection** -- Opens the connection in a new tab (same as `Ctrl+Enter`)
- **Middle-click a group** -- Opens all connections in that group, each in its own tab. If the group has many connections, you will be asked to confirm first.

This works anywhere in the connection list without needing to open a context menu.

---

## Organizing Connections

### Groups

Groups let you organize connections into folders:

1. Right-click a connection in the sidebar
2. Select **Move to Group** > **New Group**
3. Enter a group name and pick a color

**Tips:**
- Groups can be nested (group within a group)
- You can drag connections between groups

### Right-clicking a group

Right-click a group header to access:
- **Edit Group** -- Change the group name and color
- **Open in Split View** -- Open all connections in the group in a split view
- **Run Command** -- Execute a command on all connections in the group
- **Ungroup** -- Move the group's connections to the root level (nested groups only)
- **Delete Group** -- Remove the group (connections are kept, just ungrouped)

### Right-clicking a tag

Right-click a tag in the sidebar to access:
- **Rename Tag** -- Change the tag name
- **Open in Split View** -- Open all connections with that tag in a split view

### Colors

Each group can have a color (red, blue, green, orange, purple, cyan, or gray). The color appears as:
- A badge next to the group name
- A colored bar behind connections in that group
- Optionally, a tinted terminal background

Configure group colors in **Settings → Appearance → Group Appearance**.

### Tags

Tags create virtual groups without moving connections:

1. Right-click a connection
2. Select **Add Tag**
3. Enter a tag name

Tags appear as filter buttons in the sidebar. Click a tag to show only connections with that tag.

---

## Sorting Connections

Click the sort button in the sidebar and pick from its menu:

- **Manual order** -- the order you arranged (drag rows by their grip to reorder)
- **Name (A-Z)** / **Name (Z-A)** -- alphabetical by display name

---

## Searching Connections

Press `Ctrl+F` (`Cmd+F` on macOS) to focus the sidebar search bar. Type to filter connections by name, hostname, or tags.

You can also use the **Omni-search** by pressing `Shift+Shift` (double-tap Shift) to search connections, snippets, and actions all at once.

---

## Deleting Connections

1. Right-click the connection in the sidebar
2. Select **Delete**
3. Confirm the deletion

You can also select multiple connections with `Ctrl+click` and press `Delete` to remove them all at once.

---

## Right-Click Context Menu

Right-click a connection in the sidebar to see all available actions:

### Connection actions
- **Open in new tab** -- Connect in a new terminal tab
- **Edit** -- Open the connection editor
- **Open in Split View** -- Add this connection to a split-view tab
- **Run Command on Host** -- Execute a remote command (SSH connections only)
- **Duplicate** -- Create a copy of this connection
- **Copy Address** -- Copy the hostname/IP to clipboard
- **Copy SSH Command** -- Copy the full `ssh user@host` command to clipboard
- **Advanced Configuration** -- Open this connection's block in [Advanced Configuration](Advanced-Configuration)
- **Dashboard…** -- Live CPU, memory, disk and network figures for the server ([Dashboard](Dashboard))

### File & key actions
- **Manage Files** -- Open the SFTP file manager
- **Copy Key to Server** -- Deploy your public key (ssh-copy-id)
- **Manage authorized_keys…** -- Edit the remote authorized_keys file ([Authorized Keys](Authorized-Keys))

### Network actions
- **Wake on LAN** -- Send a magic packet to wake the server (only if a MAC address is configured)
- **Open in System Terminal** -- Open the connection in your external terminal app (SSH connections only)

### Group actions
- **Move to Group** -- Move the connection to an existing group
- **Copy to Group** -- Add the connection to a group without removing it from its current location
- **Ungroup** / **Remove from Group** -- Remove the connection from its group

### Start page
- **Pin to Start Page** -- Pin the connection to the welcome page for quick access
- **Unpin from Start Page** -- Remove the pin

### Plugin actions
- **Docker Console** -- Open the Docker/Podman manager for this host (if the plugin is enabled)

### Delete
- **Delete** -- Remove the connection (asks for confirmation)

---

## Multi-Select Actions

Select multiple connections with `Ctrl+click` (or `Cmd+click` on macOS), then right-click:

- **Open New Connections** -- Open each selected connection in a new tab
- **Open in Split View** -- Open all selected connections in a split view
- **Run Command on Hosts** -- Execute the same command on all selected servers (if all support remote commands)
- **Wake on LAN** -- Wake all selected servers that have MAC addresses configured
- **Move to Group** / **Copy to Group** / **Ungroup** -- Batch group operations
- **Assign Login Profile…** -- Link all selected connections to a [Login Profile](Login-Profiles) with a diff preview before applying
- **Pin to Start Page** / **Unpin from Start Page** -- Batch pin operations
- **Delete** -- Delete all selected connections

---

## Viewing Effective SSH Config

To see exactly what OpenSSH will use for a server, right-click the connection and choose **Advanced Configuration**, then open the **Effective** view. It lists every option with its final value and the line it comes from. See [Advanced Configuration](Advanced-Configuration).

---

## Next Steps

- [Login Profiles](Login-Profiles) -- Reusable authentication bundles
- [Advanced Configuration](Advanced-Configuration) -- Patterns, Match blocks and the effective configuration
- [Terminal](Terminal) -- Tabs, split view, broadcast mode
- [Commands & Port Knocking](Connection-Commands) -- Pre-connect hooks, port knocking, local & remote commands
- [File Manager](File-Manager) -- Browse and transfer files
- [Key Management](Key-Management) -- Generate and deploy SSH keys
- [Authorized Keys](Authorized-Keys) -- Local and remote authorized_keys editors
- [Known Hosts](Known-Hosts) -- Host key fingerprints
- [Credentials](Credentials) -- Store passwords securely
- [Protocols](Protocols) -- Telnet, Serial, Mosh, Docker exec, Kubernetes
- [Groups](Groups) -- Organize connections into folders
