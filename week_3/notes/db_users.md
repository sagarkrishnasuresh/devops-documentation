# PostgreSQL User and Role Management – EmployeeHub

## 1. Objective

Understand and manage PostgreSQL database users (roles), inspect their permissions, and verify which databases and schemas they can access.

The work covered:
- Listing PostgreSQL users and roles.
- Listing available databases.
- Understanding role attributes.
- Granting database connection privileges.
- Managing schema-level permissions.
- Verifying permissions using PostgreSQL commands and SQL queries.

## 2. Connect to PostgreSQL

Connect to PostgreSQL using the default administrative account:

```bash
sudo -u postgres psql
```

PostgreSQL provides the `psql` command-line interface for database administration.

## 3. List Existing Users and Roles

Inside the PostgreSQL shell:

```sql
\du
```

This displays the available roles and their attributes.

The roles we inspected included:

| Role | Purpose |
|---|---|
| `postgres` | Default PostgreSQL superuser |
| `db_admin` | Database administration |
| `app_user` | Application access |
| `migration_user` | Database schema migrations |
| `backup_user` | Backup-related access |

### Inspect Roles Using SQL

```sql
SELECT
    rolname,
    rolsuper,
    rolcreatedb,
    rolcreaterole,
    rolcanlogin
FROM pg_roles;
```

This displays:
- `rolsuper`: Whether the role is a superuser.
- `rolcreatedb`: Whether it can create databases.
- `rolcreaterole`: Whether it can create other roles.
- `rolcanlogin`: Whether it can log in.

**Important:** PostgreSQL uses the term *role* for both users and groups. A role with the `LOGIN` attribute can authenticate as a database user.

## 4. List Available Databases

Inside `psql`:

```sql
\l
```

This lists the databases available in the PostgreSQL server.

The databases we inspected included:

- `employee_db`
- `company_policy`
- `postgres`
- PostgreSQL template databases

To inspect databases using SQL:

```sql
SELECT datname
FROM pg_database
WHERE datistemplate = false;
```

## 5. Database-Level Permissions

A PostgreSQL role needs the appropriate database privileges to connect to a database.

We granted connection access to the EmployeeHub database:

```sql
GRANT CONNECT ON DATABASE employee_db TO app_user;
GRANT CONNECT ON DATABASE employee_db TO db_admin;
GRANT CONNECT ON DATABASE employee_db TO migration_user;
GRANT CONNECT ON DATABASE employee_db TO backup_user;
```

### Verify Database Connection Privileges

```sql
SELECT
    datname,
    has_database_privilege('app_user', datname, 'CONNECT') AS can_connect
FROM pg_database
WHERE datistemplate = false;
```

This checks whether `app_user` has the `CONNECT` privilege on each database.

The same check can be performed for other roles by replacing `app_user` with the relevant role name.

### Important Observation

During testing, `app_user` had connection privileges on `postgres`, `company_policy` and `employee_db`.

We also attempted to connect using `db_admin`:

```bash
psql -U db_admin -h localhost -d postgres -W
```

The connection failed because `db_admin` did not have the `CONNECT` privilege on the `postgres` database.

This demonstrated that having administrative role attributes does not automatically grant every database-level permission.

## 6. Schema-Level Permissions

A database contains schemas, and schemas contain objects such as tables, views and functions.

We inspected permissions on the `public` schema of `employee_db`.

First, connect to the database:

```sql
\c employee_db
```

### Grant Schema Permissions

The permissions we configured were:

```sql
GRANT USAGE ON SCHEMA public TO db_admin;
GRANT CREATE ON SCHEMA public TO db_admin;

GRANT USAGE ON SCHEMA public TO app_user;

GRANT USAGE ON SCHEMA public TO migration_user;
GRANT CREATE ON SCHEMA public TO migration_user;

GRANT USAGE ON SCHEMA public TO backup_user;
```

### Understanding the Permissions

| Permission | Meaning |
|---|---|
| `USAGE` | Allows the role to access objects in the schema, subject to object-level privileges. |
| `CREATE` | Allows the role to create objects inside the schema. |

The permissions were assigned according to the intended responsibilities of each role.

## 7. Verify Schema Permissions

We used PostgreSQL's built-in privilege-checking functions:

```sql
SELECT
    r.rolname,
    has_schema_privilege(r.rolname, 'public', 'USAGE') AS can_use,
    has_schema_privilege(r.rolname, 'public', 'CREATE') AS can_create
FROM pg_roles r
WHERE r.rolname IN (
    'db_admin',
    'app_user',
    'migration_user',
    'backup_user'
);
```

The verified results were:

| Role | USAGE | CREATE |
|---|---|---|
| `db_admin` | TRUE | TRUE |
| `app_user` | TRUE | FALSE |
| `migration_user` | TRUE | TRUE |
| `backup_user` | TRUE | FALSE |

This confirmed that application and backup roles did not have schema creation privileges, while the administrator and migration roles did.

## 8. Useful PostgreSQL Inspection Commands

| Command | Purpose |
|---|---|
| `\du` | List roles and role attributes |
| `\du+` | List roles with additional information |
| `\l` | List databases |
| `\c employee_db` | Connect to a database |
| `\dn+` | List schemas and their privileges |
| `\dp` | Inspect table, view and sequence privileges |
| `\conninfo` | Display current connection information |
| `\q` | Exit PostgreSQL |

### Inspect Current User

```sql
SELECT current_user;
```

### Inspect Current Database

```sql
SELECT current_database();
```

### Inspect Schema Privileges

```sql
\dn+
```

### Inspect Table Privileges

```sql
\dp
```

## 9. Create and Manage Roles – Reference Commands

These are useful PostgreSQL administration commands for future use.

### Create a Login Role

```sql
CREATE ROLE example_user WITH LOGIN PASSWORD 'change_this_password';
```

### Change a Role Password

```sql
\password example_user
```

This interactively changes the password without putting it directly into the SQL command.

### Remove a Database Privilege

```sql
REVOKE CONNECT ON DATABASE employee_db FROM example_user;
```

### Remove a Role

```sql
DROP ROLE example_user;
```

A role cannot be dropped while it still owns objects or has dependent privileges. Those dependencies must be handled first.

## 10. Important Distinction: Linux Users vs PostgreSQL Users

Linux users and PostgreSQL roles are separate account systems.

| Linux User | PostgreSQL Role |
|---|---|
| Controls access to the operating system. | Controls access to PostgreSQL resources. |
| Managed using `useradd`, `usermod`, etc. | Managed using `CREATE ROLE`, `ALTER ROLE`, etc. |
| Inspected using `id` and `/etc/passwd`. | Inspected using `\du` and `pg_roles`. |
| Controls filesystem permissions and process ownership. | Controls database and schema permissions. |

A Linux user does not automatically become a PostgreSQL user.

## 11. Result

- Inspected PostgreSQL roles and databases.
- Identified separate roles for administration, application access, migrations and backups.
- Configured database connection privileges.
- Applied schema-level `USAGE` and `CREATE` permissions.
- Verified role permissions using PostgreSQL privilege-checking functions.
- Tested database access and identified a connection-permission failure.
- Practised PostgreSQL user and permission inspection.