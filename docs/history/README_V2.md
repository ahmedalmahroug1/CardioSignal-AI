# Smart Wristband AI — historical V2 notes

This document preserves the main findings from the historical V2 development notes. The current entry point is ../../README.md. The original development commands and artifacts are described in ../REPRODUCIBILITY.md.

## Streaming

The host provides a preliminary ECG decision every second using up to 30 seconds of context. The confirmation path updates every four seconds using a 60-second buffer and nine preceding and following beats. The rapid path waits approximately 0.7 seconds after the R peak. It is provisional and does not trigger a medical alert. Reconcile events by session and beat time within 100 ms to avoid double counting.

Pressure uses the latest eight seconds of synchronized ECG and PPG and updates every four seconds. Oxygen is handled when a sensor reading arrives. A missing PPG prevents pressure estimation. Calibration requires a real measured cuff reference from the same person.

| Historical MIT-BIH test | Offline | Streaming |
| --- | ---: | ---: |
| Five records, strict accuracy | 97.95% | 96.67% |
| Five records, abnormal sensitivity | 91.55% | 90.59% |
| Five records, positive predictive value | 99.67% | 98.22% |
| Seven records, strict accuracy | 94.08% | 89.17% |
| Seven records, abnormal sensitivity | 90.85% | 89.84% |
| Seven records, positive predictive value | 87.45% | 73.56% |

The preliminary model was trained on 73,654 matched beats and tuned on eight separate validation records. Its validation accuracy was 74.65% and abnormal sensitivity 52.41%. On the five-record historical test it achieved 97.13% preliminary accuracy, with 1.20-second median latency. Confirmation took about 12.03 seconds. These are separate paths, not an ensemble. The confirmation delay reflects future-beat context.

The unified interface accepts two ECG channels, optional PPG and a sensor-provided SpO2 reading. It returns research outputs. Pressure alarms are disabled. The software does not measure oxygen directly.

~~~python
from wristband_unified import WristbandResearch
engine = WristbandResearch()
report = engine.predict(ecg_1, ecg_2, ppg, fs=125,
                        spo2_percent=spo2_from_sensor,
                        spo2_signal_valid=True)
~~~

## Oxygen advisory

Historical adult resting guidance used 95-100% as a typical range, above 92% and below 95% as a warning, above 90% through 92% as urgent and 90% or below as critical. Readings require verification and clinical context. Severe symptoms require immediate help regardless of the reading. Sensor accuracy has not been clinically validated.

## Historical model comparison

The project-trained LightGBM used automatic Cardia peak detection, RR and morphology features and local templates. The split was 33 training, eight validation and seven historical test records. The selected threshold was 0.15. Validation strict accuracy was 78.68%, illustrating why the five-record result should not be generalized.

| Metric | Fusion + TCN | LightGBM |
| --- | ---: | ---: |
| MIT-BIH five, old alert metric | 91.85% | 97.95% |
| MIT-BIH five, strict accuracy | 89.07% | 97.95% |
| MIT-BIH seven, strict accuracy | 90.86% | 94.08% |
| MIT-BIH seven, abnormal sensitivity | 89.26% | 90.85% |
| MIT-BIH seven, positive predictive value | 79.46% | 87.45% |
| SVDB, old alert metric | 70.51% | 84.05% |
| SVDB, strict accuracy | Not calculated | 83.02% |
| SVDB, abnormal sensitivity | 68.45% | 83.19% |
| SVDB, positive predictive value | 23.69% | 41.01% |

The earlier Fusion/TCN external test used 78 SVDB recordings and 184,019 eligible beats. With reference peaks supplied, ensemble accuracy was 59.47% and sensitivity 69.49%. The automatic detector alone had 98.58% sensitivity and 93.71% positive predictivity. The ensemble produced 48,910 false positives under the historical counting method.

## Limits

The 125 Hz input was simulated from public recordings. The historical subsets were previously inspected, and no clinical device validation was performed. Beat flags do not diagnose or exclude heart attacks. See ../RESULTS.md for later V3 and BP V4 evaluations and limitations.
