---
id: "GUARD-002"
type: "guardrail"
title: "Never store credentials or payment information"
status: "active"
date: "2026-03-23"
---

## Rule
shopping-forge must never store, cache, or embed API keys, OAuth tokens, payment credentials, or any authentication material. Skills reference where credentials are configured — they never contain them.

## Why
Grocery MCP servers require OAuth tokens (Kroger), API keys (Instacart), and session cookies (Playwright-based). Leaking these in a public repo would compromise user accounts and payment methods.

## Violation Examples
- Hardcoding an API key in a skill or template
- Including OAuth client secrets in examples
- Storing session cookies or auth tokens in any file
- Templates with credential values instead of placeholders
