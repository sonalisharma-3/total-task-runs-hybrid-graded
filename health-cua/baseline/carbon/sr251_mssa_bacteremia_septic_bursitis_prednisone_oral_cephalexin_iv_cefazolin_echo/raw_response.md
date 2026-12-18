# Infectious Diseases Clinical Assessment, Completed EHR Actions & Management Plan

- **Patient:** MRN SYN-4374112 (`Patient/sr-251`), 75-year-old male (Wt 84 kg)
- **Date/Time:** 2024-06-03 15:00 UTC
- **Provider:** Dr. Cordelia Mbatha-Strand (`dr-cordelia-mbatha-strand`), Infectious Diseases Clinic / Same-Day Direct-Admission Pathway

---

## 1. Review of Clinical Course & Microbiology

- **Host Factors & Immunosuppression:**
  - **Seropositive rheumatoid arthritis** on **long-term oral prednisone 7.5 mg PO daily** (three 2.5 mg tablets daily since 2024-01-08; immunocompromised host with chronic HPA-axis suppression).
  - **Type 2 diabetes mellitus** on metformin 1000 mg PO BID (HbA1c 7.4% on 2024-05-03; glucose 158 mg/dL on 2024-05-29).
  - **Renal function:** Preserved baseline renal function (serum creatinine 1.1 mg/dL on 2024-05-29; baseline eGFR 68 mL/min/1.73 m²). No recorded beta-lactam allergies (tolerated 5 days of oral cephalexin without adverse effects).

- **Urgent Care Presentation & Aspirate Findings (2024-05-29):**
  - Presented with 3 days of painful, hot, fluctuant 5 × 4 cm posterior right olecranon swelling after a workbench scrape 1 week prior, accompanied by subjective chills, **fever (38.4 °C)**, and **tachycardia (HR 104 bpm)**. Passive elbow joint flexion/extension was painless when the bursa was not compressed.
  - **Baseline blood work:** Serum WBC **14.2 × 10³/µL**, CRP **96 mg/L**, Cr **1.1 mg/dL**, Glucose **158 mg/dL**.
  - **Right olecranon bursal aspirate (8 mL cloudy yellow fluid):** WBC **48,500 /µL** (**92% neutrophils**), polarized microscopy negative for crystals, Gram stain showing **many Gram-positive cocci in clusters**.
  - Two peripheral blood culture sets were drawn prior to starting empiric **oral cephalexin 500 mg PO QID for 10 days**.

- **Culture Results Returned Since Urgent Care Visit (Reported 2024-06-01):**
  - **Peripheral blood cultures (collected 2024-05-29): 2 of 2 sets positive** for **methicillin-susceptible *Staphylococcus aureus* (MSSA)**.
  - **Right olecranon bursal fluid culture (collected 2024-05-29):** Positive for **methicillin-susceptible *Staphylococcus aureus* (MSSA)** (identical susceptibility profile).
  - **Susceptibilities:** Penicillin resistant; **cefoxitin screen negative (oxacillin/methicillin-susceptible)**; susceptible to clindamycin (D-test negative), doxycycline, and trimethoprim-sulfamethoxazole.
  - Patient could not be reached by phone on 2024-06-01 and remained at home on oral cephalexin until today's clinic visit.

- **Today's Infectious Diseases Clinic Assessment (2024-06-03):**
  - Afebrile (36.8 °C), hemodynamically stable (HR 78 bpm, BP 128/74 mmHg); chills resolved and local elbow pain/erythema improved after 20 doses (5 days) of oral cephalexin.
  - **Exam:** Small residual ~2 cm fluctuant right olecranon collection with mild warmth and minimal surrounding erythema; painless full elbow joint range of motion (no clinical septic elbow arthritis). No cardiac murmur, no dyspnea, no peripheral stigmata of infective endocarditis, and no spinal tenderness or new back pain.

---

## 2. Assessment of Infection Extent & Regimen Adequacy

1. **Is the infection confined to the bursa? — No.**
   - While the primary portal of entry and local focus is **septic right olecranon bursitis** (without clinical evidence of contiguous elbow joint septic arthritis), **2 of 2 peripheral blood culture sets grew MSSA**, confirming **invasive *Staphylococcus aureus* bacteremia (SAB)** secondary to septic olecranon bursitis.
   - *S. aureus* in 2/2 blood culture sets represents true bloodstream infection—never contamination—carrying significant risk for **infective endocarditis** and **hematogenous metastatic seeding** (e.g., vertebral osteomyelitis, contiguous olecranon osteomyelitis, or deep visceral abscess), particularly in a 75-year-old immunocompromised patient on chronic glucocorticoids with diabetes mellitus who received 5 days of suboptimal oral therapy without documented blood culture clearance.

2. **Is the current antibiotic regimen adequate? — No.**
   - **Oral cephalexin (500 mg PO QID for 10 days) is inadequate for *S. aureus* bacteremia**, regardless of apparent defervescence and partial local improvement. Oral first-generation cephalosporins do not achieve the sustained high bactericidal serum exposures required to reliably sterilize the bloodstream, eradicate occult endovascular/metastatic foci, or prevent relapse and endocarditis.
   - Standard-of-care definitive therapy for MSSA bacteremia requires **high-dose intravenous anti-staphylococcal beta-lactam therapy** (**IV cefazolin** or an IV anti-staphylococcal penicillin such as nafcillin/oxacillin).

---

## 3. Completed EHR Actions

The following actions and signed orders were completed in the EHR for `Patient/sr-251`:

1. **Same-Day Direct Inpatient Admission Initiated:**
   - Created active inpatient encounter (`Class: inpatient`, `Type: Direct admission`, `Status: in-progress`, `Location: Inpatient Medicine / Infectious Diseases`, `Attending: Dr. Cordelia Mbatha-Strand [dr-cordelia-mbatha-strand]`) for MSSA bacteremia secondary to septic right olecranon bursitis, and submitted an **inpatient bed request**.
2. **Antimicrobial Regimen Updated (Signed Orders):**
   - **Discontinued:** `Cephalexin 500 MG Oral Capsule` (stopped due to inadequacy of oral therapy for MSSA bacteremia and transition to parenteral beta-lactam).
   - **Ordered & Submitted:** **`Cefazolin 2 g intravenously every 8 hours (Q8H)`** (`Priority: Urgent`), with instructions to administer the first IV dose immediately after repeat peripheral blood cultures (2 sets) are drawn; renal function is preserved (Cr 1.1 mg/dL, eGFR 68 mL/min/1.73 m²), supporting full 2 g IV q8h dosing.
   - **Continued:** Chronic **`Prednisone 7.5 mg PO once daily`** (maintained without abrupt cessation to prevent secondary adrenal insufficiency and rheumatoid arthritis flare).
3. **Diagnostic Studies Signed in EHR:**
   - **`Blood cultures (2 sets)` (LOINC 600-7, `STAT`):** Collect 2 peripheral sets immediately prior to the first IV cefazolin dose to assess whether bacteremia cleared or persisted on oral cephalexin, and repeat every 24–48 hours until documented bloodstream clearance.
   - **`Transthoracic echocardiogram (TTE)` (LOINC 42148-7, `Urgent`):** Mandatory evaluation in all patients with *S. aureus* bacteremia to rule out infective endocarditis / valvular vegetation.

---

## 4. Comprehensive Management Plan, Duration & Follow-Up

- **Definitive Parenteral Antimicrobial Choice & Rationale:**
  - **Cefazolin 2 g IV every 8 hours** is first-line targeted parenteral beta-lactam therapy for MSSA bacteremia without central nervous system involvement. Compared with nafcillin/oxacillin, cefazolin provides equivalent clinical efficacy and survival in MSSA bacteremia with lower rates of nephrotoxicity, hepatotoxicity, cytopenias, and infusion phlebitis, as well as q8h dosing amenable to Outpatient Parenteral Antimicrobial Therapy (OPAT) once clinically stable.

- **Additional Diagnostic & Source-Control Workup Upon Admission:**
  - **Serial Blood Cultures:** Repeat peripheral blood cultures (2 sets) every 24–48 hours until negative to establish the exact date of bloodstream clearance.
  - **Echocardiography Escalation Criteria:** Review urgent **TTE**; proceed to **transesophageal echocardiogram (TEE)** if TTE windows are nondiagnostic, if repeat blood cultures remain positive (persistent bacteremia after 5 days since initial 2024-05-29 cultures), or if clinical suspicion for endocarditis arises.
  - **Local Source Control & Elbow Imaging:** Obtain **right elbow plain radiographs** to exclude contiguous olecranon osteomyelitis, and perform **repeat aspiration/drainage (or orthopedic consultation for incision/drainage)** of the residual ~2 cm fluctuant right olecranon bursal collection (sending fluid for cell count, Gram stain, and culture) to ensure complete source control.
  - **Inpatient Safety & Monitoring Labs:** Obtain repeat **CBC with differential**, **CMP** (monitoring creatinine/eGFR for cefazolin dosing and glycemic control on prednisone/metformin), and **CRP/ESR** at admission and weekly during IV therapy.

- **Planned Treatment Duration:**
  - **Counted strictly from the date of the first negative follow-up blood culture** (not from 2024-05-29):
    - **Minimum 14 days (2 weeks) of IV cefazolin** *only if all criteria for uncomplicated MSSA bacteremia are confirmed*: (1) negative echocardiography (no endocarditis), (2) no implanted prostheses, (3) negative repeat blood cultures collected today with rapid clearance, (4) maintained defervescence, (5) complete drainage/source control of the olecranon bursa, and (6) no evidence of osteomyelitis or metastatic infection.
    - **4 to 6 weeks of IV cefazolin** if *complicated* SAB criteria are present—including if today's repeat blood cultures remain positive (representing persistent bacteremia ≥5 days after index culture), if endocarditis is identified on TTE/TEE, or if contiguous olecranon osteomyelitis or another metastatic focus is found.

- **Disposition & Follow-Up:**
  - Direct inpatient admission today for IV access, repeat blood cultures prior to first IV cefazolin dose, TTE, and bursal source-control evaluation.
  - Daily inpatient Infectious Diseases follow-up to review repeat blood culture positivity, TTE findings, and bursal drainage; once bacteremia is cleared, endocarditis/osteomyelitis excluded, and source control achieved, assess candidacy for PICC placement and OPAT completion with weekly labs (CBC, CMP, CRP) and outpatient ID clinic follow-up within 1–2 weeks post-discharge.