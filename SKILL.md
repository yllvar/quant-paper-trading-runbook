---
name: paper-trading-runbook
description: Paper-trading runbook — set up a paper account session, idempotent order handling, daily-loss kill switch, append-only logs, and the graduation rule (when a paper strategy has earned live consideration). Use when someone has a backtested strategy and wants to paper-trade it safely before any real money.
license: MIT (code) / CC BY 4.0 (prose) — see LICENSE.md
---

# Paper-trading runbook

## When to use / when not

- Use when: moving from backtest to paper trading, writing the day-to-day runbook, or deciding if a strategy may graduate.
- Do not use for: placing live orders (never — this skill is paper-only by design); backtest implementation (use `honest-backtest`); broker/tool selection details (use `data-and-tool-picker`).

## Workflow

1. **Pre-flight from the backtest.** Confirm the graduation inputs exist: net hold-out result, t-stat, cost sensitivity (survives 2× costs), written kill-switch rules. Missing any ⇒ back to `honest-backtest` first.
2. **Set up paper-first infrastructure.** Paper/simulated account only; separate dedicated account if ever live later, small balance, no withdrawal permissions on keys; secrets in environment variables only, never in files or chat.
3. **Idempotent orders + logs.** Every order carries a client id so retries never double-fill; append-only log of intents, fills, slippage vs backtest assumptions, and rule breaks.
4. **Kill switch written before day 1.** Max daily loss, max drawdown, and "what proves me wrong" — the runbook stops trading automatically/bindingly when hit, no discretion mid-drawdown.
5. **Daily routine.** Pre-open checklist (data fresh, positions match expected, costs/slippage within assumption), run signals, log discrepancies. Weekly: compare paper-vs-backtest fills (`trade-journal-review`).

## Graduation rule (write yours before starting; default)

Go live only after **all** of: ≥30 paper trades (or 2 months), paper Sharpe within half of backtest, average slippage below the cost assumption, zero rule-breaks in the last 2 weeks, and worst kill-switch loss <2% of net worth. Any miss ⇒ stay on paper or return to research.

## References

- `references/workflows.md` — pipeline steps 6–7 this runbook implements.
- `references/guardrails.md` — paper-by-default, hard limits in code, ask-before-broker-call principles.
- `references/glossary.md` — plain-English terms, when present.
