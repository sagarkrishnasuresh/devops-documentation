# PostgreSQL Roles, Permissions, Backups, and Cron


## 1. Understanding PostgreSQL users and roles

Before understanding the permissions we configured, we need to distinguish between Linux users and PostgreSQL roles.

### 1.1 What is the difference between a PostgreSQL user and a Linux user?

They are separate identities.

| Identity | Purpose |
|---|---|
| Linux `postgres` | Operating-system account used to run PostgreSQL processes. |
| PostgreSQL `postgres` | Database superuser role. |
| PostgreSQL `app_user` | Application database account. |
| PostgreSQL `migration_user` | Account used for schema migrations. |
| PostgreSQL `backup_user` | Database role intended for backup-related read access. |

A Linux account controls operating-system access.

A PostgreSQL role controls access to database objects.

They can have the same name without being the same identity.

For example:

```bash
sudo -u postgres psql
```

Here, `sudo -u postgres` switches to the Linux operating-system user named `postgres`.

The `psql` command then connects to PostgreSQL, commonly using peer authentication.

The Linux user and PostgreSQL role are still separate concepts.

### 1.2 Why do we have multiple PostgreSQL roles?

Because different services should have different permissions.

| Role | Responsibility |
|---|---|
| `app_user` | Normal application database operations. |
| `migration_user` | Database schema migrations. |
| `backup_user` | Read-only access intended for backup operations. |
| `db_admin` | Database administration and ownership. |

This follows the **principle of least privilege**: give each account only the permissions it needs.

For example, the application needs to read and modify employee records. It does not normally need permission to create or drop database tables.

The migration process needs schema-changing permissions, but the running application does not.

Separating these roles reduces unnecessary access.

### 1.3 Why shouldn't the application use the PostgreSQL superuser?

A web application should not have unrestricted database access.

If an application is compromised and it connects as a superuser, an attacker may gain extensive control over the database cluster.

A restricted application account limits the possible damage.

The application should connect using its dedicated runtime role:

```text
app_user
```

---

## 2. Understanding PostgreSQL privileges

PostgreSQL permissions exist at different levels.

### 2.1 Database privileges

These control whether a role can connect to a database and perform certain database-level operations.

For example:

```sql
GRANT CONNECT ON DATABASE employee_db TO app_user;
```

### 2.2 Schema privileges

A schema is a namespace inside a database that contains objects such as tables, views, sequences and functions.

For example, our application uses the `public` schema.

The `USAGE` privilege allows a role to access objects in a schema, subject to the privileges on those individual objects.

`CREATE` allows a role to create objects in that schema.

Example:

```sql
GRANT USAGE ON SCHEMA public TO app_user;
```

### 2.3 Table privileges

These control which operations a role can perform on individual tables.

| Privilege | Meaning |
|---|---|
| `SELECT` | Read table data. |
| `INSERT` | Add rows. |
| `UPDATE` | Modify rows. |
| `DELETE` | Delete rows. |

For example:

```sql
GRANT SELECT, INSERT, UPDATE, DELETE
ON ALL TABLES IN SCHEMA public
TO app_user;
```

Having permission to connect to a database does not automatically grant permission to read every table.

Similarly, having access to a schema does not automatically grant permission to perform every operation on its tables.

The permissions at these different levels work together.

### 2.4 What is `PUBLIC` in PostgreSQL?

`PUBLIC` is a special pseudo-role that represents all database roles.

For example, a privilege granted to `PUBLIC` is available to every role, subject to other access controls.

It does not mean anonymous internet users can connect to PostgreSQL.

When inspecting privileges, seeing `PUBLIC` means the permission applies broadly to database roles.

---

## 3. Inspecting PostgreSQL permissions

We used the following command inside `psql`:

```sql
\dp
```

It displays access privileges for tables, views and sequences.

This helped us inspect the permissions assigned to:

- `app_user`
- `migration_user`
- `backup_user`

### 3.1 What do the privilege letters mean?

For tables:

| Letter | Permission |
|---|---|
| `r` | SELECT |
| `a` | INSERT |
| `w` | UPDATE |
| `d` | DELETE |
| `D` | TRUNCATE |
| `x` | REFERENCES |
| `t` | TRIGGER |

For sequences:

| Letter | Permission |
|---|---|
| `r` | SELECT |
| `w` | UPDATE |
| `U` | USAGE |

For example:

```text
app_user=arwd/migration_user
```

This means `app_user` has:

- `a` — INSERT
- `r` — SELECT
- `w` — UPDATE
- `d` — DELETE

The `/migration_user` portion identifies the grantor.

It does not prove that `migration_user` owns the table.

### 3.2 What is the difference between a table owner and a grantor?

These are two different concepts.

**Owner:** The role that owns the database object.

**Grantor:** The role that granted a particular permission.

They may be different.

For example, a role can own a table and grant permissions to another role.

The recipient of the permission does not become the owner.

To inspect table ownership:

```sql
SELECT schemaname, tablename, tableowner
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY tablename;
```

To inspect table and sequence ownership:

```sql
SELECT
    n.nspname AS schema_name,
    pg_get_userbyid(c.relowner) AS owner,
    c.relname AS object_name,
    c.relkind AS object_type
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE n.nspname = 'public'
  AND c.relkind IN ('r', 'S')
ORDER BY c.relkind, c.relname;
```

Here:

- `r` represents an ordinary table.
- `S` represents a sequence.
- `relowner` identifies the owning role.

This is useful when investigating why one role can access a table while another cannot.

---

## 4. Understanding PostgreSQL sequences

### 4.1 What are sequences?

A sequence is a PostgreSQL object that generates numerical values.

They are commonly used for automatically generated IDs.

Consider:

```sql
CREATE TABLE employees (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100)
);
```

PostgreSQL creates a sequence associated with the `id` column.

The column's default expression uses that sequence to generate new IDs.

For example, when a new employee is inserted without explicitly providing an ID, PostgreSQL obtains the next sequence value.

Names such as these may appear:

```text
employees_id_seq
departments_id_seq
users_id_seq
```

These are not necessarily application tables.

They are separate sequence objects.

### 4.2 How do we inspect the sequence default?

We used:

```sql
SELECT
    table_name,
    column_name,
    column_default
FROM information_schema.columns
WHERE table_schema = 'public'
  AND column_name = 'id';
```

The `column_default` value can show an expression similar to:

```text
nextval('employees_id_seq'::regclass)
```

This tells us that the column obtains its default value from that sequence.

### 4.3 Why does `app_user` need sequence permissions?

Imagine the application inserts a new employee.

It has permission to insert into the `employees` table.

However, the ID is generated using a sequence.

PostgreSQL also needs to advance that sequence to generate the next value.

Therefore, table `INSERT` permission alone may not be sufficient for a sequence-backed ID.

The application needs appropriate sequence permissions, commonly:

```sql
GRANT USAGE ON ALL SEQUENCES IN SCHEMA public
TO app_user;
```

This is why we inspect table privileges and sequence privileges separately.

---

## 5. Understanding `app_user` and `migration_user`

These two roles serve different purposes.

| Role | Purpose |
|---|---|
| `app_user` | Normal application operations. |
| `migration_user` | Database schema changes through migrations. |

### What does the application need?

The running application normally needs permissions to:

- Read records.
- Insert records.
- Update records.
- Delete records.
- Use sequences when generating IDs.

It does not normally need to create or drop tables.

### What does the migration process need?

Database migrations may perform operations such as:

```sql
CREATE TABLE ...
ALTER TABLE ...
DROP TABLE ...
CREATE INDEX ...
```

These operations change the database schema.

They require appropriate schema and object ownership privileges.

Our project uses Alembic for database migrations.

Keeping the migration role separate from the runtime application role prevents the running application from having unnecessary schema-changing permissions.

**The important principle:** the account used to run an application should not automatically have all the privileges needed to modify the database structure.

---

## 6. PostgreSQL permission troubleshooting

When an application encounters a PostgreSQL permission error, don't immediately assume that the user lacks table access.

Check the different permission layers.

```text
Can the role connect to the database?
             |
             v
Does it have schema USAGE?
             |
             v
Does it have the required table privilege?
             |
             v
Does it have the required sequence privilege?
             |
             v
Does the operation require ownership or
additional privileges?
```

Useful commands:

```sql
-- List databases
\l

-- List tables
\dt

-- Inspect table and sequence privileges
\dp

-- Inspect schemas and their privileges
\dn+

-- Inspect the current database connection
SELECT current_database(), current_user;
```

To inspect table ownership:

```sql
SELECT schemaname, tablename, tableowner
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY tablename;
```

To inspect sequence and table ownership:

```sql
SELECT
    n.nspname AS schema_name,
    pg_get_userbyid(c.relowner) AS owner,
    c.relname AS object_name,
    c.relkind AS object_type
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE n.nspname = 'public'
  AND c.relkind IN ('r', 'S')
ORDER BY c.relkind, c.relname;
```

The objective is to identify exactly which permission is missing, instead of granting broad permissions without understanding the cause.

## 7. Understanding PostgreSQL backups

### 7.1 What is `pg_dump`?

`pg_dump` is PostgreSQL's utility for creating a logical backup of a database.

It reads the database and writes its schema and data into a backup archive.

Our database is:

```text
employee_db
```

The basic command we used was:

```bash
sudo -u postgres pg_dump -Fc employee_db \
  -f /var/backups/employeehub/employee_db_$(date +%F_%H-%M-%S).dump
```

Let's break it down:

| Part | Meaning |
|---|---|
| `sudo -u postgres` | Run the command as the Linux `postgres` user. |
| `pg_dump` | PostgreSQL backup utility. |
| `-Fc` | Use custom archive format. |
| `employee_db` | Database to back up. |
| `-f` | Specify the output file. |
| `$(date +%F_%H-%M-%S)` | Generate a timestamp for the filename. |

### 7.2 What does `-Fc` mean?

`-Fc` selects PostgreSQL's custom archive format.

It provides:

- Compression.
- Selective restoration.
- Archive inspection through `pg_restore`.
- Flexibility when restoring database objects.

A custom-format backup is normally restored using `pg_restore`, not by directly feeding it to `psql`.

### 7.3 Does PostgreSQL need to stop while `pg_dump` runs?

No.

`pg_dump` normally creates a consistent logical snapshot while PostgreSQL remains online.

The application can continue operating while the backup is being created.

This makes logical backups useful for routine database backup jobs.

---

## 8. Why did we use the Linux `postgres` user?

We ran the backup command as the PostgreSQL operating-system user:

```bash
sudo -u postgres pg_dump -Fc employee_db -f backup.dump
```

This allows the command to use the appropriate local PostgreSQL authentication configuration, commonly peer authentication.

It also means that the resulting file is created by the Linux `postgres` user.

That matters because Linux filesystem permissions determine who can create, read, modify and delete the backup file.

### 8.1 Creating the backup directory

We created a dedicated directory:

```bash
sudo mkdir -p /var/backups/employeehub

sudo chown postgres:postgres /var/backups/employeehub

sudo chmod 700 /var/backups/employeehub
```

Why?

- `mkdir -p` creates the directory if it does not exist.
- `chown` makes `postgres` its owner and group.
- `chmod 700` restricts directory access to its owner.

The permissions mean:

| User category | Permissions |
|---|---|
| Owner | Read, write, execute |
| Group | None |
| Others | None |

For directories, execute permission allows traversal. Without it, a user cannot access entries inside the directory even if the user knows their names.

### 8.2 Understanding the working-directory warning

During backup execution, we encountered:

```text
could not change directory to "/home/mohammedfayizt": Permission denied
```

Why did this happen?

Our terminal was working inside:

```text
/home/mohammedfayizt
```

Then we ran:

```bash
sudo -u postgres pg_dump ...
```

The command switched to the Linux `postgres` user.

But that user did not have permission to access our home directory.

Therefore, it printed a warning about the working directory.

This message does not automatically mean the backup failed.

We must check the actual exit status and whether the backup file was created successfully.

We can avoid the warning by running the command from a directory accessible to `postgres`, for example:

```bash
cd /tmp
```

Using absolute paths for backup files also avoids dependence on the current working directory.

---

## 9. Why use timestamps in backup filenames?

We used:

```bash
date +%F_%H-%M-%S
```

Example output:

```text
2026-12-15_11-59-19
```

This produces filenames such as:

```text
employee_db_2026-12-15_11-59-19.dump
```

Timestamps help us:

- Identify when a backup was created.
- Keep multiple backup versions.
- Avoid overwriting the previous backup during normal execution.

---

## 10. Why create a backup script?

Instead of placing the entire backup command directly inside cron, we created a shell script.

A script is easier to test, maintain and extend.

It also allows us to add:

- Error handling.
- Archive validation.
- Logging.
- Temporary-file cleanup.
- Retention policies.

Our backup script:

```bash
#!/bin/bash

set -euo pipefail

umask 077

BACKUP_DIR="/var/backups/employeehub"

TIMESTAMP=$(date +%F_%H-%M-%S)

BACKUP_FILE="$BACKUP_DIR/employee_db_$TIMESTAMP.dump"

TEMP_FILE="$BACKUP_FILE.tmp"

trap 'rm -f "$TEMP_FILE"' EXIT

echo "[$(date)] Starting EmployeeHub backup"

/usr/bin/pg_dump -Fc employee_db -f "$TEMP_FILE"

/usr/bin/pg_restore --list "$TEMP_FILE" > /dev/null

mv "$TEMP_FILE" "$BACKUP_FILE"

echo "[$(date)] Backup completed: $BACKUP_FILE"
```

Let's understand the important parts.

### 10.1 `set -euo pipefail`

```bash
set -euo pipefail
```

This enables stricter shell-script error handling.

| Option | Meaning |
|---|---|
| `-e` | Exit when a command fails in applicable execution contexts. |
| `-u` | Treat references to unset variables as errors. |
| `-o pipefail` | Make a pipeline report failure if a command within it fails. |

It helps prevent the script from continuing as if everything succeeded after an important command fails.

### 10.2 `umask 077`

```bash
umask 077
```

`umask` controls the default permissions of newly created files and directories.

With `077`, newly created files are restricted from group and other users by default.

This matters because database backups may contain sensitive employee information.

### 10.3 Why create a temporary file?

The script first creates:

```text
employee_db_TIMESTAMP.dump.tmp
```

It does not immediately give this file the final `.dump` name.

The next step validates the archive.

Only after successful validation does it rename the temporary file:

```bash
mv "$TEMP_FILE" "$BACKUP_FILE"
```

This prevents an incomplete backup from being presented as a completed backup.

Because the temporary and final files are in the same directory, the rename is normally an atomic filesystem operation.

### 10.4 What does `trap` do?

We used:

```bash
trap 'rm -f "$TEMP_FILE"' EXIT
```

`trap` registers a cleanup action.

When the script exits, it attempts to remove the temporary file.

For example, if `pg_dump` fails and leaves a partial temporary file, the cleanup action removes it.

### 10.5 How do we validate the backup?

We used:

```bash
pg_restore --list /path/to/backup.dump
```

This asks PostgreSQL's restore utility to inspect the custom-format archive.

Our script uses:

```bash
/usr/bin/pg_restore --list "$TEMP_FILE" > /dev/null
```

The output is discarded because we only need to know whether the archive can be read successfully.

**Important:** archive validation is not the same as a complete restore test. A backup can pass archive inspection but still have a problem that is only discovered during restoration.

---

## 11. Does `pg_dump` back up PostgreSQL users and roles?

No.

A normal `pg_dump` backs up one database.

PostgreSQL roles are cluster-wide objects, not ordinary objects contained inside one database.

For global objects, we used:

```bash
sudo -u postgres pg_dumpall --globals-only \
  > /var/backups/employeehub/postgres_globals.sql
```

This exports global definitions such as roles.

Think of it this way:

| Backup command | What it backs up |
|---|---|
| `pg_dump` | A particular database's schema and data. |
| `pg_dumpall --globals-only` | Global definitions such as roles. |

A recovery plan should account for both database contents and the roles required to access them.

---

## 12. Restoring the database

Creating a backup is not enough.

We need to prove that we can restore it.

A restore test checks whether the backup is actually useful.

### 12.1 Why did we create a separate restore-test database?

We did not want to restore directly into the original `employee_db`.

Doing so could overwrite or conflict with the existing database objects and data.

Instead, we created:

```text
employee_db_restore_test
```

Command:

```bash
sudo -u postgres createdb employee_db_restore_test
```

Then restored the custom-format archive:

```bash
sudo -u postgres pg_restore \
  -d employee_db_restore_test \
  /var/backups/employeehub/employee_db_2026-12-15_11-59-19.dump
```

The `-d` option specifies the target database.

This allowed us to inspect the restored database without risking the original one.

### 12.2 What does a database restore bring back?

A successful restore brings back the backed-up database schema and data, including database objects represented in the archive.

That includes tables and their backed-up records, along with relevant sequences and other database objects.

For example, if the original database contained employee records, those records should be present in the restored database too.

We verified the restore by inspecting the tables and records in the separate test database.

### 12.3 Does restoring the database also restore PostgreSQL roles?

Not necessarily.

Remember:

- `pg_dump` backs up one database.
- Roles are global objects.
- `pg_dumpall --globals-only` exports global definitions.

Therefore, when recovering in a new PostgreSQL environment, the required roles must also be available.

The database archive alone should not be treated as a complete backup of the entire PostgreSQL cluster.

### 12.4 What if the restore script does not have execute permission?

This was an important Linux permissions question.

Consider a script:

```text
restore.sh
```

There are two ways to run it.

**Method 1: Execute the script directly**

```bash
./restore.sh
```

For this, the file needs execute permission.

We can add it using:

```bash
chmod +x restore.sh
```

**Method 2: Pass the script to Bash**

```bash
bash restore.sh
```

Here, Bash opens and reads the script as an input file.

The script itself does not need its executable bit set, but the current user still needs permission to read it and access its parent directories.

So the distinction is:

| Command | Does the script need execute permission? |
|---|---|
| `./restore.sh` | Yes |
| `bash restore.sh` | No, but it must be readable |

The script's executable permission is a Linux filesystem property. It is not the same thing as the permissions of the PostgreSQL objects being restored.

---

## 13. Why a backup on the same disk is not enough

Imagine this arrangement:

```text
One physical disk
       |
       +---- EmployeeHub database
       |
       +---- EmployeeHub backup files
```

Now imagine the physical disk fails.

Both the original database and the backup files may become unavailable.

Therefore, having a backup file does not automatically mean we have disaster recovery.

A better strategy stores backups separately:

- Another physical disk.
- A separate server.
- Secure remote storage.
- A suitable cloud backup location.

The key distinction:

**Backup creation** means producing a recoverable copy.

**Backup storage strategy** means protecting that copy against the same failure that could destroy the original.

For a real deployment, we also need to consider backup retention, access control, encryption, monitoring and regular restore tests.

---

## 14. Automating backups with cron

### 14.1 What is cron?

Cron is a Linux job scheduler.

It runs commands or scripts at scheduled times.

We used it to automate the EmployeeHub database backup.

### 14.2 Why did we configure cron under the PostgreSQL user?

We opened the PostgreSQL user's crontab:

```bash
sudo crontab -u postgres -e
```

This ensures the scheduled script runs as the Linux `postgres` user.

That matches the permissions and authentication assumptions we used when testing the backup manually.

To inspect the scheduled jobs:

```bash
sudo crontab -u postgres -l
```

### 14.3 Understanding our cron expression

We configured:

```cron
0 * * * * /usr/local/bin/employeehub-backup.sh >> /var/backups/employeehub/cron.log 2>&1
```

This runs the backup script once every hour, at minute zero.

The five fields are:

```text
minute hour day-of-month month day-of-week
```

| Field | Value | Meaning |
|---|---|---|
| Minute | `0` | At minute zero |
| Hour | `*` | Every hour |
| Day of month | `*` | Every day |
| Month | `*` | Every month |
| Day of week | `*` | Every day of the week |

### 14.4 Understanding `>` and `>>`

- `>` overwrites a file.
- `>>` appends to a file.

For scheduled-job logs, we used `>>` so earlier log entries remain available.

### 14.5 What does `2>&1` mean?

Linux processes have three standard streams:

| File descriptor | Meaning |
|---|---|
| `0` | Standard input |
| `1` | Standard output |
| `2` | Standard error |

This part:

```bash
2>&1
```

redirects standard error to wherever standard output is currently going.

Therefore:

```bash
>> /var/backups/employeehub/cron.log 2>&1
```

sends both normal output and errors into the same log file.

### 14.6 How do we inspect backup execution?

List the backup files:

```bash
sudo ls -lh /var/backups/employeehub/
```

Inspect the PostgreSQL user's cron entries:

```bash
sudo crontab -u postgres -l
```

Run the script manually:

```bash
sudo -u postgres /usr/local/bin/employeehub-backup.sh
```

Inspect recent cron log entries:

```bash
sudo tail -n 50 /var/backups/employeehub/cron.log
```

---

## 15. Cron versus systemd timers

Both cron and systemd timers can schedule recurring jobs.

| Cron | Systemd timer |
|---|---|
| Straightforward time-based scheduling. | Integrates with systemd services. |
| Uses crontab entries. | Uses timer and service unit files. |
| Simple for recurring commands. | Supports systemd dependencies and service controls. |
| Output is often redirected manually. | Service output can be collected through journald. |

The choice depends on operational requirements.

We used cron for the EmployeeHub backup schedule.

Systemd timers are another option when tighter integration with systemd service management is useful.
