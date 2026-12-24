# Project 3: Disk and Filesystem Management

## Scenario
ABC Technologies needs additional storage on its CentOS Linux server to store company data. As a Linux System Administrator, I was assigned to create a new 5 GB disk partition and mount it permanently.

## Objectives
- Identify available disk storage.
- Create a 5 GB partition.
- Format the partition using XFS.
- Create a mount directory.
- Mount the partition permanently.
- Verify the filesystem and mount configuration.

## Tasks Performed

### 1. Identify Available Disks
```bash
lsblk
df -h
fdisk -l
```

### 2. Create a 5 GB Partition
Used `fdisk` to create a new 5 GB partition on the additional disk.

### 3. Format the Partition
```bash
mkfs.xfs /dev/sdb1
```

### 4. Create Mount Directory
```bash
mkdir -p /companydata
```

### 5. Identify Partition UUID
```bash
blkid /dev/nvme0n2p1
```

### 6. Configure Permanent Mounting
Edited `/etc/fstab` and added:

```bash
UUID=<partition-UUID> /companydata xfs defaults 0 0
```

### 7. Mount and Verify
```bash
mount -a
df -hT
findmnt /companydata
```

## Result
Successfully created a 5 GB partition, formatted it with the XFS filesystem, and mounted it at `/companydata`.

Configured `/etc/fstab` to ensure the partition mounts automatically after system reboot.

## Technologies Used
- CentOS Linux
- fdisk
- XFS Filesystem
- mount
- /etc/fstab
- Linux Disk Management
