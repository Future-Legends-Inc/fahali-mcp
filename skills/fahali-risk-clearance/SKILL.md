---
name: fahali-risk-clearance
description: Check pre-trade market risk, issue cryptographic Fahali Risk Clearance Tokens (FRCT), inspect symbol/market decisions, and verify tamper-evident receipts via the Fahali MCP server.
---

# Fahali Risk Clearance Skill

Use the `fahali` MCP server (`https://mcp.fahaliai.com/mcp/core`) whenever the user asks about crypto or market risk before a trade, portfolio stress, or Fahali's judged track record.

## Core Workflow Tools (8)
1. `fahali_issue_clearance_token` — Deterministic pre-trade risk clearance (FRCT v1, Ed25519 signed).
2. `fahali_get_market_decision` — Primary market-wide risk posture and regime.
3. `fahali_get_symbol_decision` — Single-instrument risk decision and invalidation.
4. `fahali_get_portfolio_decision` — Portfolio-level HOLD/WATCH/REDUCE/EXIT judgment.
5. `fahali_get_highest_conviction_signals` — Priority active risk clusters.
6. `fahali_watch_portfolio` — Continuous portfolio risk monitoring.
7. `fahali_get_lead_time` — Live judged track record (always quote `headline`, precision + recall, and stratum).
8. `fahali_verify_handoff_provenance` — Verify SHA-256 tamper-evident receipt provenance.

## Rules
- Fahali is strictly **read-only** (observation, not financial advice; no order routing).
- Never invent a single platform-wide accuracy number; call `fahali_get_lead_time`.
- For zero-signup testing (10 calls/day per IP), connect to `https://mcp.fahaliai.com/mcp/sandbox`.
