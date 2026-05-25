---
id: "GUARD-001"
type: "guardrail"
title: "No software — skills and templates only"
status: "active"
date: "2026-03-23"
---

## Rule
shopping-forge must never become installable software. It is skills, templates, and knowledge. Nothing more.

## Why
Consistency across the forge ecosystem. The forge pattern is defined by this constraint. Skills evolve with the agent — software requires maintenance.

## Violation Examples
- Adding pyproject.toml with a build system
- Writing a CLI tool
- Publishing to any package registry
- Building an MCP server (that's what the existing store-specific MCP servers are for)
