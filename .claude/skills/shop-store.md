# shop-store — Store Integration Knowledge Base

Know which grocery MCP servers exist, what they can and can't do, and which one to use for a given location and workflow.

## Trigger

User says `/shop-store` or asks about grocery store integrations, MCP server setup, or which store to use.

## Instructions

### Step 1: Identify the User's Location and Needs

Ask (or read from `.shopping-forge/profile.yaml`):
- Zip code
- Preferred store (if any)
- Fulfillment preference: pickup or delivery
- What they want to do: browse/search, build a cart, or just generate a list

### Step 2: Recommend an Integration

Use the capability map below to recommend the best integration for their situation.

**Decision logic:**
1. If they want **cart automation** → Kroger MCP (only official API with cart write access)
2. If they want **broadest retailer coverage** → Instacart MCP (but link-only, no cart)
3. If they want **HEB specifically** → texas-grocery-mcp (but warn about speed)
4. If they just want a **shopping list** → No MCP needed — shop-plan generates store-ready lists

---

## Store Capability Map

### Kroger — `kroger-mcp` ⭐ RECOMMENDED

**Repo:** [CupOfOwls/kroger-mcp](https://github.com/CupOfOwls/kroger-mcp)
**Type:** Official Kroger Public API (OAuth2+PKCE)
**Install:** `pip install kroger-mcp` or clone + `uv run`

| Capability | Supported | Notes |
|-----------|-----------|-------|
| Product search | ✅ | 10,000 calls/day. Returns pricing, aisle location, images |
| Add to cart (single) | ✅ | Requires user OAuth. Defaults to PICKUP — always ask user |
| Add to cart (bulk) | ✅ | `bulk_add_to_cart` — batches multiple items in one API call |
| Remove from cart | ❌ | **API limitation** — write-only. Local tracking only |
| View actual cart | ❌ | **No read endpoint** — local JSON tracking only |
| Store finder | ✅ | Search by zip, set preferred location |
| Aisle locations | ✅ | Returned with product search results |
| Coupons | ✅ | Via product search results |
| Order history | ❌ | Local tracking only (not real Kroger history) |
| Fuel points | ✅ | Via some server variants |

**Auth flow:**
1. Register at [Kroger Developer Portal](https://developer.kroger.com/manage/apps/register)
2. Get `CLIENT_ID` + `CLIENT_SECRET`, set redirect URI to `http://localhost:8000/callback`
3. You need TWO accounts: dev portal account + regular Kroger shopping account
4. Agent calls `start_authentication` → user opens URL in browser → authorizes → copies redirect URL back
5. Token saved to `.kroger_token_user.json` with refresh capability

**Rate limits:**
| Endpoint | Daily Limit |
|----------|-------------|
| Products | 10,000 |
| Locations | 1,600 per endpoint |
| Cart | 5,000 |
| Identity | 5,000 |

**Claude Code config:**
```json
{
  "mcpServers": {
    "kroger": {
      "command": "uv",
      "args": ["--directory", "/path/to/kroger-mcp", "run", "kroger-mcp"],
      "env": {
        "KROGER_CLIENT_ID": "your_client_id",
        "KROGER_CLIENT_SECRET": "your_client_secret",
        "KROGER_REDIRECT_URI": "http://localhost:8000/callback",
        "KROGER_USER_ZIP_CODE": "76104"
      }
    }
  }
}
```

**Known gotchas:**
- macOS: Must use local clone (`uv --directory`), not `uvx`
- `bulk_add_to_cart`: if any item fails, entire batch may fail with no partial success
- PKCE state is module-level globals — server restart mid-auth breaks the flow
- Image import broken on `fastmcp >= 2.8.1` (issue #17)
- Preferred location may not persist between sessions (issue #15)
- No batch product search — each ingredient = separate API call (issue #1)

**Agent strategy:** Pre-plan the full list with `/shop-plan`, then use `bulk_add_to_cart` in one shot. Minimize individual product searches. Never promise cart removal — if something wrong gets added, tell the user to remove it manually on kroger.com.

---

### Instacart — Official MCP

**Docs:** [Instacart Developer Platform MCP](https://docs.instacart.com/developer_platform_api/guide/tutorials/mcp/)
**Type:** Official API (Bearer token)

| Capability | Supported | Notes |
|-----------|-----------|-------|
| Create recipe page | ✅ | Generates shareable Instacart URL with ingredients |
| Create shopping list | ✅ | Generates shareable Instacart URL with items |
| Product search | ❌ | Not available via MCP |
| Add to cart | ❌ | Not available |
| Checkout | ❌ | Not available |
| Real-time inventory | ❌ | Not available |

**The reality:** This MCP generates links, not carts. The user must click through and complete the purchase on Instacart's website manually. For actual end-to-end Instacart shopping, ChatGPT has an exclusive first-party integration via ACP (Agentic Commerce Protocol).

**When to use:** When the user wants to share a recipe or shopping list on Instacart and doesn't mind completing the purchase manually.

**API key:** Must contact Instacart representative — not self-service.

---

### HEB — `texas-grocery-mcp`

**Repo:** [mgwalkerjr95/texas-grocery-mcp](https://github.com/mgwalkerjr95/texas-grocery-mcp)
**Type:** Playwright browser automation (no official API)

| Capability | Supported | Notes |
|-----------|-----------|-------|
| Product search | ✅ | Via GraphQL scraping |
| Add to cart | ✅ | Via browser automation |
| Coupons | ✅ | Clip and apply |
| Nutrition info | ✅ | Detailed per-product |
| Remove from cart | ✅ | Browser can do this (unlike Kroger API) |

**Critical constraints:**
- **Speed:** ~3 items per 7 minutes in real-world testing
- **Bot detection:** Auto-refresh every ~15 seconds to maintain session
- **Concurrency:** Max 3 simultaneous requests
- **Throttling:** 200-400ms delays between requests
- **Fragility:** Depends on HEB's DOM structure — breaks when they update their site

**When to use:** Only when the user specifically shops at HEB and is willing to wait. Not suitable for large lists. Consider generating a shopping list with `/shop-plan` and having the user order manually on heb.com instead.

---

### Walmart — Community MCP

**Source:** [MCPMarket](https://mcpmarket.com/server/walmart)
**Type:** Playwright browser automation with stealth features

| Capability | Supported | Notes |
|-----------|-----------|-------|
| Product search | ✅ | Browser-based |
| Add to cart | ✅ | Browser-based |
| Order tracking | ✅ | Browser-based |

**Constraints:** Same class of problems as HEB — slow, fragile, bot detection. Stealth Playwright helps but is not guaranteed.

**When to use:** Only for Walmart-specific needs. Same advice as HEB — generate a list and let the user order manually unless they specifically want automation.

---

## Integration Comparison

| Factor | Kroger | Instacart | HEB | Walmart |
|--------|--------|-----------|-----|---------|
| **Speed** | Fast (API) | N/A (links only) | Very slow | Slow |
| **Reliability** | High | High (but limited) | Low | Low |
| **Cart automation** | Add only | None | Full but slow | Full but slow |
| **Auth complexity** | Medium (OAuth2) | Low (API key) | Medium (browser) | Medium (browser) |
| **Best for** | Weekly cart building | Sharing lists/recipes | HEB-only shoppers | Walmart-only shoppers |
| **DFW coverage** | ✅ Excellent | ✅ All stores | ✅ Growing | ✅ Excellent |

## The Commerce Protocol Horizon

These protocols are shaping where agentic grocery is headed:

- **ACP** (OpenAI+Stripe) — Live now. Powers ChatGPT+Instacart. Claude doesn't have access yet.
- **UCP** (Google+Shopify) — Spec published Jan 2026. Target, Walmart, Visa backing. Rolling out H1 2026.
- **AP2** (Google+Coinbase) — Intent Mandates enable "buy within $150 budget" without human at checkout. V0.1 spec.
- **Visa Intelligent Commerce** — Tokenized agent credentials. Late pilot stage, targeting holiday 2026.

**For now:** Kroger's official API is the only fast, reliable path for Claude-based cart automation. Watch UCP for Walmart/Target integration when it ships.

## Rules

- **Always check the profile first** for preferred store and zip code
- **Be honest about limitations** — don't promise capabilities that don't exist
- **Recommend the list-only path** for browser-automated stores unless the user specifically wants to wait
- **Never store credentials** in skill files or templates (GUARD-002)
- **Keep this knowledge current** — MCP servers evolve; update capability maps when new info surfaces
