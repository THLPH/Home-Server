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

## Phase 1: Physical Infrastructure & Base Networking
- [ ] Connect `chromebox1` (`eno0`) via Gigabit Ethernet to unmanaged switch
- [ ] Configure static IPv4 address on `192.168.1.0/24` (disable Wi-Fi fallback or set Ethernet metric priority)
- [ ] Verify network persistence across reboot
- [ ] Save sanitized network config to `configs/`

## Phase 2: DNS & Core Network Control (Pi-hole + DHCP)
- [ ] Deploy Pi-hole (Docker or native)
- [ ] Configure upstream DNS (e.g., Quad9 / Cloudflare) and import blocklists (see `2025/PiHole/`)
- [ ] Open required UFW rules (DNS `53/tcp+udp`, DHCP `67/udp`, Pi-hole web UI)
- [ ] Configure Pi-hole DHCP range and static leases
- [ ] Disable DHCP on main router immediately after enabling Pi-hole DHCP
- [ ] Verify client lease renewal and DNS resolution across LAN

## Phase 3: Remote Administration & Mesh Networking (Tailscale)
- [ ] Install and authenticate Tailscale on `chromebox1`
- [ ] Verify MagicDNS and peer-to-peer SSH access
- [ ] Optionally configure subnet router (`192.168.1.0/24`) and/or exit node

## Phase 4: Storage & NAS Provisioning
- [ ] Connect external multi-drive HDD enclosure
- [ ] Inspect attached disks (`lsblk -f`, SMART health) before partitioning or formatting
- [ ] Format/prepare storage drives (leave internal OS drive `/` untouched)
- [ ] Configure persistent UUID mounts in `/etc/fstab` (with `nofail`)
- [ ] Install and configure Samba (and/or NFS) shares + UFW rules
- [ ] Verify permissions and LAN read/write performance

## Phase 5: Remote Streaming (Sunshine / Moonlight)
- [ ] Install Sunshine and required dependencies on Debian 13
- [ ] Configure virtual/dummy display or KMS/DRM capture permissions
- [ ] Open required UFW ports for Sunshine/Moonlight (e.g., `47984-47990`, `48010`)
- [ ] Pair Moonlight client and verify audio routing and latency
