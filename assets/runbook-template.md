# Paper-trading runbook: <strategy>

## Account & safety
- Paper account only; env-var secrets; dedicated account if ever live.
- Daily order routine uses client ids (idempotent retries).

## Pre-open checklist
- [ ] Data fresh, positions match expected
- [ ] Kill-switch limits loaded (below)
- [ ] Costs/slippage within backtest assumption yesterday

## Kill switch (binding)
- Max daily loss: <__%>
- Max drawdown stop: <__%>
- Proves-me-wrong: <signal decay / slippage breach / rule breaks>

## Graduation rule
Live only after: >=30 paper trades (or 2 months) AND paper Sharpe >= 50% of
backtest AND avg slippage < cost assumption AND zero rule-breaks last 2 weeks
AND worst kill-switch loss < 2% of net worth.

## Log
Append-only journal (see trade-journal-review template). Never edit history.
