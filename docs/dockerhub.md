# Bitwarden / Vaultwarden Exporter (`0netx/bw-export`)

Automated Docker backup for **Bitwarden** and **Vaultwarden** vaults: exports your personal vault, organization vaults, and file attachments on a schedule or as a one-shot job.

> Full documentation, configuration reference, security details, and upgrade notes live in the [GitHub repository](https://github.com/0neTX/Bitwarden_Export#readme).

## Highlights

- **Personal & organization vaults**: plain JSON or password-encrypted (`EXPORT_PASSWORD`).
- **Attachments**: saved per item, or packed into a single GPG-encrypted archive (`ENCRYPT_ATTACHMENTS=true`).
- **Several vaults (`BW_VAULTS`)**: back up multiple accounts/servers in one container.
- **Secrets off the command line**: every credential, `NOTIFICATION_URL`, and `PING_URL` accepts a Docker secret file (`*_FILE` or `/run/secrets/...`) or **Infisical**.
- **Built-in scheduling (`CRON` + `TZ`)**: run once and exit, or stay up with `supercronic` and log rotation.
- **Retention**: `KEEP_LAST_BACKUPS` and GFS windows (`KEEP_GFS=7d:4w:6m`).
- **Notifications & monitoring**: [Shoutrrr](https://shoutrrr.nickfedor.com/latest/services/overview/) (`NOTIFICATION_URL`) and watchdog pings (`PING_URL` for Healthchecks / Uptime Kuma).
- **Hardened & rootless-ready**: supports non-root `user:`, `read_only: true`, `BACKUP_PERMISSIONS=private`, `PUID`/`PGID`, and rootless Podman.

## Quick start (`docker-compose.yml`)

```yaml
services:
  bw-export:
    container_name: bw-export
    image: 0netx/bw-export:latest
    volumes:
      - ./export/data:/var/data
      - ./export/attachments:/var/attachments
    environment:
      - BW_CLIENTID=<CLIENT ID FROM BITWARDEN API>
      - BW_CLIENTSECRET=<CLIENT SECRET FROM BITWARDEN API>
      - BW_PASSWORD=<BITWARDEN PASSWORD>
      - EXPORT_PASSWORD=<EXPORT ENCRYPTION PASSWORD>
      - BW_URL_SERVER=https://vault.example.com
```

To keep the container running on a schedule, add `restart: unless-stopped`, `CRON=0 3 * * *`, and `TZ=Europe/Madrid`.

## Image tags

| Tag | Source | Use |
|---|---|---|
| `0netx/bw-export:latest` | latest release tag | production |
| `0netx/bw-export:beta` | `dev` branch | testing upcoming changes |
| `0netx/bw-export:<version>` | pinned release (e.g. `v2.01`) | reproducible deployments |

## Links

- [Full Configuration & Examples](https://github.com/0neTX/Bitwarden_Export#configuration)
- [Restore Guide](https://github.com/0neTX/Bitwarden_Export/blob/main/docs/RESTORE.md)
- [Issues & Support](https://github.com/0neTX/Bitwarden_Export/issues)
