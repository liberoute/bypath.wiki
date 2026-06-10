# Installation

## One-Liner (Recommended)

```bash
curl -fsSL https://raw.githubusercontent.com/liberoute/bypath/main/install.sh | sudo bash
```

If you're behind a firewall and need a proxy to download:

```bash
curl -fsSL https://raw.githubusercontent.com/liberoute/bypath/main/install.sh | sudo bash -s -- latest lite socks5://your-proxy:port
```

With a specific version:

```bash
curl -fsSL https://raw.githubusercontent.com/liberoute/bypath/main/install.sh | sudo bash -s -- v2.6.3 lite socks5://your-proxy:port
```

Or download and run manually (no `sudo` needed — the installer escalates automatically):

```bash
curl -fsSL -o install.sh https://raw.githubusercontent.com/liberoute/bypath/main/install.sh
chmod +x install.sh
./install.sh
```

## What the Installer Does

1. **Auto-escalates to root** — runs `sudo` automatically if you're not root (v2.6.3+)
2. Detects your OS and architecture automatically
3. Downloads the correct binary from GitHub releases (or uses `BYPATH_LOCAL_BINARY` for a local binary)
4. Creates directory structure (`/opt/bypath/`, `/etc/bypath/`, `/var/log/bypath/`)
5. Writes default config to `/etc/bypath/config.yaml`
6. Downloads geo rule sets (geoip + geosite `.srs` for IR, CN, US, RU, TR, DE, FR, GB, AE)
7. Auto-installs dependencies: sing-box, iptables, iproute2, curl (tun2socks only needed in legacy mode)
8. **Stops conflicting services** — disables `systemd-resolved` and stops `dnsmasq` if active, freeing port 53 (v2.6.3+)
9. Downloads xray geo data (`geoip.dat` / `geosite.dat`) if xray is installed but geo data is missing
10. **Prompts for a server link** to add right away (interactive mode), or uses `BYPATH_INIT_LINK` (non-interactive)
11. Creates a systemd service with `Conflicts=dnsmasq.service` so port 53 is freed automatically on every boot

## Installer Options

| Usage | Description |
|-------|-------------|
| `./install.sh` | Interactive — latest version, asks for variant |
| `./install.sh v2.6.1` | Specific version, lite build |
| `./install.sh v2.6.1 full` | Specific version, full build |
| `./install.sh latest lite socks5://1.2.3.4:1080` | Latest lite, all downloads via proxy |
| `./install.sh v2.6.1 full socks5://1.2.3.4:1080` | Full build via proxy |

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `BYPATH_INSTALL_DIR` | `/opt/bypath` | Override install path |
| `BYPATH_NO_SYSTEMD` | `0` | Set to `1` to skip systemd service creation |
| `BYPATH_INIT_LINK` | _(empty)_ | Server link to add after install (vmess/vless/ss/trojan) |
| `BYPATH_LOCAL_BINARY` | _(empty)_ | Path to a local binary — skips GitHub download |

In interactive mode (TTY), the installer will prompt to paste a server link even without `BYPATH_INIT_LINK`.

## Build Variants

| | Lite | Full |
|---|---|---|
| Binary size | ~9 MB | ~50 MB |
| Engines | External (sing-box must be installed) | sing-box embedded in-process; xray embedded (needs `geoip.dat` for xray engine) |
| Runtime dependencies | sing-box, iptables, iproute2 | iptables, iproute2 only |
| `bypath version` shows | `Variant: lite` + Gateway Helpers section | `Variant: full`, no Gateway Helpers |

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
| xray | Alternative engine (auto-fallback if sing-box fails) |
| dns2socks | DNS through tunnel in legacy mode |
| sshpass | Password-based SSH tunnel auth |

## Supported Architectures

| Architecture | Binary Suffix | Devices |
|---|---|---|
| linux/amd64 | `linux-amd64` | x86_64 servers, mini PCs |
| linux/arm64 | `linux-arm64` | RPi 4+, Orange Pi Zero 3, modern ARM |
| linux/arm (ARMv7) | `linux-arm` | Orange Pi Zero, RPi 2-3, older ARM |
| linux/mipsle | `linux-mipsle` | OpenWrt routers (MIPS) |
| windows/amd64 | `windows-amd64.exe` | Windows (proxy-only mode) |

## Checking Installation

```bash
bypath version
```

Output shows:
- Version and build info
- Detected engines (sing-box, xray, etc.)
- **Gateway Helpers** (lite only): tun2socks and dns2socks status + arch validation
- **Geo Data**: per-country `.srs` file status (✅ both / 🟡 geoip only / ❌ not downloaded)

Example:
```
Bypath v2.6.1
  Variant:    lite
  OS/Arch:    linux/amd64

Engines:
  ✅ sing-box       sing-box version 1.13.12
  ❌ xray           not found

Gateway Helpers:
  ✅ tun2socks      /usr/local/bin/tun2socks
  ❌ dns2socks      not found

Geo Data:
  Rule Sets (.srs) — per country:
  ✅ ir     geoip ✅  geosite ✅
  🟡 us     geoip ✅  geosite ❌
  ❌ cn     not downloaded
```
