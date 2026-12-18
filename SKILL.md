---
name: quantbloc-solana-wallets
description: Research Solana wallets that trade pump.fun tokens with the QuantBloc MCP connector - search wallets, read their trades and trading bots, and backtest what a copy trader would have made at block 0, +1 or +2 with real fees. Use when the user asks about Solana wallets to follow, copy trading, wallet PnL, pump.fun token traders or copy-trading backtests.
---

# QuantBloc: Solana wallet research

QuantBloc (https://quantbloc.com) is a database of Solana wallets trading tokens born on pump.fun (on pump.fun, PumpSwap and Meteora; gaps listed by `list_fields`) since May 13, 2026. This skill tells you how to use its MCP connector (https://quantbloc.com/mcp, 15 read-only tools, OAuth, Premium plan).

## When to use
- "Find Solana wallets worth checking for copy trading" / "filter wallets by PnL, win rate, holding time"
- "Was this wallet profitable to copy?" / "what would I have made copying it 2 blocks later?"
- "Which trading bot does this wallet use?"
- "Who were the top traders / first buyers of this pump.fun token?"
- "Give me wallet lists to import into Axiom or GMGN"

## How to work
1. Call `list_fields` first if you are unsure of a field name or unit. Durations are in seconds, percentages in points, multiples as raw factors.
2. Search with `search_wallets`. The base is raw: it includes bots and token creators. Exclude wallets with `created_tokens > 0` unless the user wants them.
3. Open a wallet with `get_wallet`, its trades with `list_wallet_trades`, its bots with `wallet_bots`.
4. Never present the wallet's own PnL as what a copier would get. Use the copier fields, `list_copier_positions`, `backtest_wallet` and `optimize_tp_sl`.
5. For a token: `get_token`, `list_token_trades`, `token_traders`; launches with `list_launches` or `search_tokens`. Weekly lists: `get_tracker_lists`.
6. Every answer carries `total_correspondant`, `tronque` and `calcule_le`. If `tronque` is true, narrow the query instead of concluding.

## Rules
- Statistics on past trades, not investment advice. Do not tell the user what to buy.
- A token's peak is what the token did, not what a wallet cashed.
- Coverage: tokens born on pump.fun, traded on pump.fun, PumpSwap and Meteora. Known gaps are listed by `list_fields`.

## Setup
Claude: Customize > Connectors > + > Add custom connector, name `QuantBloc`, URL `https://quantbloc.com/mcp`.
ChatGPT: Customize > Plugins > + > Add custom MCP server, same URL.
Details: https://quantbloc.com/connector
