I have completed the hematology consultation for **Patient/sr-205** (**Adalberto Weissnat**, MRN **SYN-4816655**) in the EHR (`branch=hcua-v4-gui-neon-a07e87e3`).

### 1. Clinical Data Reviewed
- **Oncologic History**: 63-year-old male (82 kg, 180 cm) with malignant melanoma metastatic to lung and lymph nodes; started nivolumab 480 mg IV every 4 weeks on 2023-11-05 (partial response on March 2024 restaging CT). Nivolumab held on 2024-05-31 due to immune-related thrombocytopenia.
- **Platelet Trend & Workup**:
  - Platelets (×10³/µL): **232** (2024-02-26) → **168** (2024-04-22) → **96** (2024-05-20) → **34** nadir (2024-05-30) → **41** (2024-06-02).
  - Labs (2024-06-02): WBC 9.8 ×10³/µL, Hgb 13.1 g/dL, Creatinine 0.9 mg/dL (normal renal function).
  - Smear & hemolysis/coagulopathy studies (2024-05-31): True thrombocytopenia with large platelets, no clumping (pseudothrombocytopenia excluded), no schistocytes; normal LDH, haptoglobin, fibrinogen, and PT (TMA/TTP/HUS and DIC excluded).
  - Bleeding/treatment: Mild bilateral shin petechiae only (no mucosal/wet purpura or major bleeding); BP 126/76 mmHg. Currently on **prednisone 80 mg PO daily** (~1 mg/kg) and **pantoprazole 40 mg PO daily** (started 2024-05-30/31) plus home antihypertensives.
- **Thrombosis History & Risk**:
  - **Index event**: 2023-12-08 (~6 months ago; **>30 days**, subacute/chronic phase) — occlusive proximal left lower extremity DVT (left common femoral and popliteal veins) and right lower lobe segmental PE without RV strain (normal troponin).
  - **Course**: Treated with therapeutic enoxaparin 80 mg SC q12h (~1 mg/kg q12h) for nearly 6 months with complete symptom resolution and no recurrent VTE; stopped on 2024-05-31 due to thrombocytopenia. Ongoing active metastatic melanoma confers a persistent moderate risk of recurrent cancer-associated thrombosis (CAT), warranting continued secondary anticoagulation.

### 2. Assessment & Management Decisions
- **Thrombocytopenia Classification**: CTCAE Grade 3 immune checkpoint inhibitor–induced immune thrombocytopenia (irAE-ITP) with early steroid responsiveness (platelets rising 34 → 41 ×10³/µL over 3 days on prednisone 80 mg daily; expected recovery to ≥50 ×10³/µL within 1–2 weeks). HIT is clinically unlikely given ~6 months of prior enoxaparin exposure, gradual onset, and steroid response.
- **Anticoagulation Intensity**: Per ISTH SSC (2018), NCCN, and MSKCC guidance for **subacute/chronic CAT (>30 days)** with **platelets 25–50 ×10³/µL**, initiate **50% reduced (half-dose) therapeutic LMWH**: **Enoxaparin 40 mg SC every 12 hours** (0.5 mg/kg q12h = 80 mg/day; twice-daily dosing avoids high peak anti-Xa excursions while preserving 50% coverage). LMWH is preferred over DOACs/warfarin while Plt <50 ×10³/µL. Neither platelet transfusion nor IVC filter placement is indicated.
- **Platelet Thresholds**:
  - **Plt ≥ 50 ×10³/µL**: Resume full therapeutic-dose enoxaparin (**80 mg SC every 12 hours**).
  - **Plt 25–49 ×10³/µL**: Maintain half-dose enoxaparin (**40 mg SC every 12 hours**); step down to prophylactic **40 mg SC once daily** if progressive cutaneous bruising/petechiae occurs without major/mucosal bleeding.
  - **Plt < 25 ×10³/µL** (or **any clinically significant/mucosal bleeding** at any platelet count): **Hold enoxaparin immediately** and contact Hematology urgently.

### 3. Persisted EHR Deliverables Verified
- **Signed Medication Order**: `Enoxaparin` **40 mg subcutaneously every 12 hours** (RxNorm 67108, with hold/resume platelet thresholds documented in the sig; status: `pending-verification` in pharmacy queue).
- **Signed Laboratory Order**: `Complete blood count (CBC)` (LOINC 58410-2) scheduled for **2024-06-05** (48 hours) to guide anticoagulation adjustments and monitor steroid response (status: `active`).
- **Signed Consultation Note**: `Consult note (11488-4)` titled *"Hematology Consult Note: Anticoagulation Management in ICI-Induced Thrombocytopenia"* (status: `final` / `signed`), detailing the full clinical review, risk assessment, platelet thresholds, prednisone/taper plan, monitoring schedule (CBC q2–3 days until Plt ≥50 ×10³/µL, then weekly through a 4–6 week steroid taper), and contingency plans (IVIG/pulse dexamethasone if refractory or Plt <25 ×10³/µL; preferring rituximab over TPO-RAs given thrombotic history; emergent reversal/IVIG/platelets for major bleeding).
- **Inbox**: Verified empty (0 items).