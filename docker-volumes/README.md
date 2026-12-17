# docker-volumes

Ansible playbooks for GPG-encrypted backup, retention pruning, and restoration of Docker volumes across Compose-managed services. Uses [`buswedg/alpine-gnupg:latest`](https://github.com/buswedg/docker-images/tree/main/alpine-gnupg) to stream `tar.gz` archives through GPG symmetric encryption without leaving unencrypted archives on disk.

---

## Setup

1. Create local configuration and passphrase files from the tracked templates:
   ```bash
   cp config.dist.yml config.yml
   cp .gpg-pass.dist .gpg-pass
   chmod 600 .gpg-pass
   ```
2. Edit `config.yml` with your `backup_root`, `host_platform`, and target `services` (Compose file path, `stop_containers`, `backups_kept`, and `volumes`).
3. Put your GPG encryption passphrase in `.gpg-pass`.

---

## Usage

### Backup

Run the backup playbook to encrypt and save volumes defined in `config.yml`:

```bash
# Backup volumes for all configured services
ansible-playbook backup-volumes.yml

# Backup volumes for a single service
ansible-playbook backup-volumes.yml -e "target_service=homepage"

# Override the config file path
ansible-playbook backup-volumes.yml -e @/path/to/config.yml
```

### Restore

Run the restore playbook to decrypt and restore volumes from the latest archive (or a specific timestamp):

```bash
# Restore latest backups for all services
ansible-playbook restore-volumes.yml

# Restore latest backups for one service
ansible-playbook restore-volumes.yml -e "target_service=homepage"

# Restore from a specific timestamp prefix (matches <volume>-YYYY-MM-DD-HH-MM.tar.gz.gpg)
ansible-playbook restore-volumes.yml -e "restore_date=2026-01-15-02-00"
ansible-playbook restore-volumes.yml -e "target_service=homepage" -e "restore_date=2026-01-15-02-00"
```

### Cron Scheduling (`add-to-cron`)

To install a recurring backup job into system cron:

```bash
cd add-to-cron
cp config.dist.conf config.conf
# Edit config.conf with playbook/config paths, schedule, and user
bash add-task.sh
```
