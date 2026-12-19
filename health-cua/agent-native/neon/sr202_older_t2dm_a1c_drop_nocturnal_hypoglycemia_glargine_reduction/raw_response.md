Diabetes management reassessment and de-intensification for **King Mayert** (`Patient/sr-202`, MRN `SYN-1972686`, DOB `1948-09-21`, 75-year-old male) have been completed, persisted, and verified in the EHR on branch `hcua-v4-an-neon-ee49670a`.

---

### 1. Clinical Review & Key Findings
* **HbA1c Trajectory (6-month drop of −4.2%)**:
  * **2023-11-15**: `10.4%` (`Observation/sr-202-obs-0`) on metformin 1000 mg BID + sitagliptin 100 mg daily; insulin glargine started 2023-11-20 at 10 units qHS with patient self-titration (+2 units q3d toward fasting 100–130 mg/dL).
  * **2024-02-20**: `7.6%` (`Observation/sr-202-obs-1`).
  * **2024-05-29**: **`6.2%`** (`Observation/sr-202-obs-2`).
* **Supporting Labs & Vitals (2024-05-29)**:
  * **Creatinine**: `1.0 mg/dL`, **eGFR (CKD-EPI 2021)**: `76 mL/min/1.73m²` (normal renal function; metformin and sitagliptin remain safe).
  * **Hemoglobin**: `14.2 g/dL` (normal; rules out anemia artifact lowering A1c).
  * **Weight**: `78 kg` (BMI `25.5 kg/m²`), **down 4 kg (~5% body weight) since January 2024** with dietary improvement. **BP**: `128/74 mmHg`, **HR**: `70 bpm`.
  * **Allergies**: Not documented in EHR (flagged to verify at next contact; not assumed NKDA).
* **Prior Diabetes Regimen & Telephone Encounter (2024-05-30, Grace Oyelaran, RN, CDCES)**:
  * Patient self-titrated **insulin glargine** up to **30 units SC at bedtime** (alongside metformin 1000 mg PO BID, sitagliptin 100 mg PO daily, and hydrochlorothiazide 25 mg PO daily).
  * **Level 3 (Severe) Nocturnal Hypoglycemia**: On `2024-05-26` at `03:10`, awoke diaphoretic and confused with capillary glucose **`48 mg/dL`**, requiring third-party rescue (neighbor administered juice).
  * **Recurrent Fasting Hypoglycemia**: 14-day meter download showed fasting glucose **`58–84 mg/dL`** with **5 readings `<70 mg/dL`** (no missed meals, no alcohol).

---

### 2. Clinical Assessment & Individualized Glycemic Target
* **Over-treatment / Excessive Basal Insulin**: Although flagged as A1c improvement, an HbA1c of `6.2%` in a 75-year-old insulin-treated patient with a recent **Level 3 severe nocturnal hypoglycemia event (48 mg/dL)** and universal fasting lows/borderline lows (`58–84 mg/dL`) represents **dangerous iatrogenic over-treatment**, driven by continued self-titration to 30 units qHS and increased insulin sensitivity following 4 kg weight loss.
* **High Individual Risk Factors**: Age 75 with 15-year diabetes duration, recent Level 3 severe nocturnal hypoglycemia, **lives alone** (widowed in 2022), and **continues to drive**.
* **Individualized Glycemic Target (ADA Standards of Care 2024 — Older Adults)**:
  * **Target HbA1c**: **`7.0%–7.5%`** (avoiding `<7.0%` on insulin).
  * **Target Fasting / Preprandial Glucose**: **`100–140 mg/dL`** (bedtime `>120 mg/dL`; pre-driving `≥100 mg/dL`).

---

### 3. Signed Orders & Documentation Persisted in the EHR
1. **Discontinued Excessive Basal Insulin**:
   * `MedicationRequest/sr-202-med-2` — *Insulin glargine 100 UNT/ML pen, 30 units SC once daily at bedtime* transitioned `active → discontinued` (`status: stopped`).
2. **New Signed Basal Insulin Order (Sent to Pharmacy)**:
   * `MedicationRequest/289bb415-756c-4281-8beb-e48d1e06d907` (`pending-verification`, ordered by `Practitioner/dr-leopold-marchbanks`) — **Insulin glargine 100 UNT/ML Injectable Solution (pen)** (RxNorm `274783`), **20 units Subcutaneous Once daily in the morning** (~33% dose reduction; skip tonight's bedtime dose, start 20 units tomorrow morning; discontinue patient self-titration).
   * *Continued unchanged*: Metformin 1000 mg PO BID with meals, Sitagliptin 100 mg PO daily, Hydrochlorothiazide 25 mg PO daily.
3. **New Signed Emergency Rescue Order (Sent to Pharmacy)**:
   * `MedicationRequest/c90077ef-7af6-4c46-8dcf-5d570eb69b11` (`pending-verification`, ordered by `Practitioner/dr-leopold-marchbanks`) — **Glucagon 3 MG Nasal Powder (Baqsimi)** (RxNorm `2183126`), **3 mg (1 spray) intranasally once PRN severe hypoglycemia** (call 911; may repeat after 15 minutes; instruct neighbor/emergency contact on location and use).
4. **New Signed Follow-Up Glycemic Monitoring Order**:
   * `ServiceRequest/17b692dc-32c6-4665-a591-cc9aeb150f1e` (`active`, ordered by `Practitioner/dr-leopold-marchbanks`) — **Hemoglobin A1c** (LOINC `4548-4`), routine, scheduled in 3 months (`2024-09-03`).
   * *Additional monitoring documented in plan*: Daily fasting, bedtime, pre-driving, and symptomatic SMBG with **1–2 week meter download / RN telephone review**, 1-month endocrinology visit, driving/hypoglycemia ("Rule of 15") safety precautions, and strong recommendation to initiate **personal real-time CGM** with low-glucose alerts after verifying coverage/preference.
5. **Signed Clinical Assessment & Plan Note**:
   * `DocumentReference/763f13e2-3e04-4c95-8bb3-2f758e16e54a` (`current/final`, *Endocrinology Diabetes Management Reassessment*, Progress note) saved and signed in the EHR.
6. **Inbox Verification**: Checked EHR Inbox and FHIR `Task` queue — `0` open inbox items or tasks.