# Historical open-source BP review

Review date: December 4, 2026. These are historical findings, not a new benchmark.

The [cuffless-bp-pulsedb](https://github.com/yiheng870106/cuffless-bp-pulsedb) project uses ECG and PPG and compares CNN, GRU and Transformer models. Its code was listed under MIT. The authors reported Transformer MAE of 10.62/7.26 mmHg with calibration and 13.36/8.68 mmHg without calibration. These results were not reproduced on our device.

| Historical source | SBP MAE | DBP MAE |
| --- | ---: | ---: |
| Local model, uncalibrated | 17.31 | 9.34 |
| Local model, one simulated cuff reference | 9.52 | 4.44 |
| Published Transformer, calibrated | 10.62 | 7.26 |
| Published Transformer, uncalibrated | 13.36 | 8.68 |
| BP-wireless paper | 4.02 ± 0.21 | 1.79 ± 0.05 |

The protocols differ. The historical local file split used Part_1 and Part_3 for training, Part_4 for validation and Part_2 for testing. Reliable subject IDs were unavailable. The first test window was used as a simulated reference and excluded from scoring. The result cannot establish patient independence or clinical accuracy.

[BP-wireless](https://github.com/SYMBIOX-Lab/BP-wireless) used chest ECG, ear PPG and an IMU, with unclear code licensing at review time. [PulseForge](https://github.com/nemke82/pulseforge) described Galaxy Watch ECG/PPG and three cuff references without an independent numerical accuracy evaluation on its project page.

The proposed next step was a subject-disjoint Transformer comparison on PulseDB or synchronized device data, reporting MAE, bias and standard deviation. See the [AHA statement](https://pmc.ncbi.nlm.nih.gov/articles/PMC13335599/) and [FDA draft guidance](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/cuffless-non-invasive-blood-pressure-measuring-devices-clinical-performance-testing-and-evaluation).
