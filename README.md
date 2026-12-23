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

<details>
<summary>Previous README and version details</summary>

| Topic | Documentation |
| --- | --- |
| Project context | [Project guide](docs/PROJECT_CONTEXT.md) |
| Architecture | [Software architecture](docs/ARCHITECTURE.md) |
| Interface | [Hardware integration](docs/HARDWARE_INTEGRATION.md) |
| Training and evaluation | [Methodology](docs/METHODOLOGY.md) |
| Historical results | [Results](docs/RESULTS.md) |
| Related work | [Comparison](docs/RELATED_WORK.md) |
| Reproduction | [Reproducibility](docs/REPRODUCIBILITY.md) |
| Release verification | [Verification](docs/RELEASE_VERIFICATION.md) |
| Sources and licenses | [References](docs/REFERENCES.md), [Notices](THIRD_PARTY_NOTICES.md), [Data licenses](docs/DATA_AND_MODEL_LICENSES.md) |

The project provides host-side research software for synchronized ECG, PPG and sensor-provided SpO2. Earlier versions remain available in the repository.

</details>
