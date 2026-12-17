# EmployeeHub — Complete HTTP Request Lifecycle

## Introduction

This document explains the complete journey of an HTTP request in EmployeeHub.

We will follow one customer through these stages:

1. Opening the website.
2. DNS resolution.
3. Nginx serving the frontend.
4. React starting in the browser.
5. Customer navigating to the Employees page.
6. Axios sending an API request.
7. Nginx forwarding the request to FastAPI.
8. Authentication and authorization.
9. FastAPI executing application logic.
10. SQLAlchemy communicating with PostgreSQL.
11. The response travelling back to the browser.
12. React displaying the employee data.

The objective is to understand what each component does and how they communicate.

---

# PART 1 — UNDERSTANDING THE ARCHITECTURE

## 1. EmployeeHub architecture

EmployeeHub follows a three-tier architecture.

```text
                  CUSTOMER
                      |
                      v
                REACT FRONTEND
                 (Presentation)
                      |
                      v
                    NGINX
              (Web Server / Proxy)
                      |
                      v
                   FASTAPI
                 (Application)
                      |
                      v
                 POSTGRESQL
                  (Database)
```

Each component has a separate responsibility.

| Component | Responsibility |
|---|---|
| React | Displays the user interface. |
| Nginx | Serves frontend files and forwards API requests. |
| FastAPI | Processes API requests and application logic. |
| Uvicorn | Runs the FastAPI application as an ASGI server. |
| SQLAlchemy | Allows Python to communicate with PostgreSQL. |
| PostgreSQL | Stores and retrieves application data. |

Our application uses:

- React with TypeScript.
- Vite for frontend development and building.
- React Router for frontend navigation.
- Axios for HTTP requests.
- Nginx for serving frontend files and reverse proxying.
- FastAPI for backend APIs.
- Uvicorn as the ASGI server.
- SQLAlchemy 2.0 for database operations.
- PostgreSQL 14 as the database.

---

# PART 2 — CUSTOMER OPENS THE WEBSITE

## 2. Customer enters the website URL

Imagine a customer enters:

```text
https://employeehub.example.com
```

The browser needs to find the server hosting the website.

But initially, it only knows the domain name.

It needs the server's IP address.

This is where DNS comes in.

## 3. DNS resolution

DNS stands for Domain Name System.

Its job is to translate a domain name into an IP address.

For example:

```text
employeehub.example.com
          |
          v
      DNS lookup
          |
          v
    203.0.113.10
```

Here, `203.0.113.10` is an example IP address.

The DNS server provides the IP address associated with the domain.

**Important:** DNS normally does not decide which application or port receives the HTTP request. It helps the browser find the server.

The browser then connects to that server using the appropriate protocol and port.

## 4. Understanding HTTP, HTTPS and ports

Consider these two URLs:

```text
http://employeehub.example.com
```

```text
https://employeehub.example.com
```

They use different protocols.

| Protocol | Default port |
|---|---:|
| HTTP | 80 |
| HTTPS | 443 |

When the URL does not specify a port, the browser uses the default port for the protocol.

For example:

```text
https://employeehub.example.com
```

Effectively connects to:

```text
203.0.113.10:443
```

And:

```text
http://employeehub.example.com
```

Effectively connects to:

```text
203.0.113.10:80
```

The server's operating system receives the network connection and delivers it to the process listening on the destination address and port.

For our deployment example, assume Nginx listens on port 80 for HTTP and port 443 for HTTPS.

Therefore, Nginx receives those web requests.

Example server ports:

```text
Port 22   → SSH
Port 80   → Nginx HTTP
Port 443  → Nginx HTTPS, if configured
Port 8000 → Uvicorn/FastAPI, if exposed
Port 5432 → PostgreSQL, if exposed
```

In our setup, Uvicorn listens on:

```text
127.0.0.1:8000
```

This means it accepts connections through the local machine's loopback interface, rather than directly from the public network.

---

# PART 3 — HOW NGINX SERVES THE FRONTEND

## 5. What happens when Nginx receives the first request?

The customer opens:

```text
https://employeehub.example.com
```

The browser establishes a connection to the server.

For HTTPS, TLS encryption is established before the HTTP request is exchanged.

A simplified HTTP request looks like:

```http
GET / HTTP/1.1
Host: employeehub.example.com
```

Nginx receives the request.

It checks its configuration to decide what to do with the requested path.

In EmployeeHub, Nginx has two important responsibilities:

1. Serve frontend files.
2. Forward API requests to FastAPI.

For the first request, the customer requests `/`, which is the website's root path.

Nginx serves the frontend's built files.

## 6. Where are the frontend files stored?

Our React project is developed using Vite.

During development, we work with files such as:

```text
frontend/
├── src/
│   ├── components/
│   ├── pages/
│   ├── context/
│   └── api/
├── package.json
└── vite.config.ts
```

The browser cannot directly execute our TypeScript and React source code as written.

We need to build the frontend.

We run:

```bash
npm run build
```

Vite processes the source code and generates production-ready static files.

For example:

```text
frontend/
└── dist/
    ├── index.html
    └── assets/
        ├── index-abc123.js
        └── index-def456.css
```

These are the files Nginx serves.

In our setup, they are stored on the application server's filesystem.

They do not have to come from Vercel, cloud storage or another external service.

Nginx can serve files directly from a directory on the same server.

## 7. What does Nginx actually return?

When the browser requests:

```http
GET /
```

Nginx returns `index.html`.

A simplified example:

```html
<html>
  <head>
    <script type="module" src="/assets/index-abc123.js"></script>
    <link rel="stylesheet" href="/assets/index-def456.css">
  </head>

  <body>
    <div id="root"></div>
  </body>
</html>
```

Notice something important.

The HTML contains references to JavaScript and CSS files.

It does not necessarily contain the complete EmployeeHub interface.

The browser reads the HTML and sees that it needs additional resources.

It sends more HTTP requests:

```http
GET /assets/index-abc123.js
GET /assets/index-def456.css
```

Nginx receives these requests and returns the corresponding files.

Now the browser has the HTML, JavaScript and CSS needed to start the frontend.

## 8. Who actually displays the React application?

Nginx does not execute React.

Nginx only serves the static files.

The browser downloads the JavaScript and executes it.

The JavaScript starts the React application.

React renders the user interface inside:

```html
<div id="root"></div>
```

The responsibilities are:

| Component | What it does |
|---|---|
| Nginx | Sends HTML, JavaScript and CSS files. |
| Browser | Downloads and executes JavaScript. |
| React | Builds and updates the user interface. |

---

# PART 4 — HOW FRONTEND NAVIGATION WORKS

## 9. Does every page navigation require another HTML request?

EmployeeHub is a Single Page Application (SPA).

It uses React Router.

Imagine the customer is viewing:

```text
https://employeehub.example.com/login
```

After logging in, the application navigates to:

```text
https://employeehub.example.com/employees
```

Does the browser need to download an entirely new HTML document?

Usually, no.

React Router can change the displayed page using the JavaScript application already running in the browser.

For example:

```text
Customer clicks Employees
          |
          v
React Router detects navigation
          |
          v
React displays EmployeesPage
```

This is frontend navigation.

It does not necessarily require a new request for an HTML document.

However, the Employees page needs employee records.

That is a different operation.

It requires an API request to the backend.

**Important distinction:**

- React Router handles frontend navigation.
- Axios sends HTTP requests to the backend when data is needed.

## 10. Does the entire UI download at once?

Not necessarily.

There are two common approaches.

### Approach A — Load the main application bundle

The browser downloads the main JavaScript bundle containing the application code.

React can then render different pages using the already-loaded code.

### Approach B — Lazy loading

The application can split its JavaScript into smaller chunks.

For example:

```text
Initial download:
    Login page code
    Shared application code

When Employees is opened:
    Employees page JavaScript

When Departments is opened:
    Departments page JavaScript
```

The browser downloads a chunk when it is needed and has not already downloaded it.

This is called code splitting or lazy loading.

The exact behaviour depends on the frontend's build configuration and how routes are implemented.

---

# PART 5 — CUSTOMER MAKES AN API REQUEST

## 11. Customer opens the Employees page

Now imagine the customer is logged in and opens the Employees page.

Our frontend contains:

```text
frontend/
└── src/
    └── pages/
        └── EmployeesPage.tsx
```

This page needs employee data from the backend.

It calls a function from:

```text
employeesApi.ts
```

For example:

```typescript
listEmployees()
```

A simplified implementation:

```typescript
export const listEmployees = async () => {
    const response = await apiClient.get("/employees");
    return response.data;
};
```

This function uses our configured Axios instance.

## 12. Understanding the Axios instance

Our project has:

```text
apiClient.ts
```

It configures Axios for communicating with the backend.

The base URL is:

```typescript
baseURL: "/api/v1"
```

This means when we write:

```typescript
apiClient.get("/employees");
```

The resulting request path becomes:

```text
/api/v1/employees
```

Axios also has request and response interceptors.

## 13. What is an Axios request interceptor?

Our application stores the access token in browser localStorage:

```text
employeehub_access_token
```

When an API request is about to be sent, the request interceptor reads the token.

A simplified example:

```typescript
apiClient.interceptors.request.use((config) => {
    const token = localStorage.getItem(
        "employeehub_access_token"
    );

    if (token) {
        config.headers.Authorization = `Bearer ${token}`;
    }

    return config;
});
```

What happens?

1. The frontend prepares an API request.
2. The interceptor runs before the request is sent.
3. It reads the access token from localStorage.
4. If a token exists, it adds the Authorization header.
5. Axios sends the request.

The resulting HTTP request looks like:

```http
GET /api/v1/employees HTTP/1.1
Host: employeehub.example.com
Authorization: Bearer <access_token>
```

The browser now sends this as a new HTTP request.

Nginx does not know that the customer clicked a button.

It only receives the new HTTP request.

---

# PART 6 — HOW NGINX FORWARDS THE API REQUEST

## 14. Why does the API request reach Nginx?

Look at the request URL:

```text
https://employeehub.example.com/api/v1/employees
```

It uses HTTPS.

There is no explicitly specified port, so the browser connects to port 443.

Nginx is listening on port 443 in this example.

Therefore, Nginx receives the request.

It checks the requested path:

```text
/api/v1/employees
```

Our Nginx configuration contains:

```nginx
location /api/v1/ {
    proxy_pass http://127.0.0.1:8000;
}
```

This tells Nginx:

"If a request matches `/api/v1/`, forward it to the backend server at `127.0.0.1:8000`."

Because `proxy_pass` has no URI component after the upstream address, the original request path is preserved in this example.

The backend receives:

```text
/api/v1/employees
```

## 15. What is a reverse proxy?

A reverse proxy is a server that receives requests from clients and forwards them to another server.

The client communicates with the reverse proxy rather than directly with the application server behind it.

In EmployeeHub:

```text
CUSTOMER
   |
   | HTTPS request
   v
NGINX :443
   |
   | HTTP request to local backend
   v
UVICORN :8000
   |
   v
FASTAPI
```

There are two separate connections:

1. Browser to Nginx.
2. Nginx to Uvicorn/FastAPI.

Nginx forwards the request to the backend and receives its response.

It then sends that response back to the browser.

The browser does not need to know the internal backend address.

For example, the customer uses:

```text
https://employeehub.example.com/api/v1/employees
```

But internally, Nginx forwards the request to:

```text
http://127.0.0.1:8000/api/v1/employees
```

The backend is not required to be publicly accessible.

This is one reason reverse proxies are useful in production.

---

# PART 7 — HOW THE REQUEST ENTERS FASTAPI

## 16. What is Uvicorn?

We have forwarded the request to:

```text
127.0.0.1:8000
```

But which application is listening there?

Uvicorn.

Uvicorn is an ASGI server.

ASGI stands for Asynchronous Server Gateway Interface.

Think of Uvicorn as the server that receives HTTP connections and communicates with the Python web application using the ASGI interface.

Our application is started using Uvicorn.

A simplified command:

```bash
uvicorn main:app
```

Here:

- `main` identifies the Python module.
- `app` identifies the FastAPI application object.

In our repository, the root `backend/main.py` imports the actual FastAPI application:

```python
from app.main import app

__all__ = ["app"]
```

Uvicorn loads that application.

## 17. What is the difference between Uvicorn and FastAPI?

They are not the same thing.

| Uvicorn | FastAPI |
|---|---|
| ASGI server | Python web framework |
| Receives network HTTP connections | Defines and processes application routes |
| Communicates with the application using ASGI | Handles routing, validation, dependencies and application logic |
| Listens on port 8000 in our setup | Runs as the application inside Uvicorn |

A simple mental model:

Uvicorn is the server that accepts the incoming HTTP request and passes it to FastAPI.

FastAPI decides what the application should do with that request.

---

# PART 8 — FASTAPI ROUTING AND REQUEST PROCESSING

## 18. FastAPI receives the request

Our request is:

```http
GET /api/v1/employees
```

FastAPI has registered API routes.

For example, our application includes routers for:

```text
auth
departments
employees
```

The application registers them using `include_router()`.

A simplified example:

```python
app.include_router(
    employees_router,
    prefix="/api/v1"
)
```

The employees router might contain:

```python
@router.get("/employees")
def list_employees():
    ...
```

Together, these produce:

```text
GET /api/v1/employees
```

FastAPI matches the incoming request against the registered routes.

It identifies the correct endpoint function.

Before executing the endpoint, FastAPI also handles request validation and resolves declared dependencies.

The exact execution order depends on the route and its dependency structure.

## 19. What happens if the endpoint expects input?

Consider:

```python
@router.post("/employees")
def create_employee(employee: EmployeeCreate):
    ...
```

Here, `EmployeeCreate` is a Pydantic schema.

Suppose the browser sends:

```json
{
    "name": "John",
    "email": "john@example.com",
    "department_id": 1
}
```

FastAPI reads the incoming JSON body.

Pydantic validates the data against the schema.

For example:

- Is `name` a valid string?
- Is `email` valid according to the schema?
- Is `department_id` of the expected type?
- Are required fields present?

If the request is invalid, FastAPI normally returns:

```text
422 Unprocessable Entity
```

The endpoint does not proceed with normal execution when request validation fails.

For our employee-listing GET request, there may be no request body to validate.

---

# PART 9 — AUTHENTICATION AND AUTHORIZATION

## 20. What is authentication?

Authentication answers:

"Who is making this request?"

EmployeeHub uses JWT-based authentication.

When a customer logs in, the backend creates an access token.

The frontend stores that token in localStorage.

For later API requests, Axios adds:

```http
Authorization: Bearer <access_token>
```

The backend uses this token to identify the user.

## 21. What is a FastAPI dependency?

Our backend contains:

```text
app/common/dependencies.py
```

It includes functions such as:

```python
get_current_user()
require_admin()
```

A FastAPI dependency is a function that provides something an endpoint needs before it can execute.

For example:

```python
@router.get("/employees")
def list_employees(
    current_user = Depends(get_current_user)
):
    ...
```

This tells FastAPI:

"Before calling this endpoint, resolve the `get_current_user` dependency."

The dependency handles authentication.

## 22. How does get_current_user work?

Our application receives the Bearer token.

The authentication dependency performs several checks.

### Step 1 — Extract the token

It reads the token from the Authorization header.

```http
Authorization: Bearer <access_token>
```

### Step 2 — Verify the JWT

EmployeeHub uses HS256 JWT signing.

The backend verifies the token's signature using the configured secret.

It also validates relevant claims such as expiration and subject.

A JWT contains three parts:

```text
HEADER.PAYLOAD.SIGNATURE
```

The payload contains claims such as:

| Claim | Meaning |
|---|---|
| `sub` | User identifier. |
| `role` | Role information. |
| `exp` | Expiration time. |
| `jti` | Unique token identifier. |

Important: A JWT is signed, not encrypted by default. Its payload is not secret.

### Step 3 — Check token revocation

EmployeeHub maintains a process-local set:

```python
_revoked_jtis
```

The application checks whether the token's `jti` has been revoked.

If the token has been revoked, authentication is rejected.

**Important limitation:** This set exists in application memory. It is not automatically shared between multiple Uvicorn worker processes or application instances. It is also cleared when the process restarts.

### Step 4 — Load the user

The backend uses the user identifier from the verified token to find the corresponding user in PostgreSQL.

It checks whether the user exists and is eligible to access the application.

If authentication fails, the request is rejected.

A common response is:

```text
401 Unauthorized
```

If the account is inactive, the application may return:

```text
403 Forbidden
```

The exact response depends on the implemented checks.

## 23. What is authorization?

Authentication and authorization are different.

Authentication:

"Who are you?"

Authorization:

"What are you allowed to do?"

EmployeeHub has a dependency:

```python
require_admin()
```

It checks whether the authenticated user has the required administrator role.

For example:

```text
Authenticated user
       |
       v
Is user an admin?
       |
       +------ YES ------> Continue
       |
       +------ NO -------> Reject request
```

A normal user may be authenticated but still not have permission to perform an administrator-only operation.

A common response for insufficient permission is:

```text
403 Forbidden
```

EmployeeHub loads the current user from the database. The current database role should be used as the authoritative role rather than blindly trusting an old role claim inside a JWT.

---

# PART 10 — APPLICATION LOGIC AND DATABASE

## 24. What is a service layer?

After the request passes the required validation, authentication and authorization checks, the endpoint executes its application logic.

Our EmployeeHub backend separates responsibilities into modules such as:

```text
employees/
├── routes.py
├── schemas.py
├── service.py
└── models.py
```

Each file has a different purpose.

| File | Responsibility |
|---|---|
| `routes.py` | Defines HTTP endpoints. |
| `schemas.py` | Defines and validates request/response data. |
| `service.py` | Contains application/business logic. |
| `models.py` | Defines database models. |

The route receives the HTTP request and coordinates the required work.

The service layer handles business logic.

For example, when creating an employee, the service may:

1. Check whether the email is already registered.
2. Validate business rules.
3. Create an employee record.
4. Save it to the database.

The exact operations depend on the implementation.

## 25. How does Python communicate with PostgreSQL?

Our project uses SQLAlchemy 2.0.

SQLAlchemy is an ORM and database toolkit.

ORM stands for Object Relational Mapper.

It allows Python code to work with database tables through Python objects and SQL expressions.

Our database configuration is in:

```text
app/database.py
```

It defines:

- SQLAlchemy Engine.
- SessionLocal.
- Base metadata.

The runtime application connects using:

```text
DATABASE_URL
```

The runtime database user is:

```text
app_user
```

This user has the permissions required by the running application.

## 26. What happens when the application queries employees?

Imagine the service needs all employee records.

It uses a SQLAlchemy database session.

Conceptually:

```python
employees = db.query(Employee).all()
```

This is a simplified example; the actual project may use SQLAlchemy's newer `select()` style.

SQLAlchemy translates the database operation into SQL.

Conceptually, PostgreSQL receives:

```sql
SELECT * FROM employees;
```

PostgreSQL executes the query.

It checks the requested table, permissions and query conditions.

It retrieves the matching records and sends the result back through the database connection.

The flow is:

```text
FastAPI endpoint
       |
       v
Service layer
       |
       v
SQLAlchemy
       |
       v
SQL query
       |
       v
PostgreSQL
       |
       v
Query results
       |
       v
SQLAlchemy objects
       |
       v
Service layer
```

PostgreSQL is responsible for storing and retrieving the actual data.

SQLAlchemy provides the Python-side interface for interacting with it.

---

# PART 11 — HOW THE RESPONSE RETURNS TO THE CUSTOMER

## 27. PostgreSQL returns the data

Suppose PostgreSQL finds three employees.

It returns the records to the application through SQLAlchemy.

The service layer receives the results.

The endpoint then prepares the response.

For example:

```json
[
    {
        "id": 1,
        "name": "John",
        "department": "Engineering"
    },
    {
        "id": 2,
        "name": "Mary",
        "department": "HR"
    }
]
```

FastAPI serializes the response into JSON.

It also sets the HTTP status code.

For a successful GET request:

```text
200 OK
```

For a successful employee creation:

```text
201 Created
```

## 28. How does the response reach the browser?

The response travels back through the server path.

```text
PostgreSQL
    |
    v
SQLAlchemy
    |
    v
Service layer
    |
    v
FastAPI
    |
    v
Uvicorn
    |
    v
Nginx
    |
    v
Browser
```

Nginx receives the response from its upstream backend and sends it back to the customer over the original client connection.

The browser receives the HTTP response.

Axios receives the response and makes the response data available to the frontend.

For example:

```typescript
const response = await apiClient.get("/employees");

return response.data;
```

The React component receives the employee data.

It updates its state.

React re-renders the relevant part of the interface.

The customer sees the employee list.

This completes one request-response cycle.

---

# PART 12 — WHAT HAPPENS WHEN SOMETHING GOES WRONG?

A request does not always succeed.

Different components can return different errors.

| Status code | Meaning | Example |
|---|---|---|
| 200 | OK | Employee list retrieved. |
| 201 | Created | Employee created successfully. |
| 400 | Bad Request | Application rejects an invalid request. |
| 401 | Unauthorized | Missing, invalid or expired authentication. |
| 403 | Forbidden | User lacks required permission. |
| 404 | Not Found | Requested resource or route does not exist. |
| 409 | Conflict | Duplicate employee email. |
| 422 | Unprocessable Entity | Request data fails validation. |
| 500 | Internal Server Error | Unexpected backend error. |
| 502 | Bad Gateway | Nginx receives an invalid response from its upstream. |
| 504 | Gateway Timeout | Nginx does not receive an upstream response in time. |

The status code tells the client what happened at the HTTP level.

## 29. What happens when the token expires?

Suppose the user makes an API request with an expired JWT.

The authentication dependency rejects it.

FastAPI returns:

```text
401 Unauthorized
```

Axios receives the response.

Our project has a response interceptor that handles 401 errors.

It clears the stored token and redirects the customer to the login page.

Conceptually:

```text
API request
    |
    v
FastAPI authentication
    |
    v
Token expired
    |
    v
401 Unauthorized
    |
    v
Axios response interceptor
    |
    v
Clear localStorage token
    |
    v
Redirect to /login
```

This is how the frontend reacts to authentication failures.

---

# PART 13 — COMPLETE REQUEST FLOW

## 30. Entire journey from URL to database and back

Imagine the customer wants to view employees.

### Initial website loading

```text
1. Customer enters https://employeehub.example.com

2. Browser performs DNS resolution.

3. DNS returns the server's IP address.

4. Browser connects to the server using HTTPS.

5. Nginx receives the connection on port 443.

6. Browser requests GET /

7. Nginx returns index.html.

8. Browser requests JavaScript and CSS files.

9. Nginx serves the static frontend assets.

10. Browser executes JavaScript.

11. React starts and renders the application.
```

### Customer requests employee data

```text
12. Customer opens the Employees page.

13. React Router displays EmployeesPage.

14. EmployeesPage calls listEmployees().

15. employeesApi.ts uses the configured Axios instance.

16. Axios request interceptor reads the access token.

17. Axios adds the Authorization header.

18. Browser sends GET /api/v1/employees.

19. Nginx receives the API request.

20. Nginx matches location /api/v1/.

21. Nginx forwards the request to 127.0.0.1:8000.

22. Uvicorn receives the HTTP request.

23. Uvicorn passes it to FastAPI through ASGI.

24. FastAPI matches the registered route.

25. FastAPI resolves the route's dependencies.

26. Authentication dependency verifies the JWT.

27. The backend checks token revocation and loads the user.

28. Authorization checks run if required by the route.

29. The endpoint executes.

30. The service layer performs application logic.

31. SQLAlchemy executes the required database query.

32. PostgreSQL retrieves employee records.

33. Results return to SQLAlchemy.

34. The service and endpoint prepare the response.

35. FastAPI serializes the response into JSON.

36. Uvicorn sends the response to Nginx.

37. Nginx returns the response to the browser.

38. Axios receives the response.

39. React updates its state.

40. React renders the employee list.

41. Customer sees the employee records.
```

## 31. Complete architecture diagram

```text
                    CUSTOMER
                        |
                        |
                Enters website URL
                        |
                        v
                       DNS
                        |
                  Resolves domain
                        |
                        v
                SERVER PUBLIC IP
                        |
                        v
                 NGINX :443
                        |
              +---------+----------+
              |                    |
              |                    |
        FRONTEND REQUEST       API REQUEST
              |                    |
              v                    v
       Serve index.html       Reverse proxy
       JS and CSS files            |
              |                    v
              v              UVICORN :8000
       Browser executes             |
       React application            v
              |                  FASTAPI
              |                    |
              |              Route matching
              |                    |
              |              Dependencies
              |                    |
              |              Authentication
              |                    |
              |              Authorization
              |                    |
              |              Service layer
              |                    |
              |                 SQLAlchemy
              |                    |
              |                    v
              |               POSTGRESQL
              |                    |
              |              Query results
              |                    |
              |                    v
              |              FASTAPI RESPONSE
              |                    |
              |                    v
              |                 UVICORN
              |                    |
              |                    v
              |                  NGINX
              |                    |
              +---------<----------+
                        |
                        v
                  BROWSER
                        |
                        v
                 React updates UI
                        |
                        v
                   CUSTOMER
```

---

# PART 14 — IMPORTANT CONCEPTS TO REMEMBER

## 32. Do not confuse these components

| Concept | What it actually does |
|---|---|
| DNS | Resolves a domain name to an IP address. |
| HTTP/HTTPS | Protocols used for communication between client and server. |
| Port | Identifies the destination application socket on a host. |
| Nginx | Web server and reverse proxy. |
| React | Builds and updates the frontend UI in the browser. |
| React Router | Handles frontend route navigation. |
| Axios | Sends HTTP requests and processes responses. |
| Uvicorn | ASGI server that runs the FastAPI application. |
| FastAPI | Handles API routes, dependencies, validation and application logic. |
| JWT | Carries signed authentication claims. |
| SQLAlchemy | Python database toolkit and ORM. |
| PostgreSQL | Relational database that stores application data. |

## 33. Five important distinctions

### 1. Nginx does not execute React

Nginx serves static files. The browser executes the React JavaScript.

### 2. Frontend navigation is not the same as an API request

React Router can switch pages without requesting a new HTML document. Axios makes separate HTTP requests when data is required.

### 3. Nginx does not know about button clicks

It receives HTTP requests. React and Axios handle the user's interactions and create requests.

### 4. Uvicorn and FastAPI are different

Uvicorn receives HTTP connections and communicates with FastAPI through ASGI. FastAPI handles application-level processing.

### 5. Authentication and authorization are different

Authentication identifies the user. Authorization checks whether that user has permission to perform the requested operation.

---

# 34. Final mental model

Whenever you see an EmployeeHub request, think in this order:

```text
CUSTOMER
   |
   v
BROWSER
   |
   | HTTP/HTTPS
   v
NGINX
   |
   | API request
   v
UVICORN
   |
   v
FASTAPI
   |
   +----> ROUTING
   |
   +----> VALIDATION
   |
   +----> AUTHENTICATION
   |
   +----> AUTHORIZATION
   |
   +----> BUSINESS LOGIC
   |
   v
SQLALCHEMY
   |
   v
POSTGRESQL
   |
   v
RESPONSE
   |
   v
BROWSER
   |
   v
REACT UPDATES THE UI
```

The most important thing is to understand that every component has a responsibility.

- A browser does not directly execute Python.
- Nginx does not execute React.
- FastAPI does not render the React interface.
- PostgreSQL does not know anything about browser buttons.

Each component communicates with the next through a defined interface.

**That is the complete HTTP request lifecycle of EmployeeHub.**