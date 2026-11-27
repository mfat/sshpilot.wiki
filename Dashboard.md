# Dashboard

The **Dashboard** shows what is happening on a server at a glance: CPU, memory, disks, network and services, refreshed live. It runs over your normal SSH connection; nothing has to be installed on the server.

<p align="center">
<img src="https://raw.githubusercontent.com/mfat/sshpilot/main/screenshots/dashboard.webp" alt="Server dashboard with CPU, memory and disk usage" width="90%" />
</p>

---

## Opening it

- Right-click a connection in the sidebar and choose **Dashboard…**
- Or click the **Dashboard** button on the connection's row. Turn the button on in **Settings → Sidebar → Row Buttons → Dashboard Button**.

The dashboard opens as a tab. It works for SSH connections (any connection that can run remote commands).

---

## What it shows

| Tab | Contents |
|-----|----------|
| **Overview** | Hostname, operating system, kernel, processor, uptime and boot time, load average, memory and the root filesystem |
| **Resources** | CPU, memory, disk and load, how much time is spent waiting, and processes |
| **Storage** | Filesystems and mount points with their usage |
| **Network** | Interfaces with their rates, default gateway and DNS servers |
| **Traffic** | Received and transmitted bandwidth per interface, and remote sessions |
| **System** | Distribution and architecture, running services and failed units, logged-in users, listening services, and SSH host keys with their fingerprints |

Usage is colored the same way everywhere: green while there is room, amber as it runs low, red when it is nearly full. A value the server does not report is shown as **N/A**, not as zero. Long lists can be expanded to show everything.

**Web interfaces.** If the server listens on a port that usually serves a web page (80, 443, 8080 and similar), the **System** tab offers to open it in your browser. When the service only listens on the server's own loopback address, it is reached through an SSH tunnel.

Click **Refresh** to gather everything again.

---

## Related

- [Connections](Connections)
- [Sidebar](Sidebar): row buttons
- [Docker Console](Docker-Console): containers on a server
