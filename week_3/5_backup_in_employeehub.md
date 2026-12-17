# PostgreSQL Database Backup Setup – EmployeeHub

This document explains the PostgreSQL backup and recovery setup implemented for the EmployeeHub database on Ubuntu.

## 1. Objective

The objective was to implement an automated and reliable backup process for the `employee_db` PostgreSQL database.

The setup covers:

- Automated database backups.
- Dedicated backup storage.
- PostgreSQL custom-format archives.
- Backup validation.
- Temporary file handling and failure handling.
- Backup retention and automatic cleanup.
- Hourly scheduling using cron.
- Backup execution logs.
- Database restoration testing.

## 2. Backup Directory Setup

We created a dedicated directory to store database backups.

Create the directory:

```bash
sudo mkdir -p /var/backups/employeehub
```

Set ownership to the PostgreSQL operating-system user:

```bash
sudo chown postgres:postgres /var/backups/employeehub
```

Restrict directory permissions:

```bash
sudo chmod 700 /var/backups/employeehub
```

Verify:

```bash
ls -ld /var/backups/employeehub
```

**Why these permissions?**

- `postgres:postgres` makes PostgreSQL the directory owner.
- `700` grants full access only to the owner.
- Other users cannot access the backup directory.

## 3. Manual Database Backup

Before automating the process, we tested PostgreSQL backup creation manually using `pg_dump`.

```bash
sudo -u postgres pg_dump -Fc employee_db \
  -f /var/backups/employeehub/employee_db_$(date +%F_%H-%M-%S).dump
```

### Understanding the command

| Part | Meaning |
|---|---|
| `sudo -u postgres` | Executes the command as the PostgreSQL OS user |
| `pg_dump` | PostgreSQL database backup utility |
| `-Fc` | Creates a custom-format archive |
| `employee_db` | Database being backed up |
| `-f` | Specifies the output file |
| `$(date +%F_%H-%M-%S)` | Generates a timestamp for the filename |

Example:

```text
employee_db_2026-12-15_11-59-19.dump
```

Timestamped filenames prevent normal backup runs from overwriting previous backups.

## 4. Backup Archive Validation

After creating a backup, we used `pg_restore --list` to inspect its contents.

```bash
sudo -u postgres pg_restore --list \
  /var/backups/employeehub/employee_db_2026-12-15_11-59-19.dump
```

This verifies that PostgreSQL can read the archive and list its contents.

It is an initial archive-integrity check, not a complete guarantee that the database can be successfully restored. A separate restore test is necessary.

## 5. Automated Backup Script

We created a reusable Bash script to automate the backup process.

Actual script location:

```text
/usr/local/bin/employeehub-backup.sh
```

Create or edit it using Vim:

```bash
sudo vim /usr/local/bin/employeehub-backup.sh
```

### Script

```bash
#!/usr/bin/env bash

cd /

set -e
set -u
set -o pipefail

umask 077

BACKUP_DIR="/var/backups/employeehub"

TIMESTAMP=$(date +%F_%H-%M-%S)

BACKUP_FILE="$BACKUP_DIR/employee_db_$TIMESTAMP.dump"

TEMP_FILE="$BACKUP_FILE.tmp"

mkdir -p "$BACKUP_DIR"

trap 'rm -f "$TEMP_FILE"' EXIT

trap 'echo "[$(date)] ERROR: EmployeeHub backup failed (exit code $?)" >&2' ERR

echo "[$(date)] Starting EmployeeHub backup"

/usr/bin/pg_dump -Fc employee_db -f "$TEMP_FILE"

/usr/bin/pg_restore --list "$TEMP_FILE" > /dev/null

mv "$TEMP_FILE" "$BACKUP_FILE"

echo "[$(date)] Backup completed: $BACKUP_FILE"

find "$BACKUP_DIR" \
    -maxdepth 1 \
    -type f \
    -name 'employee_db_*.dump' \
    -mtime +14 \
    -delete

echo "[$(date)] Backup retention completed"
```

### 5.1 Strict error handling

```bash
set -e
set -u
set -o pipefail
```

- `set -e`: Exits when a command fails in applicable contexts.
- `set -u`: Treats unset variables as errors.
- `set -o pipefail`: Makes a pipeline fail when one of its commands fails.

These options help prevent the script from continuing after an unsuccessful backup operation.

### 5.2 Working directory

```bash
cd /
```

The script runs from a predictable working directory instead of depending on the directory from which it was invoked.

This avoids the working-directory permission warning we encountered when running the script as `postgres` from the user's home directory.

### 5.3 Restrict file permissions

```bash
umask 077
```

New files created by the script are restricted to the executing user.

### 5.4 Generate a unique backup filename

```bash
TIMESTAMP=$(date +%F_%H-%M-%S)
```

The timestamp allows each backup run to create a separate archive.

### 5.5 Temporary file handling

```bash
TEMP_FILE="$BACKUP_FILE.tmp"

trap 'rm -f "$TEMP_FILE"' EXIT
```

The backup is initially written to a temporary file.

If the script exits before successfully completing the backup, the temporary file is removed.

This prevents incomplete temporary archives from being mistaken for completed backups.

### 5.6 Create the backup

```bash
/usr/bin/pg_dump -Fc employee_db -f "$TEMP_FILE"
```

Creates a custom-format PostgreSQL backup.

### 5.7 Validate the backup

```bash
/usr/bin/pg_restore --list "$TEMP_FILE" > /dev/null
```

Checks whether the generated archive can be read.

### 5.8 Move the validated backup

```bash
mv "$TEMP_FILE" "$BACKUP_FILE"
```

Only after the backup command and archive validation succeed is the temporary file moved to its final `.dump` filename.

### 5.9 Failure handling

```bash
trap 'echo "[$(date)] ERROR: EmployeeHub backup failed (exit code $?)" >&2' ERR
```

This reports command failures through standard error.

Combined with the error-handling options and temporary-file cleanup, this helps identify failed backup runs and prevents incomplete final backup files from being created.

## 6. Backup Retention and Automatic Cleanup

We implemented automatic backup retention directly in the backup script.

```bash
find "$BACKUP_DIR" \
    -maxdepth 1 \
    -type f \
    -name 'employee_db_*.dump' \
    -mtime +14 \
    -delete
```

### Understanding the command

| Option | Purpose |
|---|---|
| `find` | Searches for matching files |
| `"$BACKUP_DIR"` | Backup directory |
| `-maxdepth 1` | Searches only the specified directory, not subdirectories |
| `-type f` | Selects regular files |
| `-name 'employee_db_*.dump'` | Matches EmployeeHub backup archives |
| `-mtime +14` | Selects files whose age exceeds 14 complete 24-hour periods |
| `-delete` | Deletes matching files |

This prevents the backup directory from accumulating old archives indefinitely.

**Important:** Retention runs only after the new backup has been created, validated and moved into its final location.

If the backup operation fails, the script exits before reaching the cleanup command. Existing valid backups are therefore preserved.

### Why backup retention matters

Without retention:

- Backup storage keeps growing.
- Older archives accumulate indefinitely.
- Disk space can eventually become exhausted.

Retention provides automatic storage management while preserving recent backups.

## 7. Make the Script Executable

```bash
sudo chmod 755 /usr/local/bin/employeehub-backup.sh
```

Verify:

```bash
ls -l /usr/local/bin/employeehub-backup.sh
```

## 8. Test the Backup Script Manually

We executed the script using the PostgreSQL operating-system user:

```bash
sudo -u postgres /usr/local/bin/employeehub-backup.sh
```

This verifies that the script can execute under the same account used by the scheduled backup job.

Inspect the backup directory:

```bash
sudo ls -lah /var/backups/employeehub/
```

A successful execution produces output similar to:

```text
Starting EmployeeHub backup
Backup completed: /var/backups/employeehub/employee_db_....dump
Backup retention completed
```

## 9. Schedule Automatic Backups Using Cron

We configured the backup job in the PostgreSQL user's crontab.

Open the crontab:

```bash
sudo crontab -u postgres -e
```

Add:

```cron
0 * * * * /usr/local/bin/employeehub-backup.sh >> /var/backups/employeehub/cron.log 2>&1
```

This executes the backup script once every hour, at minute zero.

### Understanding the cron expression

```text
0 * * * *
| | | | |
| | | | +--- Day of week
| | | +----- Month
| | +------- Day of month
| +--------- Hour
+----------- Minute
```

`0 * * * *` means every hour at `HH:00`.

### Execution logging

```bash
>> /var/backups/employeehub/cron.log 2>&1
```

- `>>` appends standard output to the log file.
- `2>&1` redirects standard error to the same log.

This allows us to inspect backup execution history and failures.

Verify the scheduled job:

```bash
sudo crontab -u postgres -l
```

Inspect the backup log:

```bash
sudo tail -n 50 /var/backups/employeehub/cron.log
```

**Note:** Standard cron does not automatically catch up on jobs missed while the machine is powered off or unavailable.

## 10. Database Restore Testing

A backup is useful only if it can be restored.

We tested restoration using a separate database to avoid overwriting the original `employee_db`.

### 10.1 Create a temporary restore database

```bash
sudo -u postgres createdb employee_db_restore_test
```

### 10.2 Restore a backup

```bash
sudo -u postgres pg_restore \
  -d employee_db_restore_test \
  /var/backups/employeehub/employee_db_2026-12-15_11-59-19.dump
```

Use an existing valid backup filename when executing the command.

### 10.3 Verify the restored database

Connect:

```bash
sudo -u postgres psql -d employee_db_restore_test
```

List tables:

```sql
\dt
```

Inspect restored records:

```sql
SELECT * FROM employees;
```

Exit:

```sql
\q
```

We previously performed this restore test successfully.

**Important:** A database-level `pg_dump` does not include cluster-wide PostgreSQL roles. Those must be backed up separately when required.

## 11. PostgreSQL Global Objects

PostgreSQL roles and other cluster-wide objects are not included in a normal individual database backup.

PostgreSQL provides `pg_dumpall` to back up global objects:

```bash
sudo -u postgres pg_dumpall --globals-only \
  > /var/backups/employeehub/postgres_globals.sql
```

This is a separate backup operation from the `employee_db` archive.

## 12. Current Backup Configuration

| Item | Configuration |
|---|---|
| Database | `employee_db` |
| Backup utility | `pg_dump` |
| Archive format | Custom (`-Fc`) |
| Backup directory | `/var/backups/employeehub/` |
| Backup script | `/usr/local/bin/employeehub-backup.sh` |
| Script execution user | `postgres` |
| Backup schedule | Every hour |
| Scheduler | Cron |
| Backup validation | `pg_restore --list` |
| Temporary file handling | `.tmp` file and EXIT trap |
| Backup retention | `find` with `-mtime +14` |
| Execution log | `/var/backups/employeehub/cron.log` |
| Restore validation | Separate test database |

## 13. Important Production Considerations

The current implementation establishes a basic automated database backup process. Further improvements would be needed for a complete production disaster-recovery strategy.

1. **Off-site backups:** Store backup copies on another machine or secure remote storage. Backups on the same disk are vulnerable to disk failure.
2. **Global object backups:** Automate backups of PostgreSQL roles and other global objects.
3. **Restore drills:** Periodically restore backups and verify the recovered data.
4. **Backup failure monitoring:** Detect when scheduled backups fail or stop appearing.
5. **Retention verification:** Periodically inspect whether old archives are being removed as expected.
6. **Backup security:** Protect backup archives because they contain application data and potentially sensitive information.

---

## 14. Key Concepts Learned

- PostgreSQL logical backups using `pg_dump`.
- Custom-format archives using `-Fc`.
- Archive inspection using `pg_restore --list`.
- Backup scripting with Bash.
- Shell error handling and traps.
- Temporary file handling.
- Backup retention and automatic cleanup using `find`.
- Cron-based scheduling.
- Output and error redirection.
- Database restoration and recovery validation.
- Difference between database-level backups and PostgreSQL global objects.