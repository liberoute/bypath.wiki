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

whitelist:
  countries: ["ir"]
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
  native_tun: true        # use sing-box native TUN inbound (no tun2socks/dns2socks)
  interface: ""           # auto-detect (end0, eth0, etc.)
  dns_upstream:
    - "1.1.1.1"
    - "8.8.8.8"

engines:
  directory: "./engines"
  prefer_system: true     # use sing-box from PATH first
  preferred: ""           # "sing-box" or "xray" (empty = auto)

whitelist:
  countries: ["ir"]       # country codes to bypass tunnel (geoip)
  # geosite_countries: ["ir"]    # domain-based whitelist (uses geosite rule_set)
  # geosite_url: ""              # custom geosite download URL (empty = SagerNet GitHub)
  bypass_domains:               # domains always routed direct (no tunnel)
    - "ir"                        # all .ir TLD — Iranian sites route direct
    - "cloudflare.com"
    - "ip-api.com"
  update_interval: "24h"

isolation:
  enabled: false          # network namespace isolation (advanced)

sni_spoof:
  enabled: false
  sni: "digikala.com"     # Fake SNI (Iranian domain to look like local traffic)

# Tunnel chain — multi-hop routing
# Traffic flows: client → hop1 → hop2 → ... → internet
chains:
  - name: "default"
    hops:
      - profile: "my-server"
    # auto_start: false   # start this chain automatically on gateway startup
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

**native_tun = true (default)**: sing-box manages the TUN device and DNS. No tun2socks or dns2socks needed. Falls back to legacy mode automatically if TUN setup fails.

**native_tun = false**: legacy mode uses tun2socks for TUN device + dns2socks for DNS. Requires these binaries to be installed.

### `engines`

| Key | Default | Description |
|-----|---------|-------------|
| `directory` | `./engines` | Where to store downloaded binaries |
| `prefer_system` | `true` | Prefer system PATH over local directory |
| `preferred` | `""` | Force engine: `"sing-box"` or `"xray"` (empty = auto per protocol) |

### `whitelist`

| Key | Default | Description |
|-----|---------|-------------|
| `countries` | `["ir"]` | ISO country codes for geoip-based bypass |
| `geosite_countries` | `[]` | Country codes for domain-based bypass (geosite rule_set) |
| `geosite_url` | SagerNet GitHub | Custom URL template for geosite .srs downloads |
| `bypass_domains` | `["ir", "cloudflare.com", ...]` | Domains/TLDs always routed direct (no geoip.dat needed) |
| `update_interval` | `24h` | How often to refresh geoip/geosite rule sets |

Whitelist is implemented inside sing-box using local `rule_set` files (.srs format). No ipset or iptables match-set needed.

`bypass_domains` supports exact domains (`"cloudflare.com"`) and TLD suffix matching (`"ir"` matches all `.ir` domains). The default config includes `"ir"` so Iranian sites (e.g. `login.samandehi.ir`) route direct and don't get 403 from the foreign exit IP. Add IP-detection services here if you want them to show your real IP.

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
