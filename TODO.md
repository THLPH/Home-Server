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
- [x] Connect 8 TB Seagate HDD (`ST8000DM004`) via JMicron `JMS551` USB enclosure and verify detection (`/dev/sdb`, currently `ntfs`)
- [ ] Confirm USB 3.0 port/cable for full transfer speeds (currently enumerated on USB 2.0 bus)
- [ ] Inspect existing data on `/dev/sdb2` (`ntfs`) and decide whether to keep NTFS or reformat to `ext4` (leave internal OS drive `/` untouched)
- [ ] Configure persistent UUID mount in `/etc/fstab` (with `nofail`)
- [ ] Install and configure Samba shares + UFW rules (`445/tcp`)
- [ ] Verify permissions and LAN read/write performance

## Phase 4: Media Streaming (Jellyfin)
- [ ] Deploy Jellyfin via Docker Compose pointing to NAS media directories
- [ ] Pass `/dev/dri` into the container for Intel Quick Sync (VA-API) hardware transcoding
- [ ] Open UFW port `8096/tcp` for LAN playback
- [ ] Verify playback and hardware transcoding from client devices

## Phase 5: DNS & Core Network Control (Pi-hole + AT&T DHCP/IPv6)
- [ ] Deploy Pi-hole via Docker Compose
- [ ] Configure upstream DNS (e.g., Quad9 / Cloudflare) and add strong blocklists (e.g., Hagezi Multi PRO / OISD + `2025/PiHole/`)
- [ ] Open required UFW rules (DNS `53/tcp+udp`, DHCP `67/udp`, Pi-hole web UI)
- [ ] Configure Pi-hole DHCP range & static leases and disable DHCP on AT&T gateway
- [ ] Handle AT&T IPv6 DNS bypass (disable IPv6 on AT&T LAN or route IPv6 DNS through Pi-hole)
- [ ] Verify client lease renewal and ad-blocking across LAN devices

## Phase 6: Remote Access (Tailscale)
- [ ] Install and authenticate Tailscale on `chromebox1`
- [ ] Verify MagicDNS and remote SSH / Jellyfin / NAS / Pi-hole access
- [ ] Optionally configure subnet router (`192.168.1.0/24`)
