# Strategy notes

## Problem shape

72 forward hourly bars, no warmup history, 7 Solana symbols, 10,000 USDC,
1-bar latency, 10 bps fee + 5 bps slippage + pool impact per side, weight
cap 25% per symbol, no shorts. Ranked by net PnL; a prize needs strictly
beating fully invested equal-weight buy-and-hold, at least 8 trades, and
max drawdown at most 25%.

## Research before building

Parameters were swept on three views of the kit's frozen 136-bar dev
window (all symbols down; buy-and-hold about −$850): the full dev window,
65 rolling 72-hour windows, and a synthetic inverted (melt-up) tape, so
a parameter had to sit on a plateau across regimes rather than spike on
the dev tape. Findings that shaped the design:

- Cash bias is the base edge: fully invested loses heavily in a down
  tape, and the prize gate is only "beat buy-and-hold", so a small core
  plus selective entries beats permanent exposure.
- Sharp 8-bar drops mean-revert: dip entries at −3% over 8 bars with a
  24-bar max hold and 3-bar cooldown beat slower lookbacks (12/18 bars
  collapsed on the inverted tape) and longer holds.
- Exits matter more than entries: +4.5% take-profit with a 2% trailing
  stop armed at +1.5% sits on a plateau (4% and 5% neighbours score
  within ~10% on rolling windows); a −6% hard stop caps the tail.
- Trend following only pays as insurance: an always-on momentum sleeve
  bled fees, so it fires only on strong universe breadth (median 24h
  above +5% or median 12h above +4%), sized at 18% across three leaders.
- Guardrails are a design constraint: core (7 fills) plus a scheduled
  1% pulse round-trip keeps trade count above the 8-trade minimum even
  if nothing ever dips.

## Local replay (protocol-level, fills at next open with fee/slippage/impact)

- Dev 136h: net PnL +$567.79, 36 trades, max drawdown 5.72%
  (buy-and-hold ≈ −$850.56). Two runs byte-identical.
- Rolling 72h ×65: mean +$106.42, median +$57.00, min −$137.32,
  beat buy-and-hold 51/65, minimum 13 trades, worst drawdown 5.72%.
- Edge cases: 1-bar and 5-bar inputs exit cleanly; 72 flat bars make
  11 trades; synthetic melt-up and crash tapes stay deterministic.

The final window's regime is unknown, so the design deliberately trades
some melt-up upside for a much smaller down-tape loss.
