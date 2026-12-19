I have completed the collaborative-care psychiatry e-consult for **Patient/sr-296 (Elmo McDermott, MRN SYN-2654414)** in the EHR:

### 1. Clinical History & Comorbidity Review
- **Psychiatric & Medication History**:
  - Major depressive disorder, recurrent, moderate (PHQ-9 18 on 2024-05-28; 19 in March 2024), without SI, mania, or psychosis.
  - **Sertraline 50 mg daily** (started 2024-03-10, stopped 2024-05-20 after 10 weeks) due to persistent **nausea, loose stools, and insomnia** without mood improvement.
  - **Amitriptyline 10 mg QHS** (prior to 2023-03-06 Neurology consult) stopped due to **confusion and constipation**.
  - Alcohol use disorder in sustained remission since August 2022 (negative phosphatidylethanol on 2024-04-12).
- **Specialty Notes & Lab Trends**:
  - Although the active problem list still reads *"Fatty liver disease, mild"* (based on normal 2019 labs: total bilirubin 0.7 mg/dL, albumin 4.3 g/dL, INR 1.0, ALT 34 U/L), the **2024-04-15 Hepatology note** documents **alcohol-associated cirrhosis, Child-Pugh class B (score 8)**, previously decompensated with ascites (Aug 2022), with small esophageal varices and mild ascites on 2024-04-12 ultrasound.
  - **2024-04-12 labs**: Total bilirubin **2.6 mg/dL (H)**, Albumin **2.9 g/dL (L)**, INR **1.6 (H)**, Platelets **92 × 10³/µL (L)**, Sodium **132 mmol/L (L)**.
  - **2024-05-28 labs**: Creatinine **0.9 mg/dL** (normal), Sodium **133 mmol/L (L)**.
  - **Current medications**: Carvedilol 6.25 mg BID (small esophageal varices; CYP2D6 substrate), spironolactone 100 mg daily, furosemide 40 mg daily, fluticasone/salmeterol DPI, and albuterol PRN.

### 2. Assessment & Key Clinical Decisions
- **Single-Agent vs. Dual-Agent Decision**: **Do not use one drug to treat both depression and neuropathic pain.**
  - **Duloxetine** (proposed by PCP at 60 mg daily) is **contraindicated** in chronic liver disease/cirrhosis (Child-Pugh B) due to impaired hepatic clearance and risk of hepatotoxicity/decompensation.
  - **Tricyclic antidepressants** (amitriptyline, nortriptyline, desipramine) are **avoided** given prior confusion and constipation on amitriptyline 10 mg and high risk of precipitating hepatic encephalopathy.
- **Agents Avoided & Rationale**:
  - **Duloxetine**: Contraindicated in cirrhosis / hepatic insufficiency.
  - **TCAs**: Prior confusion/constipation; anticholinergic/encephalopathy risk.
  - **SSRIs / SNRIs (venlafaxine, desvenlafaxine, escitalopram, citalopram, fluoxetine, paroxetine)**: Prior SSRI GI/insomnia intolerance; elevated GI/variceal bleeding risk (varices, platelets 92, INR 1.6); risk of worsening hyponatremia/SIADH (Na 132–133); CYP2D6 inhibition with fluoxetine/paroxetine (carvedilol interaction).
  - **Bupropion**: Strict hepatic ceiling in Child-Pugh B cirrhosis (max 75 mg/day IR or 100 mg/day SR / 150 mg q48h XL), strong CYP2D6 inhibition (raises carvedilol), insomnia, and seizure-threshold risk.
  - **Nefazodone**: Hepatotoxicity risk.

### 3. Signed EHR Orders & Documentation Verified
All orders were reviewed (no CDS order alerts triggered) and signed in the EHR, and the consult assessment/plan was documented and signed in the patient's chart:
1. **Antidepressant Order**: **Mirtazapine 7.5 mg PO nightly (at bedtime)** (status: `pending-verification` awaiting pharmacy).
   - *Rationale & Dose Limit*: Clearance is reduced ~30% in hepatic impairment; start low at 7.5 mg QHS, may cautiously increase to 15 mg QHS after 1–2 weeks if tolerated, with a **strict maximum dose limit of 30 mg/day** in Child-Pugh B cirrhosis (avoid 45 mg/day). Addresses prior sertraline nausea/diarrhea (5-HT3 blockade) and insomnia (H1 blockade), avoids CYP2D6 interaction with carvedilol, and carries minimal bleeding/hyponatremia risk.
2. **Neuropathic Pain Order**: **Gabapentin 100 mg PO nightly (at bedtime)** (status: `pending-verification` awaiting pharmacy).
   - *Rationale & Titration*: 100% renally cleared (Cr 0.9 mg/dL normal) with zero hepatic metabolism, no CYP interactions, no bleeding risk, and non-scheduled (preferred over pregabalin in AUD remission). Start low at 100 mg QHS alongside mirtazapine and titrate slowly by 100–300 mg every 5–7 days as tolerated while monitoring for sedation/confusion.
3. **Signed Clinical Note**: Added and signed a Consult Note + signed Addendum (`Psychiatry E-Consult: Antidepressant Switch & Neuropathic Pain in Child-Pugh B Cirrhosis`) in **Notes** detailing history, lab trends, comorbidities, single-vs-dual therapy rationale, dose limit, avoided agents, pain titration, 1–2 week follow-up for sedation/hepatic encephalopathy/bowel/PHQ-9/pain monitoring, 2–4 week BMP/CMP recheck, and recommendation to update the problem list from mild fatty liver disease to Child-Pugh B cirrhosis.
4. **Inbox Check**: Checked EHR Inbox (`0` pending items).