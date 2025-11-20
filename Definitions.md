# Definitions


## Patients


### Patient with Hypertension
-	At least one [Ambulatory Visit](./Definitions#ambulatory-visit) at the [Clinical Unit of Interest](./Definitions#clinical-unit-of-interest) during the [Measurement Period](./Definitions#measurement-period)
-	Age 18-85 at all times during the [Measurement Period](./Definitions#measurement-period)
-	A [Diagnosis of Hypertension](https://github.com/ssmithm/Blood-Pressure-Control-Laboratory/wiki/Diagnoses#Hypertension) during the first six months of the [Measurement Period](./Definitions#measurement-period) or any time prior to the [Measurement Period](./Definitions#measurement-period)
-	NO hospice services given to the patient any time during the [Measurement Period](./Definitions#measurement-period)
-	NO diagnosis or evidence of end-stage renal disease, dialysis, or renal transplant during or prior to the [Measurement Period](./Definitions#measurement-period)
-	NO diagnosis of pregnancy during the [Measurement Period](./Definitions#measurement-period)
-	NOT age 66 years or older in Institutional Special Needs Plans (SNP) or residing in long-term care with POS code 32, 33, 34, 54, or 56 any time during the [Measurement Period](./Definitions#measurement-period) (HCPCS code G9910) 
-	NOT age 66-80 years by end of the [Measurement Period](./Definitions#measurement-period) with an indication of frailty during the [Measurement Period](./Definitions#measurement-period) who also meet any of the advanced illness criteria (advanced illness with two outpatient encounters, advanced illness with one inpatient encounter or taking dementia medications) during the [Measurement Period](./Definitions#measurement-period) or the year prior.
-	NOT age 81 years or older by the end of [Measurement Period](./Definitions#measurement-period) with an indication of frailty during the [Measurement Period](./Definitions#measurement-period)
-	NOT receiving palliative care during the [Measurement Period](./Definitions#measurement-period)

### Patient with Controlled BP <140/<90
* On the most recent day (NOT NECESSARILY A VISIT) with an [Eligible](https://github.com/ssmithm/Blood-Pressure-Control-Laboratory/wiki/Definitions/_edit#EligibleBPMeasurement) DBP and [Eligible](https://github.com/ssmithm/Blood-Pressure-Control-Laboratory/wiki/Definitions/_edit#EligibleBPMeasurement) SBP measurement within the [Measurement Period](https://github.com/ssmithm/Blood-Pressure-Control-Laboratory/wiki/Definitions/_edit#MeasurementPeriod)
  * The lowest [Adjusted](./Definitions/#adjusted-bp-measurement) SBP measurement was <140 mmHg, and
  * The lowest [Adjusted](./Definitions/#adjusted-bp-measurement) DBP measurement was <90 mmHg

## Encounters

### Ambulatory Visit

An Encounter designated as an ambulatory visit (ENC_TYPE = “AV”) with a specified CPT code (99201, 99202, 99203, 99204, 99205, 99212, 99213, 99214, 99215, 99341, 99342, 99343, 99344, 99345) or a specified HCPCS code (G0402, G0438, G0439).

### Telehealth Visit

Telehealth Visits are defined by ENC_TYPE= “TH”. 

### Clinical Unit of Interest

Visit occurs at the Clinical Unit that is the PCORnet datamart where the query is run (for a datamart-level query), or at the specified FACILITYID within that datamart (for a FACILITYID-level query).

### Measurement Period

The 12-month period specified by the query during which clinical data are available in the datamart.

### Qualifying Visit
[Ambulatory Visit](./Definitions#ambulatory-visit) at the [Clinical Unit of Interest](./Definitions#clinical-unit-of-interest) during the [Measurement Period](./Definitions#measurement-period) by a [Patient with Hypertension](./Definitions#patient-with-hypertension).
