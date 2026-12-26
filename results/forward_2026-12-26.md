# MES forward test - 2026-12-26 1:55 PM ET

## Heikin Ashi pullback (watch row 0: R:R 1, start 09:30)
```
  (skipped one 7-day chunk for MES=F: no data returned)

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Heikin Ashi pullback, 1m bars
Data: MES=F (12 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-24 (NY time), 74 trading days
FORWARD TEST: only counting trades from 2026-10-09 on (54 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant       │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1   │ 'start 09:30' │ 77     │ '42'  │ '-284.00' │ '0.72'        │ '473.50' │ 6        │ '-146.50'               │
│ 1       │ 1   │ 'start 09:45' │ 74     │ '42'  │ '-225.50' │ '0.76'        │ '415.00' │ 5        │ '-139.25'               │
│ 2       │ 1.5 │ 'start 09:30' │ 75     │ '32'  │ '-357.50' │ '0.71'        │ '408.50' │ 4        │ '-302.50'               │
│ 3       │ 1.5 │ 'start 09:45' │ 73     │ '33'  │ '-269.75' │ '0.76'        │ '327.75' │ 5        │ '-201.00'               │
│ 4       │ 2   │ 'start 09:30' │ 71     │ '24'  │ '-565.75' │ '0.59'        │ '638.00' │ 4        │ '-500.75'               │
│ 5       │ 2   │ 'start 09:45' │ 69     │ '26'  │ '-403.00' │ '0.68'        │ '475.25' │ 5        │ '-321.75'               │
└─────────┴─────┴───────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 439 trades to trades_ha_1m_since_2026-10-09.csv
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
│ 0       │ 1   │ '15-min range' │ 12     │ '50'  │ '-100.25' │ '0.70'        │ '238.25' │ 0        │ '-100.25'               │
│ 1       │ 1   │ '30-min range' │ 6      │ '33'  │ '-134.50' │ '0.40'        │ '185.00' │ 0        │ '-134.50'               │
│ 2       │ 1.5 │ '15-min range' │ 12     │ '25'  │ '-260.25' │ '0.45'        │ '406.00' │ 0        │ '-260.25'               │
│ 3       │ 1.5 │ '30-min range' │ 6      │ '17'  │ '-194.50' │ '0.28'        │ '271.25' │ 0        │ '-194.50'               │
│ 4       │ 2   │ '15-min range' │ 12     │ '25'  │ '-189.00' │ '0.60'        │ '406.00' │ 0        │ '-189.00'               │
│ 5       │ 2   │ '30-min range' │ 6      │ '17'  │ '-168.25' │ '0.38'        │ '271.25' │ 0        │ '-168.25'               │
└─────────┴─────┴────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 54 trades to trades_orb_1m_since_2026-10-09.csv
"Same-bar" = trades where one 1m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Supply & demand zones - MNQ (watch row 1: R:R 2, 30-min chart) - started 2026-10-12
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Supply & demand zones (200 EMA), 5m bars
Max stop scaled x7.89 by typical first-15-min range 159.8 pts vs MES 20.3 pts: HA 63 pts, ORB 94.75 pts
Data: MNQ=F (0 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-24 (NY time), 104 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (53 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬────────┬────────────────┬────────┬───────┬────────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R    │ Variant        │ Trades │ Win % │ Net $      │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼────────┼────────────────┼────────┼───────┼────────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 'push' │ '30-min chart' │ 15     │ '40'  │ '2451.00'  │ '2.73'        │ '541.50'  │ 0        │ '2451.00'               │
│ 1       │ 2      │ '30-min chart' │ 15     │ '40'  │ '2678.50'  │ '2.89'        │ '541.50'  │ 0        │ '2678.50'               │
│ 2       │ 3      │ '30-min chart' │ 15     │ '40'  │ '2337.00'  │ '2.65'        │ '541.50'  │ 0        │ '2337.00'               │
│ 3       │ 'push' │ '15-min chart' │ 23     │ '30'  │ '121.00'   │ '1.06'        │ '1158.00' │ 0        │ '121.00'                │
│ 4       │ 2      │ '15-min chart' │ 23     │ '30'  │ '-771.00'  │ '0.63'        │ '940.50'  │ 0        │ '-771.00'               │
│ 5       │ 3      │ '15-min chart' │ 23     │ '30'  │ '-162.00'  │ '0.92'        │ '922.50'  │ 0        │ '-162.00'               │
│ 6       │ 'push' │ '5-min chart'  │ 63     │ '25'  │ '-624.00'  │ '0.86'        │ '1769.00' │ 0        │ '-624.00'               │
│ 7       │ 2      │ '5-min chart'  │ 63     │ '29'  │ '-1342.00' │ '0.69'        │ '1480.50' │ 1        │ '-1071.50'              │
│ 8       │ 3      │ '5-min chart'  │ 63     │ '27'  │ '-719.50'  │ '0.84'        │ '1443.00' │ 0        │ '-719.50'               │
└─────────┴────────┴────────────────┴────────┴───────┴────────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 303 trades to trades_mnq_sd_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## 3AM-range liquidity sweep - MES (watch row 4: sweep, R:R 1.5) - started 2026-10-12
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Data: MES=F (0 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-24 (NY time), 104 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (53 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────┬────────┬───────┬────────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant    │ Trades │ Win % │ Net $      │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────┼────────┼───────┼────────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'breakout' │ 40     │ '45'  │ '505.00'   │ '1.32'        │ '495.00'  │ 0        │ '505.00'                │
│ 1       │ 2   │ 'breakout' │ 40     │ '43'  │ '1043.75'  │ '1.63'        │ '610.25'  │ 0        │ '1043.75'               │
│ 2       │ 1.5 │ 'retest'   │ 38     │ '32'  │ '61.50'    │ '1.05'        │ '317.00'  │ 0        │ '61.50'                 │
│ 3       │ 2   │ 'retest'   │ 38     │ '24'  │ '-63.50'   │ '0.95'        │ '448.00'  │ 0        │ '-63.50'                │
│ 4       │ 1.5 │ 'sweep'    │ 35     │ '29'  │ '-968.75'  │ '0.40'        │ '1100.25' │ 2        │ '-891.25'               │
│ 5       │ 2   │ 'sweep'    │ 35     │ '20'  │ '-1207.50' │ '0.32'        │ '1398.50' │ 1        │ '-1153.75'              │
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

┌─────────┬─────┬───────────────────────────┬────────┬───────┬──────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                   │ Trades │ Win % │ Net $    │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────┼────────┼───────┼──────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'with daily trend filter' │ 10     │ '70'  │ '512.50' │ '3.08'        │ '146.50' │ 0        │ '512.50'                │
│ 1       │ 1.5 │ 'no trend filter'         │ 25     │ '56'  │ '585.00' │ '1.65'        │ '402.50' │ 0        │ '585.00'                │
│ 2       │ 2   │ 'with daily trend filter' │ 10     │ '70'  │ '770.00' │ '4.13'        │ '146.50' │ 0        │ '770.00'                │
│ 3       │ 2   │ 'no trend filter'         │ 25     │ '48'  │ '920.00' │ '1.96'        │ '402.50' │ 0        │ '920.00'                │
└─────────┴─────┴───────────────────────────┴────────┴───────┴──────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 70 trades to trades_pdh_5m_since_2026-10-12.csv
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
│ 0       │ 1.5 │ 'with daily trend filter' │ 5      │ '60'  │ '292.50'  │ '2.10'        │ '266.00' │ 0        │ '292.50'                │
│ 1       │ 1.5 │ 'no trend filter'         │ 15     │ '40'  │ '-167.00' │ '0.87'        │ '981.00' │ 0        │ '-167.00'               │
│ 2       │ 2   │ 'with daily trend filter' │ 5      │ '60'  │ '481.00'  │ '2.81'        │ '266.00' │ 0        │ '481.00'                │
│ 3       │ 2   │ 'no trend filter'         │ 15     │ '40'  │ '199.50'  │ '1.16'        │ '921.50' │ 0        │ '199.50'                │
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
│ 0       │ 3   │ 'SCALP: 5-min range, 1-min gap, engulf entry (his 3R)' │ 9      │ '11'  │ '-935.00'  │ '0.38'        │ '1268.50' │ 0        │ '-935.00'               │
│ 1       │ 2   │ 'SCALP: same, 2R'                                      │ 9      │ '11'  │ '-1124.50' │ '0.25'        │ '1268.50' │ 0        │ '-1124.50'              │
│ 2       │ 2   │ 'DAY: 15-min range, 5-min gap, limit entry (his 2R)'   │ 19     │ '26'  │ '-1124.50' │ '0.66'        │ '1595.00' │ 0        │ '-1124.50'              │
│ 3       │ 3   │ 'DAY: same, 3R'                                        │ 19     │ '26'  │ '-855.00'  │ '0.74'        │ '1593.00' │ 0        │ '-855.00'               │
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
Data: MNQ=F (12 new bars added to bars_mnq_1m.json)
      2026-09-09 to 2026-12-24 (NY time), 75 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (53 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────────────────────────────────────────────────────┬────────┬───────┬───────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                                                       │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────────────────────────────────────────┼────────┼───────┼───────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 2   │ '2R, break-even at 1.5R, current hour must agree (his rules)' │ 72     │ '33'  │ '201.50'  │ '1.06'        │ '950.00'  │ 0        │ '201.50'                │
│ 1       │ 2   │ '2R, no break-even move'                                      │ 71     │ '35'  │ '89.50'   │ '1.02'        │ '1156.00' │ 0        │ '89.50'                 │
│ 2       │ 1.5 │ '1.5R, no break-even move'                                    │ 72     │ '42'  │ '-61.00'  │ '0.98'        │ '812.50'  │ 0        │ '-61.00'                │
│ 3       │ 2   │ '2R + break-even, no current-hour check'                      │ 126    │ '38'  │ '1679.00' │ '1.30'        │ '1000.00' │ 0        │ '1679.00'               │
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
│ 0       │ 1   │ '15-min range' │ 15     │ '53'  │ '65.00'   │ '1.06'        │ '579.50' │ 0        │ '65.00'                 │
│ 1       │ 1   │ '30-min range' │ 7      │ '43'  │ '-201.50' │ '0.67'        │ '451.00' │ 0        │ '-201.50'               │
│ 2       │ 1.5 │ '15-min range' │ 15     │ '47'  │ '83.00'   │ '1.07'        │ '579.50' │ 0        │ '83.00'                 │
│ 3       │ 1.5 │ '30-min range' │ 7      │ '43'  │ '-155.00' │ '0.75'        │ '444.00' │ 0        │ '-155.00'               │
│ 4       │ 2   │ '15-min range' │ 15     │ '40'  │ '213.00'  │ '1.16'        │ '579.50' │ 0        │ '213.00'                │
│ 5       │ 2   │ '30-min range' │ 7      │ '43'  │ '-14.50'  │ '0.98'        │ '444.00' │ 0        │ '-14.50'                │
└─────────┴─────┴────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 66 trades to trades_mnq_orb_1m_since_2026-10-09.csv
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

┌─────────┬────────┬────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R    │ Variant        │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼────────┼────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 'push' │ '30-min chart' │ 9      │ '33'  │ '755.75'  │ '3.58'        │ '153.50' │ 0        │ '755.75'                │
│ 1       │ 2      │ '30-min chart' │ 9      │ '33'  │ '788.25'  │ '3.69'        │ '153.50' │ 0        │ '788.25'                │
│ 2       │ 3      │ '30-min chart' │ 9      │ '33'  │ '783.25'  │ '3.67'        │ '153.50' │ 0        │ '783.25'                │
│ 3       │ 'push' │ '15-min chart' │ 26     │ '27'  │ '-219.50' │ '0.81'        │ '779.75' │ 0        │ '-219.50'               │
│ 4       │ 2      │ '15-min chart' │ 26     │ '31'  │ '-397.00' │ '0.65'        │ '887.25' │ 0        │ '-397.00'               │
│ 5       │ 3      │ '15-min chart' │ 26     │ '27'  │ '-418.25' │ '0.66'        │ '891.75' │ 0        │ '-418.25'               │
│ 6       │ 'push' │ '5-min chart'  │ 69     │ '33'  │ '1205.75' │ '1.68'        │ '236.00' │ 0        │ '1205.75'               │
│ 7       │ 2      │ '5-min chart'  │ 69     │ '35'  │ '937.00'  │ '1.49'        │ '380.50' │ 1        │ '994.50'                │
│ 8       │ 3      │ '5-min chart'  │ 69     │ '29'  │ '485.75'  │ '1.23'        │ '779.00' │ 1        │ '562.00'                │
└─────────┴────────┴────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 312 trades to trades_sd_5m_since_2026-10-12.csv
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
│ 0       │ 1.5 │ 'breakout' │ 41     │ '34'  │ '-1003.50' │ '0.81'        │ '2612.00' │ 0        │ '-1003.50'              │
│ 1       │ 2   │ 'breakout' │ 41     │ '32'  │ '-810.50'  │ '0.85'        │ '2612.00' │ 0        │ '-810.50'               │
│ 2       │ 1.5 │ 'retest'   │ 31     │ '39'  │ '-224.00'  │ '0.91'        │ '907.00'  │ 0        │ '-224.00'               │
│ 3       │ 2   │ 'retest'   │ 31     │ '39'  │ '576.00'   │ '1.22'        │ '819.50'  │ 0        │ '576.00'                │
│ 4       │ 1.5 │ 'sweep'    │ 36     │ '50'  │ '284.00'   │ '1.11'        │ '1214.00' │ 3        │ '719.00'                │
│ 5       │ 2   │ 'sweep'    │ 36     │ '44'  │ '454.50'   │ '1.16'        │ '1497.50' │ 1        │ '587.00'                │
└─────────┴─────┴────────────┴────────┴───────┴────────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 216 trades to trades_mnq_ldn_5m_since_2026-10-12.csv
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
│ 0       │ 3   │ 'SCALP: 5-min range, 1-min gap, engulf entry (his 3R)' │ 13     │ '15'  │ '-347.25' │ '0.55'        │ '564.50' │ 0        │ '-347.25'               │
│ 1       │ 2   │ 'SCALP: same, 2R'                                      │ 13     │ '23'  │ '-47.25'  │ '0.93'        │ '277.25' │ 0        │ '-47.25'                │
│ 2       │ 2   │ 'DAY: 15-min range, 5-min gap, limit entry (his 2R)'   │ 21     │ '29'  │ '-608.25' │ '0.59'        │ '874.25' │ 0        │ '-608.25'               │
│ 3       │ 3   │ 'DAY: same, 3R'                                        │ 21     │ '29'  │ '-184.50' │ '0.87'        │ '638.25' │ 0        │ '-184.50'               │
└─────────┴─────┴────────────────────────────────────────────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 68 trades to trades_fvgo_5m_since_2026-10-12.csv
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
│ 0       │ 2   │ '2R, break-even at 1.5R, current hour must agree (his rules)' │ 37     │ '27'  │ '-297.75' │ '0.69'        │ '427.00' │ 0        │ '-297.75'               │
│ 1       │ 2   │ '2R, no break-even move'                                      │ 37     │ '30'  │ '-267.75' │ '0.74'        │ '456.75' │ 0        │ '-267.75'               │
│ 2       │ 1.5 │ '1.5R, no break-even move'                                    │ 37     │ '38'  │ '-234.00' │ '0.75'        │ '427.00' │ 0        │ '-234.00'               │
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
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 11     │ 100    │ '18'  │ '-292.00' │ '0.38'        │ '406.00' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 7      │ 64     │ '29'  │ '-75.25'  │ '0.70'        │ '189.25' │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 1      │ 9      │ '0'   │ '-63.25'  │ '0.00'        │ '63.25'  │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 11     │ 100    │ '18'  │ '-292.00' │ '0.38'        │ '406.00' │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 1      │ 9      │ '0'   │ '-50.75'  │ '0.00'        │ '50.75'  │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 0      │ 0      │ '-'   │ '0.00'    │ '0.00'        │ '0.00'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 0      │ 0      │ '-'   │ '0.00'    │ '0.00'        │ '0.00'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 11     │ 100    │ '18'  │ '-292.00' │ '0.38'        │ '406.00' │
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
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 15     │ 100    │ '40'  │ '213.00'  │ '1.16'        │ '579.50' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 7      │ 47     │ '43'  │ '62.00'   │ '1.11'        │ '410.50' │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 2      │ 13     │ '50'  │ '-108.50' │ '0.30'        │ '154.00' │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 13     │ 87     │ '38'  │ '4.00'    │ '1.00'        │ '450.00' │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 2      │ 13     │ '100' │ '375.50'  │ 'inf'         │ '0.00'   │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 1      │ 7      │ '100' │ '45.50'   │ 'inf'         │ '0.00'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 1      │ 7      │ '100' │ '45.50'   │ 'inf'         │ '0.00'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 15     │ 100    │ '40'  │ '213.00'  │ '1.16'        │ '579.50' │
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

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬───────────┬───────────────┬───────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $     │ Profit factor │ Max DD $  │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼───────────┼───────────────┼───────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 35     │ 100    │ '29'  │ '-968.75' │ '0.40'        │ '1100.25' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 3      │ 9      │ '0'   │ '-277.25' │ '0.00'        │ '277.25'  │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 9      │ 26     │ '22'  │ '-195.50' │ '0.39'        │ '215.25'  │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 11     │ 31     │ '27'  │ '-702.00' │ '0.27'        │ '900.25'  │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 17     │ 49     │ '35'  │ '-389.00' │ '0.50'        │ '606.25'  │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 1      │ 3      │ '0'   │ '-78.25'  │ '0.00'        │ '78.25'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 4      │ 11     │ '0'   │ '-181.75' │ '0.00'        │ '181.75'  │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 35     │ 100    │ '29'  │ '-968.75' │ '0.40'        │ '1100.25' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴───────────┴───────────────┴───────────┘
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
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 36     │ 100    │ '50'  │ '284.00'  │ '1.11'        │ '1214.00' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 2      │ 6      │ '50'  │ '-13.50'  │ '0.85'        │ '90.00'   │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 7      │ 19     │ '14'  │ '-749.00' │ '0.09'        │ '825.50'  │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 12     │ 33     │ '42'  │ '-129.50' │ '0.91'        │ '980.00'  │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 12     │ 33     │ '58'  │ '127.50'  │ '1.22'        │ '508.00'  │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 0      │ 0      │ '-'   │ '0.00'    │ '0.00'        │ '0.00'    │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 2      │ 6      │ '0'   │ '-285.50' │ '0.00'        │ '285.50'  │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 36     │ 100    │ '50'  │ '284.00'  │ '1.11'        │ '1214.00' │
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
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 72     │ 100    │ '33'  │ '201.50'  │ '1.06'        │ '950.00' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 51     │ 71     │ '35'  │ '166.00'  │ '1.06'        │ '987.00' │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 40     │ 56     │ '30'  │ '61.50'   │ '1.03'        │ '614.00' │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 51     │ 71     │ '35'  │ '189.00'  │ '1.07'        │ '790.00' │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 23     │ 32     │ '26'  │ '-305.00' │ '0.78'        │ '614.50' │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 17     │ 24     │ '29'  │ '-243.50' │ '0.79'        │ '650.50' │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 17     │ 24     │ '24'  │ '-115.50' │ '0.87'        │ '373.50' │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 65     │ 90     │ '34'  │ '293.50'  │ '1.09'        │ '781.50' │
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
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 37     │ 100    │ '27'  │ '-297.75' │ '0.69'        │ '427.00' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 29     │ 78     │ '24'  │ '-269.25' │ '0.64'        │ '411.75' │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 23     │ 62     │ '26'  │ '-234.75' │ '0.61'        │ '287.25' │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 33     │ 89     │ '24'  │ '-357.25' │ '0.59'        │ '467.75' │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 18     │ 49     │ '28'  │ '-236.00' │ '0.59'        │ '337.25' │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 12     │ 32     │ '25'  │ '-146.50' │ '0.62'        │ '235.75' │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 12     │ 32     │ '42'  │ '-4.00'   │ '0.99'        │ '137.25' │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 35     │ 95     │ '29'  │ '-241.25' │ '0.73'        │ '370.50' │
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
Data: QQQ (1 new bars added to bars_qqq_5m.json)
      2026-07-31 to 2026-12-24 (NY time), 103 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (43 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

┌─────────┬─────┬────────────┬────────┬───────┬─────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant    │ Trades │ Win % │ Net $   │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────┼────────┼───────┼─────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'breakout' │ 27     │ '26'  │ '-4.13' │ '0.43'        │ '4.53'   │ 0        │ '-4.13'                 │
│ 1       │ 2   │ 'breakout' │ 27     │ '26'  │ '-3.20' │ '0.55'        │ '3.74'   │ 0        │ '-3.20'                 │
│ 2       │ 1.5 │ 'retest'   │ 25     │ '48'  │ '1.22'  │ '1.45'        │ '0.76'   │ 1        │ '1.27'                  │
│ 3       │ 2   │ 'retest'   │ 25     │ '44'  │ '1.70'  │ '1.57'        │ '1.42'   │ 1        │ '1.75'                  │
│ 4       │ 1.5 │ 'sweep'    │ 27     │ '44'  │ '-0.31' │ '0.92'        │ '2.06'   │ 1        │ '-0.09'                 │
│ 5       │ 2   │ 'sweep'    │ 27     │ '37'  │ '-0.81' │ '0.81'        │ '2.32'   │ 0        │ '-0.81'                 │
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
Data: SPY (1 new bars added to bars_spy_5m.json)
      2026-07-31 to 2026-12-24 (NY time), 103 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (43 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

┌─────────┬─────┬────────────┬────────┬───────┬─────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant    │ Trades │ Win % │ Net $   │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────┼────────┼───────┼─────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'breakout' │ 33     │ '48'  │ '1.54'  │ '1.49'        │ '1.53'   │ 0        │ '1.54'                  │
│ 1       │ 2   │ 'breakout' │ 33     │ '42'  │ '2.45'  │ '1.73'        │ '1.70'   │ 0        │ '2.45'                  │
│ 2       │ 1.5 │ 'retest'   │ 31     │ '32'  │ '-0.38' │ '0.88'        │ '1.25'   │ 0        │ '-0.38'                 │
│ 3       │ 2   │ 'retest'   │ 31     │ '23'  │ '-0.54' │ '0.85'        │ '1.36'   │ 0        │ '-0.54'                 │
│ 4       │ 1.5 │ 'sweep'    │ 28     │ '39'  │ '-0.89' │ '0.71'        │ '1.80'   │ 1        │ '-0.84'                 │
│ 5       │ 2   │ 'sweep'    │ 28     │ '25'  │ '-2.13' │ '0.41'        │ '2.13'   │ 1        │ '-2.07'                 │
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
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 27     │ 100    │ '44'  │ '-0.31' │ '0.92'        │ '2.06'   │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 0      │ 0      │ '-'   │ '0.00'  │ '0.00'        │ '0.00'   │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 10     │ 37     │ '50'  │ '0.59'  │ '1.55'        │ '0.54'   │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 6      │ 22     │ '33'  │ '-0.48' │ '0.62'        │ '1.07'   │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 10     │ 37     │ '50'  │ '-0.45' │ '0.68'        │ '0.82'   │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 0      │ 0      │ '-'   │ '0.00'  │ '0.00'        │ '0.00'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 4      │ 15     │ '75'  │ '0.42'  │ '2.89'        │ '0.22'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 27     │ 100    │ '44'  │ '-0.31' │ '0.92'        │ '2.06'   │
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
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 28     │ 100    │ '39'  │ '-0.89' │ '0.71'        │ '1.80'   │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 4      │ 14     │ '75'  │ '0.23'  │ '2.21'        │ '0.19'   │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 7      │ 25     │ '43'  │ '-0.55' │ '0.52'        │ '1.00'   │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 8      │ 29     │ '13'  │ '-1.69' │ '0.13'        │ '1.74'   │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 12     │ 43     │ '25'  │ '-1.36' │ '0.22'        │ '1.37'   │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 2      │ 7      │ '50'  │ '-0.09' │ '0.54'        │ '0.19'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 4      │ 14     │ '0'   │ '-1.15' │ '0.00'        │ '1.15'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 28     │ 100    │ '39'  │ '-0.89' │ '0.71'        │ '1.80'   │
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
│ 0       │ 1.5 │ 'with daily trend filter' │ 8      │ '63'  │ '1.38' │ '4.20'        │ '0.35'   │ 0        │ '1.38'                  │
│ 1       │ 1.5 │ 'no trend filter'         │ 15     │ '53'  │ '1.14' │ '1.81'        │ '0.79'   │ 0        │ '1.14'                  │
│ 2       │ 2   │ 'with daily trend filter' │ 8      │ '63'  │ '1.99' │ '5.59'        │ '0.35'   │ 0        │ '1.99'                  │
│ 3       │ 2   │ 'no trend filter'         │ 15     │ '53'  │ '2.06' │ '2.46'        │ '0.79'   │ 0        │ '2.06'                  │
└─────────┴─────┴───────────────────────────┴────────┴───────┴────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 46 trades to trades_spy_pdh_5m_since_2026-11-09.csv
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
│ 1       │ 1.5 │ 'no trend filter'         │ 10     │ '30'  │ '-0.73' │ '0.55'        │ '1.42'   │ 0        │ '-0.73'                 │
│ 2       │ 2   │ 'with daily trend filter' │ 5      │ '40'  │ '0.08'  │ '1.14'        │ '0.33'   │ 0        │ '0.08'                  │
│ 3       │ 2   │ 'no trend filter'         │ 10     │ '30'  │ '-0.43' │ '0.74'        │ '1.34'   │ 0        │ '-0.43'                 │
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
│ 0       │ 'fixed'  │ 'strategy exit (as forward-tested)' │ 19     │ '26'  │ '-1124.50' │ '0.66'        │ '1595.00' │ '622.00'     │
│ 1       │ 'be'     │ 'same target, break-even at +1R'    │ 19     │ '26'  │ '-926.00'  │ '0.70'        │ '1395.50' │ '622.00'     │
│ 2       │ 'trim'   │ 'half off at +1R, rest to target'   │ 19     │ '37'  │ '-1066.25' │ '0.65'        │ '1514.25' │ '466.00'     │
│ 3       │ 'runner' │ 'half off at +1R, rest trails 1R'   │ 19     │ '37'  │ '-1165.25' │ '0.62'        │ '1605.50' │ '430.00'     │
│ 4       │ 'trail'  │ 'no target, trail 1R after +1R'     │ 19     │ '37'  │ '-1124.00' │ '0.63'        │ '1578.00' │ '543.50'     │
│ 5       │ 'hold'   │ 'no target, hold to end of day'     │ 19     │ '26'  │ '-875.50'  │ '0.73'        │ '1593.00' │ '688.50'     │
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
│ 0       │ 'fixed'  │ 'strategy exit (as forward-tested)' │ 21     │ '29'  │ '-608.25' │ '0.59'        │ '874.25'  │ '238.00'     │
│ 1       │ 'be'     │ 'same target, break-even at +1R'    │ 21     │ '24'  │ '-485.75' │ '0.63'        │ '751.75'  │ '238.00'     │
│ 2       │ 'trim'   │ 'half off at +1R, rest to target'   │ 21     │ '38'  │ '-547.63' │ '0.58'        │ '746.13'  │ '178.00'     │
│ 3       │ 'runner' │ 'half off at +1R, rest trails 1R'   │ 21     │ '33'  │ '-775.75' │ '0.50'        │ '1059.25' │ '257.38'     │
│ 4       │ 'trail'  │ 'no target, trail 1R after +1R'     │ 21     │ '29'  │ '-942.00' │ '0.50'        │ '1378.00' │ '409.25'     │
│ 5       │ 'hold'   │ 'no target, hold to end of day'     │ 21     │ '24'  │ '-929.50' │ '0.54'        │ '1458.25' │ '455.50'     │
└─────────┴──────────┴─────────────────────────────────────┴────────┴───────┴───────────┴───────────────┴───────────┴──────────────┘
An exit is only worth switching to if it beats the strategy exit on BOTH markets (and 1m + 5m where tested).

```

_Pass rules (set in advance): 30+ trades, profit factor above 1.3, positive on BOTH markets._
