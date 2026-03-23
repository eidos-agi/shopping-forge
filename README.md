# shopping-forge

AI-powered grocery shopping — agent skills for meal planning, cart optimization, and multi-store order orchestration.

## What is This?

shopping-forge is a [forge](https://github.com/eidos-agi/forge-forge) — a repo that packages reusable AI agent knowledge as [Claude Code](https://claude.ai/claude-code) skills. No software to install. Just knowledge.

It covers the full grocery shopping workflow:
- **Store integrations** — which MCP servers connect to which retailers, auth patterns, limitations
- **Meal planning** — nutrition-aware recipes, macro optimization, dietary preferences
- **Cart optimization** — price comparison, coupon stacking, smart substitutions
- **Order orchestration** — multi-store carts, checkout workflows, delivery scheduling

## Store Coverage

| Store | Integration | Type |
|-------|------------|------|
| Kroger | [kroger-mcp](https://github.com/CupOfOwls/kroger-mcp) | Official API (OAuth2) |
| H-E-B | [texas-grocery-mcp](https://github.com/mgwalkerjr95/texas-grocery-mcp) | Playwright browser automation |
| Instacart | [Instacart MCP](https://docs.instacart.com/developer_platform_api/guide/tutorials/mcp/) | Official API + browser MCP |
| Walmart | [Walmart MCP](https://mcpmarket.com/server/walmart) | Playwright browser automation |

## Skills

| Skill | What |
|-------|------|
| `/shop-plan` | Meal-to-list pipeline — preferences → meal plan → shopping list |
| `/shop-store` | Store integration knowledge — capabilities, auth, rate limits, gotchas per store |
| `/shop-cart` | Cart orchestration — search products, match, bulk-add, human review |

## Usage

Clone this repo:

```bash
git clone https://github.com/eidos-agi/shopping-forge.git ~/repos-eidos-agi/shopping-forge
```

Copy skills into any project:

```bash
cp ~/repos-eidos-agi/shopping-forge/.claude/skills/shop-*.md .claude/skills/
```

## License

MIT — [Eidos AGI](https://github.com/eidos-agi)
