# MES forward test - 2026-12-25 9:24 PM ET

## Heikin Ashi pullback (watch row 0: R:R 1, start 09:30)
```
  (skipped one 7-day chunk for MES=F: no data returned)

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Heikin Ashi pullback, 1m bars
Data: MES=F (4668 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-24 (NY time), 74 trading days
FORWARD TEST: only counting trades from 2026-10-09 on (54 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant       │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1   │ 'start 09:30' │ 77     │ '43'  │ '-294.00' │ '0.71'        │ '468.50' │ 6        │ '-156.50'               │
│ 1       │ 1   │ 'start 09:45' │ 74     │ '43'  │ '-235.50' │ '0.75'        │ '410.00' │ 5        │ '-149.25'               │
│ 2       │ 1.5 │ 'start 09:30' │ 76     │ '36'  │ '-274.50' │ '0.77'        │ '391.50' │ 4        │ '-219.50'               │
│ 3       │ 1.5 │ 'start 09:45' │ 74     │ '36'  │ '-186.75' │ '0.83'        │ '327.75' │ 5        │ '-118.00'               │
│ 4       │ 2   │ 'start 09:30' │ 72     │ '28'  │ '-395.25' │ '0.70'        │ '633.00' │ 4        │ '-330.25'               │
│ 5       │ 2   │ 'start 09:45' │ 70     │ '30'  │ '-232.50' │ '0.80'        │ '470.25' │ 5        │ '-151.25'               │
└─────────┴─────┴───────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 443 trades to trades_ha_1m_since_2026-10-09.csv
"Same-bar" = trades where one 1m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Opening Range Breakout (watch row 4: R:R 2, 15-min range)
```
  (skipped one 7-day chunk for MES=F: no data returned)

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Opening Range Breakout, 1m bars
Data: MES=F (0 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-24 (NY time), 74 trading days
FORWARD TEST: only counting trades from 2026-10-09 on (54 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant        │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1   │ '15-min range' │ 13     │ '54'  │ '-41.00'  │ '0.88'        │ '238.25' │ 0        │ '-41.00'                │
│ 1       │ 1   │ '30-min range' │ 6      │ '33'  │ '-134.50' │ '0.40'        │ '185.00' │ 0        │ '-134.50'               │
│ 2       │ 1.5 │ '15-min range' │ 13     │ '31'  │ '-171.00' │ '0.63'        │ '406.00' │ 0        │ '-171.00'               │
│ 3       │ 1.5 │ '30-min range' │ 6      │ '17'  │ '-194.50' │ '0.28'        │ '271.25' │ 0        │ '-194.50'               │
│ 4       │ 2   │ '15-min range' │ 13     │ '23'  │ '-251.00' │ '0.53'        │ '406.00' │ 0        │ '-251.00'               │
│ 5       │ 2   │ '30-min range' │ 6      │ '17'  │ '-168.25' │ '0.38'        │ '271.25' │ 0        │ '-168.25'               │
└─────────┴─────┴────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 57 trades to trades_orb_1m_since_2026-10-09.csv
"Same-bar" = trades where one 1m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Supply & demand zones - MNQ (watch row 1: R:R 2, 30-min chart) - started 2026-10-12
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Supply & demand zones (200 EMA), 5m bars
Max stop scaled x7.89 by typical first-15-min range 159.8 pts vs MES 20.3 pts: HA 63 pts, ORB 94.75 pts
Data: MNQ=F (939 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-24 (NY time), 104 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (53 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬────────┬────────────────┬────────┬───────┬────────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R    │ Variant        │ Trades │ Win % │ Net $      │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼────────┼────────────────┼────────┼───────┼────────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 'push' │ '30-min chart' │ 16     │ '38'  │ '2270.00'  │ '2.42'        │ '691.50'  │ 0        │ '2270.00'               │
│ 1       │ 2      │ '30-min chart' │ 16     │ '38'  │ '2497.50'  │ '2.56'        │ '691.50'  │ 0        │ '2497.50'               │
│ 2       │ 3      │ '30-min chart' │ 16     │ '38'  │ '2155.50'  │ '2.35'        │ '691.50'  │ 0        │ '2155.50'               │
│ 3       │ 'push' │ '15-min chart' │ 24     │ '33'  │ '528.50'   │ '1.25'        │ '922.50'  │ 0        │ '528.50'                │
│ 4       │ 2      │ '15-min chart' │ 24     │ '33'  │ '-596.50'  │ '0.71'        │ '922.50'  │ 0        │ '-596.50'               │
│ 5       │ 3      │ '15-min chart' │ 24     │ '33'  │ '97.50'    │ '1.05'        │ '922.50'  │ 0        │ '97.50'                 │
│ 6       │ 'push' │ '5-min chart'  │ 59     │ '25'  │ '-578.50'  │ '0.86'        │ '1506.50' │ 0        │ '-578.50'               │
│ 7       │ 2      │ '5-min chart'  │ 59     │ '29'  │ '-1236.00' │ '0.69'        │ '1279.00' │ 1        │ '-965.50'               │
│ 8       │ 3      │ '5-min chart'  │ 59     │ '27'  │ '-688.50'  │ '0.83'        │ '1367.00' │ 0        │ '-688.50'               │
└─────────┴────────┴────────────────┴────────┴───────┴────────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 297 trades to trades_mnq_sd_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## 3AM-range liquidity sweep - MES (watch row 4: sweep, R:R 1.5) - started 2026-10-12
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Data: MES=F (940 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-24 (NY time), 104 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (53 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────┬────────┬───────┬────────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant    │ Trades │ Win % │ Net $      │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────┼────────┼───────┼────────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'breakout' │ 40     │ '45'  │ '513.75'   │ '1.32'        │ '487.50'  │ 0        │ '513.75'                │
│ 1       │ 2   │ 'breakout' │ 40     │ '40'  │ '845.00'   │ '1.49'        │ '606.50'  │ 0        │ '845.00'                │
│ 2       │ 1.5 │ 'retest'   │ 37     │ '32'  │ '96.00'    │ '1.08'        │ '317.50'  │ 0        │ '96.00'                 │
│ 3       │ 2   │ 'retest'   │ 37     │ '24'  │ '-22.75'   │ '0.98'        │ '446.75'  │ 0        │ '-22.75'                │
│ 4       │ 1.5 │ 'sweep'    │ 36     │ '28'  │ '-1040.75' │ '0.39'        │ '1172.25' │ 2        │ '-959.50'               │
│ 5       │ 2   │ 'sweep'    │ 36     │ '19'  │ '-1274.50' │ '0.31'        │ '1464.25' │ 1        │ '-1220.75'              │
└─────────┴─────┴────────────┴────────┴───────┴────────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 226 trades to trades_ldn_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous-day high/low retest - MES (watch row 3: no trend filter, R:R 2) - started 2026-10-12
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Previous-day high/low break & retest + daily 9/21 EMA trend, 5m bars
Data: MES=F (0 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-24 (NY time), 104 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (53 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                   │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'with daily trend filter' │ 11     │ '73'  │ '760.50'  │ '4.11'        │ '146.50' │ 0        │ '760.50'                │
│ 1       │ 1.5 │ 'no trend filter'         │ 25     │ '56'  │ '588.75'  │ '1.66'        │ '402.50' │ 0        │ '588.75'                │
│ 2       │ 2   │ 'with daily trend filter' │ 11     │ '73'  │ '1101.75' │ '5.50'        │ '146.50' │ 0        │ '1101.75'               │
│ 3       │ 2   │ 'no trend filter'         │ 25     │ '48'  │ '932.50'  │ '1.98'        │ '402.50' │ 0        │ '932.50'                │
└─────────┴─────┴───────────────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 72 trades to trades_pdh_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous-day high/low retest - MNQ (watch row 3: no trend filter, R:R 2) - started 2026-10-12
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Previous-day high/low break & retest + daily 9/21 EMA trend, 5m bars
Max stop scaled x7.89 by typical first-15-min range 159.8 pts vs MES 20.3 pts: HA 63 pts, ORB 94.75 pts
Data: MNQ=F (0 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-24 (NY time), 104 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (53 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                   │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'with daily trend filter' │ 5      │ '60'  │ '289.50'  │ '2.09'        │ '264.50' │ 0        │ '289.50'                │
│ 1       │ 1.5 │ 'no trend filter'         │ 15     │ '40'  │ '-167.00' │ '0.87'        │ '980.50' │ 0        │ '-167.00'               │
│ 2       │ 2   │ 'with daily trend filter' │ 5      │ '60'  │ '476.50'  │ '2.80'        │ '264.50' │ 0        │ '476.50'                │
│ 3       │ 2   │ 'no trend filter'         │ 15     │ '40'  │ '198.50'  │ '1.16'        │ '921.00' │ 0        │ '198.50'                │
└─────────┴─────┴───────────────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 40 trades to trades_mnq_pdh_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## First-candle FVG, day entry - MNQ (watch row 2: 15-min range, 5-min gap, limit, R:R 2) - started 2026-10-12
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: First-candle range break with a fair value gap, then gap retest (5m data), 5m bars
Max stop scaled x7.89 by typical first-15-min range 159.8 pts vs MES 20.3 pts: HA 63 pts, ORB 94.75 pts
Data: MNQ=F (0 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-24 (NY time), 104 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (53 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────────────────────────────────────────────────┬────────┬───────┬────────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                                                │ Trades │ Win % │ Net $      │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────────────────────────────────────────────────┼────────┼───────┼────────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 3   │ 'SCALP: 5-min range, 1-min gap, engulf entry (his 3R)' │ 9      │ '11'  │ '-937.00'  │ '0.38'        │ '1270.50' │ 0        │ '-937.00'               │
│ 1       │ 2   │ 'SCALP: same, 2R'                                      │ 9      │ '11'  │ '-1126.50' │ '0.25'        │ '1270.50' │ 0        │ '-1126.50'              │
│ 2       │ 2   │ 'DAY: 15-min range, 5-min gap, limit entry (his 2R)'   │ 19     │ '26'  │ '-1125.00' │ '0.66'        │ '1595.00' │ 0        │ '-1125.00'              │
│ 3       │ 3   │ 'DAY: same, 3R'                                        │ 19     │ '26'  │ '-854.00'  │ '0.74'        │ '1593.00' │ 0        │ '-854.00'               │
└─────────┴─────┴────────────────────────────────────────────────────────┴────────┴───────┴────────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 56 trades to trades_mnq_fvgo_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous 1-hour candle continuation - MNQ, 1-min (watch row 0: his rules, 2R + break-even at 1.5R) - started 2026-10-12
```
  (skipped one 7-day chunk for MNQ=F: no data returned)

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Previous 1-hour candle bias + 1m counter-trend failure (lower high / higher low), break of swing, 1m bars
Max stop scaled x7.22 by typical first-15-min range 164.3 pts vs MES 22.8 pts: HA 57.75 pts, ORB 86.75 pts
Data: MNQ=F (4667 new bars added to bars_mnq_1m.json)
      2026-09-09 to 2026-12-24 (NY time), 75 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (53 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────────────────────────────────────────────────────┬────────┬───────┬───────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                                                       │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────────────────────────────────────────┼────────┼───────┼───────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 2   │ '2R, break-even at 1.5R, current hour must agree (his rules)' │ 72     │ '33'  │ '205.50'  │ '1.06'        │ '947.00'  │ 0        │ '205.50'                │
│ 1       │ 2   │ '2R, no break-even move'                                      │ 71     │ '35'  │ '93.50'   │ '1.02'        │ '1151.50' │ 0        │ '93.50'                 │
│ 2       │ 1.5 │ '1.5R, no break-even move'                                    │ 72     │ '42'  │ '-64.50'  │ '0.98'        │ '815.00'  │ 0        │ '-64.50'                │
│ 3       │ 2   │ '2R + break-even, no current-hour check'                      │ 126    │ '38'  │ '1680.50' │ '1.30'        │ '994.00'  │ 0        │ '1680.50'               │
└─────────┴─────┴───────────────────────────────────────────────────────────────┴────────┴───────┴───────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 341 trades to trades_mnq_hr1_1m_since_2026-10-12.csv
"Same-bar" = trades where one 1m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

# Confirmation tracks (same locked versions, other market)

## ORB on MNQ (watch row 4: R:R 2, 15-min range)
```
  (skipped one 7-day chunk for MNQ=F: no data returned)

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Opening Range Breakout, 1m bars
Max stop scaled x7.22 by typical first-15-min range 164.3 pts vs MES 22.8 pts: HA 57.75 pts, ORB 86.75 pts
Data: MNQ=F (0 new bars added to bars_mnq_1m.json)
      2026-09-09 to 2026-12-24 (NY time), 75 trading days
FORWARD TEST: only counting trades from 2026-10-09 on (54 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant        │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1   │ '15-min range' │ 16     │ '50'  │ '-98.00'  │ '0.92'        │ '579.50' │ 0        │ '-98.00'                │
│ 1       │ 1   │ '30-min range' │ 7      │ '43'  │ '-201.50' │ '0.67'        │ '451.00' │ 0        │ '-201.50'               │
│ 2       │ 1.5 │ '15-min range' │ 16     │ '44'  │ '-80.00'  │ '0.94'        │ '579.50' │ 0        │ '-80.00'                │
│ 3       │ 1.5 │ '30-min range' │ 7      │ '43'  │ '-155.00' │ '0.75'        │ '444.00' │ 0        │ '-155.00'               │
│ 4       │ 2   │ '15-min range' │ 16     │ '38'  │ '49.00'   │ '1.03'        │ '579.50' │ 0        │ '49.00'                 │
│ 5       │ 2   │ '30-min range' │ 7      │ '43'  │ '-14.50'  │ '0.98'        │ '444.00' │ 0        │ '-14.50'                │
└─────────┴─────┴────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 69 trades to trades_mnq_orb_1m_since_2026-10-09.csv
"Same-bar" = trades where one 1m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Supply & demand on MES (watch row 1: R:R 2, 30-min chart)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Supply & demand zones (200 EMA), 5m bars
Data: MES=F (0 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-24 (NY time), 104 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (53 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬────────┬────────────────┬────────┬───────┬───────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R    │ Variant        │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼────────┼────────────────┼────────┼───────┼───────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 'push' │ '30-min chart' │ 9      │ '33'  │ '752.00'  │ '3.56'        │ '153.50'  │ 0        │ '752.00'                │
│ 1       │ 2      │ '30-min chart' │ 9      │ '33'  │ '785.75'  │ '3.68'        │ '153.50'  │ 0        │ '785.75'                │
│ 2       │ 3      │ '30-min chart' │ 9      │ '33'  │ '782.00'  │ '3.67'        │ '153.50'  │ 0        │ '782.00'                │
│ 3       │ 'push' │ '15-min chart' │ 26     │ '23'  │ '-267.00' │ '0.78'        │ '808.25'  │ 0        │ '-267.00'               │
│ 4       │ 2      │ '15-min chart' │ 26     │ '27'  │ '-529.50' │ '0.54'        │ '1003.25' │ 0        │ '-529.50'               │
│ 5       │ 3      │ '15-min chart' │ 26     │ '23'  │ '-665.75' │ '0.46'        │ '1085.25' │ 0        │ '-665.75'               │
│ 6       │ 'push' │ '5-min chart'  │ 65     │ '31'  │ '945.00'  │ '1.56'        │ '229.75'  │ 0        │ '945.00'                │
│ 7       │ 2      │ '5-min chart'  │ 65     │ '34'  │ '921.25'  │ '1.53'        │ '361.75'  │ 1        │ '978.75'                │
│ 8       │ 3      │ '5-min chart'  │ 65     │ '28'  │ '481.25'  │ '1.24'        │ '760.25'  │ 1        │ '557.50'                │
└─────────┴────────┴────────────────┴────────┴───────┴───────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 300 trades to trades_sd_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## 3AM-range sweep on MNQ (watch row 4: sweep, R:R 1.5)
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x7.89 by typical first-15-min range 159.8 pts vs MES 20.3 pts: HA 63 pts, ORB 94.75 pts
Data: MNQ=F (0 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-24 (NY time), 104 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (53 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────┬────────┬───────┬────────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant    │ Trades │ Win % │ Net $      │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────┼────────┼───────┼────────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'breakout' │ 41     │ '34'  │ '-1010.50' │ '0.81'        │ '2612.00' │ 0        │ '-1010.50'              │
│ 1       │ 2   │ 'breakout' │ 41     │ '32'  │ '-819.50'  │ '0.85'        │ '2612.00' │ 0        │ '-819.50'               │
│ 2       │ 1.5 │ 'retest'   │ 30     │ '40'  │ '-112.50'  │ '0.95'        │ '886.50'  │ 0        │ '-112.50'               │
│ 3       │ 2   │ 'retest'   │ 30     │ '40'  │ '687.50'   │ '1.28'        │ '814.50'  │ 0        │ '687.50'                │
│ 4       │ 1.5 │ 'sweep'    │ 35     │ '51'  │ '565.50'   │ '1.25'        │ '1144.50' │ 3        │ '993.00'                │
│ 5       │ 2   │ 'sweep'    │ 35     │ '46'  │ '736.50'   │ '1.29'        │ '1302.50' │ 1        │ '863.00'                │
└─────────┴─────┴────────────┴────────┴───────┴────────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 212 trades to trades_mnq_ldn_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## First-candle FVG day entry on MES (watch row 2: R:R 2)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: First-candle range break with a fair value gap, then gap retest (5m data), 5m bars
Data: MES=F (0 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-24 (NY time), 104 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (53 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────────────────────────────────────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                                                │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────────────────────────────────────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 3   │ 'SCALP: 5-min range, 1-min gap, engulf entry (his 3R)' │ 12     │ '17'  │ '-285.25' │ '0.60'        │ '501.25' │ 0        │ '-285.25'               │
│ 1       │ 2   │ 'SCALP: same, 2R'                                      │ 12     │ '25'  │ '9.75'    │ '1.02'        │ '266.25' │ 0        │ '9.75'                  │
│ 2       │ 2   │ 'DAY: 15-min range, 5-min gap, limit entry (his 2R)'   │ 21     │ '29'  │ '-607.00' │ '0.59'        │ '873.00' │ 0        │ '-607.00'               │
│ 3       │ 3   │ 'DAY: same, 3R'                                        │ 21     │ '29'  │ '-183.25' │ '0.88'        │ '637.00' │ 0        │ '-183.25'               │
└─────────┴─────┴────────────────────────────────────────────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 66 trades to trades_fvgo_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous 1-hour candle continuation on MES, 1-min (watch row 0: his rules)
```
  (skipped one 7-day chunk for MES=F: no data returned)

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Previous 1-hour candle bias + 1m counter-trend failure (lower high / higher low), break of swing, 1m bars
Data: MES=F (0 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-24 (NY time), 74 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (53 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────────────────────────────────────────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                                                       │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────────────────────────────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 2   │ '2R, break-even at 1.5R, current hour must agree (his rules)' │ 37     │ '27'  │ '-299.00' │ '0.69'        │ '427.00' │ 0        │ '-299.00'               │
│ 1       │ 2   │ '2R, no break-even move'                                      │ 37     │ '30'  │ '-269.00' │ '0.74'        │ '456.75' │ 0        │ '-269.00'               │
│ 2       │ 1.5 │ '1.5R, no break-even move'                                    │ 37     │ '38'  │ '-235.25' │ '0.75'        │ '427.00' │ 0        │ '-235.25'               │
│ 3       │ 2   │ '2R + break-even, no current-hour check'                      │ 79     │ '35'  │ '185.75'  │ '1.10'        │ '391.75' │ 0        │ '185.75'                │
└─────────┴─────┴───────────────────────────────────────────────────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 190 trades to trades_hr1_1m_since_2026-10-12.csv
"Same-bar" = trades where one 1m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

# Filter tracks (locked 2026-10-10, started 2026-10-12) - compare the watched filter row to the 'none' row

## ORB + 200 EMA trend + skip choppy - MES, 1-min (watch filter: ema+chop)
```
  (skipped one 7-day chunk for MES=F: no data returned)

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Opening Range Breakout, 1m bars
Data: MES=F (0 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-24 (NY time), 74 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (53 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: 15-min range (R:R 2)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬───────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $     │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼───────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 12     │ 100    │ '17'  │ '-354.00' │ '0.33'        │ '406.00' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 8      │ 67     │ '25'  │ '-137.25' │ '0.56'        │ '189.25' │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 2      │ 17     │ '0'   │ '-125.25' │ '0.00'        │ '125.25' │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 12     │ 100    │ '17'  │ '-354.00' │ '0.33'        │ '406.00' │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 1      │ 8      │ '0'   │ '-50.75'  │ '0.00'        │ '50.75'  │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 0      │ 0      │ '-'   │ '0.00'    │ '0.00'        │ '0.00'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 0      │ 0      │ '-'   │ '0.00'    │ '0.00'        │ '0.00'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 12     │ 100    │ '17'  │ '-354.00' │ '0.33'        │ '406.00' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴───────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## ORB + 200 EMA trend + skip choppy - MNQ, 1-min (watch filter: ema+chop)
```
  (skipped one 7-day chunk for MNQ=F: no data returned)

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Opening Range Breakout, 1m bars
Max stop scaled x7.22 by typical first-15-min range 164.3 pts vs MES 22.8 pts: HA 57.75 pts, ORB 86.75 pts
Data: MNQ=F (0 new bars added to bars_mnq_1m.json)
      2026-09-09 to 2026-12-24 (NY time), 75 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (53 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: 15-min range (R:R 2)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬───────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $     │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼───────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 16     │ 100    │ '38'  │ '49.00'   │ '1.03'        │ '579.50' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 8      │ 50     │ '38'  │ '-99.00'  │ '0.86'        │ '410.50' │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 2      │ 13     │ '50'  │ '-108.50' │ '0.30'        │ '154.00' │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 14     │ 88     │ '36'  │ '-155.50' │ '0.88'        │ '475.50' │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 3      │ 19     │ '67'  │ '214.50'  │ '2.33'        │ '161.00' │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 2      │ 13     │ '50'  │ '-115.50' │ '0.28'        │ '161.00' │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 1      │ 6      │ '100' │ '45.50'   │ 'inf'         │ '0.00'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 16     │ 100    │ '38'  │ '49.00'   │ '1.03'        │ '579.50' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴───────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## 3AM-range sweep + VWAP side - MES (watch filter: vwap)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Data: MES=F (0 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-24 (NY time), 104 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (53 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: sweep (R:R 1.5)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬────────────┬───────────────┬───────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $      │ Profit factor │ Max DD $  │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼────────────┼───────────────┼───────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 36     │ 100    │ '28'  │ '-1040.75' │ '0.39'        │ '1172.25' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 3      │ 8      │ '0'   │ '-276.00'  │ '0.00'        │ '276.00'  │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 10     │ 28     │ '20'  │ '-270.00'  │ '0.31'        │ '286.00'  │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 12     │ 33     │ '25'  │ '-769.00'  │ '0.25'        │ '967.25'  │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 17     │ 47     │ '35'  │ '-386.50'  │ '0.50'        │ '603.75'  │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 1      │ 3      │ '0'   │ '-78.25'   │ '0.00'        │ '78.25'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 4      │ 11     │ '0'   │ '-184.25'  │ '0.00'        │ '184.25'  │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 36     │ 100    │ '28'  │ '-1040.75' │ '0.39'        │ '1172.25' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴────────────┴───────────────┴───────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## 3AM-range sweep + VWAP side - MNQ (watch filter: vwap)
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x7.89 by typical first-15-min range 159.8 pts vs MES 20.3 pts: HA 63 pts, ORB 94.75 pts
Data: MNQ=F (0 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-24 (NY time), 104 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (53 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: sweep (R:R 1.5)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬───────────┬───────────────┬───────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $     │ Profit factor │ Max DD $  │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼───────────┼───────────────┼───────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 35     │ 100    │ '51'  │ '565.50'  │ '1.25'        │ '1144.50' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 2      │ 6      │ '50'  │ '-16.00'  │ '0.82'        │ '91.00'   │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 6      │ 17     │ '17'  │ '-476.50' │ '0.14'        │ '551.50'  │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 11     │ 31     │ '45'  │ '145.00'  │ '1.13'        │ '765.50'  │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 12     │ 34     │ '58'  │ '132.00'  │ '1.23'        │ '505.00'  │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 0      │ 0      │ '-'   │ '0.00'    │ '0.00'        │ '0.00'    │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 2      │ 6      │ '0'   │ '-287.00' │ '0.00'        │ '287.00'  │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 35     │ 100    │ '51'  │ '565.50'  │ '1.25'        │ '1144.50' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴───────────┴───────────────┴───────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## Previous 1-hour candle + 200 EMA trend - MNQ, 1-min (watch filter: ema)
```
  (skipped one 7-day chunk for MNQ=F: no data returned)

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Previous 1-hour candle bias + 1m counter-trend failure (lower high / higher low), break of swing, 1m bars
Max stop scaled x7.22 by typical first-15-min range 164.3 pts vs MES 22.8 pts: HA 57.75 pts, ORB 86.75 pts
Data: MNQ=F (0 new bars added to bars_mnq_1m.json)
      2026-09-09 to 2026-12-24 (NY time), 75 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (53 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: 2R, break-even at 1.5R, current hour must agree (his rules) (R:R 2)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬───────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $     │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼───────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 72     │ 100    │ '33'  │ '205.50'  │ '1.06'        │ '947.00' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 51     │ 71     │ '35'  │ '163.50'  │ '1.06'        │ '987.50' │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 40     │ 56     │ '30'  │ '63.50'   │ '1.03'        │ '614.00' │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 51     │ 71     │ '35'  │ '191.50'  │ '1.07'        │ '789.50' │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 23     │ 32     │ '26'  │ '-298.50' │ '0.78'        │ '608.00' │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 17     │ 24     │ '29'  │ '-242.00' │ '0.79'        │ '649.00' │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 17     │ 24     │ '24'  │ '-113.50' │ '0.87'        │ '376.50' │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 65     │ 90     │ '34'  │ '296.50'  │ '1.09'        │ '777.00' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴───────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## Previous 1-hour candle + 200 EMA trend - MES, 1-min (watch filter: ema)
```
  (skipped one 7-day chunk for MES=F: no data returned)

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Previous 1-hour candle bias + 1m counter-trend failure (lower high / higher low), break of swing, 1m bars
Data: MES=F (0 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-24 (NY time), 74 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (53 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: 2R, break-even at 1.5R, current hour must agree (his rules) (R:R 2)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬───────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $     │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼───────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 37     │ 100    │ '27'  │ '-299.00' │ '0.69'        │ '427.00' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 29     │ 78     │ '24'  │ '-270.50' │ '0.64'        │ '415.50' │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 23     │ 62     │ '26'  │ '-233.50' │ '0.62'        │ '288.50' │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 33     │ 89     │ '24'  │ '-358.50' │ '0.59'        │ '471.50' │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 18     │ 49     │ '28'  │ '-233.50' │ '0.59'        │ '337.25' │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 12     │ 32     │ '25'  │ '-144.00' │ '0.63'        │ '235.75' │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 12     │ 32     │ '42'  │ '-1.50'   │ '1.00'        │ '137.25' │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 35     │ 95     │ '29'  │ '-242.50' │ '0.73'        │ '370.50' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴───────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

# $100 ETF tracks - fractional shares, $0 commission (locked 2026-10-23, started 2026-10-26). Net $ on a $100 account = % return

## 3AM-range sweep - QQQ (watch row 4: sweep, R:R 1.5)
```

Market: QQQ (Nasdaq-100 ETF), $100 account = 0.141 shares (fractional), $0.14 per $1 move
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x0.19 by typical first-15-min range 3.8 pts vs MES 20.3 pts: HA 1.5 pts, ORB 2.25 pts
Data: QQQ (695 new bars added to bars_qqq_5m.json)
      2026-07-31 to 2026-12-24 (NY time), 103 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (43 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

┌─────────┬─────┬────────────┬────────┬───────┬─────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant    │ Trades │ Win % │ Net $   │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────┼────────┼───────┼─────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'breakout' │ 27     │ '22'  │ '-4.61' │ '0.39'        │ '5.02'   │ 0        │ '-4.61'                 │
│ 1       │ 2   │ 'breakout' │ 27     │ '22'  │ '-3.72' │ '0.51'        │ '4.27'   │ 0        │ '-3.72'                 │
│ 2       │ 1.5 │ 'retest'   │ 25     │ '48'  │ '1.38'  │ '1.54'        │ '0.76'   │ 2        │ '1.59'                  │
│ 3       │ 2   │ 'retest'   │ 25     │ '44'  │ '1.88'  │ '1.66'        │ '1.42'   │ 2        │ '2.12'                  │
│ 4       │ 1.5 │ 'sweep'    │ 27     │ '41'  │ '-1.07' │ '0.75'        │ '2.07'   │ 1        │ '-0.85'                 │
│ 5       │ 2   │ 'sweep'    │ 27     │ '33'  │ '-1.68' │ '0.64'        │ '2.57'   │ 0        │ '-1.68'                 │
└─────────┴─────┴────────────┴────────┴───────┴─────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 158 trades to trades_qqq_ldn_5m_since_2026-10-26.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## 3AM-range sweep - SPY (watch row 4: sweep, R:R 1.5)
```

Market: SPY (S&P 500 ETF), $100 account = 0.131 shares (fractional), $0.13 per $1 move
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x0.10 by typical first-15-min range 2.0 pts vs MES 20.3 pts: HA 0.75 pts, ORB 1.25 pts
Data: SPY (682 new bars added to bars_spy_5m.json)
      2026-07-31 to 2026-12-24 (NY time), 103 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (43 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

┌─────────┬─────┬────────────┬────────┬───────┬─────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant    │ Trades │ Win % │ Net $   │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────┼────────┼───────┼─────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'breakout' │ 33     │ '45'  │ '1.18'  │ '1.35'        │ '1.73'   │ 0        │ '1.18'                  │
│ 1       │ 2   │ 'breakout' │ 33     │ '42'  │ '2.24'  │ '1.64'        │ '1.73'   │ 0        │ '2.24'                  │
│ 2       │ 1.5 │ 'retest'   │ 31     │ '35'  │ '0.15'  │ '1.05'        │ '0.95'   │ 0        │ '0.15'                  │
│ 3       │ 2   │ 'retest'   │ 31     │ '23'  │ '-0.42' │ '0.87'        │ '1.27'   │ 0        │ '-0.42'                 │
│ 4       │ 1.5 │ 'sweep'    │ 28     │ '39'  │ '-1.05' │ '0.67'        │ '1.92'   │ 1        │ '-1.00'                 │
│ 5       │ 2   │ 'sweep'    │ 28     │ '25'  │ '-2.29' │ '0.39'        │ '2.29'   │ 1        │ '-2.23'                 │
└─────────┴─────┴────────────┴────────┴───────┴─────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 184 trades to trades_spy_ldn_5m_since_2026-10-26.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## 3AM-range sweep + VWAP side - QQQ (watch filter: vwap)
```

Market: QQQ (Nasdaq-100 ETF), $100 account = 0.141 shares (fractional), $0.14 per $1 move
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x0.19 by typical first-15-min range 3.8 pts vs MES 20.3 pts: HA 1.5 pts, ORB 2.25 pts
Data: QQQ (1 new bars added to bars_qqq_5m.json)
      2026-07-31 to 2026-12-24 (NY time), 103 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (43 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

Filter test on the forward-test row: sweep (R:R 1.5)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬─────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $   │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼─────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 27     │ 100    │ '41'  │ '-1.07' │ '0.75'        │ '2.07'   │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 0      │ 0      │ '-'   │ '0.00'  │ '0.00'        │ '0.00'   │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 10     │ 37     │ '40'  │ '-0.16' │ '0.89'        │ '0.95'   │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 6      │ 22     │ '33'  │ '-0.50' │ '0.61'        │ '1.08'   │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 10     │ 37     │ '40'  │ '-1.20' │ '0.35'        │ '1.53'   │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 0      │ 0      │ '-'   │ '0.00'  │ '0.00'        │ '0.00'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 4      │ 15     │ '50'  │ '-0.32' │ '0.51'        │ '0.65'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 27     │ 100    │ '41'  │ '-1.07' │ '0.75'        │ '2.07'   │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴─────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## 3AM-range sweep + VWAP side - SPY (watch filter: vwap)
```

Market: SPY (S&P 500 ETF), $100 account = 0.131 shares (fractional), $0.13 per $1 move
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x0.10 by typical first-15-min range 2.0 pts vs MES 20.3 pts: HA 0.75 pts, ORB 1.25 pts
Data: SPY (1 new bars added to bars_spy_5m.json)
      2026-07-31 to 2026-12-24 (NY time), 103 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (43 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

Filter test on the forward-test row: sweep (R:R 1.5)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬─────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $   │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼─────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 28     │ 100    │ '39'  │ '-1.05' │ '0.67'        │ '1.92'   │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 4      │ 14     │ '75'  │ '0.11'  │ '1.36'        │ '0.30'   │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 7      │ 25     │ '43'  │ '-0.67' │ '0.47'        │ '1.12'   │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 8      │ 29     │ '13'  │ '-1.72' │ '0.13'        │ '1.74'   │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 12     │ 43     │ '25'  │ '-1.49' │ '0.21'        │ '1.50'   │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 2      │ 7      │ '50'  │ '-0.20' │ '0.33'        │ '0.30'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 4      │ 14     │ '0'   │ '-1.27' │ '0.00'        │ '1.27'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 28     │ 100    │ '39'  │ '-1.05' │ '0.67'        │ '1.92'   │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴─────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## ORB 15-min, 2R + trend & skip choppy - SPY, 5-min (watch filter: ema+chop)
```

Market: SPY (S&P 500 ETF), $100 account = 0.131 shares (fractional), $0.13 per $1 move
Strategy: Opening Range Breakout, 5m bars
Max stop scaled x0.10 by typical first-15-min range 2.0 pts vs MES 20.3 pts: HA 0.75 pts, ORB 1.25 pts
Data: SPY (1 new bars added to bars_spy_5m.json)
      2026-07-31 to 2026-12-24 (NY time), 103 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (43 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

Filter test on the forward-test row: 15-min range (R:R 2)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $  │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 3      │ 100    │ '67'  │ '0.37' │ '3.42'        │ '0.15'   │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 3      │ 100    │ '67'  │ '0.37' │ '3.42'        │ '0.15'   │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 0      │ 0      │ '-'   │ '0.00' │ '0.00'        │ '0.00'   │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 3      │ 100    │ '67'  │ '0.37' │ '3.42'        │ '0.15'   │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 2      │ 67     │ '100' │ '0.53' │ 'inf'         │ '0.00'   │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 2      │ 67     │ '100' │ '0.53' │ 'inf'         │ '0.00'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 0      │ 0      │ '-'   │ '0.00' │ '0.00'        │ '0.00'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 3      │ 100    │ '67'  │ '0.37' │ '3.42'        │ '0.15'   │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## ORB 15-min, 2R + trend & skip choppy - QQQ, 5-min (watch filter: ema+chop)
```

Market: QQQ (Nasdaq-100 ETF), $100 account = 0.141 shares (fractional), $0.14 per $1 move
Strategy: Opening Range Breakout, 5m bars
Max stop scaled x0.19 by typical first-15-min range 3.8 pts vs MES 20.3 pts: HA 1.5 pts, ORB 2.25 pts
Data: QQQ (1 new bars added to bars_qqq_5m.json)
      2026-07-31 to 2026-12-24 (NY time), 103 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (43 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

Filter test on the forward-test row: 15-min range (R:R 2)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬─────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $   │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼─────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 6      │ 100    │ '17'  │ '-0.86' │ '0.41'        │ '0.88'   │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 4      │ 67     │ '25'  │ '-0.24' │ '0.71'        │ '0.57'   │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 1      │ 17     │ '0'   │ '-0.27' │ '0.00'        │ '0.27'   │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 6      │ 100    │ '17'  │ '-0.86' │ '0.41'        │ '0.88'   │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 1      │ 17     │ '0'   │ '-0.29' │ '0.00'        │ '0.29'   │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 1      │ 17     │ '0'   │ '-0.29' │ '0.00'        │ '0.29'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 0      │ 0      │ '-'   │ '0.00'  │ '0.00'        │ '0.00'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 6      │ 100    │ '17'  │ '-0.86' │ '0.41'        │ '0.88'   │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴─────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

# $100 ETF tracks, round 2 - previous-day high/low retest (locked 2026-11-07, started 2026-11-09)

## Previous-day high/low retest - SPY (watch row 3: no trend filter, R:R 2)
```

Market: SPY (S&P 500 ETF), $100 account = 0.131 shares (fractional), $0.13 per $1 move
Strategy: Previous-day high/low break & retest + daily 9/21 EMA trend, 5m bars
Max stop scaled x0.10 by typical first-15-min range 2.0 pts vs MES 20.3 pts: HA 0.75 pts, ORB 1.25 pts
Data: SPY (1 new bars added to bars_spy_5m.json)
      2026-07-31 to 2026-12-24 (NY time), 103 trading days
FORWARD TEST: only counting trades from 2026-11-09 on (33 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

┌─────────┬─────┬───────────────────────────┬────────┬───────┬────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                   │ Trades │ Win % │ Net $  │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────┼────────┼───────┼────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'with daily trend filter' │ 9      │ '56'  │ '1.31' │ '3.62'        │ '0.42'   │ 0        │ '1.31'                  │
│ 1       │ 1.5 │ 'no trend filter'         │ 16     │ '50'  │ '1.06' │ '1.72'        │ '0.79'   │ 0        │ '1.06'                  │
│ 2       │ 2   │ 'with daily trend filter' │ 9      │ '56'  │ '1.92' │ '4.82'        │ '0.42'   │ 0        │ '1.92'                  │
│ 3       │ 2   │ 'no trend filter'         │ 16     │ '50'  │ '1.98' │ '2.34'        │ '0.79'   │ 0        │ '1.98'                  │
└─────────┴─────┴───────────────────────────┴────────┴───────┴────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 50 trades to trades_spy_pdh_5m_since_2026-11-09.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous-day high/low retest - QQQ (watch row 3: no trend filter, R:R 2)
```

Market: QQQ (Nasdaq-100 ETF), $100 account = 0.141 shares (fractional), $0.14 per $1 move
Strategy: Previous-day high/low break & retest + daily 9/21 EMA trend, 5m bars
Max stop scaled x0.19 by typical first-15-min range 3.8 pts vs MES 20.3 pts: HA 1.5 pts, ORB 2.25 pts
Data: QQQ (1 new bars added to bars_qqq_5m.json)
      2026-07-31 to 2026-12-24 (NY time), 103 trading days
FORWARD TEST: only counting trades from 2026-11-09 on (33 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

┌─────────┬─────┬───────────────────────────┬────────┬───────┬─────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                   │ Trades │ Win % │ Net $   │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────┼────────┼───────┼─────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'with daily trend filter' │ 5      │ '40'  │ '-0.09' │ '0.85'        │ '0.39'   │ 0        │ '-0.09'                 │
│ 1       │ 1.5 │ 'no trend filter'         │ 10     │ '30'  │ '-0.59' │ '0.60'        │ '1.28'   │ 0        │ '-0.59'                 │
│ 2       │ 2   │ 'with daily trend filter' │ 5      │ '40'  │ '0.08'  │ '1.14'        │ '0.33'   │ 0        │ '0.08'                  │
│ 3       │ 2   │ 'no trend filter'         │ 10     │ '30'  │ '-0.29' │ '0.81'        │ '1.21'   │ 0        │ '-0.29'                 │
└─────────┴─────┴───────────────────────────┴────────┴───────┴─────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 30 trades to trades_qqq_pdh_5m_since_2026-11-09.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

# Exit tracks (locked 2026-10-10, started 2026-10-12) - compare the watched exit row to the 'fixed' row

## First-candle FVG day entry + trailing stop - MNQ (watch exit: trail)
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: First-candle range break with a fair value gap, then gap retest (5m data), 5m bars
Max stop scaled x7.89 by typical first-15-min range 159.8 pts vs MES 20.3 pts: HA 63 pts, ORB 94.75 pts
Data: MNQ=F (0 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-24 (NY time), 104 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (53 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Exit test on the forward-test row: DAY: 15-min range, 5-min gap, limit entry (his 2R) (R:R 2)

┌─────────┬──────────┬─────────────────────────────────────┬────────┬───────┬────────────┬───────────────┬───────────┬──────────────┐
│ (index) │ Exit     │ What                                │ Trades │ Win % │ Net $      │ Profit factor │ Max DD $  │ Best trade $ │
├─────────┼──────────┼─────────────────────────────────────┼────────┼───────┼────────────┼───────────────┼───────────┼──────────────┤
│ 0       │ 'fixed'  │ 'strategy exit (as forward-tested)' │ 19     │ '26'  │ '-1125.00' │ '0.66'        │ '1595.00' │ '622.00'     │
│ 1       │ 'be'     │ 'same target, break-even at +1R'    │ 19     │ '26'  │ '-926.00'  │ '0.70'        │ '1395.50' │ '622.00'     │
│ 2       │ 'trim'   │ 'half off at +1R, rest to target'   │ 19     │ '37'  │ '-1066.25' │ '0.65'        │ '1514.25' │ '466.00'     │
│ 3       │ 'runner' │ 'half off at +1R, rest trails 1R'   │ 19     │ '37'  │ '-1165.25' │ '0.62'        │ '1605.50' │ '430.00'     │
│ 4       │ 'trail'  │ 'no target, trail 1R after +1R'     │ 19     │ '37'  │ '-1124.00' │ '0.63'        │ '1578.00' │ '543.50'     │
│ 5       │ 'hold'   │ 'no target, hold to end of day'     │ 19     │ '26'  │ '-874.50'  │ '0.73'        │ '1593.00' │ '688.50'     │
└─────────┴──────────┴─────────────────────────────────────┴────────┴───────┴────────────┴───────────────┴───────────┴──────────────┘
An exit is only worth switching to if it beats the strategy exit on BOTH markets (and 1m + 5m where tested).

```

## First-candle FVG day entry + trailing stop - MES (watch exit: trail)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: First-candle range break with a fair value gap, then gap retest (5m data), 5m bars
Data: MES=F (0 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-24 (NY time), 104 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (53 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Exit test on the forward-test row: DAY: 15-min range, 5-min gap, limit entry (his 2R) (R:R 2)

┌─────────┬──────────┬─────────────────────────────────────┬────────┬───────┬───────────┬───────────────┬───────────┬──────────────┐
│ (index) │ Exit     │ What                                │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $  │ Best trade $ │
├─────────┼──────────┼─────────────────────────────────────┼────────┼───────┼───────────┼───────────────┼───────────┼──────────────┤
│ 0       │ 'fixed'  │ 'strategy exit (as forward-tested)' │ 21     │ '29'  │ '-607.00' │ '0.59'        │ '873.00'  │ '238.00'     │
│ 1       │ 'be'     │ 'same target, break-even at +1R'    │ 21     │ '24'  │ '-484.50' │ '0.63'        │ '750.50'  │ '238.00'     │
│ 2       │ 'trim'   │ 'half off at +1R, rest to target'   │ 21     │ '38'  │ '-546.38' │ '0.58'        │ '744.88'  │ '178.00'     │
│ 3       │ 'runner' │ 'half off at +1R, rest trails 1R'   │ 21     │ '33'  │ '-774.50' │ '0.50'        │ '1058.00' │ '257.38'     │
│ 4       │ 'trail'  │ 'no target, trail 1R after +1R'     │ 21     │ '29'  │ '-940.75' │ '0.50'        │ '1376.75' │ '409.25'     │
│ 5       │ 'hold'   │ 'no target, hold to end of day'     │ 21     │ '24'  │ '-932.00' │ '0.54'        │ '1458.25' │ '455.50'     │
└─────────┴──────────┴─────────────────────────────────────┴────────┴───────┴───────────┴───────────────┴───────────┴──────────────┘
An exit is only worth switching to if it beats the strategy exit on BOTH markets (and 1m + 5m where tested).

```

_Pass rules (set in advance): 30+ trades, profit factor above 1.3, positive on BOTH markets._
