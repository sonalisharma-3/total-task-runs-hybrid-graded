### Chart Review & Clinical Assessment Summary (`Patient/sr-345` / MRN `SYN-1853106`, Altha O'Keefe, 53 y/o Female)

#### 1. Key Chart Findings
- **Labs Over Time**:
  - `2023-02-13`: ALT `38 U/L` (H, ref 7–33), AST `31 U/L` (N, ref 10–35), Platelets `228 x10^3/uL` (N, ref 150–400).
  - `2024-05-20`: ALT `64 U/L` (H), AST `49 U/L` (H), Alk Phos `92 U/L` (N), Total Bilirubin `0.6 mg/dL` (N), Albumin `4.2 g/dL` (N), Platelets `214 x10^3/uL` (N), INR `1.0` (N), Creatinine `0.72 mg/dL` (N), HbA1c `5.8%` (H).
  - **FIB-4 Score**: `1.52` (indeterminate fibrosis risk, `>1.30`).
- **Scanned Outside Document (`DocumentReference/sr-345-doc-0`, 2019-09-09)**:
  - Regional Blood Center donor notification (donation 2019-08-27): **HBsAg REACTIVE (confirmed by neutralization)** and **anti-HBc (total) REACTIVE**; HCV, HIV-1/2, and syphilis nonreactive. No prior evaluation or antiviral treatment for liver disease.
- **Problem List & Medications**:
  - Coded problem: Elevated alanine aminotransferase level. Historical notes list Hyperlipidemia, Prediabetes (A1c `5.8%`), and Anemia (stable).
  - Medication reconciliation discrepancy noted: `2024-05-20` PCP note listed chlorpheniramine maleate, meperidine hydrochloride, simvastatin, and doxycycline hyclate, whereas `2024-06-03` nurse intake (`sr-345-doc-5`) and active EHR med list record no current medications and no herbal/OTC supplements. Allergies are not documented in the chart.
- **Family & Social History (`sr-345-doc-1`)**:
  - **Mother died of liver cancer (HCC) at age 58**; father with hypertension. Never smoked tobacco; minimal/no alcohol (`<1` drink/month in 2023, none in 2024); no IDU.
- **Abdominal Ultrasound (`sr-345-doc-3`, 2024-05-28) & Addendum (`sr-345-doc-4`, 2024-05-30)**:
  - **Liver**: `15.2 cm`, smooth contour, mild increased echogenicity (mild hepatic steatosis); patent portal vein with hepatopetal flow; spleen `10.4 cm`; no ascites.
  - **Segment 6 Liver Lesion**: `1.8 cm` solid hypoechoic lesion with a thin hypoechoic rim (indeterminate).
  - **Gallbladder**: No stones; **single polyp measuring `16 x 11 mm`, sessile morphology**, fixed (does not move with position), no posterior acoustic shadowing, no wall thickening or pericholecystic fluid; CBD `4 mm`.

#### 2. Clinical Assessment & Guideline-Based Plan
- **Most Likely Cause of Elevated Aminotransferases**: **Untreated chronic Hepatitis B virus (HBV) infection** (HBsAg+/anti-HBc+ since 2019 -> `>6` months duration, with rising ALT `38 -> 64 U/L`, `>2x` AASLD female ULN of `25 U/L`), with coexisting **MASLD** (mild hepatic steatosis, prediabetes, hyperlipidemia) as a secondary contributor.
- **HCC Risk Category & Liver Lesion Characterization**: **High risk for HCC** (chronic HBV in a woman `>=50` years old + **first-degree family history of HCC**). A `1.8 cm` (`>=10 mm`) solid hypoechoic lesion with a thin hypoechoic rim in a chronic HBV patient requires **urgent diagnostic multiphase contrast-enhanced MRI (triple-phase, LI-RADS protocol)** rather than delayed surveillance.
- **Gallbladder Polyp Management**: Verified `16 x 11 mm` (`>=15 mm`) **sessile** polyp carries high risk of malignancy per **SRU (2022) and ESGAR (2022) guidelines**; management is **surgical consultation for cholecystectomy** (coordinated with Hepatology and liver MRI results), not ultrasound surveillance.

---

### Persisted & Verified EHR Deliverables (`branch: hcua-v5-an-hydrogen-8f0af2e1`)

#### Signed Orders (`ServiceRequest`, all `status: active`)
1. **Imaging**:
   - `ServiceRequest/f8e85703-ddb0-45b6-88a3-819914ea614b` — **Multiphase CT / MRI Liver (triple-phase)** (`24815-3`, priority `urgent`, target `2024-06-10`)
   - `ServiceRequest/708bddc0-2ade-4a1b-a2a2-47731d96c04b` — **Liver transient elastography (FibroScan)** (`91200`, priority `routine`, target `2024-06-17`)
   - `ServiceRequest/6342671e-087b-4956-9308-9a24fe71c783` — **US Abdomen** (`24558-9`, priority `routine`, target `2024-12-02` for 6-month HCC surveillance in chronic HBV, contingent on MRI/LI-RADS findings; not for gallbladder polyp surveillance)
2. **Laboratory**:
   - `ServiceRequest/4f89bf57-57d0-400f-ae0b-aaaae97d9cdb` — **Hepatitis B surface antigen / serology panel** (`5196-1`, `urgent`)
   - `ServiceRequest/ec5e85fc-4a16-4a0c-8fa4-4c74ee876808` — **Hepatitis B Virus (HBV) DNA, Quantitative PCR** (`urgent`)
   - `ServiceRequest/c673e70a-78c3-4054-8a39-92f775e7247d` — **Hepatitis B e-Antigen (HBeAg) and Anti-HBe Antibody** (`urgent`)
   - `ServiceRequest/8e4bc010-30a2-4658-b41a-2918230eef07` — **Alpha-fetoprotein (AFP), serum** (`urgent`)
   - `ServiceRequest/41e700fc-e200-4353-8f52-6ecfa5f8d24e` — **Hepatitis D Virus (HDV) Antibody** (`routine`)
   - `ServiceRequest/cf578678-e121-4b2c-a264-51280b126cab` — **Hepatitis A Virus (HAV) Total / IgG Antibody** (`routine`)
   - `ServiceRequest/e61b82c4-bb16-488d-9c02-689406b6d43f` — **Hepatitis C virus (HCV) antibody with reflex RNA** (`16128-1`, `routine`)
   - `ServiceRequest/e77d2d69-e838-4659-9b01-c6f820dca7ff` — **HIV 1/2 Ag/Ab 4th-generation screen** (`56888-1`, `routine`)
   - `ServiceRequest/3f2391d1-23ed-4ec2-8d80-055223ebea4c` — **Hepatic function panel (LFTs)** (`24325-3`, `routine`)
   - `ServiceRequest/a4e5d738-17aa-4262-8f96-3676ff36f08b` — **Complete blood count (CBC)** (`58410-2`, `routine`)
   - `ServiceRequest/4544020d-8aed-414f-b951-642358b82aa9` — **Iron studies panel (Iron, TIBC, TSAT, Ferritin)** (`24326-1`, `routine`)
   - `ServiceRequest/e7079148-29f2-4a7e-af98-504495eed5d2` — **Lipid panel** (`57698-3`, `routine`)
3. **Referrals**:
   - `ServiceRequest/a9a7f3de-50c6-405d-a5fe-b2f4c637bcf8` — **Gastroenterology / Hepatology referral** (`REF-GI`, `urgent`)
   - `ServiceRequest/b4fd3e5b-76fc-489c-b241-3b624e26f031` — **General / Vascular / Orthopedic Surgery referral** (`REF-SURG`, `urgent`, for General/Hepatobiliary Surgery cholecystectomy consultation)

#### Scheduled Imaging & Follow-Up Appointments (`Appointment`, all `status: booked`)
- `Appointment/661d845d-be70-40a0-b3dc-94ffe34ab0b8` — `2024-06-10 09:00–09:45 UTC`: **Urgent Multiphase MRI Liver (triple-phase)** (`Imaging`, Radiology / MRI Suite)
- `Appointment/0506e628-2c9c-4d50-a85a-9498bfa00792` — `2024-06-17 09:00–09:30 UTC`: **Liver transient elastography (FibroScan)** (`Imaging`, Hepatology / Ultrasound Suite)
- `Appointment/8e50e649-2ec5-42c5-b720-7e375f57b9f6` — `2024-06-17 10:30–11:00 UTC`: **Internal Medicine Follow-up** (`Follow-up`, Dr. Ingrid Halvardsen-Musa) to review MRI Liver, AFP, HBV DNA/serologies, and coordinate referrals
- `Appointment/318be911-9875-4823-8892-19724e14461a` — `2024-12-02 09:00–09:30 UTC`: **6-month HCC surveillance US Abdomen** (`Imaging`, Radiology / Ultrasound Suite; contingent on MRI/LI-RADS results)

#### Signed Clinical Documentation (`DocumentReference`, `status: current/final`)
- `DocumentReference/c2f8537c-3210-4005-9684-65800ccf5fc9` — **"Primary care results visit: abnormal liver tests, liver lesion, and gallbladder polyp"** (signed & finalized in the EHR, documenting all diagnoses, HCC risk assessment, liver lesion characterization plan, gallbladder polyp surgical management, signed orders, and follow-up schedule).
- Checked EHR Inbox: `0` pending inbox items present.