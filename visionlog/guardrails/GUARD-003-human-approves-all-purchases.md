---
id: "GUARD-003"
type: "guardrail"
title: "Human approves all purchases"
status: "active"
date: "2026-03-23"
---

## Rule
No skill may place an order or complete checkout without explicit human confirmation. Skills build carts and recommend — humans approve and pay.

## Why
Autonomous purchasing without consent is a trust violation. Errors in quantity, wrong items, or unexpected charges cannot be easily reversed. The agent advises; the human decides.

## Violation Examples
- A skill that auto-clicks "Place Order" without a confirmation step
- Workflows that skip the cart review stage
- Any pattern that removes human agency from the purchase decision
