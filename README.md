# es-market-making
An end-to-end market-making study on CME E-mini S&amp;P 500 futures

A research project that goes from raw exchange messages to a market-making
simulation, built to learn how short-horizon trading research works in
practice and to see which parts of it I enjoy.

## Motivation
Market making means posting buy and sell quotes and earning the spread, while
managing inventory risk and adverse selection (getting filled right before the
price moves against you). The goal is not a profitable strategy. It's to build
the full pipeline honestly and measure where an apparent edge comes from, and
where it disappears.

## Data
- Instrument: ES (E-mini S&P 500 futures, CME Globex), front-month contract
- Source: Databento GLBX.MDP3, MBO schema (market-by-order / L3): every add,
  cancel, modify and trade, keyed by order ID, with nanosecond timestamps
- Validation: Databento MBP-10 (top 10 price levels) for the same sessions

## Stages
1. **Order book reconstruction** (in progress)
   C++ engine that replays MBO messages into a full limit order book with
   per-order queue priority. Python bindings via pybind11. Validated against
   vendor MBP-10 snapshots.
2. **Short-horizon signal research**
   Order-flow imbalance, queue imbalance and microprice as predictors of the
   next mid-price move. Out-of-sample evaluation split by day, plus how fast
   each signal's predictive power decays with horizon.
3. **Market-making simulator**
   Queue-position-aware fill model, latency, fees. Avellaneda–Stoikov baseline
   versus quotes skewed by the stage-2 signal. P&L split into spread capture,
   adverse selection and inventory.
4. **Write-up**
   Results, negative results, and how sensitive everything is to the latency
   and fill assumptions.

## Repository layout
    cpp/        order book engine (C++17/20), unit tests
    python/     bindings, research notebooks, analysis
    data/       local cache (not committed)
    docs/       notes and write-up

## Stage 1 validation criteria
- Best bid/ask and top-10 depth match vendor MBP-10 at every update
- Zero unresolved order IDs and zero crossed books over full sessions
- Throughput reported in messages/second on a full trading day

## Status
Stage 1 underway.
