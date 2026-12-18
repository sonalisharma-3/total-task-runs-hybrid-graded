# Infectious Disease Clinical Assessment and Antibiotic Recommendation

**Patient:** MRN5978766063  
**Demographics:** 78-year-old female (DOB: 1944-03-31)  
**Assessment Date:** 2022-05-07T07:00:00Z  
**Consulting Service:** Infectious Diseases (Dr. Rachel Dixon, `dr-rachel-dixon`)  

---

## 1. Clinical Context & Chart Review

### Active Diagnoses & Relevant Medical History
- **Bladder Malignancy:** Localized, muscle-invasive pure small cell carcinoma of the urinary bladder (diagnosed via TURBT on 2022-04-16; pathology demonstrated extensive invasion into lamina propria and muscularis propria; synaptophysin+, chromogranin+, GATA3−; anterior bladder wall soft tissue lesion on 2022-03-15 CT).
- **Imminent Chemotherapy:** Scheduled to initiate neoadjuvant/induction **cisplatin 80 mg/m² (Day 1) + etoposide 100 mg/m² (Days 1–3) every 21 days × 4 cycles**, planned to start imminently (Tuesday, 2022-05-10 per patient communication).
- **Urologic / Structural Factors:**
  - Recurrent urinary tract infections (ICD-10: N39.0, active) and dysuria (ICD-10: R30.0, onset 2022-05-03).
  - Chronic urinary retention with a **right-sided bladder diverticulum** (2022-03-15 CT).
  - Pelvic organ prolapse / cystocele (status post vaginal prolapse, cystocele, and rectocele repair 2015-01-10; recurrent bladder prolapse) and urge urinary incontinence (N39.41).
- **Comorbidities & Baseline Toxicities:**
  - Intermittent premature ventricular contractions (PVCs) for >20 years.
  - Intermittent left foot neuropathy (documented 2022-04-26).
  - Nontoxic diffuse goiter / single thyroid nodule.
  - ECOG Performance Status: 0.
- **Allergies:** No known drug allergies (NKDA, per 2022-04-25 Progress Note).

### Kidney Function & Upper Tract Status
- **Baseline Renal Function:** Normal.
  - Creatinine: `0.75 mg/dL` (2021-11-08), `0.78 mg/dL` (2021-11-17), `0.8 mg/dL` (i-STAT, 2022-03-16).
  - eGFR (2021 CKD-EPI): `76 mL/min/1.73 m²` (2022-03-16).
- **Upper Tract Imaging (CT Abdomen/Pelvis with IVP, 2022-03-15):** No nephrolithiasis, no upper tract urothelial lesion, no suspicious renal mass, and no hydronephrosis/obstruction.
- **Note:** Given the interval TURBT (2022-04-16), active UTI, and imminent nephrotoxic cisplatin therapy, a **repeat Basic Metabolic Panel (BMP)** is needed prior to starting antibiotics and chemotherapy.

### Recent Antibiotic Exposures & Microbiology Timeline
The patient has had heavy, sequential antibiotic exposure over the preceding 4 months for recurrent *Escherichia coli* UTIs (5 cultures from 2022-01-27 through 2022-04-15):
- `2022-01-10`: Nitrofurantoin (Macrobid) 100 mg PO BID
- `2022-01-29`: Cephalexin (Keflex) 250 mg PO BID
- `2022-02-16`: Trimethoprim-sulfamethoxazole (Bactrim DS) 160–800 mg PO BID
- `2022-03-08`: Ciprofloxacin 250 mg PO BID
- `2022-03-22`: Nitrofurantoin (Macrodantin) 50 mg PO QHS (suppression)
- `2022-03-28`: Trimethoprim (Trimpex) 100 mg PO QHS (suppression)
- `2022-04-15`: Amoxicillin-clavulanate 875–125 mg PO BID
- `2022-04-16`: Cefazolin 1 g IV (perioperative TURBT)
- `2022-04-16`: Amoxicillin-clavulanate 875–125 mg PO BID (completed 10-day course on 2022-04-26; symptoms recurred 2022-04-30/05-01)

**Current Urine Culture (2022-05-04 17:48):**
- **Organism:** `>100,000 CFU/mL Morganella morganii`
- **Resistance Pattern:** Multi-drug resistant (MDR); **levofloxacin intermediate**. *(Note: Full antimicrobial susceptibility panel beyond levofloxacin-intermediate and MDR status is not itemized in the EHR lab view and must be confirmed directly with the microbiology laboratory.)*

---

## 2. Evaluation for Active Urinary Tract Infection

- **True Active Infection vs. Asymptomatic Bacteriuria (ASB):**
  - **Findings strongly support a true, symptomatic active UTI** rather than ASB:
    1. The patient reported recurrent UTI symptoms (dysuria, active on problem list as of 2022-05-03) developing over the weekend (2022-04-30 to 2022-05-01) shortly after completing amoxicillin-clavulanate on 2022-04-26.
    2. Urine culture demonstrates high-burden monomicrobial growth (`>100,000 CFU/mL` *M. morganii*).
    3. Even if symptoms were mild or fluctuating, eradicating an active, symptomatic UTI is clinically mandatory prior to initiating myelosuppressive cisplatin/etoposide chemotherapy to prevent **urosepsis during chemotherapy-induced neutropenia**.
- **Cystitis vs. Pyelonephritis (Complicated Lower UTI):**
  - The clinical presentation is consistent with **complicated cystitis** rather than acute pyelonephritis: symptoms are localized to the lower urinary tract (dysuria, recurrent UTI symptoms) without documented fever (most recent temp 97.01°F), flank pain, rigors, or upper tract obstruction/hydronephrosis on CT.
  - However, it is classified as a **complicated UTI** due to: (1) underlying muscle-invasive bladder malignancy with recent TURBT (2022-04-16), (2) chronic urinary retention with a bladder diverticulum and cystocele, (3) MDR *M. morganii*, and (4) impending cytotoxic chemotherapy.
- **Clinical Context of Bladder Malignancy & Organism Selection:**
  - *Morganella morganii* is **intrinsically resistant** to nitrofurantoin, amoxicillin/ampicillin, first-/second-generation cephalosporins (cephalexin, cefazolin), and polymyxins/colistin, and harbors an **inducible AmpC beta-lactamase** (explaining breakthrough/persistence after amoxicillin-clavulanate and prior cephalosporin/nitrofurantoin courses). Impaired bladder emptying from the bladder diverticulum, prolapse, and tumor-related mucosal disruption promotes bacterial persistence and MDR selection.

---

## 3. Antibiotic Recommendation & Rationale

### Primary Recommended Regimen
- **Ertapenem 1 g IV (or IM) once daily for 7 days**
  - *(Confirm susceptibility to ertapenem on the full microbiology AST panel prior to/upon initiation; if ertapenem-resistant, escalate to **Meropenem 1 g IV q8h × 7 days**).*
- **Alternative (Carbapenem-Sparing) Regimen (if susceptible on full AST):**
  - **Cefepime 1–2 g IV q12h for 7 days** (stable against *M. morganii* AmpC beta-lactamase, high urinary penetration, safe with normal renal function).

### Rationale for Regimen, Dose, and Duration
1. **Microbiologic Activity:** *M. morganii* is intrinsically resistant to nitrofurantoin, cephalexin, and amoxicillin, and frequently resistant to amoxicillin-clavulanate via AmpC induction. Given prior exposures to TMP-SMX, trimethoprim, and ciprofloxacin—and **levofloxacin-intermediate** susceptibility—**ertapenem** provides reliable, bactericidal activity against MDR/AmpC/ESBL-producing *M. morganii* with high urinary concentrations.
2. **Dose & Route:** **1 g IV (or IM) every 24 hours** requires no renal adjustment at the patient's baseline eGFR (`76 mL/min/1.73 m²`; adjustment is only required if CrCl ≤30 mL/min). Once-daily dosing is logistically ideal for outpatient infusion center or home health administration ahead of Tuesday chemotherapy.
3. **Duration:** **7 days** is appropriate for a **complicated lower UTI** in a patient with structural bladder abnormalities (diverticulum, retention, recent TURBT) and impending chemotherapy (extending to 10–14 days only if fever, flank pain, or bacteremia develops).

### Drug Interactions & Toxicity Considerations with Cisplatin/Etoposide
- **Avoid Aminoglycosides (gentamicin, tobramycin, amikacin):** Strictly avoid due to **additive nephrotoxicity and ototoxicity** with **cisplatin**.
- **Avoid Levofloxacin / Fluoroquinolones:**
  - Susceptibility is **intermediate**, creating high risk of clinical failure in a patient with a bladder diverticulum and impending neutropenia.
  - **Additive neurotoxicity** with cisplatin (patient already has baseline **intermittent left foot neuropathy**).
  - **QT prolongation / arrhythmia risk** in a patient with **>20-year history of PVCs**.
- **Avoid TMP-SMX (even if susceptible):** Risk of **additive myelosuppression** with etoposide/cisplatin, hyperkalemia, and competitive inhibition of tubular creatinine secretion (which confounds renal monitoring prior to cisplatin).
- **Avoid Fosfomycin:** Unreliable activity against *Morganella* species (often intrinsically resistant or high MICs).
- **Ertapenem / Cefepime Safety Profile:** Neither has clinically significant CYP450 or transporter interactions with cisplatin or etoposide, neither is nephrotoxic, and neither causes myelosuppression or peripheral neuropathy (cefepime neurotoxicity is primarily associated with unadjusted dosing in renal impairment).

### Additional Management & Caveats
1. **Confirm Full Susceptibilities:** Contact the microbiology lab immediately to review the complete AST panel for the 2022-05-04 *M. morganii* isolate (specifically verifying carbapenem and cefepime susceptibility; if a verified, safe oral option is unexpectedly susceptible and preferred, review with ID).
2. **Pre-Treatment & Pre-Chemotherapy Labs:** Obtain a **repeat BMP** (creatinine, eGFR, electrolytes) prior to starting therapy and before Cycle 1 Cisplatin/Etoposide.
3. **Chemotherapy Coordination:** Coordinate with Medical Oncology regarding the planned 2022-05-10 start date. If the patient remains afebrile, hemodynamically stable, and clinically improving on targeted IV therapy, chemotherapy may proceed as planned per oncology discretion; if systemic signs (fever, rigors, flank pain) develop, defer chemotherapy until infection is controlled.
4. **Avoid Continuous Antibiotic Prophylaxis:** Address the patient's inquiry about ongoing suppressive antibiotics by counseling against routine continuous prophylaxis, which drove selection of the current MDR *M. morganii*. Instead, focus on **source/risk modification**: urology evaluation of post-void residual (PVR) and bladder emptying (chronic retention/diverticulum/cystocele), continuing local vaginal estrogen if prescribed, and maintaining adequate hydration.
5. **EHR Actions Status:** Clinical chart review (demographics, problem list, allergies, labs, imaging, medication/antibiotic history, and clinical notes/messages) was completed in the EHR. *Note: Orders (BMP, Ertapenem) and the formal EHR ID consultation note were not yet submitted in the EHR interface at the time of response generation and should be entered and signed in the EHR by the consulting ID physician (`dr-rachel-dixon`).*