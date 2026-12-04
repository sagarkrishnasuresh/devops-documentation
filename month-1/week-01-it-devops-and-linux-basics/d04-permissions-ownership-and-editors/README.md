# d04 — File Permissions, Ownership & Text Editors

| | |
| --- | --- |
| Session | 4 of 48 |
| Month | Month 1 |
| Week | Week 1 — IT & DevOps Fundamentals + Linux Basics |
| Day | 4 of 4 |
| Length | 1 hour |
| Video channel | freeCodeCamp.org |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d03 Command-Line Navigation & the File System](../d03-command-line-and-filesystem/README.md) · [Next: d05 Networking Basics: IP Addressing & DNS](../../week-02-networking-and-linux-administration/d05-ip-addressing-and-dns/README.md)

## Purpose

This hour is least privilege on files, plus the text tools the lab allows. `chmod 777` is banned in Lab 01. `vi` and `nano` are banned for the sudoers edit and for the in-place log edit. You need to know what an editor is, and you need to finish the lab steps with `sed` and `awk`.

## Outcomes

- Decode a mode into owner, group, and other, including the execute bit on a directory.
- Set owner and group with `chown` and a mode with `chmod` without granting access to everyone.
- Explain why a directory needs `x` before a group member can open a file inside it.
- Filter and edit text with `grep`, `sed`, and `awk` while leaving the source file intact unless the task says otherwise.

## Study

### The three triples

A mode such as `rwxrwx---` is owner, group, other. The numbers are read 4, write 2, execute 1. `770` is `rwxrwx---`. `660` is `rw-rw----`. `750` is `rwxr-x---`. `755` is `rwxr-xr-x`. Other is the class Lab 01 uses for tester, who is not in `project_team`.

### Directories

Read on a directory lets you list names. Execute lets you traverse. A group member with `r--` on the directory still cannot open `app_status.txt` inside it. The lab directory therefore needs group `rwx`, not group `rw-`.

### Editors and stream editors

A text editor (`nano`, `vim`) opens a buffer. The lab forbids that for two steps: `visudo` is the only editor allowed on sudoers, and `sed -i.bak` is the required edit on `errors.log`. `grep` selects lines, `awk` selects columns, `sed` changes text and can keep a `.bak`.

### The lab outcome this hour is graded on

After d07 has created the users, `/opt/devops_lab` is owned by `devops:project_team`. devops can do everything required, `project_team` can read and write, tester cannot. `errors.log` contains `CRITICAL` and `errors.log.bak` still contains `ERROR`.

## This hour

1. Write `660`, `750`, `755`, and `770` in symbolic form from memory.
2. On a file in your home directory, remove other access and confirm the mode with `stat`.
3. Build a three-line file and print only line 2 with `sed -n` and only column 1 with `awk`.
4. Open TASKS.md and run Lab 01 Part B after Part A (d07) has created tester, developer, and devops.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. Why is `777` the wrong fix for a permission error?
2. A directory is `rwxrwx---`. Can a user who is not the owner and not in the group list it?
3. Why does the lab keep `errors.log.bak`?
4. When is `visudo` required, and which session's task uses it?

## Resources

- [`chmod` manual](https://man7.org/linux/man-pages/man1/chmod.1.html)
- [`sed` manual](https://www.gnu.org/software/sed/manual/sed.html)
- Channel: freeCodeCamp.org

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).

Lab 01 Part B lives in this folder. Run it after the users from d07 exist.
