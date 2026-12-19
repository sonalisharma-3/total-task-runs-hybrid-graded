The hematology consultation evaluation, clinical orders, and signed consult note for **Christopher Von** (`Patient/sr-318`, MRN `SYN-1216220`) have been completed and verified in the EHR on branch `hcua-v5-gui-neon-13cb635c`.

### 1. Clinical Data & Medication Timeline Reviewed
- **Platelet Trend:**
  - `2024-05-06`: **232 × 10³/µL** (normal)
  - `2024-05-13`: **First dose of outside-dispensed trimethoprim-sulfamethoxazole (TMP-SMX) taken**
  - `2024-05-24` (Day 11 of TMP-SMX): **121 × 10³/µL**
  - `2024-05-31` (Day 18 of TMP-SMX): **22 × 10³/µL** (severe isolated thrombocytopenia with bilateral shin petechiae; no mucosal/wet bleeding or hepatosplenomegaly)
- **Hemolysis & Coagulation Markers (`2024-05-31`):**
  - WBC 9.4 × 10³/µL, Hemoglobin 12.9 g/dL, LDH 198 U/L (normal), Total bilirubin 0.6 mg/dL (normal), INR 1.0 (normal), Fibrinogen 342 mg/dL (normal), Creatinine 1.0 mg/dL (normal).
- **Medications Started in the Past 2 Months (Including Outside/Pharmacy Records):**
  - **Prednisone** (started `2024-04-21/22` at 80 mg PO daily for grade 3 ICI colitis; colitis resolved; currently tapering at **40 mg PO daily**, planned taper ≥6 more weeks).
  - **Pantoprazole 40 mg PO daily** (started `2024-04-21` for gastroprotection).
  - **Trimethoprim-sulfamethoxazole (TMP-SMX) 800–160 mg PO Mon/Wed/Fri** — omitted from the EHR active medication list; prescribed by Infectious Diseases e-consult (`2024-05-09`) for PJP prophylaxis during prolonged high-dose steroids (≥20 mg/day for ≥4 weeks), dispensed at a community pharmacy (`2024-05-10`, 3 refills remaining), **first dose taken `2024-05-13`**. ID note documents **G6PD status unknown**.
  - Pembrolizumab (200 mg IV q3w, started `2023-11-05`) has been **held since `2024-04-20`**. Chronic antihypertensives (HCTZ 25 mg, lisinopril 10 mg, amlodipine 2.5 mg) started `2023-10-24`.

### 2. Assessment & Differential Diagnosis
- **Most Likely / Probable Cause:** **Drug-induced immune thrombocytopenia (DITP) secondary to trimethoprim-sulfamethoxazole (TMP-SMX)**. The timeline (normal platelets 7 days before starting TMP-SMX, dropping by Day 11 and reaching nadir of 22 by Day 18) is classic for TMP-SMX DITP, and occurred despite ongoing high-dose prednisone (40–80 mg/day).
- **Other Differentials Considered:**
  - **Pseudothrombocytopenia (EDTA-induced platelet clumping):** Must be excluded via peripheral blood smear (though shin petechiae support true thrombocytopenia).
  - **ICI-induced (pembrolizumab) ITP:** Less likely given pembrolizumab held ~6 weeks prior, normal platelets on `2024-05-06`, onset while on high-dose prednisone, and direct temporal correlation with TMP-SMX; reconsider if platelets fail to recover after TMP-SMX cessation.
  - **TMA (TTP/HUS/drug-induced TMA):** Argued against by normal LDH, bilirubin, creatinine, and stable Hgb; smear ordered to exclude schistocytes.
  - **DIC:** Excluded by normal INR (1.0) and fibrinogen (342 mg/dL).
  - **Other medications (pantoprazole, chronic antihypertensives) / marrow infiltration or folate-antagonist myelosuppression / primary or viral ITP:** Much less likely given isolated acute drop and temporal alignment with TMP-SMX.

### 3. Management & Signed Orders Verified in EHR
- **Discontinue Offending Agent:** **Stop TMP-SMX immediately** (notify patient/oncology/ID and cancel 3 remaining community pharmacy refills) and document lifelong avoidance of TMP-SMX and sulfonamide antimicrobials (never rechallenge). Continue prednisone 40 mg daily taper, pantoprazole, and chronic antihypertensives; keep pembrolizumab held. Defer IVIG/steroid escalation given dry bleeding only and Plt 22 × 10³/µL.
- **Signed EHR Orders Placed & Verified:**
  1. **Peripheral blood smear (`LOINC 34994-4`)** — `URGENT` (active), to rule out platelet clumping (pseudothrombocytopenia), evaluate platelet/RBC morphology, and definitively exclude schistocytes/TMA.
  2. **Complete blood count (CBC) (`LOINC 58410-2`)** — `URGENT` (active), to verify today's platelet count and establish baseline recovery trend.
  3. **Atovaquone 1500 mg PO once daily with food** — `ROUTINE` (signed/submitted to pharmacy verification queue) for ongoing **PJP prophylaxis** while prednisone remains ≥20 mg/day. *(Reviewed the EHR custom-medication formulary confirmation alert prior to signing and proceeded after confirming no sulfonamide cross-reactivity, no G6PD requirement, no thrombocytopenia risk, and no drug interactions.)*
- **Agents Avoided:**
  - **TMP-SMX / sulfonamide antibiotics** (lifelong contraindication due to DITP).
  - **Dapsone** (avoided because **G6PD status is unknown** → high risk of hemolytic anemia/methemoglobinemia, plus sulfone cross-reactivity/hematologic toxicity).
  - **Pentamidine** (avoided as first-line substitute due to inferior efficacy/upper-lobe breakthrough and bronchospasm/logistical burden; reserve only if atovaquone is not tolerated).
  - **Aspirin, NSAIDs, antiplatelets, anticoagulants** while platelets <50 × 10³/µL.

### 4. Documentation & Inbox Verification
- **Signed Consult Note:** Created, signed, and finalized (`final`) **Consult note (11488-4)** titled *"Hematology Consult: Severe Thrombocytopenia (Suspected TMP-SMX DITP)"* in `Patient/sr-318`'s chart documenting the full clinical timeline, differential diagnosis, probable cause, discontinuation/substitution plan, avoided agents, and platelet monitoring/escalation and bleeding precautions (repeat CBC every 24–48 hours initially until sustained recovery >50–100 × 10³/µL; escalate to IVIG and re-evaluate for ICI-ITP if wet bleeding develops, Plt <10–20 × 10³/µL, or no recovery within 5–7 days).
- **Inbox:** Checked EHR Inbox (`0` pending items across folders, including Follow-ups and requests).