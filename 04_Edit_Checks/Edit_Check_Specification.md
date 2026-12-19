
# Edit Check Specification

## Study ID
CT-2027-001

## Purpose
To identify missing, invalid, inconsistent and potentially duplicated clinical trial data.

## Edit Check Rules

| Check ID | Variable | Condition | Expected Action |
|---|---|---|---|
| EC-001 | Age_years | Age below 18 or above 65 | Flag for eligibility review |
| EC-002 | Systolic_BP | Value is missing | Flag missing data |
| EC-003 | Systolic_BP | Value below 70 or above 220 | Flag out-of-range value |
| EC-004 | Subject_ID + Visit | Potential duplicate assessment | Investigate duplicate |

## Identified Test Cases

| Subject ID | Visit | Issue | Check ID |
|---|---|---|---|
| SUBJ-005 | Screening | Age = 250 | EC-001 |
| SUBJ-007 | Week 4 | Systolic BP missing | EC-002 |
| SUBJ-012 | Week 8 | Systolic BP = 245 | EC-003 |

## Data Review Principles
- Do not automatically modify clinical data.
- Verify discrepancies against source documentation.
- Raise queries when clarification is required.
- Document all authorized corrections.
- Maintain audit trail.

## Project Note
All records and checks are synthetic and intended for educational demonstration.
