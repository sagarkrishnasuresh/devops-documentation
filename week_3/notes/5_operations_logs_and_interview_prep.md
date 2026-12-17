# Operations, Logs, Setup Summary, and Interview Prep


## 1. Why logs matter in DevOps

When an application fails, we need evidence to understand what happened.

For example:

- The website is not loading.
- The frontend loads, but employee data is missing.
- Nginx returns `502 Bad Gateway`.
- Nginx returns `403 Forbidden`.
- The backend cannot connect to PostgreSQL.
- A scheduled backup does not run.

Instead of guessing, we inspect the relevant service and its logs.

A useful troubleshooting principle:

**Identify which component is failing before changing its configuration.**

---

## 2. Nginx logs

On our Ubuntu setup, Nginx logs are stored in:

```text
/var/log/nginx/
```

There are two important files.

### Access log

```text
/var/log/nginx/access.log
```

It records incoming HTTP requests and their responses.

It helps us identify:

- Which URL was requested.
- When the request occurred.
- Which client made the request.
- Which HTTP status code was returned.

To watch incoming requests live:

```bash
sudo tail -f /var/log/nginx/access.log
```

### Error log

```text
/var/log/nginx/error.log
```

It records problems encountered by Nginx, such as:

- Permission errors.
- Missing files.
- Upstream connection failures.
- Configuration or request-processing problems.

To watch errors live:

```bash
sudo tail -f /var/log/nginx/error.log
```

### Understanding common errors

| Observation | Possible explanation |
|---|---|
| `502 Bad Gateway` | Nginx could not get a valid response from the upstream backend. |
| `403 Forbidden` | Access was denied, potentially due to filesystem permissions. |
| `404 Not Found` | The requested resource or route could not be found. |
| Backend service stopped | The service may have crashed or failed to start. |

These are clues, not guaranteed diagnoses. Always inspect the relevant logs and service status.

---

## 3. Inspecting service status

We use `systemctl` to inspect and manage system services.

### Nginx

Check its current status:

```bash
sudo systemctl status nginx
```

Start it:

```bash
sudo systemctl start nginx
```

Stop it:

```bash
sudo systemctl stop nginx
```

Restart it:

```bash
sudo systemctl restart nginx
```

Reload its configuration without a full restart:

```bash
sudo systemctl reload nginx
```

Enable it to start automatically during boot:

```bash
sudo systemctl enable nginx
```

Before reloading a changed configuration, validate it:

```bash
sudo nginx -t
```

**Important distinction:**

- `start` starts a stopped service.
- `stop` stops a running service.
- `restart` stops and starts the service again.
- `reload` asks a service to reload its configuration.
- `enable` configures automatic startup at boot.

`enable` does not immediately start a stopped service. Use `start` or `enable --now` when both actions are needed.

---

## 4. Inspecting systemd journal logs

A service's logs may also be available through the systemd journal.

For example:

```bash
sudo journalctl -u nginx
```

Show only the latest entries:

```bash
sudo journalctl -u nginx -n 50
```

Follow new log entries live:

```bash
sudo journalctl -u nginx -f
```

Show logs from the current boot:

```bash
sudo journalctl -b
```

Why is this useful?

If a service crashes or fails to start, its journal may contain information about the failure.

For example, checking Nginx's journal can help investigate service startup failures. Nginx's own error log is still useful for request-processing and upstream problems.

---

## 5. PostgreSQL operational commands

Check PostgreSQL service status:

```bash
sudo systemctl status postgresql
```

Open the PostgreSQL shell as the PostgreSQL operating-system user:

```bash
sudo -u postgres psql
```

Connect directly to the EmployeeHub database:

```bash
sudo -u postgres psql -d employee_db
```

### Useful commands inside psql

| Command | Purpose |
|---|---|
| `\l` | List databases. |
| `\dt` | List tables in the current search path. |
| `\dp` | Display table, view and sequence access privileges. |
| `\dn+` | List schemas and their privileges. |
| `SHOW port;` | Display PostgreSQL's configured port. |
| `SHOW config_file;` | Display the PostgreSQL configuration file location. |
| `\q` | Exit psql. |

Remember: PostgreSQL running does not automatically mean the backend can connect to it. The database name, username, password, host, port and privileges must also be correct.

---

## 6. Network inspection commands

These commands help us understand which processes are listening on which ports.

### Show listening TCP ports

```bash
sudo ss -lntp
```

### Show listening TCP and UDP ports

```bash
sudo ss -tulpn
```

Useful options:

| Option | Meaning |
|---|---|
| `-l` | Show listening sockets. |
| `-n` | Show numeric addresses and ports. |
| `-t` | Show TCP sockets. |
| `-u` | Show UDP sockets. |
| `-p` | Show associated processes. |

For EmployeeHub, important ports include:

| Component | Port |
|---|---:|
| Nginx HTTP | 80 |
| FastAPI / Uvicorn | 8000 |
| PostgreSQL | 5432 |
| Vite development server | 5173 by default |

These are the ports used or discussed in our setup. A configured port and an actively listening port are not the same thing.

---

## 7. Backup inspection commands

Our backup directory is:

```text
/var/backups/employeehub/
```

List its contents:

```bash
sudo ls -lh /var/backups/employeehub/
```

This helps us inspect:

- Whether backup files exist.
- Their file sizes.
- Their timestamps.

Check the PostgreSQL user's cron jobs:

```bash
sudo crontab -u postgres -l
```

Run the backup script manually as the PostgreSQL operating-system user:

```bash
sudo -u postgres /usr/local/bin/employeehub-backup.sh
```

Inspect the latest cron log entries:

```bash
sudo tail -n 50 /var/backups/employeehub/cron.log
```

Follow the cron log live:

```bash
sudo tail -f /var/backups/employeehub/cron.log
```

### A practical backup troubleshooting sequence

If an expected backup is missing:

1. Check whether the cron job exists.
2. Check the cron log.
3. Check whether the script exists and has the required permissions.
4. Run the script manually as the same operating-system user.
5. Check the backup directory and its ownership.
6. Investigate any error reported by the script.

Do not assume that a cron entry means the backup completed successfully.

---

## 8. Frontend commands

Move into the frontend directory:

```bash
cd ~/employee-management-system/frontend
```

Install dependencies:

```bash
npm install
```

Start the Vite development server:

```bash
npm run dev
```

Create the production frontend build:

```bash
npm run build
```

The production build is generated in:

```text
frontend/dist/
```

Nginx serves the built frontend files in our deployment setup. The Vite development server is primarily for development, not the production frontend entry point.

---

## 9. Editing configuration files with Vim

We use Vim to edit configuration files and scripts.

Edit the Nginx configuration:

```bash
sudo vim /etc/nginx/sites-available/employeehub
```

Edit the backup script:

```bash
sudo vim /usr/local/bin/employeehub-backup.sh
```

Useful Vim commands:

| Command | Purpose |
|---|---|
| `i` | Enter insert mode. |
| `Esc` | Return to normal mode. |
| `:w` | Save. |
| `:q` | Quit. |
| `:wq` | Save and quit. |
| `:q!` | Quit without saving. |
| `/keyword` | Search for text. |
| `dd` | Delete the current line. |
| `yy` | Copy the current line. |
| `p` | Paste after the cursor. |

---

## 10. Practical troubleshooting workflow

Suppose someone reports:

**"EmployeeHub is not loading properly."**

Do not immediately restart every service. Narrow down the problem.

### Step 1 — Check Nginx

```bash
sudo systemctl status nginx
sudo nginx -t
```

Inspect its logs:

```bash
sudo tail -n 50 /var/log/nginx/error.log
```

### Step 2 — Check listening ports

```bash
sudo ss -lntp
```

Confirm whether the expected services are listening.

### Step 3 — Check PostgreSQL

```bash
sudo systemctl status postgresql
```

If necessary, connect to the database:

```bash
sudo -u postgres psql -d employee_db
```

### Step 4 — Inspect the relevant logs

Use Nginx logs for incoming requests and proxy errors. Use the relevant service journal or application logs to investigate backend failures.

### Step 5 — Fix the identified problem

Only after identifying the likely cause should you change configuration, permissions or service state.

---

## Key takeaway

Operational commands are useful only when we understand what information they provide.

- `systemctl` tells us about service state and lets us manage services.
- `journalctl` helps us inspect systemd-managed service logs.
- `tail` helps us inspect log files.
- `ss` helps us inspect listening ports and processes.
- `psql` helps us inspect PostgreSQL.
- `nginx -t` validates Nginx configuration.
- Backup commands help us verify whether backups are actually being created.

A good DevOps engineer does not blindly restart services. They inspect, isolate, diagnose and then fix the problem.
---

## 11. Interview-Style Questions to Test Understanding

These questions combine the concepts we learned. Try answering them without looking at the notes.

1. If the frontend loads but employee data does not appear, how would you identify whether the issue is in Nginx, FastAPI or PostgreSQL?

2. If Nginx returns 502, what would you check first?

3. If Uvicorn is running on port 9000 but Nginx still forwards to 8000, what happens?

4. If PostgreSQL is running but the backend cannot connect, what configuration and network details would you inspect?

5. Why is a database backup on the same disk not sufficient for disaster recovery?

6. If the backup script works manually but cron does not produce backups, what would you investigate?

7. Why do we use a separate database to test restoration?

8. Why is `pg_dump` not sufficient to back up PostgreSQL roles?

9. If `index.html` has read permission but Nginx reports permission denied, what else could prevent access?

10. What is the difference between a port being configured and a process actually listening on it?

11. Why does a React application need `try_files` fallback in Nginx?

12. Why do we use a runtime database account separately from a migration account?

13. What happens if we change the Vite development port? Does the FastAPI port need to change too?

14. What is the difference between a forward proxy and a reverse proxy?

15. Why should we run `nginx -t` before reloading Nginx?

---

## 12. Current EmployeeHub Setup – Summary

| Area | Current setup |
|---|---|
| Frontend | React + Vite |
| Backend | FastAPI + Uvicorn |
| Database | PostgreSQL |
| Database name | `employee_db` |
| Frontend development port | 5173 by default |
| Backend port | 8000 |
| PostgreSQL port | 5432 |
| Nginx HTTP port | 80 |
| Frontend production directory | `frontend/dist` |
| Nginx configuration | `/etc/nginx/sites-available/employeehub` |
| Backup directory | `/var/backups/employeehub` |
| Backup script | `/usr/local/bin/employeehub-backup.sh` |
| Backup format | PostgreSQL custom archive |
| Backup scheduler | Cron |
| Backup frequency | Hourly |
| Backup execution user | PostgreSQL OS user |
| Restore test database | `employee_db_restore_test` |

### Important remaining improvements

The current setup is a practical learning environment, not a complete production deployment.

Items still worth implementing and verifying:

- Backup retention and cleanup.
- Off-machine backup storage.
- Separate backup of PostgreSQL global objects.
- Automated backup failure monitoring.
- Regular restore drills.
- HTTPS configuration.
- A production systemd service for FastAPI.
- Final verification of Nginx filesystem permissions.

---

**Learning objective:** Be able to explain not only which commands were executed, but why each service exists, how requests travel between services, how permissions affect access, and how to recover the database if something goes wrong
