# 02 — Debian 13 (Trixie) Base Setup & Hardening

## OS & Disk Layout
- **OS:** Debian GNU/Linux 13 (`trixie`) minimal (`6.12.122+deb13-amd64`)
- **Hostname:** `chromebox1`
- **Internal OS Drive (`/dev/sda` — WD Blue SA510 M.2 2280 2 TB):**
  - `sda1`: `976M` `vfat` (`/boot/efi`)
  - `sda2`: `1.8T` `ext4` (`/`)
  - `sda3`: `7.9G` `swap` (`[SWAP]`)

## Commands Run on `chromebox1`

### 1. Enable mDNS (`.local` Discovery)
```bash
sudo apt update
sudo apt install -y avahi-daemon
systemctl is-active avahi-daemon
```

### 2. Install Base Utilities & Security Packages
```bash
sudo apt update && sudo apt install -y \
  sudo curl wget git ca-certificates \
  ufw fail2ban unattended-upgrades apt-listchanges \
  tmux bash-completion vim htop iotop ncdu \
  net-tools dnsutils rsync zip unzip zstd
```

### 3. Configure UFW Firewall
```bash
sudo ufw allow ssh
sudo ufw enable
sudo ufw status verbose
```

### 4. Configure Fail2ban
```bash
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

### 5. Enable Automatic Security Updates
```bash
sudo dpkg-reconfigure -plow unattended-upgrades
sudo unattended-upgrades --dry-run --debug
```

## Current Baseline Status
- `ssh` and `avahi-daemon` active; SSH key authentication configured.
- Currently connected over Wi-Fi (`wlp2s0`) on `192.168.1.0/24`; Ethernet (`eno0`) is `DOWN` pending Phase 1 (unmanaged Gigabit switch + static IP).
