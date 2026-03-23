---
id: '0002'
title: Kroger MCP has critical limitations agents must work around
status: open
evidence: HIGH
sources: 1
created: '2026-03-22'
---

## Claim

Three hard API limitations: (1) Cannot remove items from cart — API is write-only; (2) Cannot view actual Kroger cart — no read endpoint; (3) Profile API returns only user ID. Also: no batch product search (each ingredient = separate API call, burns rate limits), PKCE state stored as module-level globals (server restart breaks auth flow), Image import broken on fastmcp >= 2.8.1, preferred location may not persist (issue #15).

## Supporting Evidence

> **Evidence: [HIGH]** — https://github.com/CupOfOwls/kroger-mcp (content_hash:c6c0e079), retrieved 2026-03-22

## Caveats

None identified yet.
