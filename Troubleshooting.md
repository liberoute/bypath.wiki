# Troubleshooting

## Common Issues

### Gateway won't start

**Symptoms:** `bypath run` fails immediately.

**Check:**
```bash
# Are you root?
whoami

# Is another instance running?
bypath stop
ps aux | grep bypath

# Is port 53 in use?
ss -tlnp | grep :53

# Is sing-box available?
which sing-box
sing-box version

# Verify sing-box ≥ 1.12
sing-box version | head -1
```

### No internet after starting

**Symptoms:** Clients lose connectivity after `bypath run`.

**Check:**
```bash
# Is the tunnel actually working?
curl -x socks5h://127.0.0.1:2801 http://ip-api.com/json

# Check iptables rules
iptables -t nat -L POSTROUTING -n
iptables -L FORWARD -n

# In native TUN mode — check TUN device
ip link show tun0
ip addr show tun0

# In legacy mode — check full policy routing
iptables -t mangle -L PREROUTING -n
ip rule show
ip route show table 100

# Check processes
ps aux | grep -E "sing-box|xray"
```

**Common causes:**
- sing-box config error (check generated config: `ls /tmp/bypath-*/singbox-config.json`)
- Remote server is down (try `bypath bench`)
- TUN device not created (native TUN mode) — check sing-box version (need ≥1.12)
- DNS not resolving in legacy mode — check dns2socks process

### Iranian sites are slow or unreachable

**Symptoms:** Sites like digikala.com are slow.

**Check:**
```bash
# Is the IP being whitelisted correctly?
curl -x socks5h://127.0.0.1:2801 http://ip-api.com/json/185.188.104.10
# Should show country: "IR" going direct

# Check geoip rule_set exists
ls -la /etc/bypath/geo/geoip-ir.srs

# Check sing-box logs for rule_set errors
```

**Fix:** Make sure `whitelist.countries` includes `"ir"` in config. If geoip file is missing, sing-box will still route everything through tunnel. Run `bypath run` again to trigger download.

### Blocked sites not working with xray engine

**Symptoms:** YouTube/Telegram unreachable when `engines.preferred: xray`, but works with sing-box.

**Cause:** Iranian ISPs poison DNS for censored domains (e.g. `youtube.com → 10.10.34.36`). With `domainStrategy: IPIfNonMatch`, xray resolves the domain locally first — the fake private IP gets classified as direct and hits the censorship server.

**Fix (v2.5.7+):** The config now uses `domainStrategy: AsIs` so domains are never resolved locally before routing. If you're on an older version, upgrade.

**Check (manual):**
```bash
# Does youtube.com resolve to a private/fake IP?
dig youtube.com @8.8.8.8
# If you see 10.x.x.x or 5.200.x.x → DNS poisoning confirmed
```

---

### Speed test shows 0 or all fail

**Symptoms:** `bypath bench` shows 0 Mbps or all servers fail.

**Check:**
```bash
# Can you reach the internet at all?
curl -m 10 http://ip-api.com/json

# Is sing-box available?
which sing-box

# Test a specific link manually
sing-box run -c /tmp/test-config.json
```

**Common causes:**
- No internet on Bypath machine itself
- sing-box version too old (need ≥1.12)
- All subscription servers dead (try: `bypath sub update`)

### sing-box crashes on startup

**Check:**
```bash
# Run sing-box manually with generated config (find latest tmp dir)
sing-box run -c $(ls -td /tmp/bypath-*/singbox-config.json 2>/dev/null | head -1)

# Validate JSON
cat $(ls -td /tmp/bypath-*/singbox-config.json 2>/dev/null | head -1) | python3 -m json.tool
```

**Common causes (sing-box 1.12+):**
- `geoip-ir.srs` or `geosite-ir.srs` referenced but file doesn't exist on disk
- Old config format: `"address": "udp://1.1.1.1"` instead of `{"type":"udp","server":"1.1.1.1","server_port":53}`
- `detour: "direct"` in DNS server config (causes "detour to empty direct outbound")
- `independent_cache` or `dns.listen` / `dns.listen_port` in DNS section (deprecated)
- TUN inbound: `inet4_address` instead of `address`, or `sniff` field present

### Active server keeps reverting to wrong server

**Symptoms:** After selecting a server, bypath uses a different one on restart.

**Check:**
```bash
cat /etc/bypath/profiles/.active
```

The `.active` file should contain group name on line 1, remark on line 2. Trailing whitespace causes matching to fail. This was fixed in v2.5.3 — if you still see the issue, check for whitespace in your subscription remarks.

### "Permission denied" errors

```bash
sudo bypath run
```

Bypath needs root for: iptables, TUN device creation, binding port 53.

### TUI shows "stopped" even when gateway is running

This happens when Bypath was started via systemd. The TUI checks PID files + `pgrep` fallback. In v2.5.x this is fixed — if still occurring:

```bash
# Check if systemd service is active
systemctl is-active bypath

# Check PID file
cat /run/bypath.pid
```

### Self-update fails

**Check:**
```bash
# Can you reach GitHub?
curl -I https://github.com/liberoute/bypath/releases/latest

# Try over Bypath proxy
curl -x socks5h://127.0.0.1:2801 -I https://github.com
```

In the TUI update dialog, choose "Over Bypath" if direct fails (or vice versa).

## Diagnostic Commands

```bash
# Check version
bypath version

# Test tunnel
curl -x socks5h://127.0.0.1:2801 http://ip-api.com/json

# Check exit IP (should be remote server, not your ISP)
curl -x socks5h://127.0.0.1:2801 https://icanhazip.com

# Test Iranian IP goes direct
curl -x socks5h://127.0.0.1:2801 http://ip-api.com/json/185.188.104.10

# iptables (native TUN mode)
iptables -t nat -L POSTROUTING -n
iptables -L FORWARD -n

# iptables (legacy mode)
iptables -t mangle -L PREROUTING -n
iptables -t nat -L POSTROUTING -n
ip rule show
ip route show table 100

# TUN device
ip link show tun0
ip addr show tun0

# Running processes
ps aux | grep -E "sing-box|xray|tun2socks|dns2socks"

# Generated configs (find latest tmp dir)
cat $(ls -td /tmp/bypath-*/singbox-config.json 2>/dev/null | head -1) | python3 -m json.tool
cat $(ls -td /tmp/bypath-*/xray-config.json 2>/dev/null | head -1) | python3 -m json.tool

# Gateway log
tail -f /var/log/bypath/error.log
```

## Getting Help

1. Run `bypath version` and note the output
2. Check generated config for obvious errors
3. Run sing-box manually against the config to see exact error
4. Open an issue on [GitHub](https://github.com/liberoute/bypath/issues) with version + log output
