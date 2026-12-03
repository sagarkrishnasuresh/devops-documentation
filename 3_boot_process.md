# Linux Boot Process (Ubuntu)

A step-by-step guide to what happens from pressing the power button to
reaching the Ubuntu desktop.

> **Scope:** This guide describes a typical modern Ubuntu desktop using
> UEFI, GRUB, initramfs, systemd, GDM, and GNOME. Exact details vary by
> hardware, Ubuntu version, boot configuration, encryption, and
> installed desktop environment.

------------------------------------------------------------------------

## 1. The big picture

When you press the power button, the computer does not immediately start
Ubuntu. Several components hand control to the next one.

``` mermaid
flowchart TD
    A["Power button pressed"] --> B["Motherboard power-management circuitry"]
    B --> C["CPU starts executing firmware instructions"]
    C --> D["UEFI firmware: initialize hardware and perform checks"]
    D --> E["UEFI selects a boot entry on the EFI System Partition"]
    E --> F["EFI bootloader starts (often shim, then GRUB)"]
    F --> G["GRUB loads Linux kernel and initramfs into RAM"]
    G --> H["Kernel initializes core operating-system facilities"]
    H --> I["Kernel runs initramfs /init"]
    I --> J["Initramfs finds and mounts the real root filesystem"]
    J --> K["Switch from temporary root to real root"]
    K --> L["systemd starts as PID 1"]
    L --> M["systemd activates required units and services"]
    M --> N["Display manager (commonly GDM) shows login screen"]
    N --> O["After login, graphical session starts (commonly GNOME)"]
    O --> P["Ubuntu desktop is ready"]
```

A useful way to remember the hand-off:

-   **UEFI** starts an EFI boot application.
-   **GRUB** loads the Linux kernel and initramfs.
-   **The kernel** initializes the operating-system core and starts
    early userspace.
-   **Initramfs** helps locate and mount the real root filesystem.
-   **systemd** initializes and manages the running userspace system.
-   **GDM and GNOME** provide the graphical login and desktop session on
    a standard Ubuntu desktop.

------------------------------------------------------------------------

## 2. Power button and motherboard power-up

The power button does not directly run BIOS or Ubuntu.

1.  Pressing the power button sends a signal to the computer's
    power-management circuitry.
2.  The motherboard and power supply begin the required power-up
    sequence.
3.  Once the CPU has stable power and its reset is released, it begins
    executing instructions from a hardware-defined reset location.
4.  Those first instructions lead into the system firmware.

The exact circuitry differs between laptops and desktops. Many laptops
use an embedded controller as part of power management.

**Key idea:** power circuitry gets the machine into a state where the
CPU can start. The CPU then begins executing firmware instructions.

------------------------------------------------------------------------

## 3. UEFI firmware: hardware initialization and boot selection

Modern PCs usually use **UEFI** (Unified Extensible Firmware Interface).
Older machines used traditional BIOS firmware. People often say "BIOS"
informally even when the machine actually uses UEFI.

UEFI is firmware stored in non-volatile flash memory on the motherboard.

### What UEFI does

At a high level, UEFI:

-   Initializes platform hardware sufficiently for boot.
-   Performs early checks (often referred to broadly as POST, or
    Power-On Self-Test).
-   Reads its boot configuration.
-   Chooses a boot entry according to the configured boot order and
    available entries.
-   Loads and starts the selected EFI application.

UEFI does not normally load the entire Ubuntu operating system. It
starts a bootloader application.

### The EFI System Partition (ESP)

On a typical UEFI installation, the disk has a small **EFI System
Partition**. It is normally formatted as FAT32 and contains EFI boot
files.

A simplified example:

``` text
EFI System Partition
└── EFI
    ├── ubuntu
    │   ├── shimx64.efi
    │   └── grubx64.efi
    └── Microsoft
        └── Boot
            └── bootmgfw.efi
```

The exact files vary by architecture and installation.

On many Secure Boot-enabled Ubuntu installations, UEFI starts **shim**
first. Shim is a small, signed boot component that can then start a
trusted GRUB. Other configurations may start GRUB directly.

### Important correction about "loading into the CPU"

UEFI loads an EFI executable into memory (RAM) and transfers execution
to it. The CPU executes the instructions; the executable is not loaded
*into* the CPU as if the CPU were storage.

------------------------------------------------------------------------

## 4. GRUB: the bootloader

**GRUB** stands for **GRand Unified Bootloader**. It is commonly used by
Ubuntu.

GRUB's job is to load the selected operating-system kernel and the
associated initial RAM filesystem.

It may:

1.  Read its configuration.
2.  Show a boot menu, if configured to do so.
3.  Select an Ubuntu boot entry and kernel.
4.  Load the kernel image into RAM.
5.  Load the initramfs image into RAM.
6.  Pass boot parameters to the kernel.
7.  Transfer control to the kernel.

A simplified view of the files involved:

``` text
/boot
├── vmlinuz-<kernel-version>     # Linux kernel image
├── initrd.img-<kernel-version>  # initramfs image
└── grub
    └── grub.cfg                 # generated GRUB configuration
```

`vmlinuz` is the conventional name used for the compressed Linux kernel
image. `initrd.img` is the conventional Ubuntu filename for the
initramfs image.

GRUB's generated configuration is commonly at `/boot/grub/grub.cfg`. On
Ubuntu, settings are commonly adjusted in `/etc/default/grub` and then
regenerated with:

``` bash
sudo update-grub
```

Do not normally edit the generated `grub.cfg` directly.

------------------------------------------------------------------------

## 5. The kernel starts

The **Linux kernel** is the core of the operating system. It manages
hardware resources and provides essential services to programs.

After GRUB transfers control, the kernel begins its own initialization.

Among other things, it initializes core facilities such as:

-   Memory management.
-   CPU scheduling and process management.
-   Interrupt handling.
-   Kernel data structures and subsystems.
-   Built-in drivers and modules needed early in boot.

The kernel also prepares to start an early userspace environment.

### Kernel space and userspace

-   **Kernel space** is where the kernel runs with privileged access to
    hardware and system resources.
-   **Userspace** is where ordinary programs and system services run
    with controlled access through kernel interfaces.

The kernel is not the same thing as Ubuntu's desktop or its system
services.

------------------------------------------------------------------------

## 6. Initramfs: the temporary early-userspace environment

The actual Ubuntu root filesystem is stored on a disk partition or
another storage volume. The kernel may need extra drivers or tools
before it can access that filesystem.

That is why GRUB also loads **initramfs**.

**Initramfs** means "initial RAM filesystem." It is a temporary
filesystem image made available in RAM during early boot.

It can contain:

-   A small set of executable tools.
-   Scripts or programs for early boot.
-   Kernel modules (drivers) needed to access storage or filesystems.
-   Tools for unlocking encrypted storage, if used.
-   Tools for activating LVM or assembling storage arrangements, if
    used.

### What happens inside initramfs?

A simplified sequence:

1.  The kernel makes the initramfs contents available as its initial
    temporary root environment.
2.  The kernel runs the `/init` program supplied by initramfs.
3.  That early-userspace program performs the machine-specific steps
    needed to reach the real root filesystem.
4.  It may load additional modules, discover storage, unlock encryption,
    activate LVM, and locate the root filesystem.
5.  It mounts the real Ubuntu root filesystem at a temporary mount
    point.
6.  It switches the system's root from the temporary initramfs
    environment to the real root filesystem.

The exact steps depend on the machine and installation. A simple
unencrypted installation may need fewer steps than an encrypted system
using LVM.

### Does initramfs find Ubuntu itself?

A useful distinction:

-   GRUB has already selected the Ubuntu boot entry and loaded its
    kernel and initramfs.
-   Initramfs is not searching the whole disk for an operating system in
    the same way a boot menu might.
-   Initramfs helps the running kernel access the **root filesystem**
    belonging to the selected Ubuntu installation.

### What does "root filesystem" mean?

The **root filesystem** is the filesystem mounted at `/`, the top of the
Linux directory tree. It contains directories such as:

``` text
/
├── etc
├── home
├── usr
├── var
├── boot
├── dev
├── proc
└── sys
```

This is different from the **root user**, which is the administrator
account traditionally named `root`.

### What does "mount" mean?

To **mount** a filesystem is to make its contents accessible at a
directory called a mount point.

For example, mounting the Ubuntu root filesystem makes its directory
tree available as `/`.

Mounting does not mean copying the whole SSD into RAM. The files remain
on storage; the kernel makes the filesystem accessible through the Linux
directory tree.

### Temporary root to real root

Before the switch, early userspace is running from the temporary
initramfs root. After the switch, the real Ubuntu filesystem becomes
`/`.

A utility such as `switch_root` is commonly used by initramfs to perform
this transition. The old temporary environment is no longer the system's
main root.

``` mermaid
flowchart TD
    A["Kernel starts early userspace"] --> B["Temporary root: initramfs in RAM"]
    B --> C["Run /init and prepare storage"]
    C --> D["Locate and mount Ubuntu root filesystem"]
    D --> E["Switch root to the real filesystem"]
    E --> F["Start the real system's init program"]
```

------------------------------------------------------------------------

## 7. systemd: the init system and service manager

After the real root filesystem is ready, the kernel starts the
configured first userspace program. On a standard modern Ubuntu
installation, this is **systemd**.

systemd is software. It is not a filesystem format, a partition, or part
of the firmware.

It is an **init system and service manager**. Its main responsibilities
include initializing userspace, starting and managing services, and
responding to system state changes.

On Ubuntu, `/sbin/init` commonly resolves to systemd (directly or
through a symlink). The executable is commonly located under
`/usr/lib/systemd/`.

### What is PID 1?

A process is a running instance of a program. The kernel assigns each
process a process ID, or PID.

In a normal boot, systemd becomes the first userspace process and has
**PID 1**.

Check it on Ubuntu:

``` bash
ps -p 1 -o pid,ppid,comm,args
```

You will typically see `systemd` as the command (sometimes shown through
the `/sbin/init` path).

### Program versus process

-   A **program** is executable code stored on disk.
-   A **process** is a running instance of a program, with execution
    state and resources managed by the kernel.

For example, `/usr/bin/some-program` is a program file. When it is
started, the running instance is a process.

### Parent and child processes

A process can create another process.

-   The process that creates another is called the **parent**.
-   The newly created process is called the **child**.
-   A process can be a child of one process and a parent of another.

Linux programs commonly use system calls such as `fork()` (or related
process-creation mechanisms) and `execve()` to create a process and run
a program in it.

Do not assume every service is a direct child of systemd in every
detail. systemd manages services, and the processes involved can have
more complex relationships.

------------------------------------------------------------------------

## 8. systemd starts and manages system services

Once running as PID 1, systemd works toward the system's configured
target state.

It reads unit definitions and dependencies. A **unit** is a resource or
action managed by systemd. Examples include:

-   `.service` --- a service.
-   `.target` --- a group or desired system state.
-   `.mount` --- a mount point.
-   `.socket` --- a socket.
-   `.timer` --- a scheduled activation.

Examples of services on an Ubuntu system may include:

-   NetworkManager --- manages network connections.
-   `ssh` --- provides an SSH server, if installed and enabled.
-   Bluetooth services --- support Bluetooth, if installed and enabled.
-   Cron --- runs scheduled jobs.
-   A display manager --- provides the graphical login screen.

Not every Ubuntu installation has the same services. Some are not
installed, some are disabled, and some start only when needed.

### Targets

A target groups units and represents a desired system state.

Common examples:

  Target                General purpose
  --------------------- ----------------------------------------
  `multi-user.target`   Multi-user, non-graphical system state
  `graphical.target`    Graphical system state
  `rescue.target`       Rescue environment
  `emergency.target`    Minimal emergency environment
  `reboot.target`       Reboot
  `poweroff.target`     Shut down

A typical Ubuntu desktop usually has `graphical.target` as its default
target.

Services do not all necessarily start one after another. systemd can
start independent units in parallel, while respecting their declared
dependencies and ordering requirements.

------------------------------------------------------------------------

## 9. Display manager: the graphical login screen

On a standard Ubuntu GNOME desktop, the display manager is commonly
**GDM** (GNOME Display Manager).

systemd starts the display-manager service as part of reaching the
graphical system state.

GDM:

-   Starts the graphical login screen.
-   Presents the available login options.
-   Participates in the login and authentication process.
-   Starts a graphical user session after successful login.

GDM is not the desktop environment itself. It is the program responsible
for the graphical login experience and session startup.

Other Linux distributions or desktop environments may use a different
display manager.

------------------------------------------------------------------------

## 10. GNOME: the desktop session

After the user successfully logs in, the graphical session is started.
On standard Ubuntu Desktop, this is commonly a GNOME session.

GNOME provides the desktop environment you interact with, including:

-   The desktop shell and top bar.
-   Application overview and launcher.
-   Window management and desktop integration.
-   Notifications and settings interfaces.

At this point, the user can interact with the Ubuntu desktop.

Some background services may continue starting after the desktop
appears. "The desktop is ready" does not necessarily mean every possible
service has finished starting.

------------------------------------------------------------------------

## 11. The full hand-off, in one diagram

``` mermaid
flowchart TD
    A["Power button"] --> B["Motherboard power-management circuitry"]
    B --> C["CPU begins executing firmware"]
    C --> D["UEFI initializes hardware and checks boot entries"]
    D --> E["UEFI starts an EFI boot application"]
    E --> F["shim may start GRUB (depending on Secure Boot setup)"]
    F --> G["GRUB loads kernel + initramfs into RAM"]
    G --> H["Kernel initializes core facilities"]
    H --> I["Kernel runs initramfs /init"]
    I --> J["Initramfs prepares storage and mounts real root"]
    J --> K["Switch root to Ubuntu filesystem"]
    K --> L["Kernel starts systemd as PID 1"]
    L --> M["systemd activates units and services"]
    M --> N["Display manager starts"]
    N --> O["Login screen appears"]
    O --> P["User authenticates"]
    P --> Q["GNOME session starts"]
    Q --> R["Ubuntu desktop is usable"]
```

------------------------------------------------------------------------

## 12. Commands to investigate the boot process on your own Ubuntu machine

Run these individually. They inspect the current system; they do not
change boot configuration.

  ---------------------------------------------------------------------------
  Command                                 What it tells you
  --------------------------------------- -----------------------------------
  `uname -r`                              Currently running kernel version

  `ps -p 1 -o pid,ppid,comm,args`         Identity of PID 1

  `ls -lh /boot`                          Kernel and initramfs files

  `lsblk -f`                              Disks, partitions, filesystem types
                                          and labels

  `findmnt /`                             Filesystem currently mounted as `/`

  `systemctl get-default`                 Default systemd target

  `systemctl list-units --type=service`   Loaded service units

  `systemctl --failed`                    Failed systemd units

  `systemd-analyze`                       Summary of boot timing

  `systemd-analyze blame`                 Units ordered by recorded
                                          activation time

  `journalctl -b`                         Logs from the current boot

  `journalctl -b -1`                      Logs from the previous boot, if
                                          retained

  `pstree -p`                             Process tree with PIDs (may require
                                          the `psmisc` package)
  ---------------------------------------------------------------------------

To install `pstree` if it is missing:

``` bash
sudo apt install psmisc
```

### A note about `systemd-analyze blame`

It lists units by their recorded startup/activation time. It does not
necessarily show how much each unit delayed the desktop: many units
start in parallel.

------------------------------------------------------------------------

## 13. Common boot problems and where they occur

  -----------------------------------------------------------------------
  Symptom                             Stage worth investigating
  ----------------------------------- -----------------------------------
  Laptop does not power on            Power, battery, motherboard or
                                      hardware

  "No bootable device"                UEFI boot entries, boot order or
                                      storage

  GRUB menu or GRUB rescue prompt     GRUB configuration or bootloader
                                      files

  Kernel panic                        Kernel, drivers or hardware

  "Unable to find/mount root          Initramfs, storage drivers,
  filesystem"                         filesystem or root-device
                                      configuration

  Emergency mode                      Filesystem mounts, `/etc/fstab`,
                                      storage or failed dependencies

  System boots but no graphical login Display manager, graphics driver or
  appears                             graphical target

  Login succeeds but desktop does not User session, GNOME or
  load                                graphics/session components
  -----------------------------------------------------------------------

Useful logs:

``` bash
journalctl -b
journalctl -b -p err
systemctl --failed
```

------------------------------------------------------------------------

## 14. Key terms

  Term                  Meaning
  --------------------- ----------------------------------------------------------
  Firmware              Low-level software stored on hardware, such as UEFI
  UEFI                  Modern PC firmware interface
  ESP                   EFI System Partition containing EFI boot files
  Bootloader            Program that loads the operating-system kernel
  GRUB                  Common Linux bootloader
  Kernel                Core of the operating system
  Driver                Code that allows the kernel to communicate with a device
  Initramfs             Temporary early-userspace filesystem in RAM
  Root filesystem       Filesystem mounted at `/`
  Mount                 Make a filesystem accessible at a directory
  Userspace             Environment where ordinary programs and services run
  Process               A running instance of a program
  PID                   Process ID
  PPID                  Parent Process ID
  systemd               Init system and service manager
  Service               A background program managed as a service
  Target                A systemd unit representing a desired system state
  Display manager       Program that provides a graphical login screen
  Desktop environment   Graphical environment used after login

------------------------------------------------------------------------

## 15. The most important mental model

Do not think of booting as one program magically starting Ubuntu. It is
a chain of hand-offs:

1.  **Power circuitry** makes startup possible.
2.  **CPU and UEFI** initialize the machine and choose a boot entry.
3.  **Bootloader** loads the kernel and initramfs.
4.  **Kernel** initializes core operating-system facilities.
5.  **Initramfs** helps the kernel reach the real root filesystem.
6.  **systemd** starts and manages userspace services.
7.  **Display manager** provides graphical login.
8.  **Desktop session** gives the user the graphical Ubuntu environment.

If you understand who is responsible at each hand-off, Linux boot
troubleshooting becomes much easier.
