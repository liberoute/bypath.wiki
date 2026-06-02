# API Reference

Base URL: `http://localhost:8080/api/v1`

## Authentication

Set `api_token` in config to enable authentication. Two header formats accepted:

```
Authorization: Bearer <token>
X-API-Key: <token>
```

Empty `api_token` = no auth required (backward compatible).

---

## Status

### `GET /status`

Returns overall system status including tunnel state and engine info.

**Response:**
```json
{
  "version": "2.5.3",
  "tunnels": {
    "default-hop-0": "running"
  },
  "chains": {
    "default": {
      "name": "default",
      "status": "running",
      "hops": [
        {
          "name": "default-hop-0",
          "protocol": "vless",
          "engine": "sing-box",
          "status": "running"
        }
      ]
    }
  },
  "whitelist": {
    "ir": 15420
  }
}
```

---

## Profiles

### `GET /profiles/groups`

List all profile groups.

**Response:**
```json
["default", "my-servers"]
```

### `GET /profiles/groups/{name}`

Get group details with all links.

**Response:**
```json
{
  "name": "default",
  "type": "subscription",
  "links": [
    {
      "remark": "my-server",
      "protocol": "vless",
      "address": "1.2.3.4",
      "port": 443
    }
  ],
  "subscriptions": ["https://..."]
}
```

### `POST /profiles/groups`

Create a new group.

**Body:**
```json
{ "name": "my-servers", "type": "basic" }
```

### `DELETE /profiles/groups/{name}`

Delete a group and all its links.

---

## Links

### `POST /profiles/links`

Add a link (auto-parsed from URI).

**Body:**
```json
{
  "group": "default",
  "uri": "vless://uuid@host:443?type=tcp&security=reality&pbk=...#my-server"
}
```

**Response:**
```json
{ "message": "link added", "remark": "my-server", "protocol": "vless" }
```

### `DELETE /profiles/links/{group}/{remark}`

Delete a link by group and remark name.

---

## Tunnels

### `GET /tunnels`

List all active tunnels and their status.

### `POST /tunnels/start`

Start a tunnel manually.

**Body:**
```json
{
  "name": "manual-tun",
  "profile": "my-server",
  "engine": "sing-box",
  "isolate": false
}
```

### `POST /tunnels/{name}/stop`

Stop a running tunnel.

---

## Chains

### `GET /chains`

List all chains and their hop status.

**Response:**
```json
{
  "default": {
    "name": "default",
    "status": "running",
    "hops": [
      {
        "name": "default-single",
        "protocol": "vless",
        "engine": "sing-box",
        "status": "running"
      }
    ]
  }
}
```

---

## Whitelist

### `GET /whitelist/stats`

Get whitelist statistics (CIDRs per country).

**Response:**
```json
{ "ir": 15420 }
```

### `GET /whitelist/check/{ip}`

Check if an IP is whitelisted (would go direct).

**Response:**
```json
{ "ip": "5.160.0.1", "whitelisted": true }
```

---

## Subscriptions

### `POST /subscriptions/update/{group}`

Fetch and update all subscription links for a group.

**Response:**
```json
{ "message": "subscriptions updated", "links": 42 }
```

---

## Engines

### `GET /engines`

List available engines and their status.

**Response:**
```json
[
  { "name": "sing-box", "path": "/usr/bin/sing-box", "version": "1.13.12", "source": "system" },
  { "name": "xray", "path": "/usr/bin/xray", "version": "26.3.27", "source": "system" }
]
```
