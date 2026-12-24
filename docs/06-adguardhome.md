# 06 — AdGuard Home (DNS Ad-Blocking & LAN DHCP)

## Deployment
- **Stack path:** `/srv/docker/adguardhome/docker-compose.yml` (see `configs/adguardhome/docker-compose.yml`).
- **Network mode:** `host` (required for LAN DHCP broadcasts and real client IPs in the query log).
- **Initial setup wizard:** `http://192.168.1.10:3000` (Web UI moves to `http://192.168.1.10` / port `80` after setup).
- **Firewall (UFW):**
  ```bash
  sudo ufw allow from 192.168.1.0/24 to any port 53 proto tcp comment 'AdGuard DNS TCP'
  sudo ufw allow from 192.168.1.0/24 to any port 53 proto udp comment 'AdGuard DNS UDP'
  sudo ufw allow in on eno0 to any port 67 proto udp comment 'AdGuard DHCP'
  sudo ufw allow from 192.168.1.0/24 to any port 3000 proto tcp comment 'AdGuard Setup UI'
  sudo ufw allow from 192.168.1.0/24 to any port 80 proto tcp comment 'AdGuard Web UI'
  ```

## Recommended Configuration
1. **Upstream DNS (Encrypted):** `https://dns.quad9.net/dns-query` and/or `https://cloudflare-dns.com/dns-query`.
2. **Blocklists:** Add **HaGeZi's Multi PRO** (built into AdGuard Home's blocklist picker) and optionally `2025/PiHole/April25BlocklistAI.txt`.
3. **AT&T Router Handover (Optional for Whole-Home Coverage):**
   - Enable AdGuard Home DHCP on `eno0` (`192.168.1.64`–`192.168.1.250`, gateway `192.168.1.254`, subnet mask `255.255.255.0`).
   - On the AT&T gateway (`http://192.168.1.254`), disable **DHCP Server** and disable **LAN IPv6** (prevents devices from bypassing AdGuard Home via AT&T IPv6 DNS).
4. **Tailscale Remote DNS (Optional):** Set Global Nameserver to `chromebox1`'s Tailscale IP with **Override DNS servers** enabled.
