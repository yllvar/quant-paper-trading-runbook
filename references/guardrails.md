
# 🛡️ Guardrails: keep Claude on paper until you say otherwise

AI agents connected to brokers are powerful and can make expensive mistakes fast. Set up guardrails **before** you connect any tool that can place orders.

## The principles

1. **Read-only first.** Start with data-only MCP servers. Add trading tools later.
2. **Paper by default.** Live trading should require a deliberate, explicit switch.
3. **Hard limits in code, not in prompts.** A prompt can be ignored or misunderstood; a hook that blocks an order can't.
4. **Ask before every broker call.** At least until you trust the setup.
5. **Log everything.** Every order Claude sends and every broker reply, append-only.
6. **No secrets in code or chat.** Use environment variables.
7. **Separate account.** If you go live, use a dedicated sub-account with a small balance and no withdrawal permissions for API keys.

## Ready-made guardrails to adopt or build

| Component | What it does |
|---|---|
| paper-only-guard | Blocks every order-placing MCP tool unless you start Claude Code with an explicit live flag |
| max-order-size | Stops any single order above a notional cap you set |
| market-hours-guard | No orders outside the regular session for your exchange |
| api-key-leak-guard | Blocks broker/exchange/wallet secrets from being written into code or commands |
| trade-audit-log | Appends every order and broker reply to a log file |
| lookahead-bias-check | Flags code lines that could leak the future into a backtest |
| broker-ask-first | Claude must ask before every broker/exchange MCP call |
| quant-sandbox | Research defaults: safe commands allowed, secrets and destructive commands off-limits |
| trading-guardrails | All of the hooks above wired up in one settings file |
| pre-trade-checker agent | Final GO / NO-GO check on spec, size, stop, daily loss and paper vs live |

## Know what a tool can do with your money

Check what a tool can do with your money before installing anything, and read its source.

> [!WARNING]
> No guardrail is perfect. Never connect an account holding money you can't afford to lose to an autonomous agent.
