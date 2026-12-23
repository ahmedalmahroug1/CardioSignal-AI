# Historical external validation

The upstream Mazder1 training code split MIT-BIH into 41 training and seven held-out records. The saved models were tested without changing weights or thresholds on 78 SVDB recordings, resampled to 360 Hz. Expert labels were used only for matching and scoring. The pipeline detected peaks, refined them and averaged Fusion and TCN probabilities with a fixed 0.5 threshold.

## Results on 184,019 eligible beats

| Model | Strict accuracy | Abnormal sensitivity | PPV | Macro F1 |
| --- | ---: | ---: | ---: | ---: |
| Fusion | 69.24% | 71.91% | 23.47% | 57.60% |
| TCN | 71.19% | 62.63% | 23.05% | 57.65% |
| Ensemble | 70.51% | 68.45% | 23.69% | 58.06% |

With reference peaks supplied directly, ensemble accuracy was 59.47% and sensitivity 69.49%. The detector alone had 98.58% sensitivity and 93.71% positive predictivity. The ensemble produced 48,910 false positives under the historical counting method.

SVDB was separate from the upstream MIT-BIH training set, but performance did not transfer well. SVDB annotations are semi-automatic and less thoroughly reviewed than MIT-BIH annotations. These are beat-screening results and do not diagnose heart attacks. Physical-device and clinical validation remain necessary.
