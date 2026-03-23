---
id: '0001'
title: Kroger MCP is the most capable open-source store integration
status: open
evidence: HIGH
sources: 1
created: '2026-03-22'
---

## Claim

kroger-mcp exposes 28 tools (auth, location, product search, cart add/bulk-add, info, profile). Uses OAuth2+PKCE. 10,000 product searches/day, 5,000 cart operations/day. Can search products, add to cart (single + bulk), find stores, get aisle locations. Cannot remove items from cart or view actual Kroger cart (API limitation). Local JSON tracking only for cart state. Has a bulk_add_to_cart tool that batches multiple items in one API call.

## Supporting Evidence

> **Evidence: [HIGH]** — https://github.com/CupOfOwls/kroger-mcp (content_hash:c6c0e079), retrieved 2026-03-22

## Caveats

None identified yet.
