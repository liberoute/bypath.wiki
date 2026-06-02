# Installation

## One-Liner (Recommended)

```bash
curl -fsSL https://raw.githubusercontent.com/liberoute/bypath/main/install.sh | sudo bash
```

With a specific version and variant:

```bash
curl -fsSL https://raw.githubusercontent.com/liberoute/bypath/main/install.sh | sudo bash -s -- v2.5.3 full
```

Or download and run manually (required for `curl | bash` to work with interactive prompts):

```bash
curl -fsSL -o install.sh https://raw.githubusercontent.com/liberoute/bypath/main/install.sh
chmod +x install.sh
sudo ./install.sh
```

## What the Installer Does

- Detects your OS and architecture automatically
- Downloads the correct binary (lite or full) from GitHub releases
- Auto-installs dependencies: sing-box, iptables, iproute2, curl
- In legacy mode only: also installs tun2socks and dns2socks
- Installs to `/opt/bypath/` with proper directory structure
- Downloads `geoip-ir.srs` for Iran IP whitelist
- Optionally creates a systemd service

## Installer Options

| Usage | Description |
|-------|-------------|
| `./install.sh` | Interactive — latest version, asks for variant |
| `./install.sh v2.5.3` | Specific version, lite build |
| `./install.sh v2.5.3 full` | Specific version, full build |
| `./install.sh latest full` | Latest version, full build |

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `BYPATH_INSTALL_DIR` | `/opt/bypath` | Override install path |
| `BYPATH_NO_SYSTEMD` | `0` | Set to `1` to skip systemd service creation |

## Build Variants

| | Lite | Full |
|---|---|---|
| Binary size | ~12 MB | ~50 MB |
| Engines | External (sing-box must be installed) | Embedded (inside binary) |
| Runtime dependencies | sing-box (required) | None |
| Build | `make lite` | `make full` (with `-tags full`) |

## Requirements

### Required for All Modes

| Dependency | Version | Why |
|---|---|---|
| Linux (arm/arm64/amd64/mipsle) | — | OS |
| Root | — | iptables, TUN device, port 53 |
| sing-box | ≥1.12 (≥1.13 recommended) | Tunnel engine + native TUN |
| iptables + iproute2 | — | Routing (gateway mode) |
| curl | — | Bench + health check + update |

### Only Required in Legacy Mode (`native_tun: false`)

| Dependency | Why |
|---|---|
| tun2socks | TUN → SOCKS5 bridge |
| dns2socks or dnsmasq | DNS through tunnel |

In the default native TUN mode, sing-box handles everything — no tun2socks or dns2socks needed.

### Optional

| Dependency | Why |
|---|---|
| xray | Alternative engine (some protocols/configs) |
| sshpass | Password-based SSH tunnel auth |

## Manual Installation (Debian/Armbian)

```bash
# 1. Install system dependencies
apt update
apt install -y iptables iproute2 curl

# 2. Install sing-box (≥1.12 required)
bash -c "$(curl -fsSL https://sing-box.app/deb-install.sh)"
# Verify version
sing-box version

# 3. Download bypath
mkdir -p /opt/bypath
wget https://github.com/liberoute/bypath/releases/latest/download/bypath-lite-linux-armv7 -O /opt/bypath/bypath
chmod +x /opt/bypath/bypath

# 4. Create directories
mkdir -p /opt/bypath/{configs,data/profiles,data/tmp,data/geo,engines}

# 5. Create minimal config
cat > /opt/bypath/configs/default.yaml << 'EOF'
server:
  api_port: 8080
  dns_port: 53

gateway:
  enabled: true
  native_tun: true
  interface: ""

whitelist:
  countries: ["ir"]
  update_interval: "24h"
EOF

# 6. (Optional) Install tun2socks for legacy mode fallback
wget https://github.com/xjasonlyu/tun2socks/releases/latest/download/tun2socks-linux-armv7 -O /usr/local/bin/tun2socks
chmod +x /usr/local/bin/tun2socks
```

## Supported Architectures

| Architecture | Binary Suffix | Devices |
|---|---|---|
| linux/amd64 | `linux-amd64` | x86_64 servers, mini PCs |
| linux/arm64 | `linux-arm64` | RPi 4+, Orange Pi Zero 3, modern ARM |
| linux/arm (ARMv7) | `linux-armv7` | Orange Pi Zero, RPi 2-3, older ARM |
| linux/mipsle | `linux-mipsle` | OpenWrt routers (MIPS) |
| windows/amd64 | `windows-amd64.exe` | Windows (proxy-only mode) |
