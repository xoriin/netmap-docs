---
title: Upgrading
description: "Back up a NetMap instance, pull a new image, and verify that it is healthy."
---

# Upgrading

An upgrade replaces the running NetMap image with a newer published release, then starts the container so it can apply any database migrations and serve the new application. Your data stays in the bind-mounted data directory, and your Compose and environment files stay on the host.

Read the release notes first, and take a backup you have confirmed you can restore, before you pull a new image. Migrations run forward when the new image starts. You cannot assume a database can be downgraded, so a compatible backup is the rollback path.

## Before You Start

1. Read the [application changelog](https://github.com/xoriin/netmap/blob/main/CHANGELOG.md) for the version you are moving to.
2. Back up `data/`, environment files, and Compose files. See [Backup And Restore](../operations/backup-and-restore.md).
3. Confirm you can restore that backup.

{% hint style="warning" %}
Do not skip the backup. Rollback requires a compatible database backup. Do not assume database migrations can be downgraded.
{% endhint %}

## Upgrade

```bash
cd <install-dir>
docker compose pull
docker compose up -d
curl --fail http://127.0.0.1:8080/api/health
```

## Verify

- Sign in.
- Check Admin diagnostics.
- Check Inventory, Topology, Monitoring, IPAM, and Security if those features are in use.
- Confirm scheduled discovery, alerts, syslog, and backups are running if configured.

## Version Notes

### 1.8.5: Offline Devices And Email

No settings need changing, but check these after you upgrade:

- **More devices may show as offline.** An open DNS port (53) no longer counts as online by itself, because some firewalls answer it for every address. A device that is up but does not answer ping needs one of TCP ports 80, 443, 22, 8080 or 8443 open to NetMap; see [Monitoring](../using-netmap/monitoring.md).
- **Emails may start arriving.** Mail servers on port 465 never received anything from NetMap before. If you use one, alerts and account emails now work.
- **Alert emails have new titles.** They now say what happened, such as **Device name (IP address) is now OFFLINE**, instead of **NetMap Notification**. Update any mail rules that look for the old title.

### 1.8.2: Container User

New installs run as user and group `1000:1000`. An existing install keeps running as whoever already owns its data, so upgrading never changes file ownership:

- With `PUID` and `PGID` set, NetMap runs as those IDs, as before.
- Without them, NetMap runs as the owner of `data/netmap.db`. Installs from before 1.8.2 ran as `100:101`, so they keep that, and the log says so at start-up.

Nothing needs changing to upgrade, and your Compose file can stay as it is. To move an older install to `1000:1000`, either set `PUID: 1000` and `PGID: 1000` (NetMap re-owns the data directory at the next start), or stop NetMap and run `sudo chown -R 1000:1000 <install-dir>/data` before starting it again.

## Next Steps

If the health check fails or the UI does not load, start with [Common Issues](../troubleshooting/common-issues.md) and [Container Problems](../troubleshooting/container-problems.md).
