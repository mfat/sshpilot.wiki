# Known Hosts Editor

The Known Hosts Editor lets you view and remove entries from SSH Pilot’s `known_hosts` file. Use it when a server’s host key changed and OpenSSH refuses to connect (“Host key verification failed”), or when you want to clean up old fingerprints.

SSH Pilot does **not** edit `known_hosts` by writing the file from the UI process. The editor loads and saves through the background daemon, with a revision check so concurrent changes are not overwritten blindly.

---

## Opening the Editor

| Method | How |
|--------|-----|
| Application menu | Hamburger menu (Linux) or **File** menu (macOS) → **SSH** section → **Known Hosts Editor** |
| Omni-search | `Shift+Shift`, type `known hosts` (also matches “host keys”, “fingerprints”) |
| Start page | Tools / quick links that open known hosts (when shown) |

Window title: **Known Hosts Editor**.

---

## Which File Is Edited?

| Operation mode | File |
|----------------|------|
| **Default Mode** | `~/.ssh/known_hosts` (shared with command-line SSH) |
| **Isolated Mode** | SSH Pilot’s own `known_hosts` under its config directory |

See [Isolated Mode](Isolated-Mode) for how modes separate SSH files. Expand the mode rows in **Settings > Advanced** to see exact paths on your system.

---

## What You Can Do

### Search

Use **Search known hosts...** at the top to filter the list by hostname or key text (including hashed host lines where a substring match applies).

### View entries

Each row shows:

- Hostname / host pattern (selectable text)
- Key type and a truncated key blob

Comments, blank lines, and ordering in the file are preserved when you save; the editor only removes the entries you mark.

### Remove an entry

1. Click the trash button on a row (**Remove this entry**)
2. The row is staged for removal (it disappears from the list)
3. Click **Save** to write the change

Removals are batched: nothing is permanently deleted from disk until you save.

### Save or cancel

| Button | Effect |
|--------|--------|
| **Save** | Apply staged removals to the known_hosts file |
| **Cancel** | Close without applying staged removals |

If the file changed on disk while the editor was open, Save may fail with a stale-editor error. Reload by closing and opening the editor again, then retry.

---

## Typical Fix: Host Key Changed

1. Open **Known Hosts Editor**
2. Search for the server hostname or IP
3. Remove the outdated entry (or entries)
4. Click **Save**
5. Connect again — SSH Pilot / OpenSSH will prompt you to accept the new host key

Also covered under [Troubleshooting](Troubleshooting#host-key-verification-failed).

---

## What This Editor Does Not Do

- It does not add new host keys (those are added when you accept a host-key prompt on connect)
- It does not edit key material in place — only remove whole entries
- It does not manage `authorized_keys` (that is a different file — see [Authorized Keys](Authorized-Keys))

---

## Next Steps

- [Authorized Keys](Authorized-Keys) -- Local and remote public-key access lists
- [Key Management](Key-Management) -- Generate and deploy SSH keys
- [Security](Security) -- How secrets and prompts are handled
- [Troubleshooting](Troubleshooting) -- Connection and host-key problems
- [Isolated Mode](Isolated-Mode) -- Separate known_hosts from `~/.ssh`
