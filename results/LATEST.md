# MES forward test - 2026-12-12 6:52 AM ET

## Heikin Ashi pullback (watch row 0: R:R 1, start 09:30)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Heikin Ashi pullback, 1m bars
Data: MES=F (6851 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-11 (NY time), 65 trading days
FORWARD TEST: only counting trades from 2026-10-09 on (45 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant       │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1   │ 'start 09:30' │ 62     │ '39'  │ '-337.75' │ '0.62'        │ '469.75' │ 6        │ '-200.25'               │
│ 1       │ 1   │ 'start 09:45' │ 59     │ '39'  │ '-279.25' │ '0.65'        │ '411.25' │ 5        │ '-193.00'               │
│ 2       │ 1.5 │ 'start 09:30' │ 60     │ '32'  │ '-315.00' │ '0.68'        │ '392.75' │ 4        │ '-260.00'               │
│ 3       │ 1.5 │ 'start 09:45' │ 58     │ '33'  │ '-227.25' │ '0.75'        │ '327.75' │ 5        │ '-158.50'               │
│ 4       │ 2   │ 'start 09:30' │ 57     │ '23'  │ '-476.50' │ '0.57'        │ '638.00' │ 4        │ '-411.50'               │
│ 5       │ 2   │ 'start 09:45' │ 55     │ '25'  │ '-313.75' │ '0.68'        │ '475.25' │ 5        │ '-232.50'               │
└─────────┴─────┴───────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 351 trades to trades_ha_1m_since_2026-10-09.csv
"Same-bar" = trades where one 1m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Opening Range Breakout (watch row 4: R:R 2, 15-min range)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Opening Range Breakout, 1m bars
Data: MES=F (0 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-11 (NY time), 65 trading days
FORWARD TEST: only counting trades from 2026-10-09 on (45 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant        │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1   │ '15-min range' │ 11     │ '55'  │ '-37.00'  │ '0.87'        │ '238.25' │ 0        │ '-37.00'                │
│ 1       │ 1   │ '30-min range' │ 6      │ '33'  │ '-134.50' │ '0.40'        │ '185.00' │ 0        │ '-134.50'               │
│ 2       │ 1.5 │ '15-min range' │ 11     │ '27'  │ '-197.00' │ '0.51'        │ '406.00' │ 0        │ '-197.00'               │
│ 3       │ 1.5 │ '30-min range' │ 6      │ '17'  │ '-194.50' │ '0.28'        │ '271.25' │ 0        │ '-194.50'               │
│ 4       │ 2   │ '15-min range' │ 11     │ '27'  │ '-125.75' │ '0.69'        │ '406.00' │ 0        │ '-125.75'               │
│ 5       │ 2   │ '30-min range' │ 6      │ '17'  │ '-168.25' │ '0.38'        │ '271.25' │ 0        │ '-168.25'               │
└─────────┴─────┴────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 51 trades to trades_orb_1m_since_2026-10-09.csv
"Same-bar" = trades where one 1m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Supply & demand zones - MNQ (watch row 1: R:R 2, 30-min chart) - started 2026-10-12
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Supply & demand zones (200 EMA), 5m bars
Max stop scaled x8.12 by typical first-15-min range 158.3 pts vs MES 19.5 pts: HA 65 pts, ORB 97.5 pts
Data: MNQ=F (1375 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-11 (NY time), 95 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬────────┬────────────────┬────────┬───────┬────────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R    │ Variant        │ Trades │ Win % │ Net $      │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼────────┼────────────────┼────────┼───────┼────────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 'push' │ '30-min chart' │ 12     │ '50'  │ '2992.50'  │ '4.41'        │ '361.50'  │ 0        │ '2992.50'               │
│ 1       │ 2      │ '30-min chart' │ 12     │ '50'  │ '3220.00'  │ '4.67'        │ '323.00'  │ 0        │ '3220.00'               │
│ 2       │ 3      │ '30-min chart' │ 12     │ '50'  │ '2878.50'  │ '4.28'        │ '361.50'  │ 0        │ '2878.50'               │
│ 3       │ 'push' │ '15-min chart' │ 20     │ '35'  │ '471.00'   │ '1.27'        │ '808.00'  │ 0        │ '471.00'                │
│ 4       │ 2      │ '15-min chart' │ 20     │ '35'  │ '-421.00'  │ '0.76'        │ '590.50'  │ 0        │ '-421.00'               │
│ 5       │ 3      │ '15-min chart' │ 20     │ '35'  │ '188.00'   │ '1.11'        │ '572.50'  │ 0        │ '188.00'                │
│ 6       │ 'push' │ '5-min chart'  │ 55     │ '25'  │ '-548.50'  │ '0.86'        │ '1383.00' │ 0        │ '-548.50'               │
│ 7       │ 2      │ '5-min chart'  │ 55     │ '29'  │ '-1094.50' │ '0.71'        │ '1356.50' │ 1        │ '-824.00'               │
│ 8       │ 3      │ '5-min chart'  │ 55     │ '27'  │ '-625.00'  │ '0.84'        │ '1443.00' │ 0        │ '-625.00'               │
└─────────┴────────┴────────────────┴────────┴───────┴────────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 261 trades to trades_mnq_sd_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## 3AM-range liquidity sweep - MES (watch row 4: sweep, R:R 1.5) - started 2026-10-12
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Data: MES=F (1375 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-11 (NY time), 95 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────┬────────┬───────┬────────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant    │ Trades │ Win % │ Net $      │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────┼────────┼───────┼────────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'breakout' │ 33     │ '42'  │ '259.00'   │ '1.19'        │ '467.75'  │ 0        │ '259.00'                │
│ 1       │ 2   │ 'breakout' │ 33     │ '39'  │ '631.50'   │ '1.45'        │ '610.25'  │ 0        │ '631.50'                │
│ 2       │ 1.5 │ 'retest'   │ 32     │ '34'  │ '288.50'   │ '1.32'        │ '317.00'  │ 0        │ '288.50'                │
│ 3       │ 2   │ 'retest'   │ 32     │ '25'  │ '132.25'   │ '1.12'        │ '448.00'  │ 0        │ '132.25'                │
│ 4       │ 1.5 │ 'sweep'    │ 30     │ '30'  │ '-911.25'  │ '0.37'        │ '980.25'  │ 2        │ '-833.75'               │
│ 5       │ 2   │ 'sweep'    │ 30     │ '20'  │ '-1188.75' │ '0.26'        │ '1226.75' │ 1        │ '-1135.00'              │
└─────────┴─────┴────────────┴────────┴───────┴────────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 190 trades to trades_ldn_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous-day high/low retest - MES (watch row 3: no trend filter, R:R 2) - started 2026-10-12
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Previous-day high/low break & retest + daily 9/21 EMA trend, 5m bars
Data: MES=F (0 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-11 (NY time), 95 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────────────────┬────────┬───────┬──────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                   │ Trades │ Win % │ Net $    │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────┼────────┼───────┼──────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'with daily trend filter' │ 7      │ '57'  │ '178.50' │ '1.73'        │ '146.50' │ 0        │ '178.50'                │
│ 1       │ 1.5 │ 'no trend filter'         │ 21     │ '48'  │ '189.25' │ '1.21'        │ '402.50' │ 0        │ '189.25'                │
│ 2       │ 2   │ 'with daily trend filter' │ 7      │ '57'  │ '323.50' │ '2.32'        │ '146.50' │ 0        │ '323.50'                │
│ 3       │ 2   │ 'no trend filter'         │ 21     │ '38'  │ '390.50' │ '1.41'        │ '402.50' │ 0        │ '390.50'                │
└─────────┴─────┴───────────────────────────┴────────┴───────┴──────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 56 trades to trades_pdh_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous-day high/low retest - MNQ (watch row 3: no trend filter, R:R 2) - started 2026-10-12
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Previous-day high/low break & retest + daily 9/21 EMA trend, 5m bars
Max stop scaled x8.01 by typical first-15-min range 158.3 pts vs MES 19.8 pts: HA 64 pts, ORB 96.25 pts
Data: MNQ=F (0 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-11 (NY time), 95 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────────────────┬────────┬───────┬──────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                   │ Trades │ Win % │ Net $    │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────┼────────┼───────┼──────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'with daily trend filter' │ 5      │ '60'  │ '292.50' │ '2.10'        │ '266.00' │ 0        │ '292.50'                │
│ 1       │ 1.5 │ 'no trend filter'         │ 14     │ '43'  │ '-58.00' │ '0.95'        │ '872.00' │ 0        │ '-58.00'                │
│ 2       │ 2   │ 'with daily trend filter' │ 5      │ '60'  │ '481.00' │ '2.81'        │ '266.00' │ 0        │ '481.00'                │
│ 3       │ 2   │ 'no trend filter'         │ 14     │ '43'  │ '308.50' │ '1.27'        │ '812.50' │ 0        │ '308.50'                │
└─────────┴─────┴───────────────────────────┴────────┴───────┴──────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 38 trades to trades_mnq_pdh_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## First-candle FVG, day entry - MNQ (watch row 2: 15-min range, 5-min gap, limit, R:R 2) - started 2026-10-12
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: First-candle range break with a fair value gap, then gap retest (5m data), 5m bars
Max stop scaled x8.01 by typical first-15-min range 158.3 pts vs MES 19.8 pts: HA 64 pts, ORB 96.25 pts
Data: MNQ=F (0 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-11 (NY time), 95 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────────────────────────────────────────────────┬────────┬───────┬────────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                                                │ Trades │ Win % │ Net $      │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────────────────────────────────────────────────┼────────┼───────┼────────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 3   │ 'SCALP: 5-min range, 1-min gap, engulf entry (his 3R)' │ 8      │ '13'  │ '-729.50'  │ '0.44'        │ '1063.00' │ 0        │ '-729.50'               │
│ 1       │ 2   │ 'SCALP: same, 2R'                                      │ 8      │ '13'  │ '-919.00'  │ '0.29'        │ '1063.00' │ 0        │ '-919.00'               │
│ 2       │ 2   │ 'DAY: 15-min range, 5-min gap, limit entry (his 2R)'   │ 16     │ '25'  │ '-1319.00' │ '0.56'        │ '1319.00' │ 0        │ '-1319.00'              │
│ 3       │ 3   │ 'DAY: same, 3R'                                        │ 16     │ '25'  │ '-1286.50' │ '0.57'        │ '1317.00' │ 0        │ '-1286.50'              │
└─────────┴─────┴────────────────────────────────────────────────────────┴────────┴───────┴────────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 48 trades to trades_mnq_fvgo_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous 1-hour candle continuation - MNQ, 1-min (watch row 0: his rules, 2R + break-even at 1.5R) - started 2026-10-12
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Previous 1-hour candle bias + 1m counter-trend failure (lower high / higher low), break of swing, 1m bars
Max stop scaled x7.38 by typical first-15-min range 164.3 pts vs MES 22.3 pts: HA 59 pts, ORB 88.5 pts
Data: MNQ=F (6850 new bars added to bars_mnq_1m.json)
      2026-09-09 to 2026-12-11 (NY time), 66 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────────────────────────────────────────────────────┬────────┬───────┬───────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                                                       │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────────────────────────────────────────┼────────┼───────┼───────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 2   │ '2R, break-even at 1.5R, current hour must agree (his rules)' │ 57     │ '37'  │ '251.50'  │ '1.08'        │ '778.00'  │ 0        │ '251.50'                │
│ 1       │ 2   │ '2R, no break-even move'                                      │ 57     │ '37'  │ '-55.00'  │ '0.98'        │ '1018.00' │ 0        │ '-55.00'                │
│ 2       │ 1.5 │ '1.5R, no break-even move'                                    │ 57     │ '44'  │ '-99.00'  │ '0.97'        │ '740.50'  │ 0        │ '-99.00'                │
│ 3       │ 2   │ '2R + break-even, no current-hour check'                      │ 103    │ '39'  │ '1261.50' │ '1.26'        │ '713.50'  │ 0        │ '1261.50'               │
└─────────┴─────┴───────────────────────────────────────────────────────────────┴────────┴───────┴───────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 274 trades to trades_mnq_hr1_1m_since_2026-10-12.csv
"Same-bar" = trades where one 1m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

# Confirmation tracks (same locked versions, other market)

## ORB on MNQ (watch row 4: R:R 2, 15-min range)
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Opening Range Breakout, 1m bars
Max stop scaled x7.38 by typical first-15-min range 164.3 pts vs MES 22.3 pts: HA 59 pts, ORB 88.5 pts
Data: MNQ=F (0 new bars added to bars_mnq_1m.json)
      2026-09-09 to 2026-12-11 (NY time), 66 trading days
FORWARD TEST: only counting trades from 2026-10-09 on (45 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant        │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1   │ '15-min range' │ 13     │ '46'  │ '-276.00' │ '0.74'        │ '579.50' │ 0        │ '-276.00'               │
│ 1       │ 1   │ '30-min range' │ 7      │ '43'  │ '-201.50' │ '0.67'        │ '451.00' │ 0        │ '-201.50'               │
│ 2       │ 1.5 │ '15-min range' │ 13     │ '46'  │ '-35.00'  │ '0.97'        │ '579.50' │ 0        │ '-35.00'                │
│ 3       │ 1.5 │ '30-min range' │ 7      │ '43'  │ '-155.00' │ '0.75'        │ '444.00' │ 0        │ '-155.00'               │
│ 4       │ 2   │ '15-min range' │ 13     │ '38'  │ '10.00'   │ '1.01'        │ '579.50' │ 0        │ '10.00'                 │
│ 5       │ 2   │ '30-min range' │ 7      │ '43'  │ '-14.50'  │ '0.98'        │ '444.00' │ 0        │ '-14.50'                │
└─────────┴─────┴────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 60 trades to trades_mnq_orb_1m_since_2026-10-09.csv
"Same-bar" = trades where one 1m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Supply & demand on MES (watch row 1: R:R 2, 30-min chart)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Supply & demand zones (200 EMA), 5m bars
Data: MES=F (0 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-11 (NY time), 95 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬────────┬────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R    │ Variant        │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼────────┼────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 'push' │ '30-min chart' │ 8      │ '25'  │ '576.50'  │ '2.97'        │ '153.50' │ 0        │ '576.50'                │
│ 1       │ 2      │ '30-min chart' │ 8      │ '25'  │ '730.25'  │ '3.49'        │ '153.50' │ 0        │ '730.25'                │
│ 2       │ 3      │ '30-min chart' │ 8      │ '25'  │ '695.25'  │ '3.37'        │ '153.50' │ 0        │ '695.25'                │
│ 3       │ 'push' │ '15-min chart' │ 22     │ '18'  │ '-627.75' │ '0.45'        │ '779.75' │ 0        │ '-627.75'               │
│ 4       │ 2      │ '15-min chart' │ 22     │ '18'  │ '-717.75' │ '0.37'        │ '887.25' │ 0        │ '-717.75'               │
│ 5       │ 3      │ '15-min chart' │ 22     │ '14'  │ '-840.25' │ '0.32'        │ '891.75' │ 0        │ '-840.25'               │
│ 6       │ 'push' │ '5-min chart'  │ 62     │ '32'  │ '1126.00' │ '1.71'        │ '236.00' │ 0        │ '1126.00'               │
│ 7       │ 2      │ '5-min chart'  │ 62     │ '35'  │ '998.50'  │ '1.58'        │ '380.50' │ 1        │ '1056.00'               │
│ 8       │ 3      │ '5-min chart'  │ 62     │ '29'  │ '488.50'  │ '1.25'        │ '756.50' │ 1        │ '564.75'                │
└─────────┴────────┴────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 276 trades to trades_sd_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## 3AM-range sweep on MNQ (watch row 4: sweep, R:R 1.5)
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x8.01 by typical first-15-min range 158.3 pts vs MES 19.8 pts: HA 64 pts, ORB 96.25 pts
Data: MNQ=F (0 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-11 (NY time), 95 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────┬────────┬───────┬───────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant    │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────┼────────┼───────┼───────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'breakout' │ 35     │ '34'  │ '-870.50' │ '0.81'        │ '2315.50' │ 0        │ '-870.50'               │
│ 1       │ 2   │ 'breakout' │ 35     │ '31'  │ '-820.00' │ '0.83'        │ '2315.50' │ 0        │ '-820.00'               │
│ 2       │ 1.5 │ 'retest'   │ 24     │ '33'  │ '-499.00' │ '0.77'        │ '892.00'  │ 0        │ '-499.00'               │
│ 3       │ 2   │ 'retest'   │ 24     │ '33'  │ '70.50'   │ '1.03'        │ '819.50'  │ 0        │ '70.50'                 │
│ 4       │ 1.5 │ 'sweep'    │ 32     │ '50'  │ '161.00'  │ '1.07'        │ '1214.00' │ 3        │ '596.00'                │
│ 5       │ 2   │ 'sweep'    │ 32     │ '44'  │ '219.00'  │ '1.08'        │ '1497.50' │ 1        │ '351.50'                │
└─────────┴─────┴────────────┴────────┴───────┴───────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 182 trades to trades_mnq_ldn_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## First-candle FVG day entry on MES (watch row 2: R:R 2)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: First-candle range break with a fair value gap, then gap retest (5m data), 5m bars
Data: MES=F (0 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-11 (NY time), 95 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────────────────────────────────────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                                                │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────────────────────────────────────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 3   │ 'SCALP: 5-min range, 1-min gap, engulf entry (his 3R)' │ 10     │ '10'  │ '-480.00' │ '0.23'        │ '541.00' │ 0        │ '-480.00'               │
│ 1       │ 2   │ 'SCALP: same, 2R'                                      │ 10     │ '20'  │ '-87.50'  │ '0.84'        │ '277.25' │ 0        │ '-87.50'                │
│ 2       │ 2   │ 'DAY: 15-min range, 5-min gap, limit entry (his 2R)'   │ 19     │ '26'  │ '-688.00' │ '0.49'        │ '840.75' │ 0        │ '-688.00'               │
│ 3       │ 3   │ 'DAY: same, 3R'                                        │ 19     │ '26'  │ '-371.75' │ '0.72'        │ '638.25' │ 0        │ '-371.75'               │
└─────────┴─────┴────────────────────────────────────────────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 58 trades to trades_fvgo_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous 1-hour candle continuation on MES, 1-min (watch row 0: his rules)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Previous 1-hour candle bias + 1m counter-trend failure (lower high / higher low), break of swing, 1m bars
Data: MES=F (0 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-11 (NY time), 65 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────────────────────────────────────────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                                                       │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────────────────────────────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 2   │ '2R, break-even at 1.5R, current hour must agree (his rules)' │ 31     │ '29'  │ '-200.75' │ '0.75'        │ '427.00' │ 0        │ '-200.75'               │
│ 1       │ 2   │ '2R, no break-even move'                                      │ 31     │ '32'  │ '-170.75' │ '0.80'        │ '456.75' │ 0        │ '-170.75'               │
│ 2       │ 1.5 │ '1.5R, no break-even move'                                    │ 31     │ '42'  │ '-117.00' │ '0.85'        │ '427.00' │ 0        │ '-117.00'               │
│ 3       │ 2   │ '2R + break-even, no current-hour check'                      │ 65     │ '38'  │ '278.75'  │ '1.19'        │ '391.75' │ 0        │ '278.75'                │
└─────────┴─────┴───────────────────────────────────────────────────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 158 trades to trades_hr1_1m_since_2026-10-12.csv
"Same-bar" = trades where one 1m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

# Filter tracks (locked 2026-10-10, started 2026-10-12) - compare the watched filter row to the 'none' row

## ORB + 200 EMA trend + skip choppy - MES, 1-min (watch filter: ema+chop)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Opening Range Breakout, 1m bars
Data: MES=F (0 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-11 (NY time), 65 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: 15-min range (R:R 2)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬───────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $     │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼───────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 10     │ 100    │ '20'  │ '-228.75' │ '0.44'        │ '406.00' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 6      │ 60     │ '33'  │ '-12.00'  │ '0.94'        │ '189.25' │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 0      │ 0      │ '-'   │ '0.00'    │ '0.00'        │ '0.00'   │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 10     │ 100    │ '20'  │ '-228.75' │ '0.44'        │ '406.00' │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 1      │ 10     │ '0'   │ '-50.75'  │ '0.00'        │ '50.75'  │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 0      │ 0      │ '-'   │ '0.00'    │ '0.00'        │ '0.00'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 0      │ 0      │ '-'   │ '0.00'    │ '0.00'        │ '0.00'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 10     │ 100    │ '20'  │ '-228.75' │ '0.44'        │ '406.00' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴───────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## ORB + 200 EMA trend + skip choppy - MNQ, 1-min (watch filter: ema+chop)
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Opening Range Breakout, 1m bars
Max stop scaled x7.38 by typical first-15-min range 164.3 pts vs MES 22.3 pts: HA 59 pts, ORB 88.5 pts
Data: MNQ=F (0 new bars added to bars_mnq_1m.json)
      2026-09-09 to 2026-12-11 (NY time), 66 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: 15-min range (R:R 2)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬───────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $     │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼───────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 13     │ 100    │ '38'  │ '10.00'   │ '1.01'        │ '579.50' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 7      │ 54     │ '43'  │ '42.50'   │ '1.07'        │ '410.50' │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 2      │ 15     │ '50'  │ '-108.50' │ '0.30'        │ '154.00' │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 11     │ 85     │ '45'  │ '320.50'  │ '1.37'        │ '450.00' │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 2      │ 15     │ '100' │ '375.50'  │ 'inf'         │ '0.00'   │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 1      │ 8      │ '100' │ '45.50'   │ 'inf'         │ '0.00'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 1      │ 8      │ '100' │ '45.50'   │ 'inf'         │ '0.00'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 13     │ 100    │ '38'  │ '10.00'   │ '1.01'        │ '579.50' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴───────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## 3AM-range sweep + VWAP side - MES (watch filter: vwap)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Data: MES=F (0 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-11 (NY time), 95 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: sweep (R:R 1.5)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬───────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $     │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼───────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 30     │ 100    │ '30'  │ '-911.25' │ '0.37'        │ '980.25' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 3      │ 10     │ '0'   │ '-277.25' │ '0.00'        │ '277.25' │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 8      │ 27     │ '25'  │ '-163.50' │ '0.43'        │ '215.25' │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 9      │ 30     │ '22'  │ '-759.25' │ '0.16'        │ '900.25' │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 15     │ 50     │ '33'  │ '-471.25' │ '0.37'        │ '574.25' │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 1      │ 3      │ '0'   │ '-78.25'  │ '0.00'        │ '78.25'  │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 3      │ 10     │ '0'   │ '-149.75' │ '0.00'        │ '149.75' │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 30     │ 100    │ '30'  │ '-911.25' │ '0.37'        │ '980.25' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴───────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## 3AM-range sweep + VWAP side - MNQ (watch filter: vwap)
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x8.01 by typical first-15-min range 158.3 pts vs MES 19.8 pts: HA 64 pts, ORB 96.25 pts
Data: MNQ=F (0 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-11 (NY time), 95 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: sweep (R:R 1.5)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬───────────┬───────────────┬───────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $     │ Profit factor │ Max DD $  │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼───────────┼───────────────┼───────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 32     │ 100    │ '50'  │ '161.00'  │ '1.07'        │ '1214.00' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 2      │ 6      │ '50'  │ '-13.50'  │ '0.85'        │ '90.00'   │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 5      │ 16     │ '20'  │ '-537.50' │ '0.12'        │ '614.00'  │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 11     │ 34     │ '36'  │ '-362.50' │ '0.74'        │ '980.00'  │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 10     │ 31     │ '60'  │ '106.50'  │ '1.21'        │ '508.00'  │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 0      │ 0      │ '-'   │ '0.00'    │ '0.00'        │ '0.00'    │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 1      │ 3      │ '0'   │ '-205.00' │ '0.00'        │ '205.00'  │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 32     │ 100    │ '50'  │ '161.00'  │ '1.07'        │ '1214.00' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴───────────┴───────────────┴───────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## Previous 1-hour candle + 200 EMA trend - MNQ, 1-min (watch filter: ema)
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Previous 1-hour candle bias + 1m counter-trend failure (lower high / higher low), break of swing, 1m bars
Max stop scaled x7.38 by typical first-15-min range 164.3 pts vs MES 22.3 pts: HA 59 pts, ORB 88.5 pts
Data: MNQ=F (0 new bars added to bars_mnq_1m.json)
      2026-09-09 to 2026-12-11 (NY time), 66 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: 2R, break-even at 1.5R, current hour must agree (his rules) (R:R 2)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬──────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $    │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼──────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 57     │ 100    │ '37'  │ '251.50' │ '1.08'        │ '778.00' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 40     │ 70     │ '40'  │ '239.00' │ '1.10'        │ '826.00' │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 31     │ 54     │ '32'  │ '-36.50' │ '0.98'        │ '614.00' │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 41     │ 72     │ '41'  │ '516.50' │ '1.25'        │ '461.50' │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 18     │ 32     │ '33'  │ '-12.50' │ '0.99'        │ '322.00' │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 13     │ 23     │ '38'  │ '4.50'   │ '1.00'        │ '402.50' │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 13     │ 23     │ '31'  │ '118.00' │ '1.19'        │ '238.50' │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 53     │ 93     │ '38'  │ '347.00' │ '1.12'        │ '704.50' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴──────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## Previous 1-hour candle + 200 EMA trend - MES, 1-min (watch filter: ema)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Previous 1-hour candle bias + 1m counter-trend failure (lower high / higher low), break of swing, 1m bars
Data: MES=F (0 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-11 (NY time), 65 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: 2R, break-even at 1.5R, current hour must agree (his rules) (R:R 2)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬───────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $     │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼───────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 31     │ 100    │ '29'  │ '-200.75' │ '0.75'        │ '427.00' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 24     │ 77     │ '25'  │ '-204.25' │ '0.66'        │ '333.00' │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 18     │ 58     │ '28'  │ '-169.75' │ '0.63'        │ '234.00' │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 27     │ 87     │ '26'  │ '-260.25' │ '0.63'        │ '427.00' │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 15     │ 48     │ '27'  │ '-251.25' │ '0.51'        │ '337.25' │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 10     │ 32     │ '20'  │ '-193.75' │ '0.45'        │ '235.75' │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 10     │ 32     │ '40'  │ '-51.25'  │ '0.84'        │ '137.25' │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 29     │ 94     │ '31'  │ '-144.25' │ '0.80'        │ '370.50' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴───────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

# $100 ETF tracks - fractional shares, $0 commission (locked 2026-10-23, started 2026-10-26). Net $ on a $100 account = % return

## 3AM-range sweep - QQQ (watch row 4: sweep, R:R 1.5)
```

Market: QQQ (Nasdaq-100 ETF), $100 account = 0.140 shares (fractional), $0.14 per $1 move
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x0.19 by typical first-15-min range 3.8 pts vs MES 19.8 pts: HA 1.5 pts, ORB 2.25 pts
Data: QQQ (913 new bars added to bars_qqq_5m.json)
      2026-07-31 to 2026-12-11 (NY time), 94 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (34 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

┌─────────┬─────┬────────────┬────────┬───────┬─────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant    │ Trades │ Win % │ Net $   │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────┼────────┼───────┼─────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'breakout' │ 23     │ '26'  │ '-3.58' │ '0.44'        │ '3.99'   │ 0        │ '-3.58'                 │
│ 1       │ 2   │ 'breakout' │ 23     │ '26'  │ '-2.66' │ '0.58'        │ '3.20'   │ 0        │ '-2.66'                 │
│ 2       │ 1.5 │ 'retest'   │ 18     │ '50'  │ '1.21'  │ '1.60'        │ '0.74'   │ 1        │ '1.25'                  │
│ 3       │ 2   │ 'retest'   │ 18     │ '44'  │ '1.46'  │ '1.64'        │ '0.86'   │ 1        │ '1.51'                  │
│ 4       │ 1.5 │ 'sweep'    │ 22     │ '45'  │ '-0.21' │ '0.93'        │ '2.05'   │ 1        │ '0.01'                  │
│ 5       │ 2   │ 'sweep'    │ 22     │ '36'  │ '-0.94' │ '0.72'        │ '2.31'   │ 0        │ '-0.94'                 │
└─────────┴─────┴────────────┴────────┴───────┴─────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 126 trades to trades_qqq_ldn_5m_since_2026-10-26.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## 3AM-range sweep - SPY (watch row 4: sweep, R:R 1.5)
```

Market: SPY (S&P 500 ETF), $100 account = 0.131 shares (fractional), $0.13 per $1 move
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x0.10 by typical first-15-min range 1.9 pts vs MES 19.8 pts: HA 0.75 pts, ORB 1.25 pts
Data: SPY (898 new bars added to bars_spy_5m.json)
      2026-07-31 to 2026-12-11 (NY time), 94 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (34 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

┌─────────┬─────┬────────────┬────────┬───────┬─────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant    │ Trades │ Win % │ Net $   │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────┼────────┼───────┼─────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'breakout' │ 25     │ '48'  │ '1.10'  │ '1.47'        │ '1.53'   │ 0        │ '1.10'                  │
│ 1       │ 2   │ 'breakout' │ 25     │ '40'  │ '1.59'  │ '1.62'        │ '1.70'   │ 0        │ '1.59'                  │
│ 2       │ 1.5 │ 'retest'   │ 26     │ '35'  │ '0.02'  │ '1.01'        │ '1.24'   │ 0        │ '0.02'                  │
│ 3       │ 2   │ 'retest'   │ 26     │ '23'  │ '-0.22' │ '0.92'        │ '1.36'   │ 0        │ '-0.22'                 │
│ 4       │ 1.5 │ 'sweep'    │ 22     │ '45'  │ '-0.71' │ '0.73'        │ '1.80'   │ 0        │ '-0.71'                 │
│ 5       │ 2   │ 'sweep'    │ 22     │ '32'  │ '-1.55' │ '0.48'        │ '2.01'   │ 0        │ '-1.55'                 │
└─────────┴─────┴────────────┴────────┴───────┴─────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 146 trades to trades_spy_ldn_5m_since_2026-10-26.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## 3AM-range sweep + VWAP side - QQQ (watch filter: vwap)
```

Market: QQQ (Nasdaq-100 ETF), $100 account = 0.140 shares (fractional), $0.14 per $1 move
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x0.19 by typical first-15-min range 3.8 pts vs MES 19.8 pts: HA 1.5 pts, ORB 2.25 pts
Data: QQQ (1 new bars added to bars_qqq_5m.json)
      2026-07-31 to 2026-12-11 (NY time), 94 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (34 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

Filter test on the forward-test row: sweep (R:R 1.5)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬─────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $   │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼─────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 22     │ 100    │ '45'  │ '-0.21' │ '0.93'        │ '2.05'   │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 0      │ 0      │ '-'   │ '0.00'  │ '0.00'        │ '0.00'   │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 8      │ 36     │ '50'  │ '0.49'  │ '1.58'        │ '0.54'   │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 5      │ 23     │ '20'  │ '-0.88' │ '0.31'        │ '1.07'   │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 7      │ 32     │ '57'  │ '-0.17' │ '0.79'        │ '0.81'   │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 0      │ 0      │ '-'   │ '0.00'  │ '0.00'        │ '0.00'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 3      │ 14     │ '67'  │ '0.11'  │ '1.50'        │ '0.22'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 22     │ 100    │ '45'  │ '-0.21' │ '0.93'        │ '2.05'   │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴─────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## 3AM-range sweep + VWAP side - SPY (watch filter: vwap)
```

Market: SPY (S&P 500 ETF), $100 account = 0.131 shares (fractional), $0.13 per $1 move
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x0.10 by typical first-15-min range 1.9 pts vs MES 19.8 pts: HA 0.75 pts, ORB 1.25 pts
Data: SPY (1 new bars added to bars_spy_5m.json)
      2026-07-31 to 2026-12-11 (NY time), 94 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (34 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

Filter test on the forward-test row: sweep (R:R 1.5)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬─────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $   │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼─────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 22     │ 100    │ '45'  │ '-0.71' │ '0.73'        │ '1.80'   │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 4      │ 18     │ '75'  │ '0.23'  │ '2.21'        │ '0.19'   │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 7      │ 32     │ '43'  │ '-0.55' │ '0.52'        │ '1.00'   │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 6      │ 27     │ '17'  │ '-1.48' │ '0.15'        │ '1.74'   │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 10     │ 45     │ '30'  │ '-1.18' │ '0.25'        │ '1.19'   │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 2      │ 9      │ '50'  │ '-0.09' │ '0.54'        │ '0.19'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 4      │ 18     │ '0'   │ '-1.15' │ '0.00'        │ '1.15'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 22     │ 100    │ '45'  │ '-0.71' │ '0.73'        │ '1.80'   │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴─────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## ORB 15-min, 2R + trend & skip choppy - SPY, 5-min (watch filter: ema+chop)
```

Market: SPY (S&P 500 ETF), $100 account = 0.131 shares (fractional), $0.13 per $1 move
Strategy: Opening Range Breakout, 5m bars
Max stop scaled x0.10 by typical first-15-min range 1.9 pts vs MES 19.8 pts: HA 0.75 pts, ORB 1.25 pts
Data: SPY (1 new bars added to bars_spy_5m.json)
      2026-07-31 to 2026-12-11 (NY time), 94 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (34 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

Filter test on the forward-test row: 15-min range (R:R 2)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $  │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 2      │ 100    │ '100' │ '0.53' │ 'inf'         │ '0.00'   │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 2      │ 100    │ '100' │ '0.53' │ 'inf'         │ '0.00'   │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 0      │ 0      │ '-'   │ '0.00' │ '0.00'        │ '0.00'   │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 2      │ 100    │ '100' │ '0.53' │ 'inf'         │ '0.00'   │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 2      │ 100    │ '100' │ '0.53' │ 'inf'         │ '0.00'   │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 2      │ 100    │ '100' │ '0.53' │ 'inf'         │ '0.00'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 0      │ 0      │ '-'   │ '0.00' │ '0.00'        │ '0.00'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 2      │ 100    │ '100' │ '0.53' │ 'inf'         │ '0.00'   │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## ORB 15-min, 2R + trend & skip choppy - QQQ, 5-min (watch filter: ema+chop)
```

Market: QQQ (Nasdaq-100 ETF), $100 account = 0.140 shares (fractional), $0.14 per $1 move
Strategy: Opening Range Breakout, 5m bars
Max stop scaled x0.19 by typical first-15-min range 3.8 pts vs MES 19.8 pts: HA 1.5 pts, ORB 2.25 pts
Data: QQQ (1 new bars added to bars_qqq_5m.json)
      2026-07-31 to 2026-12-11 (NY time), 94 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (34 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

Filter test on the forward-test row: 15-min range (R:R 2)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬─────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $   │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼─────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 3      │ 100    │ '0'   │ '-0.88' │ '0.00'        │ '0.88'   │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 1      │ 33     │ '0'   │ '-0.27' │ '0.00'        │ '0.27'   │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 1      │ 33     │ '0'   │ '-0.27' │ '0.00'        │ '0.27'   │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 3      │ 100    │ '0'   │ '-0.88' │ '0.00'        │ '0.88'   │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 0      │ 0      │ '-'   │ '0.00'  │ '0.00'        │ '0.00'   │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 0      │ 0      │ '-'   │ '0.00'  │ '0.00'        │ '0.00'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 0      │ 0      │ '-'   │ '0.00'  │ '0.00'        │ '0.00'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 3      │ 100    │ '0'   │ '-0.88' │ '0.00'        │ '0.88'   │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴─────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

# $100 ETF tracks, round 2 - previous-day high/low retest (locked 2026-11-07, started 2026-11-09)

## Previous-day high/low retest - SPY (watch row 3: no trend filter, R:R 2)
```

Market: SPY (S&P 500 ETF), $100 account = 0.131 shares (fractional), $0.13 per $1 move
Strategy: Previous-day high/low break & retest + daily 9/21 EMA trend, 5m bars
Max stop scaled x0.10 by typical first-15-min range 1.9 pts vs MES 19.8 pts: HA 0.75 pts, ORB 1.25 pts
Data: SPY (1 new bars added to bars_spy_5m.json)
      2026-07-31 to 2026-12-11 (NY time), 94 trading days
FORWARD TEST: only counting trades from 2026-11-09 on (24 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

┌─────────┬─────┬───────────────────────────┬────────┬───────┬────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                   │ Trades │ Win % │ Net $  │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────┼────────┼───────┼────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'with daily trend filter' │ 6      │ '50'  │ '0.89' │ '3.06'        │ '0.35'   │ 0        │ '0.89'                  │
│ 1       │ 1.5 │ 'no trend filter'         │ 12     │ '42'  │ '0.49' │ '1.35'        │ '0.78'   │ 0        │ '0.49'                  │
│ 2       │ 2   │ 'with daily trend filter' │ 6      │ '50'  │ '1.33' │ '4.08'        │ '0.35'   │ 0        │ '1.33'                  │
│ 3       │ 2   │ 'no trend filter'         │ 12     │ '42'  │ '1.19' │ '1.85'        │ '0.78'   │ 0        │ '1.19'                  │
└─────────┴─────┴───────────────────────────┴────────┴───────┴────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 36 trades to trades_spy_pdh_5m_since_2026-11-09.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous-day high/low retest - QQQ (watch row 3: no trend filter, R:R 2)
```

Market: QQQ (Nasdaq-100 ETF), $100 account = 0.140 shares (fractional), $0.14 per $1 move
Strategy: Previous-day high/low break & retest + daily 9/21 EMA trend, 5m bars
Max stop scaled x0.19 by typical first-15-min range 3.8 pts vs MES 19.8 pts: HA 1.5 pts, ORB 2.25 pts
Data: QQQ (1 new bars added to bars_qqq_5m.json)
      2026-07-31 to 2026-12-11 (NY time), 94 trading days
FORWARD TEST: only counting trades from 2026-11-09 on (24 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

┌─────────┬─────┬───────────────────────────┬────────┬───────┬─────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                   │ Trades │ Win % │ Net $   │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────┼────────┼───────┼─────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'with daily trend filter' │ 4      │ '50'  │ '0.08'  │ '1.19'        │ '0.27'   │ 0        │ '0.08'                  │
│ 1       │ 1.5 │ 'no trend filter'         │ 8      │ '38'  │ '-0.48' │ '0.65'        │ '1.16'   │ 0        │ '-0.48'                 │
│ 2       │ 2   │ 'with daily trend filter' │ 4      │ '50'  │ '0.26'  │ '1.59'        │ '0.27'   │ 0        │ '0.26'                  │
│ 3       │ 2   │ 'no trend filter'         │ 8      │ '38'  │ '-0.18' │ '0.87'        │ '1.09'   │ 0        │ '-0.18'                 │
└─────────┴─────┴───────────────────────────┴────────┴───────┴─────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 24 trades to trades_qqq_pdh_5m_since_2026-11-09.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

# Exit tracks (locked 2026-10-10, started 2026-10-12) - compare the watched exit row to the 'fixed' row

## First-candle FVG day entry + trailing stop - MNQ (watch exit: trail)
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: First-candle range break with a fair value gap, then gap retest (5m data), 5m bars
Max stop scaled x8.01 by typical first-15-min range 158.3 pts vs MES 19.8 pts: HA 64 pts, ORB 96.25 pts
Data: MNQ=F (0 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-11 (NY time), 95 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Exit test on the forward-test row: DAY: 15-min range, 5-min gap, limit entry (his 2R) (R:R 2)

┌─────────┬──────────┬─────────────────────────────────────┬────────┬───────┬────────────┬───────────────┬───────────┬──────────────┐
│ (index) │ Exit     │ What                                │ Trades │ Win % │ Net $      │ Profit factor │ Max DD $  │ Best trade $ │
├─────────┼──────────┼─────────────────────────────────────┼────────┼───────┼────────────┼───────────────┼───────────┼──────────────┤
│ 0       │ 'fixed'  │ 'strategy exit (as forward-tested)' │ 16     │ '25'  │ '-1319.00' │ '0.56'        │ '1319.00' │ '622.00'     │
│ 1       │ 'be'     │ 'same target, break-even at +1R'    │ 16     │ '25'  │ '-1119.50' │ '0.60'        │ '1119.50' │ '622.00'     │
│ 2       │ 'trim'   │ 'half off at +1R, rest to target'   │ 16     │ '31'  │ '-1238.25' │ '0.56'        │ '1238.25' │ '466.00'     │
│ 3       │ 'runner' │ 'half off at +1R, rest trails 1R'   │ 16     │ '31'  │ '-1329.50' │ '0.52'        │ '1329.50' │ '430.00'     │
│ 4       │ 'trail'  │ 'no target, trail 1R after +1R'     │ 16     │ '31'  │ '-1302.00' │ '0.53'        │ '1302.00' │ '543.50'     │
│ 5       │ 'hold'   │ 'no target, hold to end of day'     │ 16     │ '25'  │ '-1286.50' │ '0.57'        │ '1317.00' │ '654.50'     │
└─────────┴──────────┴─────────────────────────────────────┴────────┴───────┴────────────┴───────────────┴───────────┴──────────────┘
An exit is only worth switching to if it beats the strategy exit on BOTH markets (and 1m + 5m where tested).

```

## First-candle FVG day entry + trailing stop - MES (watch exit: trail)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: First-candle range break with a fair value gap, then gap retest (5m data), 5m bars
Data: MES=F (0 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-11 (NY time), 95 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Exit test on the forward-test row: DAY: 15-min range, 5-min gap, limit entry (his 2R) (R:R 2)

┌─────────┬──────────┬─────────────────────────────────────┬────────┬───────┬────────────┬───────────────┬───────────┬──────────────┐
│ (index) │ Exit     │ What                                │ Trades │ Win % │ Net $      │ Profit factor │ Max DD $  │ Best trade $ │
├─────────┼──────────┼─────────────────────────────────────┼────────┼───────┼────────────┼───────────────┼───────────┼──────────────┤
│ 0       │ 'fixed'  │ 'strategy exit (as forward-tested)' │ 19     │ '26'  │ '-688.00'  │ '0.49'        │ '840.75'  │ '238.00'     │
│ 1       │ 'be'     │ 'same target, break-even at +1R'    │ 19     │ '21'  │ '-565.50'  │ '0.52'        │ '718.25'  │ '238.00'     │
│ 2       │ 'trim'   │ 'half off at +1R, rest to target'   │ 19     │ '37'  │ '-573.63'  │ '0.51'        │ '669.50'  │ '178.00'     │
│ 3       │ 'runner' │ 'half off at +1R, rest trails 1R'   │ 19     │ '32'  │ '-899.88'  │ '0.36'        │ '961.38'  │ '194.25'     │
│ 4       │ 'trail'  │ 'no target, trail 1R after +1R'     │ 19     │ '26'  │ '-1218.00' │ '0.30'        │ '1302.00' │ '270.50'     │
│ 5       │ 'hold'   │ 'no target, hold to end of day'     │ 19     │ '21'  │ '-1251.75' │ '0.34'        │ '1458.25' │ '336.75'     │
└─────────┴──────────┴─────────────────────────────────────┴────────┴───────┴────────────┴───────────────┴───────────┴──────────────┘
An exit is only worth switching to if it beats the strategy exit on BOTH markets (and 1m + 5m where tested).

```

_Pass rules (set in advance): 30+ trades, profit factor above 1.3, positive on BOTH markets._
