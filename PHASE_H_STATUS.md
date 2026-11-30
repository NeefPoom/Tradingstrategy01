# Phase H Status - Frozen Forward Validation

**Generated:** 2026-11-30T13:59:28.457260

## 1. Phase H start date
2026-08-30

## 2. Frozen model version
H1.0

## 3. Frozen MR_FAIL threshold
0.45 (locked)

## 4. Days observed
92

## 5. Observation count by asset
- ADAUSD: 2012
- AUDCAD: 1424
- AUDCHF: 1423
- AUDJPY: 1422
- AUDNZD: 1424
- AUDUSD: 1424
- AUS200: 420
- AVAXUSD: 2012
- BCHUSD: 2012
- BNBUSD: 2012
- BRENT: 1329
- BTCUSD: 2210
- CADCHF: 1427
- CADJPY: 1422
- CHFJPY: 1422
- DOGEUSD: 2012
- DOTUSD: 2012
- ETHUSD: 2210
- EU50: 536
- EURAUD: 1422
- EURCAD: 1561
- EURCHF: 1422
- EURGBP: 1423
- EURJPY: 1421
- EURUSD: 1422
- FRA40: 536
- GBPAUD: 1424
- GBPCAD: 1424
- GBPCHF: 1423
- GBPJPY: 1422
- GBPUSD: 1423
- GER40: 536
- GOLD: 1454
- HK50: 406
- JPN225: 378
- LINKUSD: 2012
- LTCUSD: 2012
- NAS100: 403
- NATGAS: 1334
- NZDCAD: 1424
- NZDCHF: 1423
- NZDJPY: 1422
- NZDUSD: 1424
- SILVER: 1331
- SOLUSD: 2012
- UK100: 536
- US30: 403
- US500: 439
- USDCAD: 1425
- USDCHF: 1418
- USDJPY: 1552
- WTI: 1333
- XRPUSD: 2012

## 6. MR candidates / resolved
- 1751 candidates, 0 resolved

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