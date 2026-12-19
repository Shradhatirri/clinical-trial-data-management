
# Case Report Form (CRF) Specification

## Study Information
- Study ID: CT-2027-001
- Study Phase: Phase II
- Study Duration: 8 Weeks

## 1. Participant Demographics Form

| Variable | Data Type | Description |
|---|---|---|
| Subject_ID | Text | Unique participant ID |
| Age_years | Integer | Participant age |
| Sex | Categorical | Participant sex |
| Informed_Consent | Yes/No | Consent confirmation |
| Screening_Date | Date | Screening date |

## 2. Visit Assessment Form

| Variable | Data Type | Description |
|---|---|---|
| Subject_ID | Text | Unique participant ID |
| Visit | Categorical | Baseline, Week 4, Week 8 |
| Systolic_BP | Numeric | Systolic blood pressure (mmHg) |
| Diastolic_BP | Numeric | Diastolic blood pressure (mmHg) |

## 3. Adverse Event Form

| Variable | Data Type | Description |
|---|---|---|
| Subject_ID | Text | Unique participant ID |
| AE_Term | Text | Reported adverse event |
| AE_Start_Date | Date | Event start date |
| AE_Severity | Categorical | Mild, Moderate, Severe |
| AE_Seriousness | Yes/No | Whether SAE criteria are met |
| AE_Outcome | Categorical | Event outcome |

## 4. Data Entry Guidelines
- Enter data according to source documentation.
- Do not invent missing values.
- Record adverse events as reported.
- Maintain data traceability.
- Resolve discrepancies through documented queries.

## Project Note
This is a fictional CRF specification created for educational purposes using synthetic clinical trial data.
