# GamRef Game UI Guardrails

When the user asks to design, redesign, audit, or build game UI (HUD, shop, lobby, inventory/backpack, settlement, gacha, character sheet, battle overlay, or game menus):

1. **Reference real shipped games first**: Call GamRef MCP tools (`search_games`, `find_patterns`, `list_game_screens`, `get_screen_image`, `get_screen_spec`) before proposing layouts or writing UI code.
2. **Never skip planning before generating art assets**: Use `plan_ui_kit` grounded in a `reference_screen_id`, and carry `style_from_job` across batches when generating multi-part kits with `generate_ui_assets` so every panel, button, bar, and icon shares one consistent art style.
3. **Keep game UI tactile and readable**: Preserve real game silhouette, clear currency/stat legibility, interactive states, and 9-sliceable chrome rather than falling back to generic flat web templates.
