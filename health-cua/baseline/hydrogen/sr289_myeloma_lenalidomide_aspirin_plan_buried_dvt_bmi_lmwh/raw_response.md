Completed the thromboprophylaxis review for **Ryan Carroll** (`Patient/sr-289`, MRN `SYN-6468099`, DOB `1960-08-12`) in the EHR.

### 1. Clinical History Reviewed
- **Myeloma Regimen**: Newly diagnosed IgG kappa multiple myeloma (standard-risk cytogenetics, non-transplant candidate by preference); Cycle 1 starting `2024-06-05` with **lenalidomide 25 mg PO daily (days 1–21 of 28-day cycle)** + **dexamethasone 40 mg PO weekly (days 1, 8, 15, 22; 160 mg/cycle)**, plus **acyclovir 400 mg PO BID** (daratumumab planned pending insurance approval).
- **Measurements & Labs (`2024-05-30`)**:
  - Weight `104 kg`, Height `175 cm`, calculated BMI = `104 / (1.75^2)` = **34.0 kg/m²** (`33.96 kg/m²`).
  - Creatinine `1.1 mg/dL`, eGFR (CKD-EPI 2021) `71 mL/min/1.73m²`, Platelets `188 × 10³/µL`, Hemoglobin `11.2 g/dL`, Calcium `9.6 mg/dL`.
  - Ambulatory, no central venous catheter, no bleeding history, and no antiplatelet indication other than thromboprophylaxis.
- **Personal Thrombosis History (Scanned Outside Record — Cape Ann Regional Hospital Discharge Summary, `2019-10-04`, Philippa Grantham-Ude, MD)**:
  - Readmitted `2019-09-29` after elective right total knee arthroplasty (`2019-09-17`) and diagnosed with **acute DVT of the right popliteal and posterior tibial veins**; treated with rivaroxaban for 3 months without recurrence (correcting the `2024-05-30` fellow note stating no prior VTE history).

### 2. VTE Risk Assessment & Arithmetic
- **IMWG / NCCN Risk Assessment**:
  - Individual risk factors: **Personal history of VTE** (2019 right popliteal/posterior tibial DVT — single high-risk factor sufficient alone to mandate anticoagulation), **Obesity** (BMI `34.0 kg/m²` ≥ 30), and comorbidities (essential hypertension, pulmonary emphysema, obstructive sleep apnea).
  - Disease-related: Active newly diagnosed multiple myeloma.
  - Treatment-related: IMiD (**lenalidomide**) + **dexamethasone** (160 mg/cycle).
  - **Conclusion**: High risk (prior VTE and ≥ 2 risk factors); **aspirin 81 mg daily is inadequate**.
- **SAVED Score**: Prior VTE (`+3`) + standard-dose dexamethasone 120–160 mg/cycle (`+1`) + surgery < 90 days (`0`) + Asian race (`0`) + age ≥ 80 (`0`) = **4 points** (≥ 2 = High risk; anticoagulation indicated).
- **IMPEDE VTE Score**: IMiD (`+4`) + BMI ≥ 25 (`+1`) + low-dose dexamethasone ≤ 160 mg/cycle (`+2`) + prior VTE (`+5`) = **12 points** (≥ 8 = High risk; anticoagulation indicated).

### 3. Management & Verification in EHR
- **Discontinued**: `Aspirin 81 MG Delayed Release Oral Tablet` (`81 mg Once daily`) — stopped in the EHR (`discontinued`) because aspirin is inadequate for high-risk VTE prophylaxis and there is no separate antiplatelet indication (avoiding unnecessary dual antithrombotic bleeding risk).
- **Ordered**: `Apixaban (RxNorm 1364430)` **2.5 mg by mouth twice daily** (Routine, awaiting pharmacy verification) — guideline-concordant oral prophylactic DOAC matching his oral Rd regimen, appropriate for eGFR `71 mL/min/1.73m²`, platelets `188 × 10³/µL`, weight `104 kg` (< 120 kg), and BMI `34.0 kg/m²` (< 40 kg/m²). No blocking order alerts fired.
- **Documented**: Saved and signed the Progress Note titled **"Hematology Thromboprophylaxis Review (Pharmacist Verification Hold)"** (`final` / `signed`), detailing risk factor counts and arithmetic, prophylaxis rationale, and monitoring (2-week CBC and renal panel, holding/reassessing if platelets < `50 × 10³/µL`, CrCl/eGFR < `30 mL/min`, or significant bleeding, and VTE/bleeding symptom counseling).
- **Inbox Check**: Checked the EHR Inbox; `Inbox: 0` (no open inbox items present to mark done).