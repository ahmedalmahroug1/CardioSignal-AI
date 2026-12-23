# Historical rhythm-screening architecture and plan

This experiment classified normal and abnormal beats in MIT-BIH. Its accuracy does not measure heart-attack detection.

Fusion used a shared Conv1D embedding with LSTM and four-block TCN branches, a learned fusion gate and a binary head. The independent TCN used a Conv1D embedding, four residual blocks and a binary head. Both processed two-channel 2,000-sample segments around automatically detected peaks. Cardia detected peaks on channel two and refined them within ±18 samples on channel one.

The ensemble averaged probabilities with fixed 50/50 weights and a 0.5 threshold. Evaluation records were not used to tune the threshold.

| Method | Accuracy | Sensitivity | PPV | Macro F1 |
| --- | ---: | ---: | ---: | ---: |
| Fusion | 90.90% | 91.47% | 74.66% | 88.05% |
| TCN | 89.45% | 88.34% | 72.12% | 86.16% |
| Ensemble | 91.66% | 90.17% | 77.34% | 88.85% |

| Method | Simulated 125 Hz accuracy | Sensitivity | PPV | Macro F1 |
| --- | ---: | ---: | ---: | ---: |
| Fusion | 91.46% | 91.36% | 76.25% | 88.70% |
| TCN | 89.82% | 88.34% | 73.10% | 86.58% |
| Ensemble | 91.85% | 89.87% | 78.10% | 89.08% |

The ensemble improved simulated accuracy by 0.40 percentage points relative to Fusion and reduced sensitivity by 1.49 points. The 125 Hz path resampled MIT-BIH signals and did not use physical wristband recordings. These results cannot establish clinical diagnosis.

Keep development and evaluation records separate, tune thresholds only on validation data and test motion and contact effects on the actual device.
