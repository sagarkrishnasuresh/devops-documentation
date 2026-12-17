# Linux Application Service Management – EmployeeHub

## 1. Objective

Configure the EmployeeHub FastAPI backend as a Linux systemd service to manage its lifecycle through `systemctl` instead of manually running Uvicorn commands in the terminal.

## 2. Systemd Service Configuration

Created the service file:

```bash
sudo vim /etc/systemd/system/employeehub-backend.service
```

Configuration:

```ini
[Unit]
Description=EmployeeHub FastAPI Backend
After=network.target postgresql.service

[Service]
Type=simple

User=mohammedfayizt
Group=mohammedfayizt

WorkingDirectory=/home/mohammedfayizt/employee-management-system/backend

Environment=PYTHONUNBUFFERED=1

ExecStart=/home/mohammedfayizt/employee-management-system/backend/venv/bin/uvicorn main:app --host 127.0.0.1 --port 8000

Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### Configuration Details

- **Description:** Identifies the service as the EmployeeHub FastAPI backend.
- **After:** Specifies that the service should start after the network target and PostgreSQL service.
- **Type=simple:** Runs Uvicorn as the main service process.
- **User and Group:** Runs the backend under the application's Linux user instead of root.
- **WorkingDirectory:** Sets the backend directory as the working directory.
- **Environment=PYTHONUNBUFFERED=1:** Prevents Python from buffering standard output and error, allowing logs to be emitted immediately.
- **ExecStart:** Starts the FastAPI application using the Uvicorn executable inside the project's virtual environment.
- **Restart=on-failure:** Automatically restarts the service when its process exits unsuccessfully.
- **RestartSec=5:** Waits five seconds before attempting a restart.
- **WantedBy=multi-user.target:** Defines the systemd target associated with enabling the service at boot.

## 3. Reload Systemd Configuration

After creating or modifying a service file, reload systemd so it recognizes the configuration.

```bash
sudo systemctl daemon-reload
```

## 4. Verify Service Configuration

Checked the service file for configuration errors:

```bash
sudo systemd-analyze verify /etc/systemd/system/employeehub-backend.service
```

Inspected the loaded service configuration:

```bash
systemctl cat employeehub-backend.service
```

## 5. Manage the Application Service

Used systemctl to control the backend service.

**Start the backend:**

```bash
sudo systemctl start employeehub-backend
```

**Stop the backend:**

```bash
sudo systemctl stop employeehub-backend
```

**Restart the backend:**

```bash
sudo systemctl restart employeehub-backend
```

**Check service status:**

```bash
systemctl status employeehub-backend
```

**Check whether the service is active:**

```bash
systemctl is-active employeehub-backend
```

## 6. Automatic Restart Behaviour

Configured:

```ini
Restart=on-failure
RestartSec=5
```

This allows systemd to restart the backend automatically if the Uvicorn process terminates unsuccessfully.

This is useful for recovering from unexpected application process failures without requiring manual intervention.

## 7. Boot-Time Behaviour

The backend service was intentionally kept disabled at boot.

Checked its enablement state:

```bash
systemctl is-enabled employeehub-backend
```

The service can still be started and stopped manually using `systemctl`.

Disabling a service at boot does not prevent systemd from starting it manually.

## 8. Result

- Configured FastAPI as a systemd-managed Linux service.
- Established application execution under a non-root user.
- Configured the working directory and virtual environment executable.
- Implemented automatic restart behaviour for process failures.
- Practised service lifecycle management using `systemctl`.
- Verified the service configuration using `systemd-analyze`.
- Kept automatic boot startup disabled to allow manual service control.