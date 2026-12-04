# Linux Hands-On Lab: Users, Permissions, Text Filtering & Executable Scripts

**Objective:** Practice core Linux administration, least-privilege permissions, text filtering (`grep`, `sed`, `awk`), executable Python scripts, and peer-to-peer SSH/SCP operations.

## Ground Rules
- **`chmod 777` is strictly banned.** Always apply least-privilege permissions (`770`, `660`, `755`).
- **Never edit `/etc/sudoers` directly with `vi` or `nano`.** Always use `visudo` or `visudo -f` so syntax errors are caught before saving.
- **Prefer `getent`** over reading `/etc/passwd` or `/etc/group` directly.
- **Fix root causes:** Read permission errors and resolve ownership or permission bits properly instead of bypassing them with `sudo`.

---

## Task 1: Users, Groups, `sudo` & Least-Privilege Permissions

### 1. Create Local Users & Set Passwords
Create `tester`, `developer`, and `devops` with home directories (`-m`) and Bash shells (`-s /bin/bash`), then unlock their accounts with passwords:

```bash
sudo useradd -m -s /bin/bash tester
sudo useradd -m -s /bin/bash developer
sudo useradd -m -s /bin/bash devops

sudo passwd tester
sudo passwd developer
sudo passwd devops
```

Verify account creation via `getent`:
```bash
getent passwd tester developer devops
```

### 2. Grant Full `sudo` Privileges Only to `devops`
Check whether the distribution uses `sudo` (Debian/Ubuntu) or `wheel` (RHEL/Fedora), then append (`-aG`) `devops` to the admin group:

```bash
getent group sudo wheel
sudo usermod -aG sudo devops
getent group sudo
```
> **Note:** Always combine `-a` (append) with `-G` (supplementary groups). Running `usermod -G` alone overwrites all existing group memberships for that user.

### 3. Configure Single-Command `sudo` for `developer` via `visudo`
1. Inspect `/etc/sudoers` safely to confirm the `%sudo` rule:
   ```bash
   sudo visudo
   ```
2. Verify the exact binary path of `systemctl` and the active SSH service unit (`ssh` or `sshd`):
   ```bash
   which systemctl
   systemctl status ssh
   ```
3. Create a modular drop-in file under `/etc/sudoers.d/` using `visudo -f`:
   ```bash
   sudo visudo -f /etc/sudoers.d/developer_ssh
   ```
   Add the least-privilege rule:
   ```text
   developer ALL=(root) /usr/bin/systemctl status ssh
   ```

### 4. Create `project_team` Group
Create `project_team` and add `developer` and `devops`, excluding `tester`:

```bash
sudo groupadd project_team
sudo usermod -aG project_team developer
sudo usermod -aG project_team devops

getent group project_team
```

### 5. Create Lab Directory & Sample Log File
Create `/opt/devops_lab` and populate `app_status.txt` with sample log entries (`INFO`, `ERROR`, `SUCCESS`):

```bash
sudo mkdir -p /opt/devops_lab

sudo tee /opt/devops_lab/app_status.txt > /dev/null << 'EOF'
2026-12-02 09:00:01 INFO Application service started
2026-12-02 09:02:15 ERROR Failed to connect to database on port 5432
2026-12-02 09:02:45 INFO Retrying database connection
2026-12-02 09:03:00 SUCCESS Database connection established
2026-12-02 09:10:22 ERROR Cache server timeout
2026-12-02 09:11:05 SUCCESS All health checks passed
EOF
```

### 6. Set Ownership & Least-Privilege Permissions
Assign recursive ownership to `devops:project_team`, set directory permissions to `770` (`rwxrwx---`), and set file permissions to `660` (`rw-rw----`):

```bash
sudo chown -R devops:project_team /opt/devops_lab
sudo chmod 770 /opt/devops_lab
sudo chmod 660 /opt/devops_lab/app_status.txt

ls -ld /opt/devops_lab
ls -l /opt/devops_lab/app_status.txt
```

| Target | Owner (`devops`) | Group (`project_team`) | Others (`tester`) | Octal |
| :--- | :--- | :--- | :--- | :--- |
| `/opt/devops_lab` (Directory) | `rwx` (`7`) | `rwx` (`7`) | `---` (`0`) | `770` |
| `app_status.txt` (File) | `rw-` (`6`) | `rw-` (`6`) | `---` (`0`) | `660` |

### Verification Results (Task 1)
- **`devops`:** `sudo -l` lists `(ALL : ALL) ALL`; full read/write access to `/opt/devops_lab/app_status.txt`.
- **`developer`:** `sudo -l` lists only `/usr/bin/systemctl status ssh`; other `sudo` commands are denied; can read/write `app_status.txt` via `project_team`.
- **`tester`:** Receives `Permission denied` on both `sudo` and `/opt/devops_lab/app_status.txt`.

---

## Task 2: Pipes, `grep`, `getent` & CLI File Editing (`sed` / `awk`)

Switch to the `devops` user before operating inside `/opt/devops_lab`:
```bash
su - devops
```

### 1. Filter & Count Lab Users in a Single Pipe
```bash
getent passwd | grep -E '^(tester|developer|devops):' | wc -l
```
**Output:** `3`

### 2. Extract Case-Insensitive `ERROR` Lines to `errors.log`
```bash
grep -i "error" /opt/devops_lab/app_status.txt > /opt/devops_lab/errors.log
```

### 3. Conditional Verification with `&&`
Verify `errors.log` exists and is readable (`-r`) before printing confirmation:
```bash
[ -r /opt/devops_lab/errors.log ] && echo "Error log verified"
```
**Output:** `Error log verified`

### 4. In-Place Substitution with Automatic Backup (`sed -i.bak`)
Replace all occurrences of `ERROR` with `CRITICAL` in `errors.log` while saving the original lines in `errors.log.bak`:
```bash
sed -i.bak 's/ERROR/CRITICAL/g' /opt/devops_lab/errors.log

cat /opt/devops_lab/errors.log
cat /opt/devops_lab/errors.log.bak
```

### 5. Line & Column Filtering (`sed` and `awk`)
- **Print lines 1 to 3 of `app_status.txt`:**
  ```bash
  sed -n '1,3p' /opt/devops_lab/app_status.txt
  ```
- **Delete `INFO` lines on a temporary copy without modifying `app_status.txt`:**
  ```bash
  cp /opt/devops_lab/app_status.txt /tmp/test_status.txt
  sed -i '/INFO/d' /tmp/test_status.txt
  cat /tmp/test_status.txt
  ```
- **Extract only the first column (date) using `awk`:**
  ```bash
  awk '{print $1}' /opt/devops_lab/app_status.txt
  ```

---

## Task 3: Executable Python Script & `$PATH` Permissions

### 1. Create `hello.py` with a Python 3 Shebang
```bash
cat << 'EOF' > /opt/devops_lab/hello.py
#!/usr/bin/env python3
import getpass
import socket

print(f"Hello from DevOps Lab! User: {getpass.getuser()} | Host: {socket.gethostname()}")
EOF
```

### 2. Attempt Direct Execution Before Setting Execute Permissions
```bash
cd /opt/devops_lab
./hello.py
```
**Observed Error:** `bash: ./hello.py: Permission denied` (newly created files lack the execute `x` permission bit).

### 3. Fix Ownership & Execute Permissions (`770`)
```bash
chown devops:project_team /opt/devops_lab/hello.py
chmod 770 /opt/devops_lab/hello.py
./hello.py
```
**Output:** `Hello from DevOps Lab! User: devops | Host: <hostname>`

### 4. Install Globally in `/usr/local/bin` with `755` Permissions
Copy the script into `/usr/local/bin` (which is included in `$PATH`) with `755` (`rwxr-xr-x`) permissions so all users can execute it without modifying it:

```bash
sudo cp /opt/devops_lab/hello.py /usr/local/bin/hello.py
sudo chown root:root /usr/local/bin/hello.py
sudo chmod 755 /usr/local/bin/hello.py
```

### 5. Test Execution & Write Protection as `tester` from `/tmp`
```bash
su - tester
cd /tmp
hello.py
echo "# unauthorized edit" >> /usr/local/bin/hello.py
exit
```
- `hello.py` executes cleanly from `/tmp` without typing `python3` or `./`.
- Attempting to write to `/usr/local/bin/hello.py` returns `Permission denied`.

---

## Task 4: Peer-to-Peer SSH, Port Verification, UFW & SCP

### 1. Verify SSH Service & Boot Persistence
Check that `openssh-server` is installed, active, and enabled to start automatically across reboots:

```bash
sudo apt update && sudo apt install -y openssh-server
sudo systemctl enable --now ssh

systemctl is-active ssh
systemctl is-enabled ssh
```
**Output:** Both commands return `active` and `enabled`.

### 2. Verify Listening Port, UFW Firewall & Network Reachability
1. Confirm `sshd` is actively listening on TCP port 22 at the OS level:
   ```bash
   sudo ss -tlnp | grep :22
   ```
2. Allow port `22/tcp` in UFW **before** enabling the firewall to prevent SSH lockout:
   ```bash
   sudo ufw allow 22/tcp
   sudo ufw enable
   sudo ufw status
   ```
3. Retrieve the machine's LAN IP address and verify TCP port 22 reachability from the peer machine:
   ```bash
   hostname -I
   nc -zv <partner_ip> 22
   ```

### 3. Create Peer User Account & Assign `project_team` Membership
Create a dedicated local user account for the peer on each machine and add them to `project_team` so they inherit group read/write permissions (`770`/`660`) on `/opt/devops_lab`:

```bash
sudo useradd -m -s /bin/bash <partner_user>
sudo passwd <partner_user>
sudo usermod -aG project_team <partner_user>

getent group project_team
```

### 4. Configure Key-Based Passwordless SSH Authentication
Generate an `ed25519` key pair locally and deploy the public key (`~/.ssh/id_ed25519.pub`) to the remote peer account's `~/.ssh/authorized_keys`:

```bash
ssh-keygen -t ed25519 -C "devops-lab"
ssh-copy-id <partner_user>@<partner_ip>
```

### 5. Copy Remote Log File & Append Timestamp via SSH
Log into the partner's machine without a password, copy `/opt/devops_lab/app_status.txt` into the remote home directory as `peer_copy.txt`, and append (`>>`) the current timestamp without overwriting existing lines:

```bash
ssh <partner_user>@<partner_ip>
cp /opt/devops_lab/app_status.txt ~/peer_copy.txt
date >> ~/peer_copy.txt
cat ~/peer_copy.txt
exit
```

### 6. Pull Modified File Locally via `scp`
From the local machine, copy `~/peer_copy.txt` from the remote peer account back into the local home directory:

```bash
scp <partner_user>@<partner_ip>:~/peer_copy.txt ~/
ls -l ~/peer_copy.txt && cat ~/peer_copy.txt
```

### Verification Results (Task 4)
- `systemctl is-active ssh` and `systemctl is-enabled ssh` return `active` and `enabled`.
- `ss -tlnp` confirms `sshd` listening on port `22`, and `ufw status` shows `22/tcp ALLOW`.
- `ssh <partner_user>@<partner_ip>` authenticates cleanly via SSH key with no password prompt.
- `~/peer_copy.txt` exists in the local home directory with all original `app_status.txt` lines intact plus the appended timestamp at the bottom.