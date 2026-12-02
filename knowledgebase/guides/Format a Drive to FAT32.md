---
title: "Format a Drive to FAT32"
tags:
  - guides
  - fat32
  - formatting
  - usb
  - macos
  - windows
  - linux
  - snapmaker-u1
  - 3d-printing
---

FAT32 is the safe choice for USB drives used by 3D printers, including the Snapmaker U1. It is read by essentially every printer, camera, and car stereo, while exFAT and NTFS support varies by firmware. The trade-offs are fixed: a FAT32 volume can hold at most **2 TB** and a single file can be at most **4 GB minus 1 byte**.

> [!warning] This erases the drive
> Every command below destroys all data on the selected disk. Check the disk name, size, and model twice before pressing Enter, and unplug any drive you do not intend to format.

## macOS (diskutil)

macOS creates FAT32 through the `MS-DOS` file-system type. The GUI name is **MS-DOS (FAT)**; both produce FAT32 on normal USB drives.

1. Plug in the drive and list the disks:

   ```bash
   diskutil list
   ```

2. Find the whole disk, for example `/dev/disk4`, and confirm its size and name. Use the whole disk (`diskN`), not a partition (`diskNs1`).

3. Unmount it and erase it as one FAT32 partition with an MBR partition table:

   ```bash
   sudo diskutil unmountDisk /dev/diskN
   sudo diskutil eraseDisk MS-DOS "U1USB" MBR /dev/diskN
   ```

   Replace `diskN` with your disk number and `U1USB` with a label of **11 characters or fewer** (the FAT label limit). For drives larger than 2 TB, FAT32 cannot address the full capacity.

4. Verify the result:

   ```bash
   diskutil list /dev/diskN
   ```

   The partition should show type `DOS_FAT_32` and mount under `/Volumes/U1USB`.

> [!note] Disk Utility alternative
> Disk Utility can do the same thing: select the drive, choose **Erase**, set the format to **MS-DOS (FAT)** and the scheme to **Master Boot Record**. The `diskutil` route is faster and gives a clear error if the drive is too large or still mounted.

## Windows (easiest: File Explorer)

1. Open **File Explorer → This PC**.
2. Right-click the drive and choose **Format…**.
3. Set **File system** to **FAT32**, keep **Allocation unit size** on **Default**, enter a short **Volume label**, and tick **Quick Format**.
4. Click **Start**, confirm the warning, and wait for the drive to reappear.

Command Prompt can do the same:

```bat
format /FS:FAT32 /Q /V:U1USB E:
```

Replace `E:` with the drive letter. Both methods share the same built-in Windows limit: **the GUI and `format` refuse to create FAT32 volumes larger than 32 GB**. The file system itself supports more; Windows just does not offer it.

> [!tip] Drives larger than 32 GB
> Use [Rufus](https://rufus.ie/) (free, portable). Select the device, choose **Boot selection → Non-bootable**, set **File system → FAT32**, and click **Start**. Rufus can create large FAT32 volumes that Windows itself refuses to format. `guiformat` (FAT32 Format) is a smaller alternative with the same purpose.

## Linux (terminal, mkfs.fat)

`mkfs.fat` is part of `dosfstools`; `mkfs.vfat` is the same tool under an alias. Install it first if needed:

```bash
# Debian / Ubuntu
sudo apt install dosfstools
# Fedora
sudo dnf install dosfstools
# Arch
sudo pacman -S dosfstools
```

**Reuse an existing FAT32 partition.** Identify the drive and unmount it, then format the partition:

```bash
lsblk -o NAME,SIZE,MODEL,TRAN,FSTYPE
sudo umount /dev/sdX1
sudo mkfs.fat -F 32 -n U1USB /dev/sdX1
```

**Repartition the whole drive first** if it has no usable partition or you want a clean start:

```bash
lsblk -o NAME,SIZE,MODEL,TRAN
sudo umount /dev/sdX* 2>/dev/null
sudo wipefs -a /dev/sdX
sudo parted /dev/sdX --script mklabel msdos
sudo parted /dev/sdX --script mkpart primary fat32 1MiB 100%
sudo mkfs.fat -F 32 -n U1USB /dev/sdX1
sync
```

Replace `/dev/sdX` with the whole disk and `/dev/sdX1` with its first partition. NVMe and some USB enclosures use different names, such as `/dev/nvme0n1` and `/dev/nvme0n1p1`; `lsblk` shows the right ones. The `1MiB` start offset keeps the partition aligned for flash drives.

Verify with:

```bash
lsblk -f /dev/sdX
```

The `FSTYPE` column should read `vfat`, and the label should match.

> [!danger] Do not guess the device
> `/dev/sda` is often the system disk. Cross-check the size and model from `lsblk` before running `wipefs`, `parted`, or `mkfs.fat`. If the drive is mounted anywhere, unmount all of its partitions first — `mkfs.fat` will refuse to write to a mounted device, but earlier steps will not.

## After formatting

- Eject the drive cleanly before unplugging it.
- Copy a small test file and confirm the printer or device can read it.
- Keep individual files under 4 GB; split larger files or use exFAT only if the target device explicitly supports it.
- For the Snapmaker U1, FAT32 with an MBR partition table is the most compatible layout for firmware updates and print files.
