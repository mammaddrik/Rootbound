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
    - [Understanding Boot Loaders](#understanding-boot-loaders)
    - [Working with GRUB](#working-with-grub)
    - [Understanding Kernel Boot Parameters](#understanding-kernel-boot-parameters)
    - [Managing Boot Targets and Runlevels](#managing-boot-targets-and-runlevels)
    - [Troubleshooting Boot Problems](#troubleshooting-boot-problems)
  - [System Logs](#system-logs)
    - [Understanding Linux System Logs](#understanding-linux-system-logs)
    - [Working with systemd Journal](#working-with-systemd-journal)
    - [Viewing and Filtering System Logs](#viewing-and-filtering-system-logs)
    - [Monitoring Logs in Real Time](#monitoring-logs-in-real-time)
    - [Understanding Log Rotation](#understanding-log-rotation)
    - [Analyzing Logs for Troubleshooting](#analyzing-logs-for-troubleshooting)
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

### Understanding the Linux Boot Process

### Understanding Boot Loaders

### Working with GRUB

### Understanding Kernel Boot Parameters

### Managing Boot Targets and Runlevels

### Troubleshooting Boot Problems

## System Logs

### Understanding Linux System Logs

### Working with systemd Journal

### Viewing and Filtering System Logs

### Monitoring Logs in Real Time

### Understanding Log Rotation

### Analyzing Logs for Troubleshooting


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
