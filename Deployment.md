# Deployment

## What is Bypath?

Bypath is a gateway that runs on an SBC (Orange Pi, Raspberry Pi) or any Linux machine. Clients set their DNS and Gateway to this device's IP and their traffic goes through the tunnel. Iranian IPs (or any other country) go direct.

In the default **native TUN mode**, sing-box manages the TUN device and DNS internally — no tun2socks or dns2socks needed. Bypath only sets iptables NAT masquerade and FORWARD rules.

## Running as a Systemd Service

```bash
cat > /etc/systemd/system/bypath.service << 'EOF'
[Unit]
Description=Bypath Gateway
After=network-online.target
Wants=network-online.target
StartLimitIntervalSec=0

[Service]
Type=simple
WorkingDirectory=/opt/bypath
ExecStart=/opt/bypath/bypath run
ExecStop=/opt/bypath/bypath stop
Restart=on-failure
RestartSec=5
PrivateTmp=false

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable bypath
systemctl start bypath
```

Check status:
```bash
systemctl status bypath
journalctl -u bypath -f
```

## Docker

```bash
cd /opt/bypath
docker-compose up -d
```

`docker-compose.yml`:
```yaml
services:
  bypath:
    build: .
    network_mode: host
    cap_add:
      - NET_ADMIN
      - NET_RAW
    sysctls:
      - net.ipv4.ip_forward=1
    volumes:
      - ./configs:/app/configs
      - ./data:/app/data
    restart: unless-stopped
```

> **Note:** `network_mode: host` is required because Bypath needs access to the host's network interfaces, iptables, and TUN device.

## Environment Requirements

- Bypath must run as **root** (needs iptables, TUN device, port 53)
- Working directory should be the install directory (`/opt/bypath/`) so relative paths work
- `net.ipv4.ip_forward=1` must be enabled:
  ```bash
  echo 'net.ipv4.ip_forward=1' >> /etc/sysctl.conf
  sysctl -p
  ```
- sing-box ≥1.12 must be installed (≥1.13 recommended)
- In native TUN mode (default): no tun2socks or dns2socks needed
- In legacy mode (`native_tun: false`): tun2socks and dns2socks must be installed

## Routing (Iran Direct)

Bypath uses sing-box local geoip/geosite rule sets. Traffic to Iranian IPs (and domains) goes direct. Configured via rule-based routing:

```yaml
routing:
  rules:
    - match: geoip:ir
      outbound: direct
    - match: geosite:ir
      outbound: direct
    - match: default
      outbound: proxy
```

Geo rule set files (`.srs`) are auto-downloaded at startup and cached in `/etc/bypath/geo/` (installed) or `./data/geo/` (local).

## Network Topology

Typical setup:

```
Internet
    │
    ▼
[Router] (192.168.1.1)
    │
    ├── [Bypath] (192.168.1.100) ← Gateway + DNS for all clients
    ├── [Phone]  (192.168.1.101) GW=192.168.1.100, DNS=192.168.1.100
    ├── [Laptop] (192.168.1.102) GW=192.168.1.100, DNS=192.168.1.100
    └── [TV]     (192.168.1.103) GW=192.168.1.100, DNS=192.168.1.100
```

### Via Router DHCP

If your router supports custom DHCP options, set:
- DHCP Gateway option to Bypath machine IP
- DHCP DNS option to Bypath machine IP

All devices on the network will automatically use the tunnel without any manual configuration.

## Recommended Hardware

| Device | CPU | RAM | Notes |
|--------|-----|-----|-------|
| Orange Pi Zero 3 | ARM64 | 1GB+ | Best value, tested |
| Orange Pi Zero | ARMv7 | 512MB | Tested (primary dev target) |
| Raspberry Pi 4 | ARM64 | 2GB+ | Well supported |
| Any x86 mini PC | AMD64 | 1GB+ | Overkill but works |
| Old laptop | AMD64 | 2GB+ | Free option |

Bypath uses ~30-50MB RAM at idle (native TUN mode). Any device with Ethernet and Linux support works.

## VPN Detection Bypass

If you need IP detection services to return your real IP (not the tunnel exit), add them as direct rules:

```yaml
routing:
  rules:
    - match: geoip:ir
      outbound: direct
    - match: geosite:ir
      outbound: direct
    - match: domain_suffix:cloudflare.com
      outbound: direct
    - match: domain_suffix:ip-api.com
      outbound: direct
    - match: domain_suffix:ipinfo.io
      outbound: direct
    - match: default
      outbound: proxy
```

These domains will route direct, so they see your real ISP IP. The gateway's own status display uses `icanhazip.com` to show your exit IP.
