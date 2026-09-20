# Connection Commands & Port Knocking

SSH Pilot allows you to automatically execute commands before, during, or after connecting to a remote host. This is configured in the **Commands** tab of the Connection Editor.

The most common use for pre-connection commands is **Port Knocking** and **Single Packet Authorization (SPA)**, which open firewall access right before SSH connects.

---

<p align="center">
<img src="connection-commands.png" alt="Connection Commands Tab in SSH Pilot" width="90%" /><br/>
<em>Commands configuration tab in the Connection Editor</em>
</p>

---

## The Three Command Types

In the Connection Editor (**right-click a connection > Edit Connection > Commands**), you can configure three distinct command hooks:

| Command | Where it runs | When it runs | Primary Use Cases |
|---------|---------------|--------------|-------------------|
| **Pre-Connection Command** | **Local machine** (client) | **Before** SSH connection starts | Port knocking (`knock`), Single Packet Authorization (`fwknop`), VPN connection, cloud firewall rules |
| **Local Command** | **Local machine** (client) | **After** SSH connection succeeds | Local desktop notifications, launching local tunnels or browser windows |
| **Remote Command** | **Remote server** (host) | **Upon login** on the remote server | Starting a specific tmux/screen session, running a system menu or dashboard |

---

## Configuring Pre-Connection Commands

A **Pre-Connection Command** executes locally on your workstation before SSH dials out.

### How to Configure

1. Right-click the server in the sidebar and select **Edit Connection** (or press `Ctrl+Shift+N` when creating a new server).
2. Click the **Commands** tab.
3. In the **Pre-Connection Command** field, enter the shell command you want to run.
4. Click **Save** (`Ctrl+S` / `Cmd+S`).

### How It Works Under the Hood

- **Storage in `~/.ssh/config`**: SSH Pilot stores this setting directly in your standard SSH config file as a structured comment:
  ```sshconfig
  Host secure-server
      HostName 198.51.100.25
      User admin
      # sshpilot:PreCommand knock 198.51.100.25 7000 8000 9000
  ```
  Because it is saved as a comment, standard OpenSSH command-line tools ignore it safely without errors, while SSH Pilot preserves and recognizes it.
- **Login Shell Execution**: Commands are executed through a login shell (`sh -lc "<command>"`). This ensures your user profile and custom environment (including `PATH` additions like `/usr/local/bin`, `/opt/homebrew/bin`, or user-level directories) are loaded. Shell expansions like `$(which wget)` and environment variables work as expected.
- **Background Execution (Non-Blocking UI)**: The pre-command runs asynchronously in a worker thread. The SSH Pilot user interface remains completely responsive while the command executes.
- **30-Second Timeout**: Pre-connection commands have a strict 30-second timeout to prevent hung processes from blocking connections indefinitely.
- **Vault/Credential Safety**: If your connection uses a password or SSH key stored in a locked vault (such as Bitwarden, KeePass, or master password), SSH Pilot prompts for credentials **before** running the pre-command. This guarantees that time spent entering your password does not cause a short port-knocking firewall window to expire!
- **Non-Fatal Failures**: If a pre-connection command fails or returns a non-zero exit code, SSH Pilot logs the failure and still proceeds with the SSH connection attempt. This ensures that OpenSSH can display standard, descriptive connection diagnostics.

---

## Port Knocking & Single Packet Authorization (SPA)

Port knocking protects SSH servers from internet-wide port scans and brute-force attacks by keeping port 22 closed until a valid knock sequence or encrypted packet is received.

### Example 1: Classic Port Knocking with `knock`

If your server runs `knockd` and requires hitting ports 7000, 8000, and 9000 (TCP) to open port 22:

```bash
knock 198.51.100.25 7000 8000 9000
```

With custom delay or mixed UDP/TCP ports:

```bash
knock -d 100 198.51.100.25 7000:tcp 8000:udp 9000:tcp
```

> [!TIP]
> If your firewall takes a moment to update its iptables/nftables rules after receiving the knock, add a brief delay:
> ```bash
> knock 198.51.100.25 7000 8000 9000 && sleep 1
> ```

---

### Example 2: Single Packet Authorization (SPA) with `fwknop`

`fwknop` implements Single Packet Authorization (SPA), sending an encrypted, replay-resistant packet to authorize temporary access.

If you have a named stanza configured in `~/.fwknoprc`:

```bash
fwknop -n myserver
```

Or specifying the host and options directly:

```bash
fwknop -n myserver --wget-cmd "$(which wget)"
```

---

### Example 3: Cloud Security Group Authorization (AWS / Hetzner / DigitalOcean)

You can automatically whitelist your current dynamic IP address on your cloud provider before connecting:

**AWS EC2 Security Group:**
```bash
aws ec2 authorize-security-group-ingress --group-id sg-0123456789abcdef0 --protocol tcp --port 22 --cidr $(curl -s https://checkip.amazonaws.com)/32
```

**Hetzner Cloud Firewall:**
```bash
hcloud firewall add-rule my-firewall --direction in --protocol tcp --port 22 --source-ips $(curl -s https://ipinfo.io/ip)/32
```

---

### Example 4: VPN or Mesh Network Dial-up

Ensure a VPN tunnel or overlay network is active before connecting:

**Tailscale:**
```bash
tailscale up --accept-routes
```

**WireGuard:**
```bash
sudo wg-quick up wg0
```

---

## Local Command

The **Local Command** field corresponds to the OpenSSH `LocalCommand` option. It runs on your local workstation **after** the SSH connection has successfully connected.

### Requirements

OpenSSH requires `PermitLocalCommand yes` to execute local commands. SSH Pilot configures this automatically when a Local Command is specified.

In `~/.ssh/config`:
```sshconfig
Host my-server
    HostName 198.51.100.25
    PermitLocalCommand yes
    LocalCommand notify-send "Connected to %h"
```

### Common Use Cases

- **Desktop Notifications**:
  ```bash
  notify-send "SSH Pilot" "Connected to %h as %u"
  ```
- **Open Local Browser**:
  If you have a local port forward configured (e.g. `8080:localhost:8080`), you can launch your browser automatically:
  ```bash
  xdg-open http://localhost:8080
  ```

OpenSSH supports tokens in `LocalCommand`:
- `%h` -- Remote hostname
- `%p` -- Remote port
- `%r` -- Remote username
- `%u` -- Local username

---

## Remote Command

The **Remote Command** field corresponds to the OpenSSH `RemoteCommand` option. It runs on the **remote server** immediately upon logging in.

In `~/.ssh/config`:
```sshconfig
Host dev-box
    HostName 198.51.100.25
    RemoteCommand tmux new -A -s main
    RequestTTY yes
```

### Common Use Cases

- **Attach or Create a tmux Session**:
  ```bash
  tmux new -A -s work
  ```
- **Run a System Monitoring Tool**:
  ```bash
  btop
  # or
  htop
  ```
- **Launch a Custom Admin Menu**:
  ```bash
  /usr/local/bin/admin-menu.sh
  ```

> [!NOTE]
> When using interactive commands (such as `tmux`, `htop`, or shell menus), SSH Pilot automatically requests a pseudo-terminal (`RequestTTY yes`) so you can interact with the terminal normally.

---

## Troubleshooting

### Pre-connection command is not finding the binary

- Ensure the required client tool (`knock`, `fwknop`, `aws`, etc.) is installed on your local computer.
- On macOS with Homebrew, SSH Pilot uses a login shell (`sh -lc`), which loads `/opt/homebrew/bin` and `/usr/local/bin`. If the command fails, you can provide the full path to the executable (e.g., `/opt/homebrew/bin/knock`).

### The connection times out despite the knock command

1. **Test from your terminal**: Run the exact knock command in your regular terminal first to confirm that the server firewall responds.
2. **Add a delay**: Sometimes packet filters (like `iptables` or `nftables`) need a fraction of a second to insert the dynamic accept rule. Add `&& sleep 1` to the end of the pre-connection command.
3. **Verify IP detection**: In SPA (`fwknop`), if your client is behind NAT, ensure `fwknop` discovers your public IP correctly (e.g., using `--resolve-http-ip`).

### Checking SSH Pilot logs

Pre-connection execution and output can be inspected in SSH Pilot's debug log:
- Launch SSH Pilot with `--debug` from a terminal:
  ```bash
  sshpilot --debug
  ```
- Look for log lines starting with:
  ```text
  Running pre-connection command
  Pre-connection command: knock ...
  ```

---

## Related Guides

- [Connections](Connections) -- Managing connection profiles and settings
- [Terminal](Terminal) -- Tabs, split view, and session handling
- [Security](Security) -- Credential management and secure storage
- [Port Forwarding](Connections#forwarding) -- Local, remote, and dynamic SOCKS tunnels
