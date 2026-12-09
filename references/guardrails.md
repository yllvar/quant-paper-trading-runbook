<sub>[Claude for trading](README.md)</sub>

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

[![Ask Claude](https://img.shields.io/badge/Ask_Claude-→-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/new?q=I%27m%20about%20to%20connect%20Claude%20Code%20to%20a%20broker%20through%20an%20MCP%20server.%20Give%20me%20a%20security%20checklist%3A%20API%20key%20scopes%2C%20withdrawal%20permissions%2C%20IP%20allow-listing%2C%20sub-accounts%2C%20paper%20vs%20live%20endpoints%2C%20hooks%20that%20block%20orders%2C%20logging%2C%20and%20what%20to%20test%20before%20enabling%20live%20trading.%20Then%20list%20the%205%20most%20likely%20ways%20an%20AI%20agent%20could%20lose%20me%20money%20and%20the%20guardrail%20for%20each)

> [!WARNING]
> No guardrail is perfect. Never connect an account holding money you can't afford to lose to an autonomous agent.


