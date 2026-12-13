# MES forward test - 2026-12-13 12:38 AM ET

## Heikin Ashi pullback (watch row 0: R:R 1, start 09:30)
```
  (skipped one 7-day chunk for MES=F: no data returned)

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Heikin Ashi pullback, 1m bars
Data: MES=F (20 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-11 (NY time), 65 trading days
FORWARD TEST: only counting trades from 2026-10-09 on (45 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant       │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1   │ 'start 09:30' │ 62     │ '39'  │ '-340.25' │ '0.61'        │ '464.75' │ 6        │ '-202.75'               │
│ 1       │ 1   │ 'start 09:45' │ 59     │ '39'  │ '-283.00' │ '0.64'        │ '407.50' │ 5        │ '-196.75'               │
│ 2       │ 1.5 │ 'start 09:30' │ 61     │ '34'  │ '-234.50' │ '0.75'        │ '387.75' │ 4        │ '-179.50'               │
│ 3       │ 1.5 │ 'start 09:45' │ 59     │ '36'  │ '-148.00' │ '0.83'        │ '327.75' │ 5        │ '-79.25'                │
│ 4       │ 2   │ 'start 09:30' │ 58     │ '26'  │ '-374.75' │ '0.65'        │ '629.25' │ 4        │ '-309.75'               │
│ 5       │ 2   │ 'start 09:45' │ 56     │ '29'  │ '-213.25' │ '0.77'        │ '467.75' │ 5        │ '-132.00'               │
└─────────┴─────┴───────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 355 trades to trades_ha_1m_since_2026-10-09.csv
"Same-bar" = trades where one 1m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Opening Range Breakout (watch row 4: R:R 2, 15-min range)
```
  (skipped one 7-day chunk for MES=F: no data returned)

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Opening Range Breakout, 1m bars
Data: MES=F (1 new bars added to bars_1m.json)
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
Max stop scaled x8.01 by typical first-15-min range 158.3 pts vs MES 19.8 pts: HA 64 pts, ORB 96.25 pts
Data: MNQ=F (1 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-11 (NY time), 95 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬────────┬────────────────┬────────┬───────┬───────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R    │ Variant        │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼────────┼────────────────┼────────┼───────┼───────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 'push' │ '30-min chart' │ 12     │ '50'  │ '2961.50' │ '4.26'        │ '389.00'  │ 0        │ '2961.50'               │
│ 1       │ 2      │ '30-min chart' │ 12     │ '50'  │ '3189.00' │ '4.51'        │ '350.50'  │ 0        │ '3189.00'               │
│ 2       │ 3      │ '30-min chart' │ 12     │ '50'  │ '2847.00' │ '4.14'        │ '389.00'  │ 0        │ '2847.00'               │
│ 3       │ 'push' │ '15-min chart' │ 21     │ '38'  │ '878.50'  │ '1.51'        │ '572.50'  │ 0        │ '878.50'                │
│ 4       │ 2      │ '15-min chart' │ 21     │ '38'  │ '-246.50' │ '0.86'        │ '572.50'  │ 0        │ '-246.50'               │
│ 5       │ 3      │ '15-min chart' │ 21     │ '38'  │ '447.50'  │ '1.26'        │ '572.50'  │ 0        │ '447.50'                │
│ 6       │ 'push' │ '5-min chart'  │ 52     │ '27'  │ '-285.00' │ '0.92'        │ '1212.00' │ 0        │ '-285.00'               │
│ 7       │ 2      │ '5-min chart'  │ 52     │ '31'  │ '-830.50' │ '0.76'        │ '1279.00' │ 1        │ '-560.00'               │
│ 8       │ 3      │ '5-min chart'  │ 52     │ '29'  │ '-356.00' │ '0.90'        │ '1367.00' │ 0        │ '-356.00'               │
└─────────┴────────┴────────────────┴────────┴───────┴───────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 255 trades to trades_mnq_sd_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## 3AM-range liquidity sweep - MES (watch row 4: sweep, R:R 1.5) - started 2026-10-12
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Data: MES=F (1 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-11 (NY time), 95 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────┬────────┬───────┬────────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant    │ Trades │ Win % │ Net $      │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────┼────────┼───────┼────────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'breakout' │ 33     │ '42'  │ '260.25'   │ '1.19'        │ '467.50'  │ 0        │ '260.25'                │
│ 1       │ 2   │ 'breakout' │ 33     │ '39'  │ '634.00'   │ '1.45'        │ '606.50'  │ 0        │ '634.00'                │
│ 2       │ 1.5 │ 'retest'   │ 31     │ '35'  │ '325.50'   │ '1.38'        │ '315.75'  │ 0        │ '325.50'                │
│ 3       │ 2   │ 'retest'   │ 31     │ '26'  │ '176.75'   │ '1.17'        │ '446.75'  │ 0        │ '176.75'                │
│ 4       │ 1.5 │ 'sweep'    │ 31     │ '29'  │ '-977.00'  │ '0.36'        │ '1044.75' │ 2        │ '-895.75'               │
│ 5       │ 2   │ 'sweep'    │ 31     │ '19'  │ '-1249.50' │ '0.26'        │ '1286.25' │ 1        │ '-1195.75'              │
└─────────┴─────┴────────────┴────────┴───────┴────────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 190 trades to trades_ldn_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous-day high/low retest - MES (watch row 3: no trend filter, R:R 2) - started 2026-10-12
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Previous-day high/low break & retest + daily 9/21 EMA trend, 5m bars
Data: MES=F (1 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-11 (NY time), 95 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────────────────┬────────┬───────┬──────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                   │ Trades │ Win % │ Net $    │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────┼────────┼───────┼──────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'with daily trend filter' │ 8      │ '63'  │ '426.50' │ '2.74'        │ '146.50' │ 0        │ '426.50'                │
│ 1       │ 1.5 │ 'no trend filter'         │ 21     │ '48'  │ '195.50' │ '1.22'        │ '402.50' │ 0        │ '195.50'                │
│ 2       │ 2   │ 'with daily trend filter' │ 8      │ '63'  │ '655.25' │ '3.68'        │ '146.50' │ 0        │ '655.25'                │
│ 3       │ 2   │ 'no trend filter'         │ 21     │ '38'  │ '405.50' │ '1.42'        │ '402.50' │ 0        │ '405.50'                │
└─────────┴─────┴───────────────────────────┴────────┴───────┴──────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 58 trades to trades_pdh_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous-day high/low retest - MNQ (watch row 3: no trend filter, R:R 2) - started 2026-10-12
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Previous-day high/low break & retest + daily 9/21 EMA trend, 5m bars
Max stop scaled x8.01 by typical first-15-min range 158.3 pts vs MES 19.8 pts: HA 64 pts, ORB 96.25 pts
Data: MNQ=F (1 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-11 (NY time), 95 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────────────────┬────────┬───────┬──────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                   │ Trades │ Win % │ Net $    │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────┼────────┼───────┼──────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'with daily trend filter' │ 5      │ '60'  │ '289.50' │ '2.09'        │ '264.50' │ 0        │ '289.50'                │
│ 1       │ 1.5 │ 'no trend filter'         │ 14     │ '43'  │ '-59.50' │ '0.95'        │ '872.00' │ 0        │ '-59.50'                │
│ 2       │ 2   │ 'with daily trend filter' │ 5      │ '60'  │ '476.50' │ '2.80'        │ '264.50' │ 0        │ '476.50'                │
│ 3       │ 2   │ 'no trend filter'         │ 14     │ '43'  │ '306.00' │ '1.27'        │ '812.50' │ 0        │ '306.00'                │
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
Data: MNQ=F (1 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-11 (NY time), 95 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────────────────────────────────────────────────┬────────┬───────┬────────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                                                │ Trades │ Win % │ Net $      │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────────────────────────────────────────────────┼────────┼───────┼────────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 3   │ 'SCALP: 5-min range, 1-min gap, engulf entry (his 3R)' │ 8      │ '13'  │ '-731.50'  │ '0.44'        │ '1065.00' │ 0        │ '-731.50'               │
│ 1       │ 2   │ 'SCALP: same, 2R'                                      │ 8      │ '13'  │ '-921.00'  │ '0.29'        │ '1065.00' │ 0        │ '-921.00'               │
│ 2       │ 2   │ 'DAY: 15-min range, 5-min gap, limit entry (his 2R)'   │ 16     │ '25'  │ '-1319.00' │ '0.56'        │ '1319.00' │ 0        │ '-1319.00'              │
│ 3       │ 3   │ 'DAY: same, 3R'                                        │ 16     │ '25'  │ '-1285.00' │ '0.57'        │ '1317.00' │ 0        │ '-1285.00'              │
└─────────┴─────┴────────────────────────────────────────────────────────┴────────┴───────┴────────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 48 trades to trades_mnq_fvgo_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous 1-hour candle continuation - MNQ, 1-min (watch row 0: his rules, 2R + break-even at 1.5R) - started 2026-10-12
```
  (skipped one 7-day chunk for MNQ=F: no data returned)

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Previous 1-hour candle bias + 1m counter-trend failure (lower high / higher low), break of swing, 1m bars
Max stop scaled x7.38 by typical first-15-min range 164.3 pts vs MES 22.3 pts: HA 59 pts, ORB 88.5 pts
Data: MNQ=F (20 new bars added to bars_mnq_1m.json)
      2026-09-09 to 2026-12-11 (NY time), 66 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────────────────────────────────────────────────────┬────────┬───────┬───────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                                                       │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────────────────────────────────────────┼────────┼───────┼───────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 2   │ '2R, break-even at 1.5R, current hour must agree (his rules)' │ 57     │ '37'  │ '257.50'  │ '1.09'        │ '772.00'  │ 0        │ '257.50'                │
│ 1       │ 2   │ '2R, no break-even move'                                      │ 57     │ '37'  │ '-49.00'  │ '0.99'        │ '1012.00' │ 0        │ '-49.00'                │
│ 2       │ 1.5 │ '1.5R, no break-even move'                                    │ 57     │ '44'  │ '-100.00' │ '0.97'        │ '741.50'  │ 0        │ '-100.00'               │
│ 3       │ 2   │ '2R + break-even, no current-hour check'                      │ 103    │ '39'  │ '1266.50' │ '1.26'        │ '713.50'  │ 0        │ '1266.50'               │
└─────────┴─────┴───────────────────────────────────────────────────────────────┴────────┴───────┴───────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 274 trades to trades_mnq_hr1_1m_since_2026-10-12.csv
"Same-bar" = trades where one 1m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

# Confirmation tracks (same locked versions, other market)

## ORB on MNQ (watch row 4: R:R 2, 15-min range)
```
  (skipped one 7-day chunk for MNQ=F: no data returned)

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Opening Range Breakout, 1m bars
Max stop scaled x7.38 by typical first-15-min range 164.3 pts vs MES 22.3 pts: HA 59 pts, ORB 88.5 pts
Data: MNQ=F (1 new bars added to bars_mnq_1m.json)
      2026-09-09 to 2026-12-11 (NY time), 66 trading days
FORWARD TEST: only counting trades from 2026-10-09 on (45 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant        │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1   │ '15-min range' │ 13     │ '46'  │ '-276.00' │ '0.74'        │ '579.50' │ 0        │ '-276.00'               │
│ 1       │ 1   │ '30-min range' │ 7      │ '43'  │ '-201.50' │ '0.67'        │ '451.00' │ 0        │ '-201.50'               │
│ 2       │ 1.5 │ '15-min range' │ 13     │ '46'  │ '-35.50'  │ '0.97'        │ '579.50' │ 0        │ '-35.50'                │
│ 3       │ 1.5 │ '30-min range' │ 7      │ '43'  │ '-155.00' │ '0.75'        │ '444.00' │ 0        │ '-155.00'               │
│ 4       │ 2   │ '15-min range' │ 13     │ '38'  │ '9.50'    │ '1.01'        │ '579.50' │ 0        │ '9.50'                  │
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
Data: MES=F (1 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-11 (NY time), 95 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬────────┬────────────────┬────────┬───────┬────────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R    │ Variant        │ Trades │ Win % │ Net $      │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼────────┼────────────────┼────────┼───────┼────────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 'push' │ '30-min chart' │ 7      │ '29'  │ '652.25'   │ '4.05'        │ '91.50'   │ 0        │ '652.25'                │
│ 1       │ 2      │ '30-min chart' │ 7      │ '29'  │ '807.25'   │ '4.78'        │ '91.50'   │ 0        │ '807.25'                │
│ 2       │ 3      │ '30-min chart' │ 7      │ '29'  │ '773.50'   │ '4.62'        │ '91.50'   │ 0        │ '773.50'                │
│ 3       │ 'push' │ '15-min chart' │ 22     │ '14'  │ '-675.25'  │ '0.42'        │ '808.25'  │ 0        │ '-675.25'               │
│ 4       │ 2      │ '15-min chart' │ 22     │ '14'  │ '-847.75'  │ '0.27'        │ '1003.25' │ 0        │ '-847.75'               │
│ 5       │ 3      │ '15-min chart' │ 22     │ '9'   │ '-1085.25' │ '0.12'        │ '1085.25' │ 0        │ '-1085.25'              │
│ 6       │ 'push' │ '5-min chart'  │ 58     │ '29'  │ '862.75'   │ '1.57'        │ '229.75'  │ 0        │ '862.75'                │
│ 7       │ 2      │ '5-min chart'  │ 58     │ '34'  │ '977.75'   │ '1.64'        │ '361.75'  │ 1        │ '1035.25'               │
│ 8       │ 3      │ '5-min chart'  │ 58     │ '28'  │ '479.00'   │ '1.27'        │ '737.75'  │ 1        │ '555.25'                │
└─────────┴────────┴────────────────┴────────┴───────┴────────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 261 trades to trades_sd_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## 3AM-range sweep on MNQ (watch row 4: sweep, R:R 1.5)
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x8.01 by typical first-15-min range 158.3 pts vs MES 19.8 pts: HA 64 pts, ORB 96.25 pts
Data: MNQ=F (1 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-11 (NY time), 95 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────┬────────┬───────┬───────────┬───────────────┬───────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant    │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $  │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────┼────────┼───────┼───────────┼───────────────┼───────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'breakout' │ 35     │ '34'  │ '-883.50' │ '0.81'        │ '2318.50' │ 0        │ '-883.50'               │
│ 1       │ 2   │ 'breakout' │ 35     │ '31'  │ '-835.50' │ '0.82'        │ '2318.50' │ 0        │ '-835.50'               │
│ 2       │ 1.5 │ 'retest'   │ 23     │ '35'  │ '-386.00' │ '0.81'        │ '886.50'  │ 0        │ '-386.00'               │
│ 3       │ 2   │ 'retest'   │ 23     │ '35'  │ '183.50'  │ '1.09'        │ '814.50'  │ 0        │ '183.50'                │
│ 4       │ 1.5 │ 'sweep'    │ 31     │ '52'  │ '447.00'  │ '1.22'        │ '1144.50' │ 3        │ '874.50'                │
│ 5       │ 2   │ 'sweep'    │ 31     │ '45'  │ '506.50'  │ '1.22'        │ '1302.50' │ 1        │ '633.00'                │
└─────────┴─────┴────────────┴────────┴───────┴───────────┴───────────────┴───────────┴──────────┴─────────────────────────┘

Saved 178 trades to trades_mnq_ldn_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## First-candle FVG day entry on MES (watch row 2: R:R 2)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: First-candle range break with a fair value gap, then gap retest (5m data), 5m bars
Data: MES=F (1 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-11 (NY time), 95 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬────────────────────────────────────────────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                                                │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────────────────────────────────────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 3   │ 'SCALP: 5-min range, 1-min gap, engulf entry (his 3R)' │ 9      │ '11'  │ '-416.75' │ '0.26'        │ '476.50' │ 0        │ '-416.75'               │
│ 1       │ 2   │ 'SCALP: same, 2R'                                      │ 9      │ '22'  │ '-29.25'  │ '0.94'        │ '267.50' │ 0        │ '-29.25'                │
│ 2       │ 2   │ 'DAY: 15-min range, 5-min gap, limit entry (his 2R)'   │ 19     │ '26'  │ '-686.75' │ '0.49'        │ '839.50' │ 0        │ '-686.75'               │
│ 3       │ 3   │ 'DAY: same, 3R'                                        │ 19     │ '26'  │ '-370.50' │ '0.72'        │ '637.00' │ 0        │ '-370.50'               │
└─────────┴─────┴────────────────────────────────────────────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 56 trades to trades_fvgo_5m_since_2026-10-12.csv
"Same-bar" = trades where one 5m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

## Previous 1-hour candle continuation on MES, 1-min (watch row 0: his rules)
```
  (skipped one 7-day chunk for MES=F: no data returned)

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Previous 1-hour candle bias + 1m counter-trend failure (lower high / higher low), break of swing, 1m bars
Data: MES=F (1 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-11 (NY time), 65 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

┌─────────┬─────┬───────────────────────────────────────────────────────────────┬────────┬───────┬───────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant                                                       │ Trades │ Win % │ Net $     │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼───────────────────────────────────────────────────────────────┼────────┼───────┼───────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 2   │ '2R, break-even at 1.5R, current hour must agree (his rules)' │ 31     │ '29'  │ '-203.25' │ '0.74'        │ '427.00' │ 0        │ '-203.25'               │
│ 1       │ 2   │ '2R, no break-even move'                                      │ 31     │ '32'  │ '-173.25' │ '0.80'        │ '456.75' │ 0        │ '-173.25'               │
│ 2       │ 1.5 │ '1.5R, no break-even move'                                    │ 31     │ '42'  │ '-119.50' │ '0.85'        │ '427.00' │ 0        │ '-119.50'               │
│ 3       │ 2   │ '2R + break-even, no current-hour check'                      │ 65     │ '38'  │ '273.75'  │ '1.18'        │ '391.75' │ 0        │ '273.75'                │
└─────────┴─────┴───────────────────────────────────────────────────────────────┴────────┴───────┴───────────┴───────────────┴──────────┴──────────┴─────────────────────────┘

Saved 158 trades to trades_hr1_1m_since_2026-10-12.csv
"Same-bar" = trades where one 1m candle touched BOTH stop and target. Counted as losses (worst case);
the last column shows the result if they had all been wins (best case). Truth is somewhere in between.

```

# Filter tracks (locked 2026-10-10, started 2026-10-12) - compare the watched filter row to the 'none' row

## ORB + 200 EMA trend + skip choppy - MES, 1-min (watch filter: ema+chop)
```
  (skipped one 7-day chunk for MES=F: no data returned)

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Opening Range Breakout, 1m bars
Data: MES=F (1 new bars added to bars_1m.json)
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
  (skipped one 7-day chunk for MNQ=F: no data returned)

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Opening Range Breakout, 1m bars
Max stop scaled x7.38 by typical first-15-min range 164.3 pts vs MES 22.3 pts: HA 59 pts, ORB 88.5 pts
Data: MNQ=F (1 new bars added to bars_mnq_1m.json)
      2026-09-09 to 2026-12-11 (NY time), 66 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: 15-min range (R:R 2)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬───────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $     │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼───────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 13     │ 100    │ '38'  │ '9.50'    │ '1.01'        │ '579.50' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 7      │ 54     │ '43'  │ '42.00'   │ '1.07'        │ '410.50' │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 2      │ 15     │ '50'  │ '-108.50' │ '0.30'        │ '154.00' │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 11     │ 85     │ '45'  │ '320.00'  │ '1.37'        │ '450.00' │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 2      │ 15     │ '100' │ '375.50'  │ 'inf'         │ '0.00'   │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 1      │ 8      │ '100' │ '45.50'   │ 'inf'         │ '0.00'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 1      │ 8      │ '100' │ '45.50'   │ 'inf'         │ '0.00'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 13     │ 100    │ '38'  │ '9.50'    │ '1.01'        │ '579.50' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴───────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## 3AM-range sweep + VWAP side - MES (watch filter: vwap)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Data: MES=F (1 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-11 (NY time), 95 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: sweep (R:R 1.5)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬───────────┬───────────────┬───────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $     │ Profit factor │ Max DD $  │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼───────────┼───────────────┼───────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 31     │ 100    │ '29'  │ '-977.00' │ '0.36'        │ '1044.75' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 3      │ 10     │ '0'   │ '-276.00' │ '0.00'        │ '276.00'  │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 9      │ 29     │ '22'  │ '-235.50' │ '0.34'        │ '286.00'  │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 10     │ 32     │ '20'  │ '-826.25' │ '0.15'        │ '967.25'  │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 15     │ 48     │ '33'  │ '-466.25' │ '0.37'        │ '569.25'  │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 1      │ 3      │ '0'   │ '-78.25'  │ '0.00'        │ '78.25'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 3      │ 10     │ '0'   │ '-149.75' │ '0.00'        │ '149.75'  │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 31     │ 100    │ '29'  │ '-977.00' │ '0.36'        │ '1044.75' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴───────────┴───────────────┴───────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## 3AM-range sweep + VWAP side - MNQ (watch filter: vwap)
```

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: 3AM-9:30 range: breakout / retest / sweep (5-min), 5m bars
Max stop scaled x8.01 by typical first-15-min range 158.3 pts vs MES 19.8 pts: HA 64 pts, ORB 96.25 pts
Data: MNQ=F (1 new bars added to bars_mnq_5m.json)
      2026-07-30 to 2026-12-11 (NY time), 95 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: sweep (R:R 1.5)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬───────────┬───────────────┬───────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $     │ Profit factor │ Max DD $  │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼───────────┼───────────────┼───────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 31     │ 100    │ '52'  │ '447.00'  │ '1.22'        │ '1144.50' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 2      │ 6      │ '50'  │ '-16.00'  │ '0.82'        │ '91.00'   │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 4      │ 13     │ '25'  │ '-264.00' │ '0.22'        │ '339.00'  │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 10     │ 32     │ '40'  │ '-87.00'  │ '0.92'        │ '765.50'  │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 10     │ 32     │ '60'  │ '114.00'  │ '1.23'        │ '505.00'  │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 0      │ 0      │ '-'   │ '0.00'    │ '0.00'        │ '0.00'    │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 1      │ 3      │ '0'   │ '-205.50' │ '0.00'        │ '205.50'  │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 31     │ 100    │ '52'  │ '447.00'  │ '1.22'        │ '1144.50' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴───────────┴───────────────┴───────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## Previous 1-hour candle + 200 EMA trend - MNQ, 1-min (watch filter: ema)
```
  (skipped one 7-day chunk for MNQ=F: no data returned)

Market: MNQ (Micro E-mini Nasdaq-100), $2 per point
Strategy: Previous 1-hour candle bias + 1m counter-trend failure (lower high / higher low), break of swing, 1m bars
Max stop scaled x7.38 by typical first-15-min range 164.3 pts vs MES 22.3 pts: HA 59 pts, ORB 88.5 pts
Data: MNQ=F (1 new bars added to bars_mnq_1m.json)
      2026-09-09 to 2026-12-11 (NY time), 66 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: 2R, break-even at 1.5R, current hour must agree (his rules) (R:R 2)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬──────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $    │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼──────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 57     │ 100    │ '37'  │ '257.50' │ '1.09'        │ '772.00' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 40     │ 70     │ '40'  │ '239.00' │ '1.10'        │ '826.00' │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 31     │ 54     │ '32'  │ '-32.00' │ '0.98'        │ '613.00' │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 41     │ 72     │ '41'  │ '522.50' │ '1.25'        │ '459.50' │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 18     │ 32     │ '33'  │ '-4.50'  │ '1.00'        │ '314.00' │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 13     │ 23     │ '38'  │ '7.50'   │ '1.01'        │ '399.50' │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 13     │ 23     │ '31'  │ '121.50' │ '1.19'        │ '238.50' │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 53     │ 93     │ '38'  │ '353.00' │ '1.12'        │ '698.50' │
└─────────┴───────────────┴───────────────────────────────────┴────────┴────────┴───────┴──────────┴───────────────┴──────────┘
A filter is only worth keeping if it improves profit factor on BOTH markets (and 1m + 5m where tested)
without cutting the trade count so far that the result is just luck.

```

## Previous 1-hour candle + 200 EMA trend - MES, 1-min (watch filter: ema)
```
  (skipped one 7-day chunk for MES=F: no data returned)

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: Previous 1-hour candle bias + 1m counter-trend failure (lower high / higher low), break of swing, 1m bars
Data: MES=F (1 new bars added to bars_1m.json)
      2026-09-10 to 2026-12-11 (NY time), 65 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Filter test on the forward-test row: 2R, break-even at 1.5R, current hour must agree (his rules) (R:R 2)

┌─────────┬───────────────┬───────────────────────────────────┬────────┬────────┬───────┬───────────┬───────────────┬──────────┐
│ (index) │ Filter        │ What                              │ Trades │ Kept % │ Win % │ Net $     │ Profit factor │ Max DD $ │
├─────────┼───────────────┼───────────────────────────────────┼────────┼────────┼───────┼───────────┼───────────────┼──────────┤
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 31     │ 100    │ '29'  │ '-203.25' │ '0.74'        │ '427.00' │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 24     │ 77     │ '25'  │ '-206.75' │ '0.66'        │ '333.00' │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 18     │ 58     │ '28'  │ '-169.75' │ '0.63'        │ '234.00' │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 27     │ 87     │ '26'  │ '-262.75' │ '0.62'        │ '427.00' │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 15     │ 48     │ '27'  │ '-251.25' │ '0.51'        │ '337.25' │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 10     │ 32     │ '20'  │ '-193.75' │ '0.45'        │ '235.75' │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 10     │ 32     │ '40'  │ '-51.25'  │ '0.84'        │ '137.25' │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 29     │ 94     │ '31'  │ '-146.75' │ '0.80'        │ '370.50' │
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
Data: QQQ (1 new bars added to bars_qqq_5m.json)
      2026-07-31 to 2026-12-11 (NY time), 94 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (34 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

┌─────────┬─────┬────────────┬────────┬───────┬─────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant    │ Trades │ Win % │ Net $   │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────┼────────┼───────┼─────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'breakout' │ 23     │ '22'  │ '-4.06' │ '0.39'        │ '4.47'   │ 0        │ '-4.06'                 │
│ 1       │ 2   │ 'breakout' │ 23     │ '22'  │ '-3.18' │ '0.53'        │ '3.72'   │ 0        │ '-3.18'                 │
│ 2       │ 1.5 │ 'retest'   │ 18     │ '50'  │ '1.33'  │ '1.70'        │ '0.62'   │ 2        │ '1.54'                  │
│ 3       │ 2   │ 'retest'   │ 18     │ '44'  │ '1.59'  │ '1.73'        │ '0.86'   │ 2        │ '1.84'                  │
│ 4       │ 1.5 │ 'sweep'    │ 22     │ '45'  │ '-0.22' │ '0.93'        │ '2.06'   │ 1        │ '-0.01'                 │
│ 5       │ 2   │ 'sweep'    │ 22     │ '36'  │ '-0.96' │ '0.72'        │ '2.32'   │ 0        │ '-0.96'                 │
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
Data: SPY (1 new bars added to bars_spy_5m.json)
      2026-07-31 to 2026-12-11 (NY time), 94 trading days
FORWARD TEST: only counting trades from 2026-10-26 on (34 trading days so far)
Costs: $0 commission + 1 cent slippage per share on entries and stops (all $ figures are for a $100 account)

┌─────────┬─────┬────────────┬────────┬───────┬─────────┬───────────────┬──────────┬──────────┬─────────────────────────┐
│ (index) │ R:R │ Variant    │ Trades │ Win % │ Net $   │ Profit factor │ Max DD $ │ Same-bar │ Net $ if same-bar = win │
├─────────┼─────┼────────────┼────────┼───────┼─────────┼───────────────┼──────────┼──────────┼─────────────────────────┤
│ 0       │ 1.5 │ 'breakout' │ 25     │ '44'  │ '0.85'  │ '1.35'        │ '1.72'   │ 0        │ '0.85'                  │
│ 1       │ 2   │ 'breakout' │ 25     │ '40'  │ '1.49'  │ '1.58'        │ '1.72'   │ 0        │ '1.49'                  │
│ 2       │ 1.5 │ 'retest'   │ 26     │ '38'  │ '0.55'  │ '1.25'        │ '0.95'   │ 0        │ '0.55'                  │
│ 3       │ 2   │ 'retest'   │ 26     │ '23'  │ '-0.10' │ '0.96'        │ '1.26'   │ 0        │ '-0.10'                 │
│ 4       │ 1.5 │ 'sweep'    │ 22     │ '45'  │ '-0.84' │ '0.69'        │ '1.91'   │ 0        │ '-0.84'                 │
│ 5       │ 2   │ 'sweep'    │ 22     │ '32'  │ '-1.68' │ '0.46'        │ '2.14'   │ 0        │ '-1.68'                 │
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
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 22     │ 100    │ '45'  │ '-0.22' │ '0.93'        │ '2.06'   │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 0      │ 0      │ '-'   │ '0.00'  │ '0.00'        │ '0.00'   │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 8      │ 36     │ '50'  │ '0.49'  │ '1.58'        │ '0.54'   │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 5      │ 23     │ '20'  │ '-0.89' │ '0.30'        │ '1.08'   │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 7      │ 32     │ '57'  │ '-0.18' │ '0.78'        │ '0.81'   │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 0      │ 0      │ '-'   │ '0.00'  │ '0.00'        │ '0.00'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 3      │ 14     │ '67'  │ '0.11'  │ '1.48'        │ '0.22'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 22     │ 100    │ '45'  │ '-0.22' │ '0.93'        │ '2.06'   │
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
│ 0       │ 'none'        │ 'no filter (as forward-tested)'   │ 22     │ 100    │ '45'  │ '-0.84' │ '0.69'        │ '1.91'   │
│ 1       │ 'ema'         │ '5-min 200 EMA trend'             │ 4      │ 18     │ '75'  │ '0.11'  │ '1.36'        │ '0.30'   │
│ 2       │ 'struct'      │ '5-min swing structure trend'     │ 7      │ 32     │ '43'  │ '-0.67' │ '0.47'        │ '1.12'   │
│ 3       │ 'vwap'        │ 'session VWAP side'               │ 6      │ 27     │ '17'  │ '-1.48' │ '0.15'        │ '1.74'   │
│ 4       │ 'chop'        │ 'skip choppy (efficiency < 0.3)'  │ 10     │ 45     │ '30'  │ '-1.30' │ '0.23'        │ '1.31'   │
│ 5       │ 'ema+chop'    │ '200 EMA trend + skip choppy'     │ 2      │ 9      │ '50'  │ '-0.20' │ '0.33'        │ '0.30'   │
│ 6       │ 'struct+chop' │ 'swing structure + skip choppy'   │ 4      │ 18     │ '0'   │ '-1.27' │ '0.00'        │ '1.27'   │
│ 7       │ '2loss'       │ 'stop for the day after 2 losses' │ 22     │ 100    │ '45'  │ '-0.84' │ '0.69'        │ '1.91'   │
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
│ 1       │ 1.5 │ 'no trend filter'         │ 12     │ '42'  │ '0.48' │ '1.34'        │ '0.78'   │ 0        │ '0.48'                  │
│ 2       │ 2   │ 'with daily trend filter' │ 6      │ '50'  │ '1.33' │ '4.08'        │ '0.35'   │ 0        │ '1.33'                  │
│ 3       │ 2   │ 'no trend filter'         │ 12     │ '42'  │ '1.18' │ '1.84'        │ '0.78'   │ 0        │ '1.18'                  │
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
│ 1       │ 1.5 │ 'no trend filter'         │ 8      │ '38'  │ '-0.34' │ '0.73'        │ '1.03'   │ 0        │ '-0.34'                 │
│ 2       │ 2   │ 'with daily trend filter' │ 4      │ '50'  │ '0.26'  │ '1.59'        │ '0.27'   │ 0        │ '0.26'                  │
│ 3       │ 2   │ 'no trend filter'         │ 8      │ '38'  │ '-0.04' │ '0.97'        │ '0.95'   │ 0        │ '-0.04'                 │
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
Data: MNQ=F (1 new bars added to bars_mnq_5m.json)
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
│ 5       │ 'hold'   │ 'no target, hold to end of day'     │ 16     │ '25'  │ '-1285.00' │ '0.57'        │ '1317.00' │ '656.00'     │
└─────────┴──────────┴─────────────────────────────────────┴────────┴───────┴────────────┴───────────────┴───────────┴──────────────┘
An exit is only worth switching to if it beats the strategy exit on BOTH markets (and 1m + 5m where tested).

```

## First-candle FVG day entry + trailing stop - MES (watch exit: trail)
```

Market: MES (Micro E-mini S&P 500), $5 per point
Strategy: First-candle range break with a fair value gap, then gap retest (5m data), 5m bars
Data: MES=F (1 new bars added to bars_5m.json)
      2026-07-30 to 2026-12-11 (NY time), 95 trading days
FORWARD TEST: only counting trades from 2026-10-12 on (44 trading days so far)
Costs: $2 round-trip commission + 1 tick slippage on entries and stops

Exit test on the forward-test row: DAY: 15-min range, 5-min gap, limit entry (his 2R) (R:R 2)

┌─────────┬──────────┬─────────────────────────────────────┬────────┬───────┬────────────┬───────────────┬───────────┬──────────────┐
│ (index) │ Exit     │ What                                │ Trades │ Win % │ Net $      │ Profit factor │ Max DD $  │ Best trade $ │
├─────────┼──────────┼─────────────────────────────────────┼────────┼───────┼────────────┼───────────────┼───────────┼──────────────┤
│ 0       │ 'fixed'  │ 'strategy exit (as forward-tested)' │ 19     │ '26'  │ '-686.75'  │ '0.49'        │ '839.50'  │ '238.00'     │
│ 1       │ 'be'     │ 'same target, break-even at +1R'    │ 19     │ '21'  │ '-564.25'  │ '0.53'        │ '717.00'  │ '238.00'     │
│ 2       │ 'trim'   │ 'half off at +1R, rest to target'   │ 19     │ '37'  │ '-572.38'  │ '0.51'        │ '668.25'  │ '178.00'     │
│ 3       │ 'runner' │ 'half off at +1R, rest trails 1R'   │ 19     │ '32'  │ '-898.63'  │ '0.37'        │ '960.13'  │ '194.25'     │
│ 4       │ 'trail'  │ 'no target, trail 1R after +1R'     │ 19     │ '26'  │ '-1216.75' │ '0.30'        │ '1300.75' │ '270.50'     │
│ 5       │ 'hold'   │ 'no target, hold to end of day'     │ 19     │ '21'  │ '-1254.25' │ '0.34'        │ '1458.25' │ '335.50'     │
└─────────┴──────────┴─────────────────────────────────────┴────────┴───────┴────────────┴───────────────┴───────────┴──────────────┘
An exit is only worth switching to if it beats the strategy exit on BOTH markets (and 1m + 5m where tested).

```

_Pass rules (set in advance): 30+ trades, profit factor above 1.3, positive on BOTH markets._
