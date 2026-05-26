[🇺🇸 EN](CachyOS%20(EN).md)

# Hintergrund

Einrichten eines Linux-System mit vollständiger Festplattenverschlüsselung. Windows BitLocker ist keine Option, weil Microsoft die BitLocker Schlüssel in der Cloud speichert und in der Vergangenheit an Dritte übergeben hat. Windows mit VeraCrypt bietet nur bedingt Schutz und ist komplexer zu verwalten, weil die komplette Festplatte für ein größeres Update entschlüsselt werden muss. Es soll eine Hauptfestplatte M.2 SSD für das System geben. Dazu mind. eine weitere Festplatte SATA SSD für nicht wichtige Daten wie Spiele. Zuletzt gibt es noch ein Offline-Backup mit einer HDD Festplatte.

# Vor- und Nachteile

## Vorteile

- Jedes Paket wird mit modernen CPU-Optimierungen kompiliert (x86-64-v3/v4, LTO, PGO) — messbare Performance-Gewinne ohne manuellen Aufwand.
- Grafischer Calamares-Installer, deutlich einfacher als plain Arch.
- Rolling Release — immer aktuellste Software, kein Versions-Upgrade alle 2 Jahre.
- Sehr gut für Gaming optimiert, Steam/Proton funktionieren hervorragend.
- LUKS-Verschlüsselung wird im Installer unterstützt.

## Nachteile

- Nicht für absolute Anfänger geeignet — Arch-Grundkenntnisse werden erwartet.
- Rolling Release bedeutet: Updates können gelegentlich etwas brechen, besonders bei Nvidia-GPUs — in Kombination mit BTRFS leicht zu beheben.
- Kleinere Community als Ubuntu/Mint — weniger deutschsprachige Hilfe.
- Viel Vorkonfiguration die man eventuell erst wieder rückgängig machen muss.

# Verschlüsselung-Empfehlung

Um das gesamte System und dynamisch weitere Festplatten zu verschlüsseln wird **LUKS + PIN (manuelle Passworteingabe)** empfohlen. Es besteht die Möglichkeit die Verschlüsselung dem TPM Chip mit "TPM-backed Full-Disk-Encryption" zu überlassen — LUKS+TPM-Lösung, jedoch bietet diese Lösung Komfort zum Nachteil der Sicherheit.

## Vorteile gegenüber klassischem LUKS

|                                     | Klassisches LUKS       | TPM-backed           |
| ----------------------------------- | ---------------------- | -------------------- |
| Passwort beim Booten                | ✅ Immer                | ❌ Nicht nötig      |
| Schutz bei Diebstahl                | ✅                      | ❌                  |
| Schutz bei ausgebautem Laufwerk     | ✅                      | ✅                  |
| Schutz bei manipuliertem Bootloader | ❌ (du merkst es nicht) | ✅ (TPM verweigert) |
| Bequemlichkeit                      | Weniger                 | Mehr                |

# Installation

## Hardware

- **CPU:** AMD / Intel
- **GPU:** AMD / Nvidia
- **System:** M.2 NVMe SSD
- **Nebenfestplatte:** SATA SSD
- **Backup:** HDD

## Disk Layout

```
M.2 SSD (System):
  ├── /boot/efi        → FAT32 (EFI, 1-2 GB)
  └── /                → BTRFS + LUKS (Passwort) → Betriebssystem + Programme
        ├── @          → /
        ├── @home      → /home → Benutzerverzeichnis
        └── @snapshots → /.snapshots

SATA SSD:
  └── /mnt/storage1    → EXT4 (kein LUKS) → Spiele, Medien, allgemeine Daten
        ├── steam/
        ├── media/
        └── ...
  └── /mnt/storage2    → zukünftige weitere SSD/HDD
  └── /mnt/storage3    → ...

HDD (Offline-Backup):
  └── /mnt/backup      → EXT4 + LUKS (Passwort)
```

## Phase 1: Vorbereitung

- CachyOS ISO von [cachyos.org](https://cachyos.org) herunterladen
- ISO auf USB-Stick schreiben — Empfehlung mit Ventoy oder Yumi
- Im BIOS: **Secure Boot deaktivieren**

---

## Phase 2: Installation — Calamares Installer

### Bootloader

**GRUB** auswählen — wichtig für die automatische Snapshot-Integration im Boot-Menü. GRUB richtet bootbare Snapshots automatisch ein wenn das Root-Dateisystem BTRFS verwendet.
### Partitionierung (M.2 SSD)

**"Manual Partitioning"** wählen:

| Partition | Größe  | Dateisystem | Mountpoint  | Optionen                                          |
| --------- | ------ | ----------- | ----------- | ------------------------------------------------- |
| EFI       | 1–2 GB | FAT32       | `/boot/efi` | —                                                 |
| Root      | Rest   | BTRFS       | `/`         | ✅ Verschlüsselung mit Passworteingabe aktivieren |

> ⚠️ SATA SSD und HDD beim Installer **nicht anfassen** — werden nach der Installation manuell eingerichtet.

### Dateisystem

**BTRFS** auswählen — CachyOS liefert fertiges Subvolume-Layout mit ZSTD-Kompression (Level 3) mit.

### Desktop Environment

**KDE Plasma** — gut integriert, **Btrfs Assistant** (grafisches Snapshot-Tool) läuft damit am besten.

> ⚠️ Installation durchlaufen lassen und **noch nicht neustarten!**

---

## Phase 3: Snapper einrichten

Im **CachyOS Hello** nach der Installation:

→ **Tweaks** → **Install Snapper** aktivieren

CachyOS enthält `snap-pac` standardmäßig — Snapper erstellt automatisch vor und nach jeder Paketinstallation, jedem Upgrade und jeder Entfernung einen Snapshot.

---

## Phase 4: SATA SSD (Nebenfestplatte) einrichten

Nach dem ersten Boot:

```bash
# Laufwerk identifizieren
lsblk

# Partition erstellen (z.B. /dev/sda)
sudo fdisk /dev/sda
# → n (neue Partition) → p → Enter → Enter → w (schreiben)

# Mit EXT4 formatieren (nicht notwendig falls EXT4 vorliegt)
sudo mkfs.ext4 /dev/sda1

# UUID auslesen
sudo blkid /dev/sda1

# Mountpoint anlegen
sudo mkdir /mnt/storage1

# In /etc/fstab eintragen für automatisches Mounten beim Boot
sudo nano /etc/fstab
```

Folgende Zeile am Ende von `/etc/fstab` hinzufügen:

```
UUID=<uuid>  /mnt/storage1  ext4  defaults  0  2
```

```bash
# Sofort mounten ohne Neustart
sudo mount -a

# Prüfen
df -h | grep storage1
```

Diesen Schritt für weitere Nebenfestplatten wiederholen und die Bezeichnung zu `storage2`, `storage3`, `...` ändern.

---

## Phase 5: Snapper konfigurieren

Konfiguration editieren:

```bash
sudo nano /etc/snapper/configs/root
```

Werte setzen:

```
NUMBER_LIMIT="10"
NUMBER_LIMIT_IMPORTANT="5"
TIMELINE_CREATE="no"
```

Cleanup-Timer aktivieren:

```bash
# Cleanup-Timer aktivieren
sudo systemctl enable --now snapper-cleanup.timer
```

---

## Phase 6: Ersten manuellen Snapshot erstellen

```bash
# Snapshot des frischen Systems
sudo snapper -c root create --description "Frisches System nach Installation"

# Snapshots anzeigen
sudo snapper -c root list
```

---

## Phase 7: HDD Backup einrichten (Optional)

Die HDD wird **manuell eingebunden** wenn benötigt — kein `/etc/fstab` Eintrag (Offline-Konzept).

Im Terminal:

```bash
# LUKS Container erstellen
sudo cryptsetup luksFormat /dev/sdb

# LUKS öffnen
sudo cryptsetup open /dev/sdb backup

# EXT4 formatieren
sudo mkfs.ext4 /dev/mapper/backup

# Mountpoint anlegen
sudo mkdir /mnt/backup

# Manuell einbinden wenn benötigt
sudo mount /dev/mapper/backup /mnt/backup

# Nach Benutzung sauber aushängen
sudo umount /mnt/backup
sudo cryptsetup close backup
```
