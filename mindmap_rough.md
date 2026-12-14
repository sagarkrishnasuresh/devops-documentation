# Linux & DevOps Learning — Concept Mind Map

A consolidated, bullet-point revision map of the Linux and DevOps concepts studied so far. It separates practical lab learnings from broader roadmap topics that were discussed but not fully practiced.

## 1. DevOps: Big Picture
- DevOps connects development, delivery, operations, reliability, and automation.
- It is a culture/practice set as well as a toolchain—not simply “using tools.”
- Goals: repeatable releases, shared responsibility, faster feedback, reliable systems, reduced manual work.
- Linux is foundational because servers, cloud VMs, containers, CI runners, and automation often run Linux.
- Troubleshooting loop:
  - Identify symptom and scope.
  - Inspect process/service, logs, network, permissions, configuration, and resources.
  - Form a hypothesis and test it.
  - Fix the root cause; verify the result.
  - Avoid bypassing errors with unnecessary `sudo` or broad permissions.
- Learning habits:
  - Understand commands, flags, output, side effects, and risks.
  - Use a normal user for routine work; elevate only when needed.
  - Do not blindly copy destructive commands.
  - Distinguish learning-lab operations from production practices.

## 2. Linux Architecture & System Identity
- Linux kernel:
  - Core of the OS; manages CPU scheduling, processes, memory, devices, filesystems, and networking.
- User space:
  - Shells, utilities, libraries, applications, and services that use kernel interfaces/system calls.
- Distribution:
  - Packaged system containing kernel, user-space software, libraries, package manager, and configuration.
  - Learning environment: Ubuntu 24.04.3 LTS.
- Terminal vs shell:
  - Terminal is the input/output interface.
  - Shell (e.g. Bash) parses commands, expands variables, launches programs, and connects pipelines.
- System commands:
  - `whoami` — current user.
  - `id` — UID, GID, supplementary groups.
  - `hostname` — machine name.
  - `uname -a`, `uname -r` — system/kernel information.
  - `cat /etc/os-release` — distribution/version.
  - `echo $SHELL` — configured shell.
  - `echo $XDG_SESSION_TYPE`, `echo $DISPLAY`, `echo $WAYLAND_DISPLAY`, `echo $XDG_CURRENT_DESKTOP` — desktop-session environment clues.

## 3. Linux Filesystem & Directory Hierarchy
- Linux presents one directory tree rooted at `/`; other filesystems are mounted into it.
- Paths:
  - Absolute starts with `/`.
  - Relative starts from current working directory.
  - `.` current directory; `..` parent; `~` current user's home in shell expansion.
- Important locations:
  - `/` — root of directory tree.
  - `/home` — ordinary users' home directories.
  - `/root` — root account's home.
  - `/etc` — system/service configuration.
  - `/var` — changing data, logs, caches, spool data.
  - `/var/log` — many system/service logs.
  - `/usr` — installed user-space programs, libraries, shared resources.
  - `/usr/bin`, `/usr/sbin` — executable program locations.
  - `/usr/local` — locally installed software.
  - `/usr/local/bin` — locally installed command-line utilities.
  - `/opt` — optional/add-on application software.
  - `/srv` — data served by services, according to local convention.
  - `/tmp` — temporary files.
  - `/boot` — boot-related files.
  - `/dev` — device nodes.
  - `/proc` — virtual process/kernel information.
  - `/sys` — virtual kernel/device interface.
  - `/run` — runtime state, commonly recreated at boot.
  - `/mnt`, `/media` — common mount locations.
- Human-readable configuration:
  - Text config is inspectable, diffable, and editable.
  - Each service/program interprets its own config format; a file's presence does not mean every program reads it.
- Filesystem, disk, partition, mount:
  - Disk/block device stores data.
  - Partition divides a device.
  - Filesystem organizes files and metadata.
  - Mount attaches a filesystem to the directory tree.
- Filesystem types discussed:
  - `ext4`, `XFS`, `Btrfs` (Linux options with different features/design).
  - `NTFS`, `FAT32` (common for interoperability/removable storage).
- Commands:
  - `pwd`, `cd`, `ls`, `ls -l`, `ls -la`
  - `stat <path>` — metadata.
  - `namei -l <path>` — permissions along path components.
  - `df -h` — mounted filesystem capacity.
  - `lsblk` — block devices/partitions.
  - `find <path> -name <pattern>` — find by name.
  - `file <path>` — identify file type.
  - `du -sh <path>` — estimate directory/file disk use.

## 4. Boot Process & Startup
- High-level boot:
  - BIOS/UEFI firmware initializes hardware and chooses boot device.
  - Bootloader (often GRUB) loads kernel and initramfs.
  - Kernel initializes core systems/devices and prepares/mounts root filesystem.
  - First user-space process (commonly `systemd`) starts and manages services/targets.
  - Services and login/desktop session start.
- A machine can boot while an individual service is failed.
- “Active” means currently running; “enabled” means configured for boot-time activation.
- Commands:
  - `systemctl status <service>`
  - `systemctl is-active <service>`
  - `systemctl is-enabled <service>`
  - `journalctl -b` — current boot logs.
  - `journalctl -u <service>` — service logs.
  - `dmesg` — kernel messages.

## 5. CLI Fundamentals & Command Composition
- Command pattern: `command [options] [arguments]`.
- Options/flags modify behavior; arguments identify targets.
- Shell built-ins differ from external executables.
- Variables/environment:
  - `$HOME`, `$PATH`, `$SHELL` etc. supply values to shell/programs.
  - `PATH` lists directories searched for commands.
  - `printenv`, `echo "$PATH"` inspect environment.
- Quoting:
  - Single quotes generally preserve literal text.
  - Double quotes allow selected expansions.
  - Quote paths with spaces and protect text from shell interpretation.
- Composition:
  - `|` — pipe stdout into next command's stdin.
  - `>` — create/overwrite output file.
  - `>>` — append to file.
  - `<` — redirect file to stdin.
  - `2>` — redirect stderr.
  - `2>&1` — redirect stderr to current stdout destination.
  - `&&` — run next command only if previous succeeds.
  - `;` — run commands sequentially regardless of prior success.
  - `\` at line end — continue command on next line.
- Help/utilities:
  - `man <command>`, `<command> --help`
  - `history`, `clear`, `echo`, `printf`
  - `which <command>` / `command -v <command>`
  - `sudo <command>` — elevated execution when authorized.

## 6. Users, Groups & Identity
- Linux identity:
  - Username is human-readable; UID identifies user numerically.
  - GID identifies group numerically.
  - User has a primary group and may have supplementary groups.
- Account files:
  - `/etc/passwd` — account identity/metadata, not ordinary password hashes.
  - `/etc/shadow` — password hashes and aging data, restricted.
  - `/etc/group` — group records/membership.
  - NSS can resolve accounts from multiple sources; `getent` uses configured lookup services.
- Prefer `getent` for account/group lookups:
  - `getent passwd <user>`
  - `getent group <group>`
- Identity commands:
  - `id <user>`, `whoami`, `who`, `groups <user>`
- Account/group management:
  - `sudo adduser <user>` — Ubuntu interactive creation.
  - `sudo useradd -m -s /bin/bash <user>` — explicit home/shell creation.
  - `sudo passwd <user>` — set password.
  - `sudo groupadd <group>` — create group.
  - `sudo usermod -aG <group> <user>` — append supplementary group.
  - `sudo userdel <user>` — remove account; `-r` also removes home/mail data, so use carefully.
- `-aG` matters:
  - `-G` sets supplementary groups; without `-a`, existing supplementary memberships may be replaced.
  - `-aG` appends group membership.
  - A fresh login/session may be needed for changed group membership to take effect.
- Account lifecycle: create → authenticate → assign group/privileges → verify → maintain/remove when no longer needed.

## 7. Permissions, Ownership & Least Privilege
- Permission classes:
  - `u` owner, `g` group, `o` others.
- Bits:
  - `r` read, `w` write, `x` execute.
  - For directories: `r` list names, `w` create/delete/rename entries (usually combined with `x`), `x` traverse/search.
- Numeric mode:
  - `4` read, `2` write, `1` execute.
  - `7` = `rwx`, `6` = `rw-`, `5` = `r-x`, `0` = none.
  - `770` owner/group `rwx`, others none.
  - `660` owner/group `rw-`, others none.
  - `755` owner `rwx`, group/others `r-x`.
  - `750` owner `rwx`, group `r-x`, others none.
  - `700` owner-only access.
- File vs directory:
  - File read/write/execute applies to contents/modification/execution.
  - Directory execute is needed to traverse/access entries by name.
  - Parent directory permissions can block access even if target file permissions look correct.
- Commands:
  - `ls -l`, `stat`, `chmod`, `chown`, `chgrp`, `namei -l`
  - `sudo chown -R user:group directory` — recursive ownership change; inspect target carefully.
- Least privilege:
  - Grant only required access.
  - `chmod 777` strictly banned in the lab; it grants everyone read/write/execute and is not a proper permission fix.
  - Use deliberate owner/group assignments and narrow modes.
- Setgid directory:
  - Group setgid on a directory commonly makes new entries inherit the directory group.
  - Useful for shared project folders; does not alone guarantee all new files are group-writable.
- Lab permission model:
  - `/opt/devops_lab` owner/group `devops:project_team`, mode `770`.
  - `app_status.txt` owner/group `devops:project_team`, mode `660`.
  - `developer` and `devops` belong to `project_team`; `tester` is excluded to test access denial.

## 8. Sudo & Privilege Management
- Sudo lets authorized users execute commands as another identity, usually root.
- Use for administrative actions—not as a blanket fix for permission errors.
- `/etc/sudoers` and `/etc/sudoers.d/` define policy.
- Always edit/validate with `visudo` or `visudo -f`; never edit sudoers directly using `vi`/`nano`.
- Commands:
  - `sudo -l` — current user's sudo permissions.
  - `sudo -l -U <user>` — inspect another user's rules where authorized.
  - `sudo visudo`
  - `sudo visudo -f /etc/sudoers.d/<file>`
- Lab:
  - `devops` in Ubuntu `sudo` group.
  - `developer` allowed only the intended `/usr/bin/systemctl status ssh` command through sudo.
  - `tester` has no sudo privilege.
  - Test both allowed and disallowed commands.

## 9. Text Processing, Logs & Pipes
- Why:
  - Logs/configs are often text; filtering/extracting/counting helps operational debugging and automation.
- Commands:
  - `grep <pattern> <file>` — matching lines.
  - `grep -i` — case-insensitive.
  - `grep -E` — extended regex.
  - `grep -v` — nonmatching lines.
  - `wc -l`, `wc -w`, `wc -c` — line/word/byte counts.
  - `sed -n '1,3p' <file>` — print selected lines.
  - `sed '/pattern/d' <file>` — omit matching lines from output.
  - `sed -i 's/old/new/g' <file>` — edit in place.
  - `sed -i.bak 's/old/new/g' <file>` — edit and create backup.
  - `awk '{print $1}' <file>` — first whitespace-separated field.
  - `tee <file>` — write stdin to file and stdout.
  - Supporting tools: `sort`, `uniq`, `cut`, `head`, `tail`.
- Lab exercises:
  - Find `ERROR` lines in `app_status.txt`.
  - Save filtered lines using `>`.
  - Count account matches with `wc`.
  - Use `&&` to conditionally chain commands.
  - Use `sed` for selected lines, deletion/filtering, replacement, and backups.
  - Use `awk` to extract a field.
- Distinctions:
  - `>` overwrites; `>>` appends.
  - `sed` without `-i` generally prints transformed output; `-i` changes file.
  - Make backup/temporary copy before destructive text edits.

## 10. Processes, Services, Resources & Logs
- Process:
  - Running program with PID, user identity, execution state, and resource usage.
- Service/daemon:
  - Program intended to provide ongoing system/application functionality.
- Commands introduced in roadmap:
  - `ps aux` — process snapshot.
  - `top` / `htop` — live process/resource view.
  - `pgrep <name>` — process IDs by name.
  - `kill <PID>` — send signal, commonly SIGTERM by default.
  - `kill -9 <PID>` — SIGKILL; force termination only if normal termination fails.
  - `jobs`, `fg`, `bg` — shell job control.
  - `free -h` — memory summary.
  - `uptime` — uptime/load averages.
- Signals:
  - Signal requests or forces process behavior.
  - Prefer graceful termination and service-manager controls; identify target before sending signals.
- systemd:
  - Common Linux init/service manager; manages boot targets and services.
  - `systemctl status/start/stop/restart/enable/disable`
  - `systemctl enable --now <service>` — enable at boot and start now.
- APT/dpkg:
  - `sudo apt update` refreshes package index metadata; it does not itself upgrade packages.
  - `sudo apt install <package>`, `sudo apt upgrade`
  - `sudo apt remove <package>`, `sudo apt purge <package>`
  - `dpkg -l <package>` — package status.
  - Review package changes before confirming.
- Logs:
  - `journalctl -u <service>`, `journalctl -b`, `journalctl -p err`
  - `/var/log` contains many traditional/application logs.
  - `dmesg` shows kernel messages.

## 11. Networking Fundamentals
- Concepts discussed in roadmap:
  - IP address identifies a network interface/address.
  - LAN address is used for local network communication and may change with DHCP.
  - Port identifies a service endpoint.
  - TCP is connection-oriented; UDP is connectionless.
  - DNS resolves names to addresses.
  - Routing directs packets between networks.
  - Firewall rules permit/deny traffic.
  - Listening socket means a program is waiting for connections on an address/port.
- Commands:
  - `hostname -I` — IP addresses.
  - `ip -br addr` — concise interfaces/addresses.
  - `ip route` — routing table.
  - `ping -c 4 <host>` — ICMP reachability test; blocked ping does not prove TCP is unavailable.
  - `ss -tlnp` — listening TCP sockets; process info may require privileges.
  - `nc -zv <host> <port>` — test TCP port reachability.
  - `sudo ufw allow 22/tcp`, `sudo ufw status verbose`, `sudo ufw enable`.
- UFW/SSH safety:
  - Add the required SSH allow rule before enabling firewall to avoid remote lockout.
  - Confirm address, listener, firewall rule, and TCP reachability separately; they test different layers.

## 12. SSH, Keys & Remote Access
- SSH:
  - Encrypted remote login/command execution.
  - OpenSSH server commonly listens on TCP port 22.
  - `openssh-server` provides server-side functionality.
  - `sudo systemctl enable --now ssh` starts and enables service.
  - `ssh <remote_user>@<remote_ip>` uses the account on the destination machine—not necessarily the local username.
- Host authenticity:
  - First connection may show a host fingerprint prompt.
  - Verify fingerprint through a trusted channel when possible.
  - Accepted keys stored in `~/.ssh/known_hosts`.
  - Investigate unexpected fingerprint changes; do not blindly accept.
- SSH key pair:
  - Private key stays on client and must not be shared.
  - Public key goes to the intended remote account's `authorized_keys`.
  - `ssh-keygen -t ed25519 -C "devops-lab"` creates key pair.
  - Default files: `~/.ssh/id_ed25519` (private), `~/.ssh/id_ed25519.pub` (public).
  - `ssh-copy-id <user>@<ip>` installs public key.
  - `ssh <user>@<ip>` tests login; `ssh -v <user>@<ip>` helps debug.
- Permissions:
  - `~/.ssh` commonly mode `700`.
  - `authorized_keys` commonly mode `600`.
  - Ownership and home-directory access must be correct.
- Two-way partner setup:
  - Albert's local user: `albertsebastiank`.
  - Fayiz's local user: `mohammedfayizt`.
  - Remote account `fayiz` on Albert's laptop for Fayiz.
  - Remote account `albert` on Fayiz's laptop for Albert.
  - Fayiz's public key belongs in remote `/home/fayiz/.ssh/authorized_keys` on Albert's laptop.
  - Albert's public key belongs in remote `/home/albert/.ssh/authorized_keys` on Fayiz's laptop.
  - Each private key remains on its creator's own laptop.
- SSH troubleshooting:
  - `ssh-copy-id` may connect but fail if remote home directory is inaccessible.
  - Errors like `Could not chdir to home directory`, `.bashrc: Permission denied`, or `mkdir .ssh: Permission denied` point toward remote home-directory ownership/permissions.
  - Inspect with `getent passwd <user>`, `ls -ld /home /home/<user>`, `sudo ls -la /home/<user>`, `namei -l /home/<user>`.
  - Fix the underlying issue; never use `chmod 777` as a workaround.

## 13. Remote File Operations & SCP
- Workflow:
  - SSH to peer; verify `whoami`, `hostname`, `pwd`.
  - Run remote commands; exit to local shell.
  - Use SCP to transfer files over SSH.
- Commands:
  - `ssh <user>@<ip>` — remote shell.
  - `ssh <user>@<ip> 'command'` — one remote command.
  - `scp <user>@<ip>:<remote_path> <local_path>` — remote to local.
  - `scp <local_path> <user>@<ip>:<remote_path>` — local to remote.
  - `exit` — close remote session.
  - `cp <source> <destination>` — copy file.
  - `date` — current date/time.
  - `date >> ~/peer_copy.txt` — append timestamp.
  - `cat <file>`, `tail -n 3 <file>` — inspect content.
  - `sha256sum <file>` — checksum comparison.
- Task 4 file flow:
  - Source: `/opt/devops_lab/app_status.txt` on partner machine.
  - Remote copy: `~/peer_copy.txt`.
  - Append timestamp with `date >> ~/peer_copy.txt`.
  - Pull to local home: `scp <partner_user>@<partner_ip>:~/peer_copy.txt ~/`.
  - Verify original log lines remain and timestamp is last.

## 14. Shell Scripting & Automation
- Scripts combine commands into repeatable workflows and reduce manual inconsistency.
- Essentials:
  - Shebang selects interpreter, e.g. `#!/usr/bin/env bash` or `#!/usr/bin/env python3`.
  - Script body contains instructions.
  - Execute bit allows direct execution when interpreter/permissions are correct.
  - Next concepts: variables, arguments, exit status, conditionals, loops, functions, quoting.
- Concepts/commands used:
  - Here-document `<<'EOF'` passes multiline content to a command.
  - `tee` writes supplied content to a file.
  - `chmod +x <script>` adds execute permission.
  - `install -o <owner> -g <group> -m <mode> <src> <dest>` copies and sets owner/group/mode.
  - Exit status: `0` commonly means success; nonzero commonly indicates failure.
  - `&&` is useful for fail-fast command chains.
- DevOps connection:
  - Manual user/group/directory/service setup can later become Bash automation or Ansible configuration.
  - Repeatable setup is a step toward configuration management and Infrastructure as Code.

## 15. Practical Labs Completed / Covered

### Task 1 — Users, Groups, Sudo & Permissions
- Create `tester`, `developer`, `devops`.
- Give `devops` sudo; restrict `developer` to a specific sudo command; keep `tester` unprivileged.
- Create `project_team`; add intended members.
- Create `/opt/devops_lab/app_status.txt`.
- Set directory owner/group `devops:project_team`, mode `770`.
- Set file owner/group `devops:project_team`, mode `660`.
- Verify access and denial by user/group.

### Task 2 — Text Filtering & Shell Composition
- Use `getent`, `grep`, `wc`, pipes, redirection, `&&`, `sed`, and `awk`.
- Search error lines, save output, count matches, select/delete lines, replace text, back up files, extract fields.

### Task 3 — Executable Python Script
- Create `hello.py` with shebang.
- Print greeting, current username, hostname.
- Run through Python and direct execution.
- Install under `/usr/local/bin` with controlled ownership and mode.
- Confirm `tester` can execute but cannot modify it.

### Task 4 — Peer SSH, Port Verification, UFW & SCP
- Install OpenSSH server; enable/start SSH.
- Check active/enabled state and TCP port 22 listener.
- Configure UFW allow rule and verify peer TCP reachability.
- Create partner account and add it to `project_team`.
- Generate Ed25519 keys and install public keys.
- SSH remotely, copy log, append timestamp, SCP result back.
- Diagnose remote home-directory permission issue encountered during `ssh-copy-id`.

## 16. Troubleshooting Mindset / Diagnostic Checklist
- Permission denied:
  - `whoami`, `id`
  - `ls -ld`, `namei -l`
  - `ls -l`, `stat`
  - `id <user>`, `getent group <group>`
  - Consider whether new login/session is needed after group change.
  - Fix specific cause; don't default to sudo or `777`.
- Service failure:
  - `systemctl status <service>`
  - `systemctl is-active`, `systemctl is-enabled`
  - `journalctl -u <service>`
  - Inspect config, dependencies, and port conflicts.
- Network/port failure:
  - `ip -br addr`, `ip route`
  - `ss -tlnp`
  - `ufw status verbose`
  - `nc -zv <host> <port>`
  - Ping may be blocked while TCP still works.
- SSH failure:
  - Verify server, service, listener, IP, remote username.
  - Inspect remote home, `.ssh`, and `authorized_keys` permissions/ownership.
  - Use `ssh -v` for details.
  - Never copy private keys to the peer.
- Command failure:
  - Read exact error.
  - Identify which host and account ran it.
  - Classify cause: syntax, package, path, permission, service, network, or configuration.
  - Inspect, make one deliberate change, then verify.

## 17. Command Index
- Identity/system: `whoami`, `id`, `who`, `hostname`, `uname`, `cat /etc/os-release`
- Filesystem: `pwd`, `cd`, `ls`, `stat`, `namei`, `df`, `lsblk`, `find`, `du`, `file`
- Users/groups: `getent`, `adduser`, `useradd`, `passwd`, `usermod`, `groupadd`, `userdel`, `groups`
- Permissions: `chmod`, `chown`, `chgrp`
- Sudo: `sudo`, `sudo -l`, `visudo`
- Text: `grep`, `wc`, `sed`, `awk`, `tee`, `head`, `tail`, `sort`, `uniq`, `cut`
- Services/packages/logs: `systemctl`, `journalctl`, `apt`, `dpkg`, `dmesg`
- Processes/resources: `ps`, `top`, `pgrep`, `kill`, `jobs`, `fg`, `bg`, `free`, `uptime`
- Network/SSH: `ip`, `ping`, `ss`, `nc`, `ufw`, `ssh`, `ssh-keygen`, `ssh-copy-id`, `scp`
- Script/file integrity: `chmod`, `install`, `date`, `sha256sum`

## 18. How the Concepts Connect
- Filesystem + paths + mounts → where configuration, logs, applications, user data, and storage live.
- Users + groups + permissions + sudo → who can read, modify, execute, or administer.
- Processes + services + systemd + logs → how programs run, start, fail, and get diagnosed.
- IP + ports + listeners + firewall + SSH → how services become reachable and remote access is secured.
- SSH keys + remote accounts + SCP → client identity, server authorization, and secure file transfer.
- Text processing + pipes + shell scripts → inspection and administration become repeatable workflows.
- Labs + troubleshooting → verify state, read errors, fix root causes, and validate results.

## 19. Broader DevOps Roadmap Discussed — Not All Practiced Yet
- Networking deeper: DNS, TCP/UDP, HTTP/HTTPS, subnets, routing, sockets, firewall design.
- Linux internals: inodes, hard/symbolic links, file descriptors, `/proc`, `/sys`, signals, resource limits, CPU/memory/storage performance.
- Automation: Bash scripting, cron, Ansible, configuration management.
- Containers: Docker images, containers, Dockerfiles, ports, volumes, networks, Compose.
- Delivery: Git workflows, CI/CD, GitHub Actions, build/test/deploy automation.
- Cloud/IaC: AWS fundamentals, Terraform, Infrastructure as Code.
- Orchestration/reliability: Kubernetes, monitoring, Prometheus, Grafana, logging, deployment, rollback, troubleshooting.
- These are roadmap topics, not claims that every subject has already been completed in the hands-on labs.