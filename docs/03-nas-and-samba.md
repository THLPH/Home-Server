# 03 — 8 TB USB NAS, Idle Spindown & Samba

## Storage Setup
- **Drive:** Seagate BarraCuda 8 TB (`ST8000DM004`) in JMicron `JMS551` USB enclosure (`uas` driver).
- **Filesystem:** Existing `ntfs` partition (`Archive`) preserved untouched using the Linux 6.12 kernel `ntfs3` driver.
- **Mount Point:** `/mnt/nas`

### `/etc/fstab` Entry
```text
UUID=<VOLUME_UUID> /mnt/nas ntfs3 defaults,nofail,noatime,uid=1000,gid=1000,dmask=022,fmask=133,x-systemd.device-timeout=15s 0 0
```
- `nofail` + `x-systemd.device-timeout=15s`: `chromebox1` still boots cleanly if the USB enclosure is disconnected or powered off.
- `noatime`: Prevents read operations from writing access timestamps and waking the drive.

## Idle Spindown (`hd-idle`)
Installed `hd-idle` and configured `/etc/default/hd-idle` (see `configs/systemd/hd-idle`) to spin down **only** the 8 TB USB HDD after **20 minutes (`1200s`)** of inactivity via SCSI standby, leaving the internal 2 TB M.2 SSD untouched (`-i 0` default).

## Samba Share & Firewall
- Config: `configs/samba/smb.conf` (`SMB2+`, no guest access, shares `/mnt/nas` as `Archive`).
- Firewall:
  ```bash
  sudo ufw allow from 192.168.1.0/24 to any port 445 proto tcp comment 'Samba LAN'
  ```
- Set Samba user password on `chromebox1`:
  ```bash
  sudo smbpasswd -a <user>
  ```
- Windows access: `\\192.168.1.10\Archive` (or map as a network drive, e.g., `Z:\`).
