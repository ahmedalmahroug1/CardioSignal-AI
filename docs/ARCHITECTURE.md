# Software architecture

This document describes the host-side software and historical interfaces. Inference has not been verified on a microcontroller or with a specific physical circuit.

## Data flow

~~~mermaid
flowchart TD
    E1["ECG channel 1"] --> S["JSONL / USB serial"]
    E2["ECG channel 2"] --> S
    P["PPG"] --> S
    S --> B["Rolling buffer and sample validation"]
    B --> R["ECG filtering and R-peak detection"]
    R --> Q["RR and morphology features"]
    Q --> RF["Preliminary classifier"]
    Q --> CF["Confirmed classifier"]
    RF --> O["Research JSONL events"]
    CF --> O
    B --> F["Eight-second ECG / PPG window"]
    F --> REG["BP feature trees and waveform CNN"]
    REG --> BP["SBP / DBP estimates"]
    BP --> O
    SP["Sensor SpO2 reading"] --> OA["Validity and advisory"]
    OA --> O
~~~

## ECG

V2 resamples 125 Hz inputs to 360 Hz for processing. Resampling does not increase the sensor's physical sampling rate. Morphology filtering uses 0.5-45 Hz and detection uses 5-15 Hz. The adapted Cardia Pan-Tompkins detector matches and refines peaks across channels. LightGBM uses RR and morphology features with local templates built from detected beats. The preliminary path updates each second with up to 30 seconds of context and approximately 0.7 seconds of post-peak signal. Confirmation updates every four seconds using a 60-second buffer and nine preceding and following beats. Preliminary output does not change confirmation.

V3 uses XQRS on each channel, QRS quality and RR plausibility to resolve disagreements. Symmetric features reduce sensitivity to channel order. It has separate preliminary and confirmation classifiers, a beat-type head and beat-ID reconciliation. Cardia code remains for comparison; its CNN is not used.

V5.5 uses automatic peak detection, PVC screening, RR-based AF-pattern screening and rate summaries. Unusable signal windows are marked unable to assess. Candidate runs are research review indicators and do not diagnose ventricular tachycardia.

## Blood pressure

V2 uses PAT, RR, HRV and PPG features with trained tree regressors. V3 adds pulse morphology and amplitude normalization. V4 adds pulse timing, width, rise, fall, area and derivative features. Its waveform branch processes PPG, its derivative and selected ECG through convolutional residual blocks and pooling, then combines the representation with an MLP feature branch.

The selected uncalibrated V4 blend uses 75% trees and 25% neural network. Optional calibration uses paired reference estimates and an offset; the additional Delta candidate had zero selected weight. The second ECG channel is a fallback for pressure when the first is invalid. Pressure uses eight-second windows updated every four seconds and returns mmHg estimates.

## File locations

| Component | Files |
| --- | --- |
| V2 ECG and BP | ecg_research_runtime.py, rapid_ecg_runtime.py, bp_adapter_v2.py |
| Streaming | wristband_stream.py |
| V3 ECG | experiments_v3/ecg_v3.py, experiments_v3/wristband_v3.py |
| V4 BP | experiments_bp_v4/bp_v4_runtime.py, bp_wave_model.py, selected_v4.py |
| Oxygen | oxygen_monitor.py |
| Current host | ECG-Software-V55.zip |
