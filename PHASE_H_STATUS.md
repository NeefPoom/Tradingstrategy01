# Phase H Status - Frozen Forward Validation

**Generated:** 2026-12-01T04:45:27.881693

## 1. Phase H start date
2026-08-30

## 2. Frozen model version
H1.0

## 3. Frozen MR_FAIL threshold
0.45 (locked)

## 4. Days observed
92

## 5. Observation count by asset
- ADAUSD: 2027
- AUDCAD: 1439
- AUDCHF: 1438
- AUDJPY: 1437
- AUDNZD: 1439
- AUDUSD: 1439
- AUS200: 425
- AVAXUSD: 2027
- BCHUSD: 2027
- BNBUSD: 2027
- BRENT: 1343
- BTCUSD: 2225
- CADCHF: 1442
- CADJPY: 1437
- CHFJPY: 1437
- DOGEUSD: 2027
- DOTUSD: 2027
- ETHUSD: 2225
- EU50: 540
- EURAUD: 1437
- EURCAD: 1576
- EURCHF: 1437
- EURGBP: 1438
- EURJPY: 1436
- EURUSD: 1437
- FRA40: 540
- GBPAUD: 1439
- GBPCAD: 1439
- GBPCHF: 1438
- GBPJPY: 1437
- GBPUSD: 1438
- GER40: 540
- GOLD: 1468
- HK50: 409
- JPN225: 382
- LINKUSD: 2027
- LTCUSD: 2027
- NAS100: 410
- NATGAS: 1348
- NZDCAD: 1439
- NZDCHF: 1438
- NZDJPY: 1437
- NZDUSD: 1439
- SILVER: 1345
- SOLUSD: 2027
- UK100: 540
- US30: 410
- US500: 446
- USDCAD: 1440
- USDCHF: 1433
- USDJPY: 1567
- WTI: 1347
- XRPUSD: 2027

## 6. MR candidates / resolved
- 1771 candidates, 0 resolved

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