# Security

Read the project's [security policy](https://github.com/liberoute/bypath/blob/main/SECURITY.md) before exposing Bypath to a network. The `bypath` system group grants privileged administration. The SOCKS/HTTP proxy is unauthenticated, so keep it on loopback unless you deliberately configure trusted LAN clients.

The management API and optional web panel have separate access controls. Review listener scope, authentication, firewall behavior and trusted CIDRs before enabling remote access. Do not share credentials or unredacted connection profiles in issue reports.

Report vulnerabilities using the private reporting instructions in [SECURITY.md](https://github.com/liberoute/bypath/blob/main/SECURITY.md), not a public issue.
