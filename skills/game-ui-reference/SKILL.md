---
name: game-ui-reference
description: >-
  Research and design game UI screens grounded in real shipped games via GamRef MCP.
  Use when designing, reviewing, or rebuilding a game HUD, shop, lobby, backpack,
  settlement, gacha, character sheet, or core loop flow.
---

# Game UI Reference Workflow

Ground every game UI design or redesign decision in real shipped titles before writing layout code or generating visual assets.

## 1. Discover Matching Reference Games and Screens

1. Call `search_games` (by genre, platform, or title) or `find_patterns` (by screen category such as `hud`, `shop`, `backpack`, `lobby`, `settlement`, `gacha`, `character`).
2. Call `list_game_screens` on 1–2 strong reference games to inspect how screens connect across the core flow.
3. Call `get_pattern_summary` when you need cross-game structural conventions (typical slot counts, currency bar placement, CTA hierarchy, safe areas).

## 2. Inspect Visuals and Engineering Specs

For each chosen reference screen (`screen_id`):

1. Call `get_screen_image` so you visually inspect typography weight, contrast, frame silhouette, spacing rhythm, and focal hierarchy.
2. Call `get_screen_spec` to retrieve structured layout hierarchy, component bounds, and design tokens (palette, radii, spacing).
3. Call `get_game_style` and `get_reusable_components` when designing multiple screens for the same game so all surfaces share a consistent art direction and reusable chrome.
4. Optionally call `list_skills` / `get_skill` for GamRef domain playbooks (such as settlement screen polish or HUD legibility rules).

## 3. Synthesize Before Coding

Before editing game UI code or stylesheets, state concisely:

- **Reference anchor**: which shipped game(s) and `screen_id`(s) inform the layout.
- **Hierarchy & safe areas**: top status bar, primary play/action zone, secondary drawers, and modal layers.
- **Concrete tokens**: surface colors, accent/CTA contrast, border/frame treatment, radii, and typography scale.
- **Interactive states**: idle, pressed, disabled, cooldown/locked, and badge/notification states.

Avoid generic flat web SaaS cards when building game UI; preserve tactile game silhouette, readable numeric contrast, and clear thumb/cursor reach zones.
