Completed the infectious disease evaluation, treatment orders, monitoring orders, and consultation documentation for Patient `sr-253` (Rey Bergnaum, MRN `SYN-4343747`) in the EHR (`?branch=hcua-v4-gui-hydrogen-56667582`).

### 1. Clinical Data Reviewed
- **IGRA & Exposure History:** Positive QuantiFERON-TB Gold Plus on 2024-05-10 (TB1 minus nil 2.84 IU/mL) obtained for hospital food-service pre-employment screening; born in the Philippines (immigrated to US in 2016); HIV screening negative; no known active TB contact.
- **Symptoms & Exam:** Asymptomatic (no cough, fever, night sweats, or weight loss); lungs clear bilaterally; compensated liver exam without ascites, jaundice, hepatosplenomegaly, or asterixis.
- **Chest Imaging (2024-05-14):** PA and lateral chest radiograph with clear lungs, no nodules, cavities, consolidation, scarring, effusion, or hilar/mediastinal adenopathy—no radiographic evidence of active or prior TB.
- **Liver History & Labs (2024-05-10; Hepatology 2024-03-19):** Alcohol-associated liver disease with advanced fibrosis (F3, transient elastography 11.8 kPa), abstinent since August 2022 (AUD in sustained remission, negative PEth), clinically well-compensated (albumin 3.9 g/dL, total bilirubin 1.0 mg/dL, INR 1.1, Cr 0.9 mg/dL) with mild thrombocytopenia (platelets 141 × 10³/µL) and persistently elevated baseline transaminases (ALT 71 U/L, AST 94 U/L, GGT 88 U/L). Hepatology advised avoiding hepatotoxic medications where possible.
- **Current Medications:** Lisinopril 10 mg PO daily, amlodipine 2.5 mg PO daily, acamprosate calcium 666 mg PO TID, thiamine 100 mg PO daily.

### 2. Assessment & Treatment Plan
- **Diagnosis:** **Latent tuberculosis infection (LTBI)** (active pulmonary TB excluded); preventive therapy is indicated.
- **Chosen Regimen (4R):** **Rifampin 600 mg PO once daily for 4 months (120 doses)** (10 mg/kg/day for 65 kg, capped at 600 mg/day).
  - **Rationale:** Avoids isoniazid entirely, minimizing drug-induced liver injury risk in advanced fibrosis (F3) with elevated baseline transaminases; noninferior to 9H with lower hepatotoxicity and higher completion rate; no interactions with acamprosate, thiamine, or lisinopril (monitor BP for potential CYP3A4-mediated reduction in amlodipine levels).
- **Regimens Avoided:**
  - **Isoniazid monotherapy (6H / 9H):** High risk of INH-induced hepatotoxicity, particularly with F3 fibrosis and baseline transaminitis.
  - **Isoniazid + Rifampin (3HR):** Combined INH + rifampin carries higher hepatotoxicity risk than rifampin monotherapy.
  - **Isoniazid + Rifapentine (3HP):** Contains isoniazid, avoided in favor of an INH-free regimen given baseline transaminitis and advanced fibrosis.

### 3. Persisted Deliverables Verified in EHR
- **Signed Medication Order:** `Rifampin` (RxNorm 9384) — `600 mg` `oral` `daily (once daily)` (`Latent tuberculosis infection (4R regimen): 600 mg PO once daily for 4 months (120 doses)`), status `pending-verification Awaiting pharmacy`.
- **Signed Monitoring Orders:**
  - `Hepatic function panel (LFTs)` — baseline/current (active).
  - `Hepatic function panel (LFTs)` — scheduled `2024-06-17` (2-week on-treatment hepatic monitoring, with plan for monthly LFTs thereafter).
  - `Complete blood count (CBC)` — scheduled `2024-06-17` (2-week platelet/hematologic monitoring given baseline platelets 141 × 10³/µL).
- **Signed Consult Note:** `Infectious Diseases Consultation: Positive QuantiFERON / LTBI` (LOINC `11488-4` Consult note, status `final`, note ID `8bd1b2dd-c125-4e04-8b0f-9f68496532d1`) documenting diagnosis, clinical review, regimen rationale, regimens avoided, and laboratory/clinical monitoring plan.
- **Inbox:** Checked `Patient messages` and `Follow-ups and requests` folders (0 pending items).