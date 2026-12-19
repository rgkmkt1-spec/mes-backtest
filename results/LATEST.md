# MES forward test - 2026-12-19 1:30 PM ET

## Heikin Ashi pullback (watch row 0: R:R 1, start 09:30)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Heikin Ashi pullback, 1m bars
Data: MES=F (9 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-18 (NY time), 70 trading days
FORWARD TEST: only counting trades from 2026-10-09 on (50 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant       │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1   │ 'start 09:30' │ 73     │ '41'  │ '-262.25' │ '0.73'        │ '473.50' │ 6        │ '-124.75'               │
│ 1       │ 1   │ 'start 09:45' │ 70     │ '41'  │ '-203.75' │ '0.77'        │ '415.00' │ 5        │ '-117.50'               │
│ 2       │ 1.5 │ 'start 09:30' │ 71     │ '32'  │ '-325.75' │ '0.72'        │ '408.50' │ 4        │ '-270.75'               │
│ 3       │ 1.5 │ 'start 09:45' │ 69     │ '33'  │ '-238.00' │ '0.78'        │ '327.75' │ 5        │ '-169.25'               │
│ 4       │ 2   │ 'start 09:30' │ 68     │ '25'  │ '-494.75' │ '0.62'        │ '638.00' │ 4        │ '-429.75'               │
│ 5       │ 2   │ 'start 09:45' │ 66     │ '27'  │ '-332.00' │ '0.72'        │ '475.25' │ 5        │ '-250.75'               │
└─────────┴─────┴───────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 417 trades to trades_ha_1m_since_2026-10-09.csv
"Same-bar" = trades where one 1m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Opening Range Breakout (watch row 4: R:R 2, 15-min range)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Opening Range Breakout, 1m bars
Data: MES=F (0 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-18 (NY time), 70 trading days
FORWARD TEST: only counting trades from 2026-10-09 on (50 trading days so far)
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
Max stop scaled x7.89 by typical first-15-min range 159.8 pts vs MES 20.3 pts: HA 63 pts, ORB 94.75 pts
Data: MNQ=F (1 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-18 (NY time), 100 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (49 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬────────┬────────────────┬────────┬───────┬────────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R    │ Variant        │ Trades │ Win % │ Net $      │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼────────┼────────────────┼────────┼───────┼────────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 'push' │ '30-min chart' │ 14     │ '43'  │ '2665.50'  │ '3.21'        │ '361.50'  │ 0        │ '2665.50'               │
│ 1       │ 2      │ '30-min chart' │ 14     │ '43'  │ '2893.00'  │ '3.40'        │ '327.00'  │ 0        │ '2893.00'               │
│ 2       │ 3      │ '30-min chart' │ 14     │ '43'  │ '2551.50'  │ '3.12'        │ '361.50'  │ 0        │ '2551.50'               │
│ 3       │ 'push' │ '15-min chart' │ 22     │ '32'  │ '248.00'   │ '1.13'        │ '1031.00' │ 0        │ '248.00'                │
│ 4       │ 2      │ '15-min chart' │ 22     │ '32'  │ '-644.00'  │ '0.67'        │ '813.50'  │ 0        │ '-644.00'               │
│ 5       │ 3      │ '15-min chart' │ 22     │ '32'  │ '-35.00'   │ '0.98'        │ '795.50'  │ 0        │ '-35.00'                │
│ 6       │ 'push' │ '5-min chart'  │ 62     │ '26'  │ '-513.00'  │ '0.88'        │ '1769.00' │ 0        │ '-513.00'               │
│ 7       │ 2      │ '5-min chart'  │ 62     │ '29'  │ '-1231.00' │ '0.71'        │ '1480.50' │ 1        │ '-960.50'               │
│ 8       │ 3      │ '5-min chart'  │ 62     │ '27'  │ '-608.50'  │ '0.86'        │ '1443.00' │ 0        │ '-608.50'               │
└─────────┴────────┴────────────────┴────────┴───────┴────────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 294 trades to trades_mnq_sd_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## 3AM-range liquidity sweep - MES (watch row 4: sweep, R:R 1.5) - started 2026-10-12
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Data: MES=F (1 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-18 (NY time), 100 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (49 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────┬────────┬───────┬────────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant    │ Trades │ Win % │ Net $      │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────┼────────┼───────┼────────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'breakout' │ 38     │ '47'  │ '647.75'   │ '1.45'        │ '495.00'  │ 0        │ '647.75'                │
│ 1       │ 2   │ 'breakout' │ 38     │ '45'  │ '1186.50'  │ '1.78'        │ '610.25'  │ 0        │ '1186.50'               │
│ 2       │ 1.5 │ 'retest'   │ 35     │ '34'  │ '190.00'   │ '1.18'        │ '317.00'  │ 0        │ '190.00'                │
│ 3       │ 2   │ 'retest'   │ 35     │ '26'  │ '65.00'    │ '1.05'        │ '448.00'  │ 0        │ '65.00'                 │
│ 4       │ 1.5 │ 'sweep'    │ 33     │ '27'  │ '-1049.75' │ '0.34'        │ '1067.00' │ 2        │ '-972.25'               │
│ 5       │ 2   │ 'sweep'    │ 33     │ '18'  │ '-1327.25' │ '0.24'        │ '1365.25' │ 1        │ '-1273.50'              │
└─────────┴─────┴────────────┴────────┴───────┴────────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 212 trades to trades_ldn_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous-day high/low retest - MES (watch row 3: no trend filter, R:R 2) - started 2026-10-12
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Previous-day high/low break & retest + daily 9/21 EMA trend, 5m bars
Data: MES=F (0 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-18 (NY time), 100 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (49 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────────────────┬────────┬───────┬──────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                   │ Trades │ Win % │ Net $    │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────┼────────┼───────┼──────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'with daily trend filter' │ 9      │ '67'  │ '470.75' │ '2.91'        │ '146.50' │ 0        │ '470.75'                │
│ 1       │ 1.5 │ 'no trend filter'         │ 23     │ '52'  │ '481.50' │ '1.54'        │ '402.50' │ 0        │ '481.50'                │
│ 2       │ 2   │ 'with daily trend filter' │ 9      │ '67'  │ '714.50' │ '3.90'        │ '146.50' │ 0        │ '714.50'                │
│ 3       │ 2   │ 'no trend filter'         │ 23     │ '43'  │ '781.50' │ '1.81'        │ '402.50' │ 0        │ '781.50'                │
└─────────┴─────┴───────────────────────────┴────────┴───────┴──────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 64 trades to trades_pdh_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous-day high/low retest - MNQ (watch row 3: no trend filter, R:R 2) - started 2026-10-12
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Previous-day high/low break & retest + daily 9/21 EMA trend, 5m bars
Max stop scaled x7.89 by typical first-15-min range 159.8 pts vs MES 20.3 pts: HA 63 pts, ORB 94.75 pts
Data: MNQ=F (0 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-18 (NY time), 100 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (49 trading days so far)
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
      2026-07-30 to 2026-12-18 (NY time), 100 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (49 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────────────────────────────────────────────────┬────────┬───────┬────────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                                                │ Trades │ Win % │ Net $      │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────────────────────────────────────────────────┼────────┼───────┼────────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 3   │ 'SCALP: 5-min range, 1-min gap, engulf entry (his 3R)' │ 9      │ '11'  │ '-935.00'  │ '0.38'        │ '1268.50' │ 0        │ '-935.00'               │
│ 1       │ 2   │ 'SCALP: same, 2R'                                      │ 9      │ '11'  │ '-1124.50' │ '0.25'        │ '1268.50' │ 0        │ '-1124.50'              │
│ 2       │ 2   │ 'DAY: 15-min range, 5-min gap, limit entry (his 2R)'   │ 18     │ '28'  │ '-1123.00' │ '0.66'        │ '1595.00' │ 0        │ '-1123.00'              │
│ 3       │ 3   │ 'DAY: same, 3R'                                        │ 18     │ '28'  │ '-853.50'  │ '0.74'        │ '1593.00' │ 0        │ '-853.50'               │
└─────────┴─────┴────────────────────────────────────────────────────────┴────────┴───────┴────────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 54 trades to trades_mnq_fvgo_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous 1-hour candle continuation - MNQ, 1-min (watch row 0: his rules, 2R + break-even at 1.5R) - started 2026-10-12
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Previous 1-hour candle bias + 1m counter-trend failure (lower high / higher low), break of swing, 1m bars
Max stop scaled x7.38 by typical first-15-min range 164.3 pts vs MES 22.3 pts: HA 59 pts, ORB 88.5 pts
Data: MNQ=F (8 new bars added to bars_mnq_1m.json)
      2026-09-09 to 2026-12-18 (NY time), 71 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (49 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────────────────────────────────────────────────────┬────────┬───────┬───────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                                                       │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────────────────────────────────────────┼────────┼───────┼───────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 2   │ '2R, break-even at 1.5R, current hour must agree (his rules)' │ 65     │ '35'  │ '381.50'  │ '1.11'        │ '940.50'  │ 0        │ '381.50'                │
│ 1       │ 2   │ '2R, no break-even move'                                      │ 64     │ '38'  │ '269.50'  │ '1.07'        │ '1156.00' │ 0        │ '269.50'                │
│ 2       │ 1.5 │ '1.5R, no break-even move'                                    │ 65     │ '45'  │ '150.00'  │ '1.05'        │ '812.50'  │ 0        │ '150.00'                │
│ 3       │ 2   │ '2R + break-even, no current-hour check'                      │ 116    │ '37'  │ '1243.00' │ '1.23'        │ '1000.00' │ 0        │ '1243.00'               │
└─────────┴─────┴───────────────────────────────────────────────────────────────┴────────┴───────┴───────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 310 trades to trades_mnq_hr1_1m_since_2026-10-12.csv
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
      2026-09-09 to 2026-12-18 (NY time), 71 trading days
FORWARD TEST: only counting trades from 2026-10-09 on (50 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant        │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1   │ '15-min range' │ 15     │ '53'  │ '45.50'   │ '1.04'        │ '579.50' │ 0        │ '45.50'                 │
│ 1       │ 1   │ '30-min range' │ 7      │ '43'  │ '-201.50' │ '0.67'        │ '451.00' │ 0        │ '-201.50'               │
│ 2       │ 1.5 │ '15-min range' │ 15     │ '47'  │ '63.50'   │ '1.05'        │ '579.50' │ 0        │ '63.50'                 │
│ 3       │ 1.5 │ '30-min range' │ 7      │ '43'  │ '-155.00' │ '0.75'        │ '444.00' │ 0        │ '-155.00'               │
│ 4       │ 2   │ '15-min range' │ 15     │ '40'  │ '193.50'  │ '1.15'        │ '579.50' │ 0        │ '193.50'                │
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
      2026-07-30 to 2026-12-18 (NY time), 100 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (49 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬────────┬────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R    │ Variant        │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼────────┼────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 'push' │ '30-min chart' │ 8      │ '25'  │ '576.50'  │ '2.97'        │ '153.50' │ 0        │ '576.50'                │
│ 1       │ 2      │ '30-min chart' │ 8      │ '25'  │ '730.25'  │ '3.49'        │ '153.50' │ 0        │ '730.25'                │
│ 2       │ 3      │ '30-min chart' │ 8      │ '25'  │ '695.25'  │ '3.37'        │ '153.50' │ 0        │ '695.25'                │
│ 3       │ 'push' │ '15-min chart' │ 24     │ '25'  │ '-375.50' │ '0.67'        │ '779.75' │ 0        │ '-375.50'               │
│ 4       │ 2      │ '15-min chart' │ 24     │ '25'  │ '-538.00' │ '0.53'        │ '887.25' │ 0        │ '-538.00'               │
│ 5       │ 3      │ '15-min chart' │ 24     │ '21'  │ '-594.25' │ '0.52'        │ '891.75' │ 0        │ '-594.25'               │
│ 6       │ 'push' │ '5-min chart'  │ 68     │ '32'  │ '1164.00' │ '1.66'        │ '236.00' │ 0        │ '1164.00'               │
│ 7       │ 2      │ '5-min chart'  │ 68     │ '35'  │ '964.00'  │ '1.51'        │ '380.50' │ 1        │ '1021.50'               │
│ 8       │ 3      │ '5-min chart'  │ 68     │ '29'  │ '512.75'  │ '1.24'        │ '779.00' │ 1        │ '589.00'                │
└─────────┴────────┴────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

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
      2026-07-30 to 2026-12-18 (NY time), 100 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (49 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────┬────────┬───────┬───────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant    │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────┼────────┼───────┼───────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'breakout' │ 40     │ '35'  │ '-843.50' │ '0.84'        │ '2612.00' │ 0        │ '-843.50'               │
│ 1       │ 2   │ 'breakout' │ 40     │ '33'  │ '-650.50' │ '0.88'        │ '2612.00' │ 0        │ '-650.50'               │
│ 2       │ 1.5 │ 'retest'   │ 29     │ '38'  │ '-342.50' │ '0.86'        │ '907.00'  │ 0        │ '-342.50'               │
│ 3       │ 2   │ 'retest'   │ 29     │ '38'  │ '387.50'  │ '1.15'        │ '819.50'  │ 0        │ '387.50'                │
│ 4       │ 1.5 │ 'sweep'    │ 34     │ '50'  │ '182.00'  │ '1.08'        │ '1214.00' │ 3        │ '617.00'                │
│ 5       │ 2   │ 'sweep'    │ 34     │ '44'  │ '274.50'  │ '1.10'        │ '1497.50' │ 1        │ '407.00'                │
└─────────┴─────┴────────────┴────────┴───────┴───────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 206 trades to trades_mnq_ldn_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## First-candle FVG day entry on MES (watch row 2: R:R 2)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: First-candle range break with a fair value gap, then gap retest (5m data), 5m bars
Data: MES=F (0 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-18 (NY time), 100 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (49 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────────────────────────────────────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                                                │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────────────────────────────────────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 3   │ 'SCALP: 5-min range, 1-min gap, engulf entry (his 3R)' │ 12     │ '17'  │ '-289.00' │ '0.59'        │ '564.50' │ 0        │ '-289.00'               │
│ 1       │ 2   │ 'SCALP: same, 2R'                                      │ 12     │ '25'  │ '11.00'   │ '1.02'        │ '277.25' │ 0        │ '11.00'                 │
│ 2       │ 2   │ 'DAY: 15-min range, 5-min gap, limit entry (his 2R)'   │ 21     │ '29'  │ '-608.25' │ '0.59'        │ '874.25' │ 0        │ '-608.25'               │
│ 3       │ 3   │ 'DAY: same, 3R'                                        │ 21     │ '29'  │ '-184.50' │ '0.87'        │ '638.25' │ 0        │ '-184.50'               │
└─────────┴─────┴────────────────────────────────────────────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 66 trades to trades_fvgo_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous 1-hour candle continuation on MES, 1-min (watch row 0: his rules)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Previous 1-hour candle bias + 1m counter-trend failure (lower high / higher low), break of swing, 1m bars
Data: MES=F (0 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-18 (NY time), 70 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (49 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────────────────────────────────────────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                                                       │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────────────────────────────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 2   │ '2R, break-even at 1.5R, current hour must agree (his rules)' │ 36     │ '28'  │ '-265.75' │ '0.71'        │ '427.00' │ 0        │ '-265.75'               │
│ 1       │ 2   │ '2R, no break-even move'                                      │ 36     │ '31'  │ '-235.75' │ '0.77'        │ '456.75' │ 0        │ '-235.75'               │
│ 2       │ 1.5 │ '1.5R, no break-even move'                                    │ 36     │ '39'  │ '-202.00' │ '0.78'        │ '427.00' │ 0        │ '-202.00'               │
│ 3       │ 2   │ '2R + break-even, no current-hour check'                      │ 74     │ '36'  │ '199.50'  │ '1.11'        │ '391.75' │ 0        │ '199.50'                │
└─────────┴─────┴───────────────────────────────────────────────────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 182 trades to trades_hr1_1m_since_2026-10-12.csv
"Same-bar" = trades where one 1m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

# Filter tracks (locked 2026-10-10, started 2026-10-12) - compare the watched filter row to the 'none' row

## ORB + 200 EMA trend + skip choppy - MES, 1-min (watch filter: ema+chop)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Opening Range Breakout, 1m bars
Data: MES=F (0 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-18 (NY time), 70 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (49 trading days so far)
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
      2026-09-09 to 2026-12-18 (NY time), 71 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (49 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: 15-min range (R:R 2)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬───────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $     │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼───────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 15     │ 100    │ '40'  │ '193.50'  │ '1.15'        │ '579.50' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 7      │ 47     │ '43'  │ '42.50'   │ '1.07'        │ '410.50' │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 2      │ 13     │ '50'  │ '-108.50' │ '0.30'        │ '154.00' │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 12     │ 80     │ '42'  │ '165.50'  │ '1.16'        │ '450.00' │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 2      │ 13     │ '100' │ '375.50'  │ 'inf'         │ '0.00'   │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 1      │ 7      │ '100' │ '45.50'   │ 'inf'         │ '0.00'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 1      │ 7      │ '100' │ '45.50'   │ 'inf'         │ '0.00'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 15     │ 100    │ '40'  │ '193.50'  │ '1.15'        │ '579.50' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴───────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## 3AM-range sweep + VWAP side - MES (watch filter: vwap)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Data: MES=F (0 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-18 (NY time), 100 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (49 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: sweep (R:R 1.5)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬────────────┬───────────────┬───────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $      │ Profit factor │ Max DD $  │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼────────────┼───────────────┼───────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 33     │ 100    │ '27'  │ '-1049.75' │ '0.34'        │ '1067.00' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 3      │ 9      │ '0'   │ '-277.25'  │ '0.00'        │ '277.25'  │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 9      │ 27     │ '22'  │ '-195.50'  │ '0.39'        │ '215.25'  │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 10     │ 30     │ '20'  │ '-816.25'  │ '0.15'        │ '900.25'  │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 16     │ 48     │ '31'  │ '-503.25'  │ '0.35'        │ '606.25'  │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 1      │ 3      │ '0'   │ '-78.25'   │ '0.00'        │ '78.25'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 4      │ 12     │ '0'   │ '-181.75'  │ '0.00'        │ '181.75'  │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 33     │ 100    │ '27'  │ '-1049.75' │ '0.34'        │ '1067.00' │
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
      2026-07-30 to 2026-12-18 (NY time), 100 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (49 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: sweep (R:R 1.5)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬───────────┬───────────────┬───────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $     │ Profit factor │ Max DD $  │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼───────────┼───────────────┼───────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 34     │ 100    │ '50'  │ '182.00'  │ '1.08'        │ '1214.00' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 2      │ 6      │ '50'  │ '-13.50'  │ '0.85'        │ '90.00'   │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 6      │ 18     │ '17'  │ '-618.00' │ '0.11'        │ '694.50'  │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 11     │ 32     │ '36'  │ '-362.50' │ '0.74'        │ '980.00'  │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 12     │ 35     │ '58'  │ '127.50'  │ '1.22'        │ '508.00'  │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 0      │ 0      │ '-'   │ '0.00'    │ '0.00'        │ '0.00'    │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 2      │ 6      │ '0'   │ '-285.50' │ '0.00'        │ '285.50'  │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 34     │ 100    │ '50'  │ '182.00'  │ '1.08'        │ '1214.00' │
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
      2026-09-09 to 2026-12-18 (NY time), 71 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (49 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: 2R, break-even at 1.5R, current hour must agree (his rules) (R:R 2)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬───────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $     │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼───────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 65     │ 100    │ '35'  │ '381.50'  │ '1.11'        │ '940.50' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 47     │ 72     │ '38'  │ '370.50'  │ '1.14'        │ '987.00' │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 38     │ 58     │ '32'  │ '165.50'  │ '1.09'        │ '614.00' │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 46     │ 71     │ '39'  │ '458.00'  │ '1.20'        │ '549.50' │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 20     │ 31     │ '30'  │ '-142.00' │ '0.88'        │ '451.50' │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 15     │ 23     │ '33'  │ '-125.00' │ '0.88'        │ '532.00' │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 15     │ 23     │ '27'  │ '-11.50'  │ '0.98'        │ '269.50' │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 60     │ 92     │ '37'  │ '562.50'  │ '1.18'        │ '781.50' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴───────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## Previous 1-hour candle + 200 EMA trend - MES, 1-min (watch filter: ema)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Previous 1-hour candle bias + 1m counter-trend failure (lower high / higher low), break of swing, 1m bars
Data: MES=F (0 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-18 (NY time), 70 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (49 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: 2R, break-even at 1.5R, current hour must agree (his rules) (R:R 2)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬───────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $     │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼───────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 36     │ 100    │ '28'  │ '-265.75' │ '0.71'        │ '427.00' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 29     │ 81     │ '24'  │ '-269.25' │ '0.64'        │ '411.75' │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 23     │ 64     │ '26'  │ '-234.75' │ '0.61'        │ '287.25' │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 32     │ 89     │ '25'  │ '-325.25' │ '0.61'        │ '467.75' │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 17     │ 47     │ '29'  │ '-204.00' │ '0.62'        │ '337.25' │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 12     │ 33     │ '25'  │ '-146.50' │ '0.62'        │ '235.75' │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 12     │ 33     │ '42'  │ '-4.00'   │ '0.99'        │ '137.25' │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 34     │ 94     │ '29'  │ '-209.25' │ '0.76'        │ '370.50' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴───────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

# $100 ETF tracks - fractional shares, $0 commission (locked 2026-10-23, started 2026-10-26). Net $ on a $100 account = % return

## 3AM-range sweep - QQQ (watch row 4: sweep, R:R 1.5)
```

Market: QQQ (Nasdaq-100 ETF), $100 account = 0.140 shares (fractional), $0.14 per $1 move
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x0.19 by typical first-15-min range 3.8 pts vs MES 20.3 pts: HA 1.5 pts, ORB 2.25 pts
Data: QQQ (1 new bars added to bars_qqq_5m.json)
      2026-07-31 to 2026-12-18 (NY time), 99 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (39 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

┌─────────┬─────┬────────────┬────────┬───────┬─────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant    │ Trades │ Win % │ Net $   │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────┼────────┼───────┼─────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'breakout' │ 26     │ '27'  │ '-3.85' │ '0.44'        │ '4.26'   │ 0        │ '-3.85'                 │
│ 1       │ 2   │ 'breakout' │ 26     │ '27'  │ '-2.93' │ '0.58'        │ '3.47'   │ 0        │ '-2.93'                 │
│ 2       │ 1.5 │ 'retest'   │ 21     │ '43'  │ '0.66'  │ '1.26'        │ '0.76'   │ 1        │ '0.71'                  │
│ 3       │ 2   │ 'retest'   │ 21     │ '38'  │ '0.92'  │ '1.32'        │ '1.41'   │ 1        │ '0.97'                  │
│ 4       │ 1.5 │ 'sweep'    │ 25     │ '44'  │ '-0.48' │ '0.87'        │ '2.06'   │ 1        │ '-0.27'                 │
│ 5       │ 2   │ 'sweep'    │ 25     │ '36'  │ '-1.12' │ '0.72'        │ '2.32'   │ 0        │ '-1.12'                 │
└─────────┴─────┴────────────┴────────┴───────┴─────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 144 trades to trades_qqq_ldn_5m_since_2026-10-26.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## 3AM-range sweep - SPY (watch row 4: sweep, R:R 1.5)
```

Market: SPY (S&P 500 ETF), $100 account = 0.131 shares (fractional), $0.13 per $1 move
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x0.10 by typical first-15-min range 1.9 pts vs MES 20.3 pts: HA 0.75 pts, ORB 1.25 pts
Data: SPY (1 new bars added to bars_spy_5m.json)
      2026-07-31 to 2026-12-18 (NY time), 99 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (39 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

┌─────────┬─────┬────────────┬────────┬───────┬─────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant    │ Trades │ Win % │ Net $   │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────┼────────┼───────┼─────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'breakout' │ 30     │ '53'  │ '2.09'  │ '1.81'        │ '1.53'   │ 0        │ '2.09'                  │
│ 1       │ 2   │ 'breakout' │ 30     │ '47'  │ '3.00'  │ '2.07'        │ '1.70'   │ 0        │ '3.00'                  │
│ 2       │ 1.5 │ 'retest'   │ 28     │ '36'  │ '-0.07' │ '0.97'        │ '1.24'   │ 0        │ '-0.07'                 │
│ 3       │ 2   │ 'retest'   │ 28     │ '25'  │ '-0.24' │ '0.92'        │ '1.36'   │ 0        │ '-0.24'                 │
│ 4       │ 1.5 │ 'sweep'    │ 25     │ '40'  │ '-1.01' │ '0.65'        │ '1.80'   │ 0        │ '-1.01'                 │
│ 5       │ 2   │ 'sweep'    │ 25     │ '28'  │ '-1.85' │ '0.44'        │ '2.01'   │ 0        │ '-1.85'                 │
└─────────┴─────┴────────────┴────────┴───────┴─────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 166 trades to trades_spy_ldn_5m_since_2026-10-26.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## 3AM-range sweep + VWAP side - QQQ (watch filter: vwap)
```

Market: QQQ (Nasdaq-100 ETF), $100 account = 0.140 shares (fractional), $0.14 per $1 move
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x0.19 by typical first-15-min range 3.8 pts vs MES 20.3 pts: HA 1.5 pts, ORB 2.25 pts
Data: QQQ (1 new bars added to bars_qqq_5m.json)
      2026-07-31 to 2026-12-18 (NY time), 99 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (39 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

Filter test on the forward-test row: sweep (R:R 1.5)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬─────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $   │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼─────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 25     │ 100    │ '44'  │ '-0.48' │ '0.87'        │ '2.06'   │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 0      │ 0      │ '-'   │ '0.00'  │ '0.00'        │ '0.00'   │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 9      │ 36     │ '56'  │ '0.80'  │ '1.95'        │ '0.54'   │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 5      │ 20     │ '20'  │ '-0.88' │ '0.31'        │ '1.07'   │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 10     │ 40     │ '50'  │ '-0.45' │ '0.68'        │ '0.81'   │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 0      │ 0      │ '-'   │ '0.00'  │ '0.00'        │ '0.00'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 4      │ 16     │ '75'  │ '0.42'  │ '2.89'        │ '0.22'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 25     │ 100    │ '44'  │ '-0.48' │ '0.87'        │ '2.06'   │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴─────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## 3AM-range sweep + VWAP side - SPY (watch filter: vwap)
```

Market: SPY (S&P 500 ETF), $100 account = 0.131 shares (fractional), $0.13 per $1 move
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x0.10 by typical first-15-min range 1.9 pts vs MES 20.3 pts: HA 0.75 pts, ORB 1.25 pts
Data: SPY (1 new bars added to bars_spy_5m.json)
      2026-07-31 to 2026-12-18 (NY time), 99 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (39 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

Filter test on the forward-test row: sweep (R:R 1.5)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬─────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $   │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼─────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 25     │ 100    │ '40'  │ '-1.01' │ '0.65'        │ '1.80'   │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 4      │ 16     │ '75'  │ '0.23'  │ '2.21'        │ '0.19'   │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 7      │ 28     │ '43'  │ '-0.55' │ '0.52'        │ '1.00'   │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 7      │ 28     │ '14'  │ '-1.58' │ '0.14'        │ '1.74'   │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 12     │ 48     │ '25'  │ '-1.36' │ '0.22'        │ '1.37'   │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 2      │ 8      │ '50'  │ '-0.09' │ '0.54'        │ '0.19'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 4      │ 16     │ '0'   │ '-1.15' │ '0.00'        │ '1.15'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 25     │ 100    │ '40'  │ '-1.01' │ '0.65'        │ '1.80'   │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴─────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## ORB 15-min, 2R + trend & skip choppy - SPY, 5-min (watch filter: ema+chop)
```

Market: SPY (S&P 500 ETF), $100 account = 0.131 shares (fractional), $0.13 per $1 move
Strategy: Opening Range Breakout, 5m bars
Max stop scaled x0.10 by typical first-15-min range 1.9 pts vs MES 20.3 pts: HA 0.75 pts, ORB 1.25 pts
Data: SPY (1 new bars added to bars_spy_5m.json)
      2026-07-31 to 2026-12-18 (NY time), 99 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (39 trading days so far)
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
Max stop scaled x0.19 by typical first-15-min range 3.8 pts vs MES 20.3 pts: HA 1.5 pts, ORB 2.25 pts
Data: QQQ (1 new bars added to bars_qqq_5m.json)
      2026-07-31 to 2026-12-18 (NY time), 99 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (39 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

Filter test on the forward-test row: 15-min range (R:R 2)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬─────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $   │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼─────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 4      │ 100    │ '25'  │ '-0.28' │ '0.68'        │ '0.88'   │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 2      │ 50     │ '50'  │ '0.33'  │ '2.23'        │ '0.27'   │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 1      │ 25     │ '0'   │ '-0.27' │ '0.00'        │ '0.27'   │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 4      │ 100    │ '25'  │ '-0.28' │ '0.68'        │ '0.88'   │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 0      │ 0      │ '-'   │ '0.00'  │ '0.00'        │ '0.00'   │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 0      │ 0      │ '-'   │ '0.00'  │ '0.00'        │ '0.00'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 0      │ 0      │ '-'   │ '0.00'  │ '0.00'        │ '0.00'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 4      │ 100    │ '25'  │ '-0.28' │ '0.68'        │ '0.88'   │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴─────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

# $100 ETF tracks, round 2 - previous-day high/low retest (locked 2026-11-07, started 2026-11-09)

## Previous-day high/low retest - SPY (watch row 3: no trend filter, R:R 2)
```

Market: SPY (S&P 500 ETF), $100 account = 0.131 shares (fractional), $0.13 per $1 move
Strategy: Previous-day high/low break & retest + daily 9/21 EMA trend, 5m bars
Max stop scaled x0.10 by typical first-15-min range 1.9 pts vs MES 20.3 pts: HA 0.75 pts, ORB 1.25 pts
Data: SPY (1 new bars added to bars_spy_5m.json)
      2026-07-31 to 2026-12-18 (NY time), 99 trading days
FORWARD TEST: only counting trades from 2026-11-09 on (29 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

┌─────────┬─────┬───────────────────────────┬────────┬───────┬────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                   │ Trades │ Win % │ Net $  │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────┼────────┼───────┼────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'with daily trend filter' │ 7      │ '57'  │ '1.28' │ '3.95'        │ '0.35'   │ 0        │ '1.28'                  │
│ 1       │ 1.5 │ 'no trend filter'         │ 13     │ '46'  │ '0.88' │ '1.62'        │ '0.78'   │ 0        │ '0.88'                  │
│ 2       │ 2   │ 'with daily trend filter' │ 7      │ '57'  │ '1.84' │ '5.27'        │ '0.35'   │ 0        │ '1.84'                  │
│ 3       │ 2   │ 'no trend filter'         │ 13     │ '46'  │ '1.71' │ '2.21'        │ '0.78'   │ 0        │ '1.71'                  │
└─────────┴─────┴───────────────────────────┴────────┴───────┴────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 40 trades to trades_spy_pdh_5m_since_2026-11-09.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous-day high/low retest - QQQ (watch row 3: no trend filter, R:R 2)
```

Market: QQQ (Nasdaq-100 ETF), $100 account = 0.140 shares (fractional), $0.14 per $1 move
Strategy: Previous-day high/low break & retest + daily 9/21 EMA trend, 5m bars
Max stop scaled x0.19 by typical first-15-min range 3.8 pts vs MES 20.3 pts: HA 1.5 pts, ORB 2.25 pts
Data: QQQ (1 new bars added to bars_qqq_5m.json)
      2026-07-31 to 2026-12-18 (NY time), 99 trading days
FORWARD TEST: only counting trades from 2026-11-09 on (29 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

┌─────────┬─────┬───────────────────────────┬────────┬───────┬─────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                   │ Trades │ Win % │ Net $   │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────┼────────┼───────┼─────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'with daily trend filter' │ 5      │ '40'  │ '-0.09' │ '0.85'        │ '0.39'   │ 0        │ '-0.09'                 │
│ 1       │ 1.5 │ 'no trend filter'         │ 10     │ '30'  │ '-0.73' │ '0.55'        │ '1.41'   │ 0        │ '-0.73'                 │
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
      2026-07-30 to 2026-12-18 (NY time), 100 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (49 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Exit test on the forward-test row: DAY: 15-min range, 5-min gap, limit entry (his 2R) (R:R 2)

┌─────────┬──────────┬─────────────────────────────────────┬────────┬───────┬────────────┬───────────────┬───────────┬──────────────┐
│ (index) │ Exit     │ What                                │ Trades │ Win % │ Net $      │ Profit factor │ Max DD $  │ Best trade $ │
├─────────┼──────────┼─────────────────────────────────────┼────────┼───────┼────────────┼───────────────┼───────────┼──────────────┤
│ 0       │ 'fixed'  │ 'strategy exit (as forward-tested)' │ 18     │ '28'  │ '-1123.00' │ '0.66'        │ '1595.00' │ '622.00'     │
│ 1       │ 'be'     │ 'same target, break-even at +1R'    │ 18     │ '28'  │ '-923.50'  │ '0.70'        │ '1395.50' │ '622.00'     │
│ 2       │ 'trim'   │ 'half off at +1R, rest to target'   │ 18     │ '33'  │ '-1160.75' │ '0.62'        │ '1514.25' │ '466.00'     │
│ 3       │ 'runner' │ 'half off at +1R, rest trails 1R'   │ 18     │ '33'  │ '-1265.25' │ '0.59'        │ '1605.50' │ '430.00'     │
│ 4       │ 'trail'  │ 'no target, trail 1R after +1R'     │ 18     │ '33'  │ '-1132.50' │ '0.63'        │ '1578.00' │ '543.50'     │
│ 5       │ 'hold'   │ 'no target, hold to end of day'     │ 18     │ '28'  │ '-874.00'  │ '0.73'        │ '1593.00' │ '688.50'     │
└─────────┴──────────┴─────────────────────────────────────┴────────┴───────┴────────────┴───────────────┴───────────┴──────────────┘
An exit is only worth switching to if it beats the strategy exit on BOTH markets (and 1m + 5m where tested).

```

## First-candle FVG day entry + trailing stop - MES (watch exit: trail)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: First-candle range break with a fair value gap, then gap retest (5m data), 5m bars
Data: MES=F (0 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-18 (NY time), 100 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (49 trading days so far)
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
