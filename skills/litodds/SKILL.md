---
name: litodds
description: >-
  Work with the user's Litodds account through the official Litodds MCP server
  at https://litodds.com/mcp (Standard and Pro plans). Check account tier, list
  bots, inspect live/paper bot status and open positions, review daily P&L and
  trade history, read live market snapshots, and stop/start bots or switch
  modes with explicit confirmation. Use whenever the user asks about their
  Litodds bots, Litodds P&L, or Litodds trading status.
---

# Litodds

Litodds is automated prediction-market trading software for Kalshi and Polymarket.
This plugin connects to the official Streamable HTTP MCP server at `https://litodds.com/mcp`
using the signed-in user's Litodds account (**Standard & Pro plans**).

## Before you act

1. **Resolve bot IDs first.** Always call `list_bots` before calling `get_bot_status`,
   `get_market_snapshot`, or any control tool. Never guess a `market_id`.
2. **Respect plan & scope limits.**
   - Litodds MCP tools require an active **Standard** or **Pro** subscription. If a tool
     returns an upgrade message, relay the link to `https://litodds.com/pricing` cleanly.
   - Connections with `read` scope can inspect everything but cannot run control tools.
     To enable bot controls, the user must reconnect with `control` scope or create a
     `control` plugin key at `https://litodds.com/connect`.
3. **Never ask for exchange API keys.** Litodds never exposes Kalshi or Polymarket API
   keys over MCP, and you should never ask the user to paste exchange keys into chat.

## Live-money safety rules (MANDATORY)

- **Stopping a bot (`stop_bot`) and switching to paper (`switch_to_paper`)** are
  safe, non-destructive controls — confirm intent if ambiguous.
- **Starting a live bot (`start_bot` when `mode == "live"`)** uses server-enforced
  two-step confirmation:
  1. Call `start_bot(market_id)` *without* `confirmation_token`.
  2. Show the user the exact returned summary (bot label, venue, mode, host, pot) and
     ask for explicit confirmation to trade real money.
  3. Only after the user explicitly says yes, call `start_bot(market_id, confirmation_token)`
     within 60 seconds.
- **Arming live mode (`go_live`)** also uses server-enforced two-step confirmation plus
  the exact bot name:
  1. Call `go_live(market_id)` *without* `confirmation_token`.
  2. Ask the user to confirm by naming the bot (`required_bot_name`).
  3. Only after the user explicitly confirms with that name, call
     `go_live(market_id, confirmation_token, confirm_bot_name)`.
- **Phone-hosted live bots** cannot be started or armed remotely; tell the user to start
  them directly on their phone.
- After issuing any control command, use `get_command_status(command_id)` if the user
  wants to verify whether the host applied it.

## Available tools

### Read-only (`read` or `control` scope)
- `get_account` — Subscription tier, limits, active bot counts, connected venue status.
- `list_bots` — All bots with venue, mode, host, run state, status reason, heartbeat freshness.
- `get_bot_status` — Detailed single-bot state, settings, open positions, recent trades.
- `get_pnl` — Daily P&L breakdown and paper vs. live totals.
- `get_recent_trades` — Latest trades across one or all bots.
- `get_trade_history` — Paginated settled trade history with entry/exit prices, fees, P&L.
- `get_market_snapshot` — Live chart price samples and/or Polymarket US order book.

### Controls (`control` scope only)
- `stop_bot` — Cleanly stop a bot.
- `start_bot` — Start a paper bot directly, or a live bot via two-step confirmation.
- `switch_to_paper` — Switch a bot back to paper mode.
- `go_live` — Arm live mode via two-step confirmation + bot name.
- `get_command_status` — Check whether a command is pending, applied, rejected, or expired.
