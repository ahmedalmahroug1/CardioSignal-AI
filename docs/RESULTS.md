# Historical software results

These are research benchmarks. Current V5.5 results are in ../evaluation/v5.5/README.md.

## ECG strict binary accuracy

| Test | V2 | V3 |
| --- | ---: | ---: |
| MIT-BIH five records, offline | 97.95% | 97.96% |
| MIT-BIH seven records, offline | 94.08% | 95.81% |
| MIT-BIH five, streaming confirmation | 96.67% | 96.90% |
| MIT-BIH five, preliminary | 97.13% | 97.67% |
| MIT-BIH seven, streaming confirmation | 89.17% | 94.83% |
| MIT-BIH seven, preliminary | 90.61% | 95.56% |
| INCART 75 records, offline | 81.08% | 96.03% |
| INCART four 300-second samples, confirmed | 90.91% | 91.87% |
| Same INCART sample, preliminary | 90.48% | 93.17% |
| NSTDB full noise stress | 61.24% | 76.78% |
| MIT-BIH five, channels swapped | 92.73% | 97.96% |

The five-record subset contains 11,167 reference beats. The INCART evaluation contains 175,380 known reference beats.

| INCART metric | V2 | V3 |
| --- | ---: | ---: |
| Abnormal sensitivity | 93.12% | 91.06% |
| Abnormal PPV | 52.30% | 80.48% |
| Strict macro F1 | 79.95% | 91.89% |
| QRS sensitivity | 91.73% | 99.02% |
| QRS PPV | 90.24% | 99.79% |

V3 matched-beat type sensitivity was 97.04% for N, 90.28% for S, 96.89% for V and 8.96% for F. S and V PPV were 32.78% and 93.41%. INCART had no paced beats.

| NSTDB SNR dB | V2 | V3 |
| ---: | ---: | ---: |
| 24 | 94.11% | 99.67% |
| 18 | 90.59% | 98.82% |
| 12 | 66.72% | 96.07% |
| 6 | 53.57% | 83.74% |
| 0 | 46.50% | 57.08% |
| -6 | 39.34% | 43.60% |

V3 passed eight of nine acceptance checks. INCART abnormal sensitivity dropped 2.06 percentage points, exceeding the allowed two-point decrease. V2 remained the historical default. V3 preliminary latency was about 1.19 seconds median and 1.64 seconds at the 95th percentile; confirmation was about 12.04 seconds. Host processing p95 was approximately 0.428 seconds.

The historical Fusion and TCN baseline achieved 89.07% strict accuracy on five records. Its earlier 91.85% number used a different alert metric.

## BP mean absolute error in mmHg

| CalFree uncalibrated | SBP | DBP |
| --- | ---: | ---: |
| V2 | 17.12 | 9.33 |
| V3 | 13.78 | 8.75 |
| V4 selected | 13.12 | 8.47 |

The study used 144 people and 1,365 common usable windows out of 1,440 selected. V4 was within 10 mmHg for 45.64% of SBP and 65.79% of DBP estimates.

| One simulated reference, 1,221 windows | SBP | DBP |
| --- | ---: | ---: |
| V3 offset | 13.80 | 7.90 |
| V4 uncalibrated, same windows | 13.08 | 8.48 |
| V4 calibrated | 10.49 | 6.32 |

| References, 645 common windows | SBP | DBP |
| --- | ---: | ---: |
| 1 | 10.56 | 6.23 |
| 3 | 9.82 | 5.48 |
| 5 | 9.43 | 5.31 |

| Other evaluation | V2 SBP/DBP | V3 SBP/DBP | V4 SBP/DBP |
| --- | --- | --- | --- |
| Historical AAMI, 116 people / 635 windows | 25.67 / 16.77 | 23.92 / 14.68 | 21.32 / 13.80 |
| AAMI, one reference / 519 windows | — | 15.78 / 10.05 | 13.18 / 7.76 |
| PTT-PPG, 32 clips / 22 volunteers | 20.56 / 10.68 | 14.97 / 15.43 | 18.68 / 7.27 |
| PTT-PPG calibrated, 13 people | — | 8.59 / 5.47 | 11.87 / 4.72 |

PTT-PPG uses cuff readings at activity endpoints. Transfer results are mixed. AAMI is a dataset name, not device certification. Calibration references were simulated from published targets.

## Sources and limits

See the V3 ECG evaluation and streaming artifacts, models_v2/ecg_improvement reports and experiments_bp_v4/artifacts/evaluation_v4.json. Oxygen tests verify software handling only. No physical-device clinical performance is established.
