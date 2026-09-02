# Connecting & Credentials

SSH Pilot deeply integrates with the native `ssh` mechanics but adds powerful credential management.

## SSH Config Parsing
SSH Pilot acts as a frontend to OpenSSH. It parses `~/.ssh/config` for display purposes, but the actual source of truth during a connection is `ssh -G`. This ensures 100% compatibility with your existing advanced configurations (like `ProxyJump`).

## Credential Managers
Rather than reinventing secure storage, SSH Pilot integrates with tools you already use:
- **libsecret**: The default standard on Linux desktops (GNOME Keyring / KWallet).
- **KeePass**: Integration via `pykeepass`.
- **Bitwarden / Vaultwarden**: Securely sync and fetch passwords.
- **pass**: The standard UNIX password manager.

These identity providers seamlessly supply credentials to SSH Pilot's built-in askpass helper when you launch a connection.
