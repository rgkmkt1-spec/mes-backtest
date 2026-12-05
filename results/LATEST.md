# MES forward test - 2026-12-04 10:40 PM ET

## Heikin Ashi pullback (watch row 0: R:R 1, start 09:30)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Heikin Ashi pullback, 1m bars
Data: MES=F (6845 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-04 (NY time), 60 trading days
FORWARD TEST: only counting trades from 2026-10-09 on (40 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant       │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1   │ 'start 09:30' │ 54     │ '33'  │ '-426.75' │ '0.48'        │ '464.75' │ 6        │ '-289.25'               │
│ 1       │ 1   │ 'start 09:45' │ 51     │ '33'  │ '-369.50' │ '0.49'        │ '407.50' │ 5        │ '-283.25'               │
│ 2       │ 1.5 │ 'start 09:30' │ 53     │ '30'  │ '-309.75' │ '0.64'        │ '387.75' │ 4        │ '-254.75'               │
│ 3       │ 1.5 │ 'start 09:45' │ 51     │ '31'  │ '-223.25' │ '0.71'        │ '327.75' │ 5        │ '-154.50'               │
│ 4       │ 2   │ 'start 09:30' │ 50     │ '20'  │ '-513.75' │ '0.47'        │ '629.25' │ 4        │ '-448.75'               │
│ 5       │ 2   │ 'start 09:45' │ 48     │ '23'  │ '-352.25' │ '0.58'        │ '467.75' │ 5        │ '-271.00'               │
└─────────┴─────┴───────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 307 trades to trades_ha_1m_since_2026-10-09.csv
"Same-bar" = trades where one 1m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Opening Range Breakout (watch row 4: R:R 2, 15-min range)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Opening Range Breakout, 1m bars
Data: MES=F (1 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-04 (NY time), 60 trading days
FORWARD TEST: only counting trades from 2026-10-09 on (40 trading days so far)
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
Max stop scaled x7.87 by typical first-15-min range 149.5 pts vs MES 19.0 pts: HA 63 pts, ORB 94.5 pts
Data: MNQ=F (1375 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-04 (NY time), 90 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (39 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬────────┬────────────────┬────────┬───────┬───────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R    │ Variant        │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼────────┼────────────────┼────────┼───────┼───────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 'push' │ '30-min chart' │ 9      │ '44'  │ '1837.00' │ '3.43'        │ '389.00'  │ 0        │ '1837.00'               │
│ 1       │ 2      │ '30-min chart' │ 9      │ '44'  │ '2391.50' │ '4.17'        │ '350.50'  │ 0        │ '2391.50'               │
│ 2       │ 3      │ '30-min chart' │ 9      │ '44'  │ '2296.50' │ '4.04'        │ '389.00'  │ 0        │ '2296.50'               │
│ 3       │ 'push' │ '15-min chart' │ 16     │ '44'  │ '1386.00' │ '2.29'        │ '301.00'  │ 0        │ '1386.00'               │
│ 4       │ 2      │ '15-min chart' │ 16     │ '44'  │ '43.00'   │ '1.04'        │ '411.50'  │ 0        │ '43.00'                 │
│ 5       │ 3      │ '15-min chart' │ 16     │ '44'  │ '553.00'  │ '1.52'        │ '340.50'  │ 0        │ '553.00'                │
│ 6       │ 'push' │ '5-min chart'  │ 46     │ '28'  │ '121.00'  │ '1.04'        │ '1212.00' │ 0        │ '121.00'                │
│ 7       │ 2      │ '5-min chart'  │ 46     │ '28'  │ '-890.50' │ '0.72'        │ '1279.00' │ 1        │ '-620.00'               │
│ 8       │ 3      │ '5-min chart'  │ 46     │ '26'  │ '-525.00' │ '0.84'        │ '1367.00' │ 0        │ '-525.00'               │
└─────────┴────────┴────────────────┴────────┴───────┴───────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 213 trades to trades_mnq_sd_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## 3AM-range liquidity sweep - MES (watch row 4: sweep, R:R 1.5) - started 2026-10-12
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Data: MES=F (1375 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-04 (NY time), 90 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (39 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────┬────────┬───────┬────────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant    │ Trades │ Win % │ Net $      │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────┼────────┼───────┼────────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'breakout' │ 30     │ '43'  │ '252.50'   │ '1.21'        │ '467.50'  │ 0        │ '252.50'                │
│ 1       │ 2   │ 'breakout' │ 30     │ '40'  │ '577.50'   │ '1.46'        │ '534.50'  │ 0        │ '577.50'                │
│ 2       │ 1.5 │ 'retest'   │ 26     │ '31'  │ '-83.25'   │ '0.89'        │ '315.75'  │ 0        │ '-83.25'                │
│ 3       │ 2   │ 'retest'   │ 26     │ '23'  │ '-157.00'  │ '0.83'        │ '446.75'  │ 0        │ '-157.00'               │
│ 4       │ 1.5 │ 'sweep'    │ 27     │ '26'  │ '-1007.75' │ '0.28'        │ '1025.00' │ 2        │ '-926.50'               │
│ 5       │ 2   │ 'sweep'    │ 27     │ '22'  │ '-1021.50' │ '0.30'        │ '1096.50' │ 1        │ '-967.75'               │
└─────────┴─────┴────────────┴────────┴───────┴────────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 166 trades to trades_ldn_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous-day high/low retest - MES (watch row 3: no trend filter, R:R 2) - started 2026-10-12
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Previous-day high/low break & retest + daily 9/21 EMA trend, 5m bars
Data: MES=F (1 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-04 (NY time), 90 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (39 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────────────────┬────────┬───────┬──────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                   │ Trades │ Win % │ Net $    │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────┼────────┼───────┼──────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'with daily trend filter' │ 8      │ '63'  │ '426.50' │ '2.74'        │ '146.50' │ 0        │ '426.50'                │
│ 1       │ 1.5 │ 'no trend filter'         │ 20     │ '50'  │ '258.75' │ '1.31'        │ '402.50' │ 0        │ '258.75'                │
│ 2       │ 2   │ 'with daily trend filter' │ 8      │ '63'  │ '655.25' │ '3.68'        │ '146.50' │ 0        │ '655.25'                │
│ 3       │ 2   │ 'no trend filter'         │ 20     │ '40'  │ '468.75' │ '1.53'        │ '402.50' │ 0        │ '468.75'                │
└─────────┴─────┴───────────────────────────┴────────┴───────┴──────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 56 trades to trades_pdh_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous-day high/low retest - MNQ (watch row 3: no trend filter, R:R 2) - started 2026-10-12
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Previous-day high/low break & retest + daily 9/21 EMA trend, 5m bars
Max stop scaled x7.67 by typical first-15-min range 149.5 pts vs MES 19.5 pts: HA 61.25 pts, ORB 92 pts
Data: MNQ=F (1 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-04 (NY time), 90 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (39 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────────────────┬────────┬───────┬──────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                   │ Trades │ Win % │ Net $    │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────┼────────┼───────┼──────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'with daily trend filter' │ 4      │ '75'  │ '386.00' │ '3.30'        │ '168.00' │ 0        │ '386.00'                │
│ 1       │ 1.5 │ 'no trend filter'         │ 11     │ '55'  │ '268.00' │ '1.33'        │ '721.00' │ 0        │ '268.00'                │
│ 2       │ 2   │ 'with daily trend filter' │ 4      │ '75'  │ '573.00' │ '4.41'        │ '168.00' │ 0        │ '573.00'                │
│ 3       │ 2   │ 'no trend filter'         │ 11     │ '55'  │ '633.50' │ '1.78'        │ '721.00' │ 0        │ '633.50'                │
└─────────┴─────┴───────────────────────────┴────────┴───────┴──────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 30 trades to trades_mnq_pdh_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## First-candle FVG, day entry - MNQ (watch row 2: 15-min range, 5-min gap, limit, R:R 2) - started 2026-10-12
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: First-candle range break with a fair value gap, then gap retest (5m data), 5m bars
Max stop scaled x7.67 by typical first-15-min range 149.5 pts vs MES 19.5 pts: HA 61.25 pts, ORB 92 pts
Data: MNQ=F (1 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-04 (NY time), 90 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (39 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────────────────────────────────────────────────┬────────┬───────┬───────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                                                │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────────────────────────────────────────────────┼────────┼───────┼───────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 3   │ 'SCALP: 5-min range, 1-min gap, engulf entry (his 3R)' │ 8      │ '13'  │ '-731.50' │ '0.44'        │ '1065.00' │ 0        │ '-731.50'               │
│ 1       │ 2   │ 'SCALP: same, 2R'                                      │ 8      │ '13'  │ '-921.00' │ '0.29'        │ '1065.00' │ 0        │ '-921.00'               │
│ 2       │ 2   │ 'DAY: 15-min range, 5-min gap, limit entry (his 2R)'   │ 14     │ '29'  │ '-986.50' │ '0.63'        │ '1127.50' │ 0        │ '-986.50'               │
│ 3       │ 3   │ 'DAY: same, 3R'                                        │ 14     │ '29'  │ '-952.50' │ '0.64'        │ '1125.50' │ 0        │ '-952.50'               │
└─────────┴─────┴────────────────────────────────────────────────────────┴────────┴───────┴───────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 44 trades to trades_mnq_fvgo_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous 1-hour candle continuation - MNQ, 1-min (watch row 0: his rules, 2R + break-even at 1.5R) - started 2026-10-12
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Previous 1-hour candle bias + 1m counter-trend failure (lower high / higher low), break of swing, 1m bars
Max stop scaled x7.81 by typical first-15-min range 158.3 pts vs MES 20.3 pts: HA 62.5 pts, ORB 93.75 pts
Data: MNQ=F (6845 new bars added to bars_mnq_1m.json)
      2026-09-09 to 2026-12-04 (NY time), 61 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (39 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────────────────────────────────────────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                                                       │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────────────────────────────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 2   │ '2R, break-even at 1.5R, current hour must agree (his rules)' │ 52     │ '40'  │ '968.00'  │ '1.38'        │ '462.50' │ 0        │ '968.00'                │
│ 1       │ 2   │ '2R, no break-even move'                                      │ 52     │ '40'  │ '661.50'  │ '1.23'        │ '591.50' │ 0        │ '661.50'                │
│ 2       │ 1.5 │ '1.5R, no break-even move'                                    │ 52     │ '48'  │ '560.50'  │ '1.22'        │ '498.50' │ 0        │ '560.50'                │
│ 3       │ 2   │ '2R + break-even, no current-hour check'                      │ 94     │ '40'  │ '1934.50' │ '1.46'        │ '711.00' │ 0        │ '1934.50'               │
└─────────┴─────┴───────────────────────────────────────────────────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 250 trades to trades_mnq_hr1_1m_since_2026-10-12.csv
"Same-bar" = trades where one 1m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

# Confirmation tracks (same locked versions, other market)

## ORB on MNQ (watch row 4: R:R 2, 15-min range)
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Opening Range Breakout, 1m bars
Max stop scaled x7.81 by typical first-15-min range 158.3 pts vs MES 20.3 pts: HA 62.5 pts, ORB 93.75 pts
Data: MNQ=F (1 new bars added to bars_mnq_1m.json)
      2026-09-09 to 2026-12-04 (NY time), 61 trading days
FORWARD TEST: only counting trades from 2026-10-09 on (40 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant        │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1   │ '15-min range' │ 15     │ '40'  │ '-649.50' │ '0.55'        │ '772.50' │ 0        │ '-649.50'               │
│ 1       │ 1   │ '30-min range' │ 9      │ '33'  │ '-575.00' │ '0.42'        │ '715.50' │ 0        │ '-575.00'               │
│ 2       │ 1.5 │ '15-min range' │ 15     │ '40'  │ '-409.00' │ '0.72'        │ '722.00' │ 0        │ '-409.00'               │
│ 3       │ 1.5 │ '30-min range' │ 9      │ '33'  │ '-528.50' │ '0.47'        │ '574.00' │ 0        │ '-528.50'               │
│ 4       │ 2   │ '15-min range' │ 15     │ '33'  │ '-364.00' │ '0.76'        │ '722.00' │ 0        │ '-364.00'               │
│ 5       │ 2   │ '30-min range' │ 9      │ '33'  │ '-388.00' │ '0.61'        │ '444.00' │ 0        │ '-388.00'               │
└─────────┴─────┴────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 72 trades to trades_mnq_orb_1m_since_2026-10-09.csv
"Same-bar" = trades where one 1m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Supply & demand on MES (watch row 1: R:R 2, 30-min chart)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Supply & demand zones (200 EMA), 5m bars
Data: MES=F (1 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-04 (NY time), 90 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (39 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬────────┬────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R    │ Variant        │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼────────┼────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 'push' │ '30-min chart' │ 5      │ '40'  │ '743.75'  │ '7.08'        │ '74.00'  │ 0        │ '743.75'                │
│ 1       │ 2      │ '30-min chart' │ 5      │ '40'  │ '898.75'  │ '8.35'        │ '74.00'  │ 0        │ '898.75'                │
│ 2       │ 3      │ '30-min chart' │ 5      │ '40'  │ '865.00'  │ '8.08'        │ '74.00'  │ 0        │ '865.00'                │
│ 3       │ 'push' │ '15-min chart' │ 17     │ '12'  │ '-607.75' │ '0.36'        │ '653.25' │ 0        │ '-607.75'               │
│ 4       │ 2      │ '15-min chart' │ 17     │ '12'  │ '-802.75' │ '0.16'        │ '848.25' │ 0        │ '-802.75'               │
│ 5       │ 3      │ '15-min chart' │ 17     │ '12'  │ '-802.75' │ '0.16'        │ '848.25' │ 0        │ '-802.75'               │
│ 6       │ 'push' │ '5-min chart'  │ 51     │ '31'  │ '956.75'  │ '1.73'        │ '229.75' │ 0        │ '956.75'                │
│ 7       │ 2      │ '5-min chart'  │ 51     │ '33'  │ '885.50'  │ '1.63'        │ '361.75' │ 1        │ '943.00'                │
│ 8       │ 3      │ '5-min chart'  │ 51     │ '27'  │ '588.00'  │ '1.37'        │ '689.25' │ 1        │ '664.25'                │
└─────────┴────────┴────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 219 trades to trades_sd_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## 3AM-range sweep on MNQ (watch row 4: sweep, R:R 1.5)
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x7.67 by typical first-15-min range 149.5 pts vs MES 19.5 pts: HA 61.25 pts, ORB 92 pts
Data: MNQ=F (1 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-04 (NY time), 90 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (39 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────┬────────┬───────┬───────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant    │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────┼────────┼───────┼───────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'breakout' │ 31     │ '39'  │ '-7.50'   │ '1.00'        │ '1442.50' │ 0        │ '-7.50'                 │
│ 1       │ 2   │ 'breakout' │ 31     │ '35'  │ '40.50'   │ '1.01'        │ '1442.50' │ 0        │ '40.50'                 │
│ 2       │ 1.5 │ 'retest'   │ 21     │ '38'  │ '-163.50' │ '0.91'        │ '886.50'  │ 0        │ '-163.50'               │
│ 3       │ 2   │ 'retest'   │ 21     │ '38'  │ '406.00'  │ '1.22'        │ '814.50'  │ 0        │ '406.00'                │
│ 4       │ 1.5 │ 'sweep'    │ 28     │ '54'  │ '397.50'  │ '1.21'        │ '1144.50' │ 2        │ '702.00'                │
│ 5       │ 2   │ 'sweep'    │ 28     │ '46'  │ '378.50'  │ '1.18'        │ '1302.50' │ 1        │ '505.00'                │
└─────────┴─────┴────────────┴────────┴───────┴───────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 160 trades to trades_mnq_ldn_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## First-candle FVG day entry on MES (watch row 2: R:R 2)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: First-candle range break with a fair value gap, then gap retest (5m data), 5m bars
Data: MES=F (1 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-04 (NY time), 90 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (39 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────────────────────────────────────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                                                │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────────────────────────────────────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 3   │ 'SCALP: 5-min range, 1-min gap, engulf entry (his 3R)' │ 8      │ '13'  │ '-332.25' │ '0.30'        │ '476.50' │ 0        │ '-332.25'               │
│ 1       │ 2   │ 'SCALP: same, 2R'                                      │ 8      │ '25'  │ '55.25'   │ '1.13'        │ '267.50' │ 0        │ '55.25'                 │
│ 2       │ 2   │ 'DAY: 15-min range, 5-min gap, limit entry (his 2R)'   │ 18     │ '28'  │ '-616.00' │ '0.52'        │ '839.50' │ 0        │ '-616.00'               │
│ 3       │ 3   │ 'DAY: same, 3R'                                        │ 18     │ '28'  │ '-299.75' │ '0.76'        │ '637.00' │ 0        │ '-299.75'               │
└─────────┴─────┴────────────────────────────────────────────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 52 trades to trades_fvgo_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous 1-hour candle continuation on MES, 1-min (watch row 0: his rules)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Previous 1-hour candle bias + 1m counter-trend failure (lower high / higher low), break of swing, 1m bars
Data: MES=F (1 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-04 (NY time), 60 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (39 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────────────────────────────────────────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                                                       │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────────────────────────────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 2   │ '2R, break-even at 1.5R, current hour must agree (his rules)' │ 27     │ '30'  │ '-116.50' │ '0.82'        │ '427.00' │ 0        │ '-116.50'               │
│ 1       │ 2   │ '2R, no break-even move'                                      │ 27     │ '30'  │ '-192.75' │ '0.74'        │ '456.75' │ 0        │ '-192.75'               │
│ 2       │ 1.5 │ '1.5R, no break-even move'                                    │ 27     │ '41'  │ '-104.00' │ '0.84'        │ '427.00' │ 0        │ '-104.00'               │
│ 3       │ 2   │ '2R + break-even, no current-hour check'                      │ 55     │ '36'  │ '80.00'   │ '1.06'        │ '391.75' │ 0        │ '80.00'                 │
└─────────┴─────┴───────────────────────────────────────────────────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 136 trades to trades_hr1_1m_since_2026-10-12.csv
"Same-bar" = trades where one 1m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

# Filter tracks (locked 2026-10-10, started 2026-10-12) - compare the watched filter row to the 'none' row

## ORB + 200 EMA trend + skip choppy - MES, 1-min (watch filter: ema+chop)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Opening Range Breakout, 1m bars
Data: MES=F (2 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-04 (NY time), 60 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (39 trading days so far)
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
Max stop scaled x7.81 by typical first-15-min range 158.3 pts vs MES 20.3 pts: HA 62.5 pts, ORB 93.75 pts
Data: MNQ=F (2 new bars added to bars_mnq_1m.json)
      2026-09-09 to 2026-12-04 (NY time), 61 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (39 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: 15-min range (R:R 2)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬───────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $     │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼───────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 14     │ 100    │ '36'  │ '-176.00' │ '0.87'        │ '579.50' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 7      │ 50     │ '43'  │ '42.00'   │ '1.07'        │ '410.50' │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 2      │ 14     │ '50'  │ '-108.50' │ '0.30'        │ '154.00' │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 12     │ 86     │ '42'  │ '134.50'  │ '1.13'        │ '450.00' │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 2      │ 14     │ '100' │ '375.50'  │ 'inf'         │ '0.00'   │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 1      │ 7      │ '100' │ '45.50'   │ 'inf'         │ '0.00'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 1      │ 7      │ '100' │ '45.50'   │ 'inf'         │ '0.00'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 14     │ 100    │ '36'  │ '-176.00' │ '0.87'        │ '579.50' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴───────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## 3AM-range sweep + VWAP side - MES (watch filter: vwap)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Data: MES=F (1 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-04 (NY time), 90 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (39 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: sweep (R:R 1.5)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬────────────┬───────────────┬───────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $      │ Profit factor │ Max DD $  │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼────────────┼───────────────┼───────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 27     │ 100    │ '26'  │ '-1007.75' │ '0.28'        │ '1025.00' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 3      │ 11     │ '0'   │ '-276.00'  │ '0.00'        │ '276.00'  │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 7      │ 26     │ '14'  │ '-225.25'  │ '0.24'        │ '225.25'  │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 9      │ 33     │ '11'  │ '-925.50'  │ '0.04'        │ '967.25'  │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 13     │ 48     │ '38'  │ '-347.25'  │ '0.44'        │ '450.25'  │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 1      │ 4      │ '0'   │ '-78.25'   │ '0.00'        │ '78.25'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 2      │ 7      │ '0'   │ '-89.00'   │ '0.00'        │ '89.00'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 27     │ 100    │ '26'  │ '-1007.75' │ '0.28'        │ '1025.00' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴────────────┴───────────────┴───────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## 3AM-range sweep + VWAP side - MNQ (watch filter: vwap)
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x7.67 by typical first-15-min range 149.5 pts vs MES 19.5 pts: HA 61.25 pts, ORB 92 pts
Data: MNQ=F (1 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-04 (NY time), 90 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (39 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: sweep (R:R 1.5)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬───────────┬───────────────┬───────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $     │ Profit factor │ Max DD $  │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼───────────┼───────────────┼───────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 28     │ 100    │ '54'  │ '397.50'  │ '1.21'        │ '1144.50' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 2      │ 7      │ '50'  │ '-16.00'  │ '0.82'        │ '91.00'   │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 3      │ 11     │ '33'  │ '-212.50' │ '0.26'        │ '287.50'  │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 9      │ 32     │ '33'  │ '-320.50' │ '0.72'        │ '765.50'  │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 10     │ 36     │ '60'  │ '114.00'  │ '1.23'        │ '505.00'  │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 0      │ 0      │ '-'   │ '0.00'    │ '0.00'        │ '0.00'    │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 1      │ 4      │ '0'   │ '-205.50' │ '0.00'        │ '205.50'  │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 28     │ 100    │ '54'  │ '397.50'  │ '1.21'        │ '1144.50' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴───────────┴───────────────┴───────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## Previous 1-hour candle + 200 EMA trend - MNQ, 1-min (watch filter: ema)
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Previous 1-hour candle bias + 1m counter-trend failure (lower high / higher low), break of swing, 1m bars
Max stop scaled x7.81 by typical first-15-min range 158.3 pts vs MES 20.3 pts: HA 62.5 pts, ORB 93.75 pts
Data: MNQ=F (1 new bars added to bars_mnq_1m.json)
      2026-09-09 to 2026-12-04 (NY time), 61 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (39 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: 2R, break-even at 1.5R, current hour must agree (his rules) (R:R 2)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬───────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $     │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼───────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 52     │ 100    │ '40'  │ '968.00'  │ '1.38'        │ '462.50' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 36     │ 69     │ '44'  │ '908.00'  │ '1.47'        │ '504.50' │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 30     │ 58     │ '37'  │ '430.50'  │ '1.28'        │ '613.00' │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 37     │ 71     │ '46'  │ '1078.50' │ '1.63'        │ '291.00' │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 15     │ 29     │ '33'  │ '42.00'   │ '1.05'        │ '222.00' │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 11     │ 21     │ '36'  │ '13.50'   │ '1.02'        │ '237.50' │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 12     │ 23     │ '33'  │ '162.00'  │ '1.28'        │ '238.50' │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 48     │ 92     │ '42'  │ '1063.50' │ '1.45'        │ '462.50' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴───────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## Previous 1-hour candle + 200 EMA trend - MES, 1-min (watch filter: ema)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Previous 1-hour candle bias + 1m counter-trend failure (lower high / higher low), break of swing, 1m bars
Data: MES=F (1 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-04 (NY time), 60 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (39 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: 2R, break-even at 1.5R, current hour must agree (his rules) (R:R 2)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬───────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $     │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼───────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 27     │ 100    │ '30'  │ '-116.50' │ '0.82'        │ '427.00' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 20     │ 74     │ '25'  │ '-120.00' │ '0.75'        │ '333.00' │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 16     │ 59     │ '25'  │ '-144.50' │ '0.64'        │ '234.00' │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 23     │ 85     │ '26'  │ '-176.00' │ '0.69'        │ '427.00' │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 14     │ 52     │ '29'  │ '-190.50' │ '0.58'        │ '337.25' │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 9      │ 33     │ '22'  │ '-133.00' │ '0.55'        │ '235.75' │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 9      │ 33     │ '44'  │ '9.50'    │ '1.04'        │ '137.25' │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 25     │ 93     │ '32'  │ '-60.00'  │ '0.90'        │ '370.50' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴───────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

# $100 ETF tracks - fractional shares, $0 commission (locked 2026-10-23, started 2026-10-26). Net $ on a $100 account = % return

## 3AM-range sweep - QQQ (watch row 4: sweep, R:R 1.5)
```

Market: QQQ (Nasdaq-100 ETF), $100 account = 0.140 shares (fractional), $0.14 per $1 move
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x0.18 by typical first-15-min range 3.6 pts vs MES 19.5 pts: HA 1.5 pts, ORB 2.25 pts
Data: QQQ (913 new bars added to bars_qqq_5m.json)
      2026-07-31 to 2026-12-04 (NY time), 89 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (29 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

┌─────────┬─────┬────────────┬────────┬───────┬─────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant    │ Trades │ Win % │ Net $   │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────┼────────┼───────┼─────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'breakout' │ 19     │ '26'  │ '-2.59' │ '0.50'        │ '3.00'   │ 0        │ '-2.59'                 │
│ 1       │ 2   │ 'breakout' │ 19     │ '26'  │ '-1.71' │ '0.67'        │ '2.25'   │ 0        │ '-1.71'                 │
│ 2       │ 1.5 │ 'retest'   │ 16     │ '50'  │ '1.27'  │ '1.81'        │ '0.62'   │ 2        │ '1.47'                  │
│ 3       │ 2   │ 'retest'   │ 16     │ '50'  │ '2.21'  │ '2.41'        │ '0.52'   │ 2        │ '2.45'                  │
│ 4       │ 1.5 │ 'sweep'    │ 20     │ '50'  │ '0.07'  │ '1.03'        │ '2.06'   │ 0        │ '0.07'                  │
│ 5       │ 2   │ 'sweep'    │ 20     │ '40'  │ '-0.66' │ '0.79'        │ '2.32'   │ 0        │ '-0.66'                 │
└─────────┴─────┴────────────┴────────┴───────┴─────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 110 trades to trades_qqq_ldn_5m_since_2026-10-26.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## 3AM-range sweep - SPY (watch row 4: sweep, R:R 1.5)
```

Market: SPY (S&P 500 ETF), $100 account = 0.131 shares (fractional), $0.13 per $1 move
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x0.10 by typical first-15-min range 1.9 pts vs MES 19.5 pts: HA 0.75 pts, ORB 1.25 pts
Data: SPY (898 new bars added to bars_spy_5m.json)
      2026-07-31 to 2026-12-04 (NY time), 89 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (29 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

┌─────────┬─────┬────────────┬────────┬───────┬─────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant    │ Trades │ Win % │ Net $   │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────┼────────┼───────┼─────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'breakout' │ 21     │ '43'  │ '0.82'  │ '1.43'        │ '1.23'   │ 0        │ '0.82'                  │
│ 1       │ 2   │ 'breakout' │ 21     │ '43'  │ '1.74'  │ '1.90'        │ '1.23'   │ 0        │ '1.74'                  │
│ 2       │ 1.5 │ 'retest'   │ 21     │ '33'  │ '-0.53' │ '0.75'        │ '0.95'   │ 0        │ '-0.53'                 │
│ 3       │ 2   │ 'retest'   │ 21     │ '19'  │ '-1.01' │ '0.58'        │ '1.26'   │ 0        │ '-1.01'                 │
│ 4       │ 1.5 │ 'sweep'    │ 18     │ '39'  │ '-1.50' │ '0.42'        │ '1.91'   │ 0        │ '-1.50'                 │
│ 5       │ 2   │ 'sweep'    │ 18     │ '33'  │ '-1.82' │ '0.33'        │ '2.13'   │ 0        │ '-1.82'                 │
└─────────┴─────┴────────────┴────────┴───────┴─────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 120 trades to trades_spy_ldn_5m_since_2026-10-26.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## 3AM-range sweep + VWAP side - QQQ (watch filter: vwap)
```

Market: QQQ (Nasdaq-100 ETF), $100 account = 0.140 shares (fractional), $0.14 per $1 move
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x0.18 by typical first-15-min range 3.6 pts vs MES 19.5 pts: HA 1.5 pts, ORB 2.25 pts
Data: QQQ (1 new bars added to bars_qqq_5m.json)
      2026-07-31 to 2026-12-04 (NY time), 89 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (29 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

Filter test on the forward-test row: sweep (R:R 1.5)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬─────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $   │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼─────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 20     │ 100    │ '50'  │ '0.07'  │ '1.03'        │ '2.06'   │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 0      │ 0      │ '-'   │ '0.00'  │ '0.00'        │ '0.00'   │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 6      │ 30     │ '67'  │ '0.78'  │ '2.45'        │ '0.54'   │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 5      │ 25     │ '20'  │ '-0.89' │ '0.30'        │ '1.08'   │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 7      │ 35     │ '57'  │ '-0.18' │ '0.78'        │ '0.81'   │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 0      │ 0      │ '-'   │ '0.00'  │ '0.00'        │ '0.00'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 3      │ 15     │ '67'  │ '0.11'  │ '1.48'        │ '0.22'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 20     │ 100    │ '50'  │ '0.07'  │ '1.03'        │ '2.06'   │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴─────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## 3AM-range sweep + VWAP side - SPY (watch filter: vwap)
```

Market: SPY (S&P 500 ETF), $100 account = 0.131 shares (fractional), $0.13 per $1 move
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x0.10 by typical first-15-min range 1.9 pts vs MES 19.5 pts: HA 0.75 pts, ORB 1.25 pts
Data: SPY (1 new bars added to bars_spy_5m.json)
      2026-07-31 to 2026-12-04 (NY time), 89 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (29 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

Filter test on the forward-test row: sweep (R:R 1.5)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬─────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $   │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼─────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 18     │ 100    │ '39'  │ '-1.50' │ '0.42'        │ '1.91'   │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 3      │ 17     │ '67'  │ '-0.03' │ '0.91'        │ '0.30'   │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 6      │ 33     │ '33'  │ '-0.80' │ '0.37'        │ '1.12'   │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 5      │ 28     │ '0'   │ '-1.74' │ '0.00'        │ '1.74'   │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 9      │ 50     │ '33'  │ '-1.16' │ '0.25'        │ '1.29'   │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 2      │ 11     │ '50'  │ '-0.20' │ '0.33'        │ '0.30'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 4      │ 22     │ '0'   │ '-1.27' │ '0.00'        │ '1.27'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 18     │ 100    │ '39'  │ '-1.50' │ '0.42'        │ '1.91'   │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴─────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## ORB 15-min, 2R + trend & skip choppy - SPY, 5-min (watch filter: ema+chop)
```

Market: SPY (S&P 500 ETF), $100 account = 0.131 shares (fractional), $0.13 per $1 move
Strategy: Opening Range Breakout, 5m bars
Max stop scaled x0.10 by typical first-15-min range 1.9 pts vs MES 19.5 pts: HA 0.75 pts, ORB 1.25 pts
Data: SPY (1 new bars added to bars_spy_5m.json)
      2026-07-31 to 2026-12-04 (NY time), 89 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (29 trading days so far)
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
Max stop scaled x0.18 by typical first-15-min range 3.6 pts vs MES 19.5 pts: HA 1.5 pts, ORB 2.25 pts
Data: QQQ (1 new bars added to bars_qqq_5m.json)
      2026-07-31 to 2026-12-04 (NY time), 89 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (29 trading days so far)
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
Max stop scaled x0.10 by typical first-15-min range 1.9 pts vs MES 19.5 pts: HA 0.75 pts, ORB 1.25 pts
Data: SPY (1 new bars added to bars_spy_5m.json)
      2026-07-31 to 2026-12-04 (NY time), 89 trading days
FORWARD TEST: only counting trades from 2026-11-09 on (19 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

┌─────────┬─────┬───────────────────────────┬────────┬───────┬────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                   │ Trades │ Win % │ Net $  │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────┼────────┼───────┼────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'with daily trend filter' │ 6      │ '50'  │ '0.89' │ '3.06'        │ '0.35'   │ 0        │ '0.89'                  │
│ 1       │ 1.5 │ 'no trend filter'         │ 11     │ '45'  │ '0.61' │ '1.47'        │ '0.78'   │ 0        │ '0.61'                  │
│ 2       │ 2   │ 'with daily trend filter' │ 6      │ '50'  │ '1.33' │ '4.08'        │ '0.35'   │ 0        │ '1.33'                  │
│ 3       │ 2   │ 'no trend filter'         │ 11     │ '45'  │ '1.30' │ '2.02'        │ '0.78'   │ 0        │ '1.30'                  │
└─────────┴─────┴───────────────────────────┴────────┴───────┴────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 34 trades to trades_spy_pdh_5m_since_2026-11-09.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous-day high/low retest - QQQ (watch row 3: no trend filter, R:R 2)
```

Market: QQQ (Nasdaq-100 ETF), $100 account = 0.140 shares (fractional), $0.14 per $1 move
Strategy: Previous-day high/low break & retest + daily 9/21 EMA trend, 5m bars
Max stop scaled x0.18 by typical first-15-min range 3.6 pts vs MES 19.5 pts: HA 1.5 pts, ORB 2.25 pts
Data: QQQ (1 new bars added to bars_qqq_5m.json)
      2026-07-31 to 2026-12-04 (NY time), 89 trading days
FORWARD TEST: only counting trades from 2026-11-09 on (19 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

┌─────────┬─────┬───────────────────────────┬────────┬───────┬────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                   │ Trades │ Win % │ Net $  │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────┼────────┼───────┼────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'with daily trend filter' │ 3      │ '67'  │ '0.24' │ '1.90'        │ '0.27'   │ 0        │ '0.24'                  │
│ 1       │ 1.5 │ 'no trend filter'         │ 5      │ '60'  │ '0.21' │ '1.30'        │ '0.69'   │ 0        │ '0.21'                  │
│ 2       │ 2   │ 'with daily trend filter' │ 3      │ '67'  │ '0.41' │ '2.53'        │ '0.27'   │ 0        │ '0.41'                  │
│ 3       │ 2   │ 'no trend filter'         │ 5      │ '60'  │ '0.51' │ '1.73'        │ '0.69'   │ 0        │ '0.51'                  │
└─────────┴─────┴───────────────────────────┴────────┴───────┴────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 16 trades to trades_qqq_pdh_5m_since_2026-11-09.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

# Exit tracks (locked 2026-10-10, started 2026-10-12) - compare the watched exit row to the 'fixed' row

## First-candle FVG day entry + trailing stop - MNQ (watch exit: trail)
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: First-candle range break with a fair value gap, then gap retest (5m data), 5m bars
Max stop scaled x7.67 by typical first-15-min range 149.5 pts vs MES 19.5 pts: HA 61.25 pts, ORB 92 pts
Data: MNQ=F (1 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-04 (NY time), 90 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (39 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Exit test on the forward-test row: DAY: 15-min range, 5-min gap, limit entry (his 2R) (R:R 2)

┌─────────┬──────────┬─────────────────────────────────────┬────────┬───────┬───────────┬───────────────┬───────────┬──────────────┐
│ (index) │ Exit     │ What                                │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $  │ Best trade $ │
├─────────┼──────────┼─────────────────────────────────────┼────────┼───────┼───────────┼───────────────┼───────────┼──────────────┤
│ 0       │ 'fixed'  │ 'strategy exit (as forward-tested)' │ 14     │ '29'  │ '-986.50' │ '0.63'        │ '1127.50' │ '622.00'     │
│ 1       │ 'be'     │ 'same target, break-even at +1R'    │ 14     │ '29'  │ '-787.00' │ '0.68'        │ '928.00'  │ '622.00'     │
│ 2       │ 'trim'   │ 'half off at +1R, rest to target'   │ 14     │ '36'  │ '-905.75' │ '0.63'        │ '933.25'  │ '466.00'     │
│ 3       │ 'runner' │ 'half off at +1R, rest trails 1R'   │ 14     │ '36'  │ '-997.00' │ '0.60'        │ '1024.50' │ '430.00'     │
│ 4       │ 'trail'  │ 'no target, trail 1R after +1R'     │ 14     │ '36'  │ '-969.50' │ '0.61'        │ '1110.50' │ '543.50'     │
│ 5       │ 'hold'   │ 'no target, hold to end of day'     │ 14     │ '29'  │ '-952.50' │ '0.64'        │ '1125.50' │ '656.00'     │
└─────────┴──────────┴─────────────────────────────────────┴────────┴───────┴───────────┴───────────────┴───────────┴──────────────┘
An exit is only worth switching to if it beats the strategy exit on BOTH markets (and 1m + 5m where tested).

```

## First-candle FVG day entry + trailing stop - MES (watch exit: trail)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: First-candle range break with a fair value gap, then gap retest (5m data), 5m bars
Data: MES=F (1 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-04 (NY time), 90 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (39 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Exit test on the forward-test row: DAY: 15-min range, 5-min gap, limit entry (his 2R) (R:R 2)

┌─────────┬──────────┬─────────────────────────────────────┬────────┬───────┬────────────┬───────────────┬───────────┬──────────────┐
│ (index) │ Exit     │ What                                │ Trades │ Win % │ Net $      │ Profit factor │ Max DD $  │ Best trade $ │
├─────────┼──────────┼─────────────────────────────────────┼────────┼───────┼────────────┼───────────────┼───────────┼──────────────┤
│ 0       │ 'fixed'  │ 'strategy exit (as forward-tested)' │ 18     │ '28'  │ '-616.00'  │ '0.52'        │ '839.50'  │ '238.00'     │
│ 1       │ 'be'     │ 'same target, break-even at +1R'    │ 18     │ '22'  │ '-493.50'  │ '0.56'        │ '717.00'  │ '238.00'     │
│ 2       │ 'trim'   │ 'half off at +1R, rest to target'   │ 18     │ '39'  │ '-501.63'  │ '0.55'        │ '668.25'  │ '178.00'     │
│ 3       │ 'runner' │ 'half off at +1R, rest trails 1R'   │ 18     │ '33'  │ '-827.88'  │ '0.38'        │ '960.13'  │ '194.25'     │
│ 4       │ 'trail'  │ 'no target, trail 1R after +1R'     │ 18     │ '28'  │ '-1146.00' │ '0.31'        │ '1300.75' │ '270.50'     │
│ 5       │ 'hold'   │ 'no target, hold to end of day'     │ 18     │ '22'  │ '-1183.50' │ '0.35'        │ '1458.25' │ '335.50'     │
└─────────┴──────────┴─────────────────────────────────────┴────────┴───────┴────────────┴───────────────┴───────────┴──────────────┘
An exit is only worth switching to if it beats the strategy exit on BOTH markets (and 1m + 5m where tested).

```

_Pass rules (set in advance): 30+ trades, profit factor above 1.3, positive on BOTH markets._
