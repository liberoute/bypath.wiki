# Configuration

Use the [configuration reference](https://github.com/liberoute/bypath/blob/main/CONFIGURATION.md) for schema, defaults, listeners, gateway networking, routing, DNS and examples. It is maintained with the source and is authoritative for v3.

The default policy is provider-neutral and sends traffic through the selected proxy. Country split routing is opt-in. Configure the proxy and management panel listeners deliberately; a LAN listener requires a trusted client CIDR.

The setup wizard displays a review of its choices before writing configuration or starting services. See [Gateway and proxy modes](Gateway-and-Proxy-Modes) for the operating-mode summary and [Security](Security) for access boundaries.
