# Shell Scripting Learning

# Module 1: Shell and Bash Fundamentals

## Lesson 01: Understanding Shell and Bash

### 1. What is a Terminal?

A terminal is an application that provides a text-based interface
through which users interact with the operating system.

Example:
- GNOME Terminal
- Konsole
- XTerm

The terminal itself does not interpret shell commands.

### 2. What is a Shell?

A shell is a command interpreter that accepts commands from users
and executes them.

Common shells:
- Bash (Bourne Again Shell)
- Zsh
- Fish
- Dash
- Ksh

A user can run different shells inside the same terminal application.

### 3. What is Bash?

Bash stands for Bourne Again Shell.

It is:
1. An interactive command interpreter.
2. A scripting language used to automate system operations.

Example:

    echo "Hello World"

Bash interprets this command and executes it.

### 4. Terminal vs Shell vs Kernel

| Component | Responsibility |
|-----------|----------------|
| Terminal | Provides the text-based interface |
| Shell | Interprets and executes commands |
| Kernel | Manages system resources and provides system services |

Basic execution flow:

User → Terminal → Shell → Kernel (when kernel services are needed)

### 5. What is a Shell Script?

A shell script is a file containing a sequence of shell commands
that can be executed together.

Example:

    #!/bin/bash

    echo "Starting system check"
    uptime
    free -h
    df -h
    echo "System check completed"

Instead of executing commands manually, we can automate them
using a shell script.

### 6. What is a Shebang?

A shebang is the first line of a script that specifies the
interpreter to be used when the script is executed directly.

Example:

    #!/bin/bash

The operating system uses this information to invoke Bash
when the script is executed directly.

Example:

    chmod +x monitor.sh
    ./monitor.sh

Alternatively:

    bash monitor.sh

In the second case, Bash is explicitly invoked by the user,
so the shebang is not required to select the interpreter.

### 7. How Does a Shell Script Execute?

Consider:

    #!/bin/bash

    echo "Step 1"
    mkdir -p ~/test_directory
    echo "Step 2"
    date
    echo "Completed"

Execution flow:

1. Bash reads the script.
2. It interprets the first command.
3. The command is executed.
4. Bash proceeds to the next command.
5. This continues until the script finishes or execution stops.

### Knowledge Check

Question:
When executing:

    bash script.sh

Which component interprets the commands inside script.sh?

Answer: Bash interpreter.

### Key Takeaways

- Terminal and shell are different components.
- Bash is both a command interpreter and a scripting language.
- Shell scripts automate sequences of commands.
- A shebang specifies the interpreter for direct script execution.
- Bash normally executes script commands sequentially.
## Lesson 02: Variables and Variable Expansion

### 1. What is a Variable?

A variable is a named reference used to store a value that can
be accessed and reused throughout a script.

Example:

    name="Fayiz"
    echo "$name"

### 2. Variable Assignment

Syntax:

    variable_name=value

Examples:

    username="fayiz"
    age=25
    directory="/home/fayiz"

Important:
- No spaces around the assignment operator (=).
- Variable names are case-sensitive.
- Variable names should follow valid Bash naming conventions.

Correct:

    name="Fayiz"

Incorrect:

    name = "Fayiz"

### 3. Variable Expansion

Variable expansion replaces a variable reference with its value.

Example:

    name="Fayiz"
    echo "$name"

Both of these access the variable:

    $name
    ${name}

Curly braces help separate a variable name from surrounding text.

Example:

    echo "${name}_dev"

Output:

    Fayiz_dev

### 4. Single Quotes vs Double Quotes

Single quotes prevent variable expansion.

Double quotes allow variable expansion.

Example:

    name="Fayiz"

    echo "$name"
    echo '$name'

Output:

    Fayiz
    $name

Double quotes also prevent normal word splitting and pathname
expansion of the expanded value.

Professional practice:
Use double quotes around variable expansions unless
word splitting or pathname expansion is intentional.

### 5. Environment Variables

Environment variables are variables passed to child processes
when they are launched.

Common environment variables:

| Variable | Purpose |
|----------|---------|
| HOME | User's home directory |
| USER | Current username (commonly set) |
| PATH | Command search directories |
| SHELL | Configured login shell |
| PWD | Current working directory |

Ordinary variable:

    name="Fayiz"

Exported environment variable:

    export name="Fayiz"

The export command makes the variable available to
subsequently launched child processes.

### 6. Command Substitution

Command substitution captures the standard output of a command
and stores it in a variable.

Syntax:

    variable=$(command)

Example:

    current_date=$(date +%F)
    current_user=$(whoami)

### 7. Reading User Input

The read command accepts input from the user.

Example:

    read -r -p "Enter your name: " name

    echo "Welcome, $name"

Options:
- -r: Prevents backslash interpretation.
- -p: Displays a prompt.

### 8. Practical Examples

System information:

    #!/bin/bash

    username=$(whoami)
    hostname=$(hostname)
    current_date=$(date +%F)

    echo "User: $username"
    echo "Hostname: $hostname"
    echo "Date: $current_date"

User-defined directory:

    #!/bin/bash

    read -r -p "Enter directory name: " directory_name

    if [[ -z "$directory_name" ]]; then
        echo "Directory name cannot be empty"
        exit 1
    fi

    mkdir -p "$HOME/$directory_name"

    echo "Directory created successfully"

### Key Takeaways

- Variables store values for reuse.
- Bash assignment does not allow spaces around =.
- $variable and ${variable} perform variable expansion.
- Single quotes prevent expansion; double quotes allow it.
- export passes variables to child processes.
- Command substitution captures command output.
- read accepts interactive user input.

# Shell Scripting — Lesson 3: Input, Output, Redirection, Here-Documents, Exit Codes & Process Analysis

## 1. Understanding Standard Input, Output and Error

Every Linux process normally starts with three standard file descriptors:

| File descriptor | Name | Purpose |
|---|---|---|
| `0` | stdin | Standard input — receives data |
| `1` | stdout | Standard output — normal results |
| `2` | stderr | Standard error — error messages |

For example:

- `cat` normally reads from stdin and writes to stdout.
- `ls` writes directory listings to stdout.
- An error from `ls` is generally written to stderr.

### Output redirection

| Syntax | Meaning |
|---|---|
| `>` | Redirect stdout; overwrite destination |
| `>>` | Redirect stdout; append to destination |
| `2>` | Redirect stderr; overwrite destination |
| `2>>` | Redirect stderr; append to destination |
| `&>` | Redirect both stdout and stderr |
| `<` | Redirect a file into stdin |
| `2>&1` | Redirect stderr to the current destination of stdout |

Examples:

    ls > files.txt
    ls >> files.txt
    ls /invalid/path 2> errors.log
    ls /invalid/path >> output.log 2>> errors.log
    ls /invalid/path > combined.log 2>&1

### Overwrite versus append

    echo "First line" > output.txt
    echo "Second line" >> output.txt

`>` replaces the existing file contents.

`>>` adds content to the end of the existing file.

If the destination file does not exist, both operators create it.

### Understanding `2>&1`

Consider:

    command > output.log 2>&1

Execution:

1. `> output.log` redirects stdout (FD 1) to `output.log`.
2. `2>&1` redirects stderr (FD 2) to wherever stdout currently points.
3. Both stdout and stderr therefore go into `output.log`.

Redirections are processed from left to right.

Compare:

    command > output.log 2>&1
    command 2>&1 > output.log

The first sends both streams to the file.

The second sends stderr to the original stdout destination, then redirects stdout to the file. The two commands are not equivalent.

### `/dev/null`

`/dev/null` is a special device that discards anything written to it.

    command > /dev/null
    command 2> /dev/null
    command > /dev/null 2>&1

Useful when output is unnecessary.

For example:

    ping -c 1 google.com > /dev/null 2>&1

This suppresses both normal output and errors.

---

## 2. Pipes (`|`)

A pipe connects the stdout of one process to the stdin of another process.

    ps aux | grep nginx

Execution:

1. `ps aux` produces a process listing.
2. Its stdout is connected to a pipe.
3. `grep nginx` receives that data through stdin.
4. `grep` filters lines containing `nginx`.
5. Matching lines are written to stdout.

A pipe does not create a temporary text file. It connects processes using a kernel-managed communication channel.

### Multiple commands in a pipeline

    ps aux | grep nginx | wc -l

- `ps aux`: Lists processes.
- `grep nginx`: Filters matching lines.
- `wc -l`: Counts the resulting lines.

### Important: Pipeline exit status

By default, Bash uses the exit status of the last command in a pipeline.

    false | echo "Success"

Even though `false` fails, `echo` succeeds. Therefore, the pipeline normally returns status `0`.

To make Bash consider failures from all commands in the pipeline:

    set -o pipefail

With `pipefail`, the pipeline returns the exit status of the rightmost command that failed, or zero if all commands succeeded.

This is important when building reliable automation.

---

## 3. Here-Documents (`<<EOF`)

A here-document supplies multiple lines of text to a command through its standard input.

Example:

    cat <<EOF
    Hello
    This is a multiline message.
    EOF

Here:

- `cat` is the command being executed.
- `<<EOF` tells Bash to supply the following lines as stdin.
- The second `EOF` marks the end of the input.
- `cat` reads that input and writes it to stdout.

### Why use a here-document in a shell script?

A shell script normally interprets lines as commands.

If we want to generate a configuration file containing multiple lines, we need a way to provide those lines as data rather than asking Bash to execute each line as a command.

A here-document provides that mechanism.

### Writing a generated configuration file

    cat <<EOF > nginx.conf
    server {
        listen 80;
        server_name example.com;
    }
    EOF

Two separate operations happen:

1. `<<EOF` supplies the multiline content to `cat` through stdin.
2. `> nginx.conf` redirects `cat`'s stdout into the file.

The file does not receive stdin directly. `cat` receives stdin and writes the content to the file through stdout.

The following ordering also works:

    cat > nginx.conf <<EOF
    server {
        listen 80;
    }
    EOF

### Variable expansion in here-documents

Unquoted delimiter:

    username="devops"

    cat <<EOF
    username=$username
    home=$HOME
    EOF

Bash expands variables inside the document.

Quoted delimiter:

    cat <<'EOF'
    username=$username
    home=$HOME
    EOF

Everything is treated literally. Variables are not expanded.

### Preserving one variable literally

    cat <<EOF
    username=$username
    home_dir=\$HOME
    EOF

Here:

- `$username` is expanded.
- `\$HOME` is preserved as literal `$HOME`.

### `<<-EOF`

This form removes leading TAB characters from lines in the here-document, including the closing delimiter.

It does not remove ordinary spaces.

This is useful when indenting multiline content inside scripts.

---

## 4. Here-Strings (`<<<`)

A here-string supplies a single string as stdin.

    grep "error" <<< "$log_content"

This is useful when a command needs input from a variable.

Difference:

- `<<EOF`: Multiline input.
- `<<<`: A single string supplied as input.

---

## 5. Exit Status and `$?`

Every command returns an exit status.

| Status | Meaning |
|---|---|
| `0` | Success |
| Non-zero | Failure or a condition that was not satisfied |

`$?` contains the exit status of the most recently executed command.

Example:

    mkdir test-folder
    echo $?

If directory creation succeeds, the result is `0`.

Important: `$?` is overwritten by the next command.

    mkdir test-folder
    echo "Folder created"
    echo $?

The final `echo $?` reports the status of the previous `echo`, not the `mkdir`.

If you need to preserve a command's status:

    mkdir test-folder
    status=$?
    echo "Exit status: $status"

A more reliable approach is often to check the command directly:

    if mkdir test-folder; then
        echo "Directory created"
    else
        echo "Directory creation failed"
    fi

This avoids accidentally overwriting `$?`.

---

## 6. Important Shell Syntax and Spacing

### Variable assignment

Correct:

    port=8080
    username="devops"

Incorrect:

    port = 8080

Bash interprets `port` as a command when spaces surround the assignment operator.

### Variable expansion

    echo "$username"
    echo "${username}"

Both expand the variable.

Braces make the variable boundary explicit:

    name="dev"
    echo "${name}ops"

Output:

    devops

Without braces, `$nameops` would refer to a different variable.

### Quoting variables

Prefer:

    cat "$file"

Instead of:

    cat $file

Double quotes prevent word splitting and pathname expansion.

This matters when filenames contain spaces or wildcard characters.

### Command substitution

    today=$(date)
    echo "$today"

`$(...)` executes a command and substitutes its stdout into the surrounding command.

There must not be a space between `$` and `(`.

### Bracket spacing

When using `[ ... ]` or `[[ ... ]]`, spaces around the test expression are required.

Example:

    [[ "$username" == "devops" ]]

`[` is itself a command (also known as `test`), so the spaces separate its arguments.

For arithmetic conditions, Bash also supports:

    if (( port > 1024 )); then
        echo "Unprivileged port"
    fi

`(( ))` evaluates an arithmetic expression.

---

## 7. Useful Parameter Expansion

Consider:

    username="${1:-mohammedfayizt}"

- `$1`: First command-line argument.
- `:-`: Use the fallback if the parameter is unset or empty.
- `mohammedfayizt`: Default value.

Example:

    ./script.sh devops

Here, `username` becomes `devops`.

If no argument is supplied, it becomes `mohammedfayizt`.

### `dirname` and `basename`

    dirname /home/user/app/app.conf

Output:

    /home/user/app

It extracts the parent directory.

    basename /home/user/app/app.conf

Output:

    app.conf

It extracts the final path component.

This is useful when scripts need to create the parent directory of an output file:

    mkdir -p "$(dirname "$config_file")"

`mkdir -p` creates missing parent directories and does not fail merely because the directory already exists.

---

## 8. Task 1 — System Report Generation

### Objective

Create a script that:

1. Collects system information.
2. Appends the report to a log file.
3. Separates errors into another log file.
4. Creates required directories automatically.

### Script: `system-report.sh`

    #!/usr/bin/env bash
    set -e
    set -o pipefail

    loc1="$HOME/shellscript/lesson3/reports/system-report.log"
    loc2="$HOME/shellscript/lesson3/logs/errors.log"

    mkdir -p "$HOME/shellscript/lesson3/reports"
    mkdir -p "$HOME/shellscript/lesson3/logs"

    {
        echo "=============================================="
        date
        hostname
        uptime
        df -h
    } >> "$loc1" 2>> "$loc2"

### Explanation

- `#!/usr/bin/env bash`: Finds Bash using the current environment's PATH.
- `set -e`: Requests that Bash exit when certain commands fail. It has exceptions, so it is not a complete error-handling strategy.
- `set -o pipefail`: Makes pipeline failures visible instead of checking only the last command.
- `$HOME`: The current user's home directory.
- `mkdir -p`: Creates directories, including missing parent directories.
- `{ ...; }`: Groups commands into one command block.
- `>> "$loc1"`: Appends the block's stdout to the report.
- `2>> "$loc2"`: Appends the block's stderr to the error log.

The redirections apply to the entire grouped block.

### Run and verify

    chmod +x system-report.sh
    ./system-report.sh

    cat ~/shellscript/lesson3/reports/system-report.log
    cat ~/shellscript/lesson3/logs/errors.log

The report is appended each time the script runs.

---

## 9. Task 2 — Configuration File Generation

### Objective

Create a script that:

1. Accepts a username and port through command-line arguments.
2. Uses default values when arguments are missing or empty.
3. Generates a configuration file using a here-document.
4. Preserves `$HOME` literally in the generated configuration.

### Script: `generate-config.sh`

    #!/usr/bin/env bash
    set -e
    set -o pipefail

    username="${1:-mohammedfayizt}"
    port="${2:-8080}"

    config_file="$HOME/shellscript/lesson3/app.conf"

    mkdir -p "$(dirname "$config_file")"

    cat <<EOF > "$config_file"
    # Application Configuration
    username=$username
    port=$port
    home_dir=\$HOME
    EOF

    echo "Configuration generated at: $config_file"

### Run and verify

    chmod +x generate-config.sh
    ./generate-config.sh devops 3000

    cat ~/shellscript/lesson3/app.conf

Expected output:

    # Application Configuration
    username=devops
    port=3000
    home_dir=$HOME

### Important observations

- The first argument supplies the username.
- The second argument supplies the port.
- `${1:-default}` provides a fallback.
- `dirname` extracts the parent directory.
- `mkdir -p` ensures the directory exists.
- The unquoted `EOF` allows variable expansion.
- `\$HOME` prevents expansion of that particular variable.

---

## 10. Task 3 — Process Analysis

### Objective

Create a script that:

1. Accepts a process name as an argument.
2. Collects running processes using `ps`.
3. Filters matching processes.
4. Counts the matches.
5. Saves the result to a report.
6. Handles the normal no-match situation.

### Script: `process-report.sh`

    #!/usr/bin/env bash
    set -o pipefail

    process_name="${1:-bash}"

    report_file="$HOME/shellscript/lesson3/reports/process-report.log"
    error_file="$HOME/shellscript/lesson3/logs/errors.log"

    mkdir -p "$(dirname "$report_file")" "$(dirname "$error_file")"

    if ! matches=$(ps -eo pid=,comm= 2>> "$error_file"); then
        echo "Unable to retrieve process information." >&2
        exit 1
    fi

    matches=$(printf '%s\n' "$matches" | grep -i -- "$process_name" || true)

    if [[ -z "$matches" ]]; then
        count=0
    else
        count=$(printf '%s\n' "$matches" | wc -l)
    fi

    {
        echo "=============================================="
        echo "Timestamp     : $(date)"
        echo "Search Term   : $process_name"
        echo "Process Count : $count"
        echo "----------------------------------------------"

        if (( count > 0 )); then
            printf '%s\n' "$matches"
        else
            echo "No matching processes found."
        fi

        echo ""
    } >> "$report_file" 2>> "$error_file"

    echo "Process report saved: $report_file"
    echo "Matches: $count"

### Explanation

#### `ps -eo pid=,comm=`

- `ps`: Displays process information.
- `-e`: Selects all processes.
- `-o`: Specifies the output columns.
- `pid=`: Displays the process ID without a column heading.
- `comm=`: Displays the process command name without a column heading.

This is more controlled than `ps aux` when we only need process names and PIDs.

#### `grep -i`

Searches without distinguishing uppercase and lowercase.

#### `grep --`

The `--` marks the end of command options. This prevents a search term beginning with `-` from being interpreted as an option.

#### `|| true`

`grep` returns:

- `0` when it finds matches.
- `1` when it finds no matches.
- A value greater than `1` for an actual error.

A no-match result is expected in this task, so `|| true` prevents that normal result from being treated as a fatal failure in the assignment.

However, this also masks genuine grep errors. A production script should distinguish no matches from actual grep failures when that distinction matters.

#### `[[ -z "$matches" ]]`

Checks whether the variable is empty.

#### `(( count > 0 ))`

Performs a numeric comparison.

#### `printf`

Prints formatted output. It is useful when working with variable contents because it avoids some of the ambiguities associated with `echo`.

### Run and verify

    chmod +x process-report.sh

    ./process-report.sh bash
    ./process-report.sh python
    ./process-report.sh nginx

    cat ~/shellscript/lesson3/reports/process-report.log

### Important process-search limitation

Searching process names is not the same as searching complete command lines.

The `comm` column contains the process command name, not every argument used to launch it.

If the requirement is to search full command lines, `ps -ef` or `ps aux` with appropriate filtering may be more suitable.

---

## 11. Understanding `set -x`

`set -x` enables execution tracing.

Example:

    set -x

    username="devops"
    echo "$username"

    set +x

Bash prints the commands as it executes them, usually with a `+` prefix.

Important:

- Trace output goes to stderr (FD 2).
- Normal command output goes to stdout (FD 1).
- If a command runs inside a group with `2>> errors.log`, its trace output can also be redirected into that file.

Example:

    {
        set -x
        echo "Testing"
        set +x
    } >> output.log 2>> errors.log

The normal output goes to `output.log`; trace output goes to `errors.log`.

Be careful when using tracing in production scripts because commands may contain sensitive information such as tokens or passwords.

---

## 12. Web Request Flow — Browser to FastAPI

A common deployment architecture:

    Browser
       |
       | HTTPS :443
       v
    Nginx
       |
       | Internal HTTP
       v
    Uvicorn
       |
       v
    FastAPI
       |
       v
    PostgreSQL

### 1. Browser / Client

The browser runs on the user's laptop.

It:

- Makes HTTP or HTTPS requests.
- Uses a temporary client-side source port.
- Connects to the server's public IP and destination port.
- Validates the server's TLS certificate for HTTPS.
- Renders HTML, CSS and JavaScript.

The browser does not run the server's Nginx or Uvicorn processes.

### 2. Nginx — Reverse Proxy

Nginx commonly listens on ports 80 and 443.

It can:

- Accept public HTTP/HTTPS traffic.
- Handle TLS termination.
- Serve static frontend files.
- Forward API requests to an application server.
- Apply request limits and other proxy rules.

Example:

    Browser -> Nginx :443
    Nginx -> Uvicorn 127.0.0.1:8000

The internal port is an example; actual deployment configurations can differ.

### 3. Uvicorn — ASGI Server

Uvicorn is an ASGI server.

It:

- Listens for incoming HTTP requests.
- Communicates with the FastAPI application.
- Handles the ASGI interface.
- Sends application responses back through the HTTP connection.

### 4. FastAPI — Application Framework

FastAPI contains application logic.

It:

- Defines API endpoints.
- Validates incoming request data.
- Executes business logic.
- Calls database operations.
- Returns responses.

### 5. PostgreSQL — Database

PostgreSQL stores application data.

The application communicates with the database using a database driver or ORM.

Port 5432 is PostgreSQL's default port, but deployments can configure a different port.

### Important distinction

Nginx, Uvicorn, FastAPI and PostgreSQL do not have to run on the same machine.

They may run on separate servers or inside containers, depending on the architecture.

### Understanding `127.0.0.1`

`127.0.0.1` is the IPv4 loopback address.

It refers to the local machine from the perspective of the process using it.

If Nginx and Uvicorn run on the same host, Nginx can forward requests to Uvicorn at `127.0.0.1:8000`.

If they run in separate containers, `127.0.0.1` inside one container refers to that container itself, not the other container.

---

## 13. Practical Troubleshooting — `ps aux | grep nginx`

Command:

    ps aux | grep nginx

This may show a line containing:

    grep --color=auto nginx

Why?

Because `grep nginx` is itself a running process, and its command line contains the word `nginx`.

Therefore, a match does not necessarily prove that Nginx is running.

Better options:

    pgrep -a nginx

    pgrep -x nginx

    systemctl status nginx

- `pgrep -a nginx`: Finds processes matching the pattern and displays their command lines.
- `pgrep -x nginx`: Matches the process name exactly.
- `systemctl status nginx`: Checks the systemd service state.

A process check and a service check answer different questions. A process can exist without being managed by the expected systemd service.

---

## 14. Key Takeaways

1. Linux processes use stdin, stdout and stderr for standard input, output and errors.
2. Redirection controls where these streams go.
3. Pipes connect the output of one process to the input of another.
4. By default, a pipeline's exit status comes from its last command.
5. `set -o pipefail` makes failures earlier in a pipeline visible.
6. Here-documents provide multiline input to commands.
7. Quoting a here-document delimiter prevents variable expansion.
8. `$?` contains the most recent command's exit status.
9. `set -x` prints execution traces to stderr.
10. `ps`, `grep`, `wc`, `dirname` and `basename` are useful Linux scripting tools.
11. Process existence and service health are different checks.
12. A reliable script must handle expected conditions, not just unexpected errors.

## 15. Mentor-Level Questions

1. Why does `false | echo "Success"` return success by default?
2. What does `set -o pipefail` change?
3. Why is `2>&1` order-dependent?
4. What is the difference between `>` and `>>`?
5. What is the difference between `<<EOF` and `<<'EOF'`?
6. Why does `grep` return exit status 1 when there are no matches?
7. Why is `set -e` not a complete error-handling solution?
8. What is the difference between a process and a systemd service?
9. Why can `127.0.0.1` inside a container fail to reach another container?
10. Why might `ps aux | grep nginx` show a result even when Nginx is not running?

