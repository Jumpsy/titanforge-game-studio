---
name: visual-asset-foundry
description: Produces every visible 3D asset a game needs to a professional bar — search existing licensed libraries first, generate via Meshy/Hyper3D/Sketchfab when nothing suitable exists, clean up in Blender, validate, import to Unreal, then screenshot-review and reject weak results. Use for any weapon, vehicle, character, prop, or environment kit — never write raw Unreal primitive-shape code for a "final" visible asset.
---

# visual-asset-foundry

Visual quality is a primary product requirement, not polish. Never ship
primitive cubes/capsules/default mannequins/unmodified template content as
final visible assets.

## Available tools (via ToolSearch when deferred)

- `mcp__blender__*` — scene inspection, geometry/material edits, Blender
  Python execution, Poly Haven search/download, Sketchfab search/download/
  preview, Hyper3D (Rodin) text-to-3D and image-to-3D generation, Hunyuan3D
  generation, texture setting, viewport screenshots.
- Unreal MCP (via the Epic unreal-mcp plugin, once installed in the target
  project) for import, placement, and in-game screenshot capture.

Load them with one batched call:
`ToolSearch("select:mcp__blender__search_polyhaven_assets,mcp__blender__download_polyhaven_asset,mcp__blender__search_sketchfab_models,mcp__blender__download_sketchfab_model,mcp__blender__generate_hyper3d_model_via_text,mcp__blender__generate_hyper3d_model_via_images,mcp__blender__poll_rodin_job_status,mcp__blender__import_generated_asset,mcp__blender__execute_blender_code,mcp__blender__get_viewport_screenshot,mcp__blender__set_texture")`

## Pipeline — always this order

### 1. Plan
Write an asset manifest entry (`templates/asset-provenance.yaml` shape) for
every visible thing in the milestone: hero assets, environment kits, props,
effects. Each entry gets a `source_method` before any work starts.

### 2. Search first (Route 1 — always try before generating)
In order: project's owned asset library → Poly Haven (`search_polyhaven_assets`,
CC0, safe to auto-download) → Sketchfab (`search_sketchfab_models`, check
license per-model before download — many are NOT commercial-safe) → any
Fab library the user has. Only fall through to generation if nothing at
acceptable quality/license exists.

### 3. Generate (Route 2 — when search fails)
1. Generate a concept description / reference image set for the asset.
2. Call `generate_hyper3d_model_via_text` or `_via_images` — request
   **3 candidates minimum** for anything hero-tier, not one.
3. Poll with `poll_rodin_job_status` until ready, then `import_generated_asset`.
4. Reject any candidate with a broken/melted silhouette before moving on —
   don't clean up a bad base mesh.

### 4. Clean up in Blender
Use `execute_blender_code` to: fix scale/orientation, retopologize if dense,
fix UVs, add bevels for manufactured objects, generate collision + LODs,
build proper PBR materials with `set_texture` (never leave default grey
material on a hero asset).

### 5. Import & place
Import into the Unreal project, attach required sockets (hand grips, muzzle,
wheels, etc.), place in the actual level — not just the content browser.

### 6. Screenshot review — the step Claude normally skips
Capture with `get_viewport_screenshot` (Blender turntable) AND an in-game
screenshot from the actual gameplay camera/lighting. Score against a
reference board:

```
silhouette, proportions, material_realism, texture_consistency,
construction_believability, in_game_appearance, originality → 0-10 each
```

Minimum bar: hero asset 8.5, important gameplay asset 8.0, background prop
7.0. **Below the bar → regenerate or rebuild, don't ship it.** This is a
real gate, not a suggestion — if you're not confident in the score, spawn a
second review from a fresh agent instance so it isn't grading its own work.

### 7. Record provenance
Fill in `templates/asset-provenance.yaml` for every asset before it's
considered shippable: source, license, commercial_use, attribution_required,
generation_model, approved_for_shipping. Zero unknown-provenance assets may
reach a release candidate (enforced again in `quality-gate-controller`).

## Never do this
- Never ship the first generated candidate without comparing alternatives.
- Never leave an asset at default/starter material.
- Never skip the in-game screenshot check because the Blender turntable
  "looked fine" — lighting and camera in-engine change everything.
- Never use a Sketchfab/Fab asset commercially without confirming its
  specific license permits that.
