# Contributing

Thank you for helping improve **Ridiculously Optimizeds**!

## Core Rules

1. **Performance-only**: Only propose or update mods that directly improve rendering, memory, tick, chunk, or network performance. Do **not** add PvP, HUD, shader, or QoL mods.
2. **Packwiz-only**: All mod metadata lives under `Packwiz/<mc-version>/`. Never commit `.jar` or `.mrpack` files directly.
3. **Modrinth sources**: All mods must be sourced from Modrinth via `packwiz modrinth add`.

## Updating or Testing Locally

```bash
cd Packwiz/1.21
packwiz update --all
packwiz refresh
packwiz mr export
```

Before opening a pull request, make sure `packwiz refresh` leaves no uncommitted changes and `packwiz mr export` succeeds cleanly.
