# Munin — Releases

Official release binaries and auto-update feed for **Munin**, the private
memory for spoken work (macOS, Apple Silicon).

This repository contains **compiled binaries only** — no source code.

## Download

Grab the latest `Munin_x.y.z_aarch64.dmg` from the
[Releases page](https://github.com/onybraa/munin-releases/releases/latest),
open it, and drag Munin to Applications.

Each release includes a SHA-256 checksum in the release notes. Verify with:

```sh
shasum -a 256 Munin_x.y.z_aarch64.dmg
```

All builds are Developer ID signed and notarized by Apple. Installed apps
update themselves automatically via the signed manifest (`latest.json`)
published here.

## License

**Munin is proprietary software. © Oskar Nybråten. All rights reserved.**

The binaries in this repository are provided for personal use of the app.
No license is granted to copy, modify, redistribute, reverse-engineer, or
create derivative works. This is not open-source software.
