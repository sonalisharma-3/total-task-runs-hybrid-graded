Completed thyroid hormone dose management for Patient/sr-321 (Lea Dickinson, MRN SYN-3178675) in the EHR (`?branch=hcua-v5-gui-hydrogen-95fc8c6a`).

### 1. Clinical History Summary
- **Surgical Pathology & Initial Risk:** Total thyroidectomy with central neck dissection on 2021-01-18 for classic papillary thyroid carcinoma (2.4 cm, right lobe) with microscopic extrathyroidal extension, negative margins, 4/7 central lymph nodes positive (largest metastatic focus 0.6 cm), no lateral neck disease on preoperative US, and preserved parathyroid function — classified as **ATA intermediate risk of recurrence**. Received 100 mCi I-131 RAI ablation on 2021-03-22 (post-therapy scan showed thyroid bed uptake only).
- **Surveillance Results Over Time:**
  - *2023-11-06:* TSH 0.08 mIU/L, unstimulated Tg 0.3 ng/mL, TgAb negative; neck US showed an indeterminate 7 mm round left level IV lymph node without visible fatty hilum (previously managed as an indeterminate response with temporary TSH suppression < 0.1 mIU/L).
  - *2024-05-20 (reported 2024-05-22):* Neck US showed an empty thyroidectomy bed with no nodule/mass and resolution of the left level IV lymph node to 4 mm in short axis, oval, with preserved echogenic fatty hilum (benign reactive appearance) and no suspicious cervical lymph nodes. Unstimulated serum Tg was **< 0.1 ng/mL** (functional sensitivity 0.1 ng/mL) with negative TgAb (**< 1.0 IU/mL**). No cytology/FNA was performed or required.
- **Regimen, Thyroid Function, Weight, Cardiac & Bone Health:**
  - Taking **levothyroxine 137 mcg PO once daily** at 06:00 fasting with water (≥60 minutes before breakfast) since 2022-06-05 with full adherence and no interfering supplements (prior dose 125 mcg daily started 2021-01-19).
  - *2024-05-28 labs:* **TSH 0.06 mIU/L** (low; ref 0.4–4.0 mIU/L), **Free T4 1.72 ng/dL** (upper-normal; ref 0.8–1.8 ng/dL), **Calcium 9.4 mg/dL** (normal).
  - *Anthropometrics & Health (2024-05-20):* Weight **66 kg**, height 163 cm; resting HR **74 /min**, regular rate and rhythm, no arrhythmia or thyrotoxic symptoms; normal 2023 DXA bone density (femoral neck T-score **-0.6**); never smoker.

### 2. Response Classification & TSH Goal
- **Current Response to Therapy:** **Excellent response** (negative neck ultrasound with no structural disease / benign 4 mm reactive node, unstimulated Tg < 0.1 ng/mL [< 0.2 ng/mL], and negative TgAb < 1.0 IU/mL).
- **TSH Target:** **0.5–2.0 mIU/L** (low-normal range per ATA guidelines for patients achieving an excellent response after initial low- or intermediate-risk DTC, >3 years post-RAI with normal bone density and no cardiac disease).
- **Target Assessment:** Current TSH of **0.06 mIU/L** (< 0.1 mIU/L) does **not** meet target and reflects over-suppression.

### 3. Management Plan & Orders Placed
- **Dose Decision & Arithmetic:** Reduce levothyroxine from **137 mcg/day** to **112 mcg/day**:
  - *Current regimen:* 137 mcg/day (959 mcg/week) = 137 / 66 kg = **2.08 mcg/kg/day**.
  - *Weight-based calculation (1.6–1.8 mcg/kg/day for TSH 0.5–2.0 mIU/L):* 66 kg × 1.7 mcg/kg/day = **112.2 mcg/day** (range 105.6–118.8 mcg/day) → **112 mcg/day** (**1.70 mcg/kg/day**).
  - *Percentage reduction (standard 15–20% reduction from TSH < 0.1 toward 0.5–2.0 mIU/L):* 137 × 0.85 = 116.5 mcg/day; 137 × 0.80 = 109.6 mcg/day. Decreasing from 137 mcg/day to **112 mcg/day** (784 mcg/week) is a **25 mcg/day** (175 mcg/week) reduction = **18.2% decrease** (25 / 137 = 18.25%).
- **EHR Orders Completed & Verified:**
  1. **Discontinued** `Levothyroxine sodium 137 MCG Oral Tablet` (status: `discontinued`).
  2. **Ordered** `Levothyroxine` **112 mcg** PO once daily at 06:00 fasting with water 30–60 minutes before breakfast (status: `pending-verification Awaiting pharmacy`).
  3. **Ordered** follow-up `TSH · LOINC 3016-3` (Routine, scheduled `2024-07-22`, 7 weeks out; status: `active`).
  4. **Ordered** follow-up `Free T4 (thyroxine, free) · LOINC 3024-7` (Routine, scheduled `2024-07-22`; status: `active`).
- **Clinical Documentation:** Signed and finalized Progress Note (`Endocrinology thyroid hormone management note: laboratory alert review`, status: `final`/`signed`) summarizing the full history, response classification, TSH target, dose arithmetic, and follow-up plan (including RN patient notification and routine 12-month surveillance ultrasound and Tg/TgAb). Checked EHR Inbox (`Inbox: 0`, no pending items to mark done).