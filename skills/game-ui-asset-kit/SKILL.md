---
name: game-ui-asset-kit
description: >-
  Plan and generate cohesive, sliced, transparent game UI asset kits (buttons,
  panels, icons, bars, ornaments, and full-screen backgrounds) using GamRef MCP.
  Use when a game project needs bespoke art assets instead of plain CSS or placeholder shapes.
---

# Game UI Asset Kit Workflow

Follow this strict multi-step pipeline so generated game UI assets look cohesive and drop cleanly into Unity, Godot, Cocos, Unreal, or HTML5/Canvas projects.

## 1. Anchor Art Direction in a Real Shipped Reference

Never generate game UI assets blind:

1. Use `search_games` / `find_patterns` + `get_screen_image` (and `get_game_style`) to pick a concrete reference `screen_id` that matches the target genre, palette, and rendering style.
2. Check `list_asset_gen_presets` if you want a curated style preset baseline.

## 2. Plan the Kit Before Generating

Call `plan_ui_kit` first with the game's genre, art direction, orientation (`portrait` or `landscape`), target screen type, and chosen `reference_screen_id`.

- Review the returned kit plan (batches for panels, buttons, icons, bars, ornaments, and optional clean background scene) before spending generation credits.
- Group related components by category so every sprite sheet slices cleanly into individual transparent PNGs.

## 3. Generate With Cross-Batch Style Lock

1. Generate the anchor batch first with `generate_ui_assets`, passing the `reference_screen_id` and clear material/palette instructions.
2. Inspect the returned job result and sliced asset URLs via `get_asset_gen_job` (if async) or the direct response.
3. For every subsequent batch in the same UI kit (e.g., buttons after panels, icons after buttons), pass **`style_from_job`** pointing to the first approved job ID so lighting, bevel thickness, line weight, and palette remain locked across the entire kit.
4. Use `restyle_ui_asset`, `edit_ui_asset`, `expand_ui_asset`, or `decompose_ui_asset` for targeted iterations instead of regenerating from scratch.

## 4. Integrate Into the Game Project

- Download the generated sliced transparent PNG files directly into the project's assets folder and wire them up with proper 9-slice (`border-image` / `NinePatchRect` / Unity Sprite 9-slice) for panels and buttons.
- Keep text rendered dynamically by the game engine (never bake dynamic labels or numbers into generated UI frames).
