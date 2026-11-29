<p align="center">
  <img src="../../media/images/Linux/Day-11/image_01.png" alt="RootBound-Day-11">
</p>

# Day 11 — Disks and Filesystems

## Table of Contents

- [Day 11 — Disks and Filesystems](#day-11--disks-and-filesystems)
  - [Table of Contents](#table-of-contents)
  - [Disks and Block Devices](#disks-and-block-devices)
    - [Understanding Storage Devices](#understanding-storage-devices)
    - [Listing and Inspecting Disks](#listing-and-inspecting-disks)
    - [Working with Block Devices](#working-with-block-devices)
  - [Disk Partitioning](#disk-partitioning)
    - [Understanding Disk Partitions](#understanding-disk-partitions)
    - [Understanding Partition Tables (MBR and GPT)](#understanding-partition-tables-mbr-and-gpt)
    - [Creating and Managing Partitions](#creating-and-managing-partitions)
  - [Filesystems](#filesystems)
    - [Understanding Filesystems](#understanding-filesystems)
    - [Common Linux Filesystems](#common-linux-filesystems)
    - [Creating and Formatting Filesystems](#creating-and-formatting-filesystems)
    - [Checking and Repairing Filesystems](#checking-and-repairing-filesystems)
  - [Understanding Inodes](#understanding-inodes)
    - [What Are Inodes?](#what-are-inodes)
    - [Viewing Inode Information](#viewing-inode-information)
    - [Understanding Inode Limits](#understanding-inode-limits)
  - [Mounting and Unmounting Filesystems](#mounting-and-unmounting-filesystems)
    - [Understanding Mount Points](#understanding-mount-points)
    - [Mounting Filesystems](#mounting-filesystems)
    - [Unmounting Filesystems](#unmounting-filesystems)
    - [Managing Persistent Mounts with /etc/fstab](#managing-persistent-mounts-with-etcfstab)
  - [Logical Volume Management (LVM)](#logical-volume-management-lvm)
    - [Understanding LVM Architecture](#understanding-lvm-architecture)
    - [Managing Physical Volumes](#managing-physical-volumes)
    - [Managing Volume Groups](#managing-volume-groups)
    - [Managing Logical Volumes](#managing-logical-volumes)
    - [Extending and Resizing Logical Volumes](#extending-and-resizing-logical-volumes)
  - [Adding and Managing Disks](#adding-and-managing-disks)
    - [Identifying New Disks](#identifying-new-disks)
    - [Preparing Disks for Use](#preparing-disks-for-use)
    - [Expanding Existing Storage](#expanding-existing-storage)
  - [Swap Space](#swap-space)
    - [Understanding Swap Space](#understanding-swap-space)
    - [Creating and Managing Swap Files](#creating-and-managing-swap-files)
    - [Managing Swap Partitions](#managing-swap-partitions)
    - [Configuring Persistent Swap](#configuring-persistent-swap)
  - [Summary](#summary)
  - [Best Practices](#best-practices)
  - [Additional Resources](#additional-resources)
  - [Booting Linux](#booting-linux)
    - [Understanding the Linux Boot Process](#understanding-the-linux-boot-process)
      - [1. What Is the Linux Boot Process?](#1-what-is-the-linux-boot-process)
      - [2. Firmware Initialization](#2-firmware-initialization)
      - [3. Power-On Self-Test (POST)](#3-power-on-self-test-post)
      - [4. Boot Device Selection](#4-boot-device-selection)
      - [5. Boot Loader Execution](#5-boot-loader-execution)
      - [6. Linux Kernel Initialization](#6-linux-kernel-initialization)
      - [7. Initial RAM Filesystem (initramfs)](#7-initial-ram-filesystem-initramfs)
      - [8. Mounting the Root Filesystem](#8-mounting-the-root-filesystem)
      - [9. Starting the Init System](#9-starting-the-init-system)
      - [10. Completing the Boot Process](#10-completing-the-boot-process)
    - [Understanding Boot Loaders](#understanding-boot-loaders)
      - [1. What Is a Boot Loader?](#1-what-is-a-boot-loader)
      - [2. Common Linux Boot Loaders](#2-common-linux-boot-loaders)
      - [3. BIOS and UEFI Boot Loader Differences](#3-bios-and-uefi-boot-loader-differences)
      - [4. Understanding the EFI System Partition](#4-understanding-the-efi-system-partition)
      - [5. Understanding Secure Boot](#5-understanding-secure-boot)
      - [6. Inspecting Boot Loader Information](#6-inspecting-boot-loader-information)
    - [Working with GRUB](#working-with-grub)
      - [1. What Is GRUB?](#1-what-is-grub)
      - [2. GRUB Configuration Files](#2-grub-configuration-files)
      - [3. Inspecting GRUB Configuration](#3-inspecting-grub-configuration)
      - [4. Understanding Important GRUB Settings](#4-understanding-important-grub-settings)
      - [5. Updating GRUB Configuration](#5-updating-grub-configuration)
      - [6. Managing GRUB Boot Menu Entries](#6-managing-grub-boot-menu-entries)
      - [7. Accessing the GRUB Menu](#7-accessing-the-grub-menu)
      - [8. Understanding GRUB Recovery Mode](#8-understanding-grub-recovery-mode)
      - [9. Installing or Repairing GRUB](#9-installing-or-repairing-grub)
    - [Understanding Kernel Boot Parameters](#understanding-kernel-boot-parameters)
      - [1. What Are Kernel Boot Parameters?](#1-what-are-kernel-boot-parameters)
      - [2. Inspecting Current Kernel Parameters](#2-inspecting-current-kernel-parameters)
      - [3. Common Kernel Boot Parameters](#3-common-kernel-boot-parameters)
      - [4. Understanding the `root=` Parameter](#4-understanding-the-root-parameter)
      - [5. Understanding `quiet` and `splash`](#5-understanding-quiet-and-splash)
      - [6. Understanding `systemd.unit=`](#6-understanding-systemdunit)
      - [7. Temporarily Modifying Kernel Parameters](#7-temporarily-modifying-kernel-parameters)
      - [8. Permanently Modifying Kernel Parameters](#8-permanently-modifying-kernel-parameters)
      - [9. Understanding Kernel Parameter Risks](#9-understanding-kernel-parameter-risks)
    - [Managing Boot Targets and Runlevels](#managing-boot-targets-and-runlevels)
      - [1. Understanding systemd Targets](#1-understanding-systemd-targets)
      - [2. Common systemd Targets](#2-common-systemd-targets)
      - [3. Understanding Traditional Runlevels](#3-understanding-traditional-runlevels)
      - [4. Runlevel and systemd Target Mapping](#4-runlevel-and-systemd-target-mapping)
      - [5. Checking the Current System Target](#5-checking-the-current-system-target)
      - [6. Changing the Default Boot Target](#6-changing-the-default-boot-target)
      - [7. Switching Targets Without Rebooting](#7-switching-targets-without-rebooting)
      - [8. Understanding Rescue and Emergency Modes](#8-understanding-rescue-and-emergency-modes)
      - [9. Understanding Shutdown and Reboot Targets](#9-understanding-shutdown-and-reboot-targets)
    - [Troubleshooting Boot Problems](#troubleshooting-boot-problems)
      - [1. Understanding Common Boot Problems](#1-understanding-common-boot-problems)
      - [2. Understanding Common Boot Failure Symptoms](#2-understanding-common-boot-failure-symptoms)
      - [3. Investigating Boot Logs](#3-investigating-boot-logs)
      - [4. Inspecting Kernel Messages](#4-inspecting-kernel-messages)
      - [5. Troubleshooting GRUB Problems](#5-troubleshooting-grub-problems)
      - [6. Troubleshooting Initramfs Problems](#6-troubleshooting-initramfs-problems)
      - [7. Troubleshooting `/etc/fstab` Problems](#7-troubleshooting-etcfstab-problems)
      - [8. Troubleshooting Failed systemd Services](#8-troubleshooting-failed-systemd-services)
      - [9. Using Recovery Environments](#9-using-recovery-environments)
      - [10. A Practical Boot Troubleshooting Workflow](#10-a-practical-boot-troubleshooting-workflow)
  - [System Logs](#system-logs)
    - [Understanding Linux System Logs](#understanding-linux-system-logs)
      - [1. What Are System Logs?](#1-what-are-system-logs)
      - [2. Linux Logging Architecture](#2-linux-logging-architecture)
      - [3. Understanding Logging Facilities](#3-understanding-logging-facilities)
      - [4. Understanding Log Priorities](#4-understanding-log-priorities)
      - [5. Common Linux Log Files](#5-common-linux-log-files)
      - [6. Inspecting the Log Directory](#6-inspecting-the-log-directory)
      - [7. Understanding Binary Log Files](#7-understanding-binary-log-files)
      - [8. Understanding Security and Log Permissions](#8-understanding-security-and-log-permissions)
    - [Working with systemd Journal](#working-with-systemd-journal)
      - [1. Understanding systemd-journald](#1-understanding-systemd-journald)
      - [2. Understanding Journal Storage](#2-understanding-journal-storage)
      - [3. Inspecting Journal Configuration](#3-inspecting-journal-configuration)
      - [4. Enabling Persistent Journal Storage](#4-enabling-persistent-journal-storage)
      - [5. Understanding journalctl](#5-understanding-journalctl)
      - [6. Inspecting Logs from a Specific Service](#6-inspecting-logs-from-a-specific-service)
      - [7. Understanding Journal Boot Identifiers](#7-understanding-journal-boot-identifiers)
      - [8. Understanding Journal Disk Usage](#8-understanding-journal-disk-usage)
      - [9. Forward Secure Sealing](#9-forward-secure-sealing)
    - [Viewing and Filtering System Logs](#viewing-and-filtering-system-logs)
      - [1. Using cat to Display Log Files](#1-using-cat-to-display-log-files)
      - [2. Using less to Read Large Logs](#2-using-less-to-read-large-logs)
      - [3. Using grep to Search Logs](#3-using-grep-to-search-logs)
      - [4. Using journalctl to Filter by Priority](#4-using-journalctl-to-filter-by-priority)
      - [5. Filtering Logs by Time](#5-filtering-logs-by-time)
      - [6. Filtering Logs by Process and User](#6-filtering-logs-by-process-and-user)
      - [7. Combining Log Filtering Commands](#7-combining-log-filtering-commands)
      - [8. Using awk to Analyze Log Data](#8-using-awk-to-analyze-log-data)
    - [Monitoring Logs in Real Time](#monitoring-logs-in-real-time)
      - [1. Understanding Real-Time Log Monitoring](#1-understanding-real-time-log-monitoring)
      - [2. Using tail to Monitor Log Files](#2-using-tail-to-monitor-log-files)
      - [3. Understanding tail -F](#3-understanding-tail--f)
      - [4. Monitoring the systemd Journal](#4-monitoring-the-systemd-journal)
      - [5. Monitoring Multiple Services](#5-monitoring-multiple-services)
      - [6. Monitoring Authentication Events](#6-monitoring-authentication-events)
      - [7. Monitoring Kernel Messages](#7-monitoring-kernel-messages)
      - [8. Stopping and Managing Log Monitoring](#8-stopping-and-managing-log-monitoring)
    - [Understanding Log Rotation](#understanding-log-rotation)
      - [1. What Is Log Rotation?](#1-what-is-log-rotation)
      - [2. Understanding the Log Rotation Process](#2-understanding-the-log-rotation-process)
      - [3. Understanding logrotate](#3-understanding-logrotate)
      - [4. Inspecting Logrotate Configuration](#4-inspecting-logrotate-configuration)
      - [5. Understanding Common Logrotate Directives](#5-understanding-common-logrotate-directives)
      - [6. Understanding Log Rotation Scheduling](#6-understanding-log-rotation-scheduling)
      - [7. Testing Logrotate Configuration](#7-testing-logrotate-configuration)
      - [8. Creating a Custom Logrotate Configuration](#8-creating-a-custom-logrotate-configuration)
    - [Analyzing Logs for Troubleshooting](#analyzing-logs-for-troubleshooting)
      - [1. Why Log Analysis Is Important](#1-why-log-analysis-is-important)
      - [2. Identifying Error Messages](#2-identifying-error-messages)
      - [3. Investigating Boot Failures](#3-investigating-boot-failures)
      - [4. Investigating Authentication Failures](#4-investigating-authentication-failures)
      - [5. Investigating Service Failures](#5-investigating-service-failures)
      - [6. Investigating Storage Problems](#6-investigating-storage-problems)
      - [7. Investigating Network Problems](#7-investigating-network-problems)
      - [8. Understanding Log Timestamps](#8-understanding-log-timestamps)
      - [9. Correlating Events Across Multiple Logs](#9-correlating-events-across-multiple-logs)
      - [10. Creating a Basic Log Analysis Workflow](#10-creating-a-basic-log-analysis-workflow)
      - [11. Basic Log Analysis Example](#11-basic-log-analysis-example)
      - [12. Best Practices for Log Analysis](#12-best-practices-for-log-analysis)
  - [Summary](#summary-1)
  - [Best Practices](#best-practices-1)
    - [Boot Management](#boot-management)
    - [System Logging](#system-logging)
  - [Additional Resources](#additional-resources-1)
    - [Linux Boot Process and Boot Loaders](#linux-boot-process-and-boot-loaders)
    - [System Logs and Log Management](#system-logs-and-log-management)
  - [Practical Exercises](#practical-exercises)
    - [Exercise 1 — Inspecting Disks and Block Devices](#exercise-1--inspecting-disks-and-block-devices)
    - [Exercise 2 — Working with Block Devices](#exercise-2--working-with-block-devices)
    - [Exercise 3 — Understanding Disk Partitioning](#exercise-3--understanding-disk-partitioning)
    - [Exercise 4 — Creating and Managing Partitions](#exercise-4--creating-and-managing-partitions)
    - [Exercise 5 — Creating and Managing Filesystems](#exercise-5--creating-and-managing-filesystems)
    - [Exercise 6 — Checking and Repairing Filesystems](#exercise-6--checking-and-repairing-filesystems)
    - [Exercise 7 — Understanding Inodes](#exercise-7--understanding-inodes)
    - [Exercise 8 — Mounting and Unmounting Filesystems](#exercise-8--mounting-and-unmounting-filesystems)
    - [Exercise 9 — Managing Persistent Mounts with /etc/fstab](#exercise-9--managing-persistent-mounts-with-etcfstab)
    - [Exercise 10 — Working with Logical Volume Management (LVM)](#exercise-10--working-with-logical-volume-management-lvm)
    - [Exercise 11 — Extending and Resizing Logical Volumes](#exercise-11--extending-and-resizing-logical-volumes)
    - [Exercise 12 — Adding and Managing Disks](#exercise-12--adding-and-managing-disks)
    - [Exercise 13 — Understanding and Managing Swap Space](#exercise-13--understanding-and-managing-swap-space)
    - [Exercise 14 — Storage Monitoring and Troubleshooting](#exercise-14--storage-monitoring-and-troubleshooting)
    - [Exercise 15 — Final Challenge: Linux Storage Administration](#exercise-15--final-challenge-linux-storage-administration)
    - [Exercise 16 — Knowledge Check](#exercise-16--knowledge-check)

---


## Disks and Block Devices

Linux systems use storage devices to store operating systems, applications, configuration files, logs, and user data. Understanding how Linux identifies and manages storage devices is an essential skill for system administration.

Before working with partitions or filesystems, it is important to understand the difference between physical storage devices, block devices, partitions, and filesystems.

### Understanding Storage Devices

A storage device is a hardware or virtual component used to store data. Linux supports different types of storage devices, including:

- **Hard Disk Drives (HDDs):** Traditional magnetic storage devices that use rotating platters to store data.
- **Solid State Drives (SSDs):** Storage devices that use flash memory and provide faster access times than traditional HDDs.
- **NVMe Drives:** High-performance SSDs that communicate through the NVMe protocol, usually over PCIe.
- **USB Storage Devices:** External storage devices connected through USB interfaces.
- **Virtual Disks:** Storage devices presented by virtual machines or virtualization platforms.
- **Network Storage:** Storage accessed over a network, such as NFS, iSCSI, and other network-based storage solutions.

Linux represents storage devices through device files, usually located in the `/dev` directory.

Common device naming conventions include:

| Device Type | Example | Description |
|---|---|---|
| SATA/SCSI Disk | `/dev/sda` | First detected disk |
| SATA/SCSI Partition | `/dev/sda1` | First partition on `/dev/sda` |
| NVMe Disk | `/dev/nvme0n1` | First NVMe namespace |
| NVMe Partition | `/dev/nvme0n1p1` | First partition on an NVMe namespace |
| Virtual Disk | `/dev/vda` | Common virtual machine disk |
| Loop Device | `/dev/loop0` | Block device backed by a file |
| RAM Disk | `/dev/ram0` | RAM-backed block device |

Device names are assigned by the kernel and may change depending on hardware detection order. For persistent identification, Linux provides UUIDs, filesystem labels, and stable identifiers under `/dev/disk/`.

**Understanding Block Devices**

A block device is a device that allows data to be read or written in fixed-size blocks. Unlike character devices, which handle data as a stream of bytes, block devices support random access to stored data.

Examples include:

- Hard disk drives.
- Solid state drives.
- USB flash drives.
- Disk partitions.
- Loop devices.
- Device Mapper devices.

Block devices are commonly identified by their major and minor device numbers.

- **Major Number:** Identifies the device driver responsible for handling the device.
- **Minor Number:** Identifies a particular device or partition managed by that driver.

You can inspect device numbers using:

```bash
ls -l /dev/sda
```

Example output:

```text
brw-rw---- 1 root disk 8, 0 Nov 28 10:00 /dev/sda
```

The `b` at the beginning indicates that `/dev/sda` is a block device. The numbers `8` and `0` represent its major and minor numbers.

### Listing and Inspecting Disks

Linux provides several commands for identifying storage devices and inspecting their properties.

**1. Using lsblk**

The `lsblk` command displays block devices in a tree-like structure.

```bash
lsblk
```

Example output:

```text
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   100G  0 disk
├─sda1   8:1    0    50G  0 part /
└─sda2   8:2    0    50G  0 part /home
sdb      8:16   0    50G  0 disk
```

Useful options:

```bash
lsblk -f
```

Displays filesystem information, including filesystem types, labels, UUIDs, and mount points.

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

Displays selected columns.

```bash
lsblk -p
```

Displays full device paths.

**2. Using fdisk**

The `fdisk` command can display partition information and manage partition tables.

To inspect all available disks and partitions:

```bash
sudo fdisk -l
```

To inspect a specific disk:

```bash
sudo fdisk -l /dev/sda
```

Be careful when using interactive partitioning commands because incorrect changes can make existing data inaccessible.

**3. Using blkid**

The `blkid` command identifies block devices and displays filesystem metadata.

```bash
sudo blkid
```

Example output:

```text
/dev/sda1: UUID="a1b2c3d4-..." TYPE="ext4"
/dev/sda2: UUID="e5f6a7b8-..." TYPE="xfs"
```

You can inspect a specific device:

```bash
sudo blkid /dev/sda1
```

**4. Using df**

The `df` command reports available and used space on mounted filesystems.

```bash
df -h
```

Useful options:

```bash
df -hT
```

Displays filesystem types and human-readable sizes.

```bash
df -i
```

Displays inode usage instead of storage capacity.

**5. Using parted**

The `parted` utility can inspect and manage partition tables.

```bash
sudo parted -l
```

To inspect a specific disk:

```bash
sudo parted /dev/sda print
```

**6. Inspecting Disk Information**

Linux exposes hardware and device information through several system interfaces.

```bash
cat /proc/partitions
```

Displays detected partitions and block devices.

```bash
ls -l /dev/disk/by-id/
```

Displays persistent device identifiers.

```bash
ls -l /dev/disk/by-uuid/
```

Displays links to devices identified by filesystem UUIDs.

For additional hardware information:

```bash
sudo lshw -class disk
```

The `lshw` utility may need to be installed separately.

### Working with Block Devices

Linux provides several tools for working with block devices.

**1. Checking Device Availability**

Before using a storage device, verify that Linux has detected it.

```bash
lsblk
```

You can also inspect kernel messages:

```bash
sudo dmesg | tail -n 30
```

On systems using systemd, kernel messages can also be inspected with:

```bash
sudo journalctl -k -n 30
```

These commands help identify newly connected disks and possible hardware errors.

**2. Reading Device Information**

The `blockdev` command provides low-level information about block devices.

```bash
sudo blockdev --getsize64 /dev/sda
```

Returns the device size in bytes.

```bash
sudo blockdev --getss /dev/sda
```

Displays the logical sector size.

```bash
sudo blockdev --getpbsz /dev/sda
```

Displays the physical block size.

**3. Checking Read-Only Status**

A block device can be marked as read-only.

```bash
sudo blockdev --getro /dev/sda
```

A result of `1` indicates read-only mode, while `0` indicates read-write mode.

You can change the block device read-only flag:

```bash
sudo blockdev --setro /dev/sda
```

To restore read-write mode:

```bash
sudo blockdev --setrw /dev/sda
```

These commands affect the block device's current kernel-level read-only setting. They do not replace filesystem permissions or hardware write protection.

**4. Managing Loop Devices**

A loop device allows a regular file to be accessed as a block device.

For example, create an empty disk image:

```bash
truncate -s 1G disk.img
```

Associate the image with an available loop device:

```bash
sudo losetup -fP disk.img
```

Display active loop devices:

```bash
losetup -a
```

Inspect the resulting block device:

```bash
lsblk
```

Detach the loop device when it is no longer needed:

```bash
sudo losetup -d /dev/loop0
```

Replace `/dev/loop0` with the actual device assigned by the system.

Loop devices are useful for testing partition tables, filesystems, and storage configurations without modifying physical disks.

---

## Disk Partitioning

Disk partitioning is the process of dividing a physical or virtual storage device into separate logical sections called partitions.

Partitions allow a disk to be organized into independent storage areas. Each partition can contain a filesystem, swap space, or another storage structure.

### Understanding Disk Partitions

A partition is a defined region of a storage device that can be used independently of other regions.

For example, a disk may contain:

- A root partition for the Linux operating system.
- A home partition for user data.
- A swap partition for virtual memory.
- An EFI System Partition for UEFI boot files.
- A separate partition for application data or backups.

Consider the following disk layout:

```text
/dev/sda
├── /dev/sda1    EFI System Partition
├── /dev/sda2    Root Filesystem
├── /dev/sda3    Home Filesystem
└── /dev/sda4    Swap Partition
```

Partitions are useful because they provide:

- Storage organization.
- Separation between system and user data.
- Independent filesystem configurations.
- Different mount points.
- Flexible storage allocation.
- Support for multiple operating systems.

**Primary, Extended, and Logical Partitions**

The traditional MBR partitioning scheme supports up to four primary partition entries.

One of these entries can be an extended partition, which acts as a container for logical partitions.

- **Primary Partition:** A partition defined directly in the MBR partition table.
- **Extended Partition:** A special MBR partition that contains logical partitions.
- **Logical Partition:** A partition created inside an extended partition.

GPT does not use the traditional primary, extended, and logical partition distinction.

### Understanding Partition Tables (MBR and GPT)

A partition table stores information about how a disk is divided into partitions.

Two common partition table formats are MBR and GPT.

**1. Master Boot Record (MBR)**

MBR is an older partitioning scheme commonly associated with traditional BIOS-based systems.

Its main characteristics include:

- Stored in the first sector of the disk.
- Supports up to four primary partition entries.
- Supports logical partitions through an extended partition.
- Uses 32-bit sector addressing.
- With traditional 512-byte sectors, supports disks up to approximately 2 TiB.
- Stores bootloader-related information in the first sector.

MBR has limitations when working with modern large-capacity disks.

**2. GUID Partition Table (GPT)**

GPT is the modern partitioning scheme commonly used with UEFI-based systems.

Its main characteristics include:

- Supports large storage devices.
- Usually supports up to 128 partitions in common implementations.
- Uses globally unique identifiers for partitions.
- Stores a primary and backup partition table.
- Includes checksums to help detect partition table corruption.
- Supports an EFI System Partition for UEFI booting.

GPT is generally preferred for modern systems.

**3. Comparing MBR and GPT**

| Feature | MBR | GPT |
|---|---|---|
| Partition Entries | 4 primary | Usually 128 |
| Disk Size | About 2 TiB with 512-byte sectors | Much larger |
| Backup Table | No standard backup | Yes |
| Integrity Checks | Limited | CRC checksums |
| Partition Identification | Partition type codes | Unique GUIDs |
| Firmware Association | Commonly BIOS | Commonly UEFI |
| Modern Usage | Legacy systems | Modern systems |

**4. Inspecting Partition Tables**

Use `fdisk` to inspect a disk:

```bash
sudo fdisk -l /dev/sda
```

Use `parted` to display partition table information:

```bash
sudo parted /dev/sda print
```

To identify the partition table type, look for:

```text
Partition Table: gpt
```

or:

```text
Partition Table: msdos
```

The `msdos` label refers to the traditional MBR partition table.

### Creating and Managing Partitions

Linux provides several utilities for creating, modifying, and deleting partitions.

Common partitioning tools include:

- `fdisk`: Interactive partition management, commonly used with MBR and GPT.
- `parted`: Supports GPT and MBR partition tables.
- `gdisk`: Specialized GPT partition management.
- `cfdisk`: Terminal-based interactive partition editor.

**1. Creating a GPT Partition Table**

The following example uses a loop device to demonstrate partitioning safely.

First, create a disk image:

```bash
truncate -s 2G partition-test.img
```

Associate it with a loop device:

```bash
sudo losetup --find --show partition-test.img
```

Assume the command returns `/dev/loop0`.

Create a GPT partition table:

```bash
sudo parted /dev/loop0 mklabel gpt
```

This operation replaces the existing partition table. It should only be performed on a test device.

**2. Creating a Partition with parted**

Create a partition occupying the first half of the disk:

```bash
sudo parted /dev/loop0 mkpart primary ext4 1MiB 50%
```

Create a second partition:

```bash
sudo parted /dev/loop0 mkpart primary ext4 50% 100%
```

Display the partition layout:

```bash
sudo parted /dev/loop0 print
```

Ask the kernel to reread the partition table:

```bash
sudo partprobe /dev/loop0
```

For loop devices, the `-P` option to `losetup` or an appropriate partition rescan may also be required.

**3. Creating Partitions with fdisk**

You can use `fdisk` interactively:

```bash
sudo fdisk /dev/sdb
```

Common interactive commands include:

| Command | Description |
|---|---|
| `m` | Display help |
| `p` | Print partition table |
| `n` | Create a new partition |
| `d` | Delete a partition |
| `t` | Change partition type |
| `l` | List partition types |
| `w` | Write changes and exit |
| `q` | Exit without saving changes |

For example, entering `n` starts the process of creating a new partition.

Always review the proposed partition layout before writing changes.

**4. Creating Partitions with cfdisk**

The `cfdisk` utility provides a menu-driven interface.

```bash
sudo cfdisk /dev/sdb
```

It allows you to:

- Create partitions.
- Delete partitions.
- Resize partitions.
- Change partition types.
- Write partition table changes.

**5. Deleting Partitions**

Using `parted`:

```bash
sudo parted /dev/sdb rm 2
```

This removes partition number 2 from the partition table.

Using `fdisk`:

```bash
sudo fdisk /dev/sdb
```

Then enter `d`, select the partition, and use `w` to save.

**Important Safety Notes**

Partitioning operations can make data inaccessible or destroy existing filesystems.

Before modifying a disk:

1. Confirm the correct device using `lsblk`.
2. Verify that important data is backed up.
3. Ensure that partitions are not mounted or actively used.
4. Never modify a disk containing critical data without a recovery plan.
5. Do not assume that changing a partition table automatically resizes the filesystem.

---

## Filesystems

A filesystem defines how data is organized, stored, retrieved, and managed on a storage device.

After creating a partition, a filesystem is usually created on it before it can be used for ordinary file storage.

### Understanding Filesystems

A filesystem manages the relationship between filenames, directories, file metadata, and the actual data stored on a device.

It provides structures and mechanisms for:

- Creating and deleting files.
- Organizing directories.
- Storing file metadata.
- Managing storage allocation.
- Tracking available disk space.
- Enforcing file permissions.
- Supporting file access and recovery.
- Maintaining filesystem consistency.

**Filesystem Components**

Most Linux filesystems manage several important structures:

- **Superblock:** Stores essential filesystem information, such as filesystem size, state, and metadata.
- **Inodes:** Store file metadata and references to file data.
- **Data Blocks:** Store the actual contents of files and directories.
- **Directories:** Map filenames to inode numbers.
- **Allocation Structures:** Track which blocks and inodes are available or in use.

The exact implementation depends on the filesystem type.

**Filesystem vs. Partition**

A partition and a filesystem are not the same thing.

- A partition defines a region of a disk.
- A filesystem organizes data within a storage area.
- A partition can contain a filesystem.
- Some filesystems can span multiple devices.
- Some storage systems use layers such as LVM between partitions and filesystems.

For example:

```text
Physical Disk
    |
    └── Partition
          |
          └── Filesystem
                |
                └── Files and Directories
```

### Common Linux Filesystems

Linux supports several filesystem types, each designed for different workloads and requirements.

**1. ext4 (Fourth Extended Filesystem)**

`ext4` is one of the most widely used Linux filesystems.

Features include:

- Journaling support.
- Extents for efficient storage allocation.
- Large file and filesystem support.
- Delayed allocation.
- Backward compatibility with earlier ext filesystems.
- Reliable general-purpose performance.

It is commonly used for Linux root and data partitions.

**2. XFS**

XFS is a high-performance journaling filesystem designed for scalability.

Features include:

- Excellent performance with large files.
- Efficient parallel I/O operations.
- Support for large filesystems.
- Metadata journaling.
- Online filesystem growth.

XFS is commonly used on servers and systems handling large amounts of data.

A notable limitation is that XFS does not support shrinking a filesystem.

**3. Btrfs**

Btrfs is a modern copy-on-write filesystem with advanced storage management capabilities.

Features include:

- Copy-on-write architecture.
- Filesystem snapshots.
- Subvolumes.
- Checksumming for data and metadata.
- Compression.
- Built-in RAID capabilities.
- Online resizing.

Btrfs is useful for systems requiring snapshots, flexible storage management, and data integrity features.

**4. FAT32**

FAT32 is an older filesystem supported by many operating systems and devices.

Features include:

- Broad compatibility.
- Simple structure.
- Support across Linux, Windows, and macOS.

Limitations include:

- Maximum individual file size of approximately 4 GiB.
- Limited permission and ownership support.
- No native journaling.

It is commonly used for removable storage devices.

**5. exFAT**

exFAT is designed for flash storage devices and supports large files.

Features include:

- Support for files larger than 4 GiB.
- Broad compatibility with modern operating systems.
- Suitable for USB drives and SD cards.
- Less filesystem overhead than many advanced filesystems.

**6. Swap**

Swap is a dedicated storage area used by Linux for virtual memory.

It can be implemented as a partition or a file. Swap is not an ordinary filesystem used for storing regular files.

**Filesystem Comparison**

| Filesystem | Main Characteristics | Common Usage |
|---|---|---|
| ext4 | Journaling, stable, general-purpose | Linux systems |
| XFS | Scalable, high-performance | Servers and large storage |
| Btrfs | Snapshots, checksums, CoW | Advanced Linux storage |
| FAT32 | Broad compatibility | Removable media |
| exFAT | Large file support | USB drives and SD cards |
| Swap | Virtual memory storage | System memory management |

### Creating and Formatting Filesystems

After creating a partition, you can create a filesystem on it using filesystem-specific utilities.

This process is commonly called formatting.

**Important:** Formatting a device or partition replaces its existing filesystem structures and can destroy access to existing data. Always verify the target device.

**1. Creating an ext4 Filesystem**

Use `mkfs.ext4`:

```bash
sudo mkfs.ext4 /dev/sdb1
```

Assign a filesystem label:

```bash
sudo mkfs.ext4 -L DataDisk /dev/sdb1
```

**2. Creating an XFS Filesystem**

Use `mkfs.xfs`:

```bash
sudo mkfs.xfs /dev/sdb1
```

Assign a label:

```bash
sudo mkfs.xfs -L DataDisk /dev/sdb1
```

**3. Creating a Btrfs Filesystem**

Use `mkfs.btrfs`:

```bash
sudo mkfs.btrfs /dev/sdb1
```

Assign a label:

```bash
sudo mkfs.btrfs -L DataDisk /dev/sdb1
```

**4. Creating a FAT32 Filesystem**

Use `mkfs.fat`:

```bash
sudo mkfs.fat -F 32 /dev/sdb1
```

**5. Creating an exFAT Filesystem**

Use `mkfs.exfat`:

```bash
sudo mkfs.exfat /dev/sdb1
```

The required utilities may need to be installed separately.

**6. Checking Filesystem Information**

Use `blkid`:

```bash
sudo blkid /dev/sdb1
```

Use `lsblk`:

```bash
lsblk -f
```

Use `file` to inspect a device:

```bash
sudo file -s /dev/sdb1
```

**7. Changing Filesystem Labels**

For ext4:

```bash
sudo e2label /dev/sdb1 DataDisk
```

For XFS:

```bash
sudo xfs_admin -L DataDisk /dev/sdb1
```

For FAT:

```bash
sudo fatlabel /dev/sdb1 USB
```

For exFAT:

```bash
sudo exfatlabel /dev/sdb1 USB
```

For Btrfs:

```bash
sudo btrfs filesystem label /mnt/data DataDisk
```

Some label operations require the filesystem to be unmounted.

### Checking and Repairing Filesystems

Filesystem errors can occur because of unexpected shutdowns, hardware failures, interrupted writes, or storage problems.

Linux provides filesystem-specific utilities for checking and repairing filesystem structures.

**1. Checking ext4 Filesystems**

Use `fsck`:

```bash
sudo fsck /dev/sdb1
```

For ext filesystems, you can use:

```bash
sudo e2fsck -f /dev/sdb1
```

The `-f` option forces a filesystem check.

To automatically answer yes to repair prompts:

```bash
sudo e2fsck -y /dev/sdb1
```

Use automatic repair options carefully because they may modify filesystem metadata.

**2. Checking XFS Filesystems**

XFS provides `xfs_repair`:

```bash
sudo xfs_repair /dev/sdb1
```

A dry-run inspection can be performed with:

```bash
sudo xfs_repair -n /dev/sdb1
```

XFS filesystems should generally be unmounted before repair.

If the XFS log is dirty, a normal repair may require replaying the log by mounting and cleanly unmounting the filesystem first.

**3. Checking Btrfs Filesystems**

Btrfs provides a filesystem check utility:

```bash
sudo btrfs check /dev/sdb1
```

A read-only check is the default.

Be extremely careful with repair options such as `--repair`. They are intended for specific recovery situations and can cause additional damage if used incorrectly.

For mounted Btrfs filesystems, use supported online scrub operations when appropriate.

**4. Using fsck**

The `fsck` command is a general frontend for filesystem-specific checking utilities.

```bash
sudo fsck -A
```

Checks filesystems listed in `/etc/fstab`, subject to their configured checking options.

```bash
sudo fsck -N /dev/sdb1
```

Displays what would be executed without running the check.

The actual repair operation depends on the filesystem-specific utility.

**5. Checking Disk Health**

Filesystem checks do not necessarily detect physical disk failures.

The `smartctl` utility from the smartmontools package can inspect supported storage devices.

```bash
sudo smartctl -a /dev/sda
```

Run a short self-test:

```bash
sudo smartctl -t short /dev/sda
```

Inspect the test results:

```bash
sudo smartctl -l selftest /dev/sda
```

Device support and available SMART attributes vary.

**Important Safety Notes**

- Never run filesystem repair tools on a mounted filesystem unless the specific tool explicitly supports that operation.
- Back up important data before repairing damaged filesystems.
- Do not run `mkfs` when you intend to check or repair a filesystem.
- Hardware problems should be investigated separately from filesystem errors.

---

## Understanding Inodes

Inodes are a fundamental part of many Linux filesystems. They store metadata about files and directories and help the filesystem locate the data associated with them.

Understanding inodes is important for troubleshooting storage problems, managing file metadata, and understanding how Linux handles hard links.

### What Are Inodes?

An inode, short for index node, is a data structure used by Unix-like filesystems to store information about a filesystem object.

An inode typically stores:

- File type.
- File permissions.
- User ID (UID).
- Group ID (GID).
- File size.
- Number of hard links.
- Timestamps.
- Pointers or references to file data blocks.

An inode does not normally store the filename itself.

Instead, directory entries associate filenames with inode numbers.

**Understanding the Relationship Between Files and Inodes**

Consider a directory containing two files:

```text
/home/user/
├── file1.txt
└── file2.txt
```

The directory stores mappings between filenames and inode numbers.

```text
file1.txt  →  Inode 1001
file2.txt  →  Inode 1002
```

The inodes store metadata and references to the actual file data.

**Inodes and Hard Links**

Multiple filenames can refer to the same inode.

For example:

```bash
touch file1.txt
ln file1.txt file2.txt
```

Both filenames refer to the same inode.

```text
file1.txt ─┐
           ├── Inode 1001
file2.txt ─┘
```

The filesystem keeps track of the number of hard links associated with the inode.

When the final hard link is removed and no process has the file open, the filesystem can reclaim the inode and its associated data blocks.

**Important Inode Characteristics**

- Each filesystem maintains its own inode namespace.
- Inode numbers are unique within a filesystem, not necessarily across the entire system.
- Filenames are stored in directory entries, not directly in inodes.
- Symbolic links have their own inode.
- Hard links share the same inode.
- Not all filesystems expose or manage inodes in exactly the same way.

### Viewing Inode Information

Linux provides several commands for inspecting inode information.

**1. Using ls -i**

The `ls -i` command displays inode numbers.

```bash
ls -i
```

Example output:

```text
1001 file1.txt
1002 file2.txt
1003 notes.txt
```

To display inode numbers in long listing format:

```bash
ls -li
```

**2. Using stat**

The `stat` command displays detailed file metadata.

```bash
stat file1.txt
```

Example output:

```text
File: file1.txt
Size: 1024
Inode: 1001
Links: 2
Access: (0644/-rw-r--r--)
Uid: (1000/user)
Gid: (1000/user)
```

This information includes the inode number, file size, permissions, ownership, and link count.

**3. Using find**

You can search for files using inode numbers.

```bash
find /home/user -inum 1001
```

To search for files with multiple hard links:

```bash
find /home/user -type f -links +1
```

**4. Displaying Filesystem Inode Usage**

Use `df -i`:

```bash
df -i
```

Example output:

```text
Filesystem      Inodes  IUsed  IFree IUse% Mounted on
/dev/sda1      6553600 120000 6433600    2% /
```

This command displays the total number of inodes, used inodes, available inodes, and inode usage percentage.

### Understanding Inode Limits

Many traditional Linux filesystems allocate a finite number of inodes when the filesystem is created.

This means a filesystem can run out of inodes even when it still has free disk space.

**1. Understanding Inode Exhaustion**

Imagine a filesystem with:

- 100 GB of total storage.
- 95 GB of available storage.
- 1 million total inodes.
- 1 million used inodes.

In this situation, the filesystem has plenty of free storage capacity but cannot create additional files because all available inodes have been consumed.

This condition is known as inode exhaustion.

**2. Checking Inode Usage**

Use:

```bash
df -i
```

Look for filesystems with high inode usage.

**3. Finding Directories Containing Many Files**

Use:

```bash
find /var -xdev -type f | wc -l
```

This counts regular files under `/var` without crossing filesystem boundaries.

To identify directories containing large numbers of files:

```bash
find /var -xdev -type d -print0 |
while IFS= read -r -d '' dir; do
    count=$(find "$dir" -maxdepth 1 -type f | wc -l)
    printf "%8s %s\n" "$count" "$dir"
done | sort -nr | head
```

This example can help locate directories with large numbers of files.

**4. Handling Inode Exhaustion**

Possible solutions include:

- Removing unnecessary small files.
- Cleaning temporary directories.
- Reviewing application log rotation.
- Removing obsolete cache files.
- Identifying applications that generate excessive files.
- Migrating data to a filesystem with a suitable inode configuration.

On some filesystems, inode capacity is determined during filesystem creation and cannot simply be increased afterward.

For ext4, inode allocation is generally configured when the filesystem is created. Recreating the filesystem may be necessary to change its inode layout, which destroys existing filesystem data.

---

## Mounting and Unmounting Filesystems

In Linux, storage devices must generally be mounted before their filesystems can be accessed through the directory hierarchy.

Unlike some operating systems, Linux does not assign a separate drive letter to each storage device. Instead, filesystems are attached to directories called mount points.

### Understanding Mount Points

A mount point is an existing directory where a filesystem becomes accessible.

For example:

```text
/
├── home
├── var
├── mnt
│   └── data
└── media
```

A separate filesystem can be mounted at `/mnt/data`.

After mounting, the files stored on that filesystem become accessible through the directory.

**Common Mount Point Locations**

| Mount Point | Typical Purpose |
|---|---|
| `/` | Root filesystem |
| `/home` | User home directories |
| `/boot` | Boot-related files |
| `/boot/efi` | EFI System Partition |
| `/var` | Logs and variable application data |
| `/tmp` | Temporary files |
| `/mnt` | Temporary manual mounts |
| `/media` | Removable media |

**Inspecting Mounted Filesystems**

Use `mount`:

```bash
mount
```

Display mounted filesystems in a readable format:

```bash
findmnt
```

Inspect the root filesystem:

```bash
findmnt /
```

Display filesystem usage:

```bash
df -hT
```

**Understanding Mount Options**

Mount options control how a filesystem behaves when attached to the directory hierarchy.

Common options include:

- `defaults`: Uses a standard set of mount options.
- `ro`: Mounts the filesystem as read-only.
- `rw`: Mounts the filesystem as read-write.
- `noexec`: Prevents execution of binaries from the mounted filesystem.
- `nosuid`: Ignores set-user-ID and set-group-ID bits.
- `nodev`: Prevents device files from being interpreted as devices.
- `noatime`: Avoids updating access timestamps during reads.

These options can be specified with the `mount` command or in `/etc/fstab`.

### Mounting Filesystems

The `mount` command attaches a filesystem to a directory.

**1. Creating a Mount Point**

Create a directory:

```bash
sudo mkdir -p /mnt/data
```

**2. Mounting a Filesystem**

Mount a partition:

```bash
sudo mount /dev/sdb1 /mnt/data
```

The contents of `/dev/sdb1` are now accessible through `/mnt/data`.

**3. Mounting with a Specific Filesystem Type**

```bash
sudo mount -t ext4 /dev/sdb1 /mnt/data
```

The `-t` option specifies the filesystem type.

**4. Mounting as Read-Only**

```bash
sudo mount -o ro /dev/sdb1 /mnt/data
```

This mounts the filesystem in read-only mode.

**5. Mounting with Additional Options**

```bash
sudo mount -o noexec,nosuid,nodev /dev/sdb1 /mnt/data
```

This applies several security-related mount options.

**6. Mounting Using UUID**

Using UUIDs is generally more reliable than relying on device names.

First, identify the UUID:

```bash
sudo blkid /dev/sdb1
```

Then mount it:

```bash
sudo mount UUID="your-filesystem-uuid" /mnt/data
```

Replace the placeholder with the actual UUID.

**7. Verifying the Mount**

```bash
findmnt /mnt/data
```

Or:

```bash
df -hT /mnt/data
```

**8. Mounting Disk Images**

A disk image containing a filesystem can be mounted using a loop device:

```bash
sudo mount -o loop disk.img /mnt/image
```

This is useful for inspecting filesystem images without writing them to physical storage.

### Unmounting Filesystems

The `umount` command detaches a mounted filesystem from the directory hierarchy.

**1. Unmounting by Mount Point**

```bash
sudo umount /mnt/data
```

**2. Unmounting by Device**

```bash
sudo umount /dev/sdb1
```

**3. Checking Whether a Filesystem Is Mounted**

```bash
findmnt /mnt/data
```

**4. Understanding Busy Filesystems**

A filesystem cannot normally be unmounted while processes are actively using it.

For example, a terminal whose current directory is `/mnt/data` may prevent the filesystem from being unmounted.

To identify processes using a mount point:

```bash
sudo lsof +f -- /mnt/data
```

Alternatively:

```bash
sudo fuser -vm /mnt/data
```

Close the relevant applications or move processes out of the mounted directory before trying again.

**5. Lazy Unmounting**

```bash
sudo umount -l /mnt/data
```

A lazy unmount detaches the filesystem from the directory hierarchy immediately and completes cleanup when references are no longer in use.

It does not guarantee that all processes have stopped using the filesystem.

**6. Forced Unmounting**

```bash
sudo umount -f /mnt/data
```

Forced unmounting is mainly relevant to certain network filesystems and is not a general solution for local filesystem problems.

**Important:** Never disconnect a storage device before it has been safely unmounted. Doing so can cause data loss or filesystem corruption.

### Managing Persistent Mounts with /etc/fstab

The `/etc/fstab` file defines filesystems and swap areas that should be mounted or activated automatically during system startup.

It allows administrators to configure persistent mount points instead of manually mounting devices after every reboot.

**1. Understanding the fstab Structure**

Each entry in `/etc/fstab` contains six fields:

```text
<device> <mount-point> <filesystem-type> <options> <dump> <pass>
```

| Field | Description |
|---|---|
| Device | Device path, UUID, or LABEL |
| Mount Point | Directory where the filesystem is mounted |
| Filesystem Type | ext4, xfs, btrfs, swap, and others |
| Options | Mount configuration options |
| Dump | Legacy backup utility field |
| Pass | Filesystem check order during boot |

**2. Example fstab Entry**

```text
UUID=1234-abcd /mnt/data ext4 defaults 0 2
```

This entry means:

- Mount the filesystem identified by the specified UUID.
- Use `/mnt/data` as the mount point.
- Treat it as an ext4 filesystem.
- Apply default mount options.
- Do not use the legacy dump backup flag.
- Check it after the root filesystem during boot.

**3. Identifying UUIDs**

Use:

```bash
sudo blkid
```

Or:

```bash
lsblk -f
```

**4. Editing /etc/fstab**

Open the file:

```bash
sudo nano /etc/fstab
```

Add an entry using the correct device UUID and mount configuration.

Always back up the file before editing:

```bash
sudo cp /etc/fstab /etc/fstab.backup
```

**5. Testing fstab Configuration**

After editing the file, verify its syntax:

```bash
sudo findmnt --verify
```

Test mounting configured filesystems:

```bash
sudo mount -a
```

The `mount -a` command attempts to mount eligible filesystems listed in `/etc/fstab` that are not already mounted.

Check the result:

```bash
findmnt --real
```

**6. Using LABEL Instead of UUID**

A filesystem can also be identified by its label:

```text
LABEL=DataDisk /mnt/data ext4 defaults 0 2
```

UUIDs are generally preferable when filesystem labels may not be unique.

**7. Using the nofail Option**

For optional disks that may not always be connected, the `nofail` option can help prevent boot problems:

```text
UUID=1234-abcd /mnt/data ext4 defaults,nofail 0 2
```

The exact boot behavior also depends on systemd and other mount options.

**Important Best Practices**

- Always use the correct UUID or label.
- Ensure mount point directories exist.
- Back up `/etc/fstab` before making changes.
- Test configuration with `findmnt --verify` and `mount -a`.
- Avoid rebooting before verifying new entries.
- Use `nofail` carefully for optional storage devices.

---

## Logical Volume Management (LVM)

Logical Volume Management (LVM) is a storage management system that provides a flexible layer between physical storage devices and filesystems.

Unlike traditional partitioning, LVM allows storage capacity to be combined, allocated, and expanded more dynamically.

It is commonly used on Linux servers where storage requirements change over time.

### Understanding LVM Architecture

LVM organizes storage into three main components:

1. Physical Volumes (PVs)
2. Volume Groups (VGs)
3. Logical Volumes (LVs)

**1. Physical Volumes (PVs)**

A Physical Volume is a storage device or partition initialized for use by LVM.

Examples:

```text
/dev/sdb
/dev/sdc
/dev/sdb1
```

**2. Volume Groups (VGs)**

A Volume Group combines one or more Physical Volumes into a shared storage pool.

For example:

```text
/dev/sdb1 ──┐
            ├── Volume Group: vg_data
/dev/sdc1 ──┘
```

The available storage from the Physical Volumes becomes part of the Volume Group.

**3. Logical Volumes (LVs)**

Logical Volumes are virtual storage devices created from the free space inside a Volume Group.

For example:

```text
Physical Volumes
      |
      v
Volume Group: vg_data
      |
      ├── Logical Volume: lv_home
      ├── Logical Volume: lv_backup
      └── Logical Volume: lv_logs
```

Logical Volumes can be formatted with filesystems and mounted like regular partitions.

**4. Understanding LVM Architecture**

```text
Physical Disks
      |
      v
Physical Volumes (PVs)
      |
      v
Volume Group (VG)
      |
      v
Logical Volumes (LVs)
      |
      v
Filesystems
      |
      v
Mount Points
```

**5. Benefits of LVM**

- Flexible storage allocation.
- Combining multiple physical devices.
- Extending logical volumes.
- Moving data between physical volumes.
- Creating snapshots.
- Managing storage independently of physical disk boundaries.

**6. Understanding LVM Extents**

LVM divides Physical Volumes and Logical Volumes into units called extents.

- Physical Extents (PEs) are allocation units on Physical Volumes.
- Logical Extents (LEs) are allocation units inside Logical Volumes.

The default extent size is commonly 4 MiB, although it can be configured when creating a Volume Group.

### Managing Physical Volumes

The `pvcreate` command initializes a device or partition for LVM.

**1. Creating a Physical Volume**

For example:

```bash
sudo pvcreate /dev/sdb1
```

This initializes `/dev/sdb1` as an LVM Physical Volume.

**2. Listing Physical Volumes**

```bash
sudo pvs
```

Displays a summary of Physical Volumes.

For detailed information:

```bash
sudo pvdisplay
```

**3. Inspecting a Specific Physical Volume**

```bash
sudo pvdisplay /dev/sdb1
```

**4. Removing a Physical Volume**

```bash
sudo pvremove /dev/sdb1
```

This removes LVM metadata from the device.

Only remove a Physical Volume after confirming that it is no longer part of an active Volume Group and contains no required data.

**5. Moving Data Between Physical Volumes**

The `pvmove` command moves allocated extents from one Physical Volume to another.

```bash
sudo pvmove /dev/sdb1 /dev/sdc1
```

The destination must have sufficient free space.

### Managing Volume Groups

A Volume Group combines one or more Physical Volumes into a shared storage pool.

The `vgcreate` command creates a new Volume Group.

**1. Creating a Volume Group**

```bash
sudo vgcreate vg_data /dev/sdb1
```

This creates a Volume Group named `vg_data`.

To combine multiple Physical Volumes:

```bash
sudo vgcreate vg_data /dev/sdb1 /dev/sdc1
```

**2. Listing Volume Groups**

```bash
sudo vgs
```

For detailed information:

```bash
sudo vgdisplay
```

**3. Extending a Volume Group**

Add another Physical Volume:

```bash
sudo vgextend vg_data /dev/sdd1
```

The new device becomes part of the existing storage pool.

**4. Removing a Physical Volume from a Volume Group**

First, move allocated data away from the device:

```bash
sudo pvmove /dev/sdb1
```

Then remove it:

```bash
sudo vgreduce vg_data /dev/sdb1
```

The operation succeeds only when the Physical Volume no longer contains allocated extents.

**5. Renaming a Volume Group**

```bash
sudo vgrename vg_data vg_storage
```

**6. Removing a Volume Group**

```bash
sudo vgremove vg_data
```

A Volume Group must not contain Logical Volumes that are still in use. Review and remove or migrate its contents first.

### Managing Logical Volumes

Logical Volumes are created from available space inside a Volume Group.

They behave like virtual block devices and can contain filesystems.

**1. Creating a Logical Volume**

Create a 10 GB Logical Volume:

```bash
sudo lvcreate -L 10G -n lv_data vg_data
```

The resulting device is usually available at:

```text
/dev/vg_data/lv_data
```

**2. Creating a Logical Volume Using All Available Space**

```bash
sudo lvcreate -l 100%FREE -n lv_backup vg_data
```

The `-l` option uses extents rather than a size with units.

**3. Listing Logical Volumes**

```bash
sudo lvs
```

For detailed information:

```bash
sudo lvdisplay
```

**4. Formatting a Logical Volume**

Create an ext4 filesystem:

```bash
sudo mkfs.ext4 /dev/vg_data/lv_data
```

**5. Mounting a Logical Volume**

Create a mount point:

```bash
sudo mkdir -p /mnt/lv_data
```

Mount the Logical Volume:

```bash
sudo mount /dev/vg_data/lv_data /mnt/lv_data
```

Verify:

```bash
findmnt /mnt/lv_data
```

**6. Removing a Logical Volume**

Unmount it first:

```bash
sudo umount /mnt/lv_data
```

Then remove it:

```bash
sudo lvremove /dev/vg_data/lv_data
```

Removing a Logical Volume destroys access to the data stored on it. Always back up important data before performing this operation.

### Extending and Resizing Logical Volumes

One of the main advantages of LVM is the ability to extend Logical Volumes when additional storage is available.

**1. Checking Available Space**

```bash
sudo vgs
```

This displays the free space available in each Volume Group.

**2. Extending a Logical Volume**

Increase a Logical Volume by 5 GB:

```bash
sudo lvextend -L +5G /dev/vg_data/lv_data
```

This increases the block device size but does not automatically resize every filesystem.

**3. Extending a Logical Volume and Filesystem Together**

For supported filesystems, `-r` can resize the filesystem as part of the operation:

```bash
sudo lvextend -r -L +5G /dev/vg_data/lv_data
```

This is a convenient method for supported configurations.

**4. Using All Remaining Volume Group Space**

```bash
sudo lvextend -r -l +100%FREE /dev/vg_data/lv_data
```

This allocates all currently free extents to the Logical Volume and attempts to resize its filesystem.

**5. Growing an ext4 Filesystem Manually**

If the Logical Volume has already been extended:

```bash
sudo resize2fs /dev/vg_data/lv_data
```

ext4 can generally be grown while mounted.

**6. Growing an XFS Filesystem**

XFS supports online growth.

Use:

```bash
sudo xfs_growfs /mnt/lv_data
```

XFS is resized using its mount point.

**7. Shrinking Logical Volumes**

Shrinking is more complicated than extending and depends on the filesystem.

For ext4, the general process is:

1. Back up important data.
2. Unmount the filesystem.
3. Check the filesystem.
4. Shrink the filesystem with `resize2fs`.
5. Reduce the Logical Volume with `lvreduce`.

Example:

```bash
sudo umount /mnt/lv_data
sudo e2fsck -f /dev/vg_data/lv_data
sudo resize2fs /dev/vg_data/lv_data 8G
sudo lvreduce -L 8G /dev/vg_data/lv_data
```

The requested filesystem size must fit within the final Logical Volume size.

**Never shrink the Logical Volume before shrinking the filesystem.** Doing so can truncate filesystem data.

XFS does not support shrinking. If you need a smaller XFS filesystem, create a new smaller destination and migrate the data.

**8. Understanding LVM Snapshots**

LVM snapshots provide a point-in-time view of a Logical Volume.

Create a snapshot:

```bash
sudo lvcreate -L 2G -s -n lv_data_snapshot /dev/vg_data/lv_data
```

List snapshots:

```bash
sudo lvs
```

Snapshots require sufficient space for changed data. If the snapshot's allocated capacity is exhausted, it may become invalid.

LVM snapshots are useful for short-term consistency and backup workflows, but they should not replace independent backups.

---

## Adding and Managing Disks

Linux systems often require additional storage when existing disks become full or new applications need more space.

Adding a disk involves identifying the device, preparing its partition table, creating a filesystem or LVM structure, and making it available to the system.

### Identifying New Disks

When a new disk is connected, Linux usually detects it automatically.

**1. Listing Available Disks**

```bash
lsblk
```

This displays all detected block devices.

**2. Checking Kernel Messages**

```bash
sudo dmesg | tail -n 30
```

This can show messages related to newly detected storage devices.

**3. Checking Disk Information**

```bash
sudo fdisk -l
```

Displays disk sizes, partition tables, and partition information.

**4. Inspecting Device Identifiers**

```bash
ls -l /dev/disk/by-id/
```

Displays stable device identifiers.

**5. Checking Filesystem Information**

```bash
lsblk -f
```

Displays filesystem types, labels, UUIDs, and mount points.

**6. Distinguishing New Disks**

Compare the output of `lsblk` before and after connecting the device.

Do not assume that a newly detected disk is empty. Always inspect it before making changes.

### Preparing Disks for Use

After identifying a new disk, it must be prepared before storing regular files.

The following example assumes `/dev/sdb` is a new, disposable test disk.

**1. Inspect the Disk**

```bash
lsblk /dev/sdb
```

Check whether it already contains partitions or filesystems.

**2. Create a GPT Partition Table**

```bash
sudo parted /dev/sdb mklabel gpt
```

This replaces the existing partition table.

**3. Create a Partition**

```bash
sudo parted /dev/sdb mkpart primary ext4 1MiB 100%
```

**4. Inform the Kernel of Partition Changes**

```bash
sudo partprobe /dev/sdb
```

Verify the new partition:

```bash
lsblk /dev/sdb
```

**5. Create a Filesystem**

```bash
sudo mkfs.ext4 -L DataDisk /dev/sdb1
```

**6. Create a Mount Point**

```bash
sudo mkdir -p /mnt/data
```

**7. Mount the Partition**

```bash
sudo mount /dev/sdb1 /mnt/data
```

**8. Verify the Storage**

```bash
df -hT /mnt/data
```

**9. Configure Persistent Mounting**

Find the UUID:

```bash
sudo blkid /dev/sdb1
```

Add an appropriate entry to `/etc/fstab`:

```text
UUID=your-filesystem-uuid /mnt/data ext4 defaults,nofail 0 2
```

Test the configuration:

```bash
sudo findmnt --verify
sudo mount -a
```

### Expanding Existing Storage

When an existing filesystem runs out of space, you may need to expand its underlying storage.

The process depends on how the storage is configured.

**1. Expanding a Traditional Partition**

A traditional partition can sometimes be extended into adjacent unallocated space.

The general process is:

1. Back up important data.
2. Confirm that unallocated space is available.
3. Extend the partition using a suitable partitioning tool.
4. Notify the kernel of partition changes.
5. Grow the filesystem using its filesystem-specific utility.

For ext4:

```bash
sudo resize2fs /dev/sdb1
```

For XFS:

```bash
sudo xfs_growfs /mnt/data
```

The filesystem can only grow if the underlying block device has already been expanded.

**2. Expanding LVM Storage**

If the storage uses LVM, add another Physical Volume:

```bash
sudo pvcreate /dev/sdc1
```

Extend the existing Volume Group:

```bash
sudo vgextend vg_data /dev/sdc1
```

Extend the Logical Volume and filesystem:

```bash
sudo lvextend -r -L +20G /dev/vg_data/lv_data
```

**3. Expanding Virtual Machine Disks**

Virtual machine platforms often allow administrators to increase the size of virtual disks.

After expanding a virtual disk:

1. Rescan or refresh the block device if necessary.
2. Verify the new disk capacity with `lsblk`.
3. Extend the partition or LVM Physical Volume.
4. Extend the Logical Volume if applicable.
5. Grow the filesystem.

For a device already configured as an LVM Physical Volume, use the appropriate `pvresize` operation after the underlying device or partition has grown.

Example:

```bash
sudo pvresize /dev/sdb1
```

Then extend the Logical Volume:

```bash
sudo lvextend -r -l +100%FREE /dev/vg_data/lv_data
```

**Important:** Storage expansion must be performed in the correct order. Expanding a filesystem before its underlying block device has sufficient capacity will fail.

---

## Swap Space

Swap space is a storage area used by Linux as part of its virtual memory management system.

It provides additional memory capacity by allowing selected memory pages to be moved from RAM to storage.

Swap is commonly used when physical memory becomes limited, although it is also involved in memory management strategies and hibernation configurations.

### Understanding Swap Space

Linux uses virtual memory to provide processes with memory address spaces independent of physical RAM.

When memory pressure increases, the kernel may move less frequently used memory pages from RAM into swap space.

This process is called swapping.

**1. Why Swap Is Used**

Swap space provides several benefits:

- Helps the system handle memory pressure.
- Allows inactive memory pages to be moved out of RAM.
- Can help prevent applications from being terminated due to memory exhaustion.
- May be required for hibernation, depending on system configuration.
- Provides additional flexibility for virtual memory management.

**2. Swap Partition vs. Swap File**

Linux supports two common swap implementations.

- **Swap Partition:** A dedicated disk partition configured for swap.
- **Swap File:** A regular file configured to provide swap space.

Both can serve as swap areas.

**3. Understanding Swappiness**

The `vm.swappiness` kernel parameter influences how aggressively Linux uses swap relative to keeping memory pages in RAM.

Check the current value:

```bash
cat /proc/sys/vm/swappiness
```

Or:

```bash
sysctl vm.swappiness
```

Temporarily change the value:

```bash
sudo sysctl vm.swappiness=10
```

A lower value generally makes the kernel less inclined to swap, while a higher value makes swapping more likely.

Swappiness is not a direct percentage of RAM usage.

**4. Monitoring Swap Usage**

Use:

```bash
free -h
```

Display active swap devices:

```bash
swapon --show
```

Inspect memory information:

```bash
cat /proc/meminfo | grep -i swap
```

**5. Understanding Swap Performance**

Swap is usually slower than RAM, especially when stored on traditional HDDs.

Heavy swapping can significantly reduce system performance.

Swap should not be considered a complete replacement for physical memory.

### Creating and Managing Swap Files

A swap file provides swap capacity without requiring a dedicated disk partition.

This is often convenient because it can be created on an existing filesystem.

**1. Creating a Swap File**

Create a 2 GB swap file:

```bash
sudo fallocate -l 2G /swapfile
```

On filesystems or configurations where `fallocate` does not create a suitable swap file, use `dd` instead:

```bash
sudo dd if=/dev/zero of=/swapfile bs=1M count=2048 status=progress
```

**2. Setting File Permissions**

Swap files must not be accessible to ordinary users.

```bash
sudo chmod 600 /swapfile
```

**3. Formatting the File as Swap**

```bash
sudo mkswap /swapfile
```

**4. Activating the Swap File**

```bash
sudo swapon /swapfile
```

**5. Verifying Swap Activation**

```bash
swapon --show
```

Or:

```bash
free -h
```

**6. Deactivating the Swap File**

```bash
sudo swapoff /swapfile
```

Before disabling swap, ensure that sufficient memory is available to handle the pages currently stored there.

**7. Removing a Swap File**

After deactivating it:

```bash
sudo rm /swapfile
```

**Important:** Some filesystems, including Btrfs, require special handling for swap files. Follow the filesystem's documented requirements before creating one.

### Managing Swap Partitions

A dedicated partition can also be configured as swap space.

**1. Identifying a Swap Partition**

Use:

```bash
lsblk -f
```

Swap partitions are commonly identified with the filesystem type `swap`.

**2. Creating a Swap Partition**

After creating a suitable partition, initialize it:

```bash
sudo mkswap /dev/sdb2
```

This command writes swap metadata and replaces existing contents on the target partition.

**3. Activating a Swap Partition**

```bash
sudo swapon /dev/sdb2
```

**4. Verifying Active Swap**

```bash
swapon --show
```

**5. Disabling a Swap Partition**

```bash
sudo swapoff /dev/sdb2
```

**6. Listing All Swap Areas**

```bash
cat /proc/swaps
```

This displays currently active swap devices and files.

### Configuring Persistent Swap

Swap areas activated with `swapon` manually are not automatically enabled after every reboot.

To activate swap automatically, configure `/etc/fstab`.

**1. Configuring a Swap File**

Add the following entry:

```text
/swapfile none swap defaults 0 0
```

**2. Configuring a Swap Partition**

First, identify its UUID:

```bash
sudo blkid /dev/sdb2
```

Add an entry:

```text
UUID=your-swap-uuid none swap sw 0 0
```

**3. Activating Configured Swap**

After editing `/etc/fstab`, activate configured swap areas:

```bash
sudo swapon -a
```

**4. Verifying the Configuration**

```bash
swapon --show
```

You can also inspect the configured entries:

```bash
grep -v '^[[:space:]]*#' /etc/fstab
```

**5. Managing Swap with systemctl**

On systemd-based systems, swap devices and files may be represented as swap units.

List active swap units:

```bash
systemctl list-units --type=swap
```

Inspect a specific swap unit:

```bash
systemctl status swapfile.swap
```

The exact unit name depends on the swap file or device path.

**Best Practices for Swap Management**

- Monitor swap usage regularly.
- Avoid disabling active swap without checking available RAM.
- Use appropriate permissions for swap files.
- Verify filesystem support before creating swap files.
- Use UUIDs for persistent swap partitions.
- Configure `/etc/fstab` carefully.
- Remember that swap is not a substitute for sufficient physical memory.

---

## Summary

| Topic | Important Commands | Purpose |
|---|---|---|
| Disk Inspection | `lsblk`, `fdisk`, `blkid` | Identify disks and partitions |
| Block Devices | `blockdev`, `losetup` | Inspect and manage block devices |
| Partitioning | `fdisk`, `parted`, `cfdisk` | Create and manage partitions |
| Filesystems | `mkfs`, `blkid`, `lsblk -f` | Create and inspect filesystems |
| Filesystem Repair | `fsck`, `e2fsck`, `xfs_repair` | Check and repair filesystems |
| Inodes | `ls -i`, `stat`, `df -i` | Inspect inode information |
| Mounting | `mount`, `umount`, `findmnt` | Attach and detach filesystems |
| Persistent Mounts | `/etc/fstab`, `mount -a` | Configure automatic mounting |
| Physical Volumes | `pvcreate`, `pvs`, `pvdisplay` | Manage LVM physical storage |
| Volume Groups | `vgcreate`, `vgs`, `vgextend` | Manage storage pools |
| Logical Volumes | `lvcreate`, `lvs`, `lvextend` | Manage virtual storage devices |
| Disk Management | `lsblk`, `partprobe`, `pvresize` | Prepare and expand storage |
| Swap | `mkswap`, `swapon`, `swapoff` | Manage virtual memory storage |
| Swap Monitoring | `free`, `swapon --show` | Inspect memory and swap usage |

## Best Practices

1. Always identify the correct storage device before modifying it.
2. Back up important data before partitioning or formatting disks.
3. Understand the difference between disks, partitions, and filesystems.
4. Prefer UUIDs or filesystem labels for persistent device identification.
5. Verify `/etc/fstab` changes before rebooting.
6. Never repair a mounted filesystem unless the tool explicitly supports it.
7. Monitor both disk capacity and inode usage.
8. Use LVM when flexible storage allocation is required.
9. Understand filesystem-specific resizing limitations.
10. Monitor swap usage and investigate excessive swapping.
11. Use test disks or virtual machines when practicing destructive operations.
12. Keep independent backups of important data.

## Additional Resources

- [Linux Kernel Documentation — Block Layer](https://docs.kernel.org/block/)
- [Arch Linux Wiki — Partitioning](https://wiki.archlinux.org/title/Partitioning)
- [Arch Linux Wiki — Filesystems](https://wiki.archlinux.org/title/File_systems)
- [Arch Linux Wiki — fstab](https://wiki.archlinux.org/title/Fstab)
- [Arch Linux Wiki — LVM](https://wiki.archlinux.org/title/LVM)
- [Arch Linux Wiki — Swap](https://wiki.archlinux.org/title/Swap)
- [Red Hat Documentation — Managing Storage Devices](https://docs.redhat.com/)
- [GNU Parted Documentation](https://www.gnu.org/software/parted/manual/)
- [LVM2 Documentation](https://sourceware.org/lvm2/)


## Booting Linux

The Linux boot process is the sequence of operations that takes place when a computer starts. During this process, the system initializes its hardware, loads the Linux kernel into memory, prepares the initial userspace environment, and starts the services required to make the operating system available.

Understanding the boot process is important for system administration because many Linux problems occur before the operating system becomes fully operational.

Booting Linux involves several components, including firmware, boot loaders, the Linux kernel, the initial RAM filesystem, and the init system.

### Understanding the Linux Boot Process

#### 1. What Is the Linux Boot Process?

The Linux boot process describes how a computer transitions from a powered-off state to a fully operational operating system.

When a computer starts, several components work together:

1. Firmware initializes the hardware.
2. The firmware identifies a bootable device.
3. A boot loader loads the Linux kernel.
4. The kernel initializes hardware and memory management.
5. The initial RAM filesystem prepares the root filesystem.
6. The kernel starts the initial userspace process.
7. The init system starts services and prepares the system environment.
8. The system reaches its configured boot target.

A simplified Linux boot sequence looks like this:

```text
+---------------------------+
|       Power On            |
+---------------------------+
             |
             v
+---------------------------+
|       BIOS / UEFI         |
|    Hardware Initialization|
+---------------------------+
             |
             v
+---------------------------+
|       Boot Loader         |
|          GRUB             |
+---------------------------+
             |
             v
+---------------------------+
|       Linux Kernel        |
|    Hardware Initialization|
+---------------------------+
             |
             v
+---------------------------+
|       Initramfs           |
|  Initial Root Environment |
+---------------------------+
             |
             v
+---------------------------+
|     Root Filesystem       |
|        Mounted            |
+---------------------------+
             |
             v
+---------------------------+
|       systemd             |
|     PID 1 Process         |
+---------------------------+
             |
             v
+---------------------------+
|     System Services       |
|       and Targets         |
+---------------------------+
             |
             v
+---------------------------+
|     Login Environment     |
+---------------------------+
```

The exact implementation and boot sequence may vary depending on the Linux distribution, firmware configuration, boot loader, and init system.

#### 2. Firmware Initialization

The first stage of the boot process is handled by system firmware.

Firmware is low-level software stored on the motherboard that initializes hardware and identifies a bootable device.

There are two major firmware interfaces:

**BIOS (Basic Input/Output System)**

BIOS is the traditional firmware interface used by older computers.

Its responsibilities include:

- Performing hardware initialization.
- Running the Power-On Self-Test (POST).
- Detecting available storage devices.
- Selecting a boot device.
- Loading the initial boot code from the selected device.

In a traditional BIOS boot process, the firmware reads the first sector of the selected boot device, commonly called the Master Boot Record (MBR).

**UEFI (Unified Extensible Firmware Interface)**

UEFI is the modern firmware interface that replaces traditional BIOS functionality.

Its features include:

- Support for GPT partition tables.
- Booting from EFI System Partitions (ESP).
- Native support for larger disks.
- Secure Boot capabilities.
- Firmware boot entries.
- A standardized interface for boot applications.

UEFI loads an EFI executable from an EFI System Partition rather than relying on the traditional MBR boot code.

A typical EFI System Partition is:

```text
/boot/efi
```

The partition is usually formatted with FAT32 and contains boot-related files.

You can inspect the current firmware boot environment using:

```bash
ls /sys/firmware/efi
```

If the directory exists, the system was most likely booted using UEFI.

If it does not exist, the system may have been booted using legacy BIOS mode.

You can also inspect the EFI boot entries using:

```bash
sudo efibootmgr -v
```

This command displays firmware boot entries and their associated boot devices, when UEFI and the required utilities are available.

#### 3. Power-On Self-Test (POST)

After power is applied, the firmware performs hardware initialization and diagnostic checks.

This process is commonly known as the Power-On Self-Test.

POST may check:

- CPU initialization.
- System memory.
- Storage controllers.
- Keyboard and input devices.
- Graphics hardware.
- Other essential hardware components.

If a critical hardware problem is detected, the firmware may display an error message or produce diagnostic beep codes.

The exact checks depend on the motherboard and firmware implementation.

#### 4. Boot Device Selection

After hardware initialization, the firmware identifies available boot devices.

Common boot devices include:

- Hard disk drives (HDDs).
- Solid-state drives (SSDs).
- USB storage devices.
- Optical drives.
- Network boot devices.

The firmware follows its configured boot order to determine which device should be used.

On UEFI systems, boot entries are generally stored in firmware NVRAM and can be inspected using:

```bash
sudo efibootmgr
```

On systems using traditional BIOS, boot device selection is usually controlled through the firmware setup interface.

#### 5. Boot Loader Execution

After selecting a boot device, the firmware transfers control to the boot loader.

The boot loader is responsible for locating and loading the Linux kernel and the initial RAM filesystem.

Common Linux boot loaders include:

- GRUB.
- systemd-boot.
- Syslinux.
- LILO (historical).

GRUB is one of the most widely used boot loaders in Linux distributions.

The boot loader may also provide a menu that allows users to:

- Select an operating system.
- Choose a Linux kernel version.
- Start a recovery environment.
- Modify kernel boot parameters.

#### 6. Linux Kernel Initialization

After the boot loader loads the kernel into memory, it transfers control to the kernel.

The Linux kernel is responsible for managing the system's hardware and software resources.

During initialization, the kernel performs several operations:

- Initializes CPU-related functionality.
- Initializes memory management.
- Detects and initializes hardware.
- Initializes device drivers.
- Sets up interrupt handling.
- Initializes networking components.
- Creates essential kernel data structures.
- Prepares the initial userspace environment.

The kernel also creates the `/proc`, `/sys`, and `/dev` interfaces used to expose information about processes, hardware, and devices.

You can inspect the currently running kernel version using:

```bash
uname -r
```

Display detailed kernel information:

```bash
uname -a
```

Inspect kernel messages:

```bash
dmesg
```

Display kernel messages with readable timestamps:

```bash
dmesg -T
```

The `dmesg` command is particularly useful for investigating hardware initialization and driver-related problems.

#### 7. Initial RAM Filesystem (initramfs)

Before the real root filesystem can be mounted, the kernel may need access to additional drivers, modules, and tools.

For example, the root filesystem might be located on:

- An LVM logical volume.
- An encrypted partition.
- A RAID device.
- A storage controller requiring a special driver.
- A network-based storage system.

The initial RAM filesystem provides a temporary userspace environment containing the components required to prepare and mount the real root filesystem.

This environment is commonly called `initramfs`.

Its responsibilities may include:

- Loading required kernel modules.
- Detecting storage devices.
- Unlocking encrypted partitions.
- Activating software RAID.
- Activating LVM volume groups.
- Locating the root filesystem.
- Preparing the root filesystem for mounting.

The initramfs is generally loaded into memory by the boot loader alongside the kernel.

Common initramfs management tools include:

| Distribution Family | Common Tool |
|---|---|
| Debian / Ubuntu | `update-initramfs` |
| RHEL / Fedora | `dracut` |
| Arch Linux | `mkinitcpio` |

Examples:

On Debian and Ubuntu:

```bash
sudo update-initramfs -u
```

On Fedora and RHEL-based systems:

```bash
sudo dracut --force
```

On Arch Linux:

```bash
sudo mkinitcpio -P
```

These commands regenerate initramfs images and should be used carefully because an incorrect image can prevent the system from booting.

#### 8. Mounting the Root Filesystem

After the required storage devices and filesystems are prepared, the real root filesystem is mounted.

The root filesystem contains the main Linux directory hierarchy:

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

The root filesystem is mounted as `/`.

Depending on the boot configuration, the temporary initramfs environment hands control over to the real root filesystem using a mechanism such as `switch_root`.

The initramfs environment is then no longer the active root environment.

#### 9. Starting the Init System

After the root filesystem is available, the kernel starts the first userspace process.

On most modern Linux distributions, this process is `systemd`.

It normally runs with PID 1.

You can verify this using:

```bash
ps -p 1 -o pid,comm,args
```

Or:

```bash
systemctl --version
```

The init system is responsible for bringing the operating system into its configured state.

With systemd, this includes:

- Starting system services.
- Mounting additional filesystems.
- Activating swap devices.
- Configuring system targets.
- Managing service dependencies.
- Starting login services.
- Preparing graphical or command-line environments.

The init system continues managing services and system resources after the boot process has completed.

#### 10. Completing the Boot Process

After essential system initialization, Linux starts the services required by the selected boot target.

Depending on the system configuration, these services may include:

- Networking services.
- Logging services.
- Device management services.
- SSH services.
- Display managers.
- Login managers.
- Scheduled task services.

When the required services become available, the system reaches its configured target and becomes ready for user interaction.

You can inspect the current boot duration using:

```bash
systemd-analyze
```

Display the time spent by different boot components:

```bash
systemd-analyze time
```

Inspect services and units that contributed to boot time:

```bash
systemd-analyze blame
```

Display the critical chain of boot dependencies:

```bash
systemd-analyze critical-chain
```

These commands are useful for understanding boot performance and identifying services that delay startup.

### Understanding Boot Loaders

#### 1. What Is a Boot Loader?

A boot loader is a program responsible for loading an operating system kernel into memory and transferring control to it.

The boot loader runs after firmware initialization and before the Linux kernel begins its normal execution.

Its main responsibilities include:

- Locating operating system kernels.
- Loading the selected kernel into memory.
- Loading the initramfs image.
- Passing kernel parameters.
- Providing boot menus.
- Supporting multiple operating systems.
- Providing recovery and troubleshooting options.

Without a functioning boot loader or another supported boot mechanism, the system may not be able to start the operating system.

#### 2. Common Linux Boot Loaders

Several boot loaders have been used in Linux systems.

**GRUB (GRand Unified Bootloader)**

GRUB is a widely used boot loader that supports:

- Linux kernels.
- Multiple operating systems.
- UEFI and legacy BIOS environments.
- Boot menus.
- Kernel parameters.
- Recovery entries.
- Advanced boot configuration.

GRUB is commonly used by Debian, Ubuntu, Fedora, and many other Linux distributions.

**systemd-boot**

systemd-boot is a lightweight UEFI boot manager.

Its characteristics include:

- UEFI-only operation.
- Simple boot entry configuration.
- Support for multiple kernels and operating systems.
- Configuration using boot entry files.
- Integration with the UEFI firmware boot process.

It does not provide the same general-purpose scripting and filesystem capabilities as GRUB.

**Syslinux**

Syslinux is a collection of boot loaders commonly associated with:

- Linux installations.
- Live Linux environments.
- USB boot devices.
- PXE network booting.

Its components include SYSLINUX, EXTLINUX, ISOLINUX, and PXELINUX.

**LILO (Linux Loader)**

LILO is an older Linux boot loader that was historically used to load Linux kernels.

It has largely been replaced by GRUB and other modern boot loaders.

#### 3. BIOS and UEFI Boot Loader Differences

The way a boot loader is installed and executed depends on the firmware interface.

| Feature | BIOS Boot | UEFI Boot |
|---|---|---|
| Boot mechanism | Boot code from boot device | EFI executable |
| Common partition table | MBR | GPT |
| Boot partition | MBR boot area or BIOS Boot Partition | EFI System Partition |
| Boot entries | Firmware boot order | UEFI NVRAM entries |
| Secure Boot | Not natively supported | Supported |
| Typical GRUB installation | `i386-pc` target | `x86_64-efi` target |

These are common configurations rather than strict limitations. Some combinations of firmware and partitioning are possible beyond the typical examples.

#### 4. Understanding the EFI System Partition

The EFI System Partition (ESP) is a special partition used by UEFI firmware to store boot-related executable files.

It is normally formatted with FAT32.

A typical layout may look like:

```text
EFI System Partition
│
└── EFI
    ├── ubuntu
    │   ├── grubx64.efi
    │   └── shimx64.efi
    │
    ├── fedora
    │   ├── grubx64.efi
    │   └── shimx64.efi
    │
    └── Boot
        └── BOOTX64.EFI
```

The exact filenames and directory structure depend on the distribution and boot loader.

Inspect mounted EFI-related filesystems:

```bash
findmnt /boot/efi
```

Display the EFI partition information:

```bash
lsblk -f
```

Inspect UEFI boot entries:

```bash
sudo efibootmgr -v
```

#### 5. Understanding Secure Boot

Secure Boot is a UEFI security feature designed to prevent unauthorized boot components from being executed.

It verifies the digital signatures of boot components against trusted keys stored in firmware.

A typical Linux Secure Boot chain may involve:

1. UEFI firmware.
2. A trusted bootloader or shim.
3. A signed GRUB executable.
4. A signed Linux kernel.
5. Additional verified components, depending on the distribution.

Secure Boot helps protect the boot process against certain types of boot-level malware and unauthorized modifications.

However, Secure Boot does not guarantee that the entire operating system is free from malware.

You can check Secure Boot status using:

```bash
mokutil --sb-state
```

This command requires the `mokutil` utility and may not be available on every distribution.

#### 6. Inspecting Boot Loader Information

You can inspect the current boot environment using several commands:

```bash
uname -r
```

Display the current kernel version.

```bash
lsblk -f
```

Display storage devices and filesystem information.

```bash
findmnt /boot
```

Inspect the `/boot` mount point.

```bash
findmnt /boot/efi
```

Inspect the EFI System Partition, if mounted there.

```bash
sudo efibootmgr -v
```

Display UEFI boot entries.

```bash
ls -lh /boot
```

List kernel and initramfs files stored in `/boot`.

### Working with GRUB

#### 1. What Is GRUB?

GRUB, short for GRand Unified Bootloader, is a boot loader commonly used by Linux distributions.

GRUB allows users to select an operating system, choose a kernel version, modify kernel parameters, and start recovery environments.

It supports both traditional BIOS and modern UEFI boot environments.

GRUB configuration generally consists of:

- Boot loader executable files.
- Kernel images.
- Initramfs images.
- Configuration scripts.
- Generated boot menu configuration.

#### 2. GRUB Configuration Files

GRUB configuration files are commonly located in the following directories:

| Distribution | Common Configuration Location |
|---|---|
| Debian / Ubuntu | `/etc/default/grub` |
| Debian / Ubuntu | `/etc/grub.d/` |
| Debian / Ubuntu | `/boot/grub/grub.cfg` |
| Fedora / RHEL | `/etc/default/grub` |
| Fedora / RHEL | `/etc/grub.d/` |
| Fedora / RHEL | `/boot/grub2/grub.cfg` |
| Some UEFI installations | `/boot/efi/EFI/<distribution>/` |

The exact location depends on the distribution, firmware mode, and installation configuration.

The most important distinction is between:

- Source configuration files.
- Generated GRUB configuration.

`/etc/default/grub` contains user-configurable settings.

`/etc/grub.d/` contains scripts that generate boot menu entries.

The generated `grub.cfg` contains the final boot configuration.

**Important:** Do not normally edit the generated `grub.cfg` directly. Changes can be overwritten the next time GRUB configuration is regenerated.

#### 3. Inspecting GRUB Configuration

Display the default GRUB settings:

```bash
cat /etc/default/grub
```

Inspect GRUB configuration scripts:

```bash
ls -l /etc/grub.d/
```

Inspect the generated configuration:

```bash
sudo less /boot/grub/grub.cfg
```

On systems using another GRUB configuration path, locate it with:

```bash
sudo find /boot -name grub.cfg
```

#### 4. Understanding Important GRUB Settings

The `/etc/default/grub` file commonly contains settings such as:

```bash
GRUB_DEFAULT=0
GRUB_TIMEOUT=5
GRUB_TIMEOUT_STYLE=menu
GRUB_DISTRIBUTOR=`lsb_release -i -s 2> /dev/null || echo Debian`
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
GRUB_CMDLINE_LINUX=""
```

Important settings include:

| Setting | Description |
|---|---|
| `GRUB_DEFAULT` | Selects the default boot menu entry. |
| `GRUB_TIMEOUT` | Defines how long the boot menu waits. |
| `GRUB_TIMEOUT_STYLE` | Controls how the boot menu is displayed. |
| `GRUB_CMDLINE_LINUX` | Adds kernel parameters to all Linux entries. |
| `GRUB_CMDLINE_LINUX_DEFAULT` | Adds parameters to normal boot entries. |
| `GRUB_DISABLE_RECOVERY` | Controls recovery entry generation on supported configurations. |

For example:

```bash
GRUB_TIMEOUT=10
```

Changes the menu timeout to ten seconds.

```bash
GRUB_CMDLINE_LINUX_DEFAULT="quiet"
```

Requests reduced kernel boot messages during a normal boot.

The actual visible boot output also depends on the distribution and other boot settings.

#### 5. Updating GRUB Configuration

After modifying the source configuration, the generated GRUB configuration must be updated.

On Debian and Ubuntu:

```bash
sudo update-grub
```

This is a distribution-provided helper that generates the GRUB configuration.

On many Fedora and RHEL-based systems, configuration can be generated using:

```bash
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

The correct output path depends on the installation and distribution version. UEFI installations may use a different path, so inspect the existing configuration before regenerating it.

You can also use the lower-level GRUB command:

```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

The exact command and output path vary between distributions.

#### 6. Managing GRUB Boot Menu Entries

GRUB can provide multiple boot entries, including:

- Normal Linux kernel entries.
- Older installed kernel versions.
- Recovery mode entries.
- Other operating systems.
- Custom boot entries.

Inspect available kernel images:

```bash
ls -lh /boot/vmlinuz*
```

Inspect initramfs images:

```bash
ls -lh /boot/initrd*
```

On some distributions, initramfs files use names such as `initramfs-*.img`.

You can inspect the generated GRUB menu entries using:

```bash
grep -E "^menuentry|^submenu" /boot/grub/grub.cfg
```

Use the appropriate generated configuration path for your distribution.

#### 7. Accessing the GRUB Menu

During startup, the GRUB menu allows users to select available boot entries.

Depending on the system, the menu may be hidden by default.

Common ways to display it include:

- Holding or repeatedly pressing `Shift` on some BIOS systems.
- Pressing `Esc` on some UEFI systems.
- Configuring GRUB to display the menu automatically.

The exact behavior depends on firmware and distribution settings.

From the GRUB menu, users can often:

1. Select a Linux kernel.
2. Select an older kernel.
3. Enter recovery mode.
4. Edit boot parameters temporarily.
5. Open the GRUB command line.

Changes made through the GRUB menu editor are generally temporary and do not modify the persistent configuration files.

#### 8. Understanding GRUB Recovery Mode

Recovery entries provide an alternative way to start Linux when normal startup encounters problems.

Depending on the distribution, recovery mode may provide options such as:

- Continuing a normal boot.
- Repairing filesystem problems.
- Entering a root shell.
- Repairing broken packages.
- Reconfiguring boot components.

Recovery options differ between distributions.

A recovery shell may mount the root filesystem as read-only or may require additional steps before changes can be made.

Always understand the state of the filesystem before performing repair operations.

#### 9. Installing or Repairing GRUB

GRUB installation and repair procedures differ significantly between BIOS and UEFI systems.

On a BIOS system, a typical installation command may look like:

```bash
sudo grub-install /dev/sda
```

On a UEFI system, a typical installation command may look like:

```bash
sudo grub-install \
    --target=x86_64-efi \
    --efi-directory=/boot/efi \
    --bootloader-id=GRUB
```

These are examples, not universal repair commands.

Before installing or repairing GRUB:

1. Identify the firmware mode.
2. Identify the correct boot device.
3. Identify the EFI System Partition, if applicable.
4. Verify the existing boot configuration.
5. Confirm that the required GRUB packages are installed.
6. Follow the distribution-specific recovery procedure.

Never assume that `/dev/sda` is the correct boot device.

Installing GRUB to the wrong disk or EFI partition can make the system unbootable.

### Understanding Kernel Boot Parameters

#### 1. What Are Kernel Boot Parameters?

Kernel boot parameters are configuration values passed to the Linux kernel by the boot loader during startup.

These parameters influence how the kernel initializes hardware, manages memory, configures devices, and handles certain system behaviors.

They are commonly used for:

- Hardware troubleshooting.
- Debugging boot problems.
- Configuring kernel behavior.
- Selecting the root filesystem.
- Disabling problematic hardware components.
- Configuring console output.
- Enabling or disabling specific kernel features.

Kernel parameters can be passed through GRUB or another boot loader.

#### 2. Inspecting Current Kernel Parameters

The currently active kernel parameters are exposed through `/proc/cmdline`.

Display them using:

```bash
cat /proc/cmdline
```

Example output:

```text
BOOT_IMAGE=/boot/vmlinuz-6.x root=UUID=xxxx ro quiet splash
```

The actual output depends on your kernel and boot configuration.

You can also inspect kernel-related boot information using:

```bash
dmesg | head -n 30
```

#### 3. Common Kernel Boot Parameters

Some frequently used Linux kernel parameters include:

| Parameter | Description |
|---|---|
| `quiet` | Reduces normal boot messages. |
| `splash` | Requests a graphical boot splash when supported. |
| `ro` | Requests mounting the root filesystem read-only initially. |
| `rw` | Requests mounting the root filesystem read-write. |
| `root=` | Specifies the root filesystem location. |
| `rootfstype=` | Specifies the expected root filesystem type. |
| `rootwait` | Waits for the root device to become available. |
| `nomodeset` | Disables kernel mode setting for graphics drivers. |
| `single` | Historically requests single-user startup behavior. |
| `systemd.unit=` | Selects a systemd unit or target as the initial system state. |
| `init=` | Specifies an alternative initial userspace executable. |
| `panic=` | Configures behavior after a kernel panic. |
| `loglevel=` | Controls the severity of kernel messages displayed. |
| `console=` | Configures a kernel console device. |

Some parameters are kernel-specific, while others are interpreted by the init system or another boot component.

#### 4. Understanding the `root=` Parameter

The `root=` parameter identifies the filesystem that should become the root filesystem.

For example:

```text
root=/dev/sda2
```

Specifies a root filesystem located on `/dev/sda2`.

A more stable approach is often to use a filesystem UUID:

```text
root=UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

You can inspect filesystem UUIDs using:

```bash
sudo blkid
```

UUID-based references are generally more reliable than device names because device enumeration can change.

#### 5. Understanding `quiet` and `splash`

The `quiet` parameter reduces normal kernel boot messages displayed on the console.

The `splash` parameter requests a graphical startup display when the required components are available.

For troubleshooting, removing these parameters temporarily can make boot messages easier to inspect.

For example, the following configuration:

```text
quiet splash
```

can be temporarily removed from the GRUB editor before starting Linux.

This allows more detailed boot messages to appear.

#### 6. Understanding `systemd.unit=`

The `systemd.unit=` parameter allows the boot process to start a specific systemd unit or target instead of the normal default target.

For example:

```text
systemd.unit=rescue.target
```

Requests rescue mode.

Another example:

```text
systemd.unit=emergency.target
```

Requests emergency mode.

These modes are useful when troubleshooting problems that prevent the normal system environment from starting.

Their exact behavior depends on the system configuration and available dependencies.

#### 7. Temporarily Modifying Kernel Parameters

GRUB allows kernel parameters to be modified temporarily from the boot menu.

A typical process is:

1. Restart the system.
2. Display the GRUB menu.
3. Select the desired Linux boot entry.
4. Press `e` to edit the entry.
5. Locate the line beginning with `linux` or `linuxefi`.
6. Modify or append the required parameter.
7. Boot using the modified entry.

On many GRUB configurations, `Ctrl+X` or `F10` starts the selected entry.

Temporary changes made this way generally disappear after the next reboot.

This is useful when testing a boot parameter without permanently modifying the system configuration.

#### 8. Permanently Modifying Kernel Parameters

To make kernel parameter changes persistent, modify the appropriate GRUB source configuration.

On many Debian and Ubuntu systems:

```bash
sudo nano /etc/default/grub
```

For example:

```bash
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
```

You can append another parameter:

```bash
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash loglevel=4"
```

After editing, regenerate the GRUB configuration:

```bash
sudo update-grub
```

On other distributions, use the appropriate GRUB configuration generation command.

A reboot is normally required for the new kernel parameters to take effect.

#### 9. Understanding Kernel Parameter Risks

Some kernel parameters can significantly change system behavior.

Examples include:

- Disabling hardware drivers.
- Changing memory management behavior.
- Altering CPU-related settings.
- Changing root filesystem configuration.
- Changing system startup targets.

Incorrect parameters may prevent the system from booting.

Always:

1. Understand the parameter before using it.
2. Prefer temporary testing first.
3. Keep a working recovery entry.
4. Record the original configuration.
5. Avoid changing multiple parameters simultaneously.

### Managing Boot Targets and Runlevels

#### 1. Understanding systemd Targets

A systemd target is a special unit used to group other units and define a particular system state.

Targets are used to coordinate service startup and system initialization.

For example, a target may represent:

- A basic system environment.
- A multi-user command-line environment.
- A graphical desktop environment.
- A rescue environment.
- A shutdown or reboot operation.

Targets are conceptually similar to traditional SysV runlevels, but systemd provides a more flexible dependency-based management system.

#### 2. Common systemd Targets

Some important systemd targets include:

| Target | Description |
|---|---|
| `poweroff.target` | Shuts down the system. |
| `rescue.target` | Starts a minimal rescue environment. |
| `multi-user.target` | Starts a multi-user command-line environment. |
| `graphical.target` | Starts a graphical environment. |
| `reboot.target` | Restarts the system. |
| `emergency.target` | Starts a minimal emergency environment. |
| `default.target` | Represents the default system target. |
| `basic.target` | Establishes basic system initialization. |
| `network.target` | Represents a basic network initialization synchronization point. |
| `network-online.target` | Represents a state where the network is considered online according to the configured wait service. |

The exact services started by a target depend on unit dependencies and distribution configuration.

#### 3. Understanding Traditional Runlevels

Before systemd became common, many Linux distributions used SysV init and runlevels to define system operating states.

Traditional runlevels include:

| Runlevel | Description |
|---|---|
| 0 | Halt or shutdown |
| 1 | Single-user or rescue mode |
| 2 | Multi-user mode; exact meaning varied by distribution |
| 3 | Multi-user command-line mode |
| 4 | Usually unused or customizable |
| 5 | Graphical multi-user mode |
| 6 | Reboot |

These meanings were not completely standardized across all distributions.

Modern systemd systems use targets instead of traditional runlevels.

#### 4. Runlevel and systemd Target Mapping

systemd provides compatibility mappings between traditional runlevels and common targets.

| Traditional Runlevel | systemd Target |
|---|---|
| 0 | `poweroff.target` |
| 1 | `rescue.target` |
| 2 | `multi-user.target` |
| 3 | `multi-user.target` |
| 4 | `multi-user.target` |
| 5 | `graphical.target` |
| 6 | `reboot.target` |

The mapping for runlevels 2, 3, and 4 is commonly configured this way, but historical distribution behavior varied.

#### 5. Checking the Current System Target

Display the default target:

```bash
systemctl get-default
```

Display the current target:

```bash
systemctl list-units --type=target
```

Inspect a specific target:

```bash
systemctl status multi-user.target
```

Display target dependencies:

```bash
systemctl list-dependencies graphical.target
```

These commands help identify the system state and the units associated with it.

#### 6. Changing the Default Boot Target

The default target determines which system state systemd attempts to reach during normal startup.

Set the default target to command-line mode:

```bash
sudo systemctl set-default multi-user.target
```

Set the default target to graphical mode:

```bash
sudo systemctl set-default graphical.target
```

Verify the configured default:

```bash
systemctl get-default
```

The new default normally takes effect on the next boot.

Changing the default target does not necessarily start or stop all associated services immediately.

#### 7. Switching Targets Without Rebooting

You can switch the system to another target without restarting the computer.

For example:

```bash
sudo systemctl isolate multi-user.target
```

Switch to the graphical target:

```bash
sudo systemctl isolate graphical.target
```

`systemctl isolate` starts the selected target and stops units that are not required by it, subject to the dependency configuration.

This operation can stop services and terminate user sessions.

**Important:** Switching to another target on a remote server may disconnect SSH or other active sessions. Understand the impact before using `isolate`.

#### 8. Understanding Rescue and Emergency Modes

Rescue mode and emergency mode are useful for recovering systems that cannot start normally.

**Rescue Mode**

Rescue mode provides a minimal environment for administrative troubleshooting.

It typically starts essential system components and provides a root maintenance shell.

Example:

```bash
sudo systemctl isolate rescue.target
```

**Emergency Mode**

Emergency mode provides an even more minimal environment.

It is useful when the system has severe startup problems, such as:

- Incorrect filesystem configuration.
- Failed root filesystem preparation.
- Critical service failures.
- Problems involving system mounts.

Example:

```bash
sudo systemctl isolate emergency.target
```

Emergency mode may provide fewer available services than rescue mode, and filesystems may be mounted read-only.

The exact behavior depends on how the system entered the mode and the distribution configuration.

#### 9. Understanding Shutdown and Reboot Targets

systemd also provides targets for shutting down or restarting the system.

Shut down:

```bash
sudo systemctl poweroff
```

Restart:

```bash
sudo systemctl reboot
```

Halt the system:

```bash
sudo systemctl halt
```

These commands initiate the appropriate system shutdown or restart process.

### Troubleshooting Boot Problems

#### 1. Understanding Common Boot Problems

Linux boot problems can occur at different stages of the startup process.

Common causes include:

- Firmware configuration problems.
- Incorrect boot device selection.
- Missing or damaged boot loader files.
- Incorrect GRUB configuration.
- Missing kernel images.
- Corrupted initramfs images.
- Missing storage drivers.
- Incorrect root filesystem configuration.
- Filesystem corruption.
- Incorrect `/etc/fstab` entries.
- Failed systemd services.
- Insufficient disk space.
- Incorrect kernel parameters.

Identifying the stage where the boot process fails is the first step toward finding the cause.

#### 2. Understanding Common Boot Failure Symptoms

Different boot failures produce different symptoms.

| Symptom | Possible Cause |
|---|---|
| No bootable device found | Firmware or boot device configuration problem |
| GRUB rescue prompt | Missing or inaccessible GRUB files |
| Kernel panic | Critical kernel or root filesystem problem |
| Unable to mount root filesystem | Incorrect root device or missing storage driver |
| Initramfs shell appears | Root filesystem preparation failure |
| Emergency mode appears | Critical mount or system initialization failure |
| System stops at a service | Failed or delayed systemd unit |
| Black screen during startup | Graphics driver or display manager problem |
| Repeated reboot | Kernel panic, watchdog, or firmware problem |

These symptoms are starting points for investigation rather than definitive diagnoses.

#### 3. Investigating Boot Logs

systemd provides tools for inspecting messages from the current and previous boot sessions.

Display messages from the current boot:

```bash
journalctl -b
```

Display messages from the previous boot:

```bash
journalctl -b -1
```

Display kernel messages from the current boot:

```bash
journalctl -k -b
```

Display warning and error messages:

```bash
journalctl -b -p warning
```

Display messages from the current boot with timestamps:

```bash
journalctl -b -o short-iso
```

These commands are useful for identifying errors that occurred during system startup.

Persistent journal storage must be available to inspect older boot sessions.

#### 4. Inspecting Kernel Messages

Kernel messages can provide information about hardware initialization, drivers, storage devices, and kernel errors.

Display kernel messages:

```bash
dmesg
```

Display messages with human-readable timestamps:

```bash
dmesg -T
```

Display only error-level messages:

```bash
dmesg --level=err
```

Search for storage-related messages:

```bash
dmesg | grep -iE 'disk|sda|nvme|scsi|ata'
```

Search for filesystem-related messages:

```bash
dmesg | grep -iE 'filesystem|ext4|xfs|btrfs'
```

Search for hardware or driver errors:

```bash
dmesg | grep -iE 'error|failed|timeout'
```

Some kernel messages may be unavailable to unprivileged users depending on system security settings.

#### 5. Troubleshooting GRUB Problems

If the system cannot find or execute GRUB correctly, it may display errors such as:

- `grub rescue>`
- `unknown filesystem`
- `no such partition`
- `file not found`

Possible causes include:

- Incorrect partition references.
- Missing GRUB modules.
- Damaged boot files.
- Incorrect boot device selection.
- Filesystem or partition changes.
- Incorrect UEFI boot entries.

Useful diagnostic steps include:

1. Identify the firmware boot mode.
2. Inspect the available storage devices.
3. Identify the root and boot partitions.
4. Verify that the required boot files exist.
5. Inspect UEFI boot entries when applicable.
6. Use a live Linux environment if the installed system cannot start.
7. Follow the distribution-specific GRUB recovery procedure.

Useful commands from a working environment include:

```bash
lsblk -f
```

```bash
sudo blkid
```

```bash
sudo efibootmgr -v
```

```bash
ls -lh /boot
```

GRUB repair procedures depend on BIOS versus UEFI and should not be performed using guessed device names or partition paths.

#### 6. Troubleshooting Initramfs Problems

An initramfs shell may appear when the system cannot locate or mount the root filesystem.

Possible causes include:

- Incorrect root UUID.
- Missing storage drivers.
- Missing LVM activation.
- Encrypted volume not unlocked.
- RAID devices not assembled.
- Damaged initramfs image.
- Incorrect kernel boot parameters.

Useful commands from an available recovery shell include:

```bash
cat /proc/cmdline
```

```bash
ls /dev
```

```bash
blkid
```

```bash
lsblk -f
```

On systems using LVM:

```bash
sudo pvs
sudo vgs
sudo lvs
```

These commands help identify storage devices and determine whether the expected root filesystem is available.

If the initramfs image is damaged, regenerate it using the appropriate distribution tool from a working or recovery environment.

#### 7. Troubleshooting `/etc/fstab` Problems

Incorrect filesystem entries in `/etc/fstab` can prevent a system from completing startup.

Common problems include:

- Incorrect UUID values.
- Missing storage devices.
- Invalid filesystem types.
- Incorrect mount options.
- Incorrect mount point paths.
- Network filesystems that are unavailable during boot.

Inspect the file:

```bash
cat /etc/fstab
```

Display filesystem UUIDs:

```bash
sudo blkid
```

Verify mount configuration:

```bash
sudo findmnt --verify
```

Test eligible entries:

```bash
sudo mount -a
```

The `mount -a` command attempts to mount eligible filesystems listed in `/etc/fstab` that are not already mounted.

Before running it, review the file carefully. Incorrect entries can cause additional problems.

For optional non-critical filesystems, options such as `nofail` may help prevent an unavailable device from blocking startup, but they should be used only when appropriate.

#### 8. Troubleshooting Failed systemd Services

Sometimes Linux reaches the kernel and starts systemd, but a service failure prevents normal operation.

List failed units:

```bash
systemctl --failed
```

Inspect a specific service:

```bash
systemctl status service-name
```

Display its logs:

```bash
journalctl -u service-name -b
```

Inspect recent system errors:

```bash
journalctl -b -p err
```

Inspect the boot critical chain:

```bash
systemd-analyze critical-chain
```

If a service is not essential to system startup, its failure may not prevent the entire system from becoming operational.

Investigate the actual dependency and impact before disabling or modifying a service.

#### 9. Using Recovery Environments

If normal startup fails, several recovery options may be available:

- GRUB recovery entries.
- systemd rescue mode.
- systemd emergency mode.
- A Linux live USB.
- A distribution installation or recovery environment.

A live environment can be especially useful when the installed system cannot boot.

Typical recovery operations include:

1. Identify the installed root filesystem.
2. Mount the root filesystem.
3. Mount the separate `/boot` and EFI partitions when required.
4. Activate LVM or RAID if applicable.
5. Enter the installed system using `chroot` when appropriate.
6. Inspect or repair configuration files.
7. Regenerate initramfs or GRUB configuration if necessary.
8. Verify the repair before rebooting.

The exact commands depend on the distribution and storage configuration.

#### 10. A Practical Boot Troubleshooting Workflow

A systematic troubleshooting process reduces the risk of making unnecessary changes.

Follow this general workflow:

**Step 1 — Identify the Failure Stage**

Determine whether the problem occurs during:

- Firmware initialization.
- Boot loader execution.
- Kernel initialization.
- Initramfs execution.
- Root filesystem mounting.
- systemd initialization.
- Service startup.

**Step 2 — Collect Diagnostic Information**

Use available tools such as:

```bash
journalctl -b
dmesg -T
systemctl --failed
lsblk -f
```

**Step 3 — Identify the Most Likely Cause**

Look for:

- Missing devices.
- Invalid UUIDs.
- Failed mount operations.
- Missing drivers.
- Kernel errors.
- Failed services.
- Incorrect boot parameters.

**Step 4 — Apply a Controlled Correction**

Make one change at a time and preserve the original configuration.

**Step 5 — Verify the Result**

Reboot only when necessary and verify that the system reaches the expected target.

**Step 6 — Document the Incident**

Record:

- The original symptoms.
- Diagnostic commands.
- Relevant error messages.
- The identified cause.
- The applied correction.
- The final result.

---

## System Logs

System logs are records of events generated by the Linux kernel, system services, applications, and other system components.

They are essential for understanding system behavior, investigating errors, monitoring security events, and troubleshooting problems.

Linux uses several logging mechanisms, including traditional text-based log files and the systemd journal.

### Understanding Linux System Logs

#### 1. What Are System Logs?

System logs are records of events that occur while the operating system is running.

They provide information about:

- System startup and shutdown.
- Kernel messages.
- Service activity.
- Authentication attempts.
- User sessions.
- Hardware events.
- Network activity.
- Application errors.
- Security-related events.

Logs help administrators understand what happened, when it happened, and which component was involved.

For example, if an SSH login fails, authentication logs may contain information about the failed attempt.

If a service crashes, its logs may reveal the reason for the failure.

#### 2. Linux Logging Architecture

Linux systems can use several components for logging.

A simplified logging architecture looks like this:

```text
+---------------------------+
|      Applications         |
+---------------------------+
             |
             v
+---------------------------+
|      System Services      |
+---------------------------+
             |
             v
+---------------------------+
|       Linux Kernel        |
+---------------------------+
             |
             v
+---------------------------+
|      Logging System       |
|                           |
|  systemd-journald         |
|  rsyslog / syslog-ng      |
+---------------------------+
             |
             v
+---------------------------+
|       Log Storage         |
|                           |
|  Journal Files            |
|  /var/log/                |
+---------------------------+
             |
             v
+---------------------------+
|      Log Analysis         |
|                           |
|  journalctl               |
|  grep / awk               |
|  tail / less              |
+---------------------------+
```

Not every Linux distribution uses exactly the same logging architecture.

Modern systemd-based distributions commonly use `systemd-journald`.

Some distributions also use traditional logging daemons such as `rsyslog` or `syslog-ng` to write messages into text-based files.

#### 3. Understanding Logging Facilities

Traditional syslog-based logging systems classify messages using facilities and priorities.

Facilities identify the source category of a message.

Common facilities include:

| Facility | Description |
|---|---|
| `kern` | Kernel messages |
| `user` | User-level messages |
| `mail` | Mail system messages |
| `daemon` | System daemon messages |
| `auth` | Authentication and authorization messages |
| `authpriv` | Private authentication messages |
| `cron` | Scheduled task messages |
| `syslog` | Syslog-related messages |
| `local0`–`local7` | Custom local facilities |

Facilities help administrators organize and route log messages.

#### 4. Understanding Log Priorities

Log messages are also classified by severity.

The traditional syslog priority levels are:

| Priority | Name | Description |
|---:|---|---|
| 0 | Emergency | System is unusable. |
| 1 | Alert | Immediate action is required. |
| 2 | Critical | Critical conditions. |
| 3 | Error | Error conditions. |
| 4 | Warning | Warning conditions. |
| 5 | Notice | Normal but significant events. |
| 6 | Informational | Informational messages. |
| 7 | Debug | Debugging messages. |

Lower numeric values represent higher severity.

For example, a critical message has a lower numeric priority than an informational message.

#### 5. Common Linux Log Files

Traditional Linux log files are commonly stored in:

```text
/var/log/
```

Some important log files include:

| Log File | Purpose |
|---|---|
| `/var/log/syslog` | General system messages on many Debian-based systems |
| `/var/log/messages` | General system messages on many RHEL-based systems |
| `/var/log/auth.log` | Authentication and authorization events on Debian-based systems |
| `/var/log/secure` | Authentication-related events on many RHEL-based systems |
| `/var/log/kern.log` | Kernel messages on some distributions |
| `/var/log/dmesg` | Boot-time kernel message snapshots on some distributions |
| `/var/log/boot.log` | Boot-related messages on some distributions |
| `/var/log/cron` | Scheduled task logs on some distributions |
| `/var/log/maillog` | Mail-related logs on some distributions |
| `/var/log/wtmp` | Binary records of login sessions |
| `/var/log/btmp` | Binary records of failed login attempts |
| `/var/log/lastlog` | Binary database containing last-login information |

The available files depend on the distribution and logging configuration.

Some systems do not create separate files for every log category because the information is stored in the systemd journal instead.

#### 6. Inspecting the Log Directory

List available log files:

```bash
ls -lh /var/log/
```

Display directory contents recursively:

```bash
ls -R /var/log/
```

Inspect the size of the log directory:

```bash
sudo du -sh /var/log/
```

Find large log files:

```bash
sudo find /var/log/ -type f -size +100M -ls
```

Inspect the permissions of a log file:

```bash
ls -l /var/log/syslog
```

Some log files require administrative privileges to read.

#### 7. Understanding Binary Log Files

Not all Linux logs are plain text files.

Some files use binary formats and must be inspected using specialized commands.

For example:

**wtmp**

Contains historical login and logout session information.

Display login history:

```bash
last
```

**btmp**

Contains failed login attempts.

Display failed login history:

```bash
sudo lastb
```

**lastlog**

Contains information about the most recent login for each user.

Display last-login information:

```bash
lastlog
```

These commands interpret the underlying binary files and present their information in a readable format.

#### 8. Understanding Security and Log Permissions

Logs may contain sensitive information, including:

- Usernames.
- IP addresses.
- Authentication events.
- Service configuration details.
- Application errors.
- Security-related information.

For this reason, Linux uses file permissions and group ownership to control access to log files.

Inspect log directory permissions:

```bash
ls -ld /var/log/
```

Inspect the permissions of a specific log file:

```bash
ls -l /var/log/auth.log
```

Avoid changing log permissions without understanding the security implications.

Log files should generally remain protected from unauthorized modification or deletion.

### Working with systemd Journal

#### 1. Understanding systemd-journald

`systemd-journald` is the logging service provided by systemd.

It collects and stores messages from:

- The Linux kernel.
- System services.
- Applications using the systemd logging interface.
- Standard output and standard error streams of systemd-managed services.
- Other logging sources supported by the system.

Unlike traditional plain-text logging systems, the systemd journal stores messages in a structured binary format.

This allows administrators to search and filter logs using metadata such as:

- Timestamp.
- Service name.
- Process ID.
- User ID.
- System boot identifier.
- Priority.
- Executable name.

The main command used to inspect the journal is `journalctl`.

#### 2. Understanding Journal Storage

The systemd journal commonly uses two storage locations.

**Persistent Journal Storage**

Persistent journals are stored under:

```text
/var/log/journal/
```

They remain available across system reboots, subject to retention and cleanup policies.

**Volatile Journal Storage**

Volatile journals are stored under:

```text
/run/log/journal/
```

They are stored in temporary runtime storage and normally disappear after reboot.

The configured storage behavior depends on systemd configuration.

#### 3. Inspecting Journal Configuration

The main journald configuration file is:

```text
/etc/systemd/journald.conf
```

Inspect its contents:

```bash
cat /etc/systemd/journald.conf
```

Configuration may also be provided through drop-in files under:

```text
/etc/systemd/journald.conf.d/
```

Important settings include:

| Setting | Description |
|---|---|
| `Storage` | Controls journal storage behavior. |
| `Compress` | Controls journal compression. |
| `Seal` | Controls Forward Secure Sealing support. |
| `SystemMaxUse` | Limits disk space used by system journal files. |
| `SystemKeepFree` | Defines space to keep free on the filesystem. |
| `SystemMaxFileSize` | Limits the size of individual journal files. |
| `RuntimeMaxUse` | Limits runtime journal storage usage. |
| `MaxRetentionSec` | Controls maximum journal retention time. |

Common `Storage` values include:

- `volatile`
- `persistent`
- `auto`
- `none`

The `auto` setting generally uses persistent storage when the persistent journal directory exists and otherwise uses runtime storage.

#### 4. Enabling Persistent Journal Storage

To create the persistent journal directory:

```bash
sudo mkdir -p /var/log/journal
```

Set appropriate ownership and permissions:

```bash
sudo systemd-tmpfiles --create --prefix /var/log/journal
```

Restart the journald service:

```bash
sudo systemctl restart systemd-journald
```

Inspect journal storage:

```bash
journalctl --disk-usage
```

The exact behavior depends on journald configuration and distribution defaults.

#### 5. Understanding journalctl

`journalctl` is the primary command-line utility for querying and displaying systemd journal entries.

Display all available journal entries:

```bash
journalctl
```

Display recent entries:

```bash
journalctl -n 20
```

Display the latest entries:

```bash
journalctl -e
```

Display logs without pagination:

```bash
journalctl --no-pager
```

Display logs using a specific output format:

```bash
journalctl -o short-iso
```

The command supports many output formats, including:

- `short`
- `short-iso`
- `short-precise`
- `verbose`
- `json`
- `json-pretty`
- `cat`

For example:

```bash
journalctl -o json-pretty
```

This displays journal entries in a structured JSON format.

#### 6. Inspecting Logs from a Specific Service

You can filter journal entries by systemd unit.

Display SSH service logs:

```bash
sudo journalctl -u ssh
```

On distributions where the service is named `sshd`:

```bash
sudo journalctl -u sshd
```

Display NetworkManager logs:

```bash
sudo journalctl -u NetworkManager
```

Display systemd service manager logs:

```bash
sudo journalctl -u systemd
```

Display logs from multiple units:

```bash
sudo journalctl -u ssh -u NetworkManager
```

Replace the unit names with services available on your system.

#### 7. Understanding Journal Boot Identifiers

systemd assigns an identifier to each boot session.

This allows administrators to inspect logs from specific startup sessions.

Display available boot sessions:

```bash
journalctl --list-boots
```

Display logs from the current boot:

```bash
journalctl -b
```

Display logs from the previous boot:

```bash
journalctl -b -1
```

Display logs from two boots ago:

```bash
journalctl -b -2
```

Display kernel messages from the previous boot:

```bash
journalctl -k -b -1
```

This feature is particularly useful when a system fails during startup and an administrator needs to investigate the previous boot.

#### 8. Understanding Journal Disk Usage

The journal may consume significant disk space over time.

Display current journal disk usage:

```bash
journalctl --disk-usage
```

Vacuum archived journal files to keep approximately 500 MB of archived journal data:

```bash
sudo journalctl --vacuum-size=500M
```

Remove archived journal files older than 14 days:

```bash
sudo journalctl --vacuum-time=14d
```

Limit the number of archived journal files:

```bash
sudo journalctl --vacuum-files=5
```

Vacuum operations remove archived journal files, not necessarily the currently active journal file.

For long-term storage control, configure appropriate journald limits rather than relying only on manual cleanup.

#### 9. Forward Secure Sealing

systemd journald supports Forward Secure Sealing (FSS) for protecting the integrity of journal data under supported configurations.

FSS uses cryptographic sealing mechanisms to help detect unauthorized modifications to journal data.

It is not automatically enabled on every system and requires appropriate setup.

This feature is particularly relevant in environments where log integrity and security auditing are important.

### Viewing and Filtering System Logs

#### 1. Using cat to Display Log Files

The `cat` command displays the contents of a file.

Example:

```bash
cat /var/log/syslog
```

This is suitable for smaller log files.

For large log files, commands such as `less` are generally more practical.

#### 2. Using less to Read Large Logs

The `less` command allows users to navigate through large log files.

Example:

```bash
sudo less /var/log/syslog
```

Useful navigation commands inside `less` include:

| Key | Action |
|---|---|
| `Space` | Move forward one screen |
| `b` | Move backward one screen |
| `/pattern` | Search forward |
| `?pattern` | Search backward |
| `n` | Find the next match |
| `N` | Find the previous match |
| `g` | Go to the beginning |
| `G` | Go to the end |
| `q` | Quit |

This is useful when investigating large log files without loading the entire file into a terminal at once.

#### 3. Using grep to Search Logs

`grep` searches for matching text patterns.

Search for errors:

```bash
sudo grep -i "error" /var/log/syslog
```

Search for warnings:

```bash
sudo grep -i "warning" /var/log/syslog
```

Search for failed authentication attempts:

```bash
sudo grep -i "failed" /var/log/auth.log
```

Search for multiple patterns:

```bash
sudo grep -Ei "error|failed|critical" /var/log/syslog
```

Display matching line numbers:

```bash
sudo grep -in "error" /var/log/syslog
```

Search recursively through log files:

```bash
sudo grep -Rin "failed" /var/log/
```

The actual authentication and general log file locations depend on the distribution.

#### 4. Using journalctl to Filter by Priority

You can filter journal entries according to their severity.

Display emergency messages:

```bash
journalctl -p emerg
```

Display critical messages:

```bash
journalctl -p crit
```

Display error messages:

```bash
journalctl -p err
```

Display warning messages:

```bash
journalctl -p warning
```

Display warning messages and more severe messages:

```bash
journalctl -p warning..emerg
```

Display error messages from the current boot:

```bash
journalctl -b -p err
```

#### 5. Filtering Logs by Time

`journalctl` supports time-based filtering.

Display logs from today:

```bash
journalctl --since today
```

Display logs from yesterday:

```bash
journalctl --since yesterday
```

Display logs from the last hour:

```bash
journalctl --since "1 hour ago"
```

Display logs from the last 30 minutes:

```bash
journalctl --since "30 minutes ago"
```

Display logs between specific timestamps:

```bash
journalctl \
    --since "2026-11-29 08:00:00" \
    --until "2026-11-29 12:00:00"
```

The timestamps should be interpreted according to the system's configured time zone unless an explicit time zone is supplied.

#### 6. Filtering Logs by Process and User

You can filter journal messages using process and user metadata.

Filter by process ID:

```bash
journalctl _PID=1234
```

Filter by executable path:

```bash
journalctl _EXE=/usr/sbin/sshd
```

Filter by user ID:

```bash
journalctl _UID=1000
```

These filters are useful when investigating the activity of a specific process or user.

The requested metadata must be available in the journal entries.

#### 7. Combining Log Filtering Commands

You can combine `journalctl`, `grep`, `sort`, and other commands to perform more advanced log analysis.

Count error messages:

```bash
journalctl -p err -b | wc -l
```

Search for authentication failures:

```bash
journalctl -b | grep -i "failed password"
```

Find SSH-related messages:

```bash
journalctl -b | grep -i ssh
```

Display the latest error messages:

```bash
journalctl -p err -n 20
```

Count messages containing the word `error`:

```bash
journalctl -b | grep -ic "error"
```

These pipelines can be adapted to investigate specific system problems.

#### 8. Using awk to Analyze Log Data

`awk` can extract fields from structured log messages.

For example, display the first field of each line:

```bash
awk '{print $1}' /var/log/syslog
```

Display the first three fields:

```bash
awk '{print $1, $2, $3}' /var/log/syslog
```

Count occurrences of messages containing a specific word:

```bash
awk '/error/ {count++} END {print count+0}' /var/log/syslog
```

The exact fields depend on the log format.

For reliable analysis, first inspect the log structure rather than assuming that every log file uses the same field positions.

### Monitoring Logs in Real Time

#### 1. Understanding Real-Time Log Monitoring

Real-time log monitoring allows administrators to observe new log entries as they are generated.

This is useful when:

- Starting or stopping a service.
- Testing authentication.
- Investigating application failures.
- Monitoring network activity.
- Troubleshooting hardware problems.
- Observing system startup behavior.

Instead of repeatedly opening a log file, administrators can monitor new entries continuously.

#### 2. Using tail to Monitor Log Files

The `tail` command displays the last lines of a file.

Display the last ten lines:

```bash
tail /var/log/syslog
```

Display the last fifty lines:

```bash
tail -n 50 /var/log/syslog
```

Follow new log entries:

```bash
sudo tail -f /var/log/syslog
```

Follow a specific authentication log:

```bash
sudo tail -f /var/log/auth.log
```

Press `Ctrl+C` to stop monitoring.

#### 3. Understanding tail -F

The `-F` option follows a log file by its name and retries if the file is replaced or recreated.

Example:

```bash
sudo tail -F /var/log/syslog
```

This is useful when log rotation occurs while monitoring a file.

The difference is important:

- `tail -f` generally follows the currently opened file.
- `tail -F` retries and follows the file by name when it is replaced or recreated.

#### 4. Monitoring the systemd Journal

You can follow new journal entries using:

```bash
journalctl -f
```

Monitor a specific service:

```bash
sudo journalctl -u ssh -f
```

Monitor kernel messages:

```bash
sudo journalctl -k -f
```

Display only error-level messages while following:

```bash
journalctl -f -p err
```

These commands are useful for observing events as they happen.

#### 5. Monitoring Multiple Services

You can monitor multiple services simultaneously.

Example:

```bash
sudo journalctl -f \
    -u ssh \
    -u NetworkManager
```

This displays new entries from both services.

It is useful when investigating problems involving multiple components.

#### 6. Monitoring Authentication Events

Authentication logs are particularly important for security monitoring.

On Debian and Ubuntu systems:

```bash
sudo tail -f /var/log/auth.log
```

On many RHEL-based systems:

```bash
sudo tail -f /var/log/secure
```

Using the systemd journal:

```bash
sudo journalctl -f -u ssh
```

Or:

```bash
sudo journalctl -f -u sshd
```

Monitor failed authentication attempts:

```bash
sudo journalctl -f | grep -i "failed"
```

The service name and log destination depend on the distribution and SSH server configuration.

#### 7. Monitoring Kernel Messages

Kernel messages can reveal hardware, driver, and device-related problems.

Follow kernel messages:

```bash
sudo dmesg --follow
```

Alternatively:

```bash
sudo journalctl -kf
```

Monitor messages related to storage:

```bash
sudo journalctl -kf | grep -iE 'disk|nvme|ata|scsi'
```

This can help identify storage device errors while performing controlled tests.

#### 8. Stopping and Managing Log Monitoring

Real-time monitoring commands normally continue running until interrupted.

Use:

```text
Ctrl + C
```

to stop the current command.

When monitoring several sources, keep each command in a separate terminal session or use a terminal multiplexer such as `tmux`.

Avoid leaving unnecessary monitoring sessions running indefinitely on production systems.

### Understanding Log Rotation

#### 1. What Is Log Rotation?

Log rotation is the process of managing log files as they grow over time.

Applications and services continuously generate log messages.

Without log rotation, log files may consume large amounts of disk space.

Log rotation helps:

- Prevent excessive disk usage.
- Keep current logs smaller.
- Preserve historical logs.
- Compress older log files.
- Remove outdated logs.
- Maintain manageable log archives.

For example, a log file may be rotated when it reaches a configured size or when a scheduled interval occurs.

#### 2. Understanding the Log Rotation Process

A typical log rotation process looks like this:

```text
Current Log
    |
    v
/var/log/application.log
    |
    | Rotation
    v
/var/log/application.log.1
    |
    | Compression
    v
/var/log/application.log.1.gz
    |
    | Older Rotations
    v
/var/log/application.log.2.gz
/var/log/application.log.3.gz
    |
    | Retention Limit Reached
    v
Oldest Archives Removed
```

The exact naming and rotation behavior depend on the configuration.

#### 3. Understanding logrotate

`logrotate` is a commonly used Linux utility for managing log files.

It can:

- Rotate logs daily, weekly, or monthly.
- Rotate logs based on file size.
- Compress old logs.
- Retain a configured number of archives.
- Create new log files.
- Run scripts before or after rotation.
- Notify services when log files are replaced.

The main configuration file is:

```text
/etc/logrotate.conf
```

Additional application-specific configuration files are commonly stored under:

```text
/etc/logrotate.d/
```

#### 4. Inspecting Logrotate Configuration

Display the main configuration:

```bash
cat /etc/logrotate.conf
```

List application-specific configurations:

```bash
ls -l /etc/logrotate.d/
```

Inspect an individual configuration:

```bash
cat /etc/logrotate.d/rsyslog
```

The available configuration files depend on installed packages and distribution defaults.

#### 5. Understanding Common Logrotate Directives

A typical logrotate configuration may look like this:

```text
/var/log/example.log {
    daily
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
    create 0640 root adm
}
```

Important directives include:

| Directive | Description |
|---|---|
| `daily` | Rotate logs daily. |
| `weekly` | Rotate logs weekly. |
| `monthly` | Rotate logs monthly. |
| `size` | Rotate when a configured size threshold is reached. |
| `rotate` | Number of rotated files to retain. |
| `compress` | Compress rotated logs. |
| `delaycompress` | Delay compression until the next rotation. |
| `missingok` | Do not report an error if the log file is missing. |
| `notifempty` | Do not rotate empty log files. |
| `copytruncate` | Copy the log and truncate the original file. |
| `create` | Create a new log file after rotation. |
| `dateext` | Use dates in rotated filenames. |
| `olddir` | Store rotated files in another directory. |
| `sharedscripts` | Run scripts once for a group of log files. |
| `postrotate` | Execute commands after rotation. |
| `prerotate` | Execute commands before rotation. |

The `copytruncate` option can be useful for applications that cannot reopen their log files, but it has a small risk of losing log data during the copy-and-truncate operation.

#### 6. Understanding Log Rotation Scheduling

Log rotation is commonly triggered through scheduled system tasks.

Depending on the distribution, it may be managed by:

- Cron.
- systemd timers.
- Distribution-specific scheduling mechanisms.

Inspect the logrotate systemd timer:

```bash
systemctl status logrotate.timer
```

Inspect the timer schedule:

```bash
systemctl list-timers logrotate.timer
```

Some systems use cron or another mechanism instead.

#### 7. Testing Logrotate Configuration

You can test a logrotate configuration without performing actual rotation:

```bash
sudo logrotate -d /etc/logrotate.conf
```

The `-d` option enables debug mode and does not modify log files.

Force rotation for testing:

```bash
sudo logrotate -f /etc/logrotate.conf
```

**Important:** The `-f` option forces rotation and can modify log files. Use it carefully, preferably with a test configuration and test log file.

Inspect logrotate status:

```bash
cat /var/lib/logrotate/status
```

This file tracks the last rotation time for monitored logs on many systems.

#### 8. Creating a Custom Logrotate Configuration

You can create a configuration for a test application.

Example:

```text
/var/log/rootbound.log {
    daily
    rotate 5
    compress
    delaycompress
    missingok
    notifempty
    create 0640 root adm
}
```

Save the configuration as:

```text
/etc/logrotate.d/rootbound
```

Before applying it, test the configuration:

```bash
sudo logrotate -d /etc/logrotate.d/rootbound
```

The user and group specified in `create` must exist on the system.

A production application may also need a reload or reopen signal after rotation, depending on how it handles log files.

### Analyzing Logs for Troubleshooting

#### 1. Why Log Analysis Is Important

Log analysis is the process of examining recorded events to understand system behavior and identify problems.

Logs provide valuable evidence when troubleshooting:

- Service failures.
- Boot problems.
- Authentication failures.
- Network connectivity issues.
- Storage problems.
- Application crashes.
- Hardware errors.
- Unexpected system behavior.

A good troubleshooting process uses logs together with system status, configuration files, and command output.

#### 2. Identifying Error Messages

A useful starting point is to search for messages containing common error indicators.

Search for errors in the current boot:

```bash
journalctl -b | grep -i error
```

Search for warnings:

```bash
journalctl -b | grep -i warning
```

Search for critical messages:

```bash
journalctl -b -p crit
```

Display all error-level messages:

```bash
journalctl -b -p err
```

Search traditional log files:

```bash
sudo grep -iE 'error|failed|critical' /var/log/syslog
```

These searches help narrow down the investigation, but not every error message indicates a serious system problem.

#### 3. Investigating Boot Failures

When a system fails during startup, inspect the logs from the current or previous boot.

Display current boot errors:

```bash
journalctl -b -p err
```

Display previous boot errors:

```bash
journalctl -b -1 -p err
```

Inspect kernel messages:

```bash
journalctl -k -b
```

Inspect failed systemd units:

```bash
systemctl --failed
```

Inspect the boot critical chain:

```bash
systemd-analyze critical-chain
```

Look for:

- Failed mount operations.
- Missing devices.
- Kernel errors.
- Failed dependencies.
- Service startup failures.
- Timeout messages.

#### 4. Investigating Authentication Failures

Authentication logs are useful for identifying login problems and suspicious activity.

Search for failed password attempts:

```bash
sudo grep -i "failed password" /var/log/auth.log
```

Search for invalid usernames:

```bash
sudo grep -i "invalid user" /var/log/auth.log
```

Search the systemd journal:

```bash
sudo journalctl -u ssh | grep -i failed
```

On systems using `sshd`:

```bash
sudo journalctl -u sshd | grep -i failed
```

Display historical login sessions:

```bash
last
```

Display failed login attempts:

```bash
sudo lastb
```

Look for:

- Repeated failed authentication attempts.
- Unexpected login times.
- Unknown source IP addresses.
- Invalid usernames.
- Unexpected privileged access.

A failed login does not automatically mean an attack is taking place. Investigate the surrounding events and system context.

#### 5. Investigating Service Failures

When a service fails, inspect its status and associated journal entries.

Display failed services:

```bash
systemctl --failed
```

Inspect a service:

```bash
sudo systemctl status nginx
```

Display its logs:

```bash
sudo journalctl -u nginx
```

Display recent service logs:

```bash
sudo journalctl -u nginx -n 50
```

Inspect logs from the current boot:

```bash
sudo journalctl -u nginx -b
```

Look for:

- Configuration errors.
- Permission problems.
- Missing files.
- Port conflicts.
- Dependency failures.
- Resource limitations.
- Application-specific errors.

Replace `nginx` with the service you are investigating.

#### 6. Investigating Storage Problems

Storage-related log messages can reveal hardware and filesystem issues.

Search kernel messages:

```bash
sudo dmesg -T | grep -iE 'disk|nvme|ata|scsi'
```

Search for filesystem errors:

```bash
sudo journalctl -k | grep -iE 'ext4|xfs|btrfs|filesystem'
```

Inspect disk space:

```bash
df -h
```

Inspect inode usage:

```bash
df -i
```

Inspect storage devices:

```bash
lsblk -f
```

Look for:

- I/O errors.
- Filesystem corruption messages.
- Device timeouts.
- Disk disconnections.
- Read-only filesystem messages.
- Insufficient disk space.
- Inode exhaustion.

Logs should be interpreted together with filesystem and device information.

#### 7. Investigating Network Problems

Network-related logs can help identify problems involving interfaces, DHCP, DNS, and network services.

Search for network-related journal entries:

```bash
journalctl -b | grep -iE 'network|dhcp|dns|link'
```

Inspect NetworkManager logs:

```bash
sudo journalctl -u NetworkManager
```

Inspect systemd-networkd logs:

```bash
sudo journalctl -u systemd-networkd
```

Inspect interface information:

```bash
ip addr show
```

Inspect routing:

```bash
ip route
```

Inspect DNS configuration:

```bash
resolvectl status
```

Look for:

- DHCP lease failures.
- Interface state changes.
- DNS resolution errors.
- Network device timeouts.
- Missing routes.
- Authentication failures.

#### 8. Understanding Log Timestamps

Timestamps are essential for correlating events across different services.

Display journal timestamps in ISO format:

```bash
journalctl -o short-iso
```

Display precise timestamps:

```bash
journalctl -o short-precise
```

Inspect the system time:

```bash
timedatectl
```

Inspect the configured time zone:

```bash
timedatectl status
```

Incorrect system time can make log analysis more difficult, especially when comparing events from multiple machines.

Time synchronization is therefore important for reliable troubleshooting and security investigations.

#### 9. Correlating Events Across Multiple Logs

Some problems involve multiple system components.

For example, a network service may fail because:

1. A network interface becomes unavailable.
2. DHCP fails to assign an address.
3. DNS configuration becomes unavailable.
4. The application cannot reach its remote dependency.

In this situation, examining only the application's log may not reveal the root cause.

A better approach is to compare events from:

- Kernel logs.
- Network service logs.
- DNS-related logs.
- Application logs.
- Authentication logs.

Use timestamps to establish the sequence of events.

#### 10. Creating a Basic Log Analysis Workflow

A practical log investigation can follow these steps.

**Step 1 — Identify the Problem**

Determine which system component is affected.

**Step 2 — Identify the Relevant Logs**

Select the appropriate journal unit or log file.

**Step 3 — Define the Time Range**

Use `--since` and `--until` to narrow the investigation.

**Step 4 — Filter Relevant Messages**

Use `grep`, `awk`, and journal filters.

**Step 5 — Identify Patterns**

Look for repeated failures, warnings, or unusual events.

**Step 6 — Correlate Events**

Compare timestamps across different services and system components.

**Step 7 — Verify the Cause**

Use system inspection commands to confirm the suspected problem.

**Step 8 — Apply a Correction**

Make a controlled configuration or service change.

**Step 9 — Monitor the Result**

Follow the relevant logs and verify that the issue has been resolved.

#### 11. Basic Log Analysis Example

The following command sequence collects several useful diagnostic details:

```bash
#!/bin/bash

REPORT="system-log-report.txt"

{
    echo "===================================="
    echo "       ROOTBOUND SYSTEM LOG REPORT"
    echo "===================================="

    echo
    echo "===== Date and Time ====="
    date

    echo
    echo "===== Hostname ====="
    hostname

    echo
    echo "===== Current Boot Errors ====="
    journalctl -b -p err --no-pager -n 30

    echo
    echo "===== Failed Services ====="
    systemctl --failed --no-pager

    echo
    echo "===== Kernel Errors ====="
    journalctl -k -b -p err --no-pager -n 30

    echo
    echo "===== Recent Authentication Events ====="
    journalctl -b -u ssh --no-pager -n 20

    echo
    echo "===== Journal Disk Usage ====="
    journalctl --disk-usage

    echo
    echo "===== Disk Space ====="
    df -h

    echo
    echo "===== Inode Usage ====="
    df -i

    echo
    echo "===== End of Report ====="

} > "$REPORT" 2>&1

echo "Report saved to: $REPORT"
```

This script creates a basic system log report.

Some distributions use `sshd` instead of `ssh` for the SSH service. You may need to adjust that section.

The script also requires appropriate permissions to read all requested logs and service information.

#### 12. Best Practices for Log Analysis

When investigating system logs:

- Check the time range before analyzing large logs.
- Start with critical and error-level messages.
- Inspect the surrounding messages for context.
- Compare events from different services.
- Check system time and time synchronization.
- Avoid assuming that every warning indicates a failure.
- Protect authentication and security logs.
- Use log rotation to control disk usage.
- Preserve relevant logs before performing destructive cleanup.
- Document important findings and corrective actions.

---

## Summary

Linux booting and system logging are essential topics for understanding how an operating system starts, operates, and recovers from failures.

The Linux boot process involves several stages, including firmware initialization, boot loader execution, kernel initialization, initramfs preparation, root filesystem mounting, and init system startup.

Boot loaders such as GRUB allow users to select operating systems, load kernels, and configure startup parameters.

systemd targets define the system state reached during startup, while recovery targets provide alternative environments for troubleshooting.

System logs record important events generated by the kernel, services, and applications.

Modern systemd-based distributions commonly use `systemd-journald` and `journalctl` to collect and inspect structured log messages. Traditional text-based logs and tools such as `rsyslog` and `logrotate` remain important across many Linux environments.

The following table summarizes the most important commands introduced in this section.

| Command | Purpose |
|---|---|
| `uname -r` | Display the running kernel version. |
| `dmesg` | Display kernel messages. |
| `lsblk -f` | Inspect storage devices and filesystems. |
| `efibootmgr -v` | Inspect UEFI boot entries. |
| `systemd-analyze` | Inspect system boot performance. |
| `systemd-analyze blame` | Display service startup durations. |
| `systemd-analyze critical-chain` | Inspect the boot dependency chain. |
| `cat /proc/cmdline` | Display active kernel boot parameters. |
| `update-grub` | Regenerate GRUB configuration on supported systems. |
| `grub-mkconfig` | Generate a GRUB configuration file. |
| `systemctl get-default` | Display the default systemd target. |
| `systemctl set-default` | Configure the default systemd target. |
| `systemctl isolate` | Switch to a different systemd target. |
| `systemctl --failed` | Display failed systemd units. |
| `journalctl` | Display system journal entries. |
| `journalctl -b` | Display logs from the current boot. |
| `journalctl -b -1` | Display logs from the previous boot. |
| `journalctl -u` | Filter logs by systemd unit. |
| `journalctl -p` | Filter logs by priority. |
| `journalctl -f` | Follow new journal entries. |
| `journalctl --disk-usage` | Display journal disk usage. |
| `journalctl --vacuum-size` | Remove archived journal files based on size. |
| `tail -f` | Follow new lines in a log file. |
| `grep` | Search log files for patterns. |
| `last` | Display login history. |
| `lastb` | Display failed login attempts. |
| `lastlog` | Display last-login information. |
| `logrotate` | Manage log rotation. |

## Best Practices

### Boot Management

- Understand the complete Linux boot sequence.
- Keep boot loader configuration consistent with the installed system.
- Avoid editing generated GRUB configuration files directly.
- Keep at least one known-working kernel when possible.
- Verify kernel and initramfs files before rebooting after updates.
- Understand the differences between BIOS and UEFI.
- Keep a recovery environment available.
- Test kernel parameters temporarily before making them permanent.
- Avoid modifying boot configuration without a backup.
- Verify boot configuration after changing storage devices or filesystems.

### System Logging

- Monitor system logs regularly.
- Investigate repeated errors and unexpected warnings.
- Use `journalctl` to filter logs by service, boot, priority, and time.
- Configure persistent journal storage when historical logs are required.
- Use log rotation to prevent excessive disk usage.
- Protect authentication and security logs from unauthorized access.
- Monitor available disk space in `/var/log`.
- Preserve relevant logs before performing cleanup.
- Keep system clocks synchronized.
- Document important system incidents and their solutions.

## Additional Resources

### Linux Boot Process and Boot Loaders

- [GNU GRUB Manual](https://www.gnu.org/software/grub/manual/grub/)
- [UEFI Specifications](https://uefi.org/specifications)
- [Linux Kernel Documentation](https://docs.kernel.org/)
- [systemd Documentation](https://systemd.io/)
- [systemd-analyze Manual](https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html)
- [Linux Kernel Parameters](https://docs.kernel.org/admin-guide/kernel-parameters.html)

### System Logs and Log Management

- [systemd-journald Manual](https://www.freedesktop.org/software/systemd/man/latest/systemd-journald.service.html)
- [journalctl Manual](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
- [logrotate Manual](https://github.com/logrotate/logrotate)
- [rsyslog Documentation](https://www.rsyslog.com/doc/)
- [Linux man-pages Project](https://www.kernel.org/doc/man-pages/)


## Practical Exercises

The following exercises are designed to reinforce the concepts and commands introduced throughout this day. Practice them in a Linux virtual machine with an additional virtual disk whenever possible.

**Important:** Some exercises involve partitioning, formatting, and modifying storage devices. These operations can destroy existing data. Never perform them on your primary system disk or a disk containing important files.

### Exercise 1 — Inspecting Disks and Block Devices

**Objective:** Learn how to identify storage devices and inspect their properties.

1. Display all detected block devices using `lsblk`.
2. Display filesystem information using `lsblk -f`.
3. List all available disks and partitions using `sudo fdisk -l`.
4. Display filesystem UUIDs and labels using `sudo blkid`.
5. Display mounted filesystems using `findmnt`.
6. Check available storage space using `df -h`.
7. Display filesystem types using `df -hT`.
8. Inspect the contents of `/proc/partitions`.
9. Identify the difference between a disk and its partitions.
10. Identify which device contains your root filesystem.

**Expected Result:** You should be able to identify available storage devices, their partitions, filesystem types, sizes, and mount points.

### Exercise 2 — Working with Block Devices

**Objective:** Understand how Linux represents and manages block devices.

1. Inspect the device files inside `/dev`.
2. Identify block devices using `ls -l /dev`.
3. Display the major and minor numbers of a block device.
4. Inspect the logical sector size of a disk using `blockdev`.
5. Display the total size of a block device in bytes.
6. Inspect available loop devices using `losetup -a`.
7. Create a 500 MB disk image using `truncate`.
8. Associate the image with an available loop device using `losetup`.
9. Inspect the newly created loop device using `lsblk`.
10. Detach the loop device when finished.

Example:

```bash
truncate -s 500M disk.img
sudo losetup --find --show disk.img
sudo losetup -a
lsblk
```

**Expected Result:** You should understand block device identification and be able to work with loop devices safely.

### Exercise 3 — Understanding Disk Partitioning

**Objective:** Learn how partition tables work and how to inspect disk partitions.

1. Display all available partition tables using `sudo fdisk -l`.
2. Identify whether your test disk uses MBR or GPT.
3. Inspect a disk using `sudo parted`.
4. Display the partition table using `sudo parted /dev/sdb print`.
5. Identify the difference between primary, extended, and logical partitions in MBR.
6. Compare MBR and GPT partitioning schemes.
7. Identify the EFI System Partition on a UEFI-based system, if present.
8. Display partition information using `lsblk`.
9. Explain why partitions are useful.
10. Describe the risks of changing a partition table.

**Expected Result:** You should understand partition tables, disk layouts, and the differences between MBR and GPT.

### Exercise 4 — Creating and Managing Partitions

**Objective:** Practice creating and managing partitions using Linux partitioning tools.

Use a separate disposable virtual disk or disk image.

1. Create a 2 GB disk image using `truncate`.
2. Associate the image with a loop device using `losetup`.
3. Create a GPT partition table using `parted`.
4. Create a partition occupying approximately half of the disk.
5. Create a second partition using the remaining space.
6. Display the partition layout using `parted`.
7. Inspect the new partitions using `lsblk`.
8. Use `fdisk` or `cfdisk` to explore partition management operations.
9. Explain the difference between deleting a partition and formatting it.
10. Detach the loop device after completing the exercise.

Example:

```bash
truncate -s 2G partition-lab.img

sudo losetup --find --show -P partition-lab.img

lsblk
```

Assume the assigned device is `/dev/loop0`.

```bash
sudo parted /dev/loop0 mklabel gpt

sudo parted /dev/loop0 mkpart primary ext4 1MiB 50%

sudo parted /dev/loop0 mkpart primary ext4 50% 100%

sudo partprobe /dev/loop0

lsblk /dev/loop0
```

**Expected Result:** You should be able to create and inspect GPT partitions using Linux partitioning utilities.

### Exercise 5 — Creating and Managing Filesystems

**Objective:** Learn how to create, identify, and manage different filesystem types.

Use a disposable partition or a suitable loop-device partition.

1. Create an ext4 filesystem using `mkfs.ext4`.
2. Assign a label to the filesystem.
3. Inspect filesystem information using `blkid`.
4. Display filesystem information using `lsblk -f`.
5. Mount the filesystem temporarily.
6. Create a test directory and several files.
7. Inspect the filesystem using `df -hT`.
8. Unmount the filesystem.
9. Explore the commands used to create XFS and Btrfs filesystems.
10. Compare ext4, XFS, and Btrfs.

Example:

```bash
sudo mkfs.ext4 -L DataDisk /dev/loop0p1

sudo mkdir -p /mnt/filesystem-test

sudo mount /dev/loop0p1 /mnt/filesystem-test

sudo mkdir /mnt/filesystem-test/documents

sudo touch /mnt/filesystem-test/documents/file1.txt

df -hT /mnt/filesystem-test

sudo umount /mnt/filesystem-test
```

**Expected Result:** You should be able to create, label, inspect, mount, and unmount filesystems.

### Exercise 6 — Checking and Repairing Filesystems

**Objective:** Understand filesystem checking tools and basic recovery procedures.

1. Identify the filesystem type of a test partition.
2. Inspect the filesystem using `blkid`.
3. Explore the `fsck` command and its available options.
4. Run a filesystem check on an unmounted ext4 test filesystem.
5. Use `e2fsck` to inspect an ext4 filesystem.
6. Explore the `xfs_repair` utility.
7. Inspect the purpose of the `btrfs check` command.
8. Explain why filesystem repair tools should generally not be run on mounted filesystems.
9. Explore how SMART tools can help identify physical disk problems.
10. Describe the difference between filesystem corruption and hardware failure.

Example:

```bash
sudo e2fsck -f /dev/loop0p1
```

**Important:** Only run filesystem repair commands against an unmounted disposable test filesystem. Do not intentionally corrupt a filesystem on your primary system.

**Expected Result:** You should understand how to inspect filesystem health and select appropriate filesystem-specific checking tools.

### Exercise 7 — Understanding Inodes

**Objective:** Learn how Linux stores file metadata and manages inode information.

1. Create a directory named `inode-lab`.
2. Create five test files inside it.
3. Display inode numbers using `ls -i`.
4. Display detailed file metadata using `stat`.
5. Create a hard link to one of the files.
6. Compare the inode numbers of the original file and its hard link.
7. Display the link count using `stat`.
8. Create a symbolic link and compare its inode with the original file.
9. Display filesystem inode usage using `df -i`.
10. Explain what happens when a filesystem runs out of inodes.

Example:

```bash
mkdir inode-lab

cd inode-lab

touch file1.txt file2.txt file3.txt

ls -i

ln file1.txt hardlink.txt

ln -s file1.txt symlink.txt

ls -li

stat file1.txt

df -i .
```

**Expected Result:** You should understand inode numbers, file metadata, hard links, symbolic links, and inode usage.

### Exercise 8 — Mounting and Unmounting Filesystems

**Objective:** Practice attaching and detaching filesystems from the Linux directory hierarchy.

1. Create a mount point named `/mnt/storage`.
2. Identify an available test partition.
3. Mount the partition using `mount`.
4. Verify the mount using `findmnt`.
5. Display filesystem usage using `df -h`.
6. Create a directory and a test file inside the mounted filesystem.
7. Mount the filesystem in read-only mode.
8. Inspect the mount options.
9. Identify processes using the mount point.
10. Unmount the filesystem using `umount`.

Example:

```bash
sudo mkdir -p /mnt/storage

sudo mount /dev/sdb1 /mnt/storage

findmnt /mnt/storage

df -hT /mnt/storage

sudo umount /mnt/storage
```

Use your actual test partition instead of `/dev/sdb1`.

**Expected Result:** You should be able to mount, inspect, and safely unmount filesystems.

### Exercise 9 — Managing Persistent Mounts with /etc/fstab

**Objective:** Learn how to configure filesystems to mount automatically during system startup.

1. Display the current `/etc/fstab` configuration.
2. Create a backup of `/etc/fstab`.
3. Identify the UUID of your test filesystem using `blkid`.
4. Create a mount point named `/mnt/persistent`.
5. Add a new entry to `/etc/fstab` using the filesystem UUID.
6. Use `findmnt --verify` to validate the configuration.
7. Test the configuration using `mount -a`.
8. Verify that the filesystem is mounted.
9. Unmount the filesystem and test automatic mounting again.
10. Restore the original configuration if you no longer need the test entry.

Example fstab entry:

```text
UUID=your-filesystem-uuid /mnt/persistent ext4 defaults,nofail 0 2
```

**Important:** Replace the UUID and filesystem type with the actual values from your test partition. Always keep a backup of `/etc/fstab` and verify the configuration before rebooting.

**Expected Result:** You should be able to configure and verify persistent filesystem mounts.

### Exercise 10 — Working with Logical Volume Management (LVM)

**Objective:** Understand the LVM architecture and practice creating Physical Volumes, Volume Groups, and Logical Volumes.

Use disposable virtual disks or loop devices.

1. Inspect available storage devices.
2. Identify two unused test devices.
3. Initialize them as Physical Volumes using `pvcreate`.
4. Display Physical Volume information using `pvs`.
5. Create a Volume Group named `vg_lab`.
6. Display Volume Group information using `vgs`.
7. Create a 1 GB Logical Volume named `lv_data`.
8. Inspect Logical Volume information using `lvs`.
9. Create an ext4 filesystem on the Logical Volume.
10. Mount the Logical Volume.
11. Create test files inside the mounted filesystem.
12. Inspect available free space in the Volume Group.
13. Explore how to extend a Logical Volume.
14. Unmount the filesystem and clean up the test LVM configuration when finished.

Example command sequence:

```bash
sudo pvcreate /dev/sdb1

sudo vgcreate vg_lab /dev/sdb1

sudo lvcreate -L 1G -n lv_data vg_lab

sudo mkfs.ext4 /dev/vg_lab/lv_data

sudo mkdir -p /mnt/lvm-lab

sudo mount /dev/vg_lab/lv_data /mnt/lvm-lab

sudo pvs

sudo vgs

sudo lvs
```

**Expected Result:** You should understand how Physical Volumes, Volume Groups, and Logical Volumes work together.

### Exercise 11 — Extending and Resizing Logical Volumes

**Objective:** Practice expanding LVM storage and resizing filesystems.

Continue with the test LVM environment from the previous exercise.

1. Inspect the current size of `lv_data`.
2. Check the available free space in `vg_lab`.
3. Extend the Logical Volume by 500 MB.
4. Use `lvextend -r` to extend both the Logical Volume and supported filesystem.
5. Verify the new filesystem size using `df -h`.
6. Inspect the Logical Volume using `lvs`.
7. Explore how `resize2fs` grows an ext4 filesystem.
8. Explore how `xfs_growfs` grows an XFS filesystem.
9. Explain why XFS cannot be shrunk.
10. Describe the correct order of operations when shrinking an ext4 filesystem and its Logical Volume.

Example:

```bash
sudo lvextend -r -L +500M /dev/vg_lab/lv_data

sudo lvs

df -hT /mnt/lvm-lab
```

**Expected Result:** You should be able to extend Logical Volumes and understand the relationship between logical storage size and filesystem size.

### Exercise 12 — Adding and Managing Disks

**Objective:** Learn how to prepare a newly attached disk and make it available for permanent use.

Use a separate virtual disk.

1. Add a new virtual disk to your Linux virtual machine.
2. Identify the new disk using `lsblk`.
3. Inspect its size and existing partition information.
4. Create a GPT partition table.
5. Create a new partition.
6. Create an ext4 filesystem on the partition.
7. Assign a filesystem label.
8. Create a mount point named `/mnt/new-disk`.
9. Mount the new filesystem.
10. Verify available storage using `df -hT`.
11. Configure persistent mounting through `/etc/fstab`.
12. Verify the configuration using `findmnt --verify` and `mount -a`.

**Expected Result:** You should be able to identify, prepare, format, mount, and configure a new storage device.

### Exercise 13 — Understanding and Managing Swap Space

**Objective:** Learn how to inspect, create, activate, and configure swap space.

1. Display current memory usage using `free -h`.
2. Display active swap areas using `swapon --show`.
3. Inspect swap information in `/proc/meminfo`.
4. Display the current swappiness value.
5. Create a 1 GB swap file using `fallocate` or `dd`.
6. Set the correct permissions using `chmod 600`.
7. Initialize the file using `mkswap`.
8. Activate the swap file using `swapon`.
9. Verify the new swap area.
10. Temporarily deactivate it using `swapoff`.
11. Explore how to configure persistent swap through `/etc/fstab`.
12. Remove the test swap file after deactivating it.

Example:

```bash
sudo fallocate -l 1G /swapfile-test

sudo chmod 600 /swapfile-test

sudo mkswap /swapfile-test

sudo swapon /swapfile-test

swapon --show

free -h

sudo swapoff /swapfile-test

sudo rm /swapfile-test
```

**Expected Result:** You should understand swap files, swap partitions, activation, deactivation, and persistent swap configuration.

### Exercise 14 — Storage Monitoring and Troubleshooting

**Objective:** Develop practical skills in identifying common disk and filesystem problems.

1. Display all mounted filesystems using `findmnt`.
2. Identify filesystems with high disk usage using `df -h`.
3. Check inode usage using `df -i`.
4. Find large directories using `du -sh`.
5. Identify large files inside a test directory.
6. Inspect block device information using `lsblk -f`.
7. Inspect kernel messages for storage-related errors.
8. Check whether any filesystems are mounted read-only.
9. Inspect LVM storage usage using `pvs`, `vgs`, and `lvs`.
10. Write a short report describing the current storage configuration and any issues you identified.

Useful commands:

```bash
df -hT

df -i

du -sh /var/* 2>/dev/null

lsblk -f

findmnt

sudo dmesg | grep -iE 'error|fail|disk|I/O'

sudo pvs

sudo vgs

sudo lvs
```

**Expected Result:** You should be able to inspect storage usage, identify potential problems, and gather information for troubleshooting.

### Exercise 15 — Final Challenge: Linux Storage Administration

**Objective:** Combine disk inspection, partitioning, filesystem management, LVM, mounting, and swap configuration in a practical storage administration task.

Create a complete storage environment using additional virtual disks.

**Requirements:**

1. Attach two additional virtual disks to your Linux virtual machine.
2. Identify both disks and inspect their properties.
3. Create GPT partition tables on the test disks.
4. Create suitable partitions for LVM.
5. Initialize the partitions as Physical Volumes.
6. Create a Volume Group named `rootbound_vg`.
7. Create two Logical Volumes:
   - `rootbound_data`
   - `rootbound_backup`
8. Format both Logical Volumes with ext4.
9. Create the following mount points:
   - `/mnt/rootbound-data`
   - `/mnt/rootbound-backup`
10. Mount both filesystems.
11. Create sample directories and files inside both mount points.
12. Configure persistent mounting using UUIDs in `/etc/fstab`.
13. Verify the mount configuration.
14. Extend `rootbound_data` if sufficient free space is available.
15. Create a 1 GB swap file and activate it.
16. Verify the configured filesystems and swap areas.
17. Generate a storage administration report.

**Required Deliverables:**

Create a directory named `storage-lab` containing:

```text
storage-lab/
├── README.md
├── storage-report.txt
└── screenshots/
    ├── disk-layout.png
    ├── partition-table.png
    ├── filesystem-info.png
    ├── lvm-configuration.png
    ├── mount-configuration.png
    └── swap-configuration.png
```

Your `storage-report.txt` should include:

- Disk device names and capacities.
- Partition table types.
- Partition sizes and types.
- Filesystem types and UUIDs.
- Physical Volume information.
- Volume Group configuration.
- Logical Volume sizes.
- Mount points and mount options.
- Available disk space.
- Inode usage.
- Swap configuration.
- Any storage problems discovered during the exercise.

**Additional Challenges:**

- Create an additional Logical Volume.
- Configure a read-only mount.
- Create an LVM snapshot and inspect it.
- Configure a separate filesystem using XFS.
- Investigate how to expand a filesystem after increasing a virtual disk's size.
- Write a shell script that collects disk and filesystem information automatically.

**Important:** Perform all destructive operations only on disposable virtual disks. Do not modify your operating system's root disk, boot partition, or existing production storage.

### Exercise 16 — Knowledge Check

Answer the following questions to evaluate your understanding of Linux disk and filesystem management.

1. What is the difference between a physical disk and a block device?
2. What is the purpose of the `/dev` directory?
3. What information does the `lsblk` command display?
4. What is the difference between a disk and a partition?
5. What is a partition table?
6. What are the main differences between MBR and GPT?
7. What is the purpose of a filesystem?
8. What are the main differences between ext4, XFS, and Btrfs?
9. What does the `mkfs` command do?
10. Why should a filesystem generally be unmounted before running repair tools?
11. What is an inode, and what information does it store?
12. Can multiple filenames refer to the same inode?
13. What happens when a filesystem runs out of inodes?
14. What is a mount point?
15. What is the purpose of the `/etc/fstab` file?
16. What are the three main components of LVM?
17. What is the difference between a Physical Volume and a Logical Volume?
18. What is the difference between extending and shrinking a Logical Volume?
19. What is the difference between a swap partition and a swap file?
20. What is the purpose of the `vm.swappiness` parameter?

---

**Goal:** Develop practical skills in identifying and managing Linux storage devices, partitioning disks, creating filesystems, managing inodes and mount points, configuring LVM, expanding storage, and administering swap space.

<p align="right">
  <a href="../Day-10/README.md">← Day 10</a>
  &nbsp; | &nbsp;
  <a href="../Day-12/README.md">Day 12 →</a>
  &nbsp; | &nbsp;
  <a href="#day-11--disks-and-filesystems">Back to top ↑</a>
</p>
