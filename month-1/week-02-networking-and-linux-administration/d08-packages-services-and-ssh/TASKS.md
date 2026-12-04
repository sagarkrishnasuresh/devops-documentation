# Tasks — d08 Package Managers, Services & SSH

| | |
| --- | --- |
| Lesson | [README.md](README.md) |
| Lab | 01 — Users, permissions, scripts, and SSH |
| Part | D of D |
| Depends on | Parts A, B, and C |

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


## Part D — Package, service, key login, copy, cleanup

Work in pairs. Each of you does these steps on your own machine and against your partner's machine.

### D1. Install and enable SSH

- Read the distro, then install the SSH server if it is missing.
- The service is active and enabled for the next boot.

```bash
cat /etc/os-release
systemctl is-active ssh || systemctl is-active sshd
systemctl is-enabled ssh || systemctl is-enabled sshd
sudo systemctl enable --now ssh
```

On Debian and Ubuntu the package is `openssh-server` and the unit is often `ssh`. On Fedora and RHEL the unit is often `sshd`. Use the name `systemctl` actually has.

```bash
sudo apt update && sudo apt install -y openssh-server
```

Use `sudo dnf install -y openssh-server` when the distro is in the Fedora family.

- `systemctl status ssh` shows `active (running)` and `enabled`.
- If Part C was skipped, do it now, including the UFW allow rule before enable.

### D2. Partner account

- On your machine, create an account for your partner and add it to `project_team`.
- Your partner does the same for you.
- Do not add the partner account to the sudo group.

```bash
sudo useradd -m -s /bin/bash PARTNER
sudo passwd PARTNER
sudo usermod -aG project_team PARTNER
```

### D3. Key login

- On your machine, as your user, create an ed25519 key if you do not already have one.
- Install the public key in the partner account on the partner machine.
- `~/.ssh` is mode `700`. `authorized_keys` is mode `600`. Both are owned by the partner account.
- `ssh PARTNER@PARTNER_IP` opens a shell and does not ask for a password.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N ""
ssh-copy-id PARTNER@PARTNER_IP
```

If `ssh-copy-id` is unavailable, append the public key to `authorized_keys` on the remote account and set the two modes above. A password prompt on the next login means the file mode or the key path is wrong. Fix that. Do not switch the daemon to `PermitEmptyPasswords`.

### D4. Append and copy back

- SSH to the partner machine.
- Copy their `/opt/devops_lab/app_status.txt` to the partner account's home as `peer_copy.txt` if you are placing it for them, or follow the pair split below.

Do this while logged into the partner machine as the account they created for you:

- Copy `/opt/devops_lab/app_status.txt` to your home on that machine as `peer_copy.txt`. Your account is in `project_team`, so the `660` file is readable. tester would fail this. You are not tester.
- Append a timestamp. Do not overwrite the file.

```bash
cp /opt/devops_lab/app_status.txt ~/peer_copy.txt
date >> ~/peer_copy.txt
```

- Log out.
- From your own machine, pull that file back with `scp`.

```bash
scp PARTNER@PARTNER_IP:peer_copy.txt ~/peer_copy.txt
```

The local `~/peer_copy.txt` contains the original log lines and a timestamp line at the end.

### D5. Cleanup — last

Do this only after `~/peer_copy.txt` is on your own machine.

- Delete `tester` and the home directory.
- Leave `developer`, `devops`, the partner account, and `/opt/devops_lab` in place. Week 4 and the Ansible week automate this setup.

```bash
sudo userdel -r tester
getent passwd tester
test ! -d /home/tester && echo "tester home removed"
```

`getent` prints nothing.

## Expected outcome

SSH is active and enabled. Port 22 is listening and allowed. Your partner reaches it and logs in with a key, without a password. `~/peer_copy.txt` on your machine has the original lines plus a timestamp. `getent passwd tester` prints nothing and `/home/tester` is gone.

## Notes

<!-- Partner address, unit name (ssh or sshd), and the cleanup check output. -->
