
# Database Design – Data Dictionary

## Study ID
CT-2027-001

## 1. Participant Demographics

| Variable | Data Type | Required | Validation |
|---|---|---|---|
| Subject_ID | Text | Yes | Unique ID |
| Age_years | Integer | Yes | 18–65 |
| Sex | Categorical | Yes | Defined categories |
| Randomized_Group | Categorical | Yes | Active / Placebo |
| Informed_Consent | Boolean | Yes | Yes / No |
| Screening_Date | Date | Yes | Valid date |

## 2. Visit Data

| Variable | Data Type | Required | Validation |
|---|---|---|---|
| Subject_ID | Text | Yes | Must exist in participant table |
| Visit | Categorical | Yes | Baseline / Week 4 / Week 8 |
| Systolic_BP | Numeric | As applicable | Illustrative range: 70–220 mmHg |
| Diastolic_BP | Numeric | As applicable | Review against study specifications |

## 3. Adverse Events

| Variable | Data Type | Required | Validation |
|---|---|---|---|
| AE_ID | Text | Yes | Unique event ID |
| Subject_ID | Text | Yes | Valid participant |
| AE_Term | Text | Yes | Verbatim reported term |
| AE_Start_Date | Date | Yes | Valid date |
| AE_Severity | Categorical | Yes | Mild / Moderate / Severe |
| AE_Seriousness | Boolean | Yes | Yes / No |
| AE_Outcome | Categorical | Yes | Defined outcome values |

## 4. Data Integrity Rules
- Subject IDs must be unique in the participant table.
- Visit records must link to valid participant IDs.
- Missing values must not be replaced with estimates.
- Potential duplicate records must be investigated.
- Data corrections must follow an approved process with audit trail.

## Project Note
This is an educational database design using synthetic clinical trial data. Validation rules are illustrative and must be finalized against an approved protocol in a real study.
