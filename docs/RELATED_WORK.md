# Related work and comparison

These comparisons are indicative. Tasks, dataset splits, sampling rates and use of reference R-peak locations differ. Accuracy alone does not establish overall superiority.

## ECG

| Study | Reported result | Comparison and limitation |
| --- | --- | --- |
| [Llamedo et al. 2012](https://pubmed.ncbi.nlm.nih.gov/22531814/) | N/S/V sensitivity 98/86/90% | V3 matched-beat sensitivity on INCART was 97.04/90.28/96.89%; protocols differ. |
| [Mokhtari et al. 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC11794562/) | 99.09% within MIT-BIH, 95.77% MIT-BIH to INCART | Three classes with annotated R locations. V3 used automatic detection and SVDB training as well. |
| [Xiang et al. 2018](https://pmc.ncbi.nlm.nih.gov/articles/PMC5789562/) | INCART QRS sensitivity 99.86%, PPV 99.89% | V3 achieved 99.02% and 99.79%, respectively. |
| [ResU-Net 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12499854/) | MIT-BIH to INCART R-peak sensitivity 99.45%, PPV 99.51% | V3 had lower sensitivity and higher numerical PPV. |

On INCART, Mokhtari reported S/V sensitivity 45.45/85.97% and PPV 42.54/82.57%. V3 matched-beat values were 90.28/96.89% and 32.78/93.41%. S precision and fusion-beat sensitivity remain limitations. These are different protocols.

## Cuffless pressure

| Study or model | SBP / DBP MAE, mmHg |
| --- | --- |
| [Moulaeifard et al. 2025](https://pubmed.ncbi.nlm.nih.gov/40959521/), LeNet1D, VitalDB CalFree | 12.37 / 7.89 |
| Same study, XResNet1d50 | 12.40 / 7.85 |
| Project V4, 1,365 usable windows from 144 people | 13.12 / 8.47 |
| Project V4, five simulated references, 645 windows | 9.43 / 5.31 |
| [Tang et al. 2026](https://pubmed.ncbi.nlm.nih.gov/41839155/), five ECG/PPG samples | 6.57 / 3.66 |

The 2025 study used all 57,600 CalFree segments. Our results used a fixed sample. Tang uses a different calibration protocol. The project did not outperform every published result.

## Multimodal systems

[BioWatch](https://bpb-us-e1.wpmucdn.com/sites.mit.edu/dist/3/246/files/2024/01/Simi_EMBC14-7c0bbd45a48d373a.pdf) and the [ESP32-S3 study](https://www.mdpi.com/1424-8220/26/19/6047) illustrate multimodal acquisition. Combining sensors is not itself a new invention. Our contribution is the host pipeline, evaluation and explicit handling of unavailable outputs. Physical-device validation remains necessary.

## Remaining work

Evaluate new patients and sensor placements, channel loss, motion and low signal quality. Test actual transmission latency and cuff calibration. Establish oxygen accuracy and safety through appropriate clinical studies before medical use.
