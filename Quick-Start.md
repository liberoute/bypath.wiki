# Quick Start

After [[Installation]], get up and running in 3 commands:

```bash
# Add your subscription (use https_proxy if sub URL needs proxy)
https_proxy=socks5://your-proxy:port bypath sub add "https://your-subscription-url"

# Fetch links from subscription
bypath sub update

# Select a server and start
bypath select 1
bypath run
```

Then on your phone/laptop: set **Gateway** and **DNS** to the Bypath machine's IP.

That's it. Iranian IPs go direct, everything else tunnels.

## Client Setup

After `bypath run`, configure each device on your network:

| Setting | Value |
|---------|-------|
| Gateway | IP of Bypath machine (e.g. `192.168.1.100`) |
| DNS | IP of Bypath machine (e.g. `192.168.1.100`) |

### Via Router DHCP

Change your router's default DHCP Gateway and DNS to the Bypath machine's IP. All devices on the network will automatically use the tunnel.

## Proxy-Only Mode

If you don't want gateway mode (no iptables/TUN), use Bypath as a regular SOCKS5 proxy:

- **SOCKS5 + HTTP (mixed)**: `<bypath-ip>:2801` (configurable via `server.socks_port`)

Set this in your browser or app's proxy settings. Works on Windows too.

> **Note:** When using SOCKS5 proxy mode, use `socks5://` (not `socks5h://`) so your client resolves DNS locally. With `socks5h://`, the domain is sent to bypath for remote resolution — xray uses `IPIfNonMatch` so geoip routing still works, but local DNS resolution is more reliable for whitelist matching.

## Verify It Works

```bash
# Exit IP should be the remote server, not your ISP
curl -x socks5h://127.0.0.1:2801 https://icanhazip.com

# Iranian IPs should go direct (country: "IR")
curl -x socks5h://127.0.0.1:2801 http://ip-api.com/json/185.188.104.10

# Iranian sites should work directly
curl -x socks5h://127.0.0.1:2801 https://www.digikala.com
```

## What Happens When You Run

1. Bypath detects your network interface and IP
2. sing-box starts with the selected server configuration
3. **Native TUN mode** (default): sing-box creates `tun0` with `auto_route`
4. iptables NAT masquerade + FORWARD rules allow LAN traffic through `tun0`
5. sing-box routes: Iranian IPs (geoip + geosite) → direct; everything else → tunnel

If sing-box fails with a link, Bypath automatically tries xray as fallback. If the active link fails, it tries the next link in the group.

The active server is remembered between runs. Use `bypath select <name>` to change it.
