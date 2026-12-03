# Linux Fundamentals

## 1. Understanding Linux

### 1.1 Linux Architecture

- **Kernel:** The core of the operating system. It manages hardware, memory, processes, devices and system resources.
- **Distribution (Distro):** A complete operating system built around the Linux kernel, along with utilities, package managers and applications.
- **Ubuntu:** A Linux distribution.
- **User Space:** The environment where applications, shells and utilities run.
- **Kernel Space:** The privileged environment where the kernel operates.
- **System Calls:** The interface through which user-space programs request services from the kernel.

### 1.2 Kernel vs Distribution

The Linux kernel is not the complete operating system.

A Linux distribution combines the kernel with additional components such as:
- Shells
- System utilities
- Package managers
- Libraries
- Applications
- System management tools

**Commands:**

```bash
uname -a
uname -r
cat /etc/os-release
```

- `uname -a`: Displays system and kernel information.
- `uname -r`: Displays the kernel version.
- `cat /etc/os-release`: Displays distribution information.

### 1.3 Linux Boot Process

Understanding the basic sequence of how a Linux system starts.

1. **POST:** Power-On Self-Test checks essential hardware during startup.
2. **BIOS/UEFI:** Firmware initializes hardware and identifies a bootable device.
3. **GRUB:** Bootloader responsible for loading the selected operating system kernel.
4. **Kernel:** Linux kernel is loaded into memory.
5. **initramfs:** Provides temporary userspace tools and drivers needed during early boot.
6. **PID 1:** The first userspace process starts, generally systemd in Ubuntu.
7. **Services:** System services and other startup processes are initialized.
8. **Login:** The system becomes ready for user interaction.

Important files and commands:

```bash
ls /boot
ps -p 1 -o pid,comm,args
```

---

## 2. Shell & Command-Line Fundamentals

### 2.1 Terminal vs Shell

- **Terminal:** The interface through which users interact with the command line.
- **Shell:** A program that interprets commands and executes them.

For example:
- GNOME Terminal is a terminal emulator.
- Bash is a shell.

The terminal provides the interface, while the shell processes the commands.

### 2.2 CLI vs GUI

- **CLI (Command-Line Interface):** Interacting with the system through text commands.
- **GUI (Graphical User Interface):** Interacting with the system through graphical elements such as windows, icons and menus.

CLI is particularly useful for server administration, automation and scripting.

### 2.3 Identifying the Current Shell

```bash
echo $SHELL
ps -p $$ -o comm=
cat /etc/shells
```

- `$SHELL`: Displays the user's configured login shell.
- `$$`: Represents the current shell's process ID.
- `ps`: Displays information about processes.
- `/etc/shells`: Lists shells considered valid login shells.

### 2.4 Basic Shell Commands

| Command | Purpose |
|---|---|
| `pwd` | Displays the current working directory |
| `ls` | Lists files and directories |
| `ls -l` | Displays detailed file information |
| `ls -a` | Includes hidden files |
| `cd` | Changes the current directory |
| `mkdir` | Creates a directory |
| `touch` | Creates an empty file or updates timestamps |
| `cat` | Displays file contents |
| `echo` | Prints text or variable values |
| `whoami` | Displays the current username |
| `clear` | Clears the terminal screen |
| `man` | Displays command documentation |
| `history` | Displays previously executed commands |

### 2.5 Understanding Linux Processes

A process is an instance of a running program.

Important concepts:
- Every process has a Process ID (PID).
- Processes consume system resources.
- The operating system manages process execution.
- Services are typically background processes managed by a service manager.

**Commands:**

```bash
ps aux
top
ps -p 1 -o pid,comm,args
ls /proc
```

- `ps aux`: Displays running processes.
- `top`: Displays real-time process and resource information.
- `ps -p 1`: Inspects the process with PID 1.
- `/proc`: Virtual filesystem containing process and kernel information.

**Important distinction:**

A program is the executable code stored on disk. A process is an instance of that program currently executing.

---

## 3. Environment Variables

Environment variables store information that programs and processes can access during execution.

### 3.1 Common Environment Variables

| Variable | Purpose |
|---|---|
| `$HOME` | User's home directory |
| `$USER` | Current username |
| `$SHELL` | Configured login shell |
| `$PATH` | Directories searched for executable commands |
| `$LANG` | Language and locale configuration |

**Commands:**

```bash
echo $HOME
echo $USER
echo $SHELL
echo $PATH
echo $LANG
```

### 3.2 Understanding PATH

`PATH` contains a list of directories that the shell searches when executing commands.

For example, when executing:

```bash
ls
```

The shell searches the directories listed in `$PATH` to locate the executable.

**Commands:**

```bash
echo $PATH
which ls
type ls
```

- `which`: Displays the executable location found through PATH.
- `type`: Identifies how the shell interprets a command, such as an executable, alias, function or builtin.

### 3.3 Creating Environment Variables

```bash
export APP_ENV=development
echo $APP_ENV
env
```

- `export`: Creates or marks a variable for export to child processes.
- `env`: Displays the current environment variables.

**Important distinction:**

A shell variable is available within the current shell. An exported variable is also passed to child processes launched from that shell.

---

## 4. Linux Users

Linux is a multi-user operating system. Multiple users can access the same system while having separate identities and permissions.

### 4.1 Root User

- Root is the superuser in Linux.
- Root has UID (User ID) 0.
- Root has extensive administrative privileges.
- The root account is different from a normal user account.

**Command:**

```bash
id root
```

### 4.2 Regular Users

- Regular users have their own user IDs.
- They generally have individual home directories.
- They have restricted permissions compared to root.
- Administrative privileges can be obtained through `sudo`, when authorized.

Regular user IDs on Ubuntu commonly start from 1000.

### 4.3 System Users

System users are generally created to run services and applications.

They are not normally intended for interactive human login.

### 4.4 UID and GID

- **UID (User ID):** Numeric identifier assigned to a user.
- **GID (Group ID):** Numeric identifier assigned to a group.

Linux uses these numeric identifiers internally to manage ownership and permissions.

### 4.5 Identifying Users

```bash
whoami
id
id -u
id -g
id -G
id root
users
who
```

| Command | Purpose |
|---|---|
| `whoami` | Displays current username |
| `id` | Displays UID, primary GID and supplementary groups |
| `id -u` | Displays UID |
| `id -g` | Displays primary GID |
| `id -G` | Displays all group IDs |
| `users` | Displays currently logged-in usernames |
| `who` | Displays logged-in users and session information |

### 4.6 Linux User Account Files

#### /etc/passwd

Contains user account information.

```bash
cat /etc/passwd
```

Format:

```text
username:x:UID:GID:comment:home_directory:login_shell
```

Example:

```text
root:x:0:0:root:/root:/bin/bash
```

| Field | Meaning |
|---|---|
| root | Username |
| x | Password information stored separately |
| 0 | UID |
| 0 | Primary GID |
| root | User description |
| /root | Home directory |
| /bin/bash | Login shell |

#### /etc/shadow

```bash
sudo cat /etc/shadow
```

Contains protected password hashes and password-related information, including password ageing details.

#### /etc/group

```bash
cat /etc/group
```

Contains group information.

Format:

```text
group_name:x:GID:member1,member2
```

#### /etc/gshadow

Contains protected group administration information, including group passwords and administrator details.

### 4.7 Managing Users

**Creating a user:**

```bash
sudo adduser john
```

**Checking user information:**

```bash
id john
getent passwd john
```

**Changing a user's password:**

```bash
sudo passwd john
```

**Switching to another user:**

```bash
su - john
```

**Returning to the previous user:**

```bash
exit
```

**Deleting a user:**

```bash
sudo deluser john
```

**Deleting a user along with their home directory:**

```bash
sudo deluser --remove-home john
```

### 4.8 Understanding sudo

`sudo` allows an authorized user to execute commands with elevated privileges.

Example:

```bash
sudo apt update
sudo whoami
```

The second command displays:

```text
root
```

This is because the command is executed with root privileges.

**Important distinction:**

- `sudo command`: Runs a particular command with elevated privileges.
- `sudo -i`: Opens a root login shell.
- `sudo -iu username`: Opens a login shell as another user.

---

## 5. Linux Groups

Groups allow multiple users to share access to files, directories and other resources.

Instead of assigning permissions individually to every user, permissions can be assigned to a group.

### 5.1 Why Groups Are Important

Consider an organization with multiple developers working on the same project.

Instead of granting permissions separately to every developer, a group can be created.

All developers can be added to that group, and the required permissions can be assigned to the group.

### 5.2 Primary Group

- Every user has a primary group.
- The primary GID is stored in the user's account entry in `/etc/passwd`.
- When a user creates a file, the file generally inherits the user's effective primary group.

### 5.3 Supplementary Groups

- A user can belong to multiple additional groups.
- These are called supplementary groups.
- They provide additional access without changing the user's primary group.

Example:

A developer may have:
- Primary group: `john`
- Supplementary group: `developers`
- Supplementary group: `testers`

### 5.4 Checking Group Membership

```bash
groups
groups john
id john
getent group
getent group developers
cat /etc/group
```

### 5.5 Managing Groups

**Creating a group:**

```bash
sudo groupadd developers
```

**Adding a user to a supplementary group:**

```bash
sudo usermod -aG developers john
```

- `usermod`: Modifies an existing user account.
- `-a`: Appends the group rather than replacing existing supplementary memberships.
- `-G`: Specifies supplementary groups.

**Removing a user from a supplementary group:**

```bash
sudo gpasswd -d john developers
```

**Deleting a group:**

```bash
sudo groupdel developers
```

### 5.6 Understanding the Difference Between Primary and Supplementary Groups

| Primary Group | Supplementary Group |
|---|---|
| Every user has one primary group | A user can have multiple supplementary groups |
| Its GID is stored in `/etc/passwd` | Membership information is generally listed in `/etc/group` |
| Used as the default group for newly created files | Provides additional access permissions |
| Changed using `usermod -g` | Managed using `usermod -aG` |

---

## 6. Linux File Ownership & Permissions

Linux uses ownership and permissions to control access to files and directories.

### 6.1 Ownership

Every file and directory has:
- An owner (user).
- An associated group.

Check ownership:

```bash
ls -l
```

Example:

```text
-rw-r--r-- 1 john developers 1200 Nov 26 file.txt
```

Here:
- `john` is the owner.
- `developers` is the group.

### 6.2 Permission Categories

Linux permissions are divided into three categories:

| Category | Meaning |
|---|---|
| User (u) | File owner |
| Group (g) | Associated group |
| Others (o) | Everyone else |

### 6.3 Permission Types

| Permission | File | Directory |
|---|---|---|
| Read (r) | Read file contents | List directory contents |
| Write (w) | Modify file contents | Create, delete or rename entries |
| Execute (x) | Execute the file | Access/traverse the directory |

### 6.4 Understanding Numeric Permissions

Permissions can be represented numerically:

| Permission | Value |
|---|---|
| Read (r) | 4 |
| Write (w) | 2 |
| Execute (x) | 1 |

Examples:

- `7` = 4 + 2 + 1 = Read, Write, Execute.
- `6` = 4 + 2 = Read, Write.
- `5` = 4 + 1 = Read, Execute.
- `4` = Read only.
- `0` = No permissions.

Example:

```bash
chmod 770 project
```

Meaning:

- Owner: Read, Write, Execute.
- Group: Read, Write, Execute.
- Others: No permissions.

### 6.5 chmod

Used to change file and directory permissions.

```bash
chmod 755 file.txt
chmod 770 project
chmod u+x script.sh
```

### 6.6 chown

Used to change file ownership.

```bash
sudo chown john file.txt
sudo chown john:developers project
```

- First command changes the owner.
- Second command changes both owner and group.

### 6.7 Special Permission – setgid

The setgid bit on a directory makes newly created files and subdirectories inherit the directory's group ownership.

Example:

```bash
sudo chmod 2770 /srv/devteam
```

Here:
- `2` enables setgid.
- `770` grants full permissions to owner and group, with no permissions for others.

This is particularly useful for shared project directories.

---

## 7. Practical Lab – Users, Groups & Shared Directories

### Objective

Create multiple users, assign them to a common group, and configure a shared directory accessible to group members.

### Step 1: Create Users

```bash
sudo adduser alice
sudo adduser bob
```

### Step 2: Create a Group

```bash
sudo groupadd devteam
```

### Step 3: Add Users to the Group

```bash
sudo usermod -aG devteam alice
sudo usermod -aG devteam bob
```

### Step 4: Verify Group Membership

```bash
id alice
id bob
getent group devteam
```

### Step 5: Create a Shared Directory

```bash
sudo mkdir -p /srv/devteam
```

### Step 6: Assign Ownership

```bash
sudo chown root:devteam /srv/devteam
```

The directory owner is root, while the associated group is devteam.

### Step 7: Configure Permissions

```bash
sudo chmod 2770 /srv/devteam
```

This allows the owner and group members to access the directory while preventing access from others.

The setgid bit ensures that newly created files and directories inherit the `devteam` group.

### Step 8: Test Access

Switch to Alice:

```bash
sudo -iu alice
whoami
cd /srv/devteam
touch alice-file.txt
exit
```

Switch to Bob:

```bash
sudo -iu bob
whoami
cd /srv/devteam
touch bob-file.txt
exit
```

### Step 9: Verify Ownership

```bash
ls -l /srv/devteam
```

Check whether both users can create files in the shared directory and whether the files inherit the correct group.

### Step 10: Clean Up

```bash
sudo deluser --remove-home alice
sudo deluser --remove-home bob
sudo groupdel devteam
sudo rm -r /srv/devteam
```

---

## 8. APT – Package Management

APT (Advanced Package Tool) is used to manage software packages in Ubuntu.

### 8.1 Repositories

Repositories are software sources containing packages and package information.

APT works with repositories configured on the system. It does not contain a catalogue of every application available on the internet.

If software is unavailable in the configured repositories, alternative installation methods include:
- Adding another APT repository.
- Installing `.deb` packages.
- Snap.
- Flatpak.

### 8.2 Common APT Commands

```bash
sudo apt update
sudo apt upgrade
sudo apt install <package-name>
sudo apt remove <package-name>
apt search <package-name>
apt show <package-name>
```

### 8.3 apt update vs apt upgrade

**apt update**
- Refreshes the local package information.
- Downloads the latest package lists from configured repositories.
- Does not itself upgrade installed software.

**apt upgrade**
- Uses the refreshed package information.
- Installs available updates for currently installed packages.

