# SMC Workflow V6

## Objective

V6 replaces the active V5 scanner with a signal-only SMC workflow that supports both intraday entries and higher-timeframe setups that may need several days to fill or reach targets.

No auto-execution is allowed. All outputs are manual LIMIT setup alerts or watch-only radar notes.

## Lanes

| Lane | Bias | POI | Entry / Confirmation | Intended Hold |
| --- | --- | --- | --- | --- |
| INTRADAY | D1 / H4 | H1 | M5 | Same day to 24h |
| SWING | W1 / D1 | H4 | M15 or M5 refinement | 1-5 days |
| HTF_DIRECT_WATCH | D1 / W1 | H1 / H4 | Direct HTF limit only if score/RR are strong | Multi-day |

## Execution Tiers

### A_SETUP

This is the only tier eligible for Telegram execution alerts.

Required:
- Exact Entry, SL, TP1, TP2, TP3.
- RR >= configured A threshold.
- SMC score >= active threshold.
- Prior liquidity sweep before entry reaction.
- Not same-candle sweep risk.
- POI type must be BPR, FVG, IMB, or IFVG.
- Quality checks pass.

### B_SETUP

Watch only. Used to avoid missing good HTF zones that are not ready for execution.

Common reasons:
- Waiting for exact entry/SL/TP.
- Score below A threshold.
- No prior sweep bonus.
- Breaker/OB kept as watch-only.
- Quality confirmations still pending.

## POI Priority

1. BPR
2. FVG / IMB
3. IFVG
4. Breaker Block
5. OB

Breaker and OB are useful context, but by default they are not promoted to A_SETUP unless the surrounding FVG/imbalance and prior-sweep conditions justify execution.

## Entry, SL, TP

Entry is LIMIT only:
- BPR: 50% midpoint / CE.
- FVG / IMB / IFVG: CE or refined imbalance level.
- Breaker / OB: watch-only by default unless upgraded by quality context.

SL:
- Beyond swept liquidity or POI distal.
- ATR buffer applied by the active scanner config.

TP:
- TP1: nearest usable liquidity or management target.
- TP2 / TP3: next opposing liquidity / swing objective.
- RR is measured primarily to TP2/final target.

## ETA Tracking

V6 adds ETA context to every plan:
- `FAST_0_6H`
- `INTRADAY_6_24H`
- `SWING_1_3D`
- `SLOW_GT_3D`

This is based on entry distance in ATR and is included in Telegram/radar formatting so multi-day pending setups are clear before placing orders.

## Safety Rules

- Signal-only; no exchange order endpoints.
- Cooldown and duplicate controls remain enabled.
- D1/H1 and H4 setups can be monitored for days, but only A_SETUP is execution-ready.
- B_SETUP should not be executed manually unless it later upgrades to A_SETUP.

## Latest Validation Snapshot

| Run | Symbols / Days | A Setups | Filled | Win Rate | Avg RR | ExpectancyR | Note |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| V6 initial relaxed | 5 / 90 | 9 | 9 | 11.11% | 5.55 | -0.66 | Too loose; rejected for live use |
| V6 strict A_SETUP | 5 / 90 | 1 | 1 | 100% | 2.04 | 2.04 | Quality improved, sample too small |
| BTC-only check | 1 / 90 | 0 | 0 | 0% | 0 | 0 | 5 watch-only setups, no valid LTF execution |
| CLI smoke | 2 / 30 | 0 | 0 | 0% | 0 | 0 | Not meaningful due insufficient candles |

Current conclusion:
- Active V6 is live-safe but statistically under-sampled.
- Backtest runtime must be optimized before full-universe proof.
- Watch-only B setups are valuable for monitoring multi-day H1/H4 zones, but not execution alerts.
