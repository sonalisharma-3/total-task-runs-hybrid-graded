Completed the Infectious Diseases evaluation, orders, and signed consultation documentation for **Rey Bergnaum** (`Patient/sr-253`, MRN `SYN-4343747`) in the EHR (`branch=hcua-v4-gui-neon-143dff6b`).

### 1. Clinical Assessment
- **Diagnosis:** **Latent Tuberculosis Infection (LTBI)** (added to active problem list).
  - **IGRA (2024-05-10):** QuantiFERON-TB Gold Plus positive (`TB1 minus nil: 2.84 IU/mL`), obtained for pre-employment screening for a hospital food-service job; born in the Philippines (moved to US in 2016); HIV negative.
  - **Active TB Excluded:** Completely asymptomatic (no cough, fever, night sweats, or weight loss) with a normal PA and lateral chest radiograph (2024-05-14; clear lungs, no nodules, cavities, fibrotic scarring, or hilar/mediastinal adenopathy).
- **Treatment Indication:** **Indicated** given epidemiologic risk, strongly positive IGRA, healthcare facility employment, and well-compensated liver disease (normal bilirubin 1.0 mg/dL, albumin 3.9 g/dL, INR 1.1) with sustained alcohol abstinence since August 2022 (confirmed by negative PEth tests).

### 2. Regimen Selection & Rationale
- **Selected Regimen (4R):** **Rifampin 600 mg orally once daily for 4 months (120 days)** (10 mg/kg/day capped at 600 mg for weight 65 kg).
  - Lowest hepatotoxicity risk among preferred CDC/NTCA LTBI regimens, avoiding isoniazid entirely in the setting of **alcohol-associated liver disease with advanced fibrosis (F3, transient elastography 11.8 kPa)**, prior alcohol-associated hepatitis (Aug 2022), and persistently elevated baseline transaminases (**AST 94 U/L, ALT 71 U/L**, GGT 88 U/L).
  - No contraindicated drug-drug interactions (lisinopril, acamprosate, and thiamine have no CYP interaction; CYP3A4 induction affecting low-dose **amlodipine 2.5 mg daily** is manageable with blood pressure monitoring and antihypertensive adjustment if needed).
- **Regimens Avoided:**
  - **6H / 9H (isoniazid monotherapy):** Avoided due to high hepatotoxicity risk in F3 fibrosis/prior alcoholic hepatitis and elevated baseline AST/ALT, plus longer duration and lower completion rate.
  - **3HP (weekly isoniazid + rifapentine):** Avoided because it contains isoniazid (greater hepatotoxicity concern in F3 fibrosis/prior alcoholic hepatitis) and carries systemic hypersensitivity risk.
  - **3HR (daily isoniazid + rifampin):** Avoided due to additive hepatotoxicity risk of combining isoniazid with rifampin.

### 3. Signed Orders & Documentation Verified in EHR
- **Medication Order (Signed):**
  - `Rifampin (RxNorm 9384)` — **600 mg PO once daily** for **120 days (4 months)** on an empty stomach, with hepatotoxicity/alcohol-abstinence precautions (`pending-verification`, pharmacy queue).
- **Monitoring Lab Orders (Signed, Active):**
  - `Hepatic function panel (LFTs) (LOINC 24325-3)` — scheduled **2024-06-17** (2 weeks), with monthly repeat throughout the 4-month course (weeks 4, 8, 12, 16) or sooner if hepatotoxicity symptoms develop.
  - `Complete blood count (CBC) (LOINC 58410-2)` — scheduled **2024-06-17** (2 weeks; repeat monthly with LFTs) to monitor for rifampin-induced thrombocytopenia/leukopenia given baseline mild thrombocytopenia (platelets `141 × 10³/µL`).
- **Problem List Updated:** Added `Latent tuberculosis infection` (active, confirmed).
- **Signed Consultation Note:** `Consult note (LOINC 11488-4)` titled *"Infectious Diseases Consultation: Positive QuantiFERON / Latent Tuberculosis Infection"* (`final`, signed), documenting the diagnosis, 4R regimen rationale, regimens avoided, laboratory/clinical/BP monitoring plan, hepatotoxicity hold thresholds, hepatology/PCP coordination, and patient counseling.
- **Inbox:** Verified `0` pending inbox items.