# Architecture

## Overview

Bypath is a network gateway that transparently routes LAN traffic through encrypted tunnels. Clients set their DNS and Gateway to the Bypath machine — all traffic is then either tunneled or sent direct based on country whitelist (geoip + geosite).

## Traffic Flow — Native TUN Mode (Default)

```
Client (192.168.1.x)
    │ DNS = Bypath IP, GW = Bypath IP
    ▼
Bypath iptables (POSTROUTING NAT + FORWARD)
    │ allows LAN ↔ tun0 traffic
    ▼
tun0 (managed by sing-box auto_route)
    │
    ▼
sing-box (TUN inbound + route rules)
    ├─ geoip IR → direct
    ├─ geosite IR → direct
    ├─ bypass_domains → direct
    ├─ ip_is_private → direct
    └─ everything else → proxy outbound → remote server
         │
         ▼
     Internet (exit IP = remote server)
```

DNS is handled by a separate `direct` inbound that redirects port 53 to 1.1.1.1 — no dns2socks needed.

## Traffic Flow — Legacy Mode (`native_tun: false`)

```
Client (192.168.1.x)
    │ DNS = Bypath IP, GW = Bypath IP
    ▼
Bypath iptables PREROUTING
    │ fwmark 0x1 on LAN traffic not destined to LAN
    ▼
ip rule: fwmark 0x1 → table 100
    │ table 100: default via tun0
    ▼
tun0 (TUN device via tun2socks)
    │
    ▼
tun2socks → socks5://127.0.0.1:2801
    │
    ▼
sing-box Mixed inbound (:2801)
    ├─ geoip IR → direct
    └─ everything else → proxy outbound → remote server
```

DNS in legacy mode is handled by `dns2socks` (port 53 → SOCKS5 → 1.1.1.1) or `dnsmasq` fallback.

## Component Diagram

```
┌──────────────────────────────────────────────────────────────┐
│                          Bypath                               │
│                                                               │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────────┐  │
│  │   REST   │  │  Config  │  │ Profile  │  │  Engine    │  │
│  │   API    │  │  (YAML)  │  │ Manager  │  │  Manager   │  │
│  │  :8080   │  │          │  │  (JSON)  │  │ (sing-box/ │  │
│  └────┬─────┘  └──────────┘  └──────────┘  │   xray)    │  │
│       │                                      └─────┬──────┘  │
│       │                                            │          │
│       └────────────────────────┬───────────────────┘          │
│                                │                               │
│                       ┌────────┴─────────┐                    │
│                       │     Gateway       │                    │
│                       │  Orchestrator     │                    │
│                       └────────┬─────────┘                    │
│                                │                               │
│              ┌─────────────────┼──────────────────┐           │
│              │                 │                  │           │
│     ┌────────┴──────┐  ┌───────┴───────┐  ┌──────┴──────┐   │
│     │  sing-box     │  │  tun2socks    │  │  dns2socks  │   │
│     │ (native TUN   │  │ (legacy mode) │  │ (legacy     │   │
│     │  or mixed)    │  │  tun0→:2801   │  │  mode only) │   │
│     └───────────────┘  └───────────────┘  └─────────────┘   │
└──────────────────────────────────────────────────────────────┘
```

## Components

### Gateway (`internal/gateway/`)

Main orchestrator. On `Start()`:
1. Detects network (interface, IP, gateway)
2. Gets active link from `profile.Manager`
3. Starts tunnel engine with auto-fallback (tries active link, then other links in group)
4. **Native TUN mode** (default): waits for `tun0` to appear, then configures iptables NAT+FORWARD
5. **Legacy mode** (fallback): starts dns2socks, starts tun2socks, configures full policy routing (fwmark + table 100)
6. Auto-starts chains with `auto_start: true`

`verifyConnection()` checks if the SOCKS proxy works by connecting to `1.1.1.1:80` with `Host: cp.cloudflare.com` (IP used directly to avoid DNS dependency). In native TUN mode, uses `--interface localIP` to bypass sing-box `auto_route` which would otherwise intercept the loopback curl call.

### Engine Manager (`internal/engine/`)

Detects engines on PATH or downloads them. On download, extracts binary from zip/tar.gz archive and verifies it exists. Engine selection via `resolveEngine(protocol)`:
- VMess/VLESS/Trojan/Shadowsocks: user `PreferredEngine` or sing-box
- WireGuard: wireguard-go
- SSH: ssh (native client)
- Default: sing-box

**Per-link engine fallback**: if primary engine fails or has no connectivity, automatically tries the alternative (sing-box ↔ xray). This handles cases where sing-box rejects a config (e.g. unsupported transport type) but xray accepts it.

### Config Generator (`internal/tunnel/configgen.go`)

Converts a `Link` struct into sing-box or xray JSON config.

**sing-box (gateway mode)**:
- Inbounds: `tun` (auto_route, stack=system, address=10.0.0.1/30) + `direct` DNS inbound (:53) + `mixed` (:2801)
- Outbound: protocol-specific
- Route: sniff → resolve → bypass_domains → ip_is_private → geosite-ir → geoip-ir → final:proxy
- Rule sets: local binary .srs files (only referenced if file exists on disk)
- DNS: split (tunnel + direct), geosite countries → dns-direct

**xray**:
- Inbound: socks with sniffing (routeOnly)
- DNS: `{"servers": ["localhost"], "queryStrategy": "UseIPv4"}`
- Routing: RFC1918 explicit ranges → direct, bypass_domains → direct (NOT `geoip:private` — unavailable in standalone xray)
- domainStrategy: AsIs (never resolve locally — avoids ISP DNS poisoning routing domains to fake private IPs)

### Chain Manager (`internal/tunnel/chain.go`)

Two strategies auto-resolved at startup:
- **Single-process**: all hops use sing-box-compatible protocols → one sing-box instance with `detour`-linked outbounds, listens on port 10800
- **Multi-process**: any hop uses SSH or non-sing-box engine → separate processes, each on `10800+i`, connected via `ChainProxy`

XTLS `flow` field is stripped from non-first hops (incompatible with sing-box detour).

### Profile Manager (`internal/profile/`)

- CRUD for links, groups, subscriptions
- Persists as JSON files in `data/profiles/`
- Subscription fetch (base64 decode, parse URIs), respects `ALL_PROXY`/`HTTPS_PROXY`
- Active link: stored in `.active` file (`group\nremark`), always `TrimSpace` on load
- CDN detection (`MarkCDNDetected`) applied at load time

### TUI (`internal/tui/`)

Interactive terminal UI (bubbletea), three tabs:
- **Home**: start/stop/restart gateway, auto-start toggle, engine selector, self-update (Direct/Over Bypath), add sub/server, change port, status, exit
- **Servers**: browse groups (0-9), select server, ping, bench, sort (f to toggle), delete server/group, new group
- **Subscriptions**: view, update (direct or via proxy), rename, delete

Bench always uses sing-box regardless of engine preference. Bench results sorted fastest-first by default.

### REST API (`internal/api/`)

HTTP API on :8080 with optional token auth (`Authorization: Bearer <token>` or `X-API-Key: <token>`).
See [[API Reference]].

## Build Variants

| Variant | Build | Engines | Size | External Deps |
|---------|-------|---------|------|---------------|
| Lite | `go build ./cmd/bypath/` | External binaries | ~12 MB | sing-box, iptables, iproute2 |
| Full | `go build -tags full ./cmd/bypath/` | Embedded | ~50 MB | none (planned) |

In native TUN mode (default), tun2socks and dns2socks are **not required**. Only needed in legacy mode.

## Directory Structure (Installed)

```
/opt/bypath/
├── bypath                  # binary
└── engines/                # downloaded engine binaries (if any)

/etc/bypath/
├── config.yaml             # main config
├── profiles/
│   ├── default.json        # links + subscriptions
│   └── .active             # "group\nremark" of active link
└── geo/
    ├── geoip-ir.srs        # binary geoip rule set (Iran)
    ├── geosite-ir.srs      # binary geosite rule set (Iran)
    ├── geoip-cn.srs        # other countries (downloaded by install.sh)
    └── ...

/var/log/bypath/
├── error.log               # runtime log (stderr)
└── access.log              # stdout

/tmp/bypath-{pid}/          # generated at runtime (per-process)
├── singbox-config.json
└── xray-config.json
```
