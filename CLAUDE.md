# CLAUDE.md — shopping-forge

> AI-powered grocery shopping — meal planning, cart optimization, and multi-store order orchestration via agent skills.

## What This Is

shopping-forge packages reusable agent knowledge for grocery shopping workflows. It knows which MCP servers and APIs connect to which stores, how to plan meals around nutrition and budget, how to optimize carts across retailers, and how to orchestrate multi-store orders.

## Skills

| Skill | What It Does |
|-------|-------------|
| `/shop-plan` | Meal-to-list pipeline — dietary preferences → weekly meal plan → deduplicated shopping list |
| `/shop-store` | Store integration knowledge base — MCP server capabilities, auth flows, rate limits, gotchas |
| `/shop-cart` | Cart orchestration — maps list to store catalog, bulk-adds via MCP, human reviews before purchase |

## Guardrails

- **No software** — skills and templates only, no installable packages
- **No credentials** — never store API keys, tokens, or payment info
- **Human approves purchases** — agent recommends, human decides

## Store Coverage (DFW / 76104)

- Kroger — via official API (kroger-mcp)
- H-E-B — via Playwright (texas-grocery-mcp)
- Instacart — 1,800+ retailers (official API + browser MCP)
- Walmart — via Playwright (walmart MCP)

## Commerce Protocol Landscape

- **MCP** — Model Context Protocol (Anthropic) — how agents connect to tools
- **ACP** — Agentic Commerce Protocol (OpenAI + Stripe) — secure checkout
- **UCP** — Universal Commerce Protocol (Google + Shopify) — merchant discovery
- **A2A** — Agent2Agent (Google) — inter-agent communication

## Related Forges

- **forge-forge** — the meta-forge that defines the forge standard
- **elt-forge** — data pipelines (for price history, purchase analytics)
