# Docker Volume Backup & Automation Guide

**Last Reviewed:** 2026-12-06  
**Related:** [Docker Compose `.yaml` Basics](docker-compose-basics.md)

Docker Desktop restricts built-in **Schedule exports** to paid tiers, while **Quick export** requires manual execution. You can achieve full, reliable, and automated backups for free using the Docker CLI and your operating system's native task scheduler.

---

## Table of Contents
1. [Prerequisites & Best Practices](#1-prerequisites--best-practices)
2. [Manual Volume Backup (CLI)](#2-manual-volume-backup-cli)
3. [Automating Scheduled Backups (Windows)](#3-automating-scheduled-backups-windows)
4. [Automating Scheduled Backups (Linux & macOS)](#4-automating-scheduled-backups-linux--macos)
5. [Database-Specific Zero-Downtime Backups](#5-database-specific-zero-downtime-backups)
6. [Restoring a Volume from Backup](#6-restoring-a-volume-from-backup)

---

## 1. Prerequisites & Best Practices

* **Stop containers before file-level backups:** If a container is actively writing to files (especially SQLite, PostgreSQL, or MySQL data files), archiving the raw volume can result in a corrupted backup. Always stop the container first (or the entire Compose stack with `docker compose stop` / `docker compose start` if multiple containers share the volume) unless using a database-specific dump tool.
* **Verify volume names:** Docker Compose projects automatically prefix volume names with the project folder name (e.g., `myproject_db_data`).
* **Off-site storage (encrypt sensitive volumes first):** Volume archives often contain plaintext databases, session cookies, or API tokens. Encrypt `.tar.gz` backups (e.g., inside a Cryptomator vault, or with `age`, `gpg`, or `restic`) before syncing them to OneDrive, Google Drive, S3, or other cloud storage.

---

## 2. Manual Volume Backup (CLI)

### Step 1: Identify the Volume and Container Names
List running containers along with their mounted volumes, and list all available Docker volumes:

```bash
docker ps --format "table {{.Names}}\t{{.Mounts}}"
docker volume ls
```

### Step 2: Stop the Target Container
Stop the container holding the volume to ensure data consistency:

```bash
docker stop <container_name>
```

### Step 3: Export the Volume to a `.tar.gz` Archive
Spin up a temporary, lightweight `alpine` container that mounts your Docker volume as read-only (`:ro`) and compresses its contents into your current host directory:

* **Linux / macOS (Bash/Zsh):**
  ```bash
  docker run --rm \
    -v <volume_name>:/source:ro \
    -v "$(pwd)":/backup \
    alpine tar -czf /backup/<volume_name>_backup.tar.gz -C /source .
  ```

* **Windows (PowerShell):**
  ```powershell
  docker run --rm `
    -v <volume_name>:/source:ro `
    -v "${PWD}:/backup" `
    alpine tar -czf /backup/<volume_name>_backup.tar.gz -C /source .
  ```

* **Windows (Command Prompt / CMD):**
  ```cmd
  docker run --rm -v <volume_name>:/source:ro -v "%cd%":/backup alpine tar -czf /backup/<volume_name>_backup.tar.gz -C /source .
  ```

### Step 4: Restart the Container
Bring your service back online:

```bash
docker start <container_name>
```

---

## 3. Automating Scheduled Backups (Windows)

Use a PowerShell script combined with **Windows Task Scheduler** to replace Docker Desktop's paid scheduled export feature.

### Step 1: Create the PowerShell Script
Save the following script as `C:\Scripts\backup-docker-volume.ps1` *(restrict NTFS write permissions on `C:\Scripts\` to Administrators / your user only, since the scheduled task runs it with `-ExecutionPolicy Bypass`; pin an explicit Alpine tag like `alpine:3.21` rather than floating `alpine` for production stability)*:

```powershell
# Configuration
$VolumeName    = "<volume_name>"
$ContainerName = "<container_name>"
$BackupDir     = "D:\Backups\Docker"
$RetentionDays = 30
$Timestamp     = Get-Date -Format "yyyy-MM-dd_HHmm"
$ArchiveName   = "${VolumeName}_${Timestamp}.tar.gz"

# Ensure backup directory exists
New-Item -ItemType Directory -Force -Path $BackupDir | Out-Null

# Stop container, archive volume, and guarantee the container restarts even on error
Write-Output "Stopping $ContainerName..."
docker stop $ContainerName
if ($LASTEXITCODE -ne 0) {
  Write-Error "Failed to stop $ContainerName (exit code $LASTEXITCODE). Aborting backup."
  exit $LASTEXITCODE
}

$BackupExitCode = 1
try {
  Write-Output "Backing up $VolumeName to $BackupDir\$ArchiveName..."
  docker run --rm `
    -v "${VolumeName}:/source:ro" `
    -v "${BackupDir}:/backup" `
    alpine:3.21 tar -czf "/backup/${ArchiveName}" -C /source .
  $BackupExitCode = $LASTEXITCODE
} finally {
  Write-Output "Starting $ContainerName..."
  docker start $ContainerName
}

if ($BackupExitCode -ne 0) {
  Write-Error "Backup failed (exit code $BackupExitCode). Skipping retention cleanup."
  exit $BackupExitCode
}

# Remove backups older than $RetentionDays
Write-Output "Cleaning up backups older than $RetentionDays days..."
Get-ChildItem -Path $BackupDir -Filter "${VolumeName}_*.tar.gz" |
  Where-Object { $_.LastWriteTime -lt (Get-Date).AddDays(-$RetentionDays) } |
  Remove-Item -Force

Write-Output "Backup complete."
```

### Step 2: Schedule with Task Scheduler
1. Press `Win + R`, type `taskschd.msc`, and press **Enter**.
2. Click **Create Task** in the right-hand Actions pane.
3. **General tab:**
   * Name the task (e.g., `Docker Volume Backup`).
   * Select **Run only when user is logged on** (Docker Desktop runs inside your Windows user session, so running while logged out typically cannot reach the Docker daemon).
4. **Triggers tab:**
   * Click **New** and choose your schedule (e.g., **Daily** at `03:00 AM`).
5. **Actions tab:**
   * Click **New** and set:
     * **Action:** Start a program
     * **Program/script:** `powershell.exe`
     * **Add arguments:** `-NoProfile -ExecutionPolicy Bypass -File "C:\Scripts\backup-docker-volume.ps1"`
6. **Settings tab:**
   * Check **Run task as soon as possible after a scheduled start is missed** so an overnight backup still runs automatically the next time your PC wakes up and you log in.
7. Click **OK** to save, then right-click the task and select **Run** to verify it creates an archive in `D:\Backups\Docker`.

---

## 4. Automating Scheduled Backups (Linux & macOS)

### Step 1: Create a Bash Script
Save the following script as `/usr/local/bin/backup-docker-volume.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

# Cron uses a minimal PATH; include common Docker install locations
export PATH="/usr/local/bin:/opt/homebrew/bin:/usr/bin:/bin:${PATH:-}"

VOLUME_NAME="<volume_name>"
CONTAINER_NAME="<container_name>"
BACKUP_DIR="$HOME/backups/docker"
RETENTION_DAYS=30
TIMESTAMP=$(date +"%Y-%m-%d_%H%M")
ARCHIVE_NAME="${VOLUME_NAME}_${TIMESTAMP}.tar.gz"

mkdir -p "$BACKUP_DIR"

# Guarantee the container restarts even if tar/docker run fails
restart_container() {
  docker start "$CONTAINER_NAME" >/dev/null 2>&1 || true
}
trap restart_container EXIT

docker stop "$CONTAINER_NAME"

docker run --rm \
  -v "${VOLUME_NAME}:/source:ro" \
  -v "${BACKUP_DIR}:/backup" \
  alpine tar -czf "/backup/${ARCHIVE_NAME}" -C /source .

docker start "$CONTAINER_NAME"
trap - EXIT

# Prune old backups
find "$BACKUP_DIR" -name "${VOLUME_NAME}_*.tar.gz" -type f -mtime +${RETENTION_DAYS} -delete
```

Make the script executable:

```bash
chmod +x /usr/local/bin/backup-docker-volume.sh
```

### Step 2: Schedule with Cron
Open your crontab (`crontab -e`) and add a line to run the backup daily at 3:00 AM *(logging to `$HOME` avoids `/var/log` permission errors for non-root users)*:

```cron
0 3 * * * /usr/local/bin/backup-docker-volume.sh >> ~/docker-backup.log 2>&1
```

---

## 5. Database-Specific Zero-Downtime Backups

If your volume belongs to a relational database, using native dump tools creates consistent snapshots **without stopping the container**:

* **PostgreSQL:** *(omit `-t` so it works cleanly in cron/scripts and avoids TTY line-ending corruption; use `pg_dump -U <db_user> <db_name>` instead of `pg_dumpall` if you only want a single database)*
  ```bash
  docker exec <postgres_container> pg_dumpall -c -U <db_user> | gzip > postgres_backup_$(date +%Y-%m-%d).sql.gz
  ```

* **MySQL / MariaDB:** *(note: passing `-e MYSQL_PWD='...'` hides the password inside the container's `mysqldump` argv, **not** from the **host's** process listing or shell history — for real security and automated scripts, prefer a read-only `--defaults-extra-file` (`chmod 600`) or Docker secrets)*
  ```bash
  docker exec -e MYSQL_PWD='<db_password>' <mysql_container> mysqldump -u <db_user> --all-databases | gzip > mysql_backup_$(date +%Y-%m-%d).sql.gz
  ```

---

## 6. Restoring a Volume from Backup

To restore a `.tar.gz` archive into a new or existing Docker volume:

1. **Verify the backup archive isn't empty or corrupt before wiping any volume:**
   ```bash
   tar -tzf <volume_name>_backup.tar.gz | head
   ```

2. **Stop any container currently using the target volume:**
   ```bash
   docker stop <container_name>
   ```

3. **Create the target volume (if restoring to a new volume):**
   ```bash
   docker volume create <target_volume_name>
   ```

4. **Extract the backup archive into the volume:**
   *(Warning: This command wipes existing contents in `<target_volume_name>` before extracting.)*

   * **Linux / macOS (Bash/Zsh):**
     ```bash
     docker run --rm \
       -v <target_volume_name>:/target \
       -v "$(pwd)":/backup:ro \
       alpine sh -c 'find /target -mindepth 1 -maxdepth 1 -exec rm -rf {} + && tar -xzf /backup/<volume_name>_backup.tar.gz -C /target'
     ```

   * **Windows (PowerShell):**
     ```powershell
     docker run --rm `
       -v <target_volume_name>:/target `
       -v "${PWD}:/backup:ro" `
       alpine sh -c 'find /target -mindepth 1 -maxdepth 1 -exec rm -rf {} + && tar -xzf /backup/<volume_name>_backup.tar.gz -C /target'
     ```

5. **Start your container:**
   ```bash
   docker start <container_name>
   ```