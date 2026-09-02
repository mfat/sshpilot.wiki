# Key Management

SSH Pilot helps you generate SSH keys, deploy them to servers, and manage your key collection -- all without leaving the app.

<p align="center">
<img src="https://raw.githubusercontent.com/mfat/sshpilot/main/screenshots/ssh-copy-id.png" alt="Copy key to server dialog" width="90%" />
</p>

---

## What is an SSH Key?

An SSH key is a pair of cryptographic files that prove your identity to a server. Using keys is more secure and more convenient than passwords -- once a key is deployed, you can log in without typing a password every time.

---

## Generating a New SSH Key

If you don't have an SSH key yet, you can create one in SSH Pilot.

### Step 1 -- Open the Copy Key Dialog
- Right-click a server in the sidebar and select **Copy Key to Server**
- Or press `Ctrl+Shift+K` (`Cmd+Shift+K` on macOS)

### Step 2 -- Choose to Generate
In the dialog, select **Generate new key** instead of using an existing key.

### Step 3 -- Choose a key type
- **ED25519** (recommended) -- Fast, secure, and widely supported
- **RSA 3072+** -- Good compatibility with older systems
- **ECDSA** -- Compact keys

4. Enter a passphrase (optional but recommended for extra security)
5. Click **Generate**

### Step 4 -- Done
Your new key pair is created. The public key (`.pub` file) can now be deployed to any server.

---

## Copying a Key to a Server (ssh-copy-id)

The easiest way to enable passwordless login is to copy your public key to the server.

### Step 1 -- Open the Copy Key Dialog
- Right-click a server in the sidebar and select **Copy SSH Key to Server**
- Or press `Ctrl+Shift+K` (`Cmd+Shift+K` on macOS)

### Step 2 -- Choose Your Key
- Select an existing key from the dropdown list, or
- Click **Browse** to find a specific key file, or
- Select **Generate New Key** to create a new key right here

### Step 3 -- Deploy
Click **Copy Key**. SSH Pilot will:
1. Connect to the server
2. Upload your public key
3. Add it to the server's `authorized_keys` file

You will be prompted for your password one last time. After this, you can log in with your key.

### Step 4 -- Test It
Disconnect and reconnect. You should no longer be asked for a password.

---

## Managing Your Keys

SSH Pilot discovers and lists the SSH keys that your daemon manages. You can see available keys in the **Copy Key to Server** dialog when selecting which key to deploy.

From there you can:
- See key details (type, fingerprint, file path)
- Select a key to deploy to a server
- Generate new keys

---

## Viewing Key Fingerprints

Each SSH key has a unique fingerprint. You can view it in the key manager to verify you are using the right key.

---

## SSH Agent Integration

SSH Pilot can add keys to your SSH agent automatically. This means:
- The key is loaded into memory when you connect
- You only need to enter your passphrase once per session (or not at all if the agent remembers it)

Enable this in the connection editor under **Authentication > Add Keys to Agent**.

---

## Using Hardware Security Keys

SSH Pilot supports PKCS#11 providers for hardware security keys like YubiKey.

To use a hardware key:
1. Edit the connection
2. Go to the **Authentication** tab
3. Select **PKCS#11 Provider**
4. Enter the path to the PKCS#11 library (e.g., `/usr/lib/x86_64-linux-gnu/libykcs11.so`)

---

## Next Steps

- [Credentials](Credentials) -- Store passwords securely
- [Connections](Connections) -- Configure authentication per server
- [Quick Start](Quick-Start) -- Set up your first connection
