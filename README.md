# Ansible Role: for ansible backup module

Full and incremental backups of a directory using GNU tar snapshots (deletions are tracked).
The role bundles the `backup` module (in `library/`) and adds a weekly schedule logic,
a safe destination directory and input validation.

Features: automatic gzip/bzip2 choice, SHA-256 checksums, retention by backup chain,
check mode support, optional status ping (off by default).

## Requirements

- GNU tar on the managed host (the role checks this)
- Python on the managed host
- Ansible 2.14 or newer

## Role variables

`tar_backup_source` and `tar_backup_destination` are required. Everything else is optional.

| Variable | Default | Description |
| --- | --- | --- |
| `tar_backup_source` | – | Directory to back up |
| `tar_backup_destination` | – | Where archives and the snapshot are stored |
| `tar_backup_name` | `backup` | Backup set name (file names, snapshot) |
| `tar_backup_mode` | `auto` | `auto`, `full` or `incremental` |
| `tar_backup_full_weekday` | `0` | Full backup day in `auto` mode (0 = Sunday … 6 = Saturday) |
| `tar_backup_include` | `[]` | Paths/globs relative to the source; empty = everything |
| `tar_backup_exclude` | `[]` | Patterns passed to `tar --exclude` |
| `tar_backup_compression` | `auto` | `auto`, `gz`/`gzip`, `bz2`/`bzip2`, `xz`, `none` |
| `tar_backup_auto_strategy` | `ratio` | `ratio`, `type` or `size` (used by `auto` for fulls) |
| `tar_backup_auto_threshold_mb` | `1024` | Above this size `auto` never picks bzip2 |
| `tar_backup_sample_mb` | `32` | Sample size for the `ratio` strategy |
| `tar_backup_ratio_gain_pct` | `10` | bzip2 must beat gzip by this much to be chosen |
| `tar_backup_compressed_fraction_pct` | `50` | `type` strategy: share of already-compressed bytes that selects gzip |
| `tar_backup_checksum` | `true` | Write `<archive>.sha256` |
| `tar_backup_keep_fulls` | `0` | Keep newest N full chains; `0` = no cleanup |
| `tar_backup_notify_url` | `""` | One HTTP GET after success; empty = nothing is sent |
| `tar_backup_destination_mode` | `"0750"` | Permissions of the destination directory |
| `tar_backup_destination_owner` / `_group` | `""` | Ownership of the destination (empty = unchanged) |

Archives are named `<name>-<YYYYMMDDTHHMMSS>-full|incr.tar.<ext>`; the snapshot is `<name>.snar`.
The task registers `tar_backup_result` with `archive`, `mode`, `compression`,
`compression_reason`, `size`, `checksum` and `removed`.

## Example playbook

Run it daily (cron, systemd timer, AWX schedule): a full backup happens on Sunday,
incrementals on the other days, and the last 4 weeks are kept.

```yaml
- hosts: webservers
  roles:
    - role: cornel71.tar_backup
      vars:
        tar_backup_source: /var/www
        tar_backup_destination: /backup/www
        tar_backup_name: www
        tar_backup_exclude: ["*.log", "cache/*"]
        tar_backup_keep_fulls: 4
```

Always a full backup, no auto scheduling:

```yaml
- hosts: db
  roles:
    - role: cornel71.tar_backup
      vars:
        tar_backup_source: /var/lib/app
        tar_backup_destination: /backup/app
        tar_backup_mode: full
        tar_backup_compression: xz
```

## Install

```bash
ansible-galaxy role install cornel71.tar_backup
```

## Restore

Extract the full archive first, then each incremental in order. The incremental flag
applies the recorded deletions:

```bash
sha256sum -c <archive>.sha256
tar -x --listed-incremental=/dev/null -f <archive>
```

## Notes

- Keep the destination on a different disk or host than the source; a backup on the
  same disk does not protect against disk failure.
- Deleting the `<name>.snar` file makes the next incremental run fall back to a full backup.

## License

MIT

## Author

Cornel-Mihai Badea
