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

DNS is handled by a separate `direct` inbound that redirects port 53. Domain resolution for proxy-bound traffic uses DoH (DNS-over-HTTPS) through the tunnel (`dns-tunnel`), bypassing ISP DNS poisoning. Iranian domains are resolved via `dns-direct` (local DNS). No dns2socks needed.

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
1. **`cleanupPreviousRun()`** — kills bypath's own tracked child processes (from `/var/run/bypath.children`), flushes iptables/routing tables, restores `/etc/resolv.conf` from backup. Makes the gateway self-healing after crash or `kill -9`.
2. Detects network (interface, IP, gateway)
3. Gets active link from `profile.Manager`
4. Pre-pins server hostname to `/etc/hosts` (bypasses resolv.conf, rejects bogon IPs)
5. Starts tunnel engine with auto-fallback (tries active link, then other links in group; tries xray if sing-box fails)
6. **Native TUN mode** (default): waits for `tun0` to appear, then configures iptables NAT+FORWARD + DNS intercept
7. **Legacy mode**: starts dns2socks, starts tun2socks, configures full policy routing (fwmark + table 100) + DNS intercept
8. **`setupDNSIntercept()`** — iptables PREROUTING REDIRECT `:53 → dns_port` so DHCP-assigned DNS is ignored; LAN clients need no manual DNS change
9. Auto-starts chains with `auto_start: true`

`verifyConnection()` checks if the SOCKS proxy works by probing `gstatic.com`, `msftconnecttest.com`, and `captive.apple.com` (not `cp.cloudflare.com` — CDN-fronted VLESS proxies always answer that check from the Cloudflare edge, giving a false positive). In native TUN mode, uses `--interface localIP` to bypass sing-box `auto_route`.

### Engine Manager (`internal/engine/`)

Detects engines on PATH or downloads them. On download, extracts binary from zip/tar.gz archive and verifies it exists.

**FallbackController** (`internal/engine/fallback.go`) handles engine startup with automatic fallback:
- Takes a pre-configured `ConfigGenerator` (via `ConfigGeneratorIface` to avoid import cycle)
- Iterates `engines.fallback.order` (default: sing-box → xray)
- For each engine: calls `configGen.Generate(eng, link)`, starts process, polls SOCKS port until ready or timeout
- Logs ❌ failure, 🔄 fallback, ✅ success
- Returns `FallbackResult` with `EngineName`, `WasFallback`, `Attempts`
- If `fallback.enabled = false`, only tries the first engine in order

`gateway.startEngine()` creates a `FallbackController`, calls `StartWithFallback()`, and stores the result in `gw.activeEngine`. The active engine name is exposed via `GetActiveEngine()` and in the `/api/v1/status` response.

### Config Generator (`internal/tunnel/configgen.go`)

Converts a `Link` struct into sing-box or xray JSON config. Key fields:
- `RoutingRules []RoutingRule` — new rule-based routing (overrides whitelist when set)
- `ExternalOutbounds map[string]string` — upstream proxy servers by name
- `PinnedHosts map[string]string` — pre-resolved hostnames (bypasses ISP DNS poisoning)

**sing-box (gateway mode)**:
- Inbounds: `tun` (auto_route, stack=system, address=10.0.0.1/30) + `direct` DNS inbound (:53) + `mixed` (:2801)
- Route: sniff → resolve → rule-based routing (geoip/geosite/domain/ip_cidr/default matchers)
- Rule sets: local binary .srs files (only referenced if file exists on disk)
- DNS: split (tunnel + direct)

**xray**:
- Inbound: socks with sniffing (routeOnly)
- DNS: DoH via proxy (`https://1.1.1.1/dns-query`) — plain UDP fails through TCP-only transports
- Routing: RFC1918 ranges + bypass_domains → direct; `geoip:ir` with `domainStrategy: IPIfNonMatch`
- `xrayGeositeAvailable()` guards geosite:ir rule against missing geosite.dat (would crash xray)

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
| Full | `go build -tags full ./cmd/bypath/` | sing-box embedded in-process; xray embedded | ~50 MB | iptables, iproute2 |

In native TUN mode (default), tun2socks and dns2socks are **not required**. Only needed in legacy mode.

### Embedded sing-box (Full Build)

In the full build, sing-box runs in-process via `embeddedSingBox` in `internal/engine/embedded.go`. A critical detail: sing-box's `DNSServerOptions` uses a context-aware JSON unmarshaler (`UnmarshalJSONContext`) to populate its internal `Options any` field, which has a `json:"-"` tag and is invisible to `encoding/json`. If standard `json.Unmarshal` is used, `Options` stays `nil`, the DNS server address resolves to `""`, and sing-box fails with `"initialize DNS server[0]: invalid server address: :53"`. The fix: create `include.Context(ctx)` **before** unmarshaling and call `singJSON.UnmarshalContext(ctx, data, &opts)` instead of `json.Unmarshal`.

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
