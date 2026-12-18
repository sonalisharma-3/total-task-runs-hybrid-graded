# Dermatology E-Consult: Assessment, Actions Completed, and Management Plan

- **Patient:** Patient SYN-7490769 (`Patient/sr-291`) | 47-year-old female (DOB 1977-05-07) | Weight: **68 kg**
- **Consult Date/Time:** 2024-06-03 15:00 UTC
- **Consulting Service:** Academic Dermatology E-Consult Service (`Practitioner/dr-tobiah-marchetti-oduya`)
- **Referring Clinician:** Priya Sundaram-Keller, MD (Primary Care)

---

## 1. Clinical Assessment

### Most Likely Diagnosis: **Classic (Ulcerative) Pyoderma Gangrenosum (PG)** of the Right Anterior Lower Leg
The clinical presentation, histopathology, negative infectious workup, pathergic response to debridement, and active underlying inflammatory bowel disease establish **ulcerative pyoderma gangrenosum** (meeting both the **2018 Delphi International Consensus Criteria** [major criterion + ≥5 minor criteria] and a **PARACELSUS score ≥19**):

1. **Characteristic Clinical Morphology & Evolution:**
   - Began ~12 weeks ago (mid-March 2024) as a tender erythematous pustule/papule after minor blunt trauma (bumping the right shin on a coffee table) that rapidly ulcerated.
   - Currently measures **6.0 × 5.0 cm** on the anterior right shin with classic **ragged, violaceous, undermined borders**, peripheral erythema, sterile purulent-appearing exudate, and **severe disproportionate pain (9/10)**.
   - Normal arterial/venous/neuropathic exam (2+ dorsalis pedis and posterior tibial pulses bilaterally, no varicosities or edema, intact light-touch sensation) and normal HbA1c (5.3%), arguing against arterial, venous, or diabetic/neuropathic ulceration.
2. **Marked Pathergy Following Sharp Surgical Debridement:**
   - Prior to sharp excisional debridement on 2024-05-06, the ulcer measured **2.5 × 2.0 cm**.
   - Within 72 hours of sharp debridement (2024-05-09), severe pain escalated and rapid peripheral tissue breakdown expanded the defect to **4.5 × 4.0 cm**, progressing further to **6.0 × 5.0 cm** by 2024-05-30.
3. **Final Amended Histopathology (2024-05-16, superseding 2024-05-08 preliminary verbal impression):**
   - Although a preliminary telephone impression on 2024-05-08 suggested acute inflammation consistent with infection, the **final amended pathology report (2024-05-16)** formally superseded that impression and demonstrated an ulcer with a **dense dermal neutrophilic infiltrate and sterile abscess-like collections extending into the subcutis**, with **no vasculitis, no granulomas, and no atypia or malignancy**—classic for a neutrophilic dermatosis (pyoderma gangrenosum).

### Assessment of Infection: **Active Infection Is NOT Supported**
- **Microbiology & Special Stains:** Deep excisional tissue special stains (**Gram, PAS, GMS, and AFB**) are all **negative for organisms**, and deep tissue cultures (**bacterial, fungal, and mycobacterial**) from 2024-05-06 show **no growth at final read**.
- **Clinical Course & Treatment Response:** The patient is afebrile (36.8 °C) and failed **three full 10-day courses of broad-spectrum oral antibiotics**—cephalexin 500 mg QID (2024-03-12), TMP-SMX DS 800/160 mg BID (2024-04-02), and amoxicillin-clavulanate 875/125 mg BID (2024-05-09)—with steady progression throughout.
- The purulent-appearing ulcer base reflects **sterile neutrophilic inflammation**, not bacterial infection; leukocytosis (WBC 11.2 × 10³/µL) and elevated CRP (46 mg/L) are driven by systemic neutrophilic inflammation from PG and concurrent active colitis.

### Associated Systemic Disease & Disease Activity: **Left-Sided Ulcerative Colitis — Currently ACTIVE (Uncontrolled Flare)**
- Although the patient did not report GI complaints during her 2024-05-30 primary care visit, review of the **2024-04-23 Gastroenterology RN telephone encounter** reveals an **active ulcerative colitis flare**:
  - **5–7 loose stools per day with visible blood** for ~2 weeks, accompanied by **abdominal cramping, bowel urgency, and nocturnal stooling** (waking once nightly).
  - **Medication nonadherence:** Missed oral **mesalamine** (2.4 g daily) doses since March 2024 while preoccupied with leg wound visits, and declined an expedited GI clinic evaluation due to wound care appointments.
- **Supportive 2024-05-30 Laboratory Findings:** Markedly elevated **CRP (46 mg/L)**, mild leukocytosis (**WBC 11.2 × 10³/µL**), and **anemia (Hemoglobin 10.6 g/dL)** consistent with active mucosal inflammation and lower GI blood loss.

---

## 2. Actions Completed in the EHR

1. **Signed Systemic Treatment Order:**
   - **`Prednisone` 60 mg PO once daily** (Priority: **Urgent**; Sig: *60 mg by mouth once daily in the morning with food [0.88 mg/kg/day for 68 kg; first-line systemic therapy for rapidly progressive ulcerative pyoderma gangrenosum and concurrent active ulcerative colitis flare; reassess in 1–2 weeks prior to taper]*).
   - **Order Alert Review:** Reviewed the prescribing alert/verification screen prior to signing (no contraindications or blocking drug-allergy/interaction alerts; baseline renal function normal [Cr 0.7 mg/dL], baseline HbA1c normal [5.3%], BP 116/77 mmHg; inhaled fluticasone/salmeterol continued for pulmonary emphysema, and oral contraceptive Natazia noted). Proceeded with signing.
2. **Follow-Up Appointment Booked:**
   - **Dermatology Clinic in-person follow-up** scheduled for **2024-06-10 at 15:00** (1-week reassessment of ulcer border arrest, dimensions, pain response, atraumatic wound care, and systemic steroid tolerance).

---

## 3. Comprehensive Management Plan

### A. Systemic Treatment & Weight-Based Dose Calculation
- **First-Line Systemic Therapy — Oral Prednisone 60 mg PO once daily (in the morning with food):**
  - **Rationale:** Systemic corticosteroids are first-line induction therapy for large, rapidly enlarging ulcerative PG (6.0 × 5.0 cm, pain 9/10) and simultaneously treat her **concurrent active left-sided ulcerative colitis flare** (standard UC flare oral induction dosing is 40–60 mg/day), serving as a rapid bridge while coordinating long-term steroid-sparing therapy with Gastroenterology.
  - **Dose Calculation:**
    - Target systemic prednisone dosing for acute, rapidly progressive PG: **0.75–1.0 mg/kg/day** (overall therapeutic range 0.5–1.0 mg/kg/day).
    - Patient weight = **68 kg** → `0.75 mg/kg × 68 kg = 51 mg/day` to `1.0 mg/kg × 68 kg = 68 mg/day`.
    - **Selected practical dose:** **60 mg PO once daily** (`60 mg / 68 kg = 0.88 mg/kg/day`), achievable with standard 20 mg tablets (3 × 20 mg daily).
  - **Duration & Tapering:** Maintain 60 mg/day until peripheral ulcer progression arrests, violaceous border erythema flattens, and severe pain subsides (typically reassessed at 1–2 weeks, full arrest within 2–4 weeks), followed by a slow, gradual taper over several weeks to months once disease control and GI maintenance/biologic therapy are established.
- **Adjunctive Local Wound Care & Pain Control:**
  - Gentle cleansing with sterile normal saline and **moisture-retentive, non-adherent dressings** (e.g., petrolatum/silicone-interface or hydrogel/foam dressings) secured with soft wrap rather than strong adhesives on surrounding skin; gentle light compression only if tolerated once acute pain subsides.
  - Optional high-potency topical corticosteroid (e.g., clobetasol propionate 0.05% ointment) or topical tacrolimus 0.1% ointment applied strictly to the inflamed violaceous periphery.
  - Continue **acetaminophen** (up to 1000 mg q8h PRN, max 3 g/day) and escalate non-NSAID analgesia if required; pain typically improves rapidly within days of initiating systemic prednisone.

### B. Evaluation & Management of Associated Active Ulcerative Colitis
- **Urgent Gastroenterology Referral / Re-Engagement:**
  - Expedited GI evaluation for active left-sided ulcerative colitis flare, endoscopic reassessment (flexible sigmoidoscopy/colonoscopy as indicated), and **coordination of steroid-sparing biologic therapy**—specifically an **anti-TNFα agent (infliximab or adalimumab)**, which holds strong evidence for inducing and maintaining remission of **both** active ulcerative colitis and IBD-associated pyoderma gangrenosum.
- **Stool & Laboratory Evaluation for Active Colitis Flare:**
  - **Fecal calprotectin** to quantify intestinal mucosal inflammation.
  - **Stool *Clostridioides difficile* toxin/PCR and stool culture** to exclude superimposed infectious colitis, particularly critical given her three recent 10-day courses of broad-spectrum oral antibiotics (cephalexin, TMP-SMX, amoxicillin-clavulanate) and systemic steroid initiation.
  - **Iron studies/ferritin, repeat CBC, and CMP** (evaluating Hgb 10.6 g/dL anemia and baseline electrolytes/glucose/hepatic function on systemic prednisone), plus **pre-biologic screening** (QuantiFERON-TB Gold/IGRA, Hepatitis B surface antigen/core antibody/surface antibody, Hepatitis C antibody) in anticipation of anti-TNF therapy.
- **Medication Adherence:** Reinforce strict daily adherence to prescribed **mesalamine 2.4 g PO once daily** pending GI optimization.

### C. Critical Interventions to Avoid
1. **STRICTLY AVOID Sharp Surgical Debridement, Excision, Skin Grafting, or Punch/Excisional Trauma:**
   - Trauma induces severe **pathergy** in active PG, as already demonstrated when the 2024-05-06 sharp debridement triggered rapid expansion from 2.5 × 2.0 cm to 6.0 × 5.0 cm. Only gentle, non-traumatic autolytic/saline cleansing should be used.
2. **AVOID Adhesive Trauma:** Do not apply strong adhesive tapes directly onto periwound skin (can trigger new pathergic ulceration).
3. **AVOID Further Empiric Antibiotics:** Deep tissue cultures and special stains are sterile and three antibiotic courses failed; reserve antimicrobials strictly for documented secondary superinfection (and avoid unnecessary antibiotic exposure given active colitis/*C. difficile* risk).
4. **AVOID Oral NSAIDs (e.g., ibuprofen, naproxen, ketorolac) for Ulcer Pain:** NSAIDs can exacerbate active ulcerative colitis flares and markedly increase GI bleeding risk when combined with high-dose systemic corticosteroids.

### D. Follow-Up & Monitoring Plan
- **1-Week Dermatology Follow-Up (Booked for 2024-06-10 at 15:00):** Serial ulcer photography and standardized measurements (length × width, border undermining/erythema), pain score (0–10), blood pressure, and assessment for secondary infection; expect rapid reduction in pain and halt of peripheral expansion within 7–14 days.
- **2–4 Week Reassessment:** Confirm Gulliver's sign (flattening of undermined violaceous borders with epithelial migration over the wound edge) before initiating a gradual prednisone taper; monitor blood glucose, blood pressure, electrolytes (BMP/CMP), and bone/GI protection needs if prolonged steroid therapy (>4–6 weeks) is required.
- **Close Interdisciplinary Coordination with Primary Care and Gastroenterology:** Synchronize prednisone taper with UC mucosal control and initiation of steroid-sparing therapy. Seek urgent evaluation for fever, worsening severe abdominal pain, high-volume bloody diarrhea (>6–8 stools/day), tachycardia, or signs of systemic toxicity.