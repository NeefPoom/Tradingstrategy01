# Phase H Status - Frozen Forward Validation

**Generated:** 2026-11-30T02:47:29.855149

## 1. Phase H start date
2026-08-30

## 2. Frozen model version
H1.0

## 3. Frozen MR_FAIL threshold
0.45 (locked)

## 4. Days observed
91

## 5. Observation count by asset
- ADAUSD: 2000
- AUDCAD: 1413
- AUDCHF: 1412
- AUDJPY: 1411
- AUDNZD: 1413
- AUDUSD: 1413
- AUS200: 416
- AVAXUSD: 2000
- BCHUSD: 2000
- BNBUSD: 2000
- BRENT: 1318
- BTCUSD: 2198
- CADCHF: 1416
- CADJPY: 1411
- CHFJPY: 1411
- DOGEUSD: 2000
- DOTUSD: 2000
- ETHUSD: 2198
- EU50: 531
- EURAUD: 1411
- EURCAD: 1550
- EURCHF: 1411
- EURGBP: 1412
- EURJPY: 1410
- EURUSD: 1411
- FRA40: 531
- GBPAUD: 1413
- GBPCAD: 1413
- GBPCHF: 1412
- GBPJPY: 1411
- GBPUSD: 1412
- GER40: 531
- GOLD: 1443
- HK50: 400
- JPN225: 373
- LINKUSD: 2000
- LTCUSD: 2000
- NAS100: 403
- NATGAS: 1323
- NZDCAD: 1413
- NZDCHF: 1412
- NZDJPY: 1411
- NZDUSD: 1413
- SILVER: 1320
- SOLUSD: 2000
- UK100: 531
- US30: 403
- US500: 439
- USDCAD: 1414
- USDCHF: 1407
- USDJPY: 1541
- WTI: 1322
- XRPUSD: 2000

## 6. MR candidates / resolved
- 1744 candidates, 0 resolved

## 7. Runner events / resolved
0 events, 0 resolved (Runner lifecycle starts only after a live MR position reaches TP1)

## 8. Forward MR_FAIL discrimination
ROC-AUC: insufficient sample

## 9. Forward calibration
Brier: n/a | ECE: n/a

## 10. MR gate performance
See reports/forward_mr_gate.csv (populated as candidates resolve)

## 11. Runner B vs C
Parallel research - see reports/forward_runner_comparison.csv

## 12. US500 research status
RESEARCH_ONLY for MR (Phase G holdout failure 0.487)

## 13. Data-quality issues
Weekend/session gaps expected for FX/futures/index (see price_quality.csv)

## 14. Model freeze violation
None

## 15. Decision
**CONTINUE_FORWARD_VALIDATION**

Phase H never outputs PRODUCTION_READY.