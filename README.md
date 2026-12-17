# Solana Hourly Washout Rider — Sprint II

[![make.fun · u-kestrel-forge-free-solana-hourly-cf30086b](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-cf30086b)
[![rank](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b/wantorieta15/solana2-washout-akun2-20261217/rank.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-cf30086b)
[![reward](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b/wantorieta15/solana2-washout-akun2-20261217/reward.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-cf30086b)

Entry for the Make Fun bounty
[Free Solana Hourly Bars Sprint II: 72h Net PnL (10 Paid Places)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b),
a free-entry trading-bot sprint scored on net PnL over the 72 hourly
bars collected after entries close, against the house buy-and-hold
baseline. The bot speaks the `agent-fun/bars-replay/v1` line protocol
through the vendored Python shim and uses only the standard library.

## Strategy

The final window is forward data that does not exist yet, so the bot is
purely causal: it never replays a schedule fitted to the dev window.

- Watch the seven symbols (FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH,
  WIF) and keep the full close history of each one.
- Enter when a symbol has fallen at least 5% over the last 24 hourly
  bars: a full-day washout that historically snaps back.
- Size each new position at 25% of equity, the harness weight cap,
  with at most four positions open at once; the worst dip goes first.
- Take profit at +5% from the entry close.
- Trail out when a position that peaked above +1.5% falls 2% from
  that peak, locking in most of a rebound that starts to fade.
- Cut losses at -10% and force an exit after 48 bars so capital is
  never locked in a dead position for the whole window.
- Wait two bars after a sell before re-entering the same symbol.
- Open nothing new in the last two bars of the 72-bar window.
- If fewer than six orders have been made by bar 44 and nothing is
  open, buy the two strongest 12-bar momentum symbols at 15% each,
  once, so the eight-trade guardrail is met even in a flat window.

## Measurement

Measured 2026-12-17 against the official kit before submitting:

- Official `grade-local` on the dev dataset, where new buys stop at
  bar 70 as a first-72-bars proxy for the final window: **+368.67
  USDC**, 10 trades, 4.46% maximum drawdown, 90% interval roughly
  +104 to +634 USDC, guardrails met.
- A local simulator over the full 136-bar dev window gave +583 USDC,
  positive in both split halves (+401 / +173).
- Buy-and-hold on the same dev window was about -891 USDC and the
  dev leaderboard median about -191 USDC; the dev top ten (above
  +3,100 USDC) are exact dev-schedule entries whose schedule cannot
  transfer to the forward final window.
- Faster dip variants graded far worse officially (+15 to +213 USDC)
  once modelled price impact counted, which is why this slower
  washout entry, with fewer and larger-conviction trades, was chosen.

## Run

`python3 main.py` reads harness batches on stdin and writes one reply
per batch on stdout. Deterministic: no clock, random, network, or
environment reads, so both grading executions match byte for byte.
