# GamRef

**Game UI reference library and AI asset generation for game developers and AI coding agents.**

Give your agent direct access to **78,000+ real shipped game screens** across 2,000+ mobile and PC titles, structured UI specifications, design tokens, and cohesive game UI asset kit generation — all through a single remote MCP integration.

## What's Included

- **Remote MCP Server (`https://gamref.com/api/mcp`)**: Streamable HTTP MCP with OAuth 2.1 sign-in (PKCE + RFC 7591 Dynamic Client Registration).
  - **Reference & Research**: `search_games`, `find_patterns`, `list_game_screens`, `get_screen_image`, `get_screen_spec`, `get_game_style`, `get_reusable_components`, `get_game_flow`, `get_pattern_summary`.
  - **Domain Playbooks & Library Assets**: `list_skills`, `get_skill`, `list_assets`, `get_asset`.
  - **Cohesive UI Asset Kit Generation**: `plan_ui_kit`, `list_asset_gen_presets`, `generate_ui_assets`, `restyle_ui_asset`, `edit_ui_asset`, `expand_ui_asset`, `decompose_ui_asset`, `get_asset_gen_job`.
- **Bundled Skills**:
  - `/game-ui-reference` — Research real shipped game screens, inspect visuals and engineering specs, and extract actionable tokens before coding.
  - `/game-ui-asset-kit` — Plan a complete UI kit grounded in a real reference screen and generate style-locked, sliced transparent PNG panels, buttons, icons, and bars.
- **Always-On Guardrail (`rules/AGENTS.md`)**: Ensures agents consult real shipped game references instead of improvising generic web templates.

## Setup

1. Install the **GamRef** plugin.
2. When prompted by the GamRef MCP server, complete browser OAuth sign-in with your GamRef Pro account at [gamref.com](https://gamref.com).
3. Start with any starter prompt, or ask your agent to reference a shipped game UI or generate a cohesive game UI kit.

## Example Prompts

- *"Show me shop and HUD screens from top mobile strategy games and extract their design tokens."*
- *"Audit my current game inventory screen against real shipped titles and redesign the layout."*
- *"Plan and generate a cohesive fantasy RPG HUD button, panel, and icon kit using a GamRef reference."*

## Links & Support

- Website & MCP Docs: https://gamref.com/mcp
- Pricing: https://gamref.com/pricing
- Privacy Policy: https://gamref.com/privacy
- Terms of Service: https://gamref.com/terms
