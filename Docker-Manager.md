# Docker Container Manager

Managing remote Docker containers usually involves typing `docker ps`, `docker logs`, and `docker restart` repeatedly in the terminal. SSH Pilot brings a clean, graphical Docker Manager right into your workflow.

---

## 1. What is the Docker Manager?

The Docker Manager is a GUI tab that connects to the Docker daemon on your remote server and allows you to view and control containers visually. 

**Crucially, it is 100% secure.** You do **not** need to expose Docker to the internet (e.g., via TCP port 2375). SSH Pilot talks to Docker over your existing, encrypted SSH connection by forwarding the local Unix socket.

---

## 2. Accessing the Docker Manager

1. Ensure the remote server actually has Docker installed and running.
2. The user you connect as must have permission to interact with Docker (they must be in the `docker` group, or you must connect as `root`).
3. Right-click the server in the SSH Pilot sidebar.
4. Select **Manage Docker Containers**.
5. A new tab will open, querying the remote server for its container list.

---

## 3. Managing Containers

Once the Docker Manager is open, you will see a list of all containers (Running, Stopped, Paused, etc.).

### Viewing Stats
The list displays the container Name, Image, Status, and Port mappings at a glance.

### Context Actions
Right-click on any container to perform actions:
- **Start / Stop / Restart**: Instantly change the container state.
- **Pause / Unpause**: Temporarily freeze container execution.
- **Delete**: Remove a stopped container.

### Viewing Logs
Instead of typing `docker logs -f <container>`, simply right-click a container and select **View Logs**. A read-only terminal window will open, streaming the live logs from that specific container directly to your screen.
