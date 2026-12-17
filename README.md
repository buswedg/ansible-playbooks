# Ansible Playbooks

A modular collection of standalone Ansible playbooks for Linux host automation, infrastructure maintenance, and encrypted Docker volume backups. Each playbook directory is self-contained with `*.dist.*` configuration templates so machine-specific paths and credentials stay gitignored.

---

## Playbook Catalog

| Playbook | Entry Points | Purpose | Dependencies | Config Templates |
| :--- | :--- | :--- | :--- | :--- |
| **[docker-volumes](docker-volumes/README.md)** | `backup-volumes.yml`, `restore-volumes.yml` | Stops target Docker Compose stacks, backs up or restores named Docker volumes with GPG symmetric encryption, prunes old archives, and installs cron schedules | Ansible, Docker, `buswedg/alpine-gnupg:latest` | `config.dist.yml`, `.gpg-pass.dist`, `add-to-cron/config.dist.conf` |

---

## Architecture & Conventions

Each playbook group follows a self-contained directory layout:

```text
ansible-playbooks/
├── <playbook-name>/
│   ├── README.md                 # Playbook-specific documentation
│   ├── <action>.yml              # Top-level Ansible playbooks
│   ├── tasks/                    # Reusable task includes
│   ├── config.dist.yml           # Tracked configuration template
│   ├── config.yml                # Machine-local config (gitignored)
│   └── .gitignore                # Playbook-local secret/config ignores
```

### Configuration Lifecycle (`*.dist.*`)
- Tracked templates use `.dist` suffixes (`config.dist.yml`, `config.dist.conf`, `.gpg-pass.dist`) so host paths, schedules, and encryption passphrases are never committed.
- Copy each template to its active filename before running a playbook:
  ```bash
  cp config.dist.yml config.yml
  cp .gpg-pass.dist .gpg-pass
  chmod 600 .gpg-pass
  ```
- Active configs (`config.yml`, `config.conf`), passphrases (`.gpg-pass`), and encrypted vault files (`*.vault`) are gitignored at both the repository and playbook levels.

---

## Quick Start & Usage Guide

### Docker Volumes (`docker-volumes`)
Encrypts and rotates named Docker volume archives using [`buswedg/alpine-gnupg`](https://github.com/buswedg/docker-images/tree/main/alpine-gnupg) and optionally pauses/restarts each Docker Compose stack during backup or restore.

```bash
cd docker-volumes

# Backup all configured services
ansible-playbook backup-volumes.yml

# Backup a single service
ansible-playbook backup-volumes.yml -e "target_service=homepage"

# Restore the latest backup for all services (or one service / timestamp)
ansible-playbook restore-volumes.yml
ansible-playbook restore-volumes.yml -e "target_service=homepage" -e "restore_date=2026-01-15-02-00"
```

To schedule automated backups via cron, configure `add-to-cron/config.conf` from `add-to-cron/config.dist.conf` and run `bash add-to-cron/add-task.sh`. See [docker-volumes/README.md](docker-volumes/README.md) for full options.
