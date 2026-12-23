# Hardware and software interface

These are interface requirements. No particular circuit or board is claimed to have passed testing. Use medically and electrically safe procedures for electrode placement and isolation. Do not connect unisolated experimental equipment to people or mains power.

## Inputs

| Field | Type | Meaning |
| --- | --- | --- |
| ecg_1, ecg_2 | Equal-length numeric lists | Synchronized ECG, preferably mV |
| ppg | Equal-length list or null | PPG waveform |
| fs | Integer | Actual sampling rate, default 125 Hz |
| start_sample | Nonnegative integer | Sample counter since session start |
| percent | 0-100 | Reading from a dedicated SpO2 sensor |
| signal_valid | true, false or null | Sensor-reported signal quality |
| sample_index | Integer | SpO2 timestamp on the sample clock |

Use the same clock for ECG and PPG. Do not replace missing samples with zeros. Record actual electrode positions and ADC scaling and verify them against the model's input requirements.

## Transport

USB serial defaults to 460800 baud. Send one newline-terminated JSON object per message. A typical batch contains one second of samples. This abbreviated example illustrates the format.

~~~jsonl
{"type":"samples","fs":125,"start_sample":0,"ecg_1":[0.12,0.13],"ecg_2":[0.08,0.09],"ppg":[0.42,0.43]}
{"type":"samples","fs":125,"start_sample":2,"ecg_1":[0.14,0.15],"ecg_2":[0.10,0.12],"ppg":[0.44,0.45]}
{"type":"spo2","sample_index":3,"percent":98,"signal_valid":true}
{"type":"reset"}
~~~

Reset only at session start or after a counter restart. Overlapping packets are rejected. Gaps reset the buffer. Historical streaming code reports stale streams after five seconds and stale oxygen after ten seconds.

## Historical commands

~~~powershell
python wristband_stream.py --port COM3 --baud 460800 --fs 125
python -m experiments_v3.wristband_v3 --ecg v2 --bp v4_selected --port COM3 --fs 125
python -m experiments_v3.wristband_v3 --ecg v3 --bp v4_selected --port COM3 --fs 125
.\run_wristband_serial.ps1 -Port COM3 -Ecg v2 -Bp v4_selected
~~~

Omit the serial port to read JSONL from stdin. Keep stdout JSONL separate from stderr. The current V5.5 package includes its own launcher and setup guide.

| Event | Meaning |
| --- | --- |
| ecg_preliminary | Provisional beat classification |
| ecg | Confirmed decisions and heart rate |
| ecg_preliminary_resolution | V3 confirmed, revised or expired beat ID |
| blood_pressure | SBP, DBP, calibration and status fields |
| oxygen_saturation | SpO2 reading, quality and advisory level |
| stream_status / error | Stream state or input error |

Reconcile preliminary and confirmed events without double counting. Do not use stale pressure estimates or automatically dispatch emergency services.

## Pressure calibration and oxygen

Optional pressure calibration requires a measured cuff reference and synchronized signals from the same person. Do not commit personal calibration files. Do not mix people or model versions. V3 clears calibration at session start.

SpO2 is supplied by a dedicated sensor. A single-color PPG waveform cannot provide a validated saturation measurement. Research advisory thresholds include 95%, 92% and 90%; they do not establish an emergency diagnosis.

## Field verification

Check at least 120 seconds of uninterrupted transmission. Compare ECG, pressure and oxygen with appropriate references under safe procedures. Test motion, poor contact and missing data. Physical-device and clinical performance remain unverified.
