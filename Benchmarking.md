# Benchmarking

Use `bypath bench` to measure candidate connections. Review the current [quick start](https://github.com/liberoute/bypath/blob/main/QUICKSTART.md) and [release notes](https://github.com/liberoute/bypath/blob/main/RELEASE_NOTES.md) for flags and behavior.

Benchmarking does not silently switch the active connection. At a terminal, approve a selection when prompted; in a non-interactive run, pass `--yes` explicitly if you want the best result selected. `bench --auto` alone does not approve a change and refuses before probing on non-interactive input.
