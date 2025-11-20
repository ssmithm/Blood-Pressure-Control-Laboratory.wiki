# Encounters

## Ambulatory Visit

An Encounter designated as an ambulatory visit (ENC_TYPE = “AV”) with a specified CPT code (99201, 99202, 99203, 99204, 99205, 99212, 99213, 99214, 99215, 99341, 99342, 99343, 99344, 99345) or a specified HCPCS code (G0402, G0438, G0439).

## Telehealth Visit

Telehealth Visits are defined by ENC_TYPE= “TH”. 

## Clinical Unit of Interest

Visit occurs at the Clinical Unit that is the PCORnet datamart where the query is run (for a datamart-level query), or at the specified FACILITYID within that datamart (for a FACILITYID-level query).

## Measurement Period

The 12-month period specified by the query during which clinical data are available in the datamart.

## Qualifying Visit

[Ambulatory Visit](https://github.com/ssmithm/Blood-Pressure-Control-Laboratory/wiki/Encounters#ambulatory-visit) at the [Clinical Unit of Interest](https://github.com/ssmithm/Blood-Pressure-Control-Laboratory/wiki/Encounters#clinical-unit-of-interest) during the [Measurement Period](https://github.com/ssmithm/Blood-Pressure-Control-Laboratory/wiki/Encounters#measurement-period) by a [Patient with Hypertension](https://github.com/ssmithm/Blood-Pressure-Control-Laboratory/wiki/Definitions#patient-with-hypertension).