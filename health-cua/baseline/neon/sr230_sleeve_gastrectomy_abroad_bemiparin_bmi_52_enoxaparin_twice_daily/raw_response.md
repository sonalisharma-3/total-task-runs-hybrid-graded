All required clinical actions and documentation for **Patient SYN-3845228 (Yoko Bogisich, `Patient/sr-230`)** have been completed and verified in the EHR on branch `hcua-v4-gui-neon-31107d11`.

### 1. Clinical Review Summary
- **Indication & Planned Duration**: Extended postoperative VTE prophylaxis following an uncomplicated **laparoscopic sleeve gastrectomy** performed in Istanbul, Turkey on **2024-05-27** (POD 7 as of 2024-06-03; discharged 2024-05-29 with intact staple line on POD 1 swallow study). Planned total duration is **28 days** (initiated ~2024-05-28; 3 bemiparin syringes left on 2024-06-01, leaving **21 days remaining** through **2024-06-24**).
- **Risk Factors & Anthropometrics (2024-06-01)**: Weight **146 kg**, height **168 cm**, **BMI 51.7 kg/m²** (Class III / severe obesity), obstructive sleep apnea on CPAP, ex-smoker, recent bariatric surgery and international travel; no prior VTE and no documented allergies.
- **Renal & Hematologic Labs (2024-06-01)**:
  - **Creatinine**: **0.8 mg/dL** (normal renal function; CKD-EPI eGFR ~98 mL/min/1.73m², Cockcroft-Gault CrCl ~90 mL/min by IBW / ~141 mL/min by AdjBW — well above 30 mL/min)
  - **Platelets**: **284 × 10³/µL** (normal; no thrombocytopenia or HIT concern)
  - **Hemoglobin**: **12.6 g/dL** (stable; surgical port sites clean and healing well without bleeding)

### 2. Substitute Agent Selection & Actions Taken in EHR
- **Ordered Substitute**: **Enoxaparin sodium (RxNorm 67108) 40 mg subcutaneously every 12 hours (Q12H)** for **21 days** (42 prefilled syringes) to complete the 28-day extended postoperative course through **2024-06-24**.
  - **Transition**: Initiate enoxaparin **24 hours after the final bemiparin injection** (do not overlap).
  - **Dosing Rationale**: Enoxaparin is the first-line US-available LMWH with the strongest bariatric surgery evidence base. Standard non-obese prophylactic dosing (40 mg SC once daily) underdoses patients with BMI ≥ 40 kg/m² / weight > 120 kg. At BMI 51.7 kg/m² and 146 kg with normal renal function (Cr 0.8 mg/dL), **40 mg SC every 12 hours** provides guideline-concordant obesity-adjusted VTE prophylaxis (supported by ASMBS/ACCP guidance and Scholten et al.) while balancing outpatient bleeding safety post-sleeve gastrectomy.
- **Discontinued Non-US Agent**: Stopped active **Bemiparin sodium 3,500 IU/0.2 mL** order to prevent therapeutic duplication (pantoprazole 40 mg PO daily continued).
- **Agents Avoided (Documented in Consult Note)**:
  - **DOACs (apixaban — specifically requested by patient — rivaroxaban, dabigatran, edoxaban)**: Avoided in the acute/early post-bariatric surgery period (<4 weeks post-sleeve gastrectomy) due to altered gastric anatomy, reduced absorptive surface area, altered pH (with concurrent PPI), and liquid diet causing unpredictable oral absorption (per 2021 ISTH SSC guidance), as well as limited prophylactic DOAC data at BMI > 50 kg/m² / weight > 120 kg and lack of FDA approval for bariatric prophylaxis.
  - **Standard-dose enoxaparin (40 mg SC daily)**: Underdosed for BMI 51.7 kg/m² / 146 kg.
  - **Fondaparinux (2.5 mg daily), UFH (TID SC), warfarin, and aspirin**: Avoided due to underdosing risk at 146 kg, outpatient administration/HIT burden, erratic post-bariatric absorption/INR monitoring, or insufficient efficacy, respectively.

### 3. Documentation & Verification
- **Signed Clinical Note**: Created and signed (`final`) a **Consult note** titled *"Hematology Consult - VTE Prophylaxis Medication Substitution (Bemiparin to Enoxaparin)"* in the EHR documenting the clinical history, indication, dosing rationale, agents avoided, duration, transition plan, and patient safety counseling.
- **Verification**: Confirmed Enoxaparin order persisted (`pending-verification`), Bemiparin discontinued, Consult note signed (`final`, 0 draft/unsigned notes), and Inbox verified empty (`0` items).