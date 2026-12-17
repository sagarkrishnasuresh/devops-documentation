# Infrastructure and Application Monitoring – EmployeeHub

This document explains the infrastructure and application monitoring implemented for the EmployeeHub application on Ubuntu.

## 1. Monitoring Overview

EmployeeHub uses a three-tier architecture:

| Component | Technology | Port |
|---|---|---:|
| Frontend | React + Vite (production build served by Nginx) | 80 |
| Backend | FastAPI + Uvicorn | 8000 |
| Database | PostgreSQL | 5432 |

Monitoring helps verify that the required services are running, the application is responding, and the server has sufficient system resources.

The monitoring checks cover:

- Linux service status
- Backend application health
- PostgreSQL availability
- Disk usage
- Memory usage
- Failure notification

## 2. Service Availability Checks

Used `systemctl` to inspect the status of the services supporting EmployeeHub.

```bash
systemctl is-active nginx
systemctl is-active postgresql
systemctl is-active employeehub-backend
```

These commands return the current service state.

| Service | Purpose |
|---|---|
| nginx | Serves the frontend and reverse-proxies API requests |
| postgresql | Provides database services |
| employeehub-backend | Runs the FastAPI application through Uvicorn |

To inspect detailed service information:

```bash
systemctl status nginx
systemctl status postgresql
systemctl status employeehub-backend
```

## 3. PostgreSQL Availability Check

A running PostgreSQL systemd service does not necessarily prove that the database is accepting connections.

Used `pg_isready` to check whether PostgreSQL is ready to accept connections.

```bash
pg_isready
```

A successful response indicates that the PostgreSQL server is accepting connection attempts.

## 4. Application Health Check

Used `curl` to check whether the FastAPI application responds through its health endpoint.

```bash
curl -i http://127.0.0.1:8000/health
```

The request is sent directly to the backend, bypassing Nginx.

The following command checks the application through Nginx:

```bash
curl -i http://localhost/health
```

The health endpoint must be implemented and correctly routed for these checks to succeed.

### Difference between service and application health

- **Service health:** Checks whether the backend process is active under systemd.
- **Application health:** Checks whether the application actually responds to HTTP requests.

A running process does not necessarily mean that the application is functioning correctly.

## 5. Infrastructure Resource Monitoring

### Disk Usage

```bash
df -h
```

Displays filesystem capacity, used space, available space, and usage percentage.

To inspect the space occupied by a particular directory:

```bash
sudo du -sh /var/log
sudo du -sh /var/backups/employeehub
```

### Memory Usage

```bash
free -h
```

Displays total, used, free, shared, cache, and available memory, along with swap usage.

The `available` value is particularly useful when assessing how much memory is available for new applications.

### System Load

```bash
uptime
```

Displays how long the system has been running and its load averages over the last 1, 5, and 15 minutes.

### Process Monitoring

```bash
top
```

Displays running processes and their CPU and memory consumption.

For a snapshot of running processes:

```bash
ps aux
```

## 6. EmployeeHub Monitoring Script

Created a Bash script to combine service availability, application health, and basic infrastructure checks into a single monitoring report.

### Script

```bash
#!/usr/bin/env bash

REPORT=$(mktemp)
FAILED=0

check_service() {
    if systemctl is-active --quiet "$1"; then
        echo "[OK] $1 is active" >> "$REPORT"
    else
        echo "[ERROR] $1 is inactive or failed" >> "$REPORT"
        FAILED=1
    fi
}

echo "EmployeeHub Monitoring Report"
echo "Date: $(date)"
echo "------------------------------"

check_service nginx
check_service postgresql

# Backend is optional because it may be intentionally stopped during testing.
if systemctl is-active --quiet employeehub-backend; then
    echo "[OK] EmployeeHub backend is active" >> "$REPORT"

    if curl -fsS --max-time 5 http://127.0.0.1:8000/health >> "$REPORT" 2>&1; then
        echo "[OK] Application health check passed" >> "$REPORT"
    else
        echo "[ERROR] Application health check failed" >> "$REPORT"
        FAILED=1
    fi
else
    echo "[INFO] EmployeeHub backend is intentionally stopped" >> "$REPORT"
fi

echo "[INFO] Disk usage:"
df -h / >> "$REPORT"

echo "[INFO] Memory:"
free -h >> "$REPORT"

cat "$REPORT"

if [ "$FAILED" -eq 1 ]; then
    notify-send -u critical "EmployeeHub Alert" "A monitoring check failed. See the terminal or journal for details."
fi

rm -f "$REPORT"

exit "$FAILED"
```

### Script Execution

Save the script as:

```bash
employeehub-monitor.sh
```

Make it executable:

```bash
chmod +x employeehub-monitor.sh
```

Run it:

```bash
./employeehub-monitor.sh
```

### Script Functionality

| Functionality | Implementation |
|---|---|
| Temporary report creation | `mktemp` |
| Service status checks | `systemctl is-active` |
| Backend HTTP health check | `curl` |
| Disk usage | `df -h /` |
| Memory usage | `free -h` |
| Failure tracking | `FAILED` variable |
| Desktop notification | `notify-send` |
| Final exit status | `exit "$FAILED"` |

The script returns exit code `0` when no monitored check fails and `1` when a monitored check fails.

The backend is currently treated as optional because it may be intentionally stopped during testing. If backend availability becomes mandatory, its inactive state should also set `FAILED=1`.

## 7. Monitoring and Logging

Monitoring and logging serve different purposes:

| Logging | Monitoring |
|---|---|
| Records events that have occurred | Checks the current condition of the system |
| Helps investigate previous failures | Helps identify failures and resource issues |
| Uses journal and application logs | Uses service checks, HTTP requests, and resource commands |

Useful commands for investigating application and infrastructure issues:

```bash
sudo journalctl -u employeehub-backend -n 100
sudo journalctl -u nginx -n 100
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```

## 8. Current Monitoring Scope and Limitations

The implemented script provides basic operational checks, but it is not a complete production monitoring system.

Current limitations:

- No automatic CPU, memory, or disk usage thresholds.
- No continuous monitoring; the script runs only when executed.
- No persistent monitoring report because the temporary report is deleted after execution.
- Desktop notifications require a graphical session and are unsuitable for most headless production servers.
- Backend availability is currently optional.
- PostgreSQL service status and `pg_isready` do not replace an actual application database connectivity check.
- The application health endpoint must be designed to report the dependencies that matter for readiness.

## 9. Future Improvements

Possible improvements for a more complete monitoring setup:

1. Implement separate application liveness and readiness endpoints.
2. Add disk, memory, and CPU threshold checks.
3. Include PostgreSQL readiness and application database connectivity checks.
4. Persist monitoring results in a log or the system journal.
5. Schedule periodic monitoring using a systemd timer or cron.
6. Introduce Prometheus for metrics collection and Grafana for dashboards.
7. Configure an alerting mechanism suitable for a server environment.

## 10. Conclusion

Implemented a basic infrastructure and application monitoring script for EmployeeHub using Bash and standard Linux utilities.

The monitoring setup checks service availability, backend HTTP responsiveness, disk usage, and memory usage. It combines these checks into a report and returns a failure exit status when a monitored component encounters an issue.

This provides a foundation for further monitoring, alerting, and observability improvements.