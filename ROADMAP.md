# Roadmap

Where this project is going. Released versions are described in the [changelog](CHANGELOG.md).

**Status:** 2.1.0 released on 2026-11-19 (1.0.0, 1.1.0 and 2.0.0 the same day). Every script runs in production on one TrueNAS homelab (TrueNAS 25.10), with its jobs created by `install.sh`: lan-guard, heartbeat, storage-status, and system-backup every night with a weekly `--restore` of its PostgreSQL databases.

## 1.0 — first public release (done)

Each script made generic, documented and safe to try on someone else's NAS: English everywhere, settings files instead of hard-coded values, a JSON schema for `storage-status`, the system-backup example clearly labelled, CI with shellcheck, ruff and container tests for lan-guard, MIT license.

## Next — features to add after 1.0

In order of priority.

1. **lan-guard**
   - ~~`dry-run` mode that prints the rules without applying them.~~ Done, see the [changelog](CHANGELOG.md).
   - ~~Per-port allowlist of LAN addresses (e.g. let one desktop reach an admin port).~~ Done (`ALLOW`).
   - ~~Optional logging of dropped connections, rate-limited.~~ Done (`LOG_DROPS`).
2. **storage-status**
   - ~~Age of the last ZFS scrub and its result for every pool.~~ Done, with pool health and per-disk errors.
   - ~~Optional Prometheus *textfile* output next to the JSON file.~~ Done (`PROMETHEUS_OUT`), with cloud sync results, configurable thresholds and per-section error handling.
3. **heartbeat**
   - ~~Generic checks: any command whose exit code becomes an up/down push, so one script can watch several services.~~ Done (`CHECKS`), with notifications to ntfy or a webhook.
4. ~~**system-backup, generic version**~~ Done: `system-backup/`, with MariaDB/MySQL and a verify script that restores the databases. The original idea: a new script driven by a config file (pools, apps to archive, PostgreSQL containers to dump, retention), keeping the verified-backup ideas of the example: verified `config.save`, `pg_dump` checked with `pg_restore --list`, checksums, manifest, `.incomplete-*` folders.
5. ~~**Installer helpers**: create the post-init script and cron jobs through the TrueNAS middleware instead of by hand.~~ Done (`install.sh`), with a warning on untested TrueNAS versions.

## Planned

1. **storage-status 2.1.1**: keep the last line of the rclone error (without tokens) instead of only its type, and exit with 1 when a cloud credential fails.
2. **storage-status, faster**: duration of every section in the JSON file; cloud quota read every few hours and cached, with its date.
3. **heartbeat**: example check that warns when the last successful `system-backup-verify.sh` is too old.

## Maybe later

- **docker-cleanup**: keep the last N versions of each image, protect the ones in use, dry run by default.

- ~~A single `toolkit.conf` shared by all scripts.~~ Done for the settings that are actually shared (notifications, Uptime Kuma address); each script keeps its own file for the rest.
- ~~Tests for `storage-status` with recorded `midclt` outputs.~~ Done (`tests/storage-status-test.py`).

## Not planned

- A dashboard: the scripts produce files and pushes that existing tools (Homepage, Uptime Kuma, Grafana) can read.
