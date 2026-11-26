# Gateway and proxy modes

Bypath has two operating modes:

- **Proxy-only:** provides a mixed SOCKS5/HTTP proxy for applications that support a proxy. It does not take over host routes or DNS as a gateway.
- **Transparent gateway:** routes client traffic through Bypath using a TUN device, DNS handling and scoped firewall rules. Client devices use the Bypath host as their gateway and DNS server.

A new installation defaults to proxy-only. Gateway mode is configured and activated only after an operator selects and verifies a connection and confirms the network settings.

Read the detailed [mode and network behavior](https://github.com/liberoute/bypath/blob/main/README.md), [configuration reference](https://github.com/liberoute/bypath/blob/main/CONFIGURATION.md), and [installation guide](https://github.com/liberoute/bypath/blob/main/INSTALL.md) before enabling gateway mode.
