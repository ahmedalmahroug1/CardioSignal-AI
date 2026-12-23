# CardioSignal AI

**AI research software for cardiac signal analysis.** Analyze ECG streams for rhythm patterns and screening indicators, with experimental blood-pressure estimation from ECG and PPG and advisory handling of sensor-provided SpO₂.

> Research use only. Outputs are screening indicators and estimates. Clinical validation is required before medical use.

## V5.5 results

![Pooled evaluation metrics](evaluation/v5.5/V55-Evaluation.png)

PVC sensitivity was 92.28% with 95.24% F1 in pooled EVAL. AF sensitivity was 85.56% with 83.65% F1. EVAL includes historical and reused external datasets.

![Held-out AFDB confusion matrix](evaluation/v5.5/V55-AFDB-Confusion.png)

The eight held-out AFDB records were excluded from AF training by record ID. Record separation does not establish patient independence across databases or rule out overfitting. See the [evaluation report, split lists and limitations](evaluation/v5.5/README.md).

## Start with V5.5

[Download the V5.5 software package](ECG-Software-V55.zip) · [Setup guide](ECG-Software-V55.md)

Extract the ZIP, run `Setup.cmd` with 64-bit Python 3.12 installed, then run `Start.cmd`. Begin with the simulated test.

## Model capabilities

| Input | Research output |
| --- | --- |
| Two ECG channels | Heart rate, AF-pattern screening, PVC indicators and unspecified beat flags |
| ECG and PPG | Experimental systolic and diastolic pressure estimates |
| Sensor SpO₂ reading | Oxygen advisory based on the supplied reading and signal validity |

The software does not predict heart attacks or establish a clinical diagnosis. BP requires PPG and SpO₂ requires a valid sensor reading.

## Repository guide

| Resource | Purpose |
| --- | --- |
| [V5.5 software](ECG-Software-V55.zip) | Current host software, model assets and tests |
| [V5.5 setup](ECG-Software-V55.md) | Installation and execution |
| [Earlier documentation](docs/PROJECT_CONTEXT.md) | Project context and previous development |
| [Earlier results](docs/RESULTS.md) | Historical evaluation and limitations |
| [License](LICENSE) | Software license |

Earlier implementations remain in the repository root and the `experiments_v3` and `experiments_bp_v4` directories. Model and third-party notices are provided with the relevant files.

## تطوير وتحليل الإشارات القلبية

برنامج بحثي لتحليل ECG ورصد أنماط النبض، مع تقدير تجريبي لضغط الدم وقراءة إرشادية للأكسجين من الحساس. النتائج غير معتمدة للتشخيص الطبي.

<details>
<summary>Previous README and version details</summary>

## Smart Wristband AI — previous documentation

Research prototype for synchronized two-lead ECG, PPG-based blood-pressure
estimation and independent SpO₂ advisory processing in real time on a host
computer. **Not a clinically validated medical device.**

مشروع مفتوح المصدر لمعالجة الإشارات الحيوية في الزمن الحقيقي من قناتَي
ECG وإشارة PPG وقراءة SpO₂ من الحساس. يصنّف النبضات ويقدّر ضغط الدم،
ويتضمن تقارير الاختبار والتوثيق التقني.

## Start here

| المطلوب | الملف |
|---|---|
| فكرة المشروع وأهدافه وتطوّره | [docs/PROJECT_CONTEXT.md](docs/PROJECT_CONTEXT.md) |
| المعمارية وتدفق البيانات | [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) |
| ربط الهاردوير وتسميات الحقول | [docs/HARDWARE_INTEGRATION.md](docs/HARDWARE_INTEGRATION.md) |
| منهجية البيانات والتدريب والتقييم | [docs/METHODOLOGY.md](docs/METHODOLOGY.md) |
| النتائج الفعلية وحدودها | [docs/RESULTS.md](docs/RESULTS.md) |
| الدراسات السابقة والفجوات | [docs/RELATED_WORK.md](docs/RELATED_WORK.md) |
| إعادة التجارب | [docs/REPRODUCIBILITY.md](docs/REPRODUCIBILITY.md) |
| تحقق حزمة التسليم | [docs/RELEASE_VERIFICATION.md](docs/RELEASE_VERIFICATION.md) |
| الاقتباس والتراخيص | [docs/REFERENCES.md](docs/REFERENCES.md), [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), [docs/DATA_AND_MODEL_LICENSES.md](docs/DATA_AND_MODEL_LICENSES.md) |

## Install and verify

Use Python 3.12 (evaluated with 3.12.10). From the repository root:

~~~powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe verify_release.py
~~~

On Linux/macOS, use .venv/bin/python. The verification uses synthetic signals
and checks shipped file integrity and dataflow. It is not a clinical test.
Use only trusted model artifacts; joblib files can execute code when loaded.

## Run

The default is the preserved V2 ECG and V2 pressure research pipeline.

~~~powershell
python wristband_stream.py --port COM3 --baud 460800 --fs 125
~~~

For the V2 ECG with the recommended experimental V4 pressure model:

~~~powershell
python -m experiments_v3.wristband_v3 --ecg v2 --bp v4_selected --port COM3 --baud 460800 --fs 125
~~~

For evaluating the newer, **not default** ECG V3 with the BP V4 candidate:

~~~powershell
python -m experiments_v3.wristband_v3 --ecg v3 --bp v4_selected --port COM3 --baud 460800 --fs 125
~~~

Replace COM3 with the device's actual serial port. Omit --port to read JSON
lines from standard input. Use the Windows bridge if pyserial cannot be
installed: .\run_wristband_serial.ps1 -Port COM3 -Ecg v3 -Bp v4_selected.

## Research results (not clinical accuracy)

| Evaluation | V2 | New candidate |
|---|---:|---:|
| Historical five MIT-BIH records, strict offline binary ECG | 97.95% | V3: 97.96% |
| Historical five, streaming confirmation | 96.67% | V3: 96.90% |
| Independent INCART, 75 records, strict offline binary ECG | 81.08% | V3: 96.03% |
| Independent VitalDB CalFree sampled BP, SBP/DBP MAE | 17.12 / 9.33 mmHg | V4: 13.12 / 8.47 mmHg |
| Same BP test with five simulated reference readings (645 scoring windows) | — | V4: 9.43 / 5.31 mmHg |

V3 remains opt-in because the predefined external abnormal-beat sensitivity
constraint narrowly failed. V4 remains opt-in due to mixed transfer results
and missing real-device validation. The 97.95% result is a historical binary
beat-level benchmark, not a disease or myocardial-infarction diagnosis.
All important external and unfavorable results are included in docs/RESULTS.md.

## Repository layout

Root Python files provide the host and preserved V2 path.
experiments_v3/ contains the alternative ECG and BP implementation;
experiments_bp_v4/ contains the pressure-only improvements. Model and
evaluation artifacts are stored next to their corresponding version.
third_party/ contains the credited Cardia translation and license notices;
historical baseline reports remain separate. Raw datasets, development
feature caches, virtual environments, backups and unrelated files are not
distributed. Hardware firmware and physical-device verification belong to
the hardware team's separate implementation.

## License and safety

Contributor-authored software is MIT; vendored code, datasets and models have
separate terms. See [LICENSE](LICENSE) and the notices above. The software is
for engineering research and education. Pressure outputs are research
estimates; pressure alarms and automatic emergency dispatch are disabled.
Do not use this prototype to make decisions about an individual's treatment.


</details>
