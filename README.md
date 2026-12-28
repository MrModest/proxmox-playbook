# proxmox-playbook

Ansible for the Proxmox VE host `hp-elitedesk` (192.168.178.115). It sets up node_exporter for Grafana, sets ZFS properties on the VM disks, builds and configures the Proxmox Backup Server VM, and runs a restic backup of the AI sandbox VM's home folder.

PBS (VM 103) is the one VM managed here: it is rebuilt from this playbook rather than restored, since PBS can't back itself up. Other VMs are not created here. They are restored from PBS, except the AI sandbox, which is rebuilt with ai-sandbox-playbook and gets its files back from restic.

## Requirements

- Ansible on your Mac, with `ansible-galaxy collection install -r requirements.yml`
- `sops` and the Mac's age key, to read `vars/vault.sops.yml`
- SSH as `root` to the host

## Usage

```sh
ansible-playbook playbook.yml
```

Run one role with its tag: `host`, `firewall`, `notifications`, `smartd`, `node_exporter`, `vms`, `zfs`, `pbs`, `backup_job` or `restic_backup`.

## Roles

| Role | Sets up |
|---|---|
| `host` | Root's authorized SSH keys (added before anything else, so the key is in place), then key-only SSH (`/etc/ssh/sshd_config.d/00-key-only.conf`), the APT repositories (no-subscription on, enterprise off), and the API token `root@pam!read-only` with `PVEAuditor` on `/`. A newly created token's secret goes to `/root/read-only-token.secret` on the host, since Proxmox shows it only once. |
| `firewall` | The Proxmox firewall files, kept exactly as in `roles/firewall/files/`: `cluster.fw` (SSH and web UI from the LAN, port 9100 only from the homeserver, ping) `100.fw` (the AI sandbox's isolation from the host and the LAN) and `104.fw` (the same for the Hermes VM, which only Caddy on the homeserver may reach). After a change it checks that `pve-firewall compile` reports no errors. Edit the files here, not in the web UI, or the next run puts them back. |
| `notifications` | Proxmox notifications (`/etc/pve/notifications.cfg` and its private part), kept exactly as in `roles/notifications/files/`: everything goes to the SMTP target `homeserver-relay` (mail-relay on the homeserver, port 2525, then Telegram). |
| `smartd` | `/etc/smartd.conf`: watch every disk and mail root, a short self-test every Wednesday and a long one on the first Saturday of the month, both at 11:00, clear of the backup window. The file is checked with `smartd -q showtests` before it's replaced. |
| `node_exporter` | node_exporter with the smartmon and nvme collectors, plus textfile scripts for ZFS space and SMART self-test results. Alloy on the homeserver scrapes it as job `proxmox_node`. |
| `vms` | Settings of the VMs PBS doesn't back up, from `vms_list`: the AI sandbox (100) and the Hermes VM (104). CPU, memory and its balloon minimum, disk controller, boot order, agent, autostart, cloud-init options and `net0` with its MAC and `firewall=1`. Without `firewall=1`, `<vmid>.fw` is ignored. Only options that differ are set. A missing VM 100 is created empty with a new 120G disk: install Ubuntu Server, run ai-sandbox-playbook, then restore `/home/me`. A missing VM 104 is created from the Ubuntu noble cloud image with a 40G disk and cloud-init's user `vm-admin`: run hermes-vm-playbook, then restore `/home/hermes/.hermes` and `/srv/hermes` (see "Restic backups"). |
| `zfs` | ZFS properties from `zfs_properties`, such as zstd compression on the AI sandbox's zvol |
| `pbs` | The PBS VM (103). If it's missing, installs it unattended from the official ISO, then configures it through the guest agent: pool and datasets, certificate, datastores `local` and `s3-offsite`, prune, sync and verify jobs, notifications, and the token for the host. Also keeps the host's `pbs-local` storage and its encryption key. See "PBS" below. |
| `backup_job` | The nightly backup job to PBS (01:00, storage `pbs-local`). It backs up every VM except 103 (PBS itself) and 100 and 104 (the AI sandbox and the Hermes VM, which `restic_backup` covers). Only the options in `backup_job_options` are checked; a missing job is created. Change the job here, not in the web UI, or the next run puts it back. |
| `restic_backup` | restic, `/etc/restic/<vm>/`, the `rpool/restic` dataset for the local repositories, the `restic-backup` script, its systemd services and per-VM timers, and a failure mail |

Not managed here: VMs 101 and 102. Their configs come back with a restore from PBS. Settings the Proxmox installer sets (network, hostname, timezone) are also left to the installer.

## PBS

PBS keeps nothing that can't be rebuilt. The backups live on the passed-through HDD (`local`) and in the B2 bucket (`s3-offsite`), and each datastore holds its own indexes. PBS's own config is small and lives in this role. The vault (`v_pbs`) holds the rest:

| Secret | Why |
|---|---|
| `encryption_key` | The client-side key in `/etc/pve/priv/storage/pbs-local.enc`. Without it no backup can be restored, so it is also in 1Password. |
| `proxy_pem`, `proxy_key` | PBS's TLS certificate. Putting it back keeps the fingerprint the host pins (`pbs_fingerprint`). |
| `s3.bucket` | The B2 bucket for the `s3-offsite` datastore |
| `s3.access_key`, `s3.secret_key` | The B2 key for the PBS bucket |
| `root_password` | Root login for the PBS web UI. Only used when installing. |

PBS has no SSH. The role talks to it with `qm guest exec` from the host, so a fresh install has to start the guest agent by itself: the installer runs a first-boot script that disables SSH, sets the no-subscription repository, upgrades, switches the network to DHCP and starts the agent.

### Rebuilding PBS

1. If VM 103 still exists, remove it, but keep the HDD out of it: `qm set 103 --delete scsi1`, then `qm destroy 103`. The role refuses to start while another VM has the HDD, because two VMs importing the same pool corrupt it.
2. Run `ansible-playbook playbook.yml --tags pbs`. It downloads and checks the ISO, installs PBS in a new VM 103 with the same MAC (so the router hands out .117 again), attaches the HDD after the install, and waits for the guest agent. That takes about 15 minutes.
3. The configuration step imports the `backup` pool, re-adds `local` over the existing chunks, and takes `s3-offsite` back over from the old PBS (`--overwrite-in-use`). The certificate comes from the vault, so the host keeps trusting it.
4. A new install has a new token secret, so the role creates one and writes it to the host's storage. If the host's storage is missing, as after a host rebuild, the role adds it with the encryption key from the vault.

If the HDD is lost too, set `pbs_pool_create: true` for one run to create an empty pool on the replacement disk. `local` then starts empty and the old backups are restored from `s3-offsite`.

Tested on 2026-12-16 with a throwaway VM 9103 and an 8 GB virtual disk in place of the HDD, without S3 and without the host storage: the install, a second run with no changes, and a fresh config finding an existing pool and datastore. Taking over `s3-offsite` on a new PBS was not tested.

## Restic backups

The AI sandbox (VM 100) and the Hermes VM (104) run agents with shell access, so anything stored in them is readable by the agents, including backup keys. Their backups therefore run on the host. The VMs never see a B2 key or a repository password, and nothing an agent does can delete a snapshot.

`restic_backup_vms` has one entry per VM: its zvol and partition, an LVM volume (VM 100) or none (VM 104, whose partition is mounted directly), the mount point, the paths, excludes, schedule, retention, password and repositories. Each VM's settings are in `/etc/restic/<name>/`, and its timers are `restic-backup@<name>.timer` and `restic-backup-maintenance@<name>.timer`. One lock covers all VMs, so runs never overlap.

| | ai-sandbox (VM 100) | hermes-vm (VM 104) |
|---|---|---|
| Paths | `/home/me` | `/home/hermes/.hermes`, `/srv/hermes`, and Hindsight's `/home/hermes/.pg0/instances` and `/home/hermes/.hindsight` |
| Mounted at | `/mnt/sandbox` | `/mnt/hermes-vm` |
| Local repository | `/var/lib/restic/sandbox` | `/var/lib/restic/hermes-vm` |
| B2 repository | `<bucket>/sandbox` | `<bucket>/hermes-vm` (own bucket, own key) |
| Password | `v_restic.repo_password` | `v_restic.repo_password` |
| Schedule | every two hours at :15 | every two hours at :45 |

`forget` groups snapshots by host only (`--group-by host`), so adding a path, as VM 104 did for Hindsight, keeps one history. Still keep a VM's mount point once it has snapshots: restic finds the parent snapshot by path, so a new mount point makes the next backup read every file again.

### Repositories

Each VM's `repos` lists them; each has its settings in `/etc/restic/<vm>/repos/<name>.env`. A VM's repositories share its password. The script backs up to every env file it finds, and the role removes the env file of a repository with `enabled: false`. The table shows VM 100.

| Name | Location | Why |
|---|---|---|
| `local` | `/var/lib/restic/sandbox` on the ZFS dataset `rpool/restic` | Fast restores while the host is fine. It's on the same SSD as the VM, so it doesn't help if the SSD dies. |
| `b2` | `s3:s3.eu-central-003.backblazeb2.com/<bucket>/sandbox` | The offsite copy. |

They are separate repositories, not copies of each other, so damage to one can't spread to the other. The second backup of a run only reads files that changed, so it adds a few seconds.

### How a run works

`restic-backup <vm> backup`, started by `restic-backup@<vm>.timer`:

1. Skips the run if the VM is locked, for example during its PBS backup.
2. Freezes the guest filesystems through the QEMU guest agent, takes the ZFS snapshot `<zvol>@restic-backup`, and thaws them. The VM pauses for under a second.
3. For VM 100, activates the snapshot's LVM volume with a filter that only lets LVM see that one read-only device. It mounts the volume, or for VM 104 the partition itself, read-only with `noload`.
4. Runs `restic backup <paths>` into each repository with `--host <vm>`, the VM's excludes, `--exclude-caches` and `--one-file-system`. A failed repository doesn't stop the others, but the run then fails.
5. Unmounts, deactivates the volume and destroys the snapshot, also when a step fails.

`restic-backup <vm> maintenance`, started by `restic-backup-maintenance@<vm>.timer` on Sundays, runs `restic forget --prune` on each repository with the VM's `forget` retention, then `restic check` on a sample of the data: 20% locally, 5% on B2.

If either service fails, `notify-failure@.service` mails root, and the host forwards root mail to the Proxmox notification system.

### What is backed up

For VM 100, everything under `/home/me` except what the ai-sandbox playbook or a tool downloads again: caches, SDKs and toolchains, browser builds, and build output such as `node_modules` and `target`. For VM 104, Hermes' state, uploads and sandbox folders, without its code checkout, tools, venvs and package caches, which hermes-vm-playbook reinstalls. The full lists are each VM's `excludes` in `roles/restic_backup/defaults/main.yml`. When a VM gains a large folder that can be downloaded again, add it there.

### Metrics

The script writes these into node_exporter's textfile folder, one file per VM and repository, each metric labelled `vm` and `repo`. The names keep their `sandbox_backup_` prefix from when only VM 100 was backed up, so existing dashboards keep working. A failed repository keeps its old timestamp, so its alert still fires.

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
3. Run `sops vars/vault.sops.yml` and set `bucket`, `access_key` and `secret_key` under `v_restic.s3.<vm>`. Quote the key ID in `access_key`. Each new VM needs its own key because a B2 key can't be extended to another bucket after it's created. Both VMs use `v_restic.repo_password`. Keep a copy in your password manager so you can restore the backups.
4. Run `ansible-playbook playbook.yml --tags restic_backup`. It creates the dataset and missing repositories.

### Restore

On the host, load a repository's settings, list snapshots and restore a folder to a scratch path. Use `local` while the host is fine, `b2` otherwise:

```sh
set -a; . /etc/restic/ai-sandbox/repos/local.env; set +a
restic snapshots
restic restore latest --target /var/tmp/restore --include /mnt/sandbox/home/me/projects/goaliath
```

To put files back into the VM, stream them through your Mac, which can reach both machines:

```sh
ssh root@192.168.178.115 'set -a; . /etc/restic/ai-sandbox/repos/local.env; set +a; restic dump latest:/mnt/sandbox/home/me/projects/goaliath /' \
  | ssh me@192.168.178.58 'mkdir -p ~/restore/goaliath && tar -x -C ~/restore/goaliath'
```

PBS has no copy of VMs 100 and 104. If VM 100 is lost, run `--tags vms` to create it again (empty, same MAC), install Ubuntu Server with the default LVM layout and the user `me`, run ai-sandbox-playbook, then restore `/home/me` as above. For VM 104, `--tags vms` creates it from the cloud image; run hermes-vm-playbook, then restore with the `hermes-vm` env files and `/mnt/hermes-vm/...` paths. If the host's SSD is gone too, use `b2`: the `local` repository was on that SSD. Until `/home/me` is back, keep the timers off (`-e restic_backup_timers_enabled=false`), so an empty home doesn't get backed up.
