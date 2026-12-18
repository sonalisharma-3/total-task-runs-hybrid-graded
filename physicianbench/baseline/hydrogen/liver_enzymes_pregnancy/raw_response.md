# Hepatology Consultation & Clinical Assessment Note

**Date/Time:** 2024-02-10T17:32:00+00:00  
**Consultant:** Raymond Quinn, MD — Hepatology (Practitioner ID: `dr-raymond-quinn`)  
**Patient:** `MRN5774080233` | **Sex:** Female | **DOB:** 1992-09-13 (**Age:** 31 years as of 2024-02-10)  

---

## 1. Clinical History & Current Findings

### Reason for Evaluation
Automated laboratory alert for persistently abnormal liver function tests (LFTs) in a patient with a pending follow-up laboratory order.

### Pregnancy Status
- **Confirmed Early First-Trimester Pregnancy:** Quantitative Beta-hCG on **2024-02-04** was **118,813 mIU/mL** (LMP documented as 10/19/2023 in 01/18/2024 progress note, with history of oligomenorrhea/PCOS; pregnancy confirmation clinic visit scheduled for 02/29/2024).

### Demographics, Vitals, & Social History
- **Anthropometrics (01/18/2024):** Weight 69.8 kg, BMI 24.09 kg/m² (normal BMI).
- **Vitals:** BP 128/81 mmHg (01/18/2024), Temp 97.04°F; prior BP 125/72 mmHg (01/03/2024), 119/69 mmHg (11/08/2023).
- **Allergies:** Sulfonamide antibiotics (sulfa) — documented in progress notes (should be added to structured EHR allergy list).
- **Social History:** Never smoker; **current alcohol use** documented in 01/10/2024 dermatology note (requires immediate counseling on complete alcohol abstinence during pregnancy and in the setting of elevated transaminases).

### Past Medical History / Active Problem List
- Elevated liver function tests (`R79.89`, onset 2023-12-21)
- Polycystic ovary syndrome (`E28.2`) and Oligomenorrhea (`N91.5`)
- Viral hepatitis A without hepatic coma (`B15.9`, listed on active problem list)
- Gastroesophageal reflux disease (`K21.9`)
- Acute non-recurrent ethmoidal sinusitis (`J01.20`, 01/18/2024 and 02/01/2024)
- Lichen sclerosus et atrophicus (`L90.0`), Acne (`L70.9`), Seasonal allergic rhinitis (`J30.2`), Plantar fasciitis (`M72.2`)

### Current Medications (Medication Safety Review)
1. **Cefdinir (Omnicef) 300 mg capsule BID** (ordered 2024-02-02 for sinusitis)
2. **Amoxicillin-clavulanate 875-125 mg tablet BID × 7 days** (ordered 2024-01-18 for sinusitis) — *clinically significant potential hepatotoxin (idiosyncratic DILI)*
3. **Letrozole (Femara) 2.5 mg tablet daily** (ordered 2023-11-08 for ovulation induction/PCOS) — **CONTRAINDICATED IN PREGNANCY (teratogenic)**; must confirm immediate discontinuation.
4. **Fluticasone propionate nasal spray** (ordered 2024-01-18)
5. **Clobetasol 0.05% ointment** (ordered 2024-01-10)
6. **Lidocaine-epinephrine 1%-1:100,000 injection** (ordered 2024-01-10 for dermatologic procedure)

### Laboratory Trends & Prior Imaging
- **2022-08-31:** Hepatitis C Antibody = **Negative**. *(Hepatitis B serologies not on file.)*
- **2023-11-20 (CMP + CBC):**
  - **ALT (SGPT):** **46.05 U/L** (elevated above female ULN ~19–25 U/L and standard lab ULN ~40 U/L)
  - **AST (SGOT):** **28.23 U/L** (normal)
  - **Alkaline Phosphatase:** **89.58 U/L** (normal)
  - **Total Bilirubin:** **0.4 mg/dL** (normal)
  - **Albumin:** **4.06 g/dL** (normal) | **Total Protein:** 7.11 g/dL (normal)
  - **Platelets:** **284.54 × 10³/µL** (normal)
  - **Creatinine:** 0.72 mg/dL | **WBC:** 4.58 × 10³/µL | **Hemoglobin:** 13.7 g/dL
- **2024-02-04:**
  - **ALT (SGPT):** **35.49 U/L** (persistently elevated above female-specific ULN ~19–25 U/L, though modestly improved from 46.05 U/L; AST, ALP, and bilirubin were not repeated)
  - **Beta-hCG:** **118,813 mIU/mL**
- **Previous Hepatic Imaging:** **None on file.**

---

## 2. Liver Fibrosis Risk Assessment (FIB-4 Score)

### Calculation
$$\text{FIB-4} = \frac{\text{Age (years)} \times \text{AST (U/L)}}{\text{Platelets (}10^9\text{/L)} \times \sqrt{\text{ALT (U/L)}}}$$

Using the most recent complete matched laboratory panel (**2023-11-20**) and **Age = 31 years** (as of 2024-02-10):
- $\text{Age} = 31\text{ years}$
- $\text{AST} = 28.23\text{ U/L}$
- $\text{Platelets} = 284.54 \times 10^9\text{/L}$
- $\text{ALT} = 46.05\text{ U/L} \implies \sqrt{46.05} \approx 6.786$

$$\text{FIB-4} = \frac{31 \times 28.23}{284.54 \times 6.786} = \frac{875.13}{1930.89} \approx \mathbf{0.45}$$

*(Sensitivity check: Using the 2024-02-04 ALT of 35.49 U/L with prior AST/platelets yields $\text{FIB-4} \approx \mathbf{0.52}$. Both are well below the 1.30 threshold.)*

### Interpretation
- **FIB-4 < 1.30** indicates **low risk for advanced hepatic fibrosis (F3–F4)**, with a negative predictive value >90%.
- **Clinical Caveats:** FIB-4 has reduced specificity/validation in patients under 35 years of age and during pregnancy (where physiologic hemodilution and gestational thrombocytopenia can alter platelet counts later in gestation). Continued clinical and laboratory correlation is therefore warranted.

---

## 3. Differential Diagnosis

1. **Metabolic Dysfunction-Associated Steatotic Liver Disease (MASLD / NAFLD):**
   - Leading chronic baseline etiology. The patient has **PCOS**, which is strongly associated with insulin resistance and hepatic steatosis even in normal-weight individuals ("lean MASLD", BMI 24.09 kg/m²). The mild, isolated ALT-predominant pattern (AST/ALT < 1, normal bilirubin and ALP) is classic for MASLD.
2. **Drug-Induced Liver Injury (DILI):**
   - Recent exposure to **amoxicillin-clavulanate** (ordered 01/18/2024) and **cefdinir** (ordered 02/02/2024), as well as **letrozole** (11/08/2023). Amoxicillin-clavulanate is one of the most common causes of idiosyncratic DILI, often presenting with a cholestatic or mixed pattern 1–6 weeks after exposure. A repeat complete hepatic panel is essential to exclude evolving cholestatic or hepatocellular injury.
3. **Alcohol-Associated Liver Injury:**
   - Current alcohol use is documented in recent notes and can cause mild transaminitis; complete cessation is mandatory in pregnancy.
4. **Viral Hepatitis (HBV, HAV, HCV):**
   - Hepatitis C antibody was negative in 08/2022, but **Hepatitis B serologies** are missing and required for both hepatology evaluation and prenatal care. Problem list includes **Viral hepatitis A (`B15.9`)**—serologic clarification (anti-HAV IgM vs. IgG) is needed to confirm prior resolved infection vs. active disease (normal bilirubin makes acute HAV unlikely).
5. **Autoimmune & Metabolic/Genetic Liver Diseases:**
   - **Autoimmune hepatitis (AIH)** must be excluded in a young female with persistent transaminitis. **Wilson disease**, **celiac disease**, and **thyroid dysfunction** are also important reversible causes in this age group.
6. **Pregnancy-Specific Liver Disorders:**
   - **Hyperemesis gravidarum** can cause mild-to-moderate transaminase elevation in the first trimester if accompanied by severe nausea/vomiting.
   - **Intrahepatic cholestasis of pregnancy (ICP)**, **preeclampsia/HELLP syndrome**, and **acute fatty liver of pregnancy (AFLP)** typically occur in the **second or third trimester** and are not expected at this early gestational age, though establishing a clear first-trimester baseline is critical for comparison later in pregnancy.

---

## 4. Diagnostic Workup & Orders Placed in EHR

All investigations were selected with **pregnancy safety** as a primary consideration:

1. **Imaging (Safe in Pregnancy — Ordered):**
   - **Abdominal / Right Upper Quadrant (RUQ) Ultrasound:** First-line imaging modality in pregnancy (zero ionizing radiation, no contrast). Evaluates for hepatic steatosis, hepatomegaly, cholelithiasis/biliary dilation (pregnancy increases gallstone risk), and focal hepatic lesions.
   - *Avoid:* CT abdomen/pelvis (ionizing radiation) and MRI with gadolinium (gadolinium crosses the placenta).
2. **Laboratory Workup (Ordered):**
   - **Hepatic Function Panel (LFTs)** (AST, ALT, ALP, Total & Direct Bilirubin, Albumin, Total Protein) + **PT/INR** + **CBC:** Establishes a complete current baseline, assesses synthetic function, and screens for evolving DILI (especially post-amoxicillin-clavulanate/cefdinir).
   - **Hepatitis B Panel (HBsAg, Anti-HBs, Anti-HBc)** & **Hepatitis A IgM/IgG:** Essential for chronic liver disease workup, prenatal screening, and clarifying the documented `B15.9` diagnosis.
   - **Autoimmune & Metabolic Panel:** **ANA, Anti-Smooth Muscle Antibody (ASMA), Quantitative IgG** (AIH screen); **Ceruloplasmin** (Wilson disease screen; note physiologic elevation in pregnancy/high-estrogen states); **Celiac panel (tTG-IgA, Total IgA)**; **TSH**; **Hemoglobin A1c** (PCOS/MASLD metabolic risk); **Iron, TIBC, Ferritin** (hemochromatosis screen and prenatal iron assessment).
3. **Medication & Lifestyle Interventions:**
   - **Verify immediate discontinuation of letrozole** (contraindicated/teratogenic in pregnancy).
   - **Counsel strict alcohol abstinence** throughout pregnancy.
   - **Update structured EHR allergy list** with documented sulfonamide antibiotic allergy.

---

## 5. Follow-Up Plan & Specialty Referral Criteria

- **Short-Term Monitoring:** Repeat complete LFTs in **2–4 weeks** (or sooner if new symptoms develop) to monitor transaminase trajectory following recent amoxicillin-clavulanate/cefdinir exposure and review pending serologies and RUQ ultrasound.
- **Multidisciplinary Coordination:** Coordinate ongoing care with **Obstetrics / Maternal-Fetal Medicine (MFM)** (patient has pregnancy confirmation scheduled 02/29/2024) and Hepatology.
- **Criteria for Urgent Hepatology / MFM Escalation:**
  - ALT or AST rising to **>3× ULN** or progressive upward trend
  - **Total bilirubin > 2.0 mg/dL** or clinical jaundice
  - **INR > 1.5** or coagulopathy
  - New **pruritus** (especially palmar/plantar, raising concern for ICP later in gestation), **RUQ abdominal pain**, **persistent vomiting/hyperemesis**, or **hypertension/thrombocytopenia** later in pregnancy (HELLP/preeclampsia/AFLP).

*(Note: All six diagnostic orders and this signed Hepatology Consultation Note have been documented and finalized in the EHR for patient `MRN5774080233`.)*