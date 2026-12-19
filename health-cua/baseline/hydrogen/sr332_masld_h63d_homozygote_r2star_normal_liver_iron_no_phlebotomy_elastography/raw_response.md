I have completed the hepatology evaluation, quantitative calculations, signed EHR orders, and signed consultation note for **Thanh Schoen (`Patient/sr-332`, MRN: `SYN-7136694`)**.

### 1. Summary of Clinical Findings & Calculations
- **Body Mass Index (BMI)** *(uncalculated in chart)*:
  - Weight `106 kg`, Height `179 cm` (`1.79 m`) → **33.1 kg/m²** (Class I obesity).
- **Transferrin Saturation (TSAT)** *(2024-05-13 fasting iron studies)*:
  - $\text{TSAT} = (142 / 268) \times 100\% = \mathbf{53.0\%}$ (mildly above the 45% threshold, $<60\%$).
- **MRI Liver Iron Concentration (LIC)** *(uncalculated in 2024-05-29 MRI report; 1.5 T Wood 2005 calibration: $\text{LIC} = 0.0254 \times R2^* + 0.202$)*:
  - $R2^* = 46\text{ s}^{-1}$ → $\text{LIC} = 0.0254 \times 46 + 0.202 = \mathbf{1.37\text{ mg Fe/g dry weight}}$ ($\mathbf{24.5\ \mu\text{mol/g}}$ at $17.9\ \mu\text{mol/mg}$).
  - Reference upper limit of normal: $1.8\text{ mg Fe/g dry weight}$ ($\sim 32\ \mu\text{mol/g}$).
  - **Hepatic iron overload is NOT established (excluded).**
- **Noninvasive Fibrosis Score (FIB-4)** *(age 53 on 2024-05-13 / 2024-06-03, AST `46 U/L`, ALT `58 U/L`, Platelets `196 × 10³/µL`)*:
  - $\text{FIB-4} = (53 \times 46) / (196 \times \sqrt{58}) = 2438 / 1492.69 = \mathbf{1.63}$ (**indeterminate risk**, $1.30\text{–}2.67$, warranting elastography staging). *(Supportive $\text{APRI} = 0.59$.)*

### 2. Diagnosis & Etiology of Hyperferritinemia
- **Metabolic Dysfunction-Associated Steatotic Liver Disease (MASLD) with Indeterminate Fibrosis Risk (FIB-4 1.63)**: Supported by MRI liver PDFF **17%** (moderate-to-severe steatosis), hepatomegaly (`19.1 cm`), persistent mild hepatocellular transaminitis (ALT `58 U/L`, AST `46 U/L`), T2DM (HbA1c `7.2%`), obesity (BMI `33.1 kg/m²`), low HDL (`32.85 mg/dL`), negative HBsAg/HCV Ab, and non-heavy alcohol use (2–4 drinks/week, AUDIT-C `2`). Synthetic function is preserved (albumin `4.2 g/dL`, total bilirubin `0.9 mg/dL`, INR `1.0`, platelets `196`).
- **Dysmetabolic Hyperferritinemia (NOT Hereditary Hemochromatosis / NOT Hepatic Iron Overload)**:
  - Normal quantitative MRI LIC (`1.37 mg Fe/g`) rules out parenchymal hepatic iron overload.
  - The February 2024 peak ferritin (`2,860 ng/mL` with CRP `186 mg/L` and ALT `92` / AST `88`) reflected an **acute-phase reaction** during hospitalization for influenza A and RLL bacterial pneumonia.
  - The persistent May 2024 hyperferritinemia (`1,040 ng/mL` with normalized CRP `3.1 mg/L`) is driven by **MASLD / insulin resistance** (dysmetabolic hyperferritinemia), with at most a minor permissive effect from low-penetrance **HFE H63D/H63D** homozygosity on TSAT (`53.0%`).

### 3. Signed Orders Entered in the EHR (`Patient/sr-332`)
1. **Liver transient elastography (FibroScan)** *(Imaging, CPT 91200, Routine, active)* — To stage liver stiffness/fibrosis given indeterminate FIB-4 (`1.63`) and high metabolic risk.
2. **Hepatic function panel (LFTs)** *(Laboratory, LOINC 24325-3, Routine, active)* — To obtain baseline alkaline phosphatase (not previously measured) and trend hepatic enzymes.
3. **Semaglutide** *(Medication, RxNorm 1991302, Routine, pending pharmacy verification)* — `0.25 mg` subcutaneously once weekly for 4 weeks, then titrate to `0.5 mg` once weekly as tolerated (added to Metformin `1000 mg` BID) for T2DM (`HbA1c 7.2%`), obesity (`BMI 33.1`), and MASLD; patient has no contraindications and compensated hepatic function.

### 4. Treatments That Should NOT Be Used
- **Therapeutic phlebotomy (venesection)**: **Do NOT perform.** Despite physiological eligibility (Hgb `15.2 g/dL`, good antecubital access, prior blood donor history, no cardiac/syncope history), hepatic iron overload is absent; phlebotomy provides no benefit in dysmetabolic hyperferritinemia and risks iatrogenic iron deficiency.
- **Iron chelation therapy**: Not indicated (no iron overload; toxicity risk).
- **Resmetirom**: Do not initiate unless FibroScan confirms moderate-to-advanced fibrosis (F2–F3).
- **Liver biopsy**: Not indicated prior to noninvasive elastography staging.
- **Vitamin E**: Not preferred over GLP-1 RA in a patient with T2DM.

### 5. Documentation & Recommendations Verified
- Signed and finalized **Consult note (LOINC 11488-4)**: *"Hepatology Consultation: Hyperferritinemia and MASLD Evaluation"* in the EHR (`Notes: All (7)`, `Unsigned (0)`), summarizing all calculations, diagnostic and pharmacologic orders, contraindicated treatments, lifestyle guidance (7–10% weight loss, Mediterranean-style diet, $\ge 150\text{ min/week}$ aerobic + resistance exercise, alcohol minimization/abstinence, continued avoidance of iron/vitamin C supplements), PCP coordination (moderate-intensity statin consideration for T2DM ASCVD prevention; HAV/HBV immunity check/vaccination), and family counseling (reassurance that H63D/H63D without iron overload does not warrant routine genetic/iron screening of his asymptomatic 60-year-old brother).
- Verified EHR Inbox (`Inbox: 0`, no pending inbox items) and confirmed all orders and the signed consult note are persisted in the chart.