# Experimental methodology

## ECG development and evaluation

MIT-BIH contains 48 recordings from 47 people. Records 201 and 202 belong to the same person and were assigned together to training. The historical split used 33 training, eight validation and seven historical test records. The five-record historical subset is part of the seven. V3 also used 65 SVDB training and 13 validation records. INCART contains 75 recordings from 32 people. NSTDB noise is derived from MIT-BIH and is not an independent patient cohort.

The V3 development set contained 131,178 beats from 98 records and 21 validation records. Record splits and detector selection were fixed before evaluation. Expert annotations provide training targets and evaluation references. They do not supply peak locations to runtime inference. Sampling at 125 Hz was simulated by resampling public recordings.

## Metrics

- Match automatic peaks to reference beats one-to-one within 100 ms in the historical evaluation.
- Strict accuracy counts missed references and extra detections as errors.
- Abnormal sensitivity includes missed abnormal beats in the denominator.
- Positive predictive value includes extra abnormal detections as false positives.
- Macro F1 averages the two class F1 scores. Matched-only type accuracy is a separate measure.

Historical streaming replay sends one-second chunks through the same receiver. Future context is only available after it arrives. Report decision latency separately from CPU processing time. The historical INCART streaming sample used the first 300 seconds of I01, I18, I38 and I57.

V5.5 evaluates PVC per beat and AF and rate in 30-second windows. Its 98 beat-training records are separate from the listed evaluation record IDs. MIT8 was used for threshold tuning and SVDB validation was previously used. AF training used 17 AFDB and 33 MIT training records; eight AFDB records were held out by record ID. The pooled EVAL includes reused historical datasets. Record separation alone does not prove patient separation across databases or eliminate overfitting.

## Blood pressure

V2 used UCI cuffless BP data split by source file where reliable person IDs were unavailable. Person-level independence cannot be established for that historical test.

V3/V4 used PulseDB VitalDB ECG, PPG and reference ABP. CalBased development separated 1,035 training and 258 validation people. V4 selected 20,679 windows, of which 19,600 were usable. Reference ABP is a training target and is not an uncalibrated inference input.

The CalFree subset contains 57,600 segments from 144 people. Ten fixed random segments per person yielded 1,440 selected windows and 1,365 common usable windows. The documented development and AAMI cohorts were identity-disjoint. The frozen models were not selected using CalFree labels.

Calibration experiments use published reference targets as simulated cuff readings and exclude reference windows from scoring. One, three and five references were compared on 645 common evaluation windows. Segment order does not establish clinical elapsed time.

Report MAE, RMSE, bias, standard deviation and the fraction within 5, 10 and 15 mmHg. MAE is not a percentage accuracy.

## Oxygen

SpO2 is a sensor-provided reading. Software checks validity and freshness. The project has no clinical evaluation of the oxygen sensor itself and does not automatically dispatch emergency services.
