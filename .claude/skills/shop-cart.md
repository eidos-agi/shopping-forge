# shop-cart — Cart Orchestration

Take a shopping list and build a real cart at the user's preferred store via MCP. Search products, handle substitutions, batch-add, and present for human review.

## Trigger

User says `/shop-cart` or asks to build a cart, add items to their store cart, or "order these groceries."

## Prerequisites

- A shopping list (ideally from `/shop-plan`, but any structured list works)
- The user's preferred store MCP server must be installed and configured
- User must be authenticated with the store (Kroger: OAuth2 completed)

If prerequisites aren't met, guide the user:
- No list? → "Run `/shop-plan` first to generate an optimized list"
- No MCP server? → "Run `/shop-store` to see setup instructions for your store"
- Not authenticated? → Walk through the auth flow for their store

## Instructions

### Step 1: Load Context

Read `.shopping-forge/profile.yaml` for:
- `store.preferred` — which MCP server to use
- `store.zip_code` — for store location
- `store.fulfillment` — pickup or delivery

Confirm with user: "Building a Kroger cart for pickup at [preferred location]. Ready?"

### Step 2: Set Store Location

**Kroger:**
1. Call `get_preferred_location` — if set, confirm with user
2. If not set, call `search_locations` with their zip code
3. Present top 3 options, let user pick
4. Call `set_preferred_location`

### Step 3: Search and Match Products

For each item on the shopping list, search the store catalog:

**Kroger strategy (minimize API calls):**
- Use `search_products` with specific terms: "boneless skinless chicken breast" not just "chicken"
- Set `limit: 3` to reduce noise — we want the best match, not 50 options
- Prefer the `fulfillment` filter matching user's preference (pickup vs delivery)
- Track API calls — you have 10,000/day for products, but a 20-item list with 3 results each = 60 calls

**Matching rules:**
- Pick the first result that matches the item's intent (correct product, reasonable size)
- If no good match: flag it for the user, don't silently substitute
- Record: product_id, name, price (regular + sale), quantity needed, aisle location

**Build a match report as you go:**

```
## Product Matching Report

| List Item | Matched Product | Price | Qty | Aisle | Status |
|-----------|----------------|-------|-----|-------|--------|
| Chicken breast (3 lb) | Kroger Boneless Skinless Chicken Breast | $8.99/2lb | 2 | Meat-A3 | ✅ Match |
| Fresh basil | Simple Truth Organic Basil | $2.49 | 1 | Produce-B1 | ✅ Match |
| Truffle oil | — | — | — | — | ⚠️ No match found |
```

### Step 4: Handle Issues

For items that don't match well:
- **No results:** Flag to user. Suggest alternative search terms or ask if they want to skip.
- **Wrong size:** Note the discrepancy. "List says 3 lb but closest is 2 lb packs — adding 2 packs."
- **Price seems high:** Flag it. "Salmon fillets are $14.99/lb — want a substitution?"
- **Out of stock:** If inventory shows 0, tell the user and suggest alternatives.

**Never silently substitute.** Always present mismatches and let the user decide.

### Step 5: Present Cart for Review (GUARD-003)

Before adding anything to the store cart, present the full cart for human approval:

```
## Cart Review — Kroger [Location Name]
Fulfillment: Pickup

| # | Item | Qty | Est. Price | Aisle |
|---|------|-----|-----------|-------|
| 1 | Kroger Chicken Breast 2lb | 2 | $17.98 | Meat-A3 |
| 2 | Simple Truth Organic Basil | 1 | $2.49 | Produce-B1 |
| ... | ... | ... | ... | ... |

**Estimated total: $XX.XX**
**Items matched: X/Y** | **Issues: Z items need attention**

⚠️ Items flagged:
- Truffle oil: No match found. Skip or search manually?

**Ready to add all matched items to your Kroger cart?** (Y/N)
```

**Wait for explicit confirmation.** Do not add to cart without it.

### Step 6: Execute Cart Add

Once approved:

**Kroger — use bulk_add_to_cart:**
```
bulk_add_to_cart({
  items: [
    { product_id: "0001111041700", quantity: 2, modality: "PICKUP" },
    { product_id: "0001111087300", quantity: 1, modality: "PICKUP" },
    ...
  ]
})
```

- Use the user's fulfillment preference for `modality` (PICKUP or DELIVERY)
- If bulk add fails, try adding items individually with `add_items_to_cart` as fallback
- Report success/failure for each item

**Post-add report:**

```
## Cart Status

✅ Added: 18/20 items
❌ Failed: 2 items
  - Organic spinach (product_id: xxx) — "Item unavailable for pickup"
  - Greek yogurt (product_id: xxx) — "Error: request failed"

⚠️ Remember: Items can only be removed from your cart at kroger.com — the API is add-only.

Next steps:
1. Open kroger.com to review your cart
2. Remove any items you don't want
3. Select your pickup time
4. Complete checkout
```

### Step 7: Save Cart State

Update `.shopping-forge/last-cart.yaml`:

```yaml
date: 2026-03-22
store: kroger
location: "Kroger #123 — Fort Worth, TX"
fulfillment: pickup
items_added: 18
items_failed: 2
estimated_total: 127.50
items:
  - name: "Kroger Chicken Breast 2lb"
    product_id: "0001111041700"
    quantity: 2
    price: 8.99
  # ...
```

## Store-Specific Strategies

### Kroger (recommended path)
- **Fast:** API calls, not browser automation
- **Batch:** Use `bulk_add_to_cart` for all items at once
- **Limitation:** Can't remove items — get the list right FIRST with `/shop-plan`
- **Limitation:** Can't view actual cart — local tracking only
- **Tip:** Run product searches sequentially, not in parallel (rate limits)

### HEB (slow path)
- **Warn the user:** "HEB uses browser automation — this will take several minutes"
- **Expect:** ~3 items per 7 minutes
- **Consider:** Generate the list with `/shop-plan` and suggest the user add items manually on heb.com
- **If proceeding:** Respect the 3-concurrent-request limit and 200-400ms delays

### Instacart (handoff path)
- **Can't build a cart** via the official MCP — only generate links
- **Best approach:** Use the Instacart MCP to create a shopping list page, then hand the user the URL
- **Tell the user:** "I've created an Instacart shopping list at [URL]. Open it to review and checkout."

### Walmart (slow path)
- Same guidance as HEB — browser automation, slow, fragile
- Recommend manual ordering with a generated list

## Rules

- **GUARD-003: Human approves all purchases.** Never add to cart without explicit confirmation.
- **GUARD-002: Never store credentials.** Don't log OAuth tokens, API keys, or session cookies.
- **Never silently substitute.** If the match isn't right, flag it. The user decides.
- **Be honest about cart limitations.** Kroger can't remove items. Say so upfront.
- **Prefer bulk operations.** One `bulk_add_to_cart` call beats 20 individual `add_items_to_cart` calls.
- **Track your API usage.** Don't burn 10,000 product calls searching for the perfect match — good enough is good enough.
