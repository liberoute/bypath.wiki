# Getting started

Use the version-pinned [v3 installation guide](https://github.com/liberoute/bypath/blob/main/INSTALL.md) and [quick start](https://github.com/liberoute/bypath/blob/main/QUICKSTART.md). Check the [release notes](https://github.com/liberoute/bypath/blob/main/RELEASE_NOTES.md) for tested platforms and known limits.

Bypath starts in proxy-only mode by default. During setup, add a connection you are authorized to use, select and verify it, choose a proxy or gateway mode, review listeners and trusted client networks, then confirm activation.

For a read-only health report, run `bypath doctor`. To inspect available commands, use `bypath --help` or `bypath help`.

## Before using a gateway

Transparent gateway mode changes host networking while active. Read the security and network requirements in the [README](https://github.com/liberoute/bypath/blob/main/README.md) and [configuration reference](https://github.com/liberoute/bypath/blob/main/CONFIGURATION.md) first. Do not expose a proxy listener to a LAN without configuring and reviewing the trusted CIDR allow-list.
