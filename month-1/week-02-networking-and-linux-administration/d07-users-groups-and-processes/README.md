# d07 — Users, Groups & Process Management

| | |
| --- | --- |
| Session | 7 of 48 |
| Month | Month 1 |
| Week | Week 2 — Networking & Linux Administration |
| Day | 3 of 4 |
| Length | 1 hour |
| Video channel | freeCodeCamp.org |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d06 HTTP/HTTPS, Ports & Protocols](../d06-http-ports-and-protocols/README.md) · [Next: d08 Package Managers, Services & SSH](../d08-packages-services-and-ssh/README.md)

## Purpose

Processes run as users, and files are owned by users and groups. This hour creates the three Lab 01 accounts, the `project_team` group, and the single sudo exception for developer. It also covers how you find and stop a process, because the session title includes process management and later services are processes with a unit wrapped around them.

## Outcomes

- Create a user with a home directory and bash, and inspect the account with `getent` rather than by opening `/etc/passwd`.
- Put devops in the sudo group and give developer exactly one sudo command through a `sudoers.d` drop-in edited with `visudo`.
- Add developer and devops to `project_team` and leave tester out.
- Find a process by user and stop it with `SIGTERM`.

## Study

### Accounts

`useradd -m -s /bin/bash NAME` creates the user, the home, and the shell. `getent passwd NAME` prints the record the system will actually use. The fields you need are name, uid, gid, home, and shell. Lab 01's three names are `tester`, `developer`, and `devops`.

### sudo

Membership of the `sudo` group, or `wheel` on some distros, is what `devops` gets. developer does not join that group. developer gets one line in `/etc/sudoers.d/`, written only with `visudo -f`. A syntax error in a hand-edited sudoers file can lock out admin commands. The drop-in must be mode `0440`.

### Groups and the lab split

`groupadd project_team` and `usermod -aG project_team developer` then the same for devops. `-a` appends. Without `-a`, you can remove the user from other groups. tester stays out so the permission test on d04 has a real 'other' user.

### Processes

A process has a pid, a user, and a state. `ps -u devops` lists that user's processes. `kill PID` sends `SIGTERM`. `kill -9` is for a process that ignored the request. Lab 01 does not ask you to kill a service; d08 manages `ssh` through systemd.

## This hour

1. Run Lab 01 Part A in this folder's TASKS.md before the permission outcome on d04.
2. Confirm `id devops` shows the sudo group and `id developer` does not.
3. Confirm `getent group project_team` lists developer and devops only.
4. Start `sleep 300` as your own user, find it with `ps`, and stop it with `SIGTERM`. Do not use tester for this drill.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. Why does the lab say `getent` rather than `cat /etc/passwd`?
2. What does `usermod -aG` preserve that `usermod -G` can wipe?
3. Why is developer not a member of `sudo`?
4. Which signal asks a process to exit, and which one cannot be handled?

## Resources

- [`useradd` manual](https://man7.org/linux/man-pages/man8/useradd.8.html)
- [`sudoers` manual](https://man7.org/linux/man-pages/man5/sudoers.5.html)
- Channel: freeCodeCamp.org

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).

Lab 01 Part A is this session. Do not delete tester here. Cleanup is the last step of d08.
