# Linux Shell Scripting & Automation

## 1. Introduction

Shell scripting is the process of writing commands in a file so that the shell can execute them sequentially or conditionally.

In Linux, Bash (Bourne Again Shell) is one of the most commonly used shells.

Shell scripts help automate repetitive tasks such as:

- Launching applications.
- Managing files and directories.
- Monitoring system resources.
- Processing command output.
- Scheduling tasks.
- Managing users and permissions.
- Performing routine administrative operations.

### Shell vs Shell Script

**Shell:** A command-line interpreter that accepts and executes commands.

**Shell script:** A file containing a sequence of shell commands and programming constructs.

Example:

```bash
#!/bin/bash

echo "Hello Linux"
date
pwd
```

---

## 2. Creating a Shell Script

Create a file:

```bash
nano example.sh
```

Add:

```bash
#!/bin/bash

echo "Hello from Bash"
```

### Understanding the Shebang

```bash
#!/bin/bash
```

- `#!` is called the shebang.
- `/bin/bash` specifies the interpreter.
- It tells the operating system which interpreter should execute the script when it is invoked as an executable file.

### Making a Script Executable

```bash
chmod +x example.sh
```

Execute it:

```bash
./example.sh
```

Alternatively:

```bash
bash example.sh
```

The difference:

- `./example.sh` executes the file directly and requires executable permission.
- `bash example.sh` explicitly starts Bash and asks it to interpret the file. Executable permission is not required.

---

## 3. Variables

Variables store values that can be reused throughout a script.

Example:

```bash
#!/bin/bash

name="Fayiz"
age=25

echo "$name"
echo "$age"
```

### Important Rules

Correct:

```bash
name="Fayiz"
```

Incorrect:

```bash
name = "Fayiz"
```

There must not be spaces around `=` when assigning a variable.

### Accessing Variables

Use `$` to access a variable:

```bash
echo "$name"
```

### Environment Variables

Environment variables provide information to processes.

Examples:

```bash
echo "$HOME"
echo "$USER"
echo "$PATH"
echo "$DISPLAY"
echo "$WAYLAND_DISPLAY"
```

To view all environment variables:

```bash
printenv
```

To create an environment variable for child processes:

```bash
export APP_NAME="Automation"
```

---

## 4. Command Substitution

Command substitution captures the output of a command and stores it in a variable.

Example:

```bash
current_date=$(date +%F)

echo "$current_date"
```

Another example:

```bash
username=$(whoami)

echo "Current user: $username"
```

The command executes first, and its output is assigned to the variable.

---

## 5. Reading User Input

Use `read` to accept input from the terminal.

Example:

```bash
#!/bin/bash

echo "Enter your name:"
read name

echo "Hello $name"
```

A shorter version:

```bash
read -p "Enter your name: " name
echo "Hello $name"
```

---

## 6. Conditional Statements

Conditional statements allow scripts to make decisions.

### if Statement

```bash
#!/bin/bash

number=10

if [ "$number" -gt 5 ]; then
    echo "Number is greater than 5"
fi
```

### if-else

```bash
if [ "$number" -gt 5 ]; then
    echo "Greater than 5"
else
    echo "Less than or equal to 5"
fi
```

### if-elif-else

```bash
if [ "$number" -gt 10 ]; then
    echo "Greater than 10"
elif [ "$number" -eq 10 ]; then
    echo "Equal to 10"
else
    echo "Less than 10"
fi
```

### Common Numeric Operators

| Operator | Meaning |
|---|---|
| `-eq` | Equal |
| `-ne` | Not equal |
| `-gt` | Greater than |
| `-lt` | Less than |
| `-ge` | Greater than or equal |
| `-le` | Less than or equal |

### String Comparisons

```bash
if [ "$name" = "Fayiz" ]; then
    echo "Name matched"
fi
```

### File Conditions

```bash
if [ -f "/etc/passwd" ]; then
    echo "File exists"
fi
```

Common file tests:

| Test | Meaning |
|---|---|
| `-f` | Regular file exists |
| `-d` | Directory exists |
| `-e` | File or directory exists |
| `-r` | Read permission exists |
| `-w` | Write permission exists |
| `-x` | Execute permission exists |

---

## 7. Arithmetic Operations

Bash supports arithmetic expressions.

Example:

```bash
a=10
b=5

sum=$((a + b))
difference=$((a - b))
product=$((a * b))
division=$((a / b))

echo "$sum"
echo "$difference"
echo "$product"
echo "$division"
```

### Arithmetic Evaluation Using (( ))

Example:

```bash
number=10

if (( number > 5 )); then
    echo "Number is greater than 5"
fi
```

Inside `(( ))`, Bash supports arithmetic operators directly.

### Modulo Operator

The `%` operator returns the remainder.

```bash
echo $((10 % 3))
```

Output:

```text
1
```

Example:

```bash
for ((i=1; i<=20; i++))
do
    if (( i % 2 == 0 )); then
        echo "$i is even"
    fi
done
```

### Logical Operators

Inside `(( ))`:

- `&&` means logical AND.
- `||` means logical OR.
- `!` means logical NOT.

Example:

```bash
if (( number > 5 && number < 20 )); then
    echo "Number is between 5 and 20"
fi
```

Operator precedence matters. Use parentheses to make complex conditions clear.

---

## 8. Loops

Loops execute a block of commands repeatedly.

### for Loop

```bash
for i in 1 2 3 4 5
do
    echo "$i"
done
```

### C-style for Loop

```bash
for ((i=1; i<=5; i++))
do
    echo "$i"
done
```

### while Loop

```bash
i=1

while (( i <= 5 ))
do
    echo "$i"
    ((i++))
done
```

### break

Terminates the loop immediately.

```bash
for ((i=1; i<=10; i++))
do
    if (( i == 5 )); then
        break
    fi

    echo "$i"
done
```

### continue

Skips the current iteration and moves to the next one.

```bash
for ((i=1; i<=5; i++))
do
    if (( i == 3 )); then
        continue
    fi

    echo "$i"
done
```

---

## 9. Functions

Functions allow reusable blocks of code.

Example:

```bash
#!/bin/bash

greet() {
    echo "Hello from function"
}

greet
```

### Function With Arguments

```bash
greet() {
    echo "Hello $1"
}

greet "Fayiz"
```

Here:

- `$1` represents the first argument.
- `$2` represents the second argument.
- `$@` represents all positional arguments.
- `$#` represents the number of positional arguments.

Example:

```bash
show_details() {
    echo "Name: $1"
    echo "Age: $2"
}

show_details "Fayiz" 25
```

### Return Status

A function can return an exit status:

```bash
check_file() {
    if [ -f "$1" ]; then
        return 0
    else
        return 1
    fi
}

if check_file "/etc/passwd"; then
    echo "File exists"
else
    echo "File does not exist"
fi
```

---

## 10. Exit Status

Every Linux command returns an exit status.

- `0` generally means success.
- A non-zero status generally indicates failure or another condition.

Check the previous command's exit status:

```bash
echo $?
```

Example:

```bash
mkdir test_directory

echo $?
```

### exit

The `exit` command terminates the current script.

```bash
if [ ! -f "/tmp/example.txt" ]; then
    echo "File not found"
    exit 1
fi
```

---

## 11. Command Chaining and Background Execution

### Sequential Execution

```bash
command1
command2
command3
```

Commands execute one after another.

### AND Operator

```bash
command1 && command2
```

The second command executes only if the first succeeds.

### OR Operator

```bash
command1 || command2
```

The second command executes only if the first fails.

### Background Execution

```bash
sleep 10 &
```

The `&` operator starts the command in the background, allowing the shell to continue.

Example:

```bash
google-chrome &
```

The shell does not wait for Chrome to close before continuing.

---

## 12. Redirection and Logging

Linux supports redirecting command output.

### Standard Output

```bash
echo "Hello" > output.txt
```

`>` creates or overwrites the file.

### Append Output

```bash
echo "Another line" >> output.txt
```

`>>` appends to the file without overwriting existing content.

### Standard Error

```bash
command 2> error.log
```

### Redirect Both Standard Output and Error

```bash
command > output.log 2>&1
```

### Discard Output

```bash
command >/dev/null 2>&1
```

`/dev/null` discards the redirected output.

### Logging Example

```bash
echo "[$(date '+%F %T')] Script executed" >> script.log
```

This records the date and time along with a message.

---

# 13. Practical Project: Daily Automation

## Project Objective

Create a small Linux automation project to manage recurring desktop tasks.

Project location:

```text
~/daily_automation/
├── bin/
│   ├── time-reporting.sh
│   └── startup.sh
└── logs/
```

Create the directories:

```bash
mkdir -p ~/daily_automation/bin
mkdir -p ~/daily_automation/logs
```

The project contains two automations:

1. Launch the Styria time-reporting website on weekdays at 5:50 PM.
2. Launch Terminal and Chrome automatically after desktop login.

---

# 14. Styria Website Automation

## Objective

Automatically open:

```text
https://styria.tarento.in/
```

Monday to Friday at 5:50 PM.

The script also records execution details in a daily log file.

## Script Location

```text
~/daily_automation/bin/time-reporting.sh
```

## Complete Script

```bash
#!/bin/bash

PROJECT_DIR="$HOME/daily_automation"
LOG_DIR="$PROJECT_DIR/logs"
LOG_FILE="$LOG_DIR/time-reporting-$(date +%F).log"

REPORT_URL="https://styria.tarento.in/"

mkdir -p "$LOG_DIR"

log() {
    echo "[$(date '+%F %T')] $1" >> "$LOG_FILE"
}

DAY=$(date +%u)

if (( DAY >= 6 )); then
    log "Weekend detected. Skipping website launch."
    exit 0
fi

if xdg-open "$REPORT_URL" >/dev/null 2>&1; then
    log "Requested opening Styria."
else
    log "ERROR: Could not open Styria."
    exit 1
fi
```

## Script Explanation

### 1. Shebang

```bash
#!/bin/bash
```

Specifies Bash as the script interpreter.

### 2. Project Directory

```bash
PROJECT_DIR="$HOME/daily_automation"
```

Stores the project's absolute location using the user's home directory.

### 3. Log Directory

```bash
LOG_DIR="$PROJECT_DIR/logs"
```

Stores the location of the log directory.

### 4. Dynamic Log Filename

```bash
LOG_FILE="$LOG_DIR/time-reporting-$(date +%F).log"
```

`date +%F` produces a date in the format:

```text
YYYY-MM-DD
```

For example:

```text
time-reporting-2026-12-11.log
```

A new log file is used for each date.

### 5. Website URL

```bash
REPORT_URL="https://styria.tarento.in/"
```

Stores the website address in a variable.

### 6. Create the Log Directory

```bash
mkdir -p "$LOG_DIR"
```

Creates the directory if it does not exist.

`-p` prevents an error if the directory already exists.

### 7. Logging Function

```bash
log() {
    echo "[$(date '+%F %T')] $1" >> "$LOG_FILE"
}
```

This function:

- Gets the current date and time.
- Accepts a message through `$1`.
- Appends the timestamp and message to the log file.

Example output:

```text
[2026-12-11 10:46:43] Requested opening Styria.
```

### 8. Determine the Day of the Week

```bash
DAY=$(date +%u)
```

`date +%u` returns:

| Day | Number |
|---|---:|
| Monday | 1 |
| Tuesday | 2 |
| Wednesday | 3 |
| Thursday | 4 |
| Friday | 5 |
| Saturday | 6 |
| Sunday | 7 |

### 9. Skip Weekends

```bash
if (( DAY >= 6 )); then
    log "Weekend detected. Skipping website launch."
    exit 0
fi
```

If the day is Saturday or Sunday:

- Record a message.
- Terminate the script.
- Return exit status 0.

### 10. Open the Website

```bash
if xdg-open "$REPORT_URL" >/dev/null 2>&1; then
    log "Requested opening Styria."
else
    log "ERROR: Could not open Styria."
    exit 1
fi
```

`xdg-open` requests the desktop environment to open the URL using its default application.

The redirection:

```bash
>/dev/null 2>&1
```

discards standard output and standard error.

Important: A successful `xdg-open` exit status means the open request succeeded. It does not independently prove that the browser visibly displayed the website.

## Make the Script Executable

```bash
chmod +x ~/daily_automation/bin/time-reporting.sh
```

## Run Manually

```bash
~/daily_automation/bin/time-reporting.sh
```

## View Logs

```bash
ls -l ~/daily_automation/logs/
```

View today's log:

```bash
cat ~/daily_automation/logs/time-reporting-$(date +%F).log
```

Follow new log entries:

```bash
tail -f ~/daily_automation/logs/time-reporting-$(date +%F).log
```

Press `Ctrl+C` to stop following the log.

---

# 15. Scheduling the Script Using Cron

## What Is Cron?

Cron is a time-based job scheduler in Linux.

It allows commands and scripts to execute automatically at specified times.

Cron works in the background and checks scheduled jobs.

## Open the User Crontab

```bash
crontab -e
```

List scheduled jobs:

```bash
crontab -l
```

## Cron Expression

Example:

```cron
50 17 * * 1-5
```

Cron fields:

```text
┌──────── minute (0-59)
│ ┌────── hour (0-23)
│ │ ┌──── day of month (1-31)
│ │ │ ┌── month (1-12)
│ │ │ │ ┌ day of week (0-7)
│ │ │ │ │
50 17 * * 1-5
```

Meaning:

- Minute: 50
- Hour: 17 (5 PM)
- Day of month: Every day
- Month: Every month
- Day of week: Monday through Friday

Therefore, the job runs at 5:50 PM on weekdays.

## Actual Cron Entry

```cron
50 17 * * 1-5 DISPLAY=:0 WAYLAND_DISPLAY=wayland-0 XDG_RUNTIME_DIR=/run/user/1001 DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1001/bus /bin/bash /home/mohammedfayizt/daily_automation/bin/time-reporting.sh
```

### Why Are Environment Variables Included?

Cron runs jobs with a limited environment.

GUI applications need access to the active desktop session.

The variables used here include:

| Variable | Purpose |
|---|---|
| `DISPLAY` | X display server connection |
| `WAYLAND_DISPLAY` | Wayland display connection |
| `XDG_RUNTIME_DIR` | Runtime directory for the user session |
| `DBUS_SESSION_BUS_ADDRESS` | D-Bus session communication address |

These values were taken from the active Ubuntu desktop session.

The paths and session values may differ on another machine.

## Important Cron Behaviour

- Cron requires the machine to be powered on and the scheduler running.
- Normal cron does not automatically catch up on jobs missed while the machine is powered off.
- GUI applications require an active graphical session.
- Cron's environment is different from the interactive terminal environment.

---

# 16. Startup Automation Using Bash

## Objective

Automatically launch Terminal and Google Chrome after logging into Ubuntu.

This is different from the Styria automation.

The Styria task runs at a scheduled time. Startup automation runs when the graphical desktop session starts.

## Script Location

```text
~/daily_automation/bin/startup.sh
```

## Complete Script

```bash
#!/bin/bash

# Wait for the desktop session to become ready
sleep 5

# Launch Terminal
x-terminal-emulator &

# Give Terminal a moment to launch
sleep 3

# Launch Google Chrome
google-chrome &
```

## Script Explanation

### 1. Wait for Desktop Initialization

```bash
sleep 5
```

Pauses the script for five seconds.

This gives the graphical desktop session some time to initialize.

### 2. Launch Terminal

```bash
x-terminal-emulator &
```

Launches the system's default terminal emulator.

The `&` runs it in the background.

### 3. Wait Before Chrome

```bash
sleep 3
```

Adds a three-second delay before starting Chrome.

### 4. Launch Google Chrome

```bash
google-chrome &
```

Launches Chrome in the background.

## Make It Executable

```bash
chmod +x ~/daily_automation/bin/startup.sh
```

## Test Manually

```bash
~/daily_automation/bin/startup.sh
```

## Desktop Autostart Configuration

Linux desktop environments support application startup entries through the XDG Autostart mechanism.

GNOME reads the user's autostart entries after login.

Create the directory:

```bash
mkdir -p ~/.config/autostart
```

Create the desktop entry:

```bash
nano ~/.config/autostart/startup.desktop
```

Configuration:

```ini
[Desktop Entry]
Type=Application
Name=My Startup Automation
Exec=/home/mohammedfayizt/daily_automation/bin/startup.sh
Terminal=false
X-GNOME-Autostart-enabled=true
```

### Configuration Explanation

| Entry | Purpose |
|---|---|
| `Type=Application` | Defines an application launcher |
| `Name` | Human-readable name |
| `Exec` | Command to execute |
| `Terminal=false` | Does not open a separate terminal to run the script |
| `X-GNOME-Autostart-enabled=true` | Enables the GNOME autostart entry |

## How the Startup Automation Works

```text
Laptop powers on
       |
       v
Ubuntu boots
       |
       v
User logs into desktop
       |
       v
GNOME reads autostart entries
       |
       v
startup.desktop is executed
       |
       v
startup.sh runs
       |
       v
Wait 5 seconds
       |
       v
Launch Terminal
       |
       v
Wait 3 seconds
       |
       v
Launch Chrome
```

## Chrome Pinned Tab Restoration

Chrome provides a setting called:

**Settings → On startup → Continue where you left off**

This allows Chrome to restore its previous browsing session, including pinned tabs when the session is restored.

The Bash script launches Chrome. Chrome itself manages session restoration.

The script does not guarantee that an existing pinned ChatGPT tab will become the selected active tab.

## Important Notes

- The script runs after desktop login, not immediately when the laptop powers on.
- GUI applications need an active graphical session.
- The autostart `.desktop` file contains a machine-specific absolute path.
- The delays are used to give the desktop session time to initialize.
- The script uses the default terminal emulator and the Google Chrome executable; these must be available on the machine.

---

# 17. Useful Commands Reference

| Command | Purpose |
|---|---|
| `pwd` | Print current directory |
| `ls -l` | List files with details |
| `mkdir -p` | Create directories |
| `touch` | Create an empty file |
| `nano` | Edit a file |
| `cat` | Display file contents |
| `less` | Read file contents page by page |
| `chmod +x` | Add executable permission |
| `date` | Display date and time |
| `whoami` | Display current username |
| `printenv` | Display environment variables |
| `echo` | Print text |
| `sleep` | Pause execution |
| `tail -f` | Follow file changes |
| `crontab -e` | Edit user cron jobs |
| `crontab -l` | List user cron jobs |
| `xdg-open` | Open a URL or file using the desktop default application |
| `systemctl --user` | Manage user-level systemd units |
| `journalctl --user` | Read user-level systemd journal logs |

---

# 18. Important Concepts Learned

## 1. Script Execution

A shell script is interpreted by its configured shell.

## 2. Permissions

Linux uses file permissions to control access.

`chmod +x` makes a script executable.

## 3. Variables

Variables store values that can be reused throughout a script.

## 4. Conditions

Conditions allow scripts to make decisions based on values and command results.

## 5. Loops

Loops automate repetitive operations.

## 6. Functions

Functions organize reusable logic.

## 7. Exit Status

Commands communicate success or failure through exit codes.

## 8. Logging

Logs provide a record of script execution and help with troubleshooting.

## 9. Scheduling

Cron schedules tasks based on time.

## 10. Desktop Autostart

XDG Autostart allows applications and scripts to run after a graphical desktop login.

## 11. Background Processes

The `&` operator starts a process in the background.

## 12. Environment Variables

Environment variables provide processes with information about their execution environment.

---

# 19. Current Project Status

| Task | Implementation | Status |
|---|---|---|
| Styria website automation | Bash script | Implemented |
| Daily execution logging | Bash redirection | Implemented |
| Weekday condition | Bash conditional | Implemented |
| Scheduled execution | Cron | Configured |
| Terminal startup | Bash script | Implemented |
| Chrome startup | Bash script | Implemented |
| Automatic desktop execution | XDG Autostart | Configured |
| Chrome session restoration | Chrome settings | Browser-managed |

---

# 20. Future Learning

Topics to explore next:

- Advanced Bash scripting.
- Positional parameters and argument parsing.
- Arrays and associative arrays.
- `case` statements.
- `trap` and signal handling.
- Process management.
- File descriptors.
- Error handling and debugging.
- ShellCheck and script quality.
- Log rotation.
- Secure scripting practices.
- Bash automation integrated with systemd.

---

## Conclusion

This project demonstrates how Bash scripts can automate everyday Linux tasks.

It also demonstrates how shell scripts integrate with Linux scheduling and desktop startup mechanisms.

The main components used are:

- Bash for automation logic.
- Cron for time-based execution.
- XDG Autostart for desktop-login execution.
- Linux permissions for script execution.
- Log files for execution records.

These are practical foundations for Linux administration and DevOps automation.