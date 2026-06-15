# Bypath

Network gateway that transparently routes LAN traffic through encrypted tunnels. Set your device's DNS and Gateway to the Bypath machine — done.

Iranian IPs go direct (no tunnel). Everything else goes through your proxy server.

[![Latest Release](https://img.shields.io/github/v/release/liberoute/bypath?label=Latest&color=brightgreen&style=flat-square)](https://github.com/liberoute/bypath/releases/latest) [![Changelog](https://img.shields.io/badge/Changelog-blue?style=flat-square)](https://github.com/liberoute/bypath/blob/main/CHANGELOG.md)

## Features

- **Zero-config for clients** — just change DNS/Gateway
- **Country whitelist** — IR traffic bypasses tunnel automatically (sing-box geoip + geosite)
- **Multi-protocol** — VMess, VLESS (Reality + xhttp), Trojan, Shadowsocks, WireGuard, SSH, SOCKS5, HTTP proxy
- **Native TUN mode** — sing-box handles TUN device and DNS natively (no tun2socks/dns2socks needed)
- **ISP DNS poisoning bypass** — DoH (DNS-over-HTTPS) through the tunnel; ISP bogon responses for blocked domains are ignored
- **Engine choice** — sing-box (embedded in full build) or xray, switchable from TUI
- **Subscription support** — add URL, auto-fetch links (direct or via proxy), auto-group
- **Parallel speed test** — test all servers simultaneously, sort by speed, auto-select best
- **Interactive TUI** — tab-based terminal UI (Home / Servers / Subscriptions) with paste support; live-status shows exit IP, country, ISP and is cancellable mid-flight
- **Self-update** — download and install updates from TUI (direct or over Bypath) with progress bar
- **Auto engine fallback** — if sing-box fails with a link, automatically tries xray (and vice versa)
- **Auto-start** — systemd enable/disable from TUI
- **Mixed proxy** — SOCKS5 + HTTP on configurable port (default: 2801)
- **Multi-hop chains** — route through multiple servers (single-process or multi-process)
- **API authentication** — token-based auth for REST API
- **VPN detection bypass** — configurable bypass_domains for direct routing of detection endpoints
- **SNI spoofing** — DPI bypass with configurable fake SNI
- **Home DNS / private TLD support** — route `.home`, `.lan`, `.internal` to your local DNS via `gateway.local_dns`
- **Auto-install** — installer handles all dependencies automatically

## How It Works

```
Your Phone/Laptop
    │ Gateway = Bypath IP
    │ DNS = Bypath IP
    ▼
Bypath (iptables NAT → tun0 managed by sing-box)
    │
    ├── digikala.com (IR) → DIRECT (geoip + geosite whitelist)
    └── google.com → tunnel → exit in Germany/Netherlands/etc
```

In native TUN mode, sing-box owns the `tun0` device and handles all routing internally via `auto_route`. Bypath only adds iptables NAT masquerade and FORWARD rules.

## Pages

- [[Installation]]
- [[Quick Start]]
- [[Usage]]
- [[Configuration]]
- [[Supported Protocols]]
- [[Architecture]]
- [[API Reference]]
- [[Deployment]]
- [[Troubleshooting]]
- [[Build from Source]]
