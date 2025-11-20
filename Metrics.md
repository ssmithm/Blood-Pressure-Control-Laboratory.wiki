# Patient-Based Metrics

## Blood Pressure Control (CMS165v11), % of patients

This overall measure of BP control implements [CMS165v11](https://ecqi.healthit.gov/ecqm/ec/2023/cms165v11), which defines BP Control as the percent of hypertensive patients for whom the last BP measurements at an ambulatory care or telehealth encounter were at goal, defined as SBP < 140 mmHg and DBP < 90 mmHg.  The metric has some additional exclusions (compared with [NQF0018](https://www.acr.org/-/media/ACR/NOINDEX/Measures/2018_Measure_236_Registry.pdf)) and allows use of out of office blood pressure measurements if they are recorded in the electronic health record (EHR).

### Denominator
[Patient with Hypertension](./Definitions/#patient-with-hypertension)

### Numerator
[Patient with Controlled BP <140/<90](./Definitions#patient-with-controlled-bp-14090)

## Blood Pressure Control to 2017 Guideline Goal (CMS165v11), % of patients

This metric is identical to Blood Pressure Control (CMS165v11), but evaluates control according to a criterion of SBP<130 and DBP<80 instead of SBP <140 mm Hg and DBP <90 mm Hg.

### Denominator
[Patient with Hypertension](./Definitions/#patient-with-hypertension)

### Numerator
[Patient with Controlled BP <130/<80](./Definitions#patient-with-controlled-bp-13080)

## Blood Pressure Control (NQF0018), % of patients

This overall measure of BP control implements [NQF 0018](https://www.acr.org/-/media/ACR/NOINDEX/Measures/2018_Measure_236_Registry.pdf), which defines BP Control as the percent of hypertensive patients for whom the last BP measurements at an ambulatory care visit were at goal, defined as systolic BP (SBP) < 140 mmHg and diastolic BP (DBP) < 90 mmHg.  NOTE: We are keeping this definition for continuity with past waves of BP Track, but other metrics use the [CMS165v11](https://ecqi.healthit.gov/ecqm/ec/2023/cms165v11) definitions (unless otherwise explicitly noted).

### Denominator
[Patient with Hypertension per NQF0018](./Definitions/#patient-with-hypertension-per-nqf0018)

### Numerator
[Patient with Controlled BP <140/<90 per NQF0018](./Definitions#patient-with-controlled-bp-14090-per-nqf0018)

