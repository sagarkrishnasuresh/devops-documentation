# Tasks — d04 File Permissions, Ownership & Text Editors

| | |
| --- | --- |
| Lesson | [README.md](README.md) |
| Lab | 01 — Users, permissions, scripts, and SSH |
| Part | B of D |
| Depends on | [d07 Part A](../../week-02-networking-and-linux-administration/d07-users-groups-and-processes/TASKS.md) |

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


## Part B — Directory, modes, text tools, executable script

Start this part after Part A. tester, developer, and devops must already exist.

### B1. Lab directory and status file

- Create `/opt/devops_lab` and `/opt/devops_lab/app_status.txt`.
- Put these six lines in the file.

```text
2026-12-04T09:00:00 INFO service started
2026-12-04T09:01:00 ERROR database timeout
2026-12-04T09:02:00 SUCCESS health check passed
2026-12-04T09:03:00 INFO request accepted
2026-12-04T09:04:00 ERROR disk threshold
2026-12-04T09:05:00 SUCCESS backup finished
```

### B2. Owner and mode

The outcome to test is: devops has full control, members of `project_team` can read and write, tester cannot.

- Owner `devops`, group `project_team`, on the directory and the file.
- Directory mode `2770` (`rwxrws---`). The setgid bit keeps files created in the directory in `project_team`.
- File mode `660` (`rw-rw----`).

```bash
sudo chown -R devops:project_team /opt/devops_lab
sudo chmod 2770 /opt/devops_lab
sudo chmod 660 /opt/devops_lab/app_status.txt
```

- As developer, read and append one line, then leave the file as the six lines plus anything you immediately revert. The mode test is enough if you revert.
- As tester, `cat /opt/devops_lab/app_status.txt` fails with Permission denied.
- As tester, `sudo -n true` fails. tester has no sudo.

### B3. Filter and edit

- Write the `ERROR` lines, case-insensitive, to `/opt/devops_lab/errors.log`.

```bash
grep -i error /opt/devops_lab/app_status.txt > /opt/devops_lab/errors.log
sudo chown devops:project_team /opt/devops_lab/errors.log
sudo chmod 660 /opt/devops_lab/errors.log
```

- Chain a check and a message. The message prints only if the file is readable.

```bash
test -r /opt/devops_lab/errors.log && echo "Error log verified"
```

- Replace `ERROR` with `CRITICAL` in place, and keep a `.bak` file. Do not open an editor.

```bash
sed -i.bak 's/ERROR/CRITICAL/g' /opt/devops_lab/errors.log
```

- Print lines 1 to 3 of `app_status.txt` with `sed`.
- Copy `app_status.txt` to a file in `/tmp` and delete `INFO` lines on that copy only. `app_status.txt` stays complete.
- Print column 1 of `app_status.txt` with `awk`.

```bash
sed -n '1,3p' /opt/devops_lab/app_status.txt
awk '{print $1}' /opt/devops_lab/app_status.txt
```

### B4. Executable Python script

- Create `/opt/devops_lab/hello.py` with a Python 3 shebang. It prints `Hello from DevOps Lab!` and the current user or the hostname.
- Run `./hello.py` before it is executable and record the error.
- Set owner `devops:project_team` and mode `750` so owner can edit and run it, the group can run it, and others cannot read it.
- Run `./hello.py` as devops. Do not prefix `python3`.

```bash
sudo tee /opt/devops_lab/hello.py >/dev/null <<'EOF'
#!/usr/bin/env python3
import getpass
import socket
print(f"Hello from DevOps Lab! user={getpass.getuser()} host={socket.gethostname()}")
EOF
sudo chown devops:project_team /opt/devops_lab/hello.py
sudo chmod 750 /opt/devops_lab/hello.py
sudo -u devops /opt/devops_lab/hello.py
```

- Copy that script to `/usr/local/bin/hello.py` with mode `755`, owned by `root:root`.
- As tester, from `/tmp`, run `/usr/local/bin/hello.py`. It runs.
- As tester, from `/tmp`, append to `/usr/local/bin/hello.py`. It fails with Permission denied.

```bash
sudo cp /opt/devops_lab/hello.py /usr/local/bin/hello.py
sudo chown root:root /usr/local/bin/hello.py
sudo chmod 755 /usr/local/bin/hello.py
sudo -u tester bash -lc 'cd /tmp && /usr/local/bin/hello.py'
sudo -u tester bash -lc 'cd /tmp && echo >> /usr/local/bin/hello.py'
```

The second command must fail.

## Expected outcome

tester cannot read `app_status.txt`. developer can. `errors.log` contains `CRITICAL`. `errors.log.bak` still contains `ERROR`. `app_status.txt` is unchanged by the sed and awk drills. `hello.py` runs without typing `python3`. tester can execute `/usr/local/bin/hello.py` and cannot edit it.

## Notes

<!-- Permission denied text you actually saw, before the fix. -->
