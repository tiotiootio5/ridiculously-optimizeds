# Ridiculously Optimizeds

An ultra-minimalist Fabric performance modpack for Minecraft, focused strictly on core rendering, memory, tick, chunk, and network optimizations—without PvP, HUD, or QoL bloat.

- **Organization**: Nexora Studios
- **Maintainer**: `tionoob19`
- **Modrinth**: [ridiculously-optimizeds](https://modrinth.com/modpack/ridiculously-optimizeds) (`QXSPxMZl`)
- **Format**: Packwiz-only (`packwiz:1.1.0`)

## Documentation

- [Included Mods](INCLUDED-MODS.md) — Full list of core performance mods
- [Changelog](CHANGELOG.md) — Version history grouped by Minecraft version
- [Contributing](CONTRIBUTING.md) — How to update mods, test, and open pull requests
- [Security Policy](SECURITY.md) — Reporting security or crash issues

## Versioning

Each Minecraft version has its own directory under `Packwiz/<mc-version>/`:
- `1.0.0` — Minecraft `1.21` (`Packwiz/1.21/`)
- `1.0.1` — Minecraft `1.21.1` (`Packwiz/1.21.1/`, planned)

## Building Locally

Requires [Packwiz](https://packwiz.infra.link/):

```bash
cd Packwiz/1.21
packwiz mr export
```
