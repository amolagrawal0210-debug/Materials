# TerraForge Update 5 — HoloBuild blueprint integration guide

## What these files are
This pack contains 50 pre-authored voxel-layout blueprint specifications. Each file includes dimensions, palette mapping, explicit block coordinates, exact material counts, staged-construction hints and hologram-preview settings. These are not screenshots or decorative images; they are structured placement data for a local hologram renderer.

## Important palette mapping
- Entries with `asset_id` beginning `tf5_` refer to proposed new assets in the separate `TerraForge_Update5_Block_Assets.zip`.
- `fallback_role` is a symbolic role for an equivalent existing TerraForge block where needed. Resolve it by inspecting the actual existing registry.
- Do not guess existing block IDs. Do not change any existing block ID, texture, model, UV, material, animation, atlas entry or appearance.
- Do not treat the sample palette mapping as proof the proposed block assets already exist in the game.

## Required implementation
1. Inspect the current TerraForge block registry, inventory item IDs, world coordinate conventions, chunk placement APIs, save format and multiplayer replication.
2. Implement a blueprint parser/validator for `terraforge_voxel_blueprint_spec`.
3. Resolve every palette entry to a valid current runtime block ID. If any palette entry cannot be mapped, flag the blueprint unavailable rather than silently substituting an incorrect block.
4. Build hologram previews locally in Three.js using instancing/batched geometry. No AI API calls or prompt-generation service at runtime.
5. Rotate coordinates and block orientations correctly for 0/90/180/270 degrees.
6. Calculate material requirements from the actual resolved runtime IDs, not from hard-coded UI counts.
7. In Survival, validate all materials and placement before consumption; reserve/consume exactly once; cancellation or invalid placement consumes nothing.
8. Build in stages and persist progress safely. On interrupted construction, resume without duplicate blocks or double-charging.
9. In Creative, permit instant construction and unlimited material mode.
10. Validate world bounds, collisions, player overlap, protected areas and multiplayer authority before placement.
11. Ensure blueprints do not overwrite existing player structures without explicit confirmation.
12. Add tests for parser, coordinate transforms, rotation, material counts, placement, cancellation, save/reload, multiplayer and mobile FPS.

## Existing asset protection — mandatory
This pack is additive-only. Do not modify any existing block textures, models, UV mappings, materials, animations, IDs, or visual appearance. Any new texture atlas entries must be appended without altering old entries or their coordinates. Use original textures only for new Update 5 assets.

## Performance
- Use instanced rendering or merged preview meshes.
- Avoid creating one independent material/mesh object per preview block.
- Render holograms only in visible range.
- Cap preview update frequency while the player moves.
- Provide a simplified mobile preview mode.
- Avoid storing generated meshes in save files; store blueprint ID, transform, stage progress and required metadata.
