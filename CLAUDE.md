# Shared Agents — Claude Context

## Purpose
This repo contains reusable agents that serve multiple brands across the ICBC organization. These agents are the single source of truth — brand-specific logic does not belong here.

## Rules
1. **Always document** what each agent does, which brands use it, and any configuration options
2. **Never modify** a shared agent for a single brand's use — instead, fork it into that brand's own repo and adapt it there
3. **Version carefully** — changes here affect all downstream consumers (CryptoJungle, BDCC, New Ventures, Personal)
4. **No brand voice** — agents here should be brand-agnostic; tone/style is injected by the calling brand's context

## Agents in This Repo
| Agent | Description | Used By |
|---|---|---|
| `content-repurposing/` | Takes long-form content and produces short-form variants (clips, threads, posts) | CryptoJungle, BDCC |
| `weekly-report/` | Aggregates metrics and produces weekly summary reports | CryptoJungle, BDCC, New Ventures |
| `research-agent/` | Monitors trends, summarizes sources, surfaces relevant topics | CryptoJungle, Personal |

## Adding a New Agent
1. Create a subfolder with a clear, purpose-based name
2. Add a `README.md` explaining: what it does, inputs, outputs, which brands consume it
3. Add a row to the table above
4. Notify all brand repos that consume shared agents

## Cross-Repo References
- Brand repos reference agents here — they do not copy them
- `new-ventures/shared-refs/` contains pointers to agents used by each venture
