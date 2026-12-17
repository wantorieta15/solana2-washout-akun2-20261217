# Solana Hourly Washout Rider — Sprint II

Causal dip-buy mean-reversion bot for Make Fun `solana-bars-1h`
(bars-replay/v1, Python 3.13, standard library only).

- Entry: down >=5% over 24 hourly bars (full-day washout), 25% of equity, max 4 positions.
- Exit: +5% take profit, 2% trailing drop after +1.5% peak, -10% stop,
  48-bar time stop, 2-bar cooldown.
- One-shot momentum fallback protects the 8-trade guardrail.
- Dev measurement: official grade-local +368.67 USDC (first-72-bars proxy),
  10 trades, 4.46% max drawdown; local sim +583 USDC full dev;
  buy-and-hold about -891 USDC on the same window.

Run: `python3 main.py` speaks the bars-replay/v1 line protocol on
stdin/stdout via the vendored `vendor/makefun_bars.py` shim.
