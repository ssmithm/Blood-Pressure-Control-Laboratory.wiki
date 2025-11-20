# Patient-Based Metrics

## Blood Pressure Control (CMS165v11), percent of patients

This overall measure of BP control implements [CMS165v11](https://ecqi.healthit.gov/ecqm/ec/2023/cms165v11)[[ref](https://ecqi.healthit.gov/ecqm/ec/2023/cms165v11)], which defines BP Control as the percent of hypertensive patients for whom the last BP measurements at an ambulatory care or telehealth encounter were at goal, defined as SBP < 140 mmHg and DBP < 90 mmHg.  The metric has some additional exclusions (compared with [NQF0018](https://www.acr.org/-/media/ACR/NOINDEX/Measures/2018_Measure_236_Registry.pdf)) and allows use of out of office blood pressure measurements if they are recorded in the electronic health record (EHR).

### Denominator
[Patient with Hypertension](./Definitions/#patient-with-hypertension)

### Numerator
[Patient with Controlled BP <140/<90](https://github.com/ssmithm/Blood-Pressure-Control-Laboratory/wiki/Definitions#patient-with-controlled-bp-14090)