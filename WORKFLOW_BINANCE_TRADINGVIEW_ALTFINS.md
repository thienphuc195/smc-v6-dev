# SMC WORKFLOW V5 - FINAL (PRODUCTION)

## SYSTEM OBJECTIVE
Tu dong quet, cham diem va phat tin hieu LIMIT ORDER theo SMC.
Dung HTF (H4/H1) de tim vung, LTF (M15/M5) de vao lenh sniper.
Toi uu SL nho, RR >= 2, phu hop margin x30.
Su dung Binance Futures + altFINS. Toi uu cho Python backtest.

## 1. DATA & SYNC
- Binance Futures (Primary):
  - OHLCV, Volume, OI, Taker ratio
- altFINS (Secondary):
  - Trend, RVOL, Discovery
- Binance lam Master Clock (dong bo nen)
- Khong dung TradingView / Funding

## 2. TIMEFRAMES
- Bias: D1
- HTF: H4, H1
- LTF: M15, M5

## 3. BIAS RULE
- D1 bullish -> LONG only
- D1 bearish -> SHORT only
- Nguoc bias -> NO TRADE

## 4. RANGE (D1 FIB)
- Discount: 0.0 -> 0.45
- Premium: 0.55 -> 1.0
- EQ: 0.45 -> 0.55 (NO TRADE)

VALID RULE:
- >= 80% chieu rong HTF POI nam trong zone hop le

## 5. POI TYPES (ENTRY)
1. BPR
2. Strong FVG
3. Breaker Block
4. OB (tag: extreme / fvg / decisional)
5. IFVG

## 6. POI DEFINITIONS (MACHINE)
BPR:
- Overlap >= 30% giua 2 FVG

Strong FVG:
- Body >= 1.5x median(20)
- Volume >= 1.5x SMA(20)
- Fill < 25%

Breaker:
- OB bi pha sau BOS + sweep

OB:
- Nen truoc displacement tao BOS
- Tag:
  - extreme
  - with_adjacent_fvg
  - decisional

## 7. HTF SCANNER
Filter:
- Volume >= 3M
- Dung bias
- Co HTF POI hop le

HTF Score:
- BPR +4
- Breaker +4
- OB strong +3
- FVG +2
- IFVG +1

Bonus:
- H4 +2
- Deep zone +1
- Sweep PDH/PDL +2
- Sweep EQH/EQL +2
- RVOL >1 +1 | >2 +2
- OI tang +1
- Volume spike +1
- Taker align +1

Threshold:
- >=6 -> Watchlist
- >=8 -> Strong Watchlist

## 8. REFINEMENT (EXECUTION TRIGGER)
Chi khi gia vao HTF POI:
- Scan M15 -> khong co thi scan M5
- Tim LTF POI cung huong
- LTF POI phai nam trong HTF zone
- Khong co LTF -> NO TRADE

## 9. ENTRY & PROTECTION
- Entry: LIMIT tai 50% LTF POI
  - OB / Breaker = Mean
  - FVG / BPR = CE
- Order Type: LIMIT
- Prefer POST_ONLY neu khong cross gia
- Pre-Entry Invalidation:
  - Gia xuyen Distal truoc khi cham Entry -> Cancel order
- Khong doi confirmation

## 10. STOP LOSS
- Distal LTF POI + ATR(M5)

ATR config:
- 0.5 / 0.7 / 1.0
Default = 0.7

## 11. TAKE PROFIT
TP1:
- Liquidity gan nhat (M15/H1)
- Close 50%, SL -> BE

TP2:
- PDH/PDL / EQH/EQL / swing H1/H4

TP3:
- External liquidity xa hon

## 12. RR FILTER
- RR >= 2 -> VALID
- < 2 -> NO TRADE

## 13. EXPIRATION & INVALIDATION
- HTF H4 = 40 bars
- HTF H1 = 50 bars
- LTF = 20 bars

Invalid neu:
- Qua han
- Gia cham >= 50% do sau POI

First return:
- Wick < 25% -> valid
- >= 50% -> invalid

## 14. FLOW (SOFT SCORE)
Chi check gan entry:

- OI tang +1
- Volume spike +1
- Taker align +1
- Retail khong crowded +1

## 15. FINAL SCORE
Final = HTF + LTF + Flow

LTF Score:
- BPR +4
- Breaker +4
- OB strong +3
- FVG +2
- IFVG +1

Threshold:
- >=7 -> ACTIVE
- >=9 -> STRONG
- <7 -> WATCHLIST

## 16. SIGNAL SELECTION
Moi pair 1 setup:
1. Score cao nhat
2. H4 > H1
3. M15 > M5
4. POI ranking

## 17. OUTPUT
[PAIR] - [BIAS]
State: ACTIVE / STRONG / WATCHLIST
HTF: [TF] - [POI] - [Score]
LTF: [TF] - [POI] - [Score]
Entry: [Price]
SL: [Price]
TP1: [Price]
TP2: [Price]
RR: [Value]

## 18. BACKTEST
2 phase:
- Phase 1: HTF scan
- Phase 2: LTF entry

Track:
- winrate
- RR
- drawdown
- expectancy
- theo POI
