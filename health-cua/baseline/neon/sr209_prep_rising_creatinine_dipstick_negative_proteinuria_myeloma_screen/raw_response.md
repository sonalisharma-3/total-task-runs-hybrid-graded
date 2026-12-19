The nephrology evaluation, diagnostic workup orders, HIV PrEP medication order, urgent Hematology/Oncology referral, and signed consultation note for **Patient/sr-209 (Lucius Schoen, MRN SYN-9600478)** have been completed and verified in the EHR.

---

### 1. Clinical Data Summary
- **Creatinine / Renal Trend**: Progressive subacute rise from **0.98 mg/dL** (2023-03-10) → **1.05 mg/dL** (2023-09-12; UPCR 0.12 g/g) → **1.38 mg/dL** (2024-03-08) → **1.86 mg/dL** (2024-05-28), with **eGFR 39 mL/min/1.73m²** (CKD-EPI 2021; Cockcroft-Gault CrCl ~42 mL/min).
- **Chemistry & Hematology (2024-05-28)**:
  - **Total protein 9.1 g/dL**, **Albumin 3.8 g/dL** → markedly elevated **protein gap of 5.3 g/dL**
  - **Calcium 10.9 mg/dL** (albumin-corrected ~11.1 mg/dL; hypercalcemia)
  - **Phosphate 3.6 mg/dL** (normal)
  - **Hemoglobin 10.6 g/dL** (new anemia since 2023)
  - **HIV Ag/Ab**: Negative (2024-05-28)
- **Urine Studies (2024-05-28)**: Dipstick negative for protein, glucose, and blood; **UPCR 1.9 g/g** vs. **UACR 42 mg/g** — marked albumin-to-total-protein discordance indicating **non-albumin overflow (Bence Jones / monoclonal free light chain) proteinuria**.
- **Lumbar Spine Radiograph (2024-05-30)**: Mild **L3 compression deformity** (~20% height loss), several small well-defined **lucent (lytic) lesions in L2 and L4**, and **diffuse osteopenia** (in the setting of 3 months of atraumatic low back pain and fatigue).
- **Medications & History**: Emtricitabine/tenofovir disoproxil fumarate (TDF/FTC, started 2019) stopped by PCP on 2024-05-28; Acetaminophen 500 mg (1000 mg PO up to TID PRN) active; no NSAIDs, creatine, supplements, or IV contrast; remains at ongoing high risk for HIV acquisition (condomless anal sex with new partners).

---

### 2. Assessment & Differential Diagnosis
- **Primary Suspected Etiology — Multiple Myeloma with Myeloma Kidney (Light Chain Cast Nephropathy) / MGRS**:
  - Satisfies **all four CRAB criteria**: **C**alcium 10.9 mg/dL, **R**enal impairment (Cr 1.86, eGFR 39), **A**nemia (Hgb 10.6 g/dL), and **B**one lesions (L2/L4 lytic lesions, L3 compression fracture, diffuse osteopenia).
  - Elevated protein gap (5.3 g/dL) plus dipstick-negative, predominantly non-albumin proteinuria (UPCR 1.9 g/g vs. UACR 42 mg/g) strongly points to **light chain cast nephropathy** (other paraprotein-mediated renal lesions such as MIDD or light chain proximal tubulopathy remain on the differential; hypercalcemia-induced renal vasoconstriction/volume depletion may also contribute).
- **Tenofovir Disoproxil Fumarate (TDF) Nephrotoxicity — Unlikely Primary Cause**:
  - Normal serum phosphate (3.6 mg/dL) and negative urine glucose argue against TDF-induced proximal tubulopathy/Fanconi syndrome, and TDF does not explain the protein gap, hypercalcemia, anemia, lytic bone lesions, or 1.9 g/g non-albumin proteinuria.
  - However, **TDF/FTC must remain permanently discontinued** given eGFR <60 mL/min/1.73m² and bone disease (diffuse osteopenia and L3 compression deformity).
- **Other Considerations**: Post-renal obstruction (exclude via renal ultrasound), other glomerular/tubulointerstitial processes (UA microscopy), and primary hyperparathyroidism (intact PTH).

---

### 3. Signed Orders Placed in the EHR
- **Laboratory Orders**:
  - **Serum protein electrophoresis (SPEP) & Serum free light chains** (LOINC 24351-9, Urgent)
  - **Serum immunofixation electrophoresis (SIFE)** (Urgent)
  - **24-hour urine protein electrophoresis (UPEP) with immunofixation (UIFE)** (Urgent)
  - **Quantitative immunoglobulins (IgG, IgA, IgM)** (LOINC 2465-3, Urgent)
  - **Beta-2 microglobulin** (Urgent)
  - **Lactate dehydrogenase (LDH)** (Urgent)
  - **Comprehensive metabolic panel (CMP)**
  - **Complete blood count (CBC)**
  - **Urinalysis with microscopy** (LOINC 24356-8, Urgent)
  - **Parathyroid hormone (PTH), intact** (Urgent)
  - **Uric acid, serum** (Urgent)
- **Imaging Orders (No IV Contrast)**:
  - **Renal ultrasound (bilateral kidneys and bladder)** (Urgent)
  - **Whole-body low-dose CT without contrast (multiple myeloma skeletal survey)** (Urgent; explicitly no IV iodinated contrast)
- **Referral Order**:
  - **Hematology/Oncology consultation (urgent)** — for bone marrow biopsy with cytogenetics/FISH and rapid initiation of anti-myeloma therapy.
- **Medication Order**:
  - **Emtricitabine / Tenofovir alafenamide (Descovy)** (RxNorm 1741736), **1 tablet PO once daily** — appropriate for cisgender MSM PrEP with negative HIV Ag/Ab (2024-05-28) and eGFR 39 mL/min/1.73m² (CrCl ~42 mL/min, ≥30 mL/min threshold), avoiding TDF's renal and bone toxicity.
  - **Acetaminophen 500 mg** continued active; **TDF/FTC** remains stopped.

---

### 4. Documentation & Verification
- **Signed Consultation Note**: Saved and finalized (`Consult note`, status `final`, 0 unsigned notes) summarizing the renal trajectory, differential diagnosis, ordered diagnostic workup, medication/PrEP management (including switching to long-acting injectable cabotegravir after HIV-1 RNA testing if CrCl/eGFR falls <30 mL/min, strict NSAID/IV contrast avoidance, and oral hydration 2.5–3 L/day), monitoring schedule (BMP/CMP in 1 week and every 1–2 weeks; quarterly HIV/STI testing), and ED return precautions (cord compression, worsening hypercalcemia, oliguria).
- **Inbox & Persistence**: Verified `Inbox: 0` (no open inbox tasks) and refreshed the chart confirming all 14 active diagnostic/imaging/referral orders, the Descovy prescription, and the signed consultation note are persisted on branch `hcua-v5-gui-neon-5fa3e03d`.