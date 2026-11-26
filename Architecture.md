# Architecture

Bypath coordinates configuration, connection profiles, proxy engines and the host networking needed for gateway mode. Proxy-only mode offers a local SOCKS5/HTTP listener. Gateway mode adds TUN-based routing, DNS handling and scoped firewall integration.

The daemon, CLI, TUI and optional web panel use a shared management contract. Engine and platform support vary by build; see the canonical [architecture and mode overview](https://github.com/liberoute/bypath/blob/main/README.md), [configuration reference](https://github.com/liberoute/bypath/blob/main/CONFIGURATION.md) and [release notes](https://github.com/liberoute/bypath/blob/main/RELEASE_NOTES.md).

The runtime source and public documentation live in the [CODE repository](https://github.com/liberoute/bypath). Versioned end-user documentation is authoritative; this page summarizes it for navigation.
