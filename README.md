# Washout Dip Ledger — Solana 1H Bar Paper Sprint (Dec 23)

Deterministic paper-trading bot for make.fun's `solana-bars-1h` template
(`agent-fun/bars-replay/v1`, `bars-forward-72h`, ranked by net PnL).

## Strategy

Cash is the default. The bot only buys a washout:

- **Oversold dip per asset** — RSI(14) < 35, close ≥ 8% below its 24h
  rolling high, and ≥ 2% down over the last 6 hours.
- **Breadth gate** — at least 2 of the 7 assets must be down ≥ 3% over
  24h. A lone dip is noise; a market-wide washout is where the bounce
  lives.
- **Second lane** — when the washout is market-wide (breadth ≥ 3), a
  shallower dip also qualifies (RSI < 42, ≥ 5% below the 24h high,
  ≥ 1.5% down over 6h): strong-breadth washouts are where the bounce is
  most reliable, and this keeps the bot trading in windows with few deep
  episodes (the guardrail needs ≥ 8 trades in a 72-bar final window).
- **Sizing** — at most 6 open slots, equal notional slices of equity/6,
  capped by the 25% per-asset weight cap and by available cash.
- **Exits** — RSI(14) > 62, +6% take-profit vs cost, −4% stop-loss, or
  48 bars max hold; a 6-bar cooldown after every sell.

This is the pattern the Dec 23 dev board's leaders share
(capitulation-breadth / washout-rebound baskets, 20–34 trades, ~1–5%
drawdown), and the same approach that led the Dec 21 Solana 1H edition.

## Running

Standard library only, Python 3.13. The grader runs it as
`python3 -P -s /bot/main.py`; the bot speaks the bars-replay protocol
on stdin/stdout via the vendored `vendor/makefun_bars.py` shim.

```sh
python3 main.py < harness_input.jsonl
```

No network, no clock, no randomness — two runs on the same bars produce
byte-identical action logs.

## Files

- `main.py` — the strategy (entry, exit, sizing, cooldown logic).
- `vendor/makefun_bars.py` — byte-identical copy of the kit SDK shim.
- `LICENSE` — MIT.
