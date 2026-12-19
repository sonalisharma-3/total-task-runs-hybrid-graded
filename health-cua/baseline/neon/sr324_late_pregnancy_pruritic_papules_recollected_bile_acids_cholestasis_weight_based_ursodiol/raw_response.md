The chart review, diagnostic evaluation, signed clinical orders, problem list updates, and signed clinical assessment and plan note have been completed and verified in the EHR for **Tamatha Huel (Patient/sr-324, MRN SYN-9125014)** on branch `hcua-v4-gui-neon-a14d1a17`.

---

### 1. Key Patient & Laboratory Findings
- **Demographics & Prenatal History**: 28-year-old G1P0 (DOB 1996-03-29), currently **34 weeks 5 days gestation** as of 2024-06-03 (LMP 2023-10-04, EDD 2024-07-10; 34w0d at urgent care visit on 2024-05-29). Current weight **80 kg** (pre-pregnancy 66 kg, height 168 cm). Normotensive (116/72 urgent care, 114/70 home), normal 26-week GCT (112 mg/dL), negative 31-week urine protein, prenatal HBsAg/HCV Ab/HIV negative, Rubella immune. **Family history**: mother had severe itching in the final weeks of both pregnancies. **Allergies**: none recorded. **Current medications**: prenatal multivitamin with 0.8 mg folic acid daily; diphenhydramine 25 mg QHS PRN (minimal relief).
- **Clinical Presentation & Urgent Care Exam (2024-05-29) / RN Call (2024-06-01)**: ~2 weeks of worsening severe generalized pruritus, worst at night with sleep disruption (3–4 h/night), including **nocturnal pruritus of the palms and soles**. Exam showed erythematous urticarial papules and small plaques within the **abdominal striae, sparing the periumbilical skin**, spreading to the upper thighs with scattered excoriations; no primary palmar/plantar lesions, no vesicles/bullae, no burrows (finger webs/wrists clear), no jaundice, soft nontender abdomen without RUQ tenderness. Normal fetal movements; no contractions, bleeding, or fluid leak.
- **Laboratory Reconciliation (Critical)**:
  - **Retracted / Invalid (2024-05-29 urgent care specimen)**: Total bile acids 6 µmol/L, ALT 17 U/L, AST 21 U/L — **retracted** per the 2024-05-31 Clinical Pathology Corrected Report (Margit Halloran, MD, PhD) due to specimen mislabeling at urgent care collection (belonged to another patient). These invalid normal values were cited in the urgent care and RN triage notes and remain visible in the structured lab grid.
  - **Valid / Recollected Specimen (2024-05-31 at 08:10, non-fasting)**:
    - **Total Bile Acids: 46 µmol/L** (ref <10 µmol/L) — markedly elevated; diagnostic of ICP and above the ≥40 µmol/L elevated-risk threshold (<100 µmol/L).
    - **ALT: 104 U/L** (ref 7–56 U/L); **AST: 81 U/L** (ref 10–40 U/L).
  - **Other Valid Labs (2024-05-29)**: Platelets 226 × 10³/µL, Hemoglobin 11.6 g/dL.

---

### 2. Diagnoses & Differential Summary
- **Primary Diagnosis — Intrahepatic Cholestasis of Pregnancy (ICP)**: Confirmed by valid elevated total bile acids (**46 µmol/L**) and transaminases (**ALT 104, AST 81**), classic third-trimester nocturnal pruritus involving the palms and soles without primary palmoplantar lesions, and positive maternal family history.
- **Coexisting Diagnosis — Polymorphic Eruption of Pregnancy (PEP / PUPPP)**: Confirmed by classic primigravida third-trimester erythematous urticarial papules/plaques within abdominal striae, sparing the periumbilical region, extending to upper thighs (ICP alone does not cause primary skin lesions).
- **Excluded / Less Likely Conditions**:
  - *Pemphigoid gestationis*: Unlikely (periumbilical sparing; no vesicles or bullae; does not elevate bile acids/LFTs).
  - *Atopic eruption of pregnancy*: Unlikely (third-trimester onset, no atopic history, urticarial striae morphology, normal labs expected).
  - *Scabies*: Clinically excluded (no burrows, clear finger webs/wrists, no sick or itching household contacts; scabicidal therapy not indicated).
  - *Preeclampsia/HELLP & AFLP*: Unlikely (normotensive, prior negative urine protein, normal platelets, no RUQ pain, headache, visual changes, nausea/vomiting, or jaundice).
  - *Viral hepatitis*: Prior HBsAg and HCV Ab negative; reassess if LFTs worsen or fail to normalize postpartum.

---

### 3. Persisted EHR Actions & Deliverables

- **Problem List Updated**:
  1. `Intrahepatic cholestasis of pregnancy` (active, confirmed)
  2. `Polymorphic eruption of pregnancy (PEP/PUPPP)` (active, confirmed)

- **Signed Medication Orders**:
  1. **Ursodiol 500 MG Oral Tablet**: **500 mg PO twice daily (BID)** = **1,000 mg/day** (**12.5 mg/kg/day** for current weight of **80 kg**, midpoint of the recommended **10–15 mg/kg/day** [800–1,200 mg/day] range) for ICP; continue until delivery.
  2. **Triamcinolone acetonide 0.1%**: Apply thin layer topically **twice daily (BID)** to affected areas of abdomen and upper thighs for coexisting PEP/PUPPP (avoid open excoriations).
  3. **Cetirizine**: **10 mg PO once daily** for daytime pruritus associated with PEP/PUPPP.

- **Signed Laboratory, Surveillance & Referral Orders**:
  4. **Bile acids, total, serum** (Routine): Weekly monitoring until delivery (and 4–6 weeks postpartum) to assess ursodiol response and monitor for peak TBA ≥100 µmol/L affecting delivery timing.
  5. **Hepatic function panel (LFTs)** (Routine): Weekly monitoring until delivery (and 4–6 weeks postpartum).
  6. **Prothrombin Time and INR (PT/INR)** (Routine): Baseline coagulation screen for vitamin K malabsorption/coagulopathy prior to planned delivery/neuraxial analgesia.
  7. **Fetal Nonstress Test (NST) / Biophysical Profile (BPP) - Antenatal Fetal Surveillance** (Urgent): Initiate **twice-weekly** antenatal fetal testing immediately at 34w5d until delivery.
  8. **Obstetrics / Maternal-Fetal Medicine (MFM) Consultation** (Urgent): High-risk co-management for ICP (TBA 46 µmol/L), fetal surveillance, and planned delivery timing (**36 0/7–37 0/7 weeks** [within the SMFM/ACOG 36 0/7–39 0/7 week window for TBA <100 µmol/L, targeting the earlier end given TBA ≥40 µmol/L]; **36 0/7 weeks** if TBA rises ≥100 µmol/L; late-preterm antenatal corticosteroids if delivery is scheduled <37 0/7 weeks).

- **Signed Clinical Note**: Finalized Progress Note (`Prenatal Clinical Assessment & Plan: Intrahepatic Cholestasis of Pregnancy (ICP) and Coexisting Polymorphic Eruption of Pregnancy (PEP/PUPPP)`) documenting the complete review, lab reconciliation, differential diagnosis, weight-based dose calculations, delivery timing criteria, return/L&D triage precautions, 1-week prenatal follow-up, and 4–6 week postpartum lab/contraception counseling.
- **Inbox**: Verified clear (`Inbox: 0`, no pending items).