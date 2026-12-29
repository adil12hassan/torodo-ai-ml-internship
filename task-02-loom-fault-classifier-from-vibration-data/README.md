# Task 2: Loom Fault Classifier from Vibration Data

Teach a computer to tell, from vibrations, which fault a weaving machine (power loom) has.

## What I did

- Started from 224 vibration recordings with technician labels typed in 18 different spellings
- Cleaned every label to one of four faults: `normal` (134), `misalignment` (31), `bearing_wear` (30), `belt_slip` (23); dropped 6 unlabelled recordings and 2 missing files
- Computed three features per recording: RMS, peak, and peak/RMS (crest factor)
- Trained a `RandomForestClassifier` (scikit-learn) on 80% of the recordings, tested on the unseen 20%

## Result

- **Accuracy: 75%** on unseen recordings
- Misalignment was caught every time (6/6)
- The model mixes up **bearing_wear** and **belt_slip** with **normal** most often, which is the dangerous direction: a missed fault keeps running

Full notebook with outputs: [Task_2_Loom_Fault_Classifier.ipynb](Task_2_Loom_Fault_Classifier.ipynb)
Also on Google Colab: https://colab.research.google.com/drive/1qxU9KPRc5Y3-CKWf05E51Gx5-VEvgOZw?usp=sharing

Status: submitted 29 December 2026, pending review.
