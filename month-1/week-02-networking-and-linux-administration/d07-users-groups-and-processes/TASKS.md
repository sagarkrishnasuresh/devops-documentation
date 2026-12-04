# Tasks — d07 Users, Groups & Process Management

| | |
| --- | --- |
| Lesson | [README.md](README.md) |
| Lab | 01 — Users, permissions, scripts, and SSH |
| Part | A of D |

Lab 01 is one exercise taught across four lessons. Do the parts in this order.

| Order | Session | File | What you do |
| --- | --- | --- | --- |
| 1 | d07 | Users, groups, sudo | Create tester, developer, devops, and `project_team` |
| 2 | d04 | Permissions and text | Directory, modes, `grep` / `sed` / `awk`, executable `hello.py` |
| 3 | d06 | Ports and firewall | Prove port 22 is listening and allowed before UFW is enabled |
| 4 | d08 | Services and SSH | Key login, `scp`, then delete tester |

Ground rules for every part:

- `chmod 777` is banned. Use the mode named in the step.
- Never edit `/etc/sudoers` with `vi` or `nano`. Use `visudo` or `visudo -f`.
- Prefer `getent` over reading `/etc/passwd` or `/etc/group` directly.
- On a permission or SSH error, read the message and fix the cause. Do not bypass it with a root shell.
- Do not delete `developer` or `devops`. Only Part D deletes `tester`, and only as the last step.


## Part A — Users, groups, and one sudo command

Do this part before the permission checks on d04. Those checks need these accounts.

### A1. Create the three users

- Create `tester`, `developer`, and `devops`.
- Each account has a home directory and `/bin/bash` as its shell.
- Set a password you can type for each account.

```bash
sudo useradd -m -s /bin/bash tester
sudo useradd -m -s /bin/bash developer
sudo useradd -m -s /bin/bash devops
sudo passwd tester
sudo passwd developer
sudo passwd devops
```

### A2. sudo for devops only

- Confirm the group name on this distro. Debian and Ubuntu use `sudo`. RHEL and Fedora often use `wheel`. Read the rule with `visudo` before you rely on the name.
- Add only `devops` to that group.

```bash
sudo visudo
getent group sudo || getent group wheel
sudo usermod -aG sudo devops
```

Use `wheel` instead of `sudo` if that is the group named in the sudoers rule.

### A3. One command for developer

developer does not join the sudo group.

- Resolve the systemctl path with `command -v systemctl`.
- Create a drop-in with `visudo -f`, not with another editor.
- Allow `developer` to run only `systemctl status ssh` as root.

```bash
command -v systemctl
sudo visudo -f /etc/sudoers.d/developer-ssh-status
```

Use this line, with the path you just resolved:

```sudoers
developer ALL=(root) /usr/bin/systemctl status ssh
```

`visudo` will reject a file that is not mode `0440` or that has a syntax error. Do not force it.

- `sudo -l -U developer` shows that one command.
- `sudo -l -U devops` shows broader sudo access.
- `id developer` does not list the sudo group. `id devops` does.

### A4. project_team

- Create `project_team`.
- Add `developer` and `devops`.
- Leave `tester` out.

```bash
sudo groupadd project_team
sudo usermod -aG project_team developer
sudo usermod -aG project_team devops
getent group project_team
```

### A5. Count the three accounts

- One pipeline of `getent`, `grep`, and `wc` prints `3`.

```bash
getent passwd | grep -E '^(tester|developer|devops):' | wc -l
```

### A6. Process drill (this session's title, not part of the shared lab state)

- Start `sleep 300` as your own user, find the pid with `ps`, and stop it with `SIGTERM`.
- Do not run this drill as tester.

## Expected outcome

`devops` can use sudo. `developer` can sudo only `systemctl status ssh`. `project_team` contains developer and devops, not tester. The piped `getent` command prints 3. tester still exists. Deletion is Part D on d08.

## Notes

<!-- Commands you had to change for this distro. -->
