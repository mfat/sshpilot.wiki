# Docker Console

SSH Pilot includes a graphical Docker container manager plugin called **Docker Console**. It connects to the Docker daemon on your remote server and lets you view and control containers -- all securely over SSH.

---

## What It Does

The Docker Console lets you:
- View all containers (running, stopped, paused)
- Start, stop, restart, and delete containers
- View live container logs
- Open an interactive shell inside a container
- See container resource usage (CPU, memory, network)
- Manage images, volumes, and networks
- Run Docker Compose operations

**Security:** Docker is never exposed to the internet. SSH Pilot communicates through your existing encrypted SSH connection.

---

## Prerequisites

Before using the Docker Console, make sure:

1. Docker is installed and running on the remote server
2. The user you connect as has permission to use Docker (they must be in the `docker` group, or you connect as `root`)
3. The Docker Console plugin is enabled (it is disabled by default)

### Enabling the Docker Console plugin

1. Open **Settings** (`Ctrl+,` / `Cmd+,`)
2. Go to **Plugins**
3. Find **Docker Console** in the list and toggle it ON

---

## Opening the Docker Console

There are two ways to open it:

### From the application menu
1. Open the **application menu** (hamburger menu on Linux, **File** menu on macOS)
2. Go to **Tools**
3. Click **Docker Console**
4. Select the server you want to manage (or use the local Docker)

### From the sidebar
1. Right-click a server in the sidebar
2. Select **Docker Console**
3. A new tab opens showing the Docker dashboard

---

## Managing Containers

The Docker Console has several tabs:

### Containers Tab

Shows all containers with their name, image, status, and port mappings.

**To filter containers:**
- Type in the search bar to filter by name or image
- Use the status filter to show only running, stopped, or all containers

**To manage a container:**
- Right-click any container for the context menu

| Action | What it does |
|--------|--------------|
| **Start** | Start a stopped container |
| **Stop** | Stop a running container |
| **Restart** | Restart the container |
| **Pause / Unpause** | Temporarily freeze or resume the container |
| **Delete** | Remove a stopped container |
| **View Logs** | Open a live log stream |
| **Exec Shell** | Open an interactive terminal inside the container |
| **Inspect** | View detailed container configuration |

### Viewing Container Logs

1. Right-click a container
2. Select **View Logs**
3. A terminal tab opens streaming the container's output
4. Use the follow mode to auto-scroll with new log entries

### Opening a Shell in a Container

1. Right-click a running container
2. Select **Exec Shell**
3. A new terminal tab opens with a shell inside the container
4. You now have full interactive access

### Stats Tab

Shows real-time resource usage for all running containers:
- CPU percentage
- Memory usage
- Network I/O

The stats auto-refresh every few seconds.

### Images Tab

View all Docker images on the server:
- Pull new images
- Remove unused images
- View image details

### Volumes Tab

Manage Docker volumes:
- List all volumes
- Remove unused volumes

### Networks Tab

Manage Docker networks:
- List all networks
- View network configuration

### Compose Tab

If Docker Compose is installed, manage your compose stacks from here.

---

## Connecting to a Remote Docker Host

You can manage Docker on a different server than the one you are connected to:

1. Open the Docker Console
2. Use the host picker at the top to select a different SSH connection
3. Docker commands will run over that SSH connection

This is useful for managing Docker on servers where you don't want to expose the Docker socket.

---

## Sudo Support

If your user needs `sudo` to run Docker commands, SSH Pilot will prompt for your sudo password. The password is cached for the session so you don't need to re-enter it.

---

## Troubleshooting

### "Cannot connect to Docker daemon"
- Make sure Docker is running on the server: `systemctl status docker`
- Make sure your user is in the `docker` group: `groups` (check for `docker` in the output)

### "Permission denied"
- Your user needs Docker permissions. Add yourself to the docker group:
  ```bash
  sudo usermod -aG docker $USER
  ```
- Log out and back in for the change to take effect

### "Docker: command not found"
- Docker is not installed on the server. Install it following the official Docker guide for your distribution.

---

## Next Steps

- [Connections](Connections) -- Set up SSH connections to your servers
- [Protocols](Protocols) -- Docker/Podman exec connections vs this console
- [Plugins](Plugins) -- Enable or disable the Docker Console plugin
- [Terminal](Terminal) -- Work with multiple terminals
- [File Manager](File-Manager) -- Transfer files to and from containers
