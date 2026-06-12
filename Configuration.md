# Configuration

Config file location:
- Local mode: `configs/default.yaml`
- Installed mode: `/etc/bypath/config.yaml`

Auto-created on first run if missing.

## Minimal Config

```yaml
server:
  api_port: 8080
  dns_port: 53

gateway:
  enabled: true
  interface: ""

routing:
  rules:
    - match: geoip:ir
      outbound: direct
    - match: default
      outbound: proxy
```

That's it. Everything else has sane defaults.

## Full Example

```yaml
server:
  listen: "0.0.0.0"
  api_port: 8080
  dns_port: 53
  socks_port: 2801        # SOCKS5/HTTP mixed proxy port
  api_token: ""           # API auth token (empty = no auth)

gateway:
  enabled: true
  native_tun: true        # sing-box native TUN inbound (no tun2socks/dns2socks)
  interface: ""           # auto-detect (end0, eth0, etc.)
  dns_upstream:
    - "1.1.1.1"
    - "8.8.8.8"
  # Home / private TLD DNS — route .home, .lan, etc. directly to your local DNS server
  # local_dns:
  #   - server: "192.168.1.1"
  #     domains: ["home", "lan"]

engines:
  directory: "./engines"
  prefer_system: true     # use sing-box from PATH first
  preferred: ""           # "sing-box" or "xray" (empty = auto)
  fallback:
    enabled: true         # try next engine if primary fails
    timeout: "10s"        # per-engine startup timeout
    order:
      - sing-box
      - xray

# Rule-based routing — map traffic to direct or proxy outbounds.
# Replaces the legacy `whitelist` config. When `rules` is non-empty,
# whitelist config is ignored entirely.
routing:
  rules:
    - match: domain_suffix:cloudflare.com
      outbound: direct
    - match: domain_suffix:ip-api.com
      outbound: direct
    - match: geoip:ir
      outbound: direct
    - match: geosite:ir
      outbound: direct
    - match: default
      outbound: proxy
  # External proxy servers not managed by bypath profiles:
  # external_outbounds:
  #   lray-proxy: socks5://172.20.100.12:8088

# Legacy whitelist config (deprecated — use routing.rules above)
# whitelist:
#   countries: ["ir"]
#   bypass_domains: ["ir", "cloudflare.com"]
#   update_interval: "24h"

isolation:
  enabled: false

sni_spoof:
  enabled: false
  sni: "digikala.com"

# Tunnel chain — multi-hop routing
chains:
  - name: "default"
    hops:
      - profile: "my-server"
    # auto_start: false
```

## Section Reference

### `server`

| Key | Default | Description |
|-----|---------|-------------|
| `listen` | `0.0.0.0` | Bind address |
| `api_port` | `8080` | REST API port |
| `dns_port` | `53` | DNS proxy port |
| `socks_port` | `2801` | SOCKS5/HTTP mixed proxy port |
| `api_token` | `""` | API auth token (empty = no auth) |

### `gateway`

| Key | Default | Description |
|-----|---------|-------------|
| `enabled` | `true` | Gateway mode (TUN + routing). `false` = proxy-only mode |
| `native_tun` | `true` | Use sing-box native TUN inbound. `false` = legacy tun2socks mode |
| `interface` | `""` | Network interface. Empty = auto-detect |
| `dns_upstream` | `["1.1.1.1","8.8.8.8"]` | Upstream DNS (used in sing-box DNS config) |
| `local_dns` | `[]` | Per-domain DNS entries for private TLDs (see below) |

#### `gateway.local_dns` — Home DNS / Private TLD Support

Route private domain suffixes (e.g. `.home`, `.lan`, `.internal`) to a local DNS server instead of the tunnel. Both DNS resolution and traffic routing for matched domains go direct — the tunnel is never used.

```yaml
gateway:
  local_dns:
    - server: "192.168.1.1"      # IP of your home/local DNS server
      domains: ["home", "lan"]   # domain suffixes without leading dot
    - server: "10.0.0.1"
      domains: ["corp", "internal"]
```

Each entry under `local_dns`:

| Key | Description |
|-----|-------------|
| `server` | IP address of the local DNS server |
| `domains` | List of domain suffixes to route to this server (no leading dot) |

**When `local_dns` is configured**, bypath automatically switches the DNS layer to the built-in forwarder (bypassing `dns2socks`) so per-domain routing is possible. Matched suffixes are resolved via plain UDP directly to the specified server; all other queries still go through DoH-over-proxy to avoid ISP poisoning.

**native_tun = true (default)**: sing-box manages the TUN device and DNS. No tun2socks or dns2socks needed. Falls back to legacy mode automatically if TUN setup fails.

**native_tun = false**: legacy mode uses tun2socks for TUN device + dns2socks for DNS. Requires these binaries to be installed.

### `engines`

| Key | Default | Description |
|-----|---------|-------------|
| `directory` | `./engines` | Where to store downloaded binaries |
| `prefer_system` | `true` | Prefer system PATH over local directory |
| `preferred` | `""` | Force engine: `"sing-box"` or `"xray"` (empty = auto per protocol) |
| `fallback.enabled` | `true` | Try next engine in `order` if primary fails |
| `fallback.timeout` | `"10s"` | Per-engine startup timeout |
| `fallback.order` | `[sing-box, xray]` | Engine attempt order |

### `routing`

Rule-based routing replaces the legacy `whitelist` config. When `routing.rules` is non-empty, `whitelist` is ignored.

| Matcher | Example | Description |
|---------|---------|-------------|
| `geoip:<cc>` | `geoip:ir` | IP in country (geoip .srs rule set) |
| `geosite:<tag>` | `geosite:ir` | Domain in category (geosite .srs rule set) |
| `domain:<exact>` | `domain:example.com` | Exact domain match |
| `domain_suffix:<suffix>` | `domain_suffix:cloudflare.com` | Domain suffix match |
| `ip_cidr:<cidr>` | `ip_cidr:192.168.0.0/16` | IP range |
| `default` | — | Catch-all rule |

Outbounds: `direct`, `proxy`, or any name defined in `routing.external_outbounds`.

`external_outbounds` defines upstream proxy servers not managed by bypath:

```yaml
routing:
  external_outbounds:
    lray-proxy: socks5://172.20.100.12:8088
```

### `whitelist` (deprecated)

Use `routing.rules` instead. Still works but shows a deprecation warning at startup. `bypass_domains` supports exact domains and TLD suffix matching (`"ir"` matches all `.ir` domains).

| Key | Default | Description |
|-----|---------|-------------|
| `countries` | — | ISO country codes for geoip-based bypass |
| `geosite_countries` | `[]` | Country codes for domain-based bypass (geosite rule_set) |
| `bypass_domains` | `[]` | Domains/TLDs always routed direct |
| `update_interval` | `24h` | How often to refresh rule sets |

### `isolation`

| Key | Default | Description |
|-----|---------|-------------|
| `enabled` | `false` | Run engine in separate network namespace |

### `sni_spoof`

| Key | Default | Description |
|-----|---------|-------------|
| `enabled` | `false` | Enable SNI spoofing |
| `sni` | `""` | SNI value to inject (e.g. `"digikala.com"`) |
| `mode` | `""` | `"replace"` or `"fragment"` |

### `chains`

Each chain defines an ordered sequence of proxy hops.

| Key | Default | Description |
|-----|---------|-------------|
| `name` | — | Chain identifier |
| `hops` | — | List of hop configs |
| `auto_start` | `false` | Start chain automatically when gateway starts |

Each hop:

| Key | Default | Description |
|-----|---------|-------------|
| `profile` | — | Remark name of the link to use for this hop |
| `engine` | `""` | Force engine for this hop (empty = auto) |
| `isolate` | `false` | Run hop in network namespace |

**Chain strategy** is auto-selected:
- All hops use sing-box-compatible protocols → **single-process** (one sing-box with detour-linked outbounds, port 10800)
- Any hop uses SSH or non-sing-box engine → **multi-process** (separate processes on 10800, 10801, ...)

## Profile JSON Format

`data/profiles/default.json`:

```json
{
  "name": "default",
  "type": "subscription",
  "links": [
    {
      "remark": "my-server",
      "protocol": "vless",
      "address": "1.2.3.4",
      "port": 443,
      "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "security": "reality",
      "sni": "example.com",
      "reality_pbk": "server-public-key",
      "reality_sid": "short-id",
      "fingerprint": "chrome"
    }
  ],
  "subscriptions": [
    "https://example.com/sub/abc123"
  ]
}
```

Active link is stored separately in `data/profiles/.active`:
```
my-group
my-server
```
