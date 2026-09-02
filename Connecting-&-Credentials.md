# Connecting & Credentials

SSH Pilot is built to respect standard Unix tools while bringing a modern GUI wrapper to credential management.

---

## 1. How Connections Work (Under the Hood)

Unlike some graphical clients that reinvent the SSH protocol (which often leads to missing features), **SSH Pilot uses your system's native OpenSSH client**. 

- **SSH Config Parsing**: The app parses your `~/.ssh/config` file to build the sidebar list. 
- **The Source of Truth**: When you actually click "Connect", SSH Pilot queries `ssh -G <hostname>` to ask OpenSSH exactly how it intends to connect. This means **every advanced SSH feature works out of the box**:
  - `ProxyJump` and `ProxyCommand`
  - Custom `IdentityFile` paths
  - `ForwardAgent` and `PortForwarding`
  - Host-specific algorithms

If your SSH config works in the terminal, it works in SSH Pilot.

---

## 2. Password & Key Management

When a server requires a password, or when your SSH key requires a passphrase, the native `ssh` binary tries to ask for it. SSH Pilot intercepts this using a custom graphical **Askpass helper**.

But it gets better: SSH Pilot can remember these credentials for you by securely integrating with popular password managers.

### Supported Credential Managers (Identity Providers)
You can configure your preferred backend in the app **Preferences > Security**.

1. **libsecret (GNOME Keyring / KWallet)**: 
   - *Default on Linux desktop environments.* 
   - Credentials are encrypted by your login password and unlocked automatically when you log into your PC.
2. **KeePass**: 
   - Uses `pykeepass`. Point SSH Pilot to your `.kdbx` file and provide the master password.
3. **Bitwarden / Vaultwarden**: 
   - SSH Pilot securely connects to your Vault API to fetch and store passwords.
4. **pass**: 
   - Integrates with the standard Unix `pass` password manager (using GPG).

### How it works
1. You connect to a server.
2. OpenSSH realizes it needs a password and asks SSH Pilot.
3. SSH Pilot checks your chosen Credential Manager.
4. If the password exists, it is securely fed to OpenSSH without you typing a thing.
5. If it doesn't exist, a graphical dialog appears. If you check "Save password", SSH Pilot stores it in your Credential Manager for next time.

---

## 3. SSH Key Utilities

### Generate a Key
Don't have an SSH key yet? You don't need to drop to the terminal.
Go to **Tools > Generate SSH Key**, pick your encryption standard (Ed25519 is recommended), and SSH Pilot will create it.

### Copy Key to Server (`ssh-copy-id`)
Tired of typing passwords? 
1. Right-click a server in the sidebar.
2. Select **Copy SSH Key to Server**.
3. Select your public key. SSH Pilot will securely transfer it, allowing passwordless login from then on.

---

## 4. Troubleshooting Hostname Divergence
Sometimes, you might see a warning about "Hostname Divergence". This happens when SSH Pilot's display parser reads one thing, but OpenSSH's strict `ssh -G` evaluation resolves a different IP or Hostname. 
**Always trust the `ssh -G` output**, as it is what will actually be used to connect.
