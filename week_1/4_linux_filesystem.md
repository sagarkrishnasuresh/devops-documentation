# Linux Filesystem – Complete Notes

## 1. What is a Filesystem?

A filesystem is a method used by an operating system to organize, store, name, and retrieve data.

It manages:
- Files and directories
- Storage space
- File metadata
- File permissions
- How data is accessed and organized on storage devices

There are two related concepts:

**Filesystem hierarchy:** How directories and files are organized in Linux.

**Filesystem type:** The format used to organize data on a storage device.

Examples of filesystem types:
- ext4
- XFS
- Btrfs
- FAT32
- NTFS
- SquashFS
- tmpfs

---

## 2. Linux Filesystem Hierarchy

Linux follows a hierarchical directory structure.

Unlike Windows, which commonly uses separate drive letters such as `C:\` and `D:\`, Linux uses one main starting point called the root directory `/`.

Everything in the Linux filesystem hierarchy exists under `/`.

Example:

```text
/
├── bin
├── boot
├── dev
├── etc
├── home
├── lib
├── media
├── mnt
├── opt
├── proc
├── root
├── run
├── sbin
├── srv
├── sys
├── tmp
├── usr
└── var
```

### Important directories

### `/` – Root directory

The starting point of the entire Linux filesystem hierarchy.

All directories and files are located somewhere under `/`.

Examples:

```text
/home/user
/etc/ssh
/var/log
/usr/bin
```

### `/home` – Normal users' home directories

Contains personal directories for normal users.

Example:

```text
/home/
├── user1/
└── user2/
```

Each user generally stores personal files, projects, downloads, and user-specific configurations inside their home directory.

The `~` symbol represents the current user's home directory.

```bash
echo ~
cd ~
```

### `/root` – Root user's home directory

The home directory of the root administrator account.

Important distinction:

- `/` = Root of the entire filesystem.
- `/root` = Home directory of the root user.
- `/home/username` = Home directory of a normal user.

### `/etc` – System configuration files

Contains system-wide configuration files.

Examples:

```text
/etc/hostname
/etc/hosts
/etc/fstab
/etc/passwd
/etc/group
/etc/ssh/
/etc/systemd/
/etc/apt/
```

Used to configure the operating system and its services.

Example:

```bash
cat /etc/hostname
```

To investigate SSH server configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

**Mental model:** `/etc` contains configuration describing how the system and its services should behave.

### `/var` – Variable data

Contains data that changes frequently while the system operates.

Important subdirectories:

| Directory | Purpose |
|---|---|
| `/var/log` | System and application logs |
| `/var/cache` | Cached data |
| `/var/lib` | Persistent application state |
| `/var/tmp` | Temporary files that can survive reboots |
| `/var/spool` | Queued data waiting for processing |

Example:

```bash
ls /var/log
```

Useful when troubleshooting application failures, system problems, and service errors.

### `/usr` – Installed software and resources

Contains much of the system's installed software, executable programs, libraries, and shared resources.

Important subdirectories:

| Directory | Purpose |
|---|---|
| `/usr/bin` | Most user commands and executable programs |
| `/usr/sbin` | System administration programs |
| `/usr/lib` | Libraries used by programs |
| `/usr/share` | Architecture-independent shared data |
| `/usr/local` | Software installed locally by the administrator |

Examples:

```bash
which python3
ls /usr/bin
ls /usr/local/bin
```

### `/bin` – Essential user commands

Traditionally contains essential commands needed for basic system operation.

Examples:

```text
/bin/ls
/bin/cat
/bin/cp
/bin/mv
```

On modern Ubuntu, `/bin` is generally a symbolic link to `/usr/bin`.

### `/sbin` – Essential system administration commands

Traditionally contains essential system administration utilities.

Examples:

```text
/sbin/reboot
/sbin/fsck
```

On modern Ubuntu, `/sbin` is generally a symbolic link to `/usr/sbin`.

### `/boot` – Boot-related files

Contains files required during the Linux boot process.

Examples:

```text
/boot/vmlinuz-...
/boot/initrd.img-...
/boot/grub/
```

- `vmlinuz`: Linux kernel image.
- `initrd.img`: Initial RAM filesystem image used during boot.
- `grub`: Bootloader configuration and related files.

### `/dev` – Device files

Linux represents devices through special files.

Examples:

```text
/dev/sda
/dev/nvme0n1
/dev/null
/dev/tty
```

These represent storage devices, terminals, and other device interfaces.

Example:

```bash
echo "Hello" > /dev/null
```

`/dev/null` discards anything written to it.

### `/proc` – Process and kernel information

A virtual filesystem that exposes information about running processes and the kernel.

Examples:

```text
/proc/cpuinfo
/proc/meminfo
/proc/uptime
```

Commands:

```bash
cat /proc/cpuinfo
cat /proc/meminfo
```

Unlike ordinary files on an SSD, much of this information is generated dynamically by the kernel.

### `/sys` – System and device information

A virtual filesystem exposing information about hardware devices, drivers, and kernel subsystems.

Example:

```bash
ls /sys
```

### `/tmp` – Temporary files

Used by applications and processes to store temporary data.

Temporary files may be automatically deleted during reboot or by system cleanup policies.

Do not assume files inside `/tmp` are permanent.

### `/opt` – Optional software

Often used for additional or third-party software.

Example:

```text
/opt/google/
/opt/some-application/
```

### `/media` – Removable media mount points

Commonly used for automatically mounted removable storage devices such as USB drives.

### `/mnt` – Temporary or manual mount points

Commonly used by administrators to manually mount filesystems.

---

## 3. Absolute and Relative Paths

A path identifies the location of a file or directory.

### Absolute path

An absolute path starts from the root directory `/`.

Example:

```bash
cd /home/username/Projects
```

It identifies the location regardless of the current working directory.

### Relative path

A relative path starts from the current working directory.

Suppose the current location is:

```text
/home/username/Projects
```

Command:

```bash
cd my-project
```

Moves into:

```text
/home/username/Projects/my-project
```

### Special path symbols

| Symbol | Meaning |
|---|---|
| `/` | Root directory |
| `.` | Current directory |
| `..` | Parent directory |
| `~` | Current user's home directory |

Examples:

```bash
pwd
cd ..
cd ../..
cd ~
```

---

## 4. Filesystem Types

A filesystem type defines how data is organized and stored.

Common filesystem types:

| Filesystem | Purpose |
|---|---|
| ext4 | Common Linux filesystem |
| XFS | High-performance Linux filesystem, common on servers |
| Btrfs | Linux filesystem with snapshots and advanced features |
| FAT32 | Common on removable storage |
| NTFS | Common Windows filesystem |
| SquashFS | Compressed, read-only filesystem |
| tmpfs | Temporary memory-backed filesystem |
| overlay | Combines multiple filesystem layers |

### ext4

A commonly used Linux filesystem.

It supports:
- File and directory storage
- File permissions
- Journaling
- Large files and filesystems

### SquashFS

A compressed, read-only filesystem.

Ubuntu Snap applications commonly use SquashFS images.

### tmpfs

A temporary filesystem backed primarily by RAM.

Examples:

```text
/run
/dev/shm
/run/user/1000
```

Its contents are generally temporary and disappear after shutdown.

### overlay

Combines multiple filesystem layers into a unified view.

Docker commonly uses OverlayFS to provide container filesystem layers.

---

## 5. Storage Devices and Partitions

A physical storage device such as an SSD can be divided into multiple logical sections called partitions.

Example:

```text
Physical SSD
    |
    v
/dev/nvme0n1
    |
    ├── /dev/nvme0n1p1
    |
    └── /dev/nvme0n1p2
```

Understanding device names:

```text
nvme0n1
```

- `nvme`: NVMe storage interface.
- `0`: Controller number.
- `n1`: Namespace number.

Partition names:

```text
nvme0n1p1
nvme0n1p2
```

- `p1`: First partition.
- `p2`: Second partition.

For SATA devices, names commonly look like:

```text
/dev/sda
/dev/sda1
/dev/sda2
```

### Why partitions?

Partitions allow storage to be divided into separate logical regions.

For example:

- One partition for the operating system.
- Another partition for user data.
- Another partition for boot-related files.

---

## 6. Mounting and Mount Points

Mounting is the process of making a filesystem accessible through a directory in the Linux filesystem hierarchy.

Linux does not normally assign separate drive letters to storage devices like Windows.

Instead, filesystems are connected to directories called mount points.

### Example

Suppose a USB drive has a partition:

```text
/dev/sdb1
```

We want to access its files through:

```text
/mnt/usb
```

First, create a directory:

```bash
sudo mkdir -p /mnt/usb
```

Then mount the filesystem:

```bash
sudo mount /dev/sdb1 /mnt/usb
```

Now:

```bash
ls /mnt/usb
```

Displays the contents of the USB filesystem.

Understanding the two terms:

| Term | Meaning |
|---|---|
| Source | The filesystem or device being mounted |
| Target | The directory where it becomes accessible |
| Mount point | The target directory |

Example:

```text
SOURCE: /dev/sdb1
TARGET: /mnt/usb
```

Meaning:

The filesystem on `/dev/sdb1` is accessible through `/mnt/usb`.

### Unmounting

To disconnect a mounted filesystem:

```bash
sudo umount /mnt/usb
```

Unmounting does not delete the files. It simply disconnects that filesystem from the mount point.

Before removing a USB drive, unmount it properly to reduce the risk of data loss.

---

## 7. Understanding the Three Important Storage Commands

### `lsblk` – List block devices

Displays block devices such as disks and partitions.

```bash
lsblk
```

Example:

```text
NAME        SIZE TYPE MOUNTPOINTS
nvme0n1   476.9G disk
├─nvme0n1p1 512M part /boot/efi
└─nvme0n1p2 476.4G part /
```

This helps identify:
- Physical storage devices.
- Partitions.
- Partition sizes.
- Mount points.

For filesystem details:

```bash
lsblk -f
```

Displays additional information such as:
- FSTYPE
- FSVER
- LABEL
- UUID
- MOUNTPOINTS

### `df -h` – Disk filesystem usage

Displays filesystem capacity and usage.

```bash
df -h
```

Example:

```text
Filesystem       Size  Used  Avail  Use%  Mounted on
/dev/nvme0n1p2   468G  101G  344G   23%   /
```

Column meanings:

| Column | Meaning |
|---|---|
| Filesystem | Filesystem source |
| Size | Total filesystem capacity |
| Used | Space occupied |
| Avail | Available space |
| Use% | Percentage used |
| Mounted on | Mount point |

The `-h` option means human-readable sizes such as MB and GB.

Useful for investigating disk space problems.

### `findmnt` – Display mounted filesystems

Displays which filesystems are mounted and where they are mounted.

```bash
findmnt
```

Example:

```text
TARGET       SOURCE           FSTYPE
/            /dev/nvme0n1p2   ext4
/boot/efi    /dev/nvme0n1p1   vfat
```

Understanding the output:

| Column | Meaning |
|---|---|
| TARGET | Directory where the filesystem is accessible |
| SOURCE | Filesystem or device providing the storage |
| FSTYPE | Filesystem type |

For example:

```text
TARGET: /
SOURCE: /dev/nvme0n1p2
FSTYPE: ext4
```

This means the ext4 filesystem on `/dev/nvme0n1p2` is accessible through the root directory `/`.

Another example:

```text
TARGET: /boot/efi
SOURCE: /dev/nvme0n1p1
FSTYPE: vfat
```

This means the EFI partition is accessible through `/boot/efi`.

**Simple mental model:**

- `lsblk` → What storage devices and partitions exist?
- `df -h` → How much storage space is used and available?
- `findmnt` → Which filesystems are connected to which directories?

---

## 8. Understanding Loop Devices

Loop devices allow regular files to be presented as block devices.

They are commonly used by Snap applications.

Example from Ubuntu:

```text
/dev/loop1 → /snap/code/280
/dev/loop2 → /snap/code/282
```

These are not separate physical disks.

Snap applications commonly use compressed SquashFS images mounted through loop devices.

The application files are accessible through their respective mount points.

Multiple Snap revisions may exist because Snap can retain previous application versions.

---

## 9. Understanding Docker Overlay Mounts

Docker uses filesystem layers to provide container filesystems.

OverlayFS combines multiple layers into a unified filesystem view.

Simplified structure:

```text
Container filesystem
        |
        v
Writable container layer
        |
        v
Read-only image layers
        |
        v
Host filesystem
```

This allows multiple containers to reuse image layers while maintaining their own writable changes.

Docker storage information can be investigated using:

```bash
docker info
docker inspect <container_name>
```

---

## 10. UUID and Filesystem Identification

A UUID is a unique identifier associated with a filesystem.

Example:

```text
UUID=12345678-1234-1234-1234-123456789abc
```

Why use UUID?

Device names such as `/dev/sda1` can change depending on hardware detection and system configuration.

UUIDs provide a more stable way to identify filesystems.

Display UUIDs:

```bash
sudo blkid
```

Or:

```bash
lsblk -f
```

UUIDs are commonly used in `/etc/fstab` for automatic mounting.

---

## 11. `/etc/fstab` – Filesystem Table

The file `/etc/fstab` contains filesystem mounting configuration.

It tells Linux which filesystems should be mounted, where they should be mounted, and which options should be used.

Location:

```text
/etc/fstab
```

View it:

```bash
cat /etc/fstab
```

Typical entry:

```text
UUID=xxxx-xxxx  /data  ext4  defaults  0  2
```

Fields:

| Field | Meaning |
|---|---|
| UUID | Filesystem identifier |
| /data | Mount point |
| ext4 | Filesystem type |
| defaults | Mount options |
| 0 | Dump setting |
| 2 | Filesystem check order |

This file is important for configuring filesystems to mount automatically during boot.

**Warning:** Incorrect changes to `/etc/fstab` can cause boot problems. Always back it up and validate changes before rebooting.

---

## 12. Useful Filesystem Commands

| Command | Purpose |
|---|---|
| `pwd` | Display current directory |
| `ls` | List files and directories |
| `ls -la` | List all entries with details |
| `cd` | Change directory |
| `mkdir` | Create directory |
| `rmdir` | Remove empty directory |
| `touch` | Create an empty file or update timestamps |
| `cp` | Copy files |
| `mv` | Move or rename files |
| `rm` | Remove files |
| `tree` | Display directory hierarchy |
| `du -sh` | Display directory/file space usage |
| `df -h` | Display filesystem usage |
| `lsblk` | List block devices |
| `lsblk -f` | List block devices with filesystem information |
| `findmnt` | Display mounted filesystems |
| `mount` | Mount a filesystem |
| `umount` | Unmount a filesystem |
| `blkid` | Display block device attributes and UUIDs |
| `file` | Identify file types |
| `stat` | Display file metadata |

---

## 13. Practical Troubleshooting Scenarios

| Situation | Useful command or location |
|---|---|
| Find which partition contains `/` | `findmnt /` |
| Check disk usage | `df -h` |
| Identify disks and partitions | `lsblk` |
| Identify filesystem types | `lsblk -f` |
| Check filesystem mount points | `findmnt` |
| Investigate system logs | `/var/log` |
| Investigate SSH configuration | `/etc/ssh` |
| Investigate kernel information | `/proc` and `/sys` |
| Check device files | `/dev` |
| Check automatic mount configuration | `/etc/fstab` |
| Check a directory's storage usage | `du -sh /path` |

---

## 14. Important Concepts to Remember

1. `/` is the starting point of the Linux filesystem hierarchy.
2. `/home` contains normal users' home directories.
3. `/root` is the root administrator's home directory.
4. `/etc` contains system-wide configuration files.
5. `/var` contains frequently changing data such as logs and application state.
6. `/usr` contains much of the installed software and shared resources.
7. `/dev` exposes device interfaces through special files.
8. `/proc` and `/sys` are virtual filesystems.
9. A partition is a logical division of a storage device.
10. A filesystem organizes data on a storage device.
11. Mounting makes a filesystem accessible through a directory.
12. A mount point is the directory where a filesystem is connected.
13. `lsblk` displays storage devices and partitions.
14. `df -h` displays filesystem space usage.
15. `findmnt` displays which filesystems are mounted where.
16. UUIDs provide stable filesystem identification.
17. `/etc/fstab` configures automatic filesystem mounting.

---

## 15. Recommended Learning Order

After understanding the filesystem hierarchy, continue with:

1. Inodes – How Linux identifies files internally.
2. Hard links and symbolic links – Different ways to reference files.
3. File permissions and ownership – Who can access files.
4. Mounting and unmounting – Connecting and disconnecting filesystems.
5. `/etc/fstab` – Persistent mounting configuration.
6. Disk partitions and filesystem management.
7. Disk space troubleshooting.
8. LVM – Logical Volume Management.
9. Filesystem checks and recovery.

These concepts form an important foundation for Linux system administration and DevOps.