# Quick Start

After [[Installation]], get up and running in 3 commands:

```bash
# Add your subscription
bypath sub add "https://your-subscription-url"

# Speed test and auto-select best server
bypath bench --auto

# Start the gateway
bypath run
```

Then on your phone/laptop: set **Gateway** and **DNS** to the Bypath machine's IP.

That's it. All traffic is now tunneled, except Iranian IPs which go direct.

## Client Setup

After `bypath run`, configure each device on your network:

| Setting | Value |
|---------|-------|
| Gateway | IP of Bypath machine (e.g. `192.168.1.100`) |
| DNS | IP of Bypath machine (e.g. `192.168.1.100`) |

### Via Router DHCP

Change your router's default DHCP Gateway and DNS to the Bypath machine's IP. All devices on the network will automatically use the tunnel.

## Proxy-Only Mode

If you don't want gateway mode (no iptables/TUN), use Bypath as a regular proxy:

- **SOCKS5 + HTTP (mixed)**: `<bypath-ip>:2801` (configurable via `server.socks_port`)

Set this in your browser or app's proxy settings. Works on Windows too.

## Verify It Works

```bash
# Exit IP should be the remote server, not your ISP
curl -x socks5h://127.0.0.1:2801 https://icanhazip.com

# Iranian IPs should go direct
curl -x socks5h://127.0.0.1:2801 http://ip-api.com/json/185.188.104.10
# "country": "IR" means it went direct (correct)
```

## What Happens When You Run

1. Bypath detects your network interface and IP
2. sing-box starts with the selected server configuration
3. A TUN device (`tun0`) is created by sing-box automatically
4. iptables rules let LAN traffic flow through `tun0`
5. Iranian IPs (geoip-ir) route direct; everything else goes through your server

The active server is remembered between runs. Use `bypath select <name>` to change it.
