# Chromebox Homelab (`chromebox1`)

Documentation, configuration, and progress tracking for converting a repurposed Chromebox into a low-power Debian 13 homelab server.

## Hardware & System Overview

| Component | Details |
| :--- | :--- |
| **Board / Model** | Chromebox (`Wukong`) |
| **Firmware** | `coreboot` / MrChromebox UEFI Full ROM (`MrChromebox-2606.1`, 07/14/2026) |
| **CPU** | Intel Celeron 3865U @ 1.80 GHz (2 cores, Intel HD Graphics 610 / Quick Sync) |
| **Memory** | 8 GB RAM (`7.7 GiB` usable) + `7.9 GiB` swap |
| **OS Storage** | WD Blue SA510 M.2 2280 2 TB SSD (`ext4` on `/`, `vfat` on `/boot/efi`) |
| **NAS Storage** | Seagate BarraCuda 8 TB (`ST8000DM004`) in JMicron `JMS551` USB enclosure |
| **Operating System** | Debian GNU/Linux 13 (`trixie`) minimal (`6.12.122+deb13-amd64`) |
| **Hostname / LAN** | `chromebox1` (`chromebox1.local`) — static `192.168.1.10/24` on `eno0` (1 Gbps, gw `192.168.1.254`) |

## Planned Roles & Services

1. **Core Networking:** Gigabit Ethernet (`eno0`) via unmanaged switch with a static LAN IP.
2. **Container Platform:** Docker Engine & Docker Compose for reproducible services.
3. **NAS Storage:** Persistent UUID mount for the 8 TB USB HDD shared over Samba.
4. **Media Streaming:** Jellyfin (Docker) with Intel Quick Sync hardware transcoding for LAN/remote playback.
5. **DNS & DHCP:** AdGuard Home (Docker, host networking) for network-wide ad/tracker blocking and LAN DHCP management (with AT&T gateway IPv6/DHCP handling).
6. **Remote Access:** Tailscale mesh VPN for secure remote SSH, NAS, Jellyfin, and Pi-hole access.

## Completed Milestones

- [x] Disabled hardware write-protect (WP) on Chromebox.
- [x] Dumped stock SPI flash twice (`backup1.bin`, `backup2.bin`) via CH341A and verified byte-for-byte with `cmp`.
- [x] Preserved `RO_VPD` (MAC address / serial) with `cbfstool` and flashed MrChromebox UEFI Full ROM (`VERIFIED`).
- [x] Installed Debian 13 (Trixie) minimal on the internal 2 TB M.2 SSD.
- [x] Enabled mDNS (`avahi-daemon`) for `.local` discovery.
- [x] Installed base admin/monitoring utilities and hardened the host (`ufw`, `fail2ban`, `unattended-upgrades`, SSH key auth).
- [x] Configured wired Gigabit Ethernet (`eno0`) with static IP `192.168.1.10/24` and disabled Wi-Fi (`wlp2s0`).
- [x] Installed Docker Engine (`29.10.2`) and Docker Compose (`v5.8.1`), and initialized `/srv/docker/` for service stacks.
- [x] Mounted 8 TB USB NTFS drive (`Archive`) persistently at `/mnt/nas` (`ntfs3`, `nofail`, `noatime`), configured 20-minute idle spindown (`hd-idle`), and deployed Samba (`\\192.168.1.10\Archive`) restricted to LAN via UFW.
- [x] Deployed Jellyfin in Docker (`/srv/docker/jellyfin`) with read-only `/media` NAS mount and verified Intel Quick Sync (`iHD` VA-API) hardware transcoding.
- [x] Installed and authenticated Tailscale (`1.106.6`) with `tailscale0` allowed in UFW for secure remote SSH, Samba, and Jellyfin access.
- [x] Deployed and verified AdGuard Home in Docker (`/srv/docker/adguardhome`, `network_mode: host`) with encrypted Cloudflare DoH upstream and active ad-blocking (DHCP handover deferred for later).

See [TODO.md](TODO.md) for the full phase-by-phase deployment checklist.

## Repository Structure

```text
.
├── README.md
├── TODO.md
├── .gitignore
├── docs/
│   ├── 01-firmware-flashing.md   # CH341A SPI flashing & MrChromebox UEFI setup
│   ├── 02-debian-base-setup.md   # Debian 13 minimal install, mDNS, UFW, Fail2ban, updates
│   ├── 03-nas-and-samba.md       # 8 TB USB NTFS mount, hd-idle spindown, Samba LAN share
│   ├── 04-jellyfin.md            # Jellyfin Docker Compose & Intel Quick Sync setup
│   ├── 05-tailscale.md           # Tailscale mesh VPN & UFW tailscale0 setup
│   └── 06-adguardhome.md         # AdGuard Home DNS/DHCP & AT&T handover notes
├── configs/
│   ├── network/                  # Sanitized network interface configs
│   ├── adguardhome/              # Sanitized AdGuard Home Docker Compose configs
│   ├── jellyfin/                 # Sanitized Jellyfin Docker Compose configs
│   ├── samba/                    # NAS share configs
│   └── systemd/                  # Custom systemd units
├── scripts/                      # Automation & maintenance scripts
└── 2025/                         # Legacy homelab configs (Pi-hole blocklist)
```

## Security Hygiene

Stock ROM dumps (`*.bin`, `*.rom`), VPD extractions, SSH keys, Tailscale auth keys, and `.env` files are excluded via `.gitignore` and must never be committed.
