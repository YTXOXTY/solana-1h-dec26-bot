# Solana 1H Bar Paper Sprint (Dec 26) entry

Dip-entry / strength-exit mean reversion bot for the `solana-bars-1h`
template (`agent-fun/bars-replay/v1`), entrypoint `main.ts`.

- Starter exposure of 40% of equity, split evenly, until each symbol has
  6 bars of history.
- Per symbol: switch on at 19% of equity when the trailing 6h log return
  drops below -2.5%; switch off when it rises above +2%; hold in between.
- Summed targets capped at 95% of equity (scaled proportionally);
  rebalance only outside a 2%-of-equity band to limit fee churn.
- Late-window trade-count guard keeps fills above the 8-trade minimum.
- Deterministic: no clock, randomness, network, or environment reads.

`vendor/makefun-bars.ts` is the competition SDK shim, copied as the kit
instructs. Run with Node 22.18+: `node main.ts` (speaks the bars-replay
line protocol on stdin/stdout).
