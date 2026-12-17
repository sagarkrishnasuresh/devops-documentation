# EmployeeHub – Nginx Setup and Configuration

## 1. Objective

This document records the steps followed to configure Nginx for the EmployeeHub application on Ubuntu.

The setup includes:

- Installing and checking Nginx.
- Preparing the React production build.
- Configuring Nginx to serve frontend assets.
- Configuring reverse proxying to FastAPI.
- Enabling the Nginx site.
- Resolving filesystem permission issues.
- Testing frontend and backend connectivity.
- Exploring Nginx access and error logs.
- Understanding and verifying Logrotate.

## 2. System Setup

### 2.1 Application Architecture

EmployeeHub consists of three main application components.

| Component | Technology | Port |
|---|---|---:|
| Frontend | React + Vite | Served through Nginx on 80 |
| Backend | FastAPI + Uvicorn | 8000 |
| Database | PostgreSQL | 5432 |
| Web server / Reverse proxy | Nginx | 80 |

The intended request flow:

```text
                   Client Browser
                         |
                         v
                    Nginx :80
                         |
                +--------+--------+
                |                 |
                v                 v
          Frontend Request    API Request
                |                 |
                v                 v
          frontend/dist      FastAPI :8000
                                  |
                                  v
                             PostgreSQL
                                :5432
```

Nginx acts as the entry point for incoming HTTP requests.

It serves frontend files directly and forwards API requests to the FastAPI backend.

### 2.2 Install Nginx

Update the package list:

```bash
sudo apt update
```

Install Nginx:

```bash
sudo apt install nginx -y
```

Check the service:

```bash
sudo systemctl status nginx
```

Check whether it is running:

```bash
systemctl is-active nginx
```

Expected output:

```text
active
```

Nginx runs as a systemd-managed service.

## 3. Prepare the Frontend Production Build

Nginx serves static files. It does not run the React development server.

Therefore, we first generated a production build of the frontend.

Navigate to the frontend directory:

```bash
cd ~/employee-management-system/frontend
```

Install dependencies:

```bash
npm install
```

Generate the production build:

```bash
npm run build
```

Vite generates the production files inside:

```text
frontend/dist/
```

Typical structure:

```text
dist/
├── index.html
└── assets/
    ├── index-xxxx.js
    └── index-xxxx.css
```

These are the files that Nginx will serve to the browser.

## 4. Create the Nginx Site Configuration

Nginx stores available site configurations under:

```text
/etc/nginx/sites-available/
```

We created the EmployeeHub configuration at:

```text
/etc/nginx/sites-available/employeehub
```

Create or edit the file:

```bash
sudo vim /etc/nginx/sites-available/employeehub
```

Configuration:

```nginx
server {
    listen 80;
    server_name localhost;

    root /home/mohammedfayizt/employee-management-system/frontend/dist;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/v1/ {
        proxy_pass http://127.0.0.1:8000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 4.1 Understanding the server block

```nginx
server {
    ...
}
```

A server block defines how Nginx handles requests matching its listening address and hostname.

It is also known as a virtual host.

### 4.2 Listening port

```nginx
listen 80;
```

Nginx listens for HTTP requests on port 80.

HTTPS normally uses port 443, but we configured HTTP