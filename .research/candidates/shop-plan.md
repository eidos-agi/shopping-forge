---
title: shop-plan — Meal-to-list pipeline
verdict: provisional
---

## What It Is

Skill that takes dietary preferences, macro targets, household size, budget, and pantry state → generates a weekly meal plan → produces a deduplicated, optimized shopping list. Addresses the persistent context problem by defining a user profile template. Handles ingredient overlap across meals, variety tracking, and honest macro math with show-your-work calculations.

## Validation Checklist

- [x] Addresses the #1 user pain point (persistent context / starts from zero every session): Y
- [x] Can be used standalone without any MCP server installed (pure LLM work): Y
- [x] Mitigates documented failure modes (macro errors, repetition, empty-kitchen assumption): Y
- [x] Produces output that can be consumed by shop-cart (structured shopping list): Y
- [x] Plays to Claude's strength (LLM-native reasoning, not API fragility): Y

## Scoring
## Scores

| Criterion | Score |
|-----------|-------|
| user_impact | 5/10 |
| independence | 5/10 |
| build_effort | 4/10 |
| foundation_value | 4/10 |
| plays_to_claude_strengths | 5/10 |
| **Total** | **23** |

**Notes:** Highest user impact (finding #5). Fully standalone. Pure LLM work. Defines the context model everything else builds on.
