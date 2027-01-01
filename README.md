# Alien Linux 1.0 (Frosty Tux) — `[universe]`

Official package repository for **Alien Linux 1.0 (`x86_64`)**.

## About
**Alien Linux** is a minimalist, standalone Linux distribution for 64-bit systems that runs entirely in RAM (100% RAM Live). It is built on a monolithic Linux kernel, BusyBox utilities, the runit init system, and the `apkg` package manager.

## Installation

### 1. Live USB Boot
Write the ISO image to a USB flash drive (`dd` on Linux or Rufus in DD mode on Windows) and boot in Legacy BIOS mode:
```bash
sudo dd if=alien-linux-1.0-frosty-tux-x86_64.iso of=/dev/sdX bs=4M status=progress oflag=sync
```
Log in as `root` (no password required). Once the login prompt appears, the USB drive can be safely removed.

### 2. Manual Hard Drive Installation (`/dev/sda`)
Boot into the Live environment and run:
```bash
# Partition and format the target drive
printf "n\np\n1\n\n\na\n1\nw\n" | fdisk /dev/sda
[ -b /dev/sda1 ] || mknod /dev/sda1 b 8 1
mkfs.ext4 -F -L "ALIEN_ROOT" /dev/sda1

# Mount drive and Live media
mkdir -p /mnt/hdd /mnt/cd
mount -t ext4 /dev/sda1 /mnt/hdd
modprobe isofs && mount -t iso9660 -o ro /dev/sr0 /mnt/cd

# Copy kernel and initramfs
cp /mnt/cd/vmlinuz /mnt/cd/initramfs.img /mnt/hdd/

# Install extlinux bootloader
extlinux --install /mnt/hdd
dd bs=440 count=1 conv=notrunc if=/usr/lib/syslinux/bios/mbr.bin of=/dev/sda

cat << 'CFG' > /mnt/hdd/syslinux.cfg
DEFAULT alien
LABEL alien
    LINUX /vmlinuz
    INITRD /initramfs.img
    APPEND quiet console=tty0
CFG

sync && umount /mnt/hdd /mnt/cd && reboot -f
```

## Quick Guide
```bash
wifi                         # Scan for available Wi-Fi networks
wifi "SSID" "PASSWORD"       # Connect to a Wi-Fi network
apkg update                  # Sync package index from [universe]
apkg search                  # List all available packages
apkg install fastfetch btop  # Install packages with dependencies
apkg install alien-desktop   # Install optional Xorg + IceWM desktop
poweroff                     # Shut down the system
```

## Repository Contents
* **Original Alien Linux Packages:** `alien-desktop` (graphical environment configuration meta-package based on X.Org and IceWM), `hello-alien`, and system management scripts (`apkg`, `wifi`). Licensed under **GNU GPL-2.0**.
* **Third-Party Packages:** Open-source utilities and libraries repackaged without source code modifications from Arch Linux repositories under their original free software licenses (GNU GPL, LGPL, MIT, BSD, Apache-2.0).

## Licenses & Source Compliance
All original Alien Linux code and scripts are open-source and distributed under the **GNU GPL-2.0** license (see `LICENSE`). A full list of repository packages, versions, and respective licenses is documented in `SOURCES_AND_LICENSES.md`.
