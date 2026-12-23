# V5.5 evaluation and data separation

## Results

![V5.5 pooled evaluation metrics](V55-Evaluation.png)

EVAL excludes MIT8 tuning and SVDB prior-validation rows. It includes historical and reused external datasets and is not a wholly untouched test set. PVC is evaluated per beat, while AF and rate endpoints use 30-second windows.

| Endpoint | Accuracy | Sensitivity | Precision | F1 |
| --- | ---: | ---: | ---: | ---: |
| PVC | 99.26% | 92.28% | 98.40% | 95.24% |
| Slow rate | 99.77% | 99.33% | 99.68% | 99.51% |
| Fast rate | 99.89% | 99.67% | 99.46% | 99.56% |
| AF | 93.04% | 85.56% | 81.82% | 83.65% |

## Held-out AFDB records

![AFDB confusion matrix](V55-AFDB-Confusion.png)

Eight held-out AFDB records contributed 960 windows from two 30-minute raw-signal excerpts per record, starting at +2 and +6 hours. There were 234 true positives, 40 false negatives, 22 false positives, 663 true negatives and one unassessed negative window. Strict accuracy was 93.44%, sensitivity 85.40%, precision 91.41% and F1 88.30%.

## Separation and leakage checks

The 98 records listed for beat-model training do not overlap the listed evaluation record IDs. Eight MIT records were used for threshold tuning and are reported separately. AF training lists 17 AFDB records and 33 MIT training records. Its eight excluded AFDB records are disjoint from the AFDB training list.

The local audit checked release and core file hashes, shipped AF and PVC model hashes, record-ID intersections and metric arithmetic. All 13 V5.5 offline regression tests passed. See [record splits](Record_splits.csv) and [metrics](metrics.csv).

These checks do not establish patient-level independence across databases, rule out prior exposure during development, or prove absence of overfitting. SVDB prior validation and reused external cohorts must not be described as untouched. A prospectively locked, patient-disjoint external evaluation is still needed. No clinical validation on the target device has been established.

## Project strengths and limits

- The host pipeline combines two-channel ECG screening, experimental ECG/PPG pressure estimation and a separate sensor-based SpO2 advisory.
- Evaluation reports sensitivity, precision, F1, missed events and unavailable decisions alongside accuracy.
- [Hannun et al.](https://www.nature.com/articles/s41591-018-0268-3) studied 12 rhythm classes using single-lead ECGs. Our endpoints, inputs and cohorts differ, so scores cannot establish superiority.
- [MIT-BIH](https://physionet.org/content/mitdb/1.0.0/) and [INCART](https://physionet.org/content/incartdb/1.0.0/) include multiple recordings for some people. Record counts are not patient counts.

Research use only. These results do not establish clinical diagnosis or prediction of future heart attacks.
