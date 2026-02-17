---
summary: "OpenClaw on Orange Pi 5 (powerful ARM64 self-hosted setup)"
read_when:
  - Setting up OpenClaw on an Orange Pi 5
  - Running OpenClaw on Rockchip RK3588S hardware
  - Migrating OpenClaw from a PC to an Orange Pi
  - Building a powerful always-on personal AI on ARM64
title: "Orange Pi 5"
---

# OpenClaw on Orange Pi 5

## Goal

Run a persistent, always-on OpenClaw Gateway on an Orange Pi 5 — a powerful Rockchip RK3588S-based ARM64 board with up to 32GB RAM and native NVMe support.

Much more capable than a Raspberry Pi, and still zero monthly cost.

## Supported Boards

| Board                  | RAM        | Works?  | Notes                                    |
| ---------------------- | ---------- | ------- | ---------------------------------------- |
| **Orange Pi 5**        | 4/8/16GB   | ✅ Best | RK3588S, M.2 NVMe slot, recommended     |
| **Orange Pi 5 Plus**   | 4/8/16/32GB| ✅ Best | Dual M.2, 2.5G Ethernet, dual HDMI      |
| **Orange Pi 5 Pro**    | 8/16GB     | ✅ Best | LPDDR5, Wi-Fi 6, M.2 NVMe              |
| **Orange Pi 5 Max**    | 16/32GB    | ✅ Best | Top-tier RAM, dual M.2                  |
| **Orange Pi 5 Ultra**  | 4/8/16/32GB| ✅ Best | Dual 2.5G Ethernet, PCIe expansion      |

**All Orange Pi 5 variants use the RK3588 or RK3588S SoC and are ARM64 (aarch64).**

## What You Will Need

- Orange Pi 5 (any variant, 4GB+ recommended)
- MicroSD card (16GB+) **or** M.2 NVMe SSD (strongly recommended over SD)
- USB-C power supply (5V/4A or better)
- Network connection (Ethernet recommended for headless setup)
- A PC to flash the image

## Differences from Raspberry Pi

The Orange Pi 5 is **not** a drop-in replacement for the Pi. Key differences:

- No `vcgencmd` — use `/sys/class/thermal/` for temperature
- No `/boot/config.txt` — GPU and hardware config is in `/boot/orangepi_env.txt` or the board's device tree
- Boot from NVMe is **native** (M.2 slot built-in, no USB adapter needed)
- The official OS images come from the [Orange Pi website](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/service-and-support/Orange-Pi-5.html), not Raspberry Pi Imager
- Much more RAM available (up to 32GB), so no swap required in most cases

---

## 1) Flash the OS

### Recommended OS

Use **Ubuntu 22.04 Server (64-bit)** for the Orange Pi 5 — it has the best community support and up-to-date kernel.

1. Download the Ubuntu Server image for your board from the [Orange Pi downloads page](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/service-and-support/Orange-Pi-5.html)
   - Look for: `Orangepi5_x.x.x_ubuntu_jammy_server_linux5.x.x.7z`
2. Extract the `.7z` archive (use 7-Zip on Windows or `7z x` on Linux/macOS)
3. Flash to SD card or NVMe:
   - **Balena Etcher** (GUI, all platforms): select the `.img` file, select your drive
   - **dd** (Linux/macOS terminal):
     ```bash
     sudo dd if=orangepi5_ubuntu_server.img of=/dev/sdX bs=4M status=progress
     sync
     ```
4. Insert the SD card / connect NVMe and boot

### Boot from NVMe SSD (Recommended)

NVMe is dramatically faster than SD card. To boot from NVMe:

1. First boot from SD card with the image flashed to it
2. Use the Orange Pi tool to flash the image to NVMe:
   ```bash
   sudo nand-sata-install
   ```
   Select **Boot from SSD** when prompted
3. Shut down, remove SD card, reboot from NVMe

---

## 2) First Boot and SSH

On first boot the board will resize its filesystem. Wait 30-60 seconds then connect:

```bash
ssh orangepi@<ip-address>
# Default password: orangepi
```

Find the IP from your router's DHCP table, or connect a monitor/keyboard for first boot.

**Change the default password immediately:**

```bash
passwd
```

---

## 3) System Setup

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install essential packages
sudo apt install -y git curl build-essential

# Set hostname (optional but useful)
sudo hostnamectl set-hostname gateway-host

# Set timezone
sudo timedatectl set-timezone America/Chicago  # Change to your timezone
```

---

## 4) Install Node.js 22

```bash
# Install Node.js via NodeSource
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs

# Verify
node --version  # Should show v22.x.x
npm --version
```

---

## 5) Add Swap (Optional — Only for 4GB Models)

The Orange Pi 5 with 8GB+ RAM generally does not need swap. For 4GB boards running many services:

```bash
# Create 2GB swap file
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# Make permanent
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# Optimize (reduce swap aggressiveness)
echo 'vm.swappiness=10' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

---

## 6) Migrate OpenClaw from Your PC

If you already have OpenClaw running on your PC, migrate the config and credentials:

### Export config from your PC

```bash
# On your PC — copy the OpenClaw data directory to the Orange Pi
rsync -av ~/.openclaw/ orangepi@<orange-pi-ip>:~/.openclaw/
```

This transfers:
- Your credentials (`~/.openclaw/credentials/`)
- Sessions (`~/.openclaw/sessions/`)
- Agent sessions (`~/.openclaw/agents/`)
- Any custom config

### Install OpenClaw on the Orange Pi

```bash
# Standard install
curl -fsSL https://openclaw.ai/install.sh | bash
```

Or if you prefer the hackable install:

```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw
npm install
npm run build
npm link
```

### Verify the migration

```bash
# Check OpenClaw sees your config
openclaw status

# Run onboarding if starting fresh (skip if you migrated config)
openclaw onboard --install-daemon
```

---

## 7) Run Onboarding (Fresh Install Only)

If you did **not** migrate from an existing install:

```bash
openclaw onboard --install-daemon
```

Follow the wizard:

1. **Gateway mode:** Local
2. **Auth:** API keys recommended (more reliable headless)
3. **Channels:** Telegram or Discord are easiest to start
4. **Daemon:** Yes (systemd)

---

## 8) Verify Installation

```bash
# Check status
openclaw status

# Check service
sudo systemctl status openclaw

# View live logs
journalctl -u openclaw -f
```

---

## 9) Access the Dashboard

Since the Orange Pi is headless, use an SSH tunnel from your PC:

```bash
# From your PC/laptop
ssh -L 18789:localhost:18789 orangepi@<orange-pi-ip>

# Then open in browser
http://localhost:18789
```

Or use Tailscale for always-on remote access:

```bash
# On the Orange Pi
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up

# Update config
openclaw config set gateway.bind tailnet
sudo systemctl restart openclaw
```

---

## Performance and Monitoring

### Monitor Resources

```bash
# Memory
free -h

# CPU temperature (Orange Pi uses sysfs, not vcgencmd)
cat /sys/class/thermal/thermal_zone0/temp
# Divide by 1000 for Celsius, e.g. 45000 = 45°C

# All thermal zones
for zone in /sys/class/thermal/thermal_zone*/temp; do
  echo "$zone: $(( $(cat $zone) / 1000 ))°C"
done

# CPU frequency (per core)
cat /sys/devices/system/cpu/cpufreq/policy*/cpuinfo_cur_freq

# Live system overview
htop
```

### Check CPU Throttling

```bash
# 0 = not throttled
cat /sys/devices/system/cpu/cpufreq/policy0/scaling_cur_freq
```

### Reduce Idle Power (Headless)

```bash
# Disable unnecessary services
sudo systemctl disable bluetooth
sudo systemctl disable cups 2>/dev/null || true

# Disable HDMI output (saves ~0.5W)
sudo bash -c 'echo 0 > /sys/class/graphics/fb0/blank' 2>/dev/null || true
```

---

## ARM64 Compatibility Notes

Most OpenClaw features work out of the box on ARM64 (aarch64):

| Feature            | ARM64 Status | Notes                                          |
| ------------------ | ------------ | ---------------------------------------------- |
| Node.js            | ✅           | Full support                                   |
| WhatsApp (Baileys) | ✅           | Pure JS                                        |
| Telegram           | ✅           | Pure JS                                        |
| Discord            | ✅           | Pure JS                                        |
| Chromium (browser) | ✅           | `sudo apt install chromium-browser`            |
| Sharp (images)     | ✅           | Prebuilt ARM64 binaries                        |
| Playwright         | ✅           | Use system Chromium: `PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1` |

### Playwright / Browser Tool Setup

```bash
# Install system Chromium instead of downloading a separate binary
sudo apt install -y chromium-browser

# Set env so Playwright uses it
openclaw config set tools.browser.executablePath /usr/bin/chromium-browser
```

---

## Auto-Start on Boot

The onboarding wizard configures this automatically. To verify:

```bash
# Check service is enabled
sudo systemctl is-enabled openclaw

# Enable if needed
sudo systemctl enable openclaw

# Start now
sudo systemctl start openclaw
```

---

## Troubleshooting

### Service Won't Start

```bash
# Check logs
journalctl -u openclaw --no-pager -n 100

# Common fix: run doctor
openclaw doctor
```

### Out of Memory (4GB Models)

```bash
free -h
# If swap is exhausted, add more (see Step 5)
# Or stop other services running on the board
```

### SSH Drops / WiFi Instability

Prefer Ethernet for a headless gateway. If using WiFi:

```bash
# Disable power management
sudo iwconfig wlan0 power off

# Make permanent (add to /etc/rc.local before exit 0)
sudo sed -i 's/exit 0/iwconfig wlan0 power off\nexit 0/' /etc/rc.local
```

### "exec format error" for a Skill Binary

The skill's binary may not have an ARM64 build:

1. Check if the tool has a pre-built `linux/arm64` release
2. Try building from source (most Go and Rust tools support ARM64)
3. Use Docker with ARM64 support as a fallback

---

## Recommended Model Config

The Orange Pi is the **Gateway only** — AI models run in the cloud via API:

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "anthropic/claude-sonnet-4-20250514",
        "fallbacks": ["openai/gpt-4o-mini"]
      }
    }
  }
}
```

Local LLMs are technically possible on 16GB+ boards via tools like `ollama`, but performance is limited — use cloud APIs for the best experience.

---

## See Also

- [Raspberry Pi guide](/platforms/raspberry-pi) — lower-cost alternative
- [Linux guide](/platforms/linux) — general Linux setup
- [Tailscale](/gateway/tailscale) — remote access
- [Nodes](/nodes) — pair your laptop/phone with the Orange Pi gateway
- [Gateway configuration](/gateway/configuration) — all config options
