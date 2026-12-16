# proxmox-playbook

Ansible for the Proxmox VE host `hp-elitedesk` (192.168.178.115). It sets ZFS properties on the VM disks and runs a restic backup of the AI sandbox VM's home folder to Backblaze B2.

The VMs themselves are not created or configured here. A VM that exists is recovered from its PBS backup, not rebuilt.

## Requirements

- Ansible on your Mac, with `ansible-galaxy collection install -r requirements.yml`
- `sops` and the Mac's age key, to read `vars/vault.sops.yml`
- SSH as `root` to the host

## Usage

```sh
ansible-playbook playbook.yml
```

Run one role with its tag: `zfs` or `sandbox_backup`.

## Roles

| Role | Sets up |
|---|---|
| `zfs` | ZFS properties from `zfs_properties`, such as zstd compression on the AI sandbox's zvol |
| `sandbox_backup` | restic, `/etc/restic`, the `sandbox-backup` script, its systemd services and timers, and a failure mail |

## Sandbox backup

The AI sandbox (VM 100) runs coding agents with shell access. Its user is in the `docker` group, so anything stored in the VM is readable by the agents, including backup keys. The backup therefore runs on the host. The VM never sees the B2 key or the repository password, and nothing an agent does can delete a snapshot.

### How a run works

`sandbox-backup backup`, started by `sandbox-backup.timer` every two hours:

1. Skips the run if the VM is locked, for example during its PBS backup.
2. Freezes the guest filesystems through the QEMU guest agent, takes the ZFS snapshot `rpool/data/vm-100-disk-0@sandbox-backup`, and thaws them. The VM pauses for under a second.
3. Activates the snapshot's LVM volume with a filter that only lets LVM see that one read-only device, and mounts it read-only at `/mnt/sandbox` with `noload`.
4. Runs `restic backup /mnt/sandbox/home/me` with the excludes from `sandbox_backup_excludes`, `--exclude-caches` and `--one-file-system`.
5. Unmounts, deactivates the volume and destroys the snapshot, also when a step fails.

`sandbox-backup maintenance`, started by `sandbox-backup-maintenance.timer` on Sundays, runs `restic forget --prune` with the retention in `sandbox_backup_forget`, then `restic check` on 5% of the data.

If either service fails, `notify-failure@.service` mails root, and the host forwards root mail to the Proxmox notification system.

### What is backed up

Everything under `/home/me` except what the ai-sandbox playbook or a tool downloads again: caches, SDKs and toolchains, browser builds, and build output such as `node_modules` and `target`. The full list is `sandbox_backup_excludes` in `roles/sandbox_backup/defaults/main.yml`. When the sandbox gains a large folder that can be downloaded again, add it there.

### Metrics

The script writes these into node_exporter's textfile folder:

| Metric | Meaning |
|---|---|
| `sandbox_backup_last_success_timestamp_seconds` | When the last backup finished |
| `sandbox_backup_duration_seconds` | How long it took, from freeze to cleanup |
| `sandbox_backup_incomplete` | 1 if restic could not read some files |
| `sandbox_backup_data_added_bytes` | New data uploaded by the last backup |
| `sandbox_backup_processed_bytes`, `sandbox_backup_processed_files` | Size of the backed-up tree |
| `sandbox_backup_new_files`, `sandbox_backup_changed_files` | Files restic found new or changed |
| `sandbox_backup_check_last_success_timestamp_seconds` | When forget, prune and check last succeeded |
| `sandbox_backup_snapshots` | Snapshots in the repository |

### First setup

1. In Backblaze B2, create a private bucket and set its lifecycle rule to keep prior versions for 30 days. restic's S3 backend only hides files, so anything a prune or an attacker removes stays recoverable for 30 days.
2. Create an application key limited to that bucket.
3. Put the bucket name and key in `vars/vault.sops.yml` with `sops vars/vault.sops.yml`. The file already holds a generated repository password. Copy it into your password manager: without it the backups cannot be read.
4. Run `ansible-playbook playbook.yml`. It creates the repository on the first run.

### Restore

On the host, list snapshots and restore a folder to a scratch path:

```sh
set -a; . /etc/restic/env; set +a
restic snapshots
restic restore latest --target /var/tmp/restore --include /mnt/sandbox/home/me/projects/goaliath
```

To put files back into the VM, stream them through your Mac, which can reach both machines:

```sh
ssh root@192.168.178.115 'set -a; . /etc/restic/env; set +a; restic dump latest:/mnt/sandbox/home/me/projects/goaliath /' \
  | ssh me@192.168.178.58 'mkdir -p ~/restore/goaliath && tar -x -C ~/restore/goaliath'
```

For a whole lost VM, restore it from PBS first, then restore newer files from restic.
