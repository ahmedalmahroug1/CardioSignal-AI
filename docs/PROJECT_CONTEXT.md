# Project guide

CardioSignal AI is research software for synchronized two-channel ECG, PPG and an independent sensor-provided SpO2 reading. The host receives samples, detects beats without expert-provided peak locations, screens rhythm patterns and estimates blood pressure experimentally.

The software is not a clinically validated diagnostic device. It does not diagnose myocardial infarction or predict a future heart attack. Beat-level flags are research indicators.

## Development history

1. The original team software provided pressure and heart-rate processing.
2. A historical Fusion and TCN ensemble was evaluated for comparison. Its weights were not transferred to the final classifiers.
3. V2 introduced a project-trained LightGBM ECG classifier, two-channel features and an adapted Cardia detector. The strict accuracy was 97.95% on five selected historical records.
4. V3 tested detector selection, symmetric features and additional beat-type heads. It achieved 96.03% strict accuracy on 75 INCART records, with a sensitivity tradeoff.
5. BP V4 combined tree models and a small waveform network, with optional reference-based calibration. It did not alter the ECG weights.
6. V5.5 adds PVC and AF screening, rate summaries and signal-quality abstention. See the current evaluation folder for endpoint-specific results.

## Contributions and limitations

The project contributes feature engineering, model selection and training, streaming interfaces, evaluation and pressure calibration. LightGBM, XQRS, Pan-Tompkins, CNNs and public datasets are third-party methods or resources.

For writing and review, consult ARCHITECTURE.md, METHODOLOGY.md, HARDWARE_INTEGRATION.md, RESULTS.md, RELATED_WORK.md and REFERENCES.md. Use the actual JSON reports when historical descriptions disagree with a newer result.

The hardware circuit, electrode positions, battery and controller have not been verified by this software package. Device performance and clinical validation remain open.
