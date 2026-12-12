# TerraForge Update 5 — Block & Building Asset Pack

Contains **50 individual JSON specifications** for the new blocks and architectural components proposed for Update 5: Builders' Revolution.

## Contents
- `blocks/` — one JSON file per asset
- `manifest.json` — asset index
- `docs/block_asset_schema.json` — simplified schema
- `docs/IMPLEMENTATION_GUIDE.md` — integration guidance

## Important limitation
These are structured procedural asset specifications, **not finished GLB/GLTF meshes, Blender projects, texture images or ready-to-render Three.js geometry**. They define asset identity, shape/material hints, physical and mining properties, rendering hints and placement behaviour. Google AI Studio must inspect the actual TerraForge codebase and implement a compatible loader/adapter.

## Category counts
- architectural_component: 12
- construction: 10
- decoration: 10
- futuristic: 10
- glass: 8

## Safety and compatibility
- Preserve existing block IDs and serialized save values.
- Never overwrite existing blocks or player data.
- Use original TerraForge textures; do not reuse other games' textures.
- Validate every block before registering it.
- Keep new content performant on mobile devices.
- Treat numeric values as initial balancing suggestions, not verified game-engine values.
