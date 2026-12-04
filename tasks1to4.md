# Linux & DevOps Fundamentals --- Practical Lab Tasks

This README documents four hands-on Linux administration tasks completed
as part of my DevOps learning. Each task includes its objective, a short
explanation, the commands used, and the expected verification.

## Ground Rules

-   `chmod 777` is strictly prohibited. Apply least-privilege
    permissions.
-   Never edit `/etc/sudoers` directly with `vi` or `nano`. Use `visudo`
    or `visudo -f`.
-   Prefer `getent` for account and group lookups instead of relying
    only on direct reads of `/etc/passwd` or `/etc/group`.
-   Diagnose and fix the underlying cause of permission or SSH errors
    instead of bypassing them with unnecessary `sudo`.

------------------------------------------------------------------------

## Task 1: Linux Users, Groups, Sudo Access & File Permissions

### Task

Create and configure the Linux users `tester`, `developer`, and
`devops`. Give `devops` full sudo access, configure `developer` to run
only `systemctl status ssh` with sudo, and keep `tester` without sudo
privileges.

Create a `project_team` group and add the appropriate users while
keeping `tester` outside the group. Create
`/opt/devops_lab/app_status.txt`, configure ownership and
least-privilege permissions, and verify which users can and cannot
access the lab files.

### Explanation

Linux users identify individual accounts, groups make it easier to grant
shared access, and file permissions control who can read, write, or
enter files and directories. Sudo rules allow selected users to run
commands with elevated privileges. This task practices account
administration and least-privilege access control.

### Commands

``` bash
# Create users
sudo useradd -m -s /bin/bash tester
sudo useradd -m -s /bin/bash developer
sudo useradd -m -s /bin/bash devops

# Set account passwords
sudo passwd tester
sudo passwd developer
sudo passwd devops

# Add devops to the sudo group
sudo usermod -aG sudo devops

# Create the project group and add permitted members
sudo groupadd project_team
sudo usermod -aG project_team developer
sudo usermod -aG project_team devops

# Verify users and group membership
getent passwd tester
getent passwd developer
getent passwd devops
getent group project_team
id tester
id developer
id devops

# Grant developer only the permitted sudo command
sudo visudo -f /etc/sudoers.d/developer-status
```

Add this rule in the `visudo` editor:

``` text
developer ALL=(root) /usr/bin/systemctl status ssh
```

Continue with the lab directory and file:

``` bash
# Create the lab directory and sample log file
sudo mkdir -p /opt/devops_lab
sudo touch /opt/devops_lab/app_status.txt

# Add sample log entries
sudo tee /opt/devops_lab/app_status.txt > /dev/null <<'EOF'
2026-12-04 09:00:00 INFO Application started
2026-12-04 09:05:00 INFO Health check passed
2026-12-04 09:10:00 ERROR Database connection failed
2026-12-04 09:15:00 INFO Retry successful
EOF

# Set directory ownership and least-privilege permissions
sudo chown devops:project_team /opt/devops_lab
sudo chmod 770 /opt/devops_lab

# Set file ownership and permissions
sudo chown devops:project_team /opt/devops_lab/app_status.txt
sudo chmod 660 /opt/devops_lab/app_status.txt

# Verify permissions
ls -ld /opt/devops_lab
ls -l /opt/devops_lab/app_status.txt
```

Test access by switching to the relevant accounts or logging in as them:

``` bash
# Group members should be able to access the file
cat /opt/devops_lab/app_status.txt

# tester should not have access to the project directory
ls /opt/devops_lab
```

### Verification

-   `devops` has full sudo access.
-   `developer` is allowed to run the specified SSH status command
    through sudo, not arbitrary sudo commands.
-   `developer` and `devops` belong to `project_team`; `tester` does
    not.
-   The directory is owned by `devops:project_team` with mode `770`.
-   The log file is owned by `devops:project_team` with mode `660`.
-   Users outside the permitted owner/group access cannot read or modify
    the lab file.

------------------------------------------------------------------------

## Task 2: Linux Text Processing, Pipes, Grep, Getent, Command Chaining, Sed & Awk

### Task

Use Linux command-line tools to look up system accounts, filter and
count results, search log files for errors, chain commands, and inspect
or transform text using `sed` and `awk`. Practice pipes and output
redirection while preserving a backup when modifying a file.

### Explanation

Linux command-line tools can be combined to process information without
opening a separate application. A pipe (`|`) sends one command's output
to another command. `grep` searches text, `wc` counts, `sed` selects or
edits lines, and `awk` extracts fields. Redirection writes command
output to files, while `&&` runs the next command only if the previous
one succeeds.

### Commands

``` bash
# Look up system accounts using the Name Service Switch
getent passwd

# Filter the lab users and count matching accounts
getent passwd | grep -E '^(tester|developer|devops):' | wc -l

# Search the lab log for ERROR lines, ignoring case
grep -i ERROR /opt/devops_lab/app_status.txt

# Save matching error lines to a separate file
grep -i ERROR /opt/devops_lab/app_status.txt > /opt/devops_lab/errors.txt

# Run the next command only if the first command succeeds
mkdir -p ~/task2_output && cp /opt/devops_lab/app_status.txt ~/task2_output/

# Edit a file while creating a .bak backup
sed -i.bak 's/INFO/NOTICE/g' ~/task2_output/app_status.txt

# Print only the first three lines
sed -n '1,3p' /opt/devops_lab/app_status.txt

# Print the file while omitting INFO lines
sed '/INFO/d' /opt/devops_lab/app_status.txt

# Make a temporary copy for deletion/filtering practice
cp /opt/devops_lab/app_status.txt ~/task2_output/temp_status.txt

# Delete INFO lines from the temporary copy
sed -i '/INFO/d' ~/task2_output/temp_status.txt

# Print the first whitespace-separated field from each line
awk '{print $1}' /opt/devops_lab/app_status.txt

# Count lines, words, and bytes
wc /opt/devops_lab/app_status.txt
```

### Verification

-   Account lookup and filtering return the expected users.
-   `grep -i ERROR` finds error entries regardless of letter case.
-   `>` creates or overwrites an output file; `>>` appends to an
    existing file.
-   `&&` prevents the next command from running when the previous
    command fails.
-   `sed -i.bak` modifies the target file and retains a backup.
-   `sed -n` prints selected lines; `sed '/pattern/d'` excludes matching
    lines.
-   `awk` extracts the requested field from each log line.

------------------------------------------------------------------------

## Task 3: Create, Run & Install an Executable Python Script with Linux Permissions

### Task

Create a Python script named `hello.py` in `/opt/devops_lab`. Include a
shebang so Linux can execute it directly, make it executable, and
install it under `/usr/local/bin` with appropriate ownership and
permissions. Verify that `tester` can run the script but cannot modify
it.

### Explanation

A script is a text file containing instructions for an interpreter. The
shebang (`#!/usr/bin/env python3`) tells the operating system which
interpreter should run the script when executed directly. Execute
permission allows a user to run it; ownership and write permissions
determine who can change it. Installing a utility in `/usr/local/bin`
makes it available as a command to users whose `PATH` includes that
directory.

### Commands

``` bash
# Create the Python script
sudo tee /opt/devops_lab/hello.py > /dev/null <<'EOF'
#!/usr/bin/env python3

import getpass
import socket

print("Hello from the DevOps Linux lab!")
print(f"Current user: {getpass.getuser()}")
print(f"Hostname: {socket.gethostname()}")
EOF

# Set ownership and permissions for the lab copy
sudo chown devops:project_team /opt/devops_lab/hello.py
sudo chmod 750 /opt/devops_lab/hello.py

# Run the script using Python
python3 /opt/devops_lab/hello.py

# Run it directly using its shebang
/opt/devops_lab/hello.py

# Install it as a system-wide command with controlled ownership and permissions
sudo install -o devops -g project_team -m 755 \
  /opt/devops_lab/hello.py /usr/local/bin/hello.py

# Verify the installed file
ls -l /usr/local/bin/hello.py

# Run the installed command
hello.py
```

Test it as `tester`:

``` bash
# Execute the script as tester
sudo -u tester /usr/local/bin/hello.py

# Attempt to modify it as tester (this should be denied)
sudo -u tester sh -c 'echo "# test" >> /usr/local/bin/hello.py'
```

### Verification

-   The script runs and prints a greeting, current username, and
    hostname.
-   The shebang allows direct execution.
-   The installed script is owned by `devops:project_team` and has mode
    `755`.
-   `tester` can execute the installed script but cannot modify it.

------------------------------------------------------------------------

## Task 4: Peer-to-Peer SSH, Port Verification, UFW & SCP

### Task

Work in pairs to verify SSH server installation and service status,
confirm that TCP port 22 is listening, configure UFW to allow SSH, and
test peer network reachability. Create a partner account on each machine
and add it to `project_team`. Configure Ed25519 key-based SSH
authentication, connect to the partner's machine, copy
`/opt/devops_lab/app_status.txt` into the remote home directory as
`peer_copy.txt`, append a timestamp, and use SCP to pull the modified
file back to the local home directory.

### Explanation

SSH provides encrypted remote access to another Linux machine. SSH key
authentication uses a private key kept on the client and a public key
installed in the remote account's `authorized_keys` file. TCP port 22 is
the default SSH port. UFW manages firewall rules. `scp` transfers files
securely over SSH. The append operator `>>` adds the timestamp without
replacing the original log contents.

### Commands

``` bash
# Install OpenSSH server
sudo apt update && sudo apt install -y openssh-server

# Enable SSH at boot and start it now
sudo systemctl enable --now ssh

# Verify service state and boot persistence
systemctl is-active ssh
systemctl is-enabled ssh

# Verify that SSH is listening on TCP port 22
sudo ss -tlnp | grep :22

# Allow SSH through UFW before enabling the firewall
sudo ufw allow 22/tcp
sudo ufw enable
sudo ufw status

# Get the machine's LAN IP address
hostname -I

# Test TCP port 22 reachability from the peer
nc -zv <partner_ip> 22

# Create the partner account
sudo useradd -m -s /bin/bash <partner_user>
sudo passwd <partner_user>

# Add the partner account to project_team
sudo usermod -aG project_team <partner_user>

# Verify group membership
getent group project_team
id <partner_user>

# Generate an Ed25519 key pair on the client machine
ssh-keygen -t ed25519 -C "devops-lab"

# Install the public key on the partner account
ssh-copy-id <partner_user>@<partner_ip>

# Log in to the partner machine using SSH
ssh <partner_user>@<partner_ip>

# On the remote machine, copy the lab log into the remote home directory
cp /opt/devops_lab/app_status.txt ~/peer_copy.txt

# Append the current timestamp without overwriting existing lines
date >> ~/peer_copy.txt

# Verify the remote copy
cat ~/peer_copy.txt

# Exit the remote session
exit

# Pull the modified file back to the local home directory
scp <partner_user>@<partner_ip>:~/peer_copy.txt ~/

# Verify the local copy
ls -l ~/peer_copy.txt && cat ~/peer_copy.txt
```

### Verification

-   `systemctl is-active ssh` returns `active`.
-   `systemctl is-enabled ssh` returns `enabled`.
-   `ss -tlnp` confirms SSH is listening on port 22.
-   UFW shows an allow rule for `22/tcp`.
-   Peer TCP connectivity is verified.
-   The partner account is created and added to `project_team`.
-   SSH key-based login succeeds without prompting for the remote
    account password.
-   `peer_copy.txt` contains the original log lines and the timestamp
    appended at the end.
-   SCP retrieves the modified file to the local home directory.

------------------------------------------------------------------------

## Concepts Practiced

-   Linux user and group administration
-   Sudo privileges and restricted sudo rules
-   File ownership and least-privilege permissions
-   Account and group lookup using `getent`
-   Pipes, filters, redirection, and command chaining
-   Log processing with `grep`, `sed`, and `awk`
-   Python script creation, shebangs, executable permissions, and
    installation
-   SSH service management and boot persistence
-   TCP listening sockets and network reachability
-   UFW firewall configuration
-   SSH public-key authentication
-   Remote command execution and secure file transfer with SCP