I have completed the pre-therapy thromboprophylaxis review for **Patient SYN-6468099 (Ryan Carroll, Patient/sr-289)** in the EHR (`Branch: hcua-v4-gui-neon-16f182b1`) and verified all persisted orders and documentation.

### 1. Clinical Review Summary
- **Myeloma Regimen**: Newly diagnosed IgG kappa multiple myeloma (standard-risk cytogenetics, transplant-ineligible by preference) initiating **lenalidomide 25 mg PO daily (days 1–21 of each 28-day cycle)** + **dexamethasone 40 mg PO weekly (days 1, 8, 15, 22; 160 mg/28-day cycle)** starting 2024-06-05 (daratumumab planned later pending insurance approval), with acyclovir 400 mg PO BID.
- **Measurements & Labs (2024-05-30)**:
  - Height **175 cm**, Weight **104 kg** → **BMI = 33.96 kg/m² (34.0 kg/m²)** (Class I obesity).
  - Creatinine **1.1 mg/dL**, eGFR (CKD-EPI 2021) **71 mL/min/1.73m²**, Platelets **188 × 10³/µL**, Hemoglobin **11.2 g/dL**, Calcium **9.6 mg/dL**.
- **Personal Thrombosis History (Outside Scanned Record)**:
  - The scanned discharge summary from **Cape Ann Regional Hospital (2019-10-04)** documents an **acute deep vein thrombosis (DVT) of the right popliteal vein and posterior tibial vein** (proximal DVT) diagnosed on duplex ultrasound on 2019-09-29 following elective right total knee arthroplasty (2019-09-17), treated with rivaroxaban for 3 months without recurrence. This corrects the 2024-05-30 fellow note stating no prior VTE history.
- **Bleeding & Antiplatelet History**: No bleeding history; no independent cardiovascular/antiplatelet indication for aspirin; ambulatory; no central venous catheter; no ESA use; no recent surgery (<90 days) or fracture.

### 2. Validated Myeloma VTE Risk Assessment & Arithmetic
- **IMWG (Palumbo et al.) / NCCN Risk Factor Model**:
  - **Individual risk factors (2)**: Personal history of VTE (+1; 2019 right popliteal/posterior tibial DVT) + Obesity (+1; BMI 34.0 kg/m² ≥ 30 kg/m²).
  - **Disease-related risk factor**: Newly diagnosed active multiple myeloma.
  - **Treatment-related risk factor**: IMiD therapy (lenalidomide) + weekly dexamethasone 40 mg (160 mg/cycle).
  - **Result**: **≥ 2 individual risk factors** on IMiD therapy → **High VTE risk**; aspirin is **inadequate** and prophylactic anticoagulation is required.
- **IMPEDE VTE Score**:
  - IMiD (lenalidomide) **+4** + BMI ≥ 25 kg/m² (34.0) **+1** + Low-dose dexamethasone (≤ 160 mg/mo) **+2** + Prior VTE **+5** (all other items 0) = **12 points** → **High Risk (≥ 8; anticoagulation indicated for ≥ 4)**.
- **SAVED Score**:
  - Prior VTE **+3** + Standard-dose dexamethasone (160 mg/cycle) **+1** (age < 80, no surgery within 90 days, non-Asian = 0) = **4 points** → **High Risk (≥ 2; anticoagulation indicated)**.

### 3. Actions Completed & Verified in the EHR
1. **Ordered Prophylactic Anticoagulation**: Placed and signed **Apixaban 2.5 mg PO twice daily** (`RxNorm 1364430`, Routine, *for VTE prophylaxis during lenalidomide-based myeloma therapy*; now in pharmacy verification queue).
   - *Rationale*: NCCN/IMWG/ASCO/ISTH-supported prophylactic DOAC for high-risk IMiD-treated myeloma; oral regimen aligns with oral Rd therapy; appropriate at 104 kg / BMI 34.0 kg/m² (within ISTH ≤ 120 kg / BMI ≤ 40 kg/m² guidance); normal renal function (Cr 1.1 mg/dL, eGFR 71) and platelets (188 × 10³/µL).
   - *Order Alerts*: No EHR order alerts triggered upon signing.
2. **Discontinued Aspirin 81 mg Daily**: Stopped `Aspirin 81 MG Delayed Release Oral Tablet` with documented reason (inadequate prophylaxis for high-risk myeloma; transitioning to apixaban 2.5 mg PO BID; no independent antiplatelet indication, avoiding unnecessary dual antithrombotic bleeding risk).
3. **Signed Clinical Note**: Saved and signed (`final`) **"Hematology Attending Review: Pre-Therapy Myeloma Thromboprophylaxis Assessment"** documenting the outside DVT record, risk factor counts and score arithmetic (IMWG, IMPEDE VTE, SAVED), prophylaxis selection rationale, pharmacy hold resolution, and monitoring plan (CBC/renal panel in 2 weeks and pre-cycle, holding apixaban if platelets < 50 × 10³/µL, renal function surveillance, avoiding OTC NSAIDs/aspirin, and bleeding/VTE counseling).
4. **Inbox Check**: Verified the EHR inbox has 0 pending items.