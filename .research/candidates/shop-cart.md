---
title: shop-cart — Cart orchestration
verdict: provisional
---

## What It Is

Skill that takes a shopping list (from shop-plan), maps items to a specific store's product catalog via MCP, handles substitutions, respects rate limits, and builds the cart via bulk-add. Presents the cart for human review before any purchase action. Optimized for Kroger API (fastest path) with fallback guidance for browser-based stores.

## Validation Checklist

- [x] Connects the pipeline end-to-end (plan → list → actual cart at store): Y
- [x] Depends on shop-store knowledge (must know API capabilities, rate limits, auth flows): Y
- [x] Requires a working MCP server to be useful (can't test in isolation): Y
- [x] Honors GUARD-003 (human approves all purchases) by presenting cart for review: Y
- [x] Kroger bulk_add_to_cart makes batch operations feasible (solves the speed problem): Y

## Scoring
## Scores

| Criterion | Score |
|-----------|-------|
| user_impact | 4/10 |
| independence | 2/10 |
| build_effort | 3/10 |
| foundation_value | 3/10 |
| plays_to_claude_strengths | 2/10 |
| **Total** | **14** |

**Notes:** Completes the pipeline. Depends on shop-store + working MCP server. More API-constrained than LLM-native. But it's the payoff skill.
