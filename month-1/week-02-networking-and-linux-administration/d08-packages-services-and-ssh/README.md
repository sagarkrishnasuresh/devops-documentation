# d08 — Package Managers, Services & SSH

| | |
| --- | --- |
| Session | 8 of 48 |
| Month | Month 1 |
| Week | Week 2 — Networking & Linux Administration |
| Day | 4 of 4 |
| Length | 1 hour |
| Video channel | NetworkChuck |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d07 Users, Groups & Process Management](../d07-users-groups-and-processes/README.md) · [Next: d09 Git Fundamentals: Init, Commit, Status, Diff](../../week-03-git-and-github/d09-git-init-commit-status-diff/README.md)

## Purpose

This hour installs what the host is missing, registers it with systemd, and opens a key-based SSH session to a partner. Lab 01 ends here: copy the status file across, bring it back with `scp`, then delete only the tester account.

## Outcomes

- Install a package with the distro package manager and show that the binary is on `PATH`.
- Tell whether `ssh` is installed, running, and enabled for the next boot.
- Log in to a partner host with a key, with no password prompt.
- Copy a file out and back without destroying the source, then remove tester and prove the home is gone.

## Study

### Packages

Debian and Ubuntu use `apt`: `sudo apt update` then `sudo apt install openssh-server`. Fedora and RHEL use `dnf`. Read `/etc/os-release` before you paste a command. The package that owns a file is `dpkg -S` or `rpm -qf`.

### systemd

`systemctl is-active ssh` and `systemctl is-enabled ssh` answer the lab's first question. `enable --now` starts the unit and hooks it to boot. `systemctl cat ssh` shows `ExecStart`. Logs for a failure are `journalctl -u ssh -n 50 --no-pager`.

### Keys

`ssh-keygen -t ed25519` creates a key pair. The public key goes in the partner account's `~/.ssh/authorized_keys`. That directory is mode `700` and the file is mode `600`, owned by the account. A world-readable `authorized_keys` is ignored by sshd. This is passwordless login for the pair exercise, on accounts you both created.

### Copy and cleanup

`scp` copies the file you already appended to. Cleanup is `sudo userdel -r tester` and it is last. `getent passwd tester` must print nothing and `/home/tester` must be gone. developer and devops stay; later scripting weeks automate this same lab.

## This hour

1. Check `ssh` active and enabled. Install and enable it if either answer is no.
2. Finish the port and UFW checks from d06 if they are still open.
3. Run Lab 01 Part D with your partner: account, key, append, `scp`.
4. Run the cleanup step only after `~/peer_copy.txt` is back on your machine.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What is the difference between a package being installed and a service being enabled?
2. Why does sshd ignore an `authorized_keys` file that other users can write?
3. What does `scp` do that the SSH append step does not?
4. Which account is deleted at the end, and which two must remain?

## Resources

- [OpenSSH manual](https://man.openbsd.org/ssh)
- [systemd](https://www.freedesktop.org/software/systemd/man/systemctl.html)
- Channel: NetworkChuck

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).

Lab 01 Part D and the final cleanup are this session.
