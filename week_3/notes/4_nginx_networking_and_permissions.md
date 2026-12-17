# Nginx, Networking, FastAPI, and Linux Permissions


## 1. Understanding Nginx

### 1.1 What is Nginx?

Nginx is a web server that can also act as a:

- Reverse proxy.
- Load balancer.
- TLS termination point.
- Static file server.

In EmployeeHub, we use Nginx for three main responsibilities:

1. Serve the React production build.
2. Forward API requests to FastAPI.
3. Provide a single HTTP entry point for the application.

Our simplified architecture:

```text
                    BROWSER
                       |
                       |
                       v
                  NGINX :80
                       |
              +--------+--------+
              |                 |
              v                 v
        FRONTEND FILES       FASTAPI
        frontend/dist       :8000
                                |
                                v
                            POSTGRESQL
                              :5432
```

The browser communicates with Nginx.

Nginx either returns a static file or forwards the request to the backend.

### 1.2 What is a reverse proxy?

A reverse proxy receives requests from clients and forwards them to the appropriate backend service.

For EmployeeHub:

```text
Browser
   |
   | HTTP request
   v
Nginx
   |
   +---- Request for frontend
   |          |
   |          v
   |      Static files
   |
   +---- Request for API
              |
              v
          FastAPI :8000
```

The browser does not need to know the internal backend address.

For example, the browser requests:

```text
http://localhost/api/v1/employees
```

Nginx forwards it internally to:

```text
http://127.0.0.1:8000/api/v1/employees
```

This is reverse proxying.

### 1.3 Forward proxy versus reverse proxy

**Forward proxy:**

Acts on behalf of clients when they access external servers.

```text
Client
   |
   v
Forward Proxy
   |
   v
Internet Server
```

**Reverse proxy:**

Acts on behalf of backend servers when clients access an application.

```text
Client
   |
   v
Reverse Proxy
   |
   v
Backend Server
```

Our Nginx configuration uses the reverse-proxy model.

---

## 2. Why do we need Nginx if FastAPI can already serve APIs?

FastAPI and Nginx have different responsibilities.

| Nginx | FastAPI |
|---|---|
| Serves frontend static files. | Handles application logic. |
| Receives browser requests. | Processes API requests. |
| Routes requests to backend services. | Executes API operations. |
| Can handle TLS termination when configured. | Handles application-level authentication and validation. |

Nginx provides a separate web-server layer.

FastAPI focuses on the application's API and business logic.

They complement each other rather than replacing each other.

---

## 3. Understanding the React production build

### 3.1 Why does Nginx serve `frontend/dist` instead of React source files?

Our frontend is developed using React and Vite.

During development, we work with source files such as:

```text
frontend/
├── src/
│   ├── components/
│   ├── pages/
│   └── api/
├── package.json
└── vite.config.ts
```

These source files need to be processed by the frontend build tool.

We run:

```bash
npm run build
```

Vite processes the application and generates production-ready static files.

The output directory is:

```text
frontend/
└── dist/
    ├── index.html
    └── assets/
        ├── index-abc123.js
        └── index-def456.css
```

Nginx serves the generated files inside `dist`.

### 3.2 Does Nginx generate the `dist` directory?

No.

Vite creates the production build.

Nginx only serves the files.

The distinction:

```text
React source code
       |
       v
npm run build
       |
       v
Vite processes the source
       |
       v
frontend/dist
       |
       v
Nginx serves the generated files
```

If we change frontend source code, we must generate a new production build before Nginx can serve those changes.

The existence of `dist` alone does not tell us who generated it. It could have been generated manually, by a deployment script or by an automated pipeline.

### 3.3 What is the difference between `npm run build` and `npm run dev`?

| Command | Purpose |
|---|---|
| `npm run dev` | Starts the Vite development server. |
| `npm run build` | Generates the production build. |

The development server supports features such as hot module replacement.

The production build produces static files that can be served by Nginx.

They are not the same deployment approach.

### 3.4 What does `npm start` do?

It runs the `start` script defined in `package.json`.

Its behaviour depends entirely on that script.

It might start a preview server, production server or another command.

We should inspect `package.json` instead of assuming what it does.

---

## 4. Understanding the Nginx `root` directive

Our configuration uses:

```nginx
root /home/mohammedfayizt/employee-management-system/frontend/dist;
```

The `root` directive defines the directory from which Nginx serves files for the relevant configuration context.

For example, a request for:

```text
http://localhost/
```

can map to:

```text
/home/mohammedfayizt/employee-management-system/frontend/dist/index.html
```

Nginx uses the requested URI together with the configured root to locate the corresponding file.

For example:

```text
Request URI:
/assets/index-abc123.js

Root:
/home/mohammedfayizt/employee-management-system/frontend/dist

Resulting file path:
/home/mohammedfayizt/employee-management-system/frontend/dist/assets/index-abc123.js
```

This is how Nginx locates frontend assets.

---

## 5. Understanding `try_files`

Our configuration uses:

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

This is especially important for React applications using client-side routing.

### 5.1 What does `try_files` do?

Nginx checks the requested path in the order specified.

In our configuration:

1. `$uri` — Check whether the requested URI corresponds to a file.
2. `$uri/` — Check whether it corresponds to a directory.
3. `/index.html` — If neither matches, internally fall back to `index.html`.

### 5.2 Why does React need this?

Imagine a customer opens:

```text
http://localhost/employees
```

The browser sends a request for `/employees`.

But there may not be a physical file called `employees` inside `frontend/dist`.

Without the fallback, Nginx may return 404.

However, `/employees` is a route handled by React Router.

Nginx needs to return the React application's `index.html` so that the browser can run the JavaScript application.

React Router then identifies the `/employees` route and displays the appropriate page.

The flow:

```text
Browser requests /employees
          |
          v
        Nginx
          |
          v
Does the physical file exist?
          |
          +---- Yes ----> Serve the file
          |
          +---- No
                 |
                 v
          Return index.html
                 |
                 v
          Browser executes React
                 |
                 v
          React Router handles
          /employees
```

**Important:** `try_files` is a fallback for frontend routes. API requests should be handled by their separate API location, not accidentally returned as the React HTML page.

---

## 6. Understanding `proxy_pass`

Our configuration uses:

```nginx
location /api/v1/ {
    proxy_pass http://127.0.0.1:8000;
}
```

This tells Nginx to forward requests matching `/api/v1/` to the backend at `127.0.0.1:8000`.

For example:

```text
Browser request:
http://localhost/api/v1/employees
```

Nginx forwards it to:

```text
http://127.0.0.1:8000/api/v1/employees
```

### 6.1 Why does the API path remain unchanged?

Notice the `proxy_pass` value:

```nginx
proxy_pass http://127.0.0.1:8000;
```

There is no URI suffix after the upstream address.

In this configuration, the original request URI is passed through.

That is why `/api/v1/employees` remains `/api/v1/employees` when forwarded to FastAPI.

This matters because our FastAPI routes use the `/api/v1` prefix.

A different `proxy_pass` URI configuration can change how Nginx constructs the upstream URI, so the trailing slash and URI portion should not be changed casually.

---

## 7. Understanding `proxy_set_header`

Our configuration uses:

```nginx
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

These directives pass useful request information to the backend.

| Header | Purpose |
|---|---|
| `Host` | Original host requested by the client. |
| `X-Real-IP` | Client IP address as seen by Nginx. |
| `X-Forwarded-For` | Forwarded client IP address chain. |
| `X-Forwarded-Proto` | Original request scheme, such as HTTP or HTTPS. |

Why is this useful?

Because Nginx is between the browser and FastAPI.

The backend receives the connection from Nginx, not directly from the browser.

These headers help the backend understand information about the original request.

The backend must be configured to trust the proxy before relying on forwarded headers for security-sensitive decisions.

---

## 8. Understanding `sites-available` and `sites-enabled`

On Ubuntu's common Nginx package layout, configurations are organised like this:

```text
/etc/nginx/
│
├── sites-available/
│   └── employeehub
│
└── sites-enabled/
    └── employeehub -> ../sites-available/employeehub
```

### 8.1 What is `sites-available`?

It contains site configuration files.

We created:

```text
/etc/nginx/sites-available/employeehub
```

This stores the EmployeeHub Nginx configuration.

### 8.2 What is `sites-enabled`?

It contains symbolic links to configurations that should be loaded.

We enabled our site using:

```bash
sudo ln -s /etc/nginx/sites-available/employeehub \
  /etc/nginx/sites-enabled/
```

A symbolic link points to another file or directory.

This approach makes it easier to enable or disable individual sites without deleting their original configuration files.

### 8.3 Why did we remove the default Nginx site?

We removed the default enabled site:

```bash
sudo rm /etc/nginx/sites-enabled/default
```

This avoided the default welcome-page configuration interfering with our intended local EmployeeHub site.

The original configuration file in `sites-available` may still exist.

Removing the enabled symbolic link does not necessarily delete the original configuration file.

---

## 9. Testing and reloading Nginx

After changing Nginx configuration, we should not immediately reload it without checking for errors.

### 9.1 What does `nginx -t` do?

We use:

```bash
sudo nginx -t
```

It checks the Nginx configuration for syntax and configuration errors.

If the test succeeds, Nginx reports that the configuration test is successful.

This does not prove that every upstream service is healthy or every requested file is accessible. It verifies the configuration test itself.

### 9.2 Reload versus restart

**Reload:**

```bash
sudo systemctl reload nginx
```

Nginx reloads its configuration while generally keeping the service available.

**Restart:**

```bash
sudo systemctl restart nginx
```

The service is stopped and started again.

For ordinary configuration changes, reload is normally preferred after a successful configuration test.

### 9.3 Our configuration-change workflow

The basic workflow is:

```text
Edit Nginx configuration
          |
          v
Run nginx -t
          |
          v
Configuration valid?
       /       \
     No         Yes
     |           |
     v           v
Fix error     Reload Nginx
                 |
                 v
           Verify application
```

Commands:

```bash
sudo vim /etc/nginx/sites-available/employeehub

sudo nginx -t

sudo systemctl reload nginx

sudo systemctl status nginx
```

The final verification matters. A successful reload does not prove that the frontend and API are both working correctly.

---

## 10. Nginx troubleshooting basics

When EmployeeHub is not working, first identify which responsibility is failing.

### Case 1: Website does not load

Check Nginx:

```bash
sudo systemctl status nginx
```

Check whether Nginx is listening:

```bash
sudo ss -lntp | grep ':80'
```

Check its configuration:

```bash
sudo nginx -t
```

### Case 2: Frontend loads, but a page returns 404 after refreshing

Check the SPA fallback:

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

The issue may be that the frontend route is not falling back to `index.html`.

### Case 3: Frontend loads, but API requests fail

Check:

1. Whether the API request reaches Nginx.
2. Whether the API location matches the requested path.
3. Whether FastAPI is running.
4. Whether the upstream address and port are correct.
5. Nginx's error log.

A working frontend does not automatically mean the backend is healthy.

### Case 4: Nginx returns 502

A 502 generally means a gateway or reverse proxy could not successfully communicate with its upstream service, or received an invalid upstream response.

For EmployeeHub, possible causes include:

- FastAPI is not running.
- FastAPI listens on a different port.
- Nginx has an incorrect `proxy_pass` target.
- The upstream connection is refused.
- The backend closes the connection unexpectedly.

Useful commands:

```bash
sudo systemctl status nginx

sudo ss -lntp | grep ':8000'

sudo tail -n 50 /var/log/nginx/error.log
```

The next step is to test whether the backend itself responds locally.

For example:

```bash
curl -i http://127.0.0.1:8000/
```

Use an endpoint that actually exists in the application when testing a specific API route.

A 404 from a reachable backend is different from a connection failure: it can indicate that the server responded, but the requested route does not exist.

---

## 11. Important Nginx commands

```bash
# Check service status
sudo systemctl status nginx

# Start Nginx
sudo systemctl start nginx

# Stop Nginx
sudo systemctl stop nginx

# Restart Nginx
sudo systemctl restart nginx

# Reload configuration
sudo systemctl reload nginx

# Enable Nginx at boot
sudo systemctl enable nginx

# Test configuration
sudo nginx -t

# Inspect listening TCP ports
sudo ss -lntp

# Inspect access log
sudo tail -f /var/log/nginx/access.log

# Inspect error log
sudo tail -f /var/log/nginx/error.log
```

### Editing the EmployeeHub configuration

We use Vim:

```bash
sudo vim /etc/nginx/sites-available/employeehub
```

Remember:

- Edit the configuration in `sites-available`.
- Test it using `nginx -t`.
- Reload Nginx after a successful test.
- Verify the actual application behaviour.

## 12. Understanding network ports

### 12.1 What is a port?

A port identifies a particular network service or application endpoint on a machine.

Imagine a server running multiple services:

```text
                    SERVER
                       |
          +------------+------------+
          |            |            |
          v            v            v
        Nginx        FastAPI    PostgreSQL
         :80          :8000        :5432
```

All three services can run on the same machine because they listen on different ports.

A port helps the operating system deliver incoming network traffic to the appropriate listening service.

### 12.2 Common ports in EmployeeHub

| Component | Port | Purpose |
|---|---:|---|
| Nginx / HTTP | 80 | Browser access |
| Nginx / HTTPS | 443 | Secure browser access when configured |
| Vite | 5173 | Frontend development server |
| FastAPI / Uvicorn | 8000 | Backend API |
| PostgreSQL | 5432 | Database connections |

Important: these are defaults or conventions, not mandatory port numbers.

Our EmployeeHub setup uses Nginx on HTTP port 80 and FastAPI on port 8000. Port 443 is a standard HTTPS port; do not assume HTTPS is configured just because it appears in this table.

---

## 13. Are ports fixed?

No.

A service can listen on a different port if configured to do so.

For example, Uvicorn normally uses port 8000 by default, but we can run it on port 9000:

```bash
uvicorn app.main:app --host 127.0.0.1 --port 9000
```

The important thing is that other services connecting to Uvicorn must use the correct destination port.

For example, if Nginx still forwards requests to port 8000 while FastAPI listens on port 9000, the connection will fail.

The same principle applies to PostgreSQL and other services.

---

## 14. Where are ports configured?

Different services have different configuration locations.

| Component | Configuration |
|---|---|
| Vite | `vite.config.ts` or CLI arguments |
| Uvicorn | CLI arguments, Python startup code or service configuration |
| PostgreSQL | `postgresql.conf` |
| Nginx | Nginx site configuration |

For PostgreSQL, we can inspect the active port from its SQL shell:

```sql
SHOW port;
```

To inspect the configuration file:

```sql
SHOW config_file;
```

Remember that a configuration file tells us the intended configuration. We should also inspect the actual running process and listening sockets.

---

## 15. Configured port versus listening port

These are two different things.

**Configured port:** The port specified in a service's configuration.

**Listening port:** A port that a running process has actually opened and is listening on.

For example:

Imagine Uvicorn is configured to use port 8000.

But the process has crashed.

The configuration still says 8000, but there is no running Uvicorn process listening on that port.

This distinction is important during troubleshooting.

### 15.1 How do we inspect listening ports?

We use:

```bash
sudo ss -lntp
```

Meaning:

| Option | Meaning |
|---|---|
| `-l` | Show listening sockets |
| `-n` | Show numeric addresses and ports |
| `-t` | Show TCP sockets |
| `-p` | Show associated processes where permissions allow |

To filter for our EmployeeHub ports:

```bash
sudo ss -lntp | grep -E ':(80|443|5173|8000|5432)\b'
```

This helps us check which expected TCP ports are actually listening.

If a port does not appear, possible explanations include:

- The service is not running.
- The service failed to start.
- The service is listening on another port.
- The service is listening on a different address family or interface.

Do not conclude that a service is down from one filtered command alone. Inspect its service status and full socket listing too.

---

## 16. Understanding localhost and 127.0.0.1

`localhost` refers to the local machine.

It commonly resolves to the IPv4 loopback address:

```text
127.0.0.1
```

For example:

```text
http://127.0.0.1:8000
```

means port 8000 on the same machine.

Suppose Nginx and FastAPI run on the same server.

Nginx can connect to FastAPI through:

```text
127.0.0.1:8000
```

The request does not need to travel through the server's public network interface.

### 16.1 What is a loopback address?

A loopback address allows a machine to communicate with itself.

For example:

```text
Nginx
  |
  | Connect to 127.0.0.1:8000
  |
  v
FastAPI on the same machine
```

This is useful when services communicate internally on one server.

### 16.2 Does binding to 127.0.0.1 make a service publicly accessible?

No.

If Uvicorn listens only on:

```text
127.0.0.1:8000
```

it accepts connections through the loopback interface.

Other machines cannot directly connect to that loopback address to reach this server's Uvicorn process.

For our same-machine Nginx-to-FastAPI arrangement, this is appropriate.

---

## 17. Understanding 0.0.0.0

You may see this command:

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

What does `0.0.0.0` mean?

It is commonly used as a bind address instructing the application to listen on all available IPv4 network interfaces.

For example:

```text
Server
  |
  +---- Loopback interface
  |
  +---- Ethernet interface
  |
  +---- Wi-Fi interface
```

A service bound to `0.0.0.0` can accept connections through its available IPv4 interfaces, subject to firewall and network configuration.

### 17.1 127.0.0.1 versus 0.0.0.0

| Address | Meaning |
|---|---|
| `127.0.0.1` | Listen only on the IPv4 loopback interface |
| `0.0.0.0` | Listen on all available IPv4 interfaces |

Important distinction:

- `127.0.0.1` is an address clients can connect to locally.
- `0.0.0.0` is normally a bind instruction, not the destination address clients should use.

For EmployeeHub, when Nginx and FastAPI are on the same machine, binding FastAPI to `127.0.0.1` is a suitable approach.

Do not expose a backend on all interfaces unnecessarily. Choose the bind address based on the actual network architecture.

---

## 18. What happens if we change FastAPI's port?

Suppose FastAPI initially runs on port 8000.

```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Now we change it to port 9000:

```bash
uvicorn app.main:app --host 127.0.0.1 --port 9000
```

FastAPI now listens on port 9000.

But other components may still be configured to connect to port 8000.

In EmployeeHub, we need to check:

1. Nginx's `proxy_pass`.
2. Vite's development proxy target.
3. Any scripts or other services that call the backend directly.

For example, the old Nginx configuration:

```nginx
location /api/v1/ {
    proxy_pass http://127.0.0.1:8000;
}
```

Must be updated to:

```nginx
location /api/v1/ {
    proxy_pass http://127.0.0.1:9000;
}
```

After updating the configuration:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

The important principle:

**Changing a service's listening port does not automatically update the clients or proxies that connect to it.**

---

## 19. What happens if we change PostgreSQL's port?

Suppose PostgreSQL initially listens on port 5432.

Our backend connection URL might look like:

```text
postgresql://app_user:password@localhost:5432/employee_db
```

If PostgreSQL is changed to port 5433, the backend must connect using the new port:

```text
postgresql://app_user:password@localhost:5433/employee_db
```

Otherwise, the backend will continue attempting to connect to the old port.

This can result in a database connection failure.

The same rule applies to any service that depends on PostgreSQL.

---

## 20. Does changing Vite's port require changing FastAPI's port?

No.

Vite and FastAPI are independent services.

For example:

```text
Vite       :5174
FastAPI    :8000
PostgreSQL :5432
```

Changing Vite from port 5173 to 5174 does not automatically change the FastAPI or PostgreSQL ports.

However, anything that depends on Vite's address may need to be updated, such as browser URLs or development integrations.

---

## 21. Understanding Vite's development proxy

During development, the browser communicates with the Vite development server.

For example:

```text
Browser
   |
   | http://localhost:5173
   v
Vite development server
   |
   | API proxy
   v
FastAPI :8000
```

Our Vite configuration forwards API requests to FastAPI.

This allows frontend code to request a relative API path rather than directly specifying the backend's address.

For example, the browser requests:

```text
http://localhost:5173/api/v1/employees
```

Vite forwards the request internally to:

```text
http://127.0.0.1:8000/api/v1/employees
```

The browser continues to see the Vite URL.

This is proxying, not a browser redirect.

### 21.1 What was our Vite proxy configuration?

```typescript
import path from "path";
import tailwindcss from "@tailwindcss/vite";
import react from "@vitejs/plugin-react";
import { defineConfig, loadEnv } from "vite";

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), "");
  const proxyTarget =
    env.VITE_API_PROXY_TARGET || "http://127.0.0.1:8000";

  return {
    plugins: [react(), tailwindcss()],
    resolve: {
      alias: {
        "@": path.resolve(__dirname, "./src"),
      },
    },
    server: {
      proxy: {
        "/api": {
          target: proxyTarget,
          changeOrigin: true,
        },
        "/health": {
          target: proxyTarget,
          changeOrigin: true,
        },
      },
    },
  };
});
```

### 21.2 What does `loadEnv()` do?

It loads environment variables for the current Vite mode.

Our code:

```typescript
const env = loadEnv(mode, process.cwd(), "");
```

uses an empty prefix so the configuration file can read variables with different prefixes.

This does not mean every environment variable is automatically exposed to browser code.

Vite normally exposes only variables with the configured public prefix, which defaults to `VITE_`.

Never place secrets in frontend-exposed environment variables.

### 21.3 What does `VITE_API_PROXY_TARGET` do?

It allows the backend proxy destination to be configured through an environment variable.

Our code:

```typescript
const proxyTarget =
  env.VITE_API_PROXY_TARGET || "http://127.0.0.1:8000";
```

means:

- Use `VITE_API_PROXY_TARGET` if it has a usable value.
- Otherwise, use `http://127.0.0.1:8000`.

This avoids hardcoding the backend destination in multiple places.

### 21.4 What does `changeOrigin: true` mean?

It changes the outgoing Host header to match the proxy target's host.

It can be useful when the upstream service expects requests with its own host.

It does not change the browser's address bar or redirect the browser.

### 21.5 Vite proxy versus Nginx proxy

Both can forward requests, but they serve different stages of the application lifecycle.

| Feature | Vite proxy | Nginx proxy |
|---|---|---|
| Typical purpose | Development | Deployment / production-style serving |
| Frontend | Vite development server | React production build |
| API forwarding | Yes | Yes |
| Main responsibility | Development workflow | Web-server and reverse-proxy layer |

Our application uses:

```text
DEVELOPMENT

Browser
   |
   v
Vite :5173
   |
   v
FastAPI :8000
```

And the Nginx-based setup:

```text
DEPLOYMENT

Browser
   |
   v
Nginx :80
   |
   +----> React static files
   |
   +----> FastAPI :8000
```

Do not confuse the Vite development server with the Nginx production-style frontend serving arrangement.

---

## 22. Understanding FastAPI and Uvicorn

### 22.1 What is FastAPI and what is Uvicorn?

FastAPI is the Python framework used to define our API and application logic.

Uvicorn is an ASGI server that runs the FastAPI application and listens for network requests.

A useful mental model:

```text
Uvicorn = Network-facing server process
FastAPI = Application and API logic
```

FastAPI defines what happens when a request reaches an endpoint.

Uvicorn provides the server process that accepts and handles incoming ASGI connections.

### 22.2 What does `uvicorn main:app --reload` mean?

```bash
uvicorn main:app --reload
```

It contains three important parts:

- `uvicorn`: Starts the ASGI server.
- `main:app`: Imports the `app` object from the `main.py` module.
- `--reload`: Restarts the development server when watched files change.

The working directory matters because Python must be able to import the specified module.

### 22.3 What does `main:app` mean?

It means:

- `main` is the Python module, usually `main.py`.
- `app` is the ASGI application object defined or imported in that module.

Our project's `backend/main.py` contains:

```python
from app.main import app

__all__ = ["app"]
```

Therefore, when running from the backend directory:

```bash
uvicorn main:app
```

Uvicorn imports the `app` object from `backend/main.py`.

That file then imports the actual application from `app.main`.

### 22.4 Why does Uvicorn use port 8000?

Port 8000 is its default port when no other port is specified.

For example:

```bash
uvicorn app.main:app --reload
```

uses port 8000 by default.

We can change it:

```bash
uvicorn app.main:app --reload --port 9000
```

### 22.5 What is the difference between `--host` and `--port`?

- `--host` decides which network interface/address the server binds to.
- `--port` decides which port it listens on.

Example:

```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

This makes the backend listen locally on port 8000.

### 22.6 Does Uvicorn require a separate configuration file?

No.

It can be configured through:

- CLI arguments.
- Python startup code.
- Environment variables used by scripts or services.
- A systemd service.
- Container configuration.

For example:

```bash
uvicorn app.main:app --host 127.0.0.1 --port 9000
```

is sufficient to specify the host and port for that invocation.

### 22.7 Why should we avoid `--reload` in production?

`--reload` is intended for development.

It watches files and restarts the server when changes are detected.

Production deployment generally uses a managed process without development reload behaviour.

A service manager such as systemd can supervise the process and restart it according to configured policies.

---

## 23. Troubleshooting a 502 Bad Gateway

A 502 generally means a gateway or reverse proxy could not successfully communicate with its upstream service, or received an invalid upstream response.

In our setup, Nginx is the reverse proxy and FastAPI is the upstream service.

Possible causes:

- FastAPI is not running.
- FastAPI is listening on a different port.
- Nginx has the wrong `proxy_pass` target.
- The upstream connection is refused.
- The backend closes the connection unexpectedly.

### A practical troubleshooting sequence

**Step 1 — Check Nginx**

```bash
sudo systemctl status nginx
```

**Step 2 — Check whether FastAPI is listening**

```bash
sudo ss -lntp | grep ':8000'
```

If FastAPI was intentionally moved to port 9000, check that port instead.

**Step 3 — Inspect Nginx's error log**

```bash
sudo tail -n 50 /var/log/nginx/error.log
```

**Step 4 — Test the backend directly**

```bash
curl -i http://127.0.0.1:8000/
```

Use an endpoint that actually exists when testing a specific API route.

Interpret the result carefully:

- Connection refused: No service accepted the connection at that address and port.
- HTTP 404: A server responded, but the requested route was not found.
- HTTP 500: The application returned an internal server error.
- Successful response: The tested endpoint responded; investigate the Nginx configuration and the specific failing request next.

Do not immediately change random configuration values when a 502 appears. First identify which connection is failing.

---

## 24. Important commands to remember

```bash
# Show listening TCP sockets
sudo ss -lntp

# Show listening TCP and UDP sockets
sudo ss -tulpn

# Check Nginx
sudo systemctl status nginx

# Check PostgreSQL
sudo systemctl status postgresql

# Check whether FastAPI is listening on port 8000
sudo ss -lntp | grep ':8000'

# Test FastAPI directly
curl -i http://127.0.0.1:8000/

# Inspect Nginx errors
sudo tail -n 50 /var/log/nginx/error.log

# Inspect PostgreSQL port from psql
sudo -u postgres psql -c "SHOW port;"

# Inspect PostgreSQL configuration file
sudo -u postgres psql -c "SHOW config_file;"
```

---

## 25. Key operational principles

1. A port number is not mandatory; it is a configured endpoint.
2. A configured port does not prove that a process is listening.
3. Use `ss` to inspect active listening sockets.
4. `127.0.0.1` means the local loopback interface.
5. `0.0.0.0` is commonly used to listen on all IPv4 interfaces.
6. Changing a service's port requires checking every dependent service.
7. Vite's proxy is primarily for development.
8. Nginx's proxy handles the deployment-side web-server arrangement.
9. Uvicorn runs the FastAPI application; they are not the same component.
10. Troubleshoot a 502 by checking the actual upstream connection, not by guessing.

## 26. Understanding the Nginx permission error

### 26.1 What error did we encounter?

Nginx returned an error similar to:

```text
stat() ".../frontend/dist/index.html" failed (13: Permission denied)
```

The requested file existed, but Nginx could not access it.

Our frontend was located under:

```text
/home/mohammedfayizt/employee-management-system/frontend/dist/
```

The important question was:

**If `index.html` exists, why can't Nginx read it?**

To understand this, we need to understand Linux directory permissions.

---

## 27. Understanding Linux users and service users

When we log in to Ubuntu, we work using our Linux user account.

In our case:

```text
mohammedfayizt
```

But Nginx does not necessarily run using our account.

On our Ubuntu setup, the Nginx worker process runs as:

```text
www-data
```

We can inspect running Nginx processes:

```bash
ps aux | grep nginx
```

We may see something similar to:

```text
root      ... nginx: master process
www-data  ... nginx: worker process
```

Why are there two users?

- The master process generally starts with elevated privileges so Nginx can perform tasks such as binding to privileged ports.
- Worker processes handle client requests using the configured worker user, which is `www-data` in our setup.

The worker needs permission to access the frontend files it serves.

Giving our own Linux user access to a file does not automatically give `www-data` access.

---

## 28. Understanding Linux directory permissions

Linux permissions are commonly represented using:

```text
r = Read
w = Write
x = Execute
```

For a regular file:

| Permission | Meaning |
|---|---|
| `r` | Read file contents |
| `w` | Modify file contents |
| `x` | Execute the file, where applicable |

For a directory, the meanings are different:

| Permission | Meaning |
|---|---|
| `r` | List directory entries |
| `w` | Create, delete or rename entries, subject to other permissions |
| `x` | Traverse the directory and access entries when other permissions allow |

The directory execute permission is especially important.

### 28.1 Why does a directory need execute permission?

Consider:

```text
/home/mohammedfayizt/employee-management-system/frontend/dist/index.html
```

To reach `index.html`, the process must traverse the path:

```text
/
 |
 v
home/
 |
 v
mohammedfayizt/
 |
 v
employee-management-system/
 |
 v
frontend/
 |
 v
dist/
 |
 v
index.html
```

The process needs execute (`x`) permission on every parent directory along the path.

It also needs the appropriate read permission on the actual file.

For example, imagine:

```text
dist/                 www-data can traverse
index.html            www-data can read
```

But:

```text
/home/mohammedfayizt/ www-data cannot traverse
```

Nginx still cannot access `index.html`.

The file's own read permission is not enough.

### 28.2 Read versus execute on directories

Suppose a directory has:

```text
d--x--x--x
```

A user with the relevant execute permission can traverse it and access known entries when other permissions allow.

But that user cannot list the directory contents because read permission is absent.

This is why execute-only access can be useful when a service needs to pass through a directory without listing its contents.

---

## 29. Inspecting the complete file path with `namei`

Instead of checking only the final file, we need to inspect every directory in its path.

We used:

```bash
namei -l /home/mohammedfayizt/employee-management-system/frontend/dist/index.html
```

What does this command do?

- `namei` examines a pathname.
- `-l` displays ownership and permissions for each component.

It helps us identify exactly which directory prevents access.

Example of the kind of information it displays:

```text
f: /home/example/project/dist/index.html
drwxr-xr-x root       root       /
drwxr-xr-x root       root       home
drwx------ user       user       example
drwxr-xr-x user       user       project
drwxr-xr-x user       user       dist
-rw-r--r-- user       user       index.html
```

Here, the `example` home directory has:

```text
drwx------
```

Only its owner has directory access.

Even though `index.html` is readable by other users, `www-data` cannot traverse the home directory.

That is the problem.

The example above is illustrative; inspect the actual output on the machine before deciding which permission needs changing.

---

## 30. Why shouldn't we use chmod 777?

One possible reaction to a permission error is:

```bash
sudo chmod -R 777 /home/mohammedfayizt/employee-management-system
```

This is a bad solution.

Why?

`777` grants:

- Read permission to everyone.
- Write permission to everyone.
- Execute permission to everyone.

Applying it recursively could allow unrelated local users to modify application files, scripts and other content.

That creates unnecessary security risks.

The correct approach is to identify the exact permission that is missing and grant only what the service needs.

This is the principle of least privilege.

---

## 31. Understanding ACLs

ACL means Access Control List.

Traditional Linux permissions primarily organise access around:

- File owner.
- Group.
- Other users.

ACLs allow more specific permissions to be granted to individual users or groups.

For example, we can grant a particular user access without changing the permissions for everyone.

### 31.1 Why did we consider ACL for Nginx?

Our frontend is inside our home directory:

```text
/home/mohammedfayizt/
```

We did not want to make the entire home directory accessible to everyone just so Nginx could serve the frontend.

We considered:

```bash
sudo setfacl -m u:www-data:--x /home/mohammedfayizt
```

This grants `www-data` execute-only access to that directory.

It allows traversal without granting permission to list the directory's contents.

Important: this command only addresses the specified directory. It does not automatically fix permissions on every other parent directory or on the frontend files.

### 31.2 What does the command mean?

```bash
sudo setfacl -m u:www-data:--x /home/mohammedfayizt
```

Breaking it down:

| Part | Meaning |
|---|---|
| `setfacl` | Modify an ACL |
| `-m` | Modify or add an ACL entry |
| `u:www-data` | Target the user `www-data` |
| `--x` | Grant execute permission only |
| Path | Directory where the ACL is applied |

This is more targeted than granting broad access to all users.

### 31.3 How do we inspect ACLs?

Use:

```bash
getfacl /home/mohammedfayizt
```

For the remaining directories:

```bash
getfacl /home/mohammedfayizt/employee-management-system

getfacl /home/mohammedfayizt/employee-management-system/frontend

getfacl /home/mohammedfayizt/employee-management-system/frontend/dist
```

`getfacl` displays the access-control entries for a file or directory.

An ACL can also have a permission mask that limits the effective permissions of named users and groups. Therefore, inspect the effective permissions shown in its output rather than assuming that an ACL entry alone guarantees access.

---

## 32. Testing access as the Nginx worker user

One of the most useful troubleshooting techniques is to test access using the same Linux user that Nginx workers use.

We used:

```bash
sudo -u www-data test -r \
  /home/mohammedfayizt/employee-management-system/frontend/dist/index.html \
  && echo "Nginx can read frontend" \
  || echo "Access denied"
```

Let's understand it.

### 32.1 What does `sudo -u` do?

```bash
sudo -u www-data command
```

Runs the specified command as `www-data`.

It does not permanently change our current login user.

### 32.2 What does `test -r` do?

```bash
test -r /path/to/file
```

Checks whether the current user has permission to read the file.

It returns:

- Success if the file is readable.
- Failure if it is not readable.

The `&&` and `||` operators choose which message to print based on the command's exit status.

### 32.3 Why is this better than checking only with our own account?

Suppose we run:

```bash
cat /home/mohammedfayizt/employee-management-system/frontend/dist/index.html
```

It works.

But that only proves our current user can read the file.

It does not prove that Nginx's worker user can read it.

Testing as `www-data` checks the relevant user's access instead.

A successful `test -r` is useful, but it is not a complete proof that Nginx can serve the application. The Nginx configuration, directory traversal, file access and actual HTTP response still need to be checked.

---

## 33. A systematic Nginx permission troubleshooting procedure

When Nginx reports:

```text
Permission denied
```

Do not immediately change permissions randomly.

Follow this sequence.

### Step 1 — Identify the Nginx worker user

```bash
ps aux | grep nginx
```

Confirm which user the worker process runs as.

On our Ubuntu setup, it is `www-data`.

### Step 2 — Inspect the complete path

```bash
namei -l /home/mohammedfayizt/employee-management-system/frontend/dist/index.html
```

Look for any parent directory that `www-data` cannot traverse.

### Step 3 — Inspect ACLs

```bash
getfacl /home/mohammedfayizt

getfacl /home/mohammedfayizt/employee-management-system

getfacl /home/mohammedfayizt/employee-management-system/frontend

getfacl /home/mohammedfayizt/employee-management-system/frontend/dist
```

Check whether ACL entries or their masks restrict access.

### Step 4 — Test access as `www-data`

```bash
sudo -u www-data test -r \
  /home/mohammedfayizt/employee-management-system/frontend/dist/index.html \
  && echo "Nginx can read frontend" \
  || echo "Access denied"
```

### Step 5 — Fix only the missing permission

For example, if the home directory is the only problem, a targeted ACL can provide traversal:

```bash
sudo setfacl -m u:www-data:--x /home/mohammedfayizt
```

If another parent directory or the file itself is the problem, address that specific permission too.

Do not apply recursive world-writable permissions.

### Step 6 — Test again

Run the access test again.

Then test the application through Nginx.

The goal is not merely to make the error disappear. The goal is to give Nginx exactly the access it needs, without exposing unrelated user files.

---

## 34. Key lessons from this issue

1. Nginx workers run as a Linux user, not automatically as the person who deployed the application.
2. A file can be readable while its parent directory prevents access.
3. Directory execute permission allows traversal.
4. `namei -l` helps inspect every component of a path.
5. ACLs allow more targeted access control.
6. `getfacl` helps inspect ACL entries and effective permissions.
7. `sudo -u www-data` lets us test access as the Nginx worker user.
8. Avoid `chmod 777` as a shortcut.
9. Always verify the actual application after changing permissions.

**The important troubleshooting habit:** identify the user, inspect the complete path, find the missing permission, make the smallest necessary change and test again.
