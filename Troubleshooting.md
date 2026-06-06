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
- DNS not resolving in legacy mode — check if DNS server is up: `ss -ulnp | grep :53`. If nothing, bypath failed to start DNS (check log for errors). v2.5.9+ has built-in DoH fallback so no external tool is needed.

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

**Cause (v2.5.7 and older):** The old `domainStrategy: AsIs` never resolved domains before routing, so `geoip:ir` never fired for Iranian domains in proxy mode (socks5h://).

**Fix (v2.5.8+):** Config now uses `domainStrategy: IPIfNonMatch`. xray resolves via dns2socks (through the tunnel) so ISP DNS poisoning doesn't apply — the resolved IPs are real, and `geoip:ir` correctly routes Iranian sites direct. If you're on an older version, upgrade.

### Iranian sites not opening in proxy mode (socks5h://)

**Symptoms:** Sites like samandehi.ir or numberlands.ir don't load when using `socks5://127.0.0.1:2801` on a client PC, but YouTube works.

**Cause:** With `domainStrategy: AsIs` (v2.5.7 and earlier), xray never resolved the domain, so `geoip:ir` never matched and Iranian traffic went through the tunnel (to a foreign exit) instead of direct.

**Fix:** Upgrade to v2.5.8+. If `geosite.dat` is missing on your system, only `geoip:ir` will be used (safe — `xrayGeositeAvailable()` skips the geosite rule automatically).

### Network stays broken after bypath crash

**Symptoms:** After bypath crashes or is `kill -9`'d, clients lose internet. Even after restarting, things don't work.

**Cause (v2.5.7 and older):** iptables rules and resolv.conf were left in place; a new start added duplicate rules on top.

**Fix (v2.5.8+):** `cleanupPreviousRun()` runs at the top of every `Start()` and flushes everything. If you're on an older version, manually restore:
```bash
# Flush leftover iptables
iptables -t mangle -F PREROUTING
iptables -t nat -F POSTROUTING
iptables -F FORWARD
ip rule del fwmark 0x1 lookup 100
ip route flush table 100

# Restore DNS
echo -e "nameserver 8.8.8.8\nnameserver 1.1.1.1" > /etc/resolv.conf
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

### TUI shows "No server selected" even though gateway is connected

**Symptoms:** TUI Home tab shows "No server selected" but exit IP is correct.

**Cause:** On first start (no `.active` file), `getActiveLink()` uses the first valid link as fallback but didn't write `.active`. TUI reads `.active` to show the server name — if missing, shows "No server selected".

**Fix (v2.5.11+):** `getActiveLink()` fallback now calls `SetActiveLink()` before returning. If you see this on an older version:
```bash
# Check what's in .active
cat /etc/bypath/profiles/.active
# If empty, manually select a server
bypath select 1
```

### Self-update crashes gateway (crash loop after update)

**Symptoms:** After `bypath update` or TUI self-update, gateway stops working. `systemctl status bypath` shows repeated start/stop cycles with "Gateway already running (PID: XXXX)".

**Cause:** The old process kept running after its binary was replaced. On restart, the new binary found the stale PID file and refused to start.

**Fix (v2.5.11+):** `bypath update` now kills the old process and restarts the systemd service automatically after replacing the binary. If you're on an older version, manually restart after update:
```bash
systemctl restart bypath
```

### Embedded sing-box: "initialize DNS server[0]: invalid server address: :53"

**Symptoms:** Full build — gateway fails to start with this error in the log.

**Cause:** `encoding/json.Unmarshal` cannot call sing-box's context-aware JSON parser, so `DNSServerOptions.Options` stays `nil`, leaving the DNS server address empty → `:53` → sing-box rejects it.

**Fix (v2.5.11+):** Embedded sing-box now uses `singJSON.UnmarshalContext` with `include.Context(ctx)` set up before unmarshaling. This is fixed in the full build — upgrade to get the fix.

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

# DNS server on :53
ss -ulnp | grep :53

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
