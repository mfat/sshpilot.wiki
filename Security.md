This document provides detailed information on how SSH Pilot stores and retrieves credentials.

## Credential Storage Architecture
* **Secure storage backends.** During startup the connection manager attempts to initialize `libsecret` on Linux and falls back to the Python `keyring` abstraction on other platforms, logging when no secure backend is available.【F:sshpilot/connection_manager.py†L969-L995】
* **Linux implementation.** When libsecret is available, passwords are written to the `io.github.mfat.sshpilot` schema with attributes identifying the application, credential type, host, and username. The same schema is reused for passphrases via `askpass_utils`.【F:sshpilot/connection_manager.py†L1492-L1511】【F:sshpilot/askpass_utils.py†L39-L88】
* **macOS/Windows implementation.** If libsecret is not usable, sshPilot stores credentials with the system keyring (e.g., macOS Keychain or Windows Credential Manager) via `keyring.set_password`, using the composite key `<username>@<host>` for lookups.【F:sshpilot/connection_manager.py†L1516-L1556】
* **Failure handling.** When no secure storage backend succeeds, the application logs a warning and returns `False`, leaving the password unset in persistent storage.【F:sshpilot/connection_manager.py†L1524-L1525】
 
## Password Lifecycle
* **Write path.** Saving a connection calls `ConnectionManager.update_connection`, which persists the connection to `ssh_config` and, when a non-empty password is supplied, writes it to the secret storage backend. Clearing the password removes any previously saved credential from both libsecret and keyring.【F:sshpilot/connection_manager.py†L2105-L2147】【F:sshpilot/connection_manager.py†L1558-L1583】
* **Config file output.** The generated SSH config entries only include authentication preferences (e.g., `PreferredAuthentications`) and never the password itself, ensuring `~/.ssh/config` does not expose credentials.【F:sshpilot/connection_manager.py†L1652-L1753】
* **Removal.** Deleting a connection also triggers `delete_password`, providing best-effort cleanup of the stored secret.【F:sshpilot/connection_manager.py†L2170-L2195】
 
## Password Retrieval and Use
* **Terminal sessions.** When launching a terminal connection sshPilot retrieves any stored password via the connection manager before constructing SSH arguments, falling back to interactive prompts if nothing is saved.【F:sshpilot/terminal.py†L594-L613】
* **ssh-copy-id and other tooling.** GUI workflows such as *Copy Public Key* reuse the same retrieval path and, when a password exists, feed it to `sshpass` through a FIFO to avoid leaking it through process arguments or environment variables.【F:sshpilot/window.py†L3871-L3995】
 
## Private Key Passphrase Handling
* **Verification before storage.** The connection editor verifies that a provided passphrase unlocks the selected private key before saving it, preventing the app from storing incorrect secrets.【F:sshpilot/connection_dialog.py†L3250-L3290】
* **Storage and deletion.** Verified passphrases are stored through `ConnectionManager.store_key_passphrase`, which delegates to the same libsecret/keyring abstraction as passwords; clearing the field deletes the stored item.【F:sshpilot/connection_dialog.py†L3292-L3304】【F:sshpilot/connection_manager.py†L1585-L1599】
* **Askpass helper.** The generated `askpass` script lives in a 0700 temporary directory and ignores generic "password" prompts, so it only retrieves key passphrases from secure storage. Lookups prefer the macOS keyring but fall back to libsecret when available.【F:sshpilot/askpass_utils.py†L146-L275】
 
## Runtime Secret Handling
* **SSH password execution.** When sshPilot must supply a password to OpenSSH it writes the secret into a FIFO inside a 0700 temporary directory and removes both once the command finishes, ensuring the password never appears in process listings or environment variables.【F:sshpilot/ssh_password_exec.py†L1-L100】
* **Environment hygiene.** Before invoking sshpass the application strips `SSH_ASKPASS` variables so OpenSSH cannot leak the password via GUI prompts, mirroring the safeguards in the dedicated execution helper.【F:sshpilot/window.py†L3910-L3967】【F:sshpilot/ssh_password_exec.py†L80-L99】
 
## Configuration Controls and Gaps
* **User preference not enforced.** The configuration system exposes a `security.store_passwords` setting that defaults to `True`, but no component checks this flag before storing credentials; the only references are the default value and accessor.【F:sshpilot/config.py†L180-L199】【F:sshpilot/config.py†L596-L601】【457dcc†L1-L4】 Respecting this preference would allow privacy-conscious users to opt out of persistent password storage.
* **Failure feedback.** When secure storage fails, the code logs the issue but does not surface it to the user interface, leaving users unaware that their password was not saved.【F:sshpilot/connection_manager.py†L1516-L1525】
 
## Logging and Residual Exposure
* **Askpass logging.** The askpass helper writes diagnostic entries (including key paths and backend availability) to `sshpilot-askpass.log` within the runtime directory or temporary storage. While no secrets are logged, the file may reveal which key paths exist on the system.【F:sshpilot/askpass_utils.py†L170-L275】
* **In-memory plaintext.** Connection objects retain plaintext passwords and passphrases in their attributes for the lifetime of the application session, which is necessary for UI workflows but leaves secrets in process memory.【F:sshpilot/connection_manager.py†L100-L139】【F:sshpilot/connection_dialog.py†L3353-L3374】
 

<br class="Apple-interchange-newline">