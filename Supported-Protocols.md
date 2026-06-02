# Supported Protocols

## Overview

| Protocol | Engine | URI Prefix | Notes |
|----------|--------|-----------|-------|
| VMess | sing-box, xray | `vmess://` | ws/tcp/grpc transport, TLS |
| VLESS | sing-box, xray | `vless://` | ws/tcp/grpc/xhttp, TLS, Reality, XTLS |
| Trojan | sing-box, xray | `trojan://` | Always TLS, ws transport |
| Shadowsocks | sing-box | `ss://` | All methods including 2022-blake3 |
| WireGuard | sing-box | `wireguard://` | Native sing-box WireGuard outbound |
| SSH | ssh (native) | `ssh://` | Dynamic SOCKS5 forwarding (`ssh -D`) |
| SOCKS5 | sing-box, xray | `socks5://` | Upstream SOCKS5 proxy |
| HTTP | sing-box, xray | `http://` | Upstream HTTP proxy |

Speed test (bench) always uses sing-box regardless of engine preference.

## URI Formats

### VMess

```
vmess://base64-encoded-json
```

Standard V2Ray VMess format. Base64 JSON with fields: `v`, `ps`, `add`, `port`, `id`, `aid`, `net`, `type`, `host`, `path`, `tls`.

### VLESS

```
vless://uuid@host:port?type=tcp&security=reality&pbk=...&sid=...&fp=chrome&sni=example.com#name
```

Parameters:
- `type` — transport: `tcp`, `ws`, `grpc`, `xhttp` (splithttp)
- `security` — `tls`, `reality`, or empty
- `sni` — Server Name Indication
- `pbk` — Reality public key
- `sid` — Reality short ID
- `fp` — uTLS fingerprint: `chrome`, `firefox`, `safari`, `random`
- `flow` — XTLS flow (`xtls-rprx-vision`) — not compatible with multi-hop detour chains

### Trojan

```
trojan://password@host:port?type=tcp&sni=example.com#name
```

Parameters:
- `type` — transport: `tcp`, `ws`
- `sni` — Server Name Indication

### Shadowsocks

```
ss://base64(method:password)@host:port#name
```

Supported methods: `aes-128-gcm`, `aes-256-gcm`, `chacha20-ietf-poly1305`, `2022-blake3-aes-128-gcm`, `2022-blake3-aes-256-gcm`, `2022-blake3-chacha20-poly1305`

### WireGuard

```
wireguard://private-key@host:port?publickey=server-pubkey&address=10.0.0.2/32#name
```

Parameters:
- `publickey` — Server's public key
- `address` — Client tunnel address
- `mtu` — MTU (optional)

### SSH

```
ssh://[user[:password]]@host[:port][?key=<path>]#remark
```

| Component | Required | Default | Description |
|-----------|----------|---------|-------------|
| `user` | No | `root` | SSH username |
| `password` | No | — | Password auth (requires `sshpass`) |
| `host` | Yes | — | SSH server address |
| `port` | No | `22` | SSH port |
| `key` | No | — | Path to private key file |
| `#remark` | No | — | Display name |

Examples:
```
ssh://root@myserver.com:22?key=/etc/bypath/keys/id_rsa#my-ssh
ssh://user:password123@10.0.0.1:2222#office-relay
ssh://admin@192.168.1.1#home-router
```

Prerequisites:
- `ssh` binary on PATH (OpenSSH client)
- `sshpass` for password-based auth (`apt install sshpass`)

SSH in chains uses multi-process strategy (SSH runs as its own process providing SOCKS5 for the next hop).

### SOCKS5

```
socks5://[user:pass@]host:port#name
```

### HTTP Proxy

```
http://[user:pass@]host:port#name
```

## Reality (VLESS)

Reality is a TLS camouflage technique. Bypath supports it on both sing-box and xray.

### sing-box Reality Config

```json
"tls": {
  "enabled": true,
  "server_name": "example.com",
  "reality": {
    "enabled": true,
    "public_key": "server-public-key",
    "short_id": "abcdef12"
  },
  "utls": {
    "enabled": true,
    "fingerprint": "chrome"
  }
}
```

### xray Reality Config

```json
"streamSettings": {
  "security": "reality",
  "realitySettings": {
    "serverName": "example.com",
    "publicKey": "server-public-key",
    "shortId": "abcdef12",
    "fingerprint": "chrome"
  }
}
```

Some Reality links work with sing-box but not xray (server-dependent, not a Bypath bug). If a link fails with xray, try switching to sing-box.

## SSH in Multi-Hop Chains

SSH tunnels work as hops in multi-hop chains. Because SSH is not a sing-box protocol, the chain uses multi-process strategy.

```yaml
chains:
  - name: "ssh-chain"
    hops:
      - profile: "my-ssh-server"    # SSH process runs first, provides SOCKS5 on 10800
      - profile: "vless-exit"       # sing-box connects through SSH's SOCKS5
    auto_start: true
```

## Protocol Notes

- **xhttp/splithttp**: VLESS transport, supported by sing-box (set `type=xhttp` or `type=splithttp` in URI)
- **XTLS flow** (`xtls-rprx-vision`): only works as a single-hop connection; stripped in sing-box detour chains
- **CDN detection**: links are heuristically marked `[CDN]` if they use a CDN IP range; bench also tests HTTPS connectivity
