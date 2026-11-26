# Upgrade and rollback

Use the version-specific steps in [INSTALL.md](https://github.com/liberoute/bypath/blob/main/INSTALL.md#upgrade). Verify downloaded files against the release `SHA256SUMS` and use an exact version tag.

For v3 builds that may have installed the proxy guard, follow the documented stop, verify, swap and start sequence. Do not manually remove an ownership record or firewall chain that Bypath cannot prove it owns; an unattributed chain is deliberately retained and may block startup.

The installer has an explicit rollback option and preserves the prior binary. See [troubleshooting](https://github.com/liberoute/bypath/blob/main/TROUBLESHOOTING.md) if the verification step reports a remaining guard.

Version 2.6.7 remains on the [`release/2.x` branch](https://github.com/liberoute/bypath/tree/release/2.x). Do not apply v2 upgrade instructions to v3.
