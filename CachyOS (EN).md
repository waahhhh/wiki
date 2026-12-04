[🇩🇪 DE](CachyOS%20(DE).md)

# Background

Setting up a Linux system with full disk encryption. Windows BitLocker is not an option because Microsoft stores BitLocker keys in the cloud and has previously handed them over to third parties. Windows with VeraCrypt only offers limited protection and is more complex to manage, since the entire disk must be decrypted before a major update. There will be one primary M.2 SSD for the system, at least one additional SATA SSD for non-critical data such as games, and finally an offline backup HDD.

# Pros and Cons

## Pros

- Every package is compiled with modern CPU optimizations (x86-64-v3/v4, LTO, PGO) — measurable performance gains without any manual effort.
- Graphical Calamares installer, significantly easier than plain Arch.
- Rolling Release — always the latest software, no major version upgrades every two years.
- Highly optimized for gaming; Steam/Proton work excellently.
- LUKS encryption is supported in the installer.

## Cons

- Not suitable for absolute beginners — basic Arch knowledge is expected.
- Rolling Release means updates can occasionally break things, especially with Nvidia GPUs — easy to fix in combination with BTRFS.
- Smaller community than Ubuntu/Mint — less English-language help available.
- Lots of pre-configuration that may need to be undone.

# Encryption Recommendation

To encrypt the entire system and optionally additional drives, **LUKS + PIN (manual password entry)** is recommended. There is also the option to delegate encryption to the TPM chip using "TPM-backed Full-Disk-Encryption" — a LUKS+TPM solution — however, this trades security for convenience.

## Comparison: Classic LUKS vs. TPM-backed

|                                        | Classic LUKS          | TPM-backed        |
| -------------------------------------- | --------------------- | ----------------- |
| Password required at boot              | ✅ Always             | ❌ Not required  |
| Protection against theft               | ✅                    | ❌               |
| Protection when drive is removed       | ✅                    | ✅               |
| Protection against tampered bootloader | ❌ (you won't notice) | ✅ (TPM refuses) |
| Convenience                            | Less                  | More              |

# Installation

## Hardware

- **CPU:** AMD / Intel
- **GPU:** AMD / Nvidia
- **System Drive:** M.2 NVMe SSD
- **Secondary Drive:** SATA SSD
- **Backup:** HDD

## Disk Layout

```
M.2 SSD (System):
  ├── /boot/efi        → FAT32 (EFI, 1-2 GB)
  └── /                → BTRFS + LUKS (password) → OS + Programs
        ├── @          → /
        ├── @home      → /home → User directory
        └── @snapshots → /.snapshots

SATA SSD:
  └── /mnt/storage1    → EXT4 (no LUKS) → Games, media, general data
        ├── steam/
        ├── media/
        └── ...
  └── /mnt/storage2    → future additional SSD/HDD
  └── /mnt/storage3    → ...

HDD (Offline Backup):
  └── /mnt/backup      → EXT4 + LUKS (password)
```

## Phase 1: Preparation

- Download CachyOS ISO from [cachyos.org](https://cachyos.org/)
- Write ISO to USB stick — recommended tools: **Ventoy** or **YUMI**
- In BIOS: **disable Secure Boot**

---

## Phase 2: Installation — Calamares Installer

### Bootloader

Select **GRUB** — required for automatic snapshot integration in the boot menu. GRUB sets up bootable snapshots automatically when the root filesystem is BTRFS.

### Partitioning (M.2 SSD)

Select **"Manual Partitioning"**:

| Partition | Size  | Filesystem | Mount Point  | Options                                 |
| --------- | ------ | --------- | ----------- | ---------------------------------------- |
| EFI       | 1–2 GB | FAT32     | `/boot/efi` | —                                        |
| Root      | Rest   | BTRFS     | `/`         | ✅ Enable encryption with password entry |

> ⚠️ Do **not** touch the SATA SSD or HDD during the installer — these will be set up manually after installation.

### Filesystem

Select **BTRFS** — CachyOS provides a ready-made subvolume layout with ZSTD compression (level 3).

### Desktop Environment

**KDE Plasma** — well integrated; **Btrfs Assistant** (graphical snapshot tool) works best with it.

> ⚠️ Let the installation complete and **do not restart yet!**

---

## Phase 3: Set Up Snapper

In the **CachyOS Hello** window after installation:

→ **Tweaks** → enable **Install Snapper**

CachyOS includes `snap-pac` by default — Snapper automatically creates snapshots before and after every package installation, upgrade, or removal.

---

## Phase 4: Set Up SATA SSD (Secondary Drive)

After the first boot:

```bash
# Identify drives
lsblk

# Create partition (e.g. /dev/sda)
sudo fdisk /dev/sda
# → n (new partition) → p → Enter → Enter → w (write)

# Format with EXT4 (not necessary if EXT4 is already present)
sudo mkfs.ext4 /dev/sda1

# Read UUID
sudo blkid /dev/sda1

# Create mount point
sudo mkdir /mnt/storage1

# Add to /etc/fstab for automatic mounting at boot
sudo nano /etc/fstab
```

Add the following line at the end of `/etc/fstab`:

```
UUID=<uuid>  /mnt/storage1  ext4  defaults  0  2
```

```bash
# Mount immediately without reboot
sudo mount -a

# Verify
df -h | grep storage1
```

Repeat this step for additional secondary drives, changing the label to `storage2`, `storage3`, etc.

---

## Phase 5: Configure Snapper

Edit the configuration:

```bash
sudo nano /etc/snapper/configs/root
```

Set the following values:

```
NUMBER_LIMIT="10"
NUMBER_LIMIT_IMPORTANT="5"
TIMELINE_CREATE="no"
```

Enable the cleanup timer:

```bash
# Enable cleanup timer
sudo systemctl enable --now snapper-cleanup.timer
```

---

## Phase 6: Create First Manual Snapshot

```bash
# Snapshot of the fresh system
sudo snapper -c root create --description "Fresh system after installation"

# List snapshots
sudo snapper -c root list
```

---

## Phase 7: Set Up HDD Backup (Optional)

The HDD is **mounted manually** when needed — no `/etc/fstab` entry (offline concept).

In the terminal:

```bash
# Create LUKS container
sudo cryptsetup luksFormat /dev/sdb

# Open LUKS
sudo cryptsetup open /dev/sdb backup

# Format with EXT4
sudo mkfs.ext4 /dev/mapper/backup

# Create mount point
sudo mkdir /mnt/backup

# Mount manually when needed
sudo mount /dev/mapper/backup /mnt/backup

# Cleanly unmount after use
sudo umount /mnt/backup
sudo cryptsetup close backup
```
