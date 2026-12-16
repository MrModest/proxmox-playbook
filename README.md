# proxmox-playbook

Ansible for the Proxmox VE host `hp-elitedesk` (192.168.178.115). It sets up node_exporter for Grafana, sets ZFS properties on the VM disks, and runs a restic backup of the AI sandbox VM's home folder to Backblaze B2.

The VMs themselves are not created or configured here. A VM that exists is recovered from its PBS backup, not rebuilt.

## Requirements

- Ansible on your Mac, with `ansible-galaxy collection install -r requirements.yml`
- `sops` and the Mac's age key, to read `vars/vault.sops.yml`
- SSH as `root` to the host

## Usage

```sh
ansible-playbook playbook.yml
```

Run one role with its tag: `node_exporter`, `zfs` or `sandbox_backup`.

## Roles

| Role | Sets up |
|---|---|
| `node_exporter` | node_exporter with the smartmon and nvme collectors, plus textfile scripts for ZFS space and SMART self-test results. Alloy on the homeserver scrapes it as job `proxmox_node`. |
| `zfs` | ZFS properties from `zfs_properties`, such as zstd compression on the AI sandbox's zvol |
| `backup_job` | The nightly backup job to PBS (01:00, storage `pbs-local`). It backs up every VM except 103 (PBS itself) and 100 (the AI sandbox, which `sandbox_backup` covers). Only the options in `backup_job_options` are checked; a missing job is created. Change the job here, not in the web UI, or the next run puts it back. |
| `sandbox_backup` | restic, `/etc/restic`, the `rpool/restic` dataset for the local repository, the `sandbox-backup` script, its systemd services and timers, and a failure mail |

Not managed here yet: VM creation, the PBS storage `pbs-local`, the firewall rule that lets only the homeserver (`192.168.178.34`) reach port 9100, in `/etc/pve/firewall/cluster.fw`, and the `smartd` self-test schedule in `/etc/smartd.conf`.

## Sandbox backup

The AI sandbox (VM 100) runs coding agents with shell access. Its user is in the `docker` group, so anything stored in the VM is readable by the agents, including backup keys. The backup therefore runs on the host. The VM never sees the B2 key or the repository password, and nothing an agent does can delete a snapshot.

### Repositories

`sandbox_backup_repos` lists them; each has its settings in `/etc/restic/repos/<name>.env`. Both use the same password.

| Name | Location | Why |
|---|---|---|
| `local` | `/var/lib/restic/sandbox` on the ZFS dataset `rpool/restic` | Fast restores while the host is fine. It's on the same SSD as the VM, so it doesn't help if the SSD dies. |
| `b2` | `s3:s3.eu-central-003.backblazeb2.com/<bucket>/sandbox` | The offsite copy. |

They are separate repositories, not copies of each other, so damage to one can't spread to the other. The second backup of a run only reads files that changed, so it adds a few seconds.

### How a run works

`sandbox-backup backup`, started by `sandbox-backup.timer` every two hours:

1. Skips the run if the VM is locked, for example during its PBS backup.
2. Freezes the guest filesystems through the QEMU guest agent, takes the ZFS snapshot `rpool/data/vm-100-disk-0@sandbox-backup`, and thaws them. The VM pauses for under a second.
3. Activates the snapshot's LVM volume with a filter that only lets LVM see that one read-only device, and mounts it read-only at `/mnt/sandbox` with `noload`.
4. Runs `restic backup /mnt/sandbox/home/me` into each repository, with the excludes from `sandbox_backup_excludes`, `--exclude-caches` and `--one-file-system`. A failed repository doesn't stop the others, but the run then fails.
5. Unmounts, deactivates the volume and destroys the snapshot, also when a step fails.

`sandbox-backup maintenance`, started by `sandbox-backup-maintenance.timer` on Sundays, runs `restic forget --prune` on each repository with the retention in `sandbox_backup_forget`, then `restic check` on a sample of the data: 20% locally, 5% on B2.

If either service fails, `notify-failure@.service` mails root, and the host forwards root mail to the Proxmox notification system.

### What is backed up

Everything under `/home/me` except what the ai-sandbox playbook or a tool downloads again: caches, SDKs and toolchains, browser builds, and build output such as `node_modules` and `target`. The full list is `sandbox_backup_excludes` in `roles/sandbox_backup/defaults/main.yml`. When the sandbox gains a large folder that can be downloaded again, add it there.

### Metrics

The script writes these into node_exporter's textfile folder, one file per repository, each metric labelled `repo`. A failed repository keeps its old timestamp, so its alert still fires.

| Metric | Meaning |
|---|---|
| `sandbox_backup_last_success_timestamp_seconds` | When the last backup finished |
| `sandbox_backup_duration_seconds` | How long restic took for that repository |
| `sandbox_backup_incomplete` | 1 if restic could not read some files |
| `sandbox_backup_data_added_bytes`, `sandbox_backup_data_added_packed_bytes` | New data added by the last backup, before and after compression |
| `sandbox_backup_repo_size_bytes`, `sandbox_backup_repo_uncompressed_bytes` | Repository size from `restic stats --mode raw-data` |
| `sandbox_backup_processed_bytes`, `sandbox_backup_processed_files` | Size of the backed-up tree |
| `sandbox_backup_new_files`, `sandbox_backup_changed_files` | Files restic found new or changed |
| `sandbox_backup_check_last_success_timestamp_seconds` | When forget, prune and check last succeeded |
| `sandbox_backup_snapshots` | Snapshots in the repository |

### First setup

1. In Backblaze B2, create a private bucket and set its lifecycle rule to keep prior versions for 30 days. restic's S3 backend only hides files, so anything a prune or an attacker removes stays recoverable for 30 days.
2. Create an application key limited to that bucket.
3. Put the bucket name and key in `vars/vault.sops.yml` with `sops vars/vault.sops.yml`. The file already holds a generated repository password. Copy it into your password manager: without it the backups cannot be read.
4. Run `ansible-playbook playbook.yml`. It creates the dataset and both repositories on the first run.

### Restore

On the host, load a repository's settings, list snapshots and restore a folder to a scratch path. Use `local` while the host is fine, `b2` otherwise:

```sh
set -a; . /etc/restic/repos/local.env; set +a
restic snapshots
restic restore latest --target /var/tmp/restore --include /mnt/sandbox/home/me/projects/goaliath
```

To put files back into the VM, stream them through your Mac, which can reach both machines:

```sh
ssh root@192.168.178.115 'set -a; . /etc/restic/repos/local.env; set +a; restic dump latest:/mnt/sandbox/home/me/projects/goaliath /' \
  | ssh me@192.168.178.58 'mkdir -p ~/restore/goaliath && tar -x -C ~/restore/goaliath'
```

For a whole lost VM, restore it from PBS first, then restore newer files from restic.
