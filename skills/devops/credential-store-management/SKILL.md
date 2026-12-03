# Credential store

One store, one lookup order, and a rule that no skill ever carries a value.

## When to Use

- A step needs a secret: a device password, a service token, an API key.
- You are writing a skill, a guide or a script that will be read or run by someone
  else, and it needs a credential.
- A credential lookup failed and you need to tell a wrong value from a wrong field.

## Principles

1. **One source of truth.** The KeePassXC vault is where every device and service
   secret lives. `.env` carries only what unlocks it.
2. **Name the entry, never the value.** Skills, guides, commits and messages carry a
   path and an attribute, or a bracketed handle (`<device-password>`). A literal is
   a defect even in an internal branch, because branches get projected.
3. **Agents read attributes and attachments.** An entry an agent consumes keeps its
   values there; `UserName` and `Password` stay empty.
4. **Least exposure.** A secret is read into the process that needs it and nowhere
   else: not into a temp file, not into a command line, not into a transcript.

## Layer 1 — Bootstrap from .env

Read single variables with `grep`; never `source` the file, never read it whole.

```bash
# Vault password
KP_PASS=$(grep '^export KEEPASS_PASSWORD=' ~/.hermes/.env | cut -d= -f2- | sed "s/^'//;s/'$//")

# Local sudo password (used only where no manager is reachable)
SUDO_PASS=$(grep '^export SUDO_PASSWORD=' ~/.hermes/.env | cut -d= -f2- | sed "s/^'//;s/'$//")
```

Strip at most one layer of matching surrounding quotes and use the raw bytes. A
trailing space or an appended comment is a real failure mode.

**Gate 1** — `printf '%s' "$KP_PASS" | wc -c` is non-zero and equals the expected
length; the file contains those two keys and no other secret.

## Layer 2 — The vault

```bash
echo "$KP_PASS" | keepassxc-cli search ~/Documents/KeePassXC/Combined.kdbx "<keyword>"
echo "$KP_PASS" | keepassxc-cli show -s -a "<attribute>" \
  ~/Documents/KeePassXC/Combined.kdbx "/Alrcatraz/Sync/Fleet/Devices/<group>/<entry>"
```

`scripts/keepass-query.sh` wraps both. Entry names use the device key in
lowercase-no-spaces form (`<device-key>`, not `Hostname` or `host-name`); the key
itself is not recorded in any skill — resolve it in the vault.

**Gate 2** — the lookup returned a path under `/Alrcatraz/Sync/…` on stdout and the attribute
read back non-empty. `search` can exit 0 with an invalid master password — its exit
code is not a credential check; the stdout hit is.

## Entries an agent reads

Values belong in **custom attributes** or **file attachments**. `UserName` and
`Password` stay empty: a populated pair reads as a human login and sends the reader
to the wrong field, or to a value that is not the one the step needs.

```bash
echo "$KP_PASS" | keepassxc-cli show -s ~/Documents/KeePassXC/Combined.kdbx \
  "/Alrcatraz/Sync/Fleet/Devices/<group>/<entry>" | grep -E '^(UserName|Password):'
```

Read them as a mapping, not as a title match:

```python
from pykeepass import PyKeePass
kp = PyKeePass("~/Documents/KeePassXC/Combined.kdbx", password=KP_PASS)
e  = kp.find_entries(title="<entry-title>", first=True)
value = e.custom_properties["<attribute>"]
```

Attribute keys are lowercase, `-` or `_` separated, and prefixed by their subject:
`user_<login>`, `root`, `bmc_<host>`, `ssh_<domain>_pub`, `ssh_<domain>_status`,
`<agent>-<service>-<what>` (for example `angelia-gitea-pat-full-access`). A title
substring search finds the entry, never the value.

**Gate 3** — both lines are empty. If either has a value, move it to a named
attribute (or an attachment), clear the field, and name the entry you corrected.

## Entry I/O — JSON contract

Every value goes into an **additional attribute** (pykeepass `custom_properties`).
The default fields — `UserName`, `Password`, `URL`, `Notes` — are not data
channels: they stay empty, and a write that targets one is refused.

A single entry crosses the tool boundary as one JSON object. Both directions use
this shape; nothing else is a valid exchange format.

```json
{
  "path": "/Alrcatraz/Alrcatraz/Sync/Fleet/Devices/Work/<entry>",
  "title": "<entry>",
  "username": "",
  "password": "",
  "attributes": {"user_<login>": "<protected>", "bmc_ip": "<value>"},
  "attachments": [{"name": "<file>", "size": 411}]
}
```

Read one entry (values included only when asked):

Run the interpreter with `-E`; the Hermes venv otherwise picks up another
Python's `site-packages` and `lxml.etree` fails to import.

```python
from pykeepass import PyKeePass; import json
kp = PyKeePass(DB, password=PW)
e  = kp.find_entries(path=ENTRY, first=True)
print(json.dumps({"path": ENTRY, "title": e.title,
                  "username": e.username or "", "password": e.password or "",
                  "attributes": dict(e.custom_properties or {}),
                  "attachments": [{"name": a.filename, "size": len(a.data or b"")}
                                  for a in (e.attachments or [])]}))
```

Write attributes (merge, never replace the set):

```python
patch = json.loads(PATCH)
bad = {"username", "password", "url", "notes", "title"} & set(patch)
if bad:
    raise SystemExit(f"refused: default fields are not writable: {sorted(bad)}")
for k, v in patch["attributes"].items():
    e.set_custom_property(k, v)
kp.save()
```

Rules: our own attributes are `lower_snake` (`user_<login>`, `root`, `bmc_*`), while
vendor keys that a client reads — `KP2A_URL`, `KPEX_PASSKEY_*`, `AndroidApp`, `URL_*` —
keep their exact spelling and are never renamed. Only the `attributes` map is writable —
a patch carrying `username`, `password`, `url`, `notes` or `title` is refused and
reported; `username` and `password` are reported by the read so a populated pair is
visible; a value is printed only when the caller asked for it, never in a log line.

**Gate 4** — a read round-trips through `json.loads`, a write followed by a read returns
the same `attributes` map, and the entry's default fields are still empty afterwards.

## Representing a credential without a manager

1. **A manager first.** With KeePassXC or an equivalent, the credential is an entry
   addressed by path and attribute.
2. **Without one: Guile Scheme**, a `.scm` file encrypted with GPG.

   ```scheme
   ;; creds.scm.gpg — decrypted in memory at use time
   (define nas-credentials
     '((host   . "nas.example.invalid")
       (user   . "reader")
       (secret . "<resolved from the encrypted form>")))
   ```

3. **Else XML**, a `.xml` file encrypted with GPG, when the consuming tool cannot
   read Scheme. Explicit elements; no type guessing.
4. **Never YAML/YML.** It invites a pasted literal and retypes scalars silently.

Both fallback files are encrypted at rest and decrypted only for the process that
needs them; a guide shows the shape and the path.

**Gate 5** — the file is GPG-encrypted at rest, the guide shows no literal, and
`gpg --list-packets` on it reports an encrypted packet rather than plaintext.

## Running sudo on a device

### Step 1 — Resolve that device's password

The vault holds it under a named attribute; read the one this device actually uses:

- `user_<login>` — the login user's own sudo password; try this first.
- `root` — root's direct-login password, not the sudo password. Choosing it fails
  as "password is invalid" even when the value is right for `su`.
- `bmc_*` — out-of-band management.

Passwords differ per device: never apply the local `SUDO_PASSWORD` to a remote host.

```bash
DEVICE_PASS=$(echo "$KP_PASS" | keepassxc-cli show -a "user_<login>" \
  ~/Documents/KeePassXC/Combined.kdbx "/Alrcatraz/Sync/Fleet/Devices/<group>/<entry>" 2>/dev/null | tr -d '\n')
```

**Gate 6** — `DEVICE_PASS` is non-empty and the attribute name matches the device's
documented account.

### Step 2 — Execute

The terminal rejects `sudo -S` piped into `tee`, into `bash -c`, or into an inline
heredoc; those return `sudo_auth_failed` with a correct password. `SUDO_ASKPASS` is
not used either — the terminal forces `-S`. Use a standalone script:

```bash
cat > /tmp/sudo-job.sh << 'SCRIPT'
systemctl restart zerotier-one
SCRIPT
chmod +x /tmp/sudo-job.sh
echo "$DEVICE_PASS" | sudo -S /tmp/sudo-job.sh
```

For a remote host, copy the script over and keep the password the **only** line on
stdin:

```bash
printf '%s\n' "$DEVICE_PASS" | ssh <host> 'bash /tmp/sudo-job.sh'
```

Never combine `read -r PW` with `ssh host 'bash -s' <<heredoc`: `bash -s` and `read`
share one stdin, so `read` consumes the next script line as the password and the
host receives script text. A driver that writes its inner script under its own name
truncates itself mid-run (bash reads incrementally) and exits 0 with no output —
name the inner script `<name>-inner.sh`.

**Gate 7** — the privileged command's own output shows the change (a unit is
`active`, a file has the new content), not just `rc=0`.

### Step 3 — Clean up

```bash
rm -f /tmp/sudo-job.sh
```

**Gate 8** — the script is gone and `DEVICE_PASS` is unset in the shell that used it.

## References

- `references/env-variable-extraction.md` — reading `.env` variables safely
- `references/session-token-extraction.md` — token and cookie extraction from browsers
- `scripts/keepass-query.sh` — vault lookup helper
