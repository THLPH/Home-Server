# 01 — External Firmware Flashing (CH341A + MrChromebox UEFI)

Reference documentation:
- [MrChromebox Getting Started](https://docs.mrchromebox.tech/docs/getting-started.html)
- [MrChromebox Unbricking / External Flashing Guide](https://docs.mrchromebox.tech/docs/firmware/unbricking.html)

## Hardware Used
- **Target:** Chromebox (`Wukong` board) with hardware write-protect (WP) disabled
- **SPI Flash Chip:** Winbond `W25Q128.V` (16,384 kB / 16 MB, SPI)
- **Programmer:** CH341A USB SPI programmer (`1a86:5512`) with 8-pin SOIC clip

## Flashing Procedure Summary

### 1. Install Flashing Tools (on host Debian machine)
```bash
sudo apt update && sudo apt install -y flashrom curl libxml2-utils cbfstool
```

### 2. Verify CH341A Detection & Clip Continuity
```bash
lsusb | grep -i ch341
# Bus 001 Device 004: ID 1a86:5512 QinHeng Electronics CH341 in EPP/MEM/I2C mode

sudo flashrom -p ch341a_spi
```

### 3. Prepare Working Directory & Download Firmware / `cbfstool`
```bash
mkdir -p ~/chromebox-flash && cd ~/chromebox-flash
curl -LO https://mrchromebox.tech/files/firmware/full_rom/coreboot_tiano-chromebox.rom
curl -LO https://mrchromebox.tech/files/util/cbfstool.tar.gz
tar -xzf cbfstool.tar.gz
```
*(Exact ROM filename matches the target board and release, e.g. `MrChromebox-2606.1`.)*

### 4. Dual Stock ROM Backup & Verification
Read the stock flash chip twice and confirm both dumps match byte-for-byte before writing anything:
```bash
sudo flashrom -p ch341a_spi -r backup1.bin
sudo flashrom -p ch341a_spi -r backup2.bin
cmp backup1.bin backup2.bin
# No output = identical dumps
```

> **Note:** Keep `backup1.bin` / `backup2.bin` stored safely offline (never commit to Git).

### 5. Preserve Board VPD (MAC Address & Serial)
```bash
./cbfstool backup1.bin read -r RO_VPD -f vpd.bin
./cbfstool coreboot_tiano-chromebox.rom write -r RO_VPD -f vpd.bin
```

### 6. Flash & Verify UEFI Full ROM
```bash
sudo flashrom -p ch341a_spi -w coreboot_tiano-chromebox.rom
# Expected: Erase/write done. / Verifying flash... VERIFIED.
```

### Result Verified on `chromebox1`
- **BIOS Vendor:** `coreboot`
- **BIOS Version:** `MrChromebox-2606.1`
- **BIOS Date:** `07/14/2026`
