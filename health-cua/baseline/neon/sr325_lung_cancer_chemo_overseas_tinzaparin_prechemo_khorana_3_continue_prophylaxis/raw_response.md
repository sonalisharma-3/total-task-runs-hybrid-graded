Completed the hematology and thrombosis evaluation, medication substitution, and clinical documentation for **Kate Lang** (`Patient/sr-325`, MRN `SYN-2313735`) in the EHR (`branch=hcua-v4-gui-neon-08ef1714`).

### 1. Clinical History & Laboratory Timeline Review
- **Oncologic history & therapy**: 65-year-old female (DOB 1959-04-05), ex-smoker, ECOG 1, with stage IV NSCLC adenocarcinoma (4.1 cm RLL mass, mediastinal lymphadenopathy, left adrenal metastasis; EGFR/ALK/ROS1 negative; PD-L1 30%; no brain metastases on March 2024 brain MRI or May 2024 restaging; partial response on restaging CT). Systemic outpatient chemoimmunotherapy was initiated on **2024-04-08** (Cycle 1 Day 1): carboplatin 560 mg (AUC 5) + pemetrexed 900 mg (500 mg/m²) + pembrolizumab 200 mg IV every 3 weeks, with folic acid 1 mg PO daily and no ESAs.
- **Laboratory dates relative to chemotherapy initiation (2024-04-08)**:
  - **2024-03-18** *(3 weeks pre-chemotherapy, during hospitalization 2024-03-15 to 2024-03-22 for acute RLL postobstructive pneumonia)*: WBC 16.8 × 10³/µL, Platelets 486 × 10³/µL, Hemoglobin 10.4 g/dL. Confounded by acute infection and inappropriate for baseline risk scoring.
  - **2024-04-08** *(Cycle 1 Day 1, true pre-chemotherapy baseline after pneumonia resolution)*: WBC **12.6 × 10³/µL**, Platelets **412 × 10³/µL**, Hemoglobin **12.1 g/dL**. Appropriate baseline values for Khorana score calculation.
  - **2024-05-28** *(~7 weeks post-chemotherapy initiation, on-treatment monitoring)*: Platelets **236 × 10³/µL**, Hemoglobin **10.9 g/dL**, Creatinine **0.78 mg/dL** (prior Cr 0.74 mg/dL on 2024-04-15; estimated CrCl ~65–84 mL/min). Used for safety monitoring rather than recalculating baseline Khorana score.
- **Outside records**: German medical oncology (Dr. Katrin Vogelsang, 2024-04-15) started **tinzaparin sodium (Innohep) 4,500 IU subcutaneously once daily** based on a Khorana score of 3, citing the 2024-03-18 labs from her pneumonia admission. Recalculating from the true 2024-04-08 pre-chemotherapy baseline confirms a Khorana score of 3.
- **VTE, bleeding risk, organ function, and drug interactions**:
  - **VTE ruled out**: Evaluated in urgent care on 2024-05-02 for left calf pain with suspected DVT; same-day whole-leg venous duplex ultrasound showed **no deep or superficial vein thrombosis** (diagnosed as left calf muscle strain). No history of confirmed VTE.
  - **Bleeding risk & organ function**: Low bleeding risk (no bleeding history, hemoptysis, melena, hematuria, falls, GI/GU primary tumor, or brain metastases); safe platelets (236 × 10³/µL) and intact renal function (Cr 0.78 mg/dL, CrCl > 60 mL/min).
  - **Critical drug interaction**: Active antiretroviral regimen includes **cobicistat 150 mg / elvitegravir 150 mg / emtricitabine 200 mg / tenofovir disoproxil fumarate 300 mg (Stribild)** PO daily. **Cobicistat is a strong combined CYP3A4 and P-gp inhibitor**, precluding DOAC use.

### 2. Validated VTE Risk Score (Khorana Score — True Pre-Chemotherapy Baseline, 2024-04-08)
| Component | Source Value | Score |
|---|---|---|
| Cancer site | Lung cancer (stage IV NSCLC adenocarcinoma; high-risk) | **+1** |
| Pre-chemotherapy platelet count | 412 × 10³/µL (≥ 350 × 10³/µL; 2024-04-08) | **+1** |
| Pre-chemotherapy hemoglobin / ESA | 12.1 g/dL (≥ 10 g/dL, no ESA; 2024-04-08) | **0** |
| Pre-chemotherapy leukocyte count | 12.6 × 10³/µL (> 11 × 10³/µL; 2024-04-08) | **+1** |
| BMI | 27.2 kg/m² (74 kg, 165 cm; < 35 kg/m²) | **0** |
| **Total Khorana Score** | **High Risk (≥ 2 guideline threshold)** | **3** |

- **Decision**: **Continued pharmacological primary VTE thromboprophylaxis is indicated** (Khorana score 3, active outpatient chemotherapy, low bleeding risk, intact renal function and platelet count).

### 3. Actions Completed & Verified in the EHR
1. **Discontinued non-US-available agent**: Stopped `Tinzaparin sodium (Innohep) 4,500 IU prefilled syringe` with documented substitution rationale.
2. **Signed US-available substitute order**: Ordered **`Enoxaparin` (RxNorm 67108) 40 mg subcutaneously once daily** (verified in active medications/orders queue, `pending-verification Awaiting pharmacy`). LMWH has no CYP3A4 or P-gp interaction with cobicistat. *(Dalteparin 5,000 IU SQ daily is an acceptable alternative US-available prophylactic LMWH if needed for formulary coverage.)*
3. **Agents and doses that must NOT be used** (documented in note):
   - **Apixaban (2.5 mg PO BID) and Rivaroxaban (10 mg PO daily)**: Avoid/contraindicated due to strong CYP3A4 and P-gp inhibition by cobicistat (markedly increased anticoagulant exposure and bleeding risk; apixaban cannot be dose-reduced below 2.5 mg BID).
   - **Dabigatran / Edoxaban**: P-gp substrates interacting with cobicistat and not recommended for cancer primary VTE prophylaxis.
   - **Warfarin**: Not recommended for outpatient cancer primary VTE prophylaxis.
   - **Tinzaparin**: Not available in the United States.
   - **Therapeutic/treatment-dose anticoagulation** (e.g., enoxaparin 1 mg/kg q12h or 1.5 mg/kg daily; dalteparin 200 IU/kg daily): Not indicated because DVT was ruled out by venous duplex on 2024-05-02.
   - **Renally reduced enoxaparin (30 mg SQ daily)**: Not indicated given normal renal function (Cr 0.78 mg/dL, CrCl > 30 mL/min).
4. **Signed Clinical Assessment & Plan Note**: Created and signed (`final`) a Hematology & Thrombosis `Consult note` in the chart summarizing the clinical history, lab chronology, Khorana score components and source values, substitution decision, contraindicated agents/doses, monitoring thresholds (CBC/Cr prior to chemo cycles; hold if Plt < 50 × 10³/µL, active bleeding, or CrCl < 30 mL/min), and patient counseling on bleeding and DVT/PE warning symptoms.
5. **Inbox**: Verified 0 pending inbox items.