# Home Assistant Green (`NC-GREEN-1175`) — Armbian 25.2.1 (Linux 6.12) & 1800 MHz CPU Fix

Technical findings, Device Tree fix, and clean bootable images for running **Armbian 25.2.1 (Ubuntu 24.04 Noble, `aarch64`, kernel `6.12.13-current-rockchip64`)** permanently from the internal **32 GB eMMC** of a **Nabu Casa Home Assistant Green (`NC-GREEN-1175`, Rockchip RK3566)**.

> **Clean & privacy-safe images:** Both release images contain **zero** personal data — no saved Wi-Fi profiles, no user accounts, and no SSH keys. On first boot from eMMC, Armbian runs its standard setup wizard and automatically expands `/` to the full 29 GB eMMC.
>
> Console keyboard layout defaults to **Belgian AZERTY (`be-latin1` / `be`)**. See [Changing Keyboard Layout](#changing-keyboard-layout) for switching to US QWERTY or any other layout in one command.

---

## Downloads — Release [`v1.0.0`](https://github.com/ziasdezutter/ha-green-armbian/releases/tag/v1.0.0)

| File | Purpose | Size | SHA256 (compressed / file) |
| :--- | :--- | ---: | :--- |
| **`armbian-ha-green-emmc-1800mhz.img.xz`** | Target OS image written to internal eMMC (`/dev/mmcblk0`). Ext4 root UUID `692ab6ed-6d37-4632-95b2-2593d67c4b8e`. Patched 1800 MHz DTB included (`rk3566-ha-green.dtb.orig` kept as backup). | 549 MiB (575,543,848 B) | `a63e385af7a6a9b71d5342a8d99e8ded08d7edede4857e6d7cc6f150aaa9d110` |
| **`armbian-ha-green-sd-installer.img.xz`** | Helper microSD image to flash eMMC safely without UUID collision. Unique ext4 root UUID `1aef6b34-0462-4d31-9055-f6b46f3c044c`, `nofail` on `/boot`, `tty1` `root` autologin. | 549 MiB (575,539,952 B) | `c60588a2247cab76b5675b0854088af93d0e3e462014bff25d0474601d6ef177` |
| **`rk3566-ha-green-1800mhz.dtb`** | Standalone patched Device Tree Blob (unlocks full 1800 MHz CPU scaling). | 53,300 B | `36ec3f75af54e0b2c52b372ddbaabceb8389f48d3646ae49a2c4c1017d79a9fe` |
| **`SHA256SUMS.txt`** | Checksums for all release assets. | — | — |

**Uncompressed `.img` SHA256 checksums** (both are 3,179,282,432 bytes / 2.96 GiB):
- `armbian-ha-green-emmc-1800mhz.img`: `063473d9df172c50ebaa860b273fcba0016e3781a23f8d4a4e10356b7f2a23a7`
- `armbian-ha-green-sd-installer.img`: `ef1e2736d6b9355546da14700d40a56a7af7883dc8d56f90a6120b8d25ccd741`

The repository also includes the original DTB, patched DTB, and exact unified diff under [`dtb/`](dtb/):
- `dtb/rk3566-ha-green.dtb.orig` (SHA256: `79ecb44fb39716db8042636ef64cf5eeeda7bfbdb7d81defad5d3290affdaf25`)
- `dtb/rk3566-ha-green-1800mhz.dtb`
- `dtb/rk8600-1800mhz.patch`

---

## Hardware Specifications

| Component | Details |
| :--- | :--- |
| **Board** | Nabu Casa Home Assistant Green (`NC-GREEN-1175`) |
| **SoC** | Rockchip RK3566 (quad-core Cortex-A55, ARM64 / `aarch64`, up to 1.8 GHz) |
| **RAM** | 4 GB LPDDR4 |
| **Internal storage** | 32 GB eMMC (`/dev/mmcblk0`, with `boot0`, `boot1`, `rpmb`) |
| **External storage** | microSD slot (`/dev/mmcblk1`), 2× USB 2.0 ports (`/dev/sda`) |
| **CPU regulator (`vdd_cpu`)** | I2C0 `0x41` — RK8600 (`ID1=0x88`, `DIE_ID=8`, `ID2=0x01`, `VSEL0=0x97`, `VSEL1=0x97`) |
| **GPU** | ARM Mali-G52 r1 (Panfrost mainline driver, OpenGL ES 3.1, 800 MHz) |
| **Base OS image** | Armbian 25.2.1 Ubuntu 24.04 Noble (Rock 3C base, kernel `6.12.13-current-rockchip64`) |
| **Device Tree** | `rockchip/rk3566-ha-green.dtb` (patched for `rockchip,rk8600`) |

---

## Key Technical Findings

### 1. CPU Stuck at 816 MHz — `rk8601@41` vs `rockchip,rk8600` DTB Bug

With the stock `rk3566-ha-green.dtb` on mainline Linux 6.12, the CPU frequency scaling is permanently capped at **816 MHz** (less than half of the RK3566's rated 1800 MHz) because the `vdd_cpu` regulator fails to probe under the wrong compatible string.

**Physical I2C0 `0x41` register probe results:**
- `ID1 = 0x88` (`DIE_ID = 8`)
- `ID2 = 0x01`
- `VSEL0 = 0x97`, `VSEL1 = 0x97`
- Confirmed chip identity: **`RK8600_CHIP_ID_08`** (supported by `fan53555-regulator` under `rockchip,rk8600`, not `rockchip,rk8601`).

**Fix (`dtb/rk8600-1800mhz.patch`):** only 2 lines inside the `rk8601@41` node:
```diff
 		rk8601@41 {
-			compatible = "rockchip,rk8601";
+			compatible = "rockchip,rk8600";
+			fcs,suspend-voltage-selector = <0x01>;
 			reg = <0x41>;
```

**Verified result after reboot:**
- `dmesg`: `fan53555-regulator 0-0041: FAN53555 Option[8] Rev[1] Detected!` (`vdd_cpu: 1050000 uV`)
- Full DVFS scaling unlocked: **408 MHz → 1800 MHz**
- Thermals with stock passive heatsink: **38–39 °C idle**, **~44 °C** under sustained 1080p software video decode.

### 2. GPT Backup Header Mismatch When Cloning a Disk Directly

Do **not** clone a flashed USB drive to eMMC with `cat /dev/sda > /dev/mmcblk0`. A GPT partition table places a backup header at the end of the block device. If the USB stick size does not exactly match the 32 GB eMMC, the kernel sees a corrupted/truncated GPT table and refuses to expose `/dev/mmcblk0p1` and `/dev/mmcblk0p2` even though U-Boot still launches from eMMC.

**Fix:** copy the raw `.img` file as a regular file onto a formatted USB flash drive and write the **file** directly to `/dev/mmcblk0`:
```bash
cat /u/armbian-ha-green-emmc-1800mhz.img > /dev/mmcblk0 && sync
```
On first boot from eMMC, Armbian automatically repairs/moves the backup GPT header and expands `/` to the full **29 GB**.

### 3. Duplicate Ext4 UUID Collision Between microSD and eMMC

Booting a microSD card flashed with the exact same Armbian image as the internal eMMC causes a duplicate UUID conflict (`692ab6ed-6d37-4632-95b2-2593d67c4b8e`). This can drop the system into Emergency Mode (e.g., `FAT-fs (mmcblk0p1): IO charset iso8859-1 not found`).

**Fix:** `armbian-ha-green-sd-installer.img` assigns a **unique ext4 UUID** (`1aef6b34-0462-4d31-9055-f6b46f3c044c`) in both `armbianEnv.txt` and `/etc/fstab`, adds `nofail` to the `/boot` mount entry, and enables `root` autologin on `tty1` so it boots cleanly regardless of what is already on the eMMC.

### 4. USB 2.0 Port Power Limit (~500 mA)

The HA Green's USB 2.0 ports deliver limited bus power. Bus-powered external USB SSDs may enumerate as `/dev/sda` (`PTTYPE="gpt"`) without exposing partitions (`/dev/sda1`) under load. Use a standard, low-power USB flash drive for flashing.

### 5. `(initramfs)` / BusyBox Limitations

If you ever work from the klibc/BusyBox `(initramfs)` shell:
- `dd bs=4M` fails with `dd: bad operand 'bs=4M'` → use `cat <file>.img > /dev/mmcblk0` instead.
- `mdev -s` is unavailable.
- NTFS USB drives cannot be mounted from minimal `(initramfs)` → boot into the full `armbian-ha-green-sd-installer` OS and use `ntfs-3g -o ro`.

### 6. GPU, VPU, Display & Audio on Mainline Linux 6.12

- **GPU (Mali-G52 r1 / Panfrost):** Hardware-accelerated OpenGL ES 3.1 via Mesa Panfrost (`/dev/dri/renderD128`, 800 MHz devfreq).
  - *Tip for Chromium / Electron apps on X11:* pass `--use-gl=angle --use-angle=gles --ignore-gpu-blocklist --enable-gpu-rasterization --disable-accelerated-video-decode`. Leaving `hardware_decoding: false` in Electron apps can call `disableHardwareAcceleration()`, disabling the entire Mali-G52 GPU!
- **VPU (Hantro):** Mainline Linux 6.12 binds only the encoder (`/dev/video0`, `rockchip,rk3568-vepu-enc`). There is currently **no** mainline V4L2 H.264 hardware decoder bound on RK3566 (`rockchip-vdec` only binds RK3288/RK3399, `rockchip-vdec2` only binds RK3588).
  - With the CPU unlocked at **1800 MHz**, ARM64 NEON software H.264 decoding (`avdec_h264`) benchmarks at **~86 FPS at 1080p** and **~132 FPS at 720p**.
  - On 1080p/720p video streams at 25–30 fps, H.264 decoding runs smoothly; avoid AV1/VP9/60fps where software decode saturates the CPU.
- **Audio:**
  - Card 0: Analog RK817 codec
  - Card 1: HDMI audio (`alsa_output.platform-hdmi-sound.stereo-fallback` under PipeWire/PulseAudio)
- **Display:** Forcing `1920x1080@60Hz` avoids unnecessary 120 Hz compositing overhead on high-refresh HDMI displays.

### 7. USB Wi-Fi (`rtw88`) & Low-Latency Network Tuning

Tested with a **TP-Link Archer T3U** (`2357:0138`, `rtw88` driver, 5 GHz ch 36, 80 MHz):

1. Disable deep power saving in `/etc/modprobe.d/rtw88-lowlatency.conf`:
   ```text
   options rtw88_core disable_lps_deep=y
   ```
2. Disable USB autosuspend in `/etc/udev/rules.d/50-archer-t3u-nopm.rules`:
   ```udev
   ACTION=="add", SUBSYSTEM=="usb", ATTR{idVendor}=="2357", ATTR{idProduct}=="0138", TEST=="power/control", ATTR{power/control}="on", ATTR{power/autosuspend}="-1"
   ```
3. Disable NetworkManager Wi-Fi power saving:
   ```bash
   nmcli con modify "<CONNECTION_NAME>" 802-11-wireless.powersave 2
   ```
4. Enable TCP BBR + FQ in `/etc/modules-load.d/appletv-network.conf`:
   ```text
   tcp_bbr
   sch_fq
   ```
   and `/etc/sysctl.d/99-appletv-network.conf`:
   ```ini
   net.core.default_qdisc = fq
   net.ipv4.tcp_congestion_control = bbr
   net.ipv4.tcp_notsent_lowat = 16384
   net.ipv4.tcp_fastopen = 3
   net.ipv4.tcp_slow_start_after_idle = 0
   net.ipv4.tcp_mtu_probing = 1
   net.core.rmem_max = 8388608
   net.core.wmem_max = 8388608
   net.core.netdev_max_backlog = 4096
   ```

Verified latency after reboot: **3.3–6.6 ms** to LAN gateway (0% loss, mdev 0.66 ms) and **8.1–11.4 ms** to `1.1.1.1` (0% loss, mdev 0.75 ms).

### 8. Important: Hold Kernel, DTB, and U-Boot Packages

Running `apt upgrade` without holding these packages will overwrite the patched `rk3566-ha-green.dtb` (reverting CPU back to 816 MHz) or replace the bootloader/kernel with an incompatible build:

```bash
sudo apt-mark hold \
  linux-image-current-rockchip64 \
  linux-dtb-current-rockchip64 \
  linux-u-boot-rock-3c-current
```

---

## Step-by-Step: Flashing Armbian Permanently to Internal eMMC

> **Warning:** This procedure **completely erases** the internal 32 GB eMMC (`/dev/mmcblk0`) of your Home Assistant Green. Back up your Home Assistant configuration first if you need it.

### Prerequisites

- **Home Assistant Green** (`NC-GREEN-1175`) + power supply
- **microSD card** (4 GB or larger — will be erased)
- **USB flash drive** (4 GB or larger, formatted as FAT32, exFAT, or NTFS — existing files on it are kept if read-only mounted)
- **HDMI monitor/TV** and **USB keyboard**
- **BalenaEtcher** or **Rufus** on your PC
- **7-Zip** (Windows) or `xz` (Linux/macOS) to extract `.img.xz`

### Step 1 — Download & Verify SHA256

Download the following files from the [`v1.0.0` release](https://github.com/ziasdezutter/ha-green-armbian/releases/tag/v1.0.0):
- `armbian-ha-green-emmc-1800mhz.img.xz`
- `armbian-ha-green-sd-installer.img.xz`
- `SHA256SUMS.txt`

Verify checksums:

- **Linux / macOS:**
  ```bash
  sha256sum -c --ignore-missing SHA256SUMS.txt
  ```
- **Windows (PowerShell):**
  ```powershell
  Get-FileHash .\armbian-ha-green-emmc-1800mhz.img.xz -Algorithm SHA256
  Get-FileHash .\armbian-ha-green-sd-installer.img.xz -Algorithm SHA256
  ```

### Step 2 — Prepare the USB Flash Drive (Copy as a Plain File)

**Do NOT flash the USB drive with BalenaEtcher.**

1. Extract `armbian-ha-green-emmc-1800mhz.img.xz` to get **`armbian-ha-green-emmc-1800mhz.img`** (3,179,282,432 bytes):
   - Windows: right-click with **7-Zip → Extract Here**
   - Linux / macOS: `xz -d -k armbian-ha-green-emmc-1800mhz.img.xz`
2. Copy the extracted `.img` file directly onto your FAT32, exFAT, or NTFS USB flash drive.

### Step 3 — Flash the SD Installer to the microSD Card

Flash **`armbian-ha-green-sd-installer.img.xz`** directly onto the microSD card using **BalenaEtcher** or **Rufus** (both support `.img.xz` natively without extracting first).

### Step 4 — Boot the HA Green from the SD Installer

1. Unplug power from the Home Assistant Green.
2. Insert **both** the microSD card and the USB flash drive.
3. Connect HDMI and USB keyboard.
4. Plug in power.
5. The HA Green boots from the microSD card and **automatically logs in as `root` on `tty1`**.

### Step 5 — Write the Image to Internal eMMC (`/dev/mmcblk0`)

1. Confirm device names (`mmcblk0` must be the ~29 GB internal eMMC with `mmcblk0boot0`/`boot1`; `sda1` is your USB flash drive):
   ```bash
   lsblk -o NAME,SIZE,TYPE,FSTYPE,LABEL,MODEL
   ```

2. Mount the USB flash drive read-only:
   - **FAT32 / exFAT:**
     ```bash
     mkdir -p /u
     mount -o ro /dev/sda1 /u
     ```
   - **NTFS:**
     ```bash
     mkdir -p /u
     ntfs-3g -o ro /dev/sda1 /u
     ```
   *(Replace `/dev/sda1` with the actual partition shown by `lsblk`.)*

3. Confirm the image file is present:
   ```bash
   ls -lh /u/armbian-ha-green-emmc-1800mhz.img
   ```

4. Write the image to internal eMMC and flush buffers (takes ~1–3 minutes; wait until the prompt returns):
   ```bash
   cat /u/armbian-ha-green-emmc-1800mhz.img > /dev/mmcblk0 && sync
   ```

5. Unmount and shut down cleanly:
   ```bash
   umount /u
   poweroff
   ```

### Step 6 — First Standalone Boot from eMMC

1. Unplug power from the HA Green.
2. Remove **both** the microSD card **and** the USB flash drive.
3. Plug in power.
4. The system boots permanently from internal eMMC, auto-expands `/` to the full **29 GB**, and runs Armbian's first-boot wizard (root password, regular user, timezone, locale).

### Step 7 — Post-Boot Verification & Essential Setup

1. Verify the **1800 MHz DTB patch** is active:
   ```bash
   cat /sys/devices/system/cpu/cpu0/cpufreq/cpuinfo_max_freq
   # Expected: 1800000

   dmesg | grep -i fan53555
   # Expected: fan53555-regulator 0-0041: FAN53555 Option[8] Rev[1] Detected!
   ```

2. Verify full eMMC expansion:
   ```bash
   df -h /
   # Expected: ~29G total
   ```

3. **Immediately hold kernel, DTB, and U-Boot packages:**
   ```bash
   sudo apt-mark hold \
     linux-image-current-rockchip64 \
     linux-dtb-current-rockchip64 \
     linux-u-boot-rock-3c-current
   ```

4. *(Optional)* Lock CPU governor to `performance`:
   ```bash
   echo 'GOVERNOR="performance"' | sudo tee /etc/default/cpufrequtils
   sudo systemctl restart cpufrequtils
   ```

### Changing Keyboard Layout

The image ships with Belgian AZERTY (`be-latin1` / `be`). To switch to US QWERTY or another layout:

```bash
sudo dpkg-reconfigure keyboard-configuration
sudo setupcon
```

---

## Reproducing the DTB Patch Manually

If you prefer patching your own Armbian Rock 3C image (requires `device-tree-compiler` and `patch`):

```bash
# 1. Decompile the original HA Green DTB
dtc -I dtb -O dts -o rk3566-ha-green.dts dtb/rk3566-ha-green.dtb.orig

# 2. Apply the 1800 MHz rk8600 patch
patch -p0 rk3566-ha-green.dts < dtb/rk8600-1800mhz.patch

# 3. Recompile
dtc -I dts -O dtb -o rk3566-ha-green-1800mhz.dtb rk3566-ha-green.dts

# 4. Inject into partition 1 of an Armbian Rock 3C image
sudo losetup -P -f armbian-rock-3c.img
LOOP=$(losetup -j armbian-rock-3c.img | cut -d: -f1)
sudo mount "${LOOP}p1" /mnt
sudo cp rk3566-ha-green-1800mhz.dtb /mnt/dtb/rockchip/rk3566-ha-green.dtb
# Ensure /mnt/armbianEnv.txt contains:
#   fdtfile=rockchip/rk3566-ha-green.dtb
#   (and keep the original rootdev=UUID=... line — do NOT hardcode /dev/sda1!)
sudo umount /mnt
sudo losetup -d "$LOOP"
```

---

## Restoring Stock Home Assistant OS

You can always revert the internal eMMC back to factory Home Assistant OS using Nabu Casa's official Home Assistant Green recovery microSD image:
https://green.home-assistant.io/guides/reset_with_sd_card/

---

## License

Documentation, patch, and helper scripts are provided under the [MIT License](LICENSE). Armbian and Linux kernel binaries inside the release images remain subject to their respective upstream open-source licenses.
