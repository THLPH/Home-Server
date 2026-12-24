# 05 — Tailscale Remote Access (Mesh VPN)

## Installation (Debian 13 Trixie)
```bash
curl -fsSL https://pkgs.tailscale.com/stable/debian/trixie.noarmor.gpg | sudo tee /usr/share/keyrings/tailscale-archive-keyring.gpg >/dev/null
curl -fsSL https://pkgs.tailscale.com/stable/debian/trixie.tailscale-keyring.list | sudo tee /etc/apt/sources.list.d/tailscale.list >/dev/null
sudo apt-get update && sudo apt-get install -y tailscale
sudo systemctl enable --now tailscaled
sudo tailscale up
```

## Firewall Rule
Allow traffic arriving over the authenticated Tailscale interface (`tailscale0`) so SSH, Samba, Jellyfin, and Pi-hole work remotely while remaining closed on public interfaces:
```bash
sudo ufw allow in on tailscale0 comment 'Tailscale VPN'
```

## Remote Usage (via MagicDNS)
With Tailscale connected on any client device (laptop, phone, etc.):
- **SSH:** `ssh <user>@chromebox1`
- **NAS (Windows):** `\\chromebox1\Archive`
- **Jellyfin:** `http://chromebox1:8096`

> **Recommended:** In the Tailscale Admin Console, open `chromebox1` → **Disable key expiry** so the headless server never requires periodic re-authentication.
