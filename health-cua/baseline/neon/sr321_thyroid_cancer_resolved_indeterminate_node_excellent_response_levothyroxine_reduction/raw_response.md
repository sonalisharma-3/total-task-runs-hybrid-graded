Completed the endocrinology review, orders, and signed clinical documentation in the EHR for **Lea Dickinson** (`Patient/sr-321`, MRN `SYN-3178675`) on branch `hcua-v4-gui-neon-2b8386b3`.

### 1. Summary of Clinical Review
- **Initial Surgical Pathology & Risk of Recurrence**: Total thyroidectomy with central neck dissection on 2021-01-18 for a 2.4 cm classic papillary thyroid carcinoma (right lobe) with microscopic extrathyroidal extension into perithyroidal soft tissue, negative margins, 4 of 7 central lymph nodes involved (largest focus 0.6 cm), no lateral neck disease, and preserved parathyroid function (**ATA Intermediate Risk of recurrence**). Received adjuvant RAI 100 mCi on 2021-03-22 (post-therapy scan showed thyroid bed uptake only).
- **Longitudinal Surveillance (Tg, TgAb, Imaging, Cytology)**:
  - *Nov 2023*: Unstimulated Tg 0.3 ng/mL, TgAb negative, TSH 0.08 mIU/L; neck ultrasound showed an indeterminate 7 mm round left level IV lymph node without a visible fatty hilum (no FNA/cytology performed). Classified as **Indeterminate Response**; levothyroxine 137 mcg daily was continued to keep TSH <0.1 mIU/L pending 6-month reassessment.
  - *May 2024 (Most Recent)*:
    - **Neck ultrasound (2024-05-20)**: Clear thyroidectomy bed; previously indeterminate left level IV node regressed to 4 mm short axis, oval, with preserved echogenic fatty hilum and no suspicious features (**benign reactive appearance**); no suspicious cervical lymph nodes.
    - **Thyroglobulin & TgAb (2024-05-20)**: Unstimulated high-sensitivity Tg **<0.1 ng/mL** (undetectable; functional sensitivity 0.1 ng/mL) and TgAb **<1.0 IU/mL** (negative).
    - **Thyroid function & calcium (2024-05-28)**: **TSH 0.06 mIU/L** (Low), **Free T4 1.72 ng/dL** (high-normal, ref 0.8–1.8 ng/dL), Calcium 9.4 mg/dL (normal).
- **Regimen, Weight, Cardiac & Bone Health**: Taking levothyroxine 137 mcg PO daily fasting (06:00 with water, ≥60 min before food; no missed doses or interfering supplements) since June 2022 (prior dose 125 mcg daily from Jan 2021 to June 2022). Weight **66 kg**, height 163 cm (BMI 24.8 kg/m²). Asymptomatic (no palpitations, tremor, heat intolerance, or arrhythmia; HR 74/min). 2023 DXA normal (femoral neck T-score −0.6). Never smoker.

### 2. Response Classification & TSH Target
- **Current Response to Therapy**: **Excellent Response** (reclassified from prior Indeterminate Response — negative neck imaging, undetectable unstimulated Tg <0.1 ng/mL [<0.2 ng/mL threshold], negative TgAb, >3 years post-initial therapy).
- **TSH Target (2015 ATA Guidelines, Rec 70 / Table 15)**: **0.5–2.0 mIU/L** (low-normal reference range) for ATA initial intermediate-risk patients with an Excellent Response.
- **Target Assessment**: Current TSH of **0.06 mIU/L** does **not** meet target (over-suppressed; unnecessary long-term cardiovascular and bone-loss risk at age 49).

### 3. Levothyroxine Dose Decision & Arithmetic
- **Decision**: Reduce levothyroxine from **137 mcg daily** to **125 mcg PO once daily**.
- **Arithmetic**:
  - Current: 137 mcg/day × 7 = **959 mcg/week** (`137 / 66 = 2.08 mcg/kg/day`)
  - New: 125 mcg/day × 7 = **875 mcg/week** (`125 / 66 = 1.89 mcg/kg/day`)
  - Change: **−12 mcg/day** (**−84 mcg/week**), an **−8.8% reduction** (one standard tablet strength step down, reversing the June 2022 escalation while minimizing risk of overshooting TSH >2.0 mIU/L).
  - Contingency: If repeat TSH in 6–8 weeks remains <0.5 mIU/L, step down further to **112 mcg daily** (784 mcg/week; `1.70 mcg/kg/day`).

### 4. Completed & Verified EHR Actions
- **Stopped medication order**: `Levothyroxine sodium 137 MCG Oral Tablet`.
- **Signed medication order**: `Levothyroxine` (`RxNorm 10582`) **125 mcg PO once daily** at 06:00 on an empty stomach with water, 30–60 minutes before breakfast.
- **Signed follow-up lab orders** (scheduled target date **2024-07-22**, 7 weeks post-adjustment):
  - `TSH` (`LOINC 3016-3`)
  - `Free T4 (thyroxine, free)` (`LOINC 3024-7`)
- **Signed clinical note**: Finalized Progress note titled *"Endocrinology Assessment and Plan: Levothyroxine Dose Management (Low TSH Alert)"* documenting the full history, response classification, TSH target, dose arithmetic, patient counseling, and surveillance plan (next annual Tg/TgAb and neck US due May 2025).
- **Inbox**: Verified `0` pending inbox items.