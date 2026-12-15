# Restoring a `bw-export` Backup

This guide walks through verifying and restoring the files produced by `bw-export` into Bitwarden or Vaultwarden.

> [!IMPORTANT]
> Password-encrypted exports (`bitwarden_encrypted_export_*.json`) and encrypted attachment archives (`attachments.tar.gz.gpg`) can only be decrypted with the `EXPORT_PASSWORD` used when the backup was created.

---

## 1. Locate the backup files

Each run creates a timestamped folder `<YYYYMMDDHHMMSS>-bw-export` inside `OUTPUT_PATH` (default `/var/data`) and `ATTACHMENTS_PATH` (default `/var/attachments`).

If you use `BW_VAULTS` (multi-vault mode), each vault has its own subfolder (`<OUTPUT_PATH>/<vault>/<YYYYMMDDHHMMSS>-bw-export`).

Inside a run folder you will find:

* **Vault exports** (in `OUTPUT_PATH`):
  * `bitwarden_encrypted_export_<timestamp>.json` (or `bitwarden_export_<timestamp>.json` if unencrypted) — personal vault.
  * `bitwarden_encrypted_org_export_<timestamp>.json` (one per exported organization).
* **Attachments** (in `ATTACHMENTS_PATH`):
  * Plain subfolders per item (`<item name>/<filename>`), **or**
  * `attachments.tar.gz.gpg` if `ENCRYPT_ATTACHMENTS=true` was enabled.

---

## 2. Decrypt attachments (only if `ENCRYPT_ATTACHMENTS=true`)

Extract the encrypted archive into a temporary directory using the `EXPORT_PASSWORD` from that backup:

```bash
mkdir -p ./restored-attachments
gpg --batch --pinentry-mode loopback --decrypt \
  /path/to/attachments/<timestamp>-bw-export/attachments.tar.gz.gpg \
  | tar -xzf - -C ./restored-attachments
```

`gpg` will prompt for `EXPORT_PASSWORD` (or pass `--passphrase-file /path/to/exportpassword` to avoid typing it interactively).

---

## 3. Restore your personal vault

### Option A: Bitwarden / Vaultwarden Web Vault (easiest)

1. Log in to your target Bitwarden or Vaultwarden web vault.
2. Open **Tools → Import Data**.
3. Select format **Bitwarden (json)**.
4. Choose `bitwarden_encrypted_export_<timestamp>.json`.
5. Enter your `EXPORT_PASSWORD` when prompted and click **Import Data**.

### Option B: Bitwarden CLI (`bw`)

```bash
bw config server https://vault.example.com
bw login
export BW_SESSION="$(bw unlock --raw)"

bw import encrypted_json /path/to/data/<timestamp>-bw-export/bitwarden_encrypted_export_<timestamp>.json
```

The CLI prompts for `EXPORT_PASSWORD` to decrypt the file before importing.

> [!NOTE]
> Importing into an **already populated** vault appends items rather than replacing existing ones (creating duplicates). If you are restoring into a replacement account or server, start with an empty vault or purge it first.

---

## 4. Restore organization vaults

Organization exports must be imported into each target organization separately:

1. In the Web Vault, open the target **Organization** → **Settings → Import Data** (or **Tools → Import Data** and choose the organization as owner).
2. Select format **Bitwarden (json)** and upload `bitwarden_encrypted_org_export_<timestamp>.json`.
3. Enter `EXPORT_PASSWORD`.

Or via the CLI:

```bash
bw import --organizationid "<TARGET_ORG_ID>" encrypted_json \
  /path/to/data/<timestamp>-bw-export/bitwarden_encrypted_org_export_<timestamp>.json
```

---

## 5. Re-attach files

Bitwarden's `json` / `encrypted_json` import format does **not** include file attachments. After importing your vault items:

1. Open the item in the Web Vault (or locate its new item ID with `bw list items --search "<item name>"`).
2. Upload the matching file(s) from `./restored-attachments/<Item Name>/` (or from `ATTACHMENTS_PATH/<timestamp>-bw-export/<Item Name>/`).

Via the CLI:

```bash
ITEM_ID="$(bw list items --search "Passport" | jq -r '.[0].id')"
bw create attachment --file "./restored-attachments/Passport/scan.pdf" --itemid "$ITEM_ID"
```

---

## 6. Verifying a backup offline (without restoring)

You can periodically test that your backups are intact and decryptable without touching a live vault:

1. **Check the vault JSON structure**:
   ```bash
   jq '{encrypted, passwordProtected}' /path/to/data/<timestamp>-bw-export/bitwarden_encrypted_export_*.json
   ```
   For a password-encrypted backup, both fields must be `true`.

2. **Test `attachments.tar.gz.gpg` decryption** (lists contents without extracting to disk):
   ```bash
   gpg --batch --pinentry-mode loopback --decrypt \
     /path/to/attachments/<timestamp>-bw-export/attachments.tar.gz.gpg \
     | tar -tzf -
   ```
