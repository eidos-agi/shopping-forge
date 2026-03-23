---
id: '0004'
title: Browser automation for grocery is slow and fragile
status: open
evidence: MODERATE
sources: 1
created: '2026-03-22'
---

## Claim

HEB via Playwright = ~3 items per 7 minutes. Chrome DevTools MCP = 5 items in 10 minutes (hit Claude usage limit). Bot detection is the primary challenge — HEB requires auto-refresh every ~15s, max 3 concurrent, 200-400ms delays. Walmart needs stealth Playwright. Fundamentally unsuitable as primary integrations. The Kroger+Obsidian workflow (official API, pre-planned list, batch-add) reduced 30-minute planning to 3-minute review.

## Supporting Evidence

> **Evidence: [MODERATE]** — https://github.com/CupOfOwls/kroger-mcp (content_hash:c6c0e079), retrieved 2026-03-22

## Caveats

None identified yet.
