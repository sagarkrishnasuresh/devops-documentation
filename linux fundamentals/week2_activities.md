# Linux Automation Lab: Bash User Creation, Cron Jobs & systemd Timers

This document covers two practical Linux automation exercises:

1. A Bash script that interactively creates a Linux user and assigns a role group.
2. A cron job and a systemd timer that write timestamps to separate log files.

The examples use Ubuntu and Bash. They are intended for a learning lab, not as production-ready account-provisioning or logging tools.

---

# Section 1 — Bash Script: Interactive User Creation

## 1.1 Objective

Create a Bash script that:

- Checks that it is being run with root privileges.
- Asks for a username.
- Validates the username format.
- Checks whether the username already exists.
- Displays a role menu.
- Maps the selected menu option to a Linux group.
- Verifies that the group exists.
- Creates the user and home directory.
- Adds the user to the selected supplementary group.
- Prompts for a password.
- Displays information to verify the new account.

The roles in this lab are represented by Linux groups named `devops`, `developer`, and `tester`.

**Important:** A Linux user and a Linux group are separate objects, even when they have the same name. The script assumes these groups already exist. Also, membership in a group named `devops` does not automatically grant sudo access; sudo privileges depend on the system's sudoers configuration.

## 1.2 The complete script

Save the following as `create_user.sh`:

```bash
#!/usr/bin/env bash

# Stop if a command fails, and treat unset variables as errors
set -euo pipefail

# User creation requires root privileges
if [[ "$EUID" -ne 0 ]]; then
    echo "Error: Run this script with sudo."
    echo "Usage: sudo $0"
    exit 1
fi

# Ask for the username
read -r -p "Enter the new username: " username

# Validate the username format
if [[ ! "$username" =~ ^[a-z_][a-z0-9_-]*$ ]]; then
    echo "Error: Invalid username format."
    exit 1
fi

# Check whether the user already exists
if getent passwd "$username" > /dev/null; then
    echo "Error: User '$username' already exists."
    exit 1
fi

# Display role menu
echo
echo "Choose a role:"
echo "1. devops"
echo "2. developer"
echo "3. tester"

read -r -p "Enter your choice (1-3): " choice

# Map menu selection to group name
case "$choice" in
    1)
        role="devops"
        ;;
    2)
        role="developer"
        ;;
    3)
        role="tester"
        ;;
    *)
        echo "Error: Invalid selection."
        exit 1
        ;;
esac

# Verify that the selected group exists
if ! getent group "$role" > /dev/null; then
    echo "Error: Group '$role' does not exist."
    exit 1
fi

# Create user with home directory and Bash shell
useradd -m -s /bin/bash "$username"

# Add user to the selected supplementary group
usermod -aG "$role" "$username"

# Set the account password interactively
passwd "$username"

# Display account details
echo
echo "User created successfully."
echo "Username: $username"
echo "Assigned role group: $role"

echo
echo "Account verification:"
id "$username"

echo
echo "Home directory:"
getent passwd "$username"
```

## 1.3 Create and edit the script with Vim

Create a directory for your lab scripts:

```bash
mkdir -p ~/devops_scripts
cd ~/devops_scripts
```

Open a new file in Vim:

```bash
vim create_user.sh
```

Vim starts in **Normal mode**, where keystrokes are commands rather than inserted text.

1. Press `i` to enter Insert mode.
2. Paste or type the script.
3. Press `Esc` to return to Normal mode.
4. Type `:wq` and press `Enter` to write (save) and quit.

Useful Vim commands:

| Command | Meaning |
|---|---|
| `i` | Enter Insert mode |
| `Esc` | Return to Normal mode |
| `:w` | Save |
| `:q` | Quit |
| `:wq` | Save and quit |
| `:q!` | Quit without saving changes |
| `dd` | Delete the current line in Normal mode |
| `yy` | Copy the current line in Normal mode |
| `p` | Paste after the cursor in Normal mode |
| `/word` | Search for `word` |

Set executable permissions:

```bash
chmod 750 create_user.sh
ls -l create_user.sh
```

A mode of `750` means:

- Owner: read, write, execute (`7`)
- Group: read, execute (`5`)
- Others: no permissions (`0`)

Run it with root privileges:

```bash
sudo ./create_user.sh
```

Do not run user-creation commands as an ordinary user; the script checks this and exits if it was not started with root privileges.

## 1.4 Verify the result

Replace `newuser` with the username you created:

```bash
getent passwd newuser
id newuser
getent group devops
ls -ld /home/newuser
```

To inspect the user's group membership:

```bash
id newuser
```

To check the account's passwd database entry:

```bash
getent passwd newuser
```

`getent` queries the system's configured account databases. It is preferred to manually reading `/etc/passwd` or `/etc/group` for these lab checks.

## 1.5 Bash script glossary

| Syntax / command | Explanation |
|---|---|
| `#!/usr/bin/env bash` | Shebang. When the script is executed directly, it asks the environment to locate and run Bash. |
| `# comment` | A comment. Bash ignores it as executable code. |
| `set -euo pipefail` | Enables stricter script behavior: exit on many command failures (`-e`), treat unset variables as errors (`-u`), and report failures within pipelines (`pipefail`). |
| `$EUID` | Bash variable containing the effective user ID. Root's effective UID is `0`. |
| `if ...; then ... fi` | Conditional structure. Run the body if the condition succeeds. |
| `[[ ... ]]` | Bash conditional test syntax. |
| `-ne` | Numeric “not equal” comparison. |
| `!` | Logical negation: invert the result of a test or command. |
| `=~` | Regex match operator inside `[[ ... ]]`. |
| `^` | Regex anchor for the beginning of a string. |
| `$` | Regex anchor for the end of a string; also used in Bash to expand variables. Its meaning depends on context. |
| `[a-z_]` | Match one lowercase letter or underscore. |
| `[a-z0-9_-]*` | Match zero or more lowercase letters, digits, underscores, or hyphens. |
| `read -r` | Read user input without interpreting backslashes as escapes. |
| `-p "prompt"` | Display a prompt before reading input. |
| `"$username"` | Expand the variable while keeping its value as one quoted argument. Quoting helps prevent word splitting and wildcard expansion. |
| `getent passwd NAME` | Check/query the system account database for a user. |
| `getent group NAME` | Query the system group database for a group. |
| `> /dev/null` | Redirect standard output to `/dev/null`, discarding it. The command's exit status is still available to the conditional. |
| `echo` | Print text to standard output. |
| `case ... in` | Multi-branch selection structure, useful for menus and known choices. |
| `1)` / `2)` / `3)` | Patterns matching the corresponding menu choice. |
| `*)` | Default case: matches any choice not handled earlier. |
| `;;` | Ends a branch in a `case` statement. |
| `exit 1` | Stop the script and return a nonzero status, conventionally indicating failure. |
| `role="devops"` | Assign a value to a shell variable. Do not put spaces around `=` in a variable assignment. |
| `useradd -m -s /bin/bash` | Create a user, create a home directory (`-m`), and set the login shell (`-s`). |
| `usermod -aG GROUP USER` | Append (`-a`) the user to supplementary group(s) (`-G`). The `-a` is important; without it, existing supplementary memberships may be replaced. |
| `passwd USER` | Set the user's password interactively. |
| `id USER` | Display UID, primary group, and supplementary group membership. |
| `getent passwd USER` | Display the account record, including the home directory and login shell. |
| `sudo` | Run a command with elevated privileges when the invoking user is authorized. |

### Username validation pattern

The script uses:

```bash
^[a-z_][a-z0-9_-]*$
```

This is a regular expression:

- `^` — start of input.
- `[a-z_]` — first character must be a lowercase letter or underscore.
- `[a-z0-9_-]*` — remaining characters may be lowercase letters, digits, underscores, or hyphens; `*` allows zero or more.
- `$` — end of input.

This is a simple lab validation rule. Linux account-name policies can vary, and this expression intentionally accepts only a restricted format.

### Script logic at a glance

```text
Start
  |
  v
Is effective UID root?
  | No -> print error and exit
  | Yes
  v
Read username
  |
  v
Does username match allowed format?
  | No -> print error and exit
  | Yes
  v
Does account already exist?
  | Yes -> print error and exit
  | No
  v
Display role menu and read choice
  |
  v
Map choice to group name
  | Invalid -> print error and exit
  | Valid
  v
Does selected group exist?
  | No -> print error and exit
  | Yes
  v
Create user and home directory
  |
  v
Add user to supplementary group
  |
  v
Set password interactively
  |
  v
Display and verify account details
  |
  v
End
```

### Lab limitations to understand

This is a learning script, not a transactional account-provisioning tool. For example, if `useradd` succeeds but a later command fails, the script does not automatically roll back the newly created account. A production script should consider failure recovery, logging, stronger validation, and a clear privilege policy.

---

# Section 2 — Cron and systemd Timer Automation

## 2.1 What are cron and systemd?

### Cron

Cron is a time-based job scheduler. It runs commands or scripts according to a schedule defined in a crontab.

Common DevOps uses:

- Scheduled backups.
- Periodic cleanup jobs.
- Report generation.
- Scheduled maintenance scripts.
- Repeated checks or data processing.

### systemd

systemd is a Linux system and service manager. It manages services, their lifecycle, dependencies, startup behavior, and related logging.

A **systemd timer** is a scheduling unit that activates another unit—usually a service—at a specified time or interval.

Common DevOps uses:

- Managing services that should run at boot.
- Restarting services according to service policy.
- Scheduling maintenance tasks.
- Running periodic jobs as managed units.
- Defining service dependencies and execution identity.
- Inspecting service status and journal messages.

### Key distinction

- Cron defines a schedule and command in a crontab entry.
- A systemd timer defines when a systemd service should be activated.
- A systemd service defines what should execute.

For our lab:

- Cron appends a timestamp every minute to `cron_test.log`.
- systemd timer activates a oneshot service approximately every 10 seconds; the service appends a timestamp to `systemd_test.log`.

These are lab examples. Exact timing is not guaranteed, and log files will grow until cleaned up or rotated.

## 2.2 Cron job — log the time every minute

### Add the cron entry

Open your user's crontab:

```bash
crontab -e
```

If asked to choose an editor, choose your preferred editor. For Nano, select the Nano option; for Vim, select a Vim option.

Add this line:

```cron
* * * * * date >> "$HOME/cron_test.log"
```

Save and exit the editor.

### Cron schedule syntax

```cron
* * * * * command
```

The five fields are:

| Field | Meaning |
|---|---|
| 1 | Minute |
| 2 | Hour |
| 3 | Day of month |
| 4 | Month |
| 5 | Day of week |

`*` means every permitted value in that field.

Examples:

```cron
* * * * * command
```

Every minute.

```cron
*/5 * * * * command
```

Every five minutes.

```cron
0 * * * * command
```

At the beginning of every hour.

```cron
30 2 * * * command
```

Every day at 2:30 AM.

### Understand the command

```bash
date >> "$HOME/cron_test.log"
```

- `date` prints the current date and time.
- `>>` appends output to a file instead of overwriting it.
- `$HOME` is the current user's home-directory environment variable.
- Double quotes keep the expanded path together as one argument.

### Verify cron

List the current user's scheduled jobs:

```bash
crontab -l
```

After waiting a minute or two, inspect the log:

```bash
cat ~/cron_test.log
```

Watch new entries arrive:

```bash
tail -f ~/cron_test.log
```

Press `Ctrl+C` to stop watching. This does not remove or stop the cron job.

## 2.3 systemd timer — log the time every 10 seconds

We will create two unit files directly from the shell using `tee` and a heredoc. No Vim or Nano is needed for these files.

First, obtain the current username and home directory:

```bash
USER_NAME=$(whoami)
USER_HOME=$(getent passwd "$USER_NAME" | cut -d: -f6)

echo "$USER_NAME"
echo "$USER_HOME"
```

The variables let us insert the correct account and home directory into the service file.

### Create the service unit

```bash
sudo tee /etc/systemd/system/second-logger.service > /dev/null << EOF
[Unit]
Description=Log timestamp every 10 seconds

[Service]
Type=oneshot
User=$USER_NAME
ExecStart=/bin/bash -c 'date >> $USER_HOME/systemd_test.log'
EOF
```

### Create the timer unit

```bash
sudo tee /etc/systemd/system/second-logger.timer > /dev/null << 'EOF'
[Unit]
Description=Run timestamp logger every 10 seconds

[Timer]
OnBootSec=10s
OnUnitActiveSec=10s
AccuracySec=1s

[Install]
WantedBy=timers.target
EOF
```

### Reload systemd and enable the timer

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now second-logger.timer
```

- `daemon-reload` makes systemd reload unit-file configuration from disk.
- `enable` configures the timer to be started automatically at boot.
- `--now` also starts it immediately in the current session.

### Verify timer and service

```bash
systemctl status second-logger.timer
systemctl list-timers second-logger.timer
systemctl status second-logger.service
```

Inspect the timestamp file:

```bash
cat ~/systemd_test.log
```

Watch it update:

```bash
tail -f ~/systemd_test.log
```

Press `Ctrl+C` to stop watching the file. The timer and service continue to operate.

### systemd service glossary

| Directive / command | Meaning |
|---|---|
| `[Unit]` | General unit metadata and dependency configuration. |
| `Description=` | Human-readable description. |
| `[Service]` | Service execution configuration. |
| `Type=oneshot` | Run a task and consider the service start operation complete when the task exits. |
| `User=` | Run the service process as the specified Linux user. |
| `ExecStart=` | Program and arguments to execute when the service starts. |
| `/bin/bash -c 'COMMAND'` | Run a command string through Bash, allowing shell syntax such as output redirection. |
| `[Timer]` | Timer scheduling configuration. |
| `OnBootSec=10s` | Schedule an activation 10 seconds after boot. |
| `OnUnitActiveSec=10s` | Schedule an activation relative to the associated unit's last activation. |
| `AccuracySec=1s` | Configure the timer's scheduling accuracy window; it is not a real-time guarantee. |
| `[Install]` | Enablement-related configuration. |
| `WantedBy=timers.target` | Associate the timer with the target used when enabling it. |
| `systemctl daemon-reload` | Reload systemd unit configuration. |
| `systemctl enable --now UNIT` | Enable a unit for boot and start it now. |
| `systemctl status UNIT` | Inspect unit status. |
| `systemctl list-timers` | List systemd timers and their scheduling information. |
| `systemctl stop UNIT` | Stop a unit. |
| `systemctl disable UNIT` | Remove its boot enablement. |

### Understand `tee` and heredocs

This command:

```bash
sudo tee /etc/systemd/system/second-logger.service > /dev/null << EOF
...
EOF
```

uses several shell features.

- `sudo` runs `tee` with elevated privileges, allowing it to write under `/etc/systemd/system`.
- `tee FILE` reads text from standard input and writes it to the specified file.
- `> /dev/null` discards `tee`'s normal echoed output so the terminal does not print the entire file contents.
- `<< EOF` starts a **heredoc**. The shell feeds the text between the opening marker and the closing `EOF` to the command as standard input.
- The closing `EOF` must appear by itself at the beginning of a line.
- With an unquoted delimiter (`EOF`), shell variables such as `$USER_NAME` and `$USER_HOME` are expanded before the text is passed to `tee`.
- With a quoted delimiter (`'EOF'`), shell expansion is disabled. That is why the timer heredoc uses `'EOF'`: its contents are written literally.

Heredocs are useful in automation for creating configuration files, scripts, templates, and test data without opening an interactive editor.

## 2.4 View and compare the log files

Cron log:

```bash
cat ~/cron_test.log
```

systemd timer log:

```bash
cat ~/systemd_test.log
```

Show the last 10 lines:

```bash
tail -n 10 ~/cron_test.log
tail -n 10 ~/systemd_test.log
```

Watch a log live:

```bash
tail -f ~/cron_test.log
tail -f ~/systemd_test.log
```

`cat` prints a file's contents. `tail` displays the end of a file. `tail -f` keeps watching for appended data.

The timestamp lines are written to these custom files. systemd's own service lifecycle messages can be inspected separately with:

```bash
sudo journalctl -u second-logger.service
sudo journalctl -u second-logger.service -n 20
sudo journalctl -u second-logger.service -f
```

`journalctl` reads the systemd journal. It will show service messages and process output captured by systemd; our `date` output is redirected into `systemd_test.log`, so those timestamp lines are not automatically copied into the journal.

---

# Part 3 — Useful verification commands

## Bash user-creation lab

```bash
getent passwd USERNAME
id USERNAME
getent group devops
getent group developer
getent group tester
ls -ld /home/USERNAME
```

## Cron lab

```bash
crontab -l
cat ~/cron_test.log
tail -n 10 ~/cron_test.log
```

## systemd timer lab

```bash
systemctl status second-logger.timer
systemctl list-timers second-logger.timer
systemctl status second-logger.service
cat ~/systemd_test.log
tail -n 10 ~/systemd_test.log
sudo journalctl -u second-logger.service -n 20
```

---

# Part 4 — Cleanup safely

This removes only the lab timer/service and the exact cron test entry. It does **not** remove your entire user crontab.

## 4.1 Stop and disable the systemd timer

```bash
sudo systemctl disable --now second-logger.timer
```

This disables its boot enablement and stops the timer now.

## 4.2 Remove the unit files

```bash
sudo rm /etc/systemd/system/second-logger.service
sudo rm /etc/systemd/system/second-logger.timer
sudo systemctl daemon-reload
sudo systemctl reset-failed
```

- `rm` deletes the two lab unit files.
- `daemon-reload` makes systemd reload remaining unit-file configuration.
- `reset-failed` clears stored failed-unit state.

## 4.3 Remove only the lab cron entry

First inspect the crontab:

```bash
crontab -l
```

Remove only the exact test entry while preserving other jobs:

```bash
crontab -l | grep -vF '* * * * * date >> "$HOME/cron_test.log"' | crontab -
```

If the crontab contains no other entries, this leaves an empty crontab. It does not use `crontab -r`, which would delete all the current user's scheduled jobs.

Verify:

```bash
crontab -l
```

## 4.4 Remove the test logs

```bash
rm -f ~/cron_test.log ~/systemd_test.log
```

Verify that they are gone:

```bash
ls -l ~/cron_test.log ~/systemd_test.log
```

`ls` should report that the files do not exist.

---

# DevOps takeaways

- Bash lets you automate command sequences and apply checks before changing system state.
- Linux users, groups, and permissions determine which identities can perform which operations.
- Cron is useful for straightforward time-based command scheduling.
- systemd provides service lifecycle management and timer-based activation.
- `tee` and heredocs let scripts create configuration files without interactive editors.
- `systemctl` is the primary CLI for managing systemd units.
- `journalctl` is used to inspect systemd journal entries.
- `cat`, `tail`, and `tail -f` are basic tools for inspecting and following text logs.
- Automation should be validated, run with only necessary privileges, and have a safe cleanup procedure.
- Periodically written logs should have a retention or rotation plan in real deployments.