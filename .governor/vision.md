---
title: "shopping-forge — AI-Powered Grocery Shopping Agent Knowledge"
type: "vision"
date: "2026-03-23"
---

## North Star

shopping-forge owns **AI-powered grocery shopping** — the skills, templates, and patterns for building agentic grocery workflows that plan meals, compare prices, manage carts, and place orders across multiple retailers.

## Why This Forge Exists

Grocery shopping is the canonical example of a repeatable, planning-driven decision that AI agents can automate. The ecosystem is fragmented: MCP servers for individual stores (Kroger, HEB, Instacart, Walmart), platform-native AI shopping (ChatGPT + Instacart, Amazon Rufus), and emerging commerce protocols (ACP, UCP, A2A). No single source packages the knowledge needed to navigate this landscape effectively.

shopping-forge bridges this gap — agent-ready skills that know which MCP servers exist, how to handle bot detection, how to optimize for nutrition/budget/preferences, and how to orchestrate multi-store workflows.

## Core Domains

1. **Store integrations** — which MCP servers and APIs connect to which retailers, auth patterns, known limitations
2. **Meal planning** — nutrition-aware recipe generation, macro optimization, preference learning
3. **Cart optimization** — price comparison across stores, coupon stacking, substitution logic
4. **Order orchestration** — multi-store cart building, checkout workflows, delivery scheduling
5. **Commerce protocols** — ACP, UCP, Visa Intelligent Commerce, agent payment rails

## Target Stores (DFW / 76104)

- Kroger (via official API — kroger-mcp)
- H-E-B (via Playwright automation — texas-grocery-mcp)
- Instacart (1,800+ retailers — official API + browser MCP)
- Walmart (via Playwright — walmart MCP)

## Anti-Goals

- This forge does NOT build MCP servers — it provides knowledge for using and orchestrating existing ones
- This forge does NOT store credentials or payment information
- This forge does NOT replace human judgment on purchases — it recommends, the human approves

## Success Metric

A Claude Code user can invoke shopping-forge skills to go from "I need groceries for the week" to a filled cart at their preferred store, with meal plans optimized for their dietary goals and budget.
