# Build from Source

## Prerequisites

- Go 1.24+
- Git
- Make (optional, for Makefile targets)

## Clone

```bash
git clone https://github.com/liberoute/bypath.git
cd bypath
```

## Build

### Lite (External Engines)

Requires sing-box (≥1.12) to be installed separately on the target system.

```bash
# Current platform
go build -o bypath ./cmd/bypath/

# ARM 32-bit (Orange Pi Zero, older RPi)
GOOS=linux GOARCH=arm GOARM=7 go build -o bypath ./cmd/bypath/

# ARM 64-bit (RPi 4, Orange Pi Zero 3, modern ARM)
GOOS=linux GOARCH=arm64 go build -o bypath ./cmd/bypath/

# x86_64
GOOS=linux GOARCH=amd64 go build -o bypath ./cmd/bypath/

# Windows (proxy-only mode)
GOOS=windows GOARCH=amd64 go build -o bypath.exe ./cmd/bypath/
```

Output goes to `.tmp/` to avoid cluttering the project root (gitignored):

```bash
GOOS=linux GOARCH=arm GOARM=7 go build -o .tmp/bypath ./cmd/bypath/
```

Or using Make:
```bash
make lite
```

### Full (Embedded Engines)

Engines compiled into the binary. No external engine dependencies at runtime.

```bash
go build -tags full -o bypath-full ./cmd/bypath/
```

Or using Make:
```bash
make full
```

## Version Injection

The Makefile injects version/commit/date via ldflags:

```bash
go build \
  -ldflags "-X github.com/liberoute/bypath/internal/build.Version=2.5.3 \
            -X github.com/liberoute/bypath/internal/build.Commit=$(git rev-parse --short HEAD) \
            -X github.com/liberoute/bypath/internal/build.Date=$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  -o bypath ./cmd/bypath/
```

Without ldflags, `bypath version` shows `dev`.

## Cross-Compilation Targets

| Target | GOOS | GOARCH | GOARM | Notes |
|--------|------|--------|-------|-------|
| Orange Pi Zero / RPi 2-3 | linux | arm | 7 | 32-bit ARMv7 |
| Orange Pi Zero 3 / RPi 4 | linux | arm64 | — | 64-bit ARM |
| x86_64 server | linux | amd64 | — | Standard server |
| MIPS router | linux | mipsle | — | OpenWrt devices |
| Windows | windows | amd64 | — | Proxy-only mode |

## Deploy to Orange Pi (Dev Workflow)

```bash
# Build
$env:GOOS="linux"; $env:GOARCH="arm"; $env:GOARM="7"; go build -o .tmp/bypath ./cmd/bypath

# Deploy
scp .tmp/bypath root@172.16.11.15:/tmp/bypath-fix

# On device: replace binary and restart
ssh root@172.16.11.15 "cp /tmp/bypath-fix /opt/bypath/bypath && systemctl restart bypath"
```

## Running Tests

```bash
# All tests with race detection
go test -v -race ./...

# Specific package
go test -v ./internal/profile/
go test -v ./internal/tunnel/
go test -v ./internal/config/

# Lint
go vet ./...
```

## Project Structure

```
cmd/bypath/         Entry point (main.go, ~1500 lines)
internal/
├── api/            REST API server (gorilla/mux, token auth)
├── build/          Version/commit/date (injected via ldflags)
├── config/         YAML config loading + defaults
├── dns/            SOCKS DNS proxy
├── engine/         Engine manager (detect/download/embed)
├── gateway/        Main orchestrator (iptables, TUN, routing)
├── geo/            Geo data downloader (geoip/geosite .srs)
├── health/         Health checks
├── isolation/      Network namespace (netns)
├── paths/          Path detection (local vs installed mode)
├── pidfile/        PID file management
├── profile/        Profile/link/subscription CRUD (JSON)
├── tui/            Terminal UI (bubbletea, 3 tabs)
├── tunnel/         Config generation (sing-box + xray JSON)
├── updater/        Self-update (GitHub releases)
└── whitelist/      Country whitelist (legacy, unused)
```

## Known Issues / Tech Debt

- `main.go` is ~1500 lines — all CLI commands, bench logic, and self-update in one file
- `buildOutbound()` in main.go duplicates `singboxOutbounds()` in configgen.go
- Gateway accessor methods (`GetProfileManager`, etc.) lack RLock/RUnlock
- API token stored plaintext in config YAML
- `internal/whitelist/` is legacy dead code (whitelist handled by sing-box rule_set)
