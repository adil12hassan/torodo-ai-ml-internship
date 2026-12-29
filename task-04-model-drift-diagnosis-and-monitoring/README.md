# Task 4: Model Drift Diagnosis and Monitoring

Why did a working model get worse over time?

- Hall B vibration RMS doubled in the week of 5 Oct 2026; accuracy collapsed from ~1.00 to 0.54
- Cause: logger firmware 2.3 changed the range, the gateway kept the old conversion, so amplitudes are reported at 2x the true value
- Built an OK / watch / alarm drift check; week 13 verdicts: Hall A alarm, Hall B alarm, Hall C watch

Notebook: [Task_4_Model_Drift_Diagnosis_and_Monitoring.ipynb](Task_4_Model_Drift_Diagnosis_and_Monitoring.ipynb)
