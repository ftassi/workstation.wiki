# Multi-Boot Setup with LUKS2 Encrypted Partitions and Chained Unlocking

## Table of Contents
- [Introduction](#introduction)
- [System Overview](#system-overview)
- [Prerequisites](#prerequisites)
- [Step 1: Partitioning and Installation](#step-1-partitioning-and-installation)
- [Step 2: Encrypting Partitions](#step-2-encrypting-partitions)
  - [Encrypting Ubuntu Root Partition](#encrypting-ubuntu-root-partition)
  - [Encrypting Manjaro Root Partition](#encrypting-manjaro-root-partition)
  - [Encrypting Shared Data Partition](#encrypting-shared-data-partition)
- [Step 3: Setting Up Chained Unlocking](#step-3-setting-up-chained-unlocking)
  - [Configuring Ubuntu](#configuring-ubuntu)
  - [Configuring Manjaro](#configuring-manjaro)
- [Step 4: Configuring Independent UEFI Bootloaders](#step-4-configuring-independent-uefi-bootloaders)
  - [Ubuntu Bootloader Configuration](#ubuntu-bootloader-configuration)
  - [Manjaro Bootloader Configuration](#manjaro-bootloader-configuration)
  - [Selecting Boot Options](#selecting-boot-options)
- [Step 5: Setting Up the Shared Data Partition](#step-5-setting-up-the-shared-data-partition)
  - [Configuring Access Permissions](#configuring-access-permissions)
  - [Creating Bind Mounts](#creating-bind-mounts)
- [Conclusion](#conclusion)

## Introduction

This guide demonstrates how to set up a multi-boot system with Windows 11, Ubuntu 24.04, and Manjaro, where the Linux partitions are encrypted with LUKS2 and a shared data partition is automatically unlocked with a single password entry. We'll use independent UEFI bootloaders for each operating system to avoid conflicts in bootloader configurations.

## System Overview

The final configuration will have:

- Windows 11 (already installed, unencrypted)
- Ubuntu 24.04 with encrypted root partition and unencrypted boot partition
- Manjaro with encrypted root partition and unencrypted boot partition
- A shared encrypted data partition that unlocks automatically when either Linux system is unlocked
- Independent UEFI bootloaders for OS selection

## Prerequisites

- A computer with UEFI firmware
- Windows 11 already installed (occupying approximately 1TB)
- Sufficient unpartitioned disk space for Ubuntu, Manjaro, and the shared data partition
- Secure Boot disabled
- Ubuntu 24.04 and Manjaro installation media
- Approximately 4TB of total disk space
- Basic knowledge of Linux command line

**Note:** This guide assumes Windows 11 is already installed as the first operating system. The Windows installation process is not covered in this article. You should install Windows first, leaving unpartitioned space for the Linux distributions.

## Step 1: Partitioning and Installation

First, install both Linux distributions with standard (unencrypted) partitioning, which we'll encrypt later.

1. Create the following partitions:
   - EFI partition (shared, already exists from Windows installation)
   - Ubuntu /boot: 1GB, ext4, unencrypted
   - Ubuntu /: 50GB, ext4 (will be encrypted later)
   - Manjaro /boot: 1GB, ext4, unencrypted
   - Manjaro /: 50GB, ext4 (will be encrypted later)
   - Shared /data: Remaining space, ext4 (will be encrypted later)

   Note: Throughout this guide, we'll refer to these partitions by their function rather than device names, since the exact device names (like /dev/nvme0n1pX) may differ on your system.

2. Install Ubuntu:
   - Choose "Something else" in the Ubuntu installer
   - Mount the EFI partition to /boot/efi
   - Mount the Ubuntu /boot partition to /boot
   - Mount the Ubuntu / partition to /
   - Install the bootloader to the EFI partition

3. Install Manjaro:
   - Use the manual partitioning option
   - Mount the EFI partition to /boot/efi
   - Mount the Manjaro /boot partition to /boot
   - Mount the Manjaro / partition to /
   - Install the bootloader to the EFI partition

## Step 2: Encrypting Partitions

After installing both distributions, boot from a Live USB to encrypt the partitions while preserving the data.

### Encrypting Ubuntu Root Partition

1. Boot from a Live USB and open a terminal.

2. Check the filesystem and resize it to make room for LUKS headers:
   ```bash
   # Replace /dev/nvme0n1p6 with your Ubuntu root (/) partition
   sudo e2fsck -f /dev/nvme0n1p6   # Ubuntu root partition
   # Calculate block count: current blocks - 8192 (for 32MB)
   # Example: If current is 13107200, use 13099008 (13107200 - 8192)
   sudo resize2fs /dev/nvme0n1p6 13099008   # Ubuntu root partition
   ```

3. Encrypt the partition while preserving data:
   ```bash
   # Replace /dev/nvme0n1p6 with your Ubuntu root (/) partition
   sudo cryptsetup reencrypt --encrypt --type luks2 --hash sha256 --pbkdf pbkdf2 --reduce-device-size 32M /dev/nvme0n1p6   # Ubuntu root partition
   # Enter and confirm a strong passphrase
   ```

4. Open the encrypted partition:
   ```bash
   # Replace /dev/nvme0n1p6 with your Ubuntu root (/) partition
   sudo cryptsetup open /dev/nvme0n1p6 ubuntu_root   # Ubuntu root partition
   ```

5. Resize the filesystem to use the full available space:
   ```bash
   # This is the mapped device for the Ubuntu root partition
   sudo resize2fs /dev/mapper/ubuntu_root
   ```

### Encrypting Manjaro Root Partition

1. Repeat the same process for the Manjaro root partition:
   ```bash
   # Replace /dev/nvme0n1p8 with your Manjaro root (/) partition
   sudo e2fsck -f /dev/nvme0n1p8   # Manjaro root partition
   # Calculate block count: current blocks - 8192 (for 32MB)
   sudo resize2fs /dev/nvme0n1p8 [calculated_blocks]   # Manjaro root partition
   sudo cryptsetup reencrypt --encrypt --type luks2 --hash sha256 --pbkdf pbkdf2 --reduce-device-size 32M /dev/nvme0n1p8   # Manjaro root partition
   sudo cryptsetup open /dev/nvme0n1p8 manjaro_root   # Manjaro root partition
   # This is the mapped device for the Manjaro root partition
   sudo resize2fs /dev/mapper/manjaro_root
   ```

### Encrypting Shared Data Partition

1. For the larger shared data partition, use 64MB for the LUKS header:
   ```bash
   # Replace /dev/nvme0n1p9 with your shared data partition
   sudo e2fsck -f /dev/nvme0n1p9   # Shared data partition
   # Calculate block count: current blocks - 16384 (for 64MB)
   # Example: If current is 681419264, use 681402880 (681419264 - 16384)
   sudo resize2fs /dev/nvme0n1p9 [calculated_blocks]   # Shared data partition
   sudo cryptsetup reencrypt --encrypt --type luks2 --hash sha256 --pbkdf pbkdf2 --reduce-device-size 64M /dev/nvme0n1p9   # Shared data partition
   sudo cryptsetup open /dev/nvme0n1p9 shared_data   # Shared data partition
   # This is the mapped device for the shared data partition
   sudo resize2fs /dev/mapper/shared_data
   ```

## Step 3: Setting Up Chained Unlocking

Now we'll configure both systems to unlock the shared data partition automatically when the root partition is unlocked.

### Configuring Ubuntu

1. Mount the Ubuntu partitions:
   ```bash
   # Mount the mapped Ubuntu root device (decrypted)
   sudo mount /dev/mapper/ubuntu_root /mnt
   # Mount the Ubuntu /boot partition (not encrypted)
   sudo mount /dev/nvme0n1p5 /mnt/boot   # Ubuntu /boot partition
   # Mount the EFI partition
   sudo mount /dev/nvme0n1p1 /mnt/boot/efi   # EFI partition
   sudo mount --rbind /proc /mnt/proc
   sudo mount --rbind /sys /mnt/sys
   sudo mount --rbind /dev /mnt/dev
   sudo chroot /mnt /bin/bash
   ```

2. Create a keyfile for the shared data partition:
   ```bash
   mkdir -p /etc/luks-keys
   dd if=/dev/urandom of=/etc/luks-keys/data-keyfile bs=4096 count=1
   chmod 600 /etc/luks-keys/data-keyfile
   ```

3. Add the keyfile as an additional key for the shared data partition:
   ```bash
   # Replace /dev/nvme0n1p9 with your shared data partition
   cryptsetup luksAddKey /dev/nvme0n1p9 /etc/luks-keys/data-keyfile   # Shared data partition
   # Enter the original passphrase when prompted
   ```

4. Configure automatic unlocking in crypttab:
   ```bash
   # Get the UUIDs of the physical encrypted partitions (not the mapped devices)
   blkid | grep 'nvme0n1p6\|nvme0n1p9'   # Ubuntu root and shared data partitions
   
   # Edit crypttab
   nano /etc/crypttab
   ```

5. Add these lines to crypttab (replace UUIDs with your actual values):
   ```
   # XXXX is the UUID of the physical encrypted Ubuntu root partition (/dev/nvme0n1p6)
   ubuntu_root UUID=XXXX none luks,discard
   # YYYY is the UUID of the physical encrypted shared data partition (/dev/nvme0n1p9)
   shared_data UUID=YYYY /etc/luks-keys/data-keyfile luks,discard
   ```

6. Configure mounting the shared data partition:
   ```bash
   mkdir -p /data
   
   # Get UUID of the mapped device (the decrypted device, not the physical partition)
   blkid /dev/mapper/shared_data
   
   # Edit fstab
   nano /etc/fstab
   ```

7. Add this line to fstab (replace UUID with actual value):
   ```
   # ZZZZ is the UUID of the mapped (decrypted) shared data device (/dev/mapper/shared_data)
   # This is different from the UUID of the physical encrypted partition
   UUID=ZZZZ /data ext4 defaults,acl 0 2
   ```

8. Update the initramfs:
   ```bash
   update-initramfs -u -k all
   ```

9. Exit the chroot and unmount:
   ```bash
   exit
   sudo umount -R /mnt
   ```

### Configuring Manjaro

1. Mount the Manjaro partitions:
   ```bash
   # Mount the mapped Manjaro root device (decrypted)
   sudo mount /dev/mapper/manjaro_root /mnt
   # Mount the Manjaro /boot partition (not encrypted)
   sudo mount /dev/nvme0n1p7 /mnt/boot   # Manjaro /boot partition
   # Mount the EFI partition
   sudo mount /dev/nvme0n1p1 /mnt/boot/efi   # EFI partition
   sudo mount --rbind /proc /mnt/proc
   sudo mount --rbind /sys /mnt/sys
   sudo mount --rbind /dev /mnt/dev
   sudo chroot /mnt /bin/bash
   ```

2. Create a keyfile directory and keyfile:
   ```bash
   mkdir -p /etc/luks-keys
   dd if=/dev/urandom of=/etc/luks-keys/data-keyfile bs=4096 count=1
   chmod 600 /etc/luks-keys/data-keyfile
   ```

3. Add the keyfile to the shared data partition:
   ```bash
   # Replace /dev/nvme0n1p9 with your shared data partition
   cryptsetup luksAddKey /dev/nvme0n1p9 /etc/luks-keys/data-keyfile   # Shared data partition
   ```

4. Configure crypttab:
   ```bash
   # Get the UUIDs of the physical encrypted partitions (not the mapped devices)
   blkid | grep 'nvme0n1p8\|nvme0n1p9'   # Manjaro root and shared data partitions
   nano /etc/crypttab
   ```

5. Add these lines (replace UUIDs with your actual values):
   ```
   # XXXX is the UUID of the physical encrypted Manjaro root partition (/dev/nvme0n1p8)
   manjaro_root UUID=XXXX none luks,discard
   # YYYY is the UUID of the physical encrypted shared data partition (/dev/nvme0n1p9)
   shared_data UUID=YYYY /etc/luks-keys/data-keyfile luks,discard
   ```

6. Configure mounting the shared data partition:
   ```bash
   mkdir -p /data
   # Get UUID of the mapped device (the decrypted device, not the physical partition)
   blkid /dev/mapper/shared_data
   nano /etc/fstab
   ```

7. Add this line to fstab (replace UUID with actual value):
   ```
   # ZZZZ is the UUID of the mapped (decrypted) shared data device (/dev/mapper/shared_data)
   # This is different from the UUID of the physical encrypted partition
   UUID=ZZZZ /data ext4 defaults,acl 0 2
   ```

8. Create symbolic links for kernel and initramfs files (to handle kernel updates):
   ```bash
   cd /boot
   ln -sf vmlinuz-$(ls vmlinuz-* | sort -V | tail -n 1) vmlinuz-linux
   ln -sf initramfs-$(ls initramfs-*.img | sort -V | tail -n 1) initramfs-linux.img
   ```

9. Create a hook to update the symlinks on kernel updates:
   ```bash
   mkdir -p /etc/pacman.d/hooks/
   nano /etc/pacman.d/hooks/95-kernel-symlinks.hook
   ```

10. Add this content to the hook file:
    ```
    [Trigger]
    Type = Package
    Operation = Install
    Operation = Upgrade
    Target = linux*
    Target = linux-lts*
    
    [Action]
    Description = Updating Linux kernel symlinks...
    When = PostTransaction
    Exec = /usr/sbin/ln -sf /boot/vmlinuz-$(ls /boot/vmlinuz-* | sort -V | tail -n 1 | sed 's|/boot/vmlinuz-||') /boot/vmlinuz-linux && /usr/sbin/ln -sf /boot/initramfs-$(ls /boot/initramfs-*.img | sort -V | tail -n 1 | sed 's|/boot/initramfs-||' | sed 's|.img||').img /boot/initramfs-linux.img
    ```

11. Update the initramfs (ensure correct hooks for Manjaro):
    ```bash
    # Configure mkinitcpio with systemd hooks
    nano /etc/mkinitcpio.conf
    ```

12. Set the proper hooks for Manjaro (which uses systemd-based encryption):
    ```
    # Use these hooks for Manjaro (systemd-based encryption)
    HOOKS=(base systemd autodetect modconf kms block keyboard sd-vconsole sd-encrypt filesystems fsck)
    ```

13. Set the correct GRUB parameters for systemd-based encryption:
    ```bash
    nano /etc/default/grub
    ```

14. Configure GRUB to use systemd-compatible parameters:
    ```
    # For systemd hooks (used by Manjaro) with sd-encrypt
    # XXXX is the UUID of the physical encrypted Manjaro root partition (/dev/nvme0n1p8)
    GRUB_CMDLINE_LINUX="rd.luks.name=XXXX=manjaro_root rd.luks.options=allow-discards root=/dev/mapper/manjaro_root"
    ```

    Note: This differs from Ubuntu's configuration because Manjaro uses systemd-based encryption hooks (`sd-encrypt`), while Ubuntu uses traditional cryptsetup hooks (`encrypt`). The parameter format must match the hook system used.

15. Update initramfs:
    ```bash
    mkinitcpio -P
    ```

16. Exit the chroot and unmount:
    ```bash
    exit
    sudo umount -R /mnt
    ```

## Step 4: Configuring Independent UEFI Bootloaders

To avoid bootloader conflicts between the distributions, we'll set up independent UEFI bootloaders.

### Ubuntu Bootloader Configuration

1. Boot into Ubuntu or use a Live USB with chroot:
   ```bash
   # If using Live USB:
   # Open the encrypted Ubuntu root partition
   sudo cryptsetup open /dev/nvme0n1p6 ubuntu_root   # Ubuntu root partition
   # Mount the mapped (decrypted) Ubuntu root device
   sudo mount /dev/mapper/ubuntu_root /mnt
   # Mount the Ubuntu /boot partition (not encrypted)
   sudo mount /dev/nvme0n1p5 /mnt/boot   # Ubuntu /boot partition
   # Mount the EFI partition
   sudo mount /dev/nvme0n1p1 /mnt/boot/efi   # EFI partition
   sudo mount --rbind /proc /mnt/proc
   sudo mount --rbind /sys /mnt/sys
   sudo mount --rbind /dev /mnt/dev
   sudo chroot /mnt /bin/bash
   ```

2. Reinstall GRUB with a specific bootloader ID:
   ```bash
   sudo apt install --reinstall grub-efi-amd64
   sudo grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ubuntu --recheck
   ```

3. Disable OS probing to avoid detecting other operating systems:
   ```bash
   sudo nano /etc/default/grub
   # Add or modify: GRUB_DISABLE_OS_PROBER=true
   ```

4. Update GRUB:
   ```bash
   sudo update-grub
   ```

### Manjaro Bootloader Configuration

1. Boot into Manjaro or use a Live USB with chroot:
   ```bash
   # If using Live USB:
   # Open the encrypted Manjaro root partition
   sudo cryptsetup open /dev/nvme0n1p8 manjaro_root   # Manjaro root partition
   # Mount the mapped (decrypted) Manjaro root device
   sudo mount /dev/mapper/manjaro_root /mnt
   # Mount the Manjaro /boot partition (not encrypted)
   sudo mount /dev/nvme0n1p7 /mnt/boot   # Manjaro /boot partition
   # Mount the EFI partition
   sudo mount /dev/nvme0n1p1 /mnt/boot/efi   # EFI partition
   sudo mount --rbind /proc /mnt/proc
   sudo mount --rbind /sys /mnt/sys
   sudo mount --rbind /dev /mnt/dev
   sudo chroot /mnt /bin/bash
   ```

2. Reinstall GRUB with a specific bootloader ID:
   ```bash
   sudo pacman -S grub efibootmgr
   sudo grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=manjaro --recheck
   ```

3. Disable OS probing:
   ```bash
   sudo nano /etc/default/grub
   # Add or modify: GRUB_DISABLE_OS_PROBER=true
   ```

4. Update GRUB:
   ```bash
   sudo update-grub
   ```

## Step 5: Setting Up the Shared Data Partition

### Configuring Access Permissions

There are two ways to configure access permissions for the shared data partition. Using ACLs is the most flexible approach, especially if you have different user IDs in your two distributions.

Using ACLs (recommended):
```bash
# Install ACL on both distributions
# On Ubuntu
sudo apt install acl

# On Manjaro
sudo pacman -S acl

# Set ACL for the user (do this on only one system)
sudo setfacl -m u:username:rwx /data
```

ACLs store permissions in the filesystem metadata, so you only need to set them once on either distribution. The permissions will be respected by both systems, even if the user has different UIDs.

Alternative approach (if you have the same UID on both systems):
```bash
# Check your user ID on both systems
id username

# If the UID is 1000 (the default for the first user) on both systems:
sudo chown username:username /data
sudo chmod 750 /data
```

### Creating Bind Mounts

To share workspace directories between both systems:

1. Create the necessary directories:
   ```bash
   # Create the source directory
   sudo mkdir -p /data/workspace
   sudo setfacl -m u:username:rwx /data/workspace
   mkdir -p ~/workspace
   ```

2. Add a bind mount entry in fstab on both systems:
   ```bash
   sudo nano /etc/fstab
   # Add:
   /data/workspace /home/username/workspace none bind 0 0
   ```

3. Test the mount:
   ```bash
   sudo mount -a
   df -h | grep workspace
   ```

## Troubleshooting

### Manjaro Not Booting with "device UUID=xxx not found"

If you encounter this error with Manjaro, it might be due to incompatible boot parameters:

1. Check the hook type used in mkinitcpio.conf:
   ```bash
   grep HOOKS /etc/mkinitcpio.conf
   ```

2. If using systemd hooks (contains `sd-encrypt`), the kernel parameters should use:
   ```
   rd.luks.name=UUID=manjaro_root
   ```
   rather than:
   ```
   cryptdevice=UUID:manjaro_root
   ```

3. Update GRUB configuration accordingly:
   ```bash
   sudo nano /etc/default/grub
   # For systemd hooks:
   # XXXX is the UUID of the physical encrypted Manjaro root partition (/dev/nvme0n1p8)
   GRUB_CMDLINE_LINUX="rd.luks.name=XXXX=manjaro_root rd.luks.options=allow-discards root=/dev/mapper/manjaro_root"
   ```

4. Regenerate initramfs and update GRUB:
   ```bash
   sudo mkinitcpio -P
   sudo update-grub
   ```

### Selecting Boot Options

With independent UEFI bootloaders, you select the operating system from your computer's boot menu:

1. Restart your computer
2. Press the appropriate key to access the boot menu (F12, Esc, F2, etc., depending on your system)
3. Select "ubuntu", "manjaro", or "Windows Boot Manager" from the list

When you boot either Linux distribution:
- You will be prompted to enter the password to decrypt the root partition (/ partition) of that distribution
- Once you enter this password, the system will automatically decrypt the shared data partition (/data) using the keyfile
- This means you only need to enter one password during boot, regardless of how many encrypted partitions you have

## Conclusion

You now have a multi-boot system with Windows 11, Ubuntu 24.04, and Manjaro, all with properly encrypted partitions and a shared data partition that unlocks automatically when you unlock either Linux system. The independent UEFI bootloaders ensure that each distribution's boot configuration remains independent, avoiding conflicts when updating GRUB.

This setup provides strong security with the convenience of only needing to enter a single password at boot, followed by automatic unlocking of the shared data. The use of ACLs ensures proper permissions across distributions, and bind mounts provide seamless access to your workspace.
