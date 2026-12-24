# Homelab Deployment Tracker

Progress tracker for `chromebox1` (Debian 13 Trixie).

## Phase 0: Hardware, Firmware & Base OS (Completed)
- [x] Disable Chromebox hardware write-protect (WP)
- [x] Dump stock SPI flash twice (`backup1.bin`, `backup2.bin`) via CH341A and verify with `cmp`
- [x] Extract and inject `RO_VPD` using `cbfstool`
- [x] Flash and verify MrChromebox UEFI Full ROM (`MrChromebox-2606.1`)
- [x] Install Debian 13 (Trixie) minimal on internal 2 TB M.2 SSD
- [x] Install and enable `avahi-daemon` (mDNS / `chromebox1.local`)
- [x] Install base CLI & monitoring utilities (`curl`, `wget`, `git`, `tmux`, `vim`, `htop`, `iotop`, `ncdu`, `dnsutils`, `rsync`, etc.)
- [x] Configure UFW firewall (`allow ssh`, enabled)
- [x] Configure Fail2ban (`jail.local`, `sshd` jail active)
- [x] Enable `unattended-upgrades` (verified with `--dry-run`)
- [x] Configure SSH key-based authentication

## Phase 1: Wired Ethernet & Static IP (Completed)
- [x] Configure `eno0` in `/etc/network/interfaces.d/eno0` with static IPv4 `192.168.1.10/24` (1 Gbps, outside AT&T DHCP range `.64–.253`)
- [x] Verify Ethernet SSH connectivity and disable Wi-Fi (`wlp2s0`)
- [x] Verify network persistence across reboot
- [x] Save sanitized network config to `configs/network/eno0`

## Phase 2: Docker & Docker Compose (Completed)
- [x] Install Docker Engine (`29.10.2`) and Docker Compose plugin (`v5.8.1`) from official Debian repo
- [x] Add admin user to `docker` group and verify with `hello-world` container
- [x] Create `/srv/docker/{pihole,jellyfin}` layout for service stacks

## Phase 3: 8 TB USB NAS Provisioning
- [x] Connect 8 TB Seagate HDD (`ST8000DM004`) via JMicron `JMS551` USB enclosure and verify detection (`/dev/sdb`, `ntfs`, `uas` driver)
- [x] Inspect `/dev/sdb2` (`Archive`) read-only and keep existing NTFS data intact via kernel `ntfs3` (internal OS drive `/` untouched)
- [x] Configure persistent UUID mount in `/etc/fstab` (`/mnt/nas`, `nofail`, `noatime`)
- [x] Install and configure `hd-idle` (20-minute SCSI spindown for 8 TB USB HDD only)
- [x] Install and configure Samba share (`Archive`) + LAN-only UFW rule (`445/tcp` from `192.168.1.0/24`)
- [x] Set Samba password (`sudo smbpasswd -a <user>`) and verify LAN read/write from Windows (`\\192.168.1.10\Archive`)
- [ ] *(Optional)* Swap to a USB 3.0/3.2 (5 Gbps+) data cable for faster bulk transfers (currently `480M`)

## Phase 4: Media Streaming (Jellyfin)
- [x] Deploy Jellyfin via Docker Compose (`/srv/docker/jellyfin`) with `/mnt/nas:/media:ro`
- [x] Pass `/dev/dri` (`render` GID `992`) and verify Intel `iHD` VA-API inside container
- [x] Open UFW port `8096/tcp` for LAN playback (`192.168.1.0/24`)
- [ ] Complete Jellyfin web wizard (`http://192.168.1.10:8096`), enable Intel QuickSync/VAAPI in Dashboard → Transcoding, and add media libraries

## Phase 5: DNS & Core Network Control (AdGuard Home)
- [x] Deploy AdGuard Home via Docker Compose (`/srv/docker/adguardhome`, `network_mode: host`)
- [x] Open required UFW rules (DNS `53/tcp+udp`, DHCP `67/udp` on `eno0`, Web UI `80/tcp`; temporary setup port `3000/tcp` removed after wizard)
- [x] Complete AdGuard Home setup wizard (`http://192.168.1.10`), encrypted Cloudflare DoH upstream, and verify DNS resolution & ad-blocking (`doubleclick.net` → `0.0.0.0`)
- [ ] *(Deferred / Optional)* Enable AdGuard Home DHCP (`eno0`, `192.168.1.64–250`) and disable DHCP + LAN IPv6 on AT&T gateway (`http://192.168.1.254`), or set Tailscale Global Nameserver / manual Windows DNS (`192.168.1.10`)

## Phase 6: Remote Access (Tailscale) (Completed)
- [x] Install (`1.106.6`) and authenticate Tailscale on `chromebox1`
- [x] Allow `tailscale0` in UFW for remote SSH, Samba, and Jellyfin access
- [ ] *(Recommended)* Disable key expiry for `chromebox1` in the Tailscale admin console
- [ ] *(Optional)* Configure subnet router (`192.168.1.0/24`) if needed later
