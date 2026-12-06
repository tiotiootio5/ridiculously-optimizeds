# Ridiculously Optimizeds

Ultra-minimalist Fabric performance modpack for Minecraft. Focused strictly on core rendering, memory, tick, chunk, and network optimizations—without PvP, HUD, or QoL bloat.

- **Organization**: Nexora Studios
- **Maintainer**: `tionoob19`
- **Modrinth**: `QXSPxMZl`
- **Format**: Packwiz (`packwiz:1.1.0`)

## Versioning

Each release targets a specific Minecraft version in order:
- `1.0.0` — Minecraft `1.21` (Fabric)
- `1.0.1` — Minecraft `1.21.1` (Fabric, planned)

## Included Mods (`1.0.0` — MC `1.21`)

### Library
- **Fabric API**

### Rendering & Culling
- **Sodium** — Core rendering engine replacement
- **ImmediatelyFast** — Immediate-mode rendering optimization
- **Entity Culling** — Async path-traced entity & block entity culling
- **More Culling** — Additional culling for leaves, item frames, and paintings *(requires Cloth Config API)*
- **Dynamic FPS** — Reduces CPU/GPU usage when the game window is unfocused or minimized

### Memory & Micro-Optimizations
- **FerriteCore** — Memory usage reduction
- **ModernFix** — Memory, startup, and performance fixes
- **BadOptimizations** — Lightweight client micro-optimizations
- **ThreadTweak** — CPU thread scheduling adjustments
- **ScalableLux** — Optimized lighting engine

### Tick, Chunk & Network
- **Lithium** — Game physics, AI, and block tick optimizations
- **Krypton** — Netty network stack optimization
- **Concurrent Chunk Management Engine (C2ME)** — Multi-threaded chunk generation and I/O
- **Very Many Players (VMP)** — Entity tracking and player tick optimization

## Building Locally

Requires [Packwiz](https://packwiz.infra.link/):

```bash
packwiz mr export
```
