# Usage

## Interactive TUI

```bash
bypath
```

Tab-based interface with three pages:

- **Home** — Start/Stop/Restart gateway, auto-start toggle, engine selector, self-update, add subscription/server, change port, status, exit
- **Servers** — Browse groups (0-9), select server, ping, full bench, sort results, delete server/group
- **Subscriptions** — Update (direct or via proxy), rename, delete subscriptions

### TUI Keyboard Shortcuts

| Key | Context | Action |
|-----|---------|--------|
| `tab` / `←→` | Global | Switch tabs |
| `↑↓` / `jk` | Global | Navigate |
| `enter` | Global | Select/confirm |
| `q` | Global | Quit |
| `0-9` | Servers | Switch group |
| `p` | Servers | Ping all |
| `s` | Servers | Full speed test |
| `t` | Servers | Test single |
| `f` | Servers (bench) | Toggle sort (fastest/slowest) |
| `d` | Servers | Delete server |
| `x` | Servers | Delete group |
| `n` | Servers | New group |
| `u` | Subscriptions | Update all (direct) |
| `p` | Subscriptions | Update all (via proxy) |
| `o` | Subscriptions | Update single (via proxy) |
| `a` | Subscriptions | Add subscription |
| `d` | Subscriptions | Delete subscription |
| `r` | Subscriptions | Rename group |

### Self-Update (TUI)

From the Home tab, select "Update Bypath". The TUI will:
1. Check for new version
2. Ask: **Direct** or **Over Bypath** (via local SOCKS5)
3. Show download progress bar
4. On completion, auto-restart into the new version

If the item is highlighted in yellow, an update is available.

## CLI Commands

### Gateway

```bash
bypath run                        # Start gateway
bypath run -c /path/to/config     # Custom config path
bypath stop                       # Stop gateway
```

### Server Management

```bash
bypath add <uri>                  # Add link (vmess/vless/ss/trojan/ssh/socks5/http)
bypath list                       # Show all groups and servers
bypath list -g <group>            # Show specific group
bypath select <name|number>       # Select active server
bypath select <number> -g <group> # Select from specific group
```

### Speed Test

```bash
bypath bench                      # Test first group
bypath bench -g <group>           # Test specific group
bypath bench --auto               # Test + auto-select best
bypath bench -g <group> --auto    # Test group + auto-select
```

Speed test always uses sing-box regardless of `engines.preferred`. Results include ping and relay speed; HTTPS capability is detected and marked as `[CDN]` or `[HTTPS✗]`.

### Subscriptions

```bash
bypath sub add <url>              # Add subscription (auto-creates group from URL domain)
bypath sub add -g <name> <url>    # Add to specific group
bypath sub update                 # Update ALL groups with subscriptions
bypath sub update -g <group>      # Update specific group
bypath sub list                   # Show subscription URLs
bypath sub remove <index>         # Remove subscription by index
```

Subscription fetch respects `ALL_PROXY`/`HTTPS_PROXY` environment variables for routing through a proxy.

### Chains (Multi-Hop)

```bash
bypath chain add <name> <hop1> [hop2...]    # Add multi-hop chain
bypath chain add <name> <h1> <h2> --auto-start  # Auto-start on gateway startup
bypath chain remove <name>                  # Remove chain
bypath chain list                           # List chains and status
```

### Other

```bash
bypath engines                    # Show available engines
bypath update                     # Check for updates (or download+install)
bypath version                    # Show version info
```

## File Paths

Bypath auto-detects its installation mode:

| | Local (`./bypath`) | Installed (system) |
|---|---|---|
| Config | `configs/default.yaml` | `/etc/bypath/config.yaml` |
| Profiles | `./data/profiles/` | `/var/lib/bypath/profiles/` |
| Temp | `./data/tmp/` | `/var/lib/bypath/tmp/` |
| Geo data | `./data/geo/` | `/var/lib/bypath/geo/` |
| Engines | `./engines/` | `/opt/bypath/engines/` |
| Logs | stdout | `/var/log/bypath/error.log` |

**Detection logic:** if binary is in `/opt/bypath/`, `/usr/local/bin/`, or `/usr/bin/`, or `/etc/bypath/config.yaml` exists → installed mode.

## Proxy-Only Mode

Bypath on Windows or when gateway mode is disabled only runs as a SOCKS5/HTTP proxy:

```bash
# Disable gateway in config:
gateway:
  enabled: false
```

Proxy available at `<bypath-ip>:2801` (SOCKS5 + HTTP mixed).
