# d03 — Command-Line Navigation & the File System

| | |
| --- | --- |
| Session | 3 of 48 |
| Month | Month 1 |
| Week | Week 1 — IT & DevOps Fundamentals + Linux Basics |
| Day | 3 of 4 |
| Length | 1 hour |
| Video channel | NetworkChuck |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d02 Topic not set](../d02-topic-not-set/README.md) · [Next: d04 File Permissions, Ownership & Text Editors](../d04-permissions-ownership-and-editors/README.md)

## Purpose

The shell is how every later tool is operated. This hour is the map of a Linux filesystem and the commands that move through it. Lab 01 does not start here; the later lab steps assume these commands are already in your hands.

## Outcomes

- Give an absolute path and a relative path to the same file.
- Explain `.`, `..`, `~`, and `$HOME`.
- Read `ls -la` far enough to see type, mode, owner, group, and name.
- Find which program a command name will run, using `type` and `command -v`.

## Study

### Paths

An absolute path starts at `/`. A relative path starts at the current directory. `pwd` prints the current directory. `cd -` returns to the previous one. `~` expands to the current user's home.

### The layout you will actually use

`/etc` holds host configuration. `/home` holds user homes. `/var/log` holds logs. `/opt` is where Lab 01 places `/opt/devops_lab`. `/usr/local/bin` is where Lab 01 installs a script the whole host can execute. `/tmp` is scratch and is the directory Task 3 uses when tester tries the script.

### Looking without destroying

`ls -la` shows hidden names and does not follow the urge to delete. `find ~/labs -type f` walks a tree you own. `rm` is out of scope until a task names the path. The lab ground rule is the same: read the error and fix the cause.

### How a command is found

The shell searches `$PATH` in order. `type cd` shows that `cd` is a shell builtin. `command -v python3` prints the file that will run. Lab 01 needs the real path of `systemctl` and `python3` later, not a guess.

## This hour

1. Create `~/labs/navigation` and put one text file in it. Print absolute and relative paths to that file.
2. From `/tmp`, return home with `cd` and show the directory with `pwd`.
3. Run `ls -la /opt` and name the columns. Do not change anything under `/opt` yet.
4. Resolve `python3` and `systemctl` with `command -v` and write the paths in the notes at the bottom of this file.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What is the difference between `/opt/devops_lab` and `devops_lab`?
2. Which `ls` column tells you the owner?
3. Why does `type cd` differ from `command -v ls`?
4. Which directory is the correct place for a host-wide executable you want every user to run by name?

## Resources

- [Coreutils manual](https://www.gnu.org/software/coreutils/manual/coreutils.html)
- [Filesystem Hierarchy Standard](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html)
- Channel: NetworkChuck

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).

An exercise has not been added for this lesson. The paths taught here are the ones Lab 01 uses on d04, d07, and d08.
