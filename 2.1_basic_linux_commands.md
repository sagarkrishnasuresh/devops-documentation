# Essential Linux Commands Reference Guide

A practical, DevOps-oriented reference guide covering core Linux commands, flags, and real-world usage patterns.

---

## 1. Navigation & Directory Operations

| Command | Description | Common Usage / Flags |
| :--- | :--- | :--- |
| `pwd` | Print working directory (current full path) | `pwd` |
| `ls` | List directory contents | `ls -la` (all files + long details), `ls -lh` (human-readable sizes) |
| `cd` | Change directory | `cd /opt/devops_lab`, `cd ~` (home), `cd -` (previous directory) |
| `mkdir` | Create directories | `mkdir -p project/logs/archive` (create parent folders safely) |
| `rmdir` | Remove empty directories | `rmdir empty_folder` |
| `tree` | Display directory structure as a tree | `tree -L 2` (limit depth to 2 levels) |

---

## 2. File Manipulation & Viewing

| Command | Description | Common Usage / Flags |
| :--- | :--- | :--- |
| `touch` | Create an empty file or update timestamps | `touch app.log` |
| `cp` | Copy files or directories | `cp -r src/ dest/` (recursive), `cp -p file1 file2` (preserve permissions/timestamps) |
| `mv` | Move or rename files/directories | `mv old_name.txt new_name.txt` |
| `rm` | Remove files or directories | `rm file.txt`, `rm -rf dir/` (force recursive delete — use with caution) |
| `cat` | Concatenate and print file contents | `cat /etc/os-release` |
| `less` | View large files interactively page-by-page | `less /var/log/syslog` (press `/` to search, `q` to quit) |
| `head` | View the first lines of a file | `head -n 20 app.log` |
| `tail` | View the last lines of a file | `tail -n 50 app.log`, `tail -f app.log` (live follow logs) |
| `ln` | Create hard or symbolic links | `ln -s /opt/app/current /usr/local/bin/app` (symbolic link) |

---

## 3. Users, Groups & Privilege Escalation

| Command | Description | Common Usage / Flags |
| :--- | :--- | :--- |
| `whoami` | Print the current effective username | `whoami` |
| `id` | Display user ID (UID), group ID (GID), and groups | `id developer` |
| `getent` | Query system databases (`passwd`, `group`, `hosts`) | `getent passwd devops`, `getent group sudo` |
| `useradd` | Create a new user account (low-level) | `sudo useradd -m -s /bin/bash devops` |
| `adduser` | Interactive user creation wrapper (Debian/Ubuntu) | `sudo adduser alice` |
| `usermod` | Modify an existing user account | `sudo usermod -aG project_team developer` (`-aG` appends without wiping existing groups) |
| `userdel` | Delete a user account | `sudo userdel -r old_user` (`-r` removes home directory) |
| `groupadd` | Create a new group | `sudo groupadd -f project_team` |
| `passwd` | Set or change a user's password | `sudo passwd devops` |
| `su` | Switch user identity | `su - devops` (`-` loads full login environment) |
| `sudo` | Execute a command as root or another user | `sudo -l` (list allowed sudo commands for current user) |
| `visudo` | Safely edit `/etc/sudoers` with syntax validation | `sudo visudo -f /etc/sudoers.d/custom_rules` |

---

## 4. Permissions & Ownership

### Permission Bit Reference
* **Read (`r` = `4`):** View file contents / list directory names.
* **Write (`w` = `2`):** Modify file / create or delete files inside directory.
* **Execute (`x` = `1`):** Run file as a program / `cd` into directory.

| Command | Description | Common Usage / Flags |
| :--- | :--- | :--- |
| `chmod` | Change file or directory permissions | `chmod 755 script.sh`, `chmod 660 config.env`, `chmod +x script.py` |
| `chown` | Change file owner and/or group | `sudo chown -R devops:project_team /opt/devops_lab` |
| `chgrp` | Change group ownership only | `sudo chgrp project_team report.txt` |
| `umask` | View or set default permission mask for new files | `umask` (typically `0022` -> files `644`, dirs `755`) |

---

## 5. Text Processing, Filtering & Pipes

| Command | Description | Common Usage / Flags |
| :--- | :--- | :--- |
| `grep` | Search text using patterns/regex | `grep -i "error" app.log` (case-insensitive), `grep -rn "TODO" src/` (recursive + line numbers) |
| `sed` | Stream editor for find/replace and line deletion | `sed -i.bak 's/OLD/NEW/g' file.txt`, `sed -n '1,10p' file.txt` |
| `awk` | Pattern scanning and column-based processing | `awk '{print $1, $4}' access.log`, `awk -F: '{print $1}' /etc/passwd` |
| `cut` | Extract specific columns or character ranges | `cut -d':' -f1,3 /etc/passwd` |
| `sort` | Sort lines of text | `sort -u names.txt` (unique sorted), `sort -nr numbers.txt` (numeric reverse) |
| `uniq` | Filter out repeated adjacent lines | `sort access.log \| uniq -c` (count occurrences) |
| `wc` | Count lines, words, and bytes | `wc -l app.log` (line count) |
| `tee` | Read from stdin and write to both stdout and files | `echo "log entry" \| sudo tee -a /var/log/custom.log` |

### Redirection Operators
* `>` : Redirect stdout to a file (**overwrites** existing file).
* `>>` : Redirect stdout to a file (**appends** to end of file).
* `2>` : Redirect stderr (error messages) to a file (`cmd 2> errors.txt`).
* `&>` : Redirect both stdout and stderr (`cmd &> all_output.log`).
* `|` : Pipe stdout of one command into stdin of the next (`getent passwd | grep bash`).

---

## 6. Searching & Finding Files

| Command | Description | Common Usage / Flags |
| :--- | :--- | :--- |
| `find` | Search files/directories in real time by criteria | `find /opt -name "*.log"`, `find / -type f -perm 0777 2>/dev/null` |
| `which` | Show full path of an executable in `$PATH` | `which python3 systemctl` |
| `whereis` | Locate binary, source, and man page for a command | `whereis sshd` |

---

## 7. System Services, Processes & Hardware Monitoring

| Command | Description | Common Usage / Flags |
| :--- | :--- | :--- |
| `systemctl` | Control `systemd` services and boot state | `sudo systemctl enable --now ssh`, `systemctl status ssh`, `sudo systemctl restart nginx` |
| `journalctl` | Query `systemd` service logs | `sudo journalctl -u ssh -n 50` (last 50 SSH logs), `journalctl -f` |
| `ps` | Snapshot of currently running processes | `ps aux`, `ps aux \| grep python` |
| `top` / `htop` | Interactive real-time process and CPU/RAM monitor | `top` (press `q` to quit) |
| `kill` | Send termination signals to a PID | `kill 1234` (`SIGTERM`), `kill -9 1234` (`SIGKILL` force kill) |
| `pkill` | Kill processes by name | `pkill -f hello.py` |
| `df` | Report filesystem disk space usage | `df -h` (human-readable) |
| `du` | Estimate file and directory space usage | `du -sh /opt/devops_lab` (summary in human-readable format) |
| `free` | Display free and used system memory (RAM/Swap) | `free -h` |
| `uname` | Print kernel and system architecture info | `uname -a` |

---

## 8. Networking, Firewall (UFW) & Remote Access

| Command | Description | Common Usage / Flags |
| :--- | :--- | :--- |
| `ip` | Show/manipulate network interfaces and routing | `ip a` (show IP addresses), `ip r` (show routing table) |
| `hostname` | Display or set system hostname and IP | `hostname`, `hostname -I` (all local IP addresses) |
| `ss` | Inspect active sockets and listening ports | `sudo ss -tlnp` (TCP, listening, numeric ports, process names) |
| `nc` | Netcat — test TCP/UDP port reachability | `nc -zv 192.168.1.50 22` (zero-I/O port scan) |
| `ping` | Test ICMP network connectivity to a host | `ping -c 4 8.8.8.8` |
| `curl` | Transfer data from/to URLs (APIs, health checks) | `curl -I http://localhost:8080` (fetch HTTP headers only) |
| `ufw` | Uncomplicated Firewall management | `sudo ufw allow 22/tcp`, `sudo ufw enable`, `sudo ufw status verbose` |
| `ssh` | Connect securely to a remote machine | `ssh devops@192.168.1.50`, `ssh -i ~/.ssh/custom_key user@host` |
| `ssh-keygen` | Generate SSH public/private authentication keys | `ssh-keygen -t ed25519 -C "devops-lab"` |
| `ssh-copy-id` | Install your public key in remote `authorized_keys` | `ssh-copy-id devops@192.168.1.50` |
| `scp` | Securely copy files over SSH | `scp user@host:~/remote.txt ./local.txt` (pull), `scp local.txt user@host:~/` (push) |

---

## 9. Archiving & Compression

| Command | Description | Common Usage / Flags |
| :--- | :--- | :--- |
| `tar` | Archive and compress files/directories | `tar -czvf backup.tar.gz /opt/devops_lab` (create gzip archive) |
| `tar` (extract) | Extract `.tar.gz` archives | `tar -xzvf backup.tar.gz -C /tmp/` (extract to `/tmp/`) |
| `zip` / `unzip` | Package and extract `.zip` archives | `zip -r logs.zip /var/log/app/`, `unzip logs.zip` |

---

## 10. Package Management (Debian / Ubuntu `apt`)

| Command | Description | Common Usage / Flags |
| :--- | :--- | :--- |
| `apt update` | Refresh local package repository index | `sudo apt update` |
| `apt upgrade` | Upgrade all installed packages | `sudo apt upgrade -y` |
| `apt install` | Install new packages | `sudo apt install -y openssh-server netcat-openbsd` |
| `apt remove` | Uninstall packages (keeps config files) | `sudo apt remove package_name` |
| `apt purge` | Uninstall packages and delete config files | `sudo apt purge package_name` |