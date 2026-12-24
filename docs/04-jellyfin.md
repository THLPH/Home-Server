# 04 — Jellyfin Media Server (Docker + Intel Quick Sync)

## Deployment
- **Stack path:** `/srv/docker/jellyfin/docker-compose.yml` (see `configs/jellyfin/docker-compose.yml`).
- **Web UI:** `http://192.168.1.10:8096` (or `http://chromebox1.local:8096`).
- **Storage layout:**
  - `/config` and `/cache` live on the internal 2 TB M.2 SSD (`/srv/docker/jellyfin/`) so Jellyfin UI, metadata, and transcodes stay fast and do not wake the 8 TB USB HDD.
  - `/mnt/nas` is mounted into the container at `/media` as **read-only (`:ro`)** so Jellyfin can never modify or delete archive files.
- **Hardware Transcoding:** Passed `/dev/dri` with host `render` GID (`992`). Verified inside the container with `vainfo` (`Intel iHD driver for Intel(R) Gen Graphics`).
- **Firewall:**
  ```bash
  sudo ufw allow from 192.168.1.0/24 to any port 8096 proto tcp comment 'Jellyfin LAN'
  ```

## Post-Install Web Setup Tips
1. Open `http://192.168.1.10:8096` and complete the setup wizard (create your admin account and point libraries to subfolders under `/media`).
2. **Enable Hardware Acceleration:** Dashboard → **Playback** → **Transcoding** → select **Intel QuickSync (QSV)** (or **VAAPI** with `/dev/dri/renderD128`) and enable hardware decoding for H264, HEVC, HEVC 10bit, MPEG2, VP8, VP9 → **Save**.
3. **Keep the 8 TB HDD asleep when idle:** Dashboard → **Scheduled Tasks** → adjust *Scan Media Library* to run manually (or once per day/week) so Jellyfin doesn't spin up the USB HDD unnecessarily.
