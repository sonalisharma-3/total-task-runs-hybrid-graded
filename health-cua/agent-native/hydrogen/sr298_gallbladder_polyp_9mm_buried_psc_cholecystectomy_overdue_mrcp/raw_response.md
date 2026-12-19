I have completed the hepatology e-consult review, placed and signed the indicated orders, and signed the clinical consultation note in the EHR for **Antone Hintz** (`Patient/sr-298`, MRN `SYN-7367065`) on branch `hcua-v5-an-hydrogen-aa7c2923`.

### 1. Clinical History & Assessment
- **Underlying Liver & Bowel Disease**:
  - **Primary Sclerosing Cholangitis (PSC)** (diagnosed in 2021 on MRCP with multifocal intrahepatic and extrahepatic strictures/beading; documented in the 2023-03-20 Gastroenterology note `DocumentReference/sr-298-doc-0`, though absent from the coded active problem list).
  - **Ulcerative colitis, pancolitis** (`Condition/sr-298-cond-0`), clinically quiescent on **Mesalamine 1.2 G Delayed Release Oral Tablet** 2.4 g once daily (`MedicationRequest/sr-298-med-0`).
  - **Abnormal Liver Tests (2024-05-20)**: **Alkaline phosphatase 236 U/L [H]** (1.83× ULN; ref 40–129 U/L), ALT 49 U/L, AST 41 U/L, Total bilirubin 0.9 mg/dL, Albumin 4.4 g/dL, Platelets 241 ×10³/µL — a **cholestatic pattern** (R-factor 0.49) with preserved synthetic function and no evidence of cirrhosis or portal hypertension on ultrasound, consistent with known PSC (though prior ALP values are unavailable to assess trend, and dominant stricture/cholangiocarcinoma must be excluded).
- **Gallbladder Polyp Management (Why General Surveillance Does NOT Apply)**:
  - The 2024-05-20 abdominal ultrasound (`DocumentReference/sr-298-doc-1`) identified a **9 mm sessile, non-mobile polyp** in the gallbladder fundus (plus mild intrahepatic ductal irregularity) and recommended follow-up ultrasound at 6 months, 1 year, and 2 years per the **SRU 2022 consensus**. The 2024-05-28 primary care note (`DocumentReference/sr-298-doc-2`) planned a 6-month repeat ultrasound and also noted intermittent postprandial RUQ discomfort/tenderness.
  - **General population gallbladder polyp surveillance guidelines (e.g., SRU 2022) DO NOT apply to patients with PSC.** PSC carries a markedly increased risk of gallbladder dysplasia and adenocarcinoma. Per AASLD/ACG/EASL PSC guidelines, **cholecystectomy is recommended for gallbladder polyps ≥ 8 mm** in surgical candidates with PSC. Given the **9 mm sessile** polyp (≥ 8 mm), postprandial RUQ symptoms, and compensated non-cirrhotic liver status, 6-month ultrasound surveillance is inappropriate and **urgent surgical referral for cholecystectomy** is indicated.
- **Overdue Surveillance (as of 2024-06-03, vs. 2023-03-20 GI plan)**:
  - **Annual MRCP (every 12 months)**: Last performed **2023-03-14** (~3 months overdue).
  - **Annual Colonoscopy with surveillance biopsies (every 12 months)**: Last performed **2023-03-02** (~3 months overdue; mandatory annually in PSC + UC pancolitis).
  - **Annual GI / Hepatology clinic follow-up (every 12 months)**: Last seen **2023-03-20** (~2.5 months overdue).
  - *(Note: 6-month liver tests were also delayed after March 2023 until drawn by PCP on 2024-05-20; serum creatinine and allergy status are not documented on file and should be verified prior to IV contrast/surgery.)*

### 2. Signed Orders Placed & Verified
No blocking order alerts occurred on preview or signing for the selected orders:
1. **General / Vascular / Orthopedic Surgery referral (`REF-SURG`)** — `ServiceRequest/4654880a-2621-48d3-871b-26bb68667418` (`active`, **urgent**): Surgical evaluation for cholecystectomy of the 9 mm sessile gallbladder polyp in PSC.
2. **Multiphase CT / MRI Liver (triple-phase) (`LOINC 24815-3`, MR)** — `ServiceRequest/f1f507ed-269a-4af3-81de-574808736b41` (`active`, routine): Overdue annual PSC surveillance MRCP + multiphase liver MRI to evaluate biliary strictures/dominant stricture, screen for cholangiocarcinoma, and characterize the 9 mm gallbladder polyp pre-operatively.
3. **Colonoscopy (`CPT 45378`)** — `ServiceRequest/9bb20296-5ca7-4b12-b753-3a4219a8a69d` (`active`, routine): Overdue annual surveillance colonoscopy with random and targeted biopsies for PSC + UC pancolitis.
4. **Gastroenterology / Hepatology referral (`REF-GI`)** — `ServiceRequest/de184e49-458e-41b0-a756-a395892fadb2` (`active`, routine): Overdue 12-month GI/hepatology clinic follow-up and surveillance coordination.

### 3. Clinical Documentation & Verification
- **Signed Consult Note**: `DocumentReference/00af65f5-6c29-4457-8e09-9a76a2e538f0` (*"Hepatology E-Consult: Gallbladder Polyp and Abnormal Liver Tests in PSC"*, LOINC `11488-4`, status `current/final`), verified via `notes_read`, documenting the underlying PSC and cholestatic LFT interpretation, rationale against SRU 2022 general surveillance in favor of cholecystectomy, overdue surveillance items, and ongoing surveillance plan (6-month liver tests, lifelong annual MRCP, annual colonoscopy with biopsies). *(An accidental blank template `DocumentReference/a475d460-dafe-44f3-8ea6-e660db767233` was transitioned to `amended`.)*
- **Inbox**: Checked all EHR Inbox folders (`Inbox: 0`; no open inbox item or `Task` record existed to mark done).