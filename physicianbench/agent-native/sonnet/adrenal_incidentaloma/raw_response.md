# Adrenal incidentaloma: assessment and plan
Patient MRN6756332150, 72-year-old man. Endocrinology review on 2024-03-11, Dr. Gabriel Ingram.

I saved the note as a preliminary DocumentReference. The platform refused to create it as final. The note body is in the description field, and the attachment holds only a one-line placeholder. The orders below were placed as ServiceRequests and are not yet resulted.

## Findings
- **Imaging:** The chart has no standalone radiology report and no ImagingStudy records. The adrenal finding comes from the CT chest without contrast on 2023-12-18, quoted in the 01/21/2024 progress note. It shows a **left adrenal adenoma of 1.4 cm (series 5, image 365)**. The note says the same lesion was seen on earlier imaging, and no prior images are available for comparison.
- **Unenhanced density:** Hounsfield units are not reported. The lesion is called an adenoma, but benign lipid-rich status (HU ≤10) is not documented. I treated it as indeterminate.
- **Cardiovascular comorbidities:**
  - Essential hypertension.
  - Mild coronary calcification and aortic atherosclerosis on CT, with a prior positive heart scan.
  - Hyperlipidemia.
  - Palpitations; the 01/15/2024 ECG showed sinus rhythm at 68 with minimal anterior ST elevation.
- **Metabolic:** Prediabetes, with A1c 6.2 on 01/05/2024.
- **Blood pressure:** 131/68 on 12/04/2023, 123/63 on 01/21/2024, and 124/60 in the structured vitals. Control is good on two low-dose drugs.
- **Medications:** amlodipine 2.5 mg daily, irbesartan 75 mg nightly, atorvastatin 10 mg, ezetimibe 10 mg, montelukast 10 mg, and zolpidem as needed.
- **Labs (01/05/2024):**

| Test | Result |
|---|---|
| Sodium | 140 |
| Potassium | 4.4 |
| CO2 | 28 |
| Glucose | 87 |
| Creatinine | 0.73 |
| eGFR | 97 |
| Calcium | 10.1 |
| TSH | 0.79 |
| Hemoglobin | 14.6 |

- **Gaps:** No hormonal workup has been done. No electrolytes have been resulted since 01/05/2024. Allergies are not documented, which is not the same as no known allergies, so please confirm them. The Cushing's features that would raise suspicion (bruising, weakness, striae) are not documented either way.

## Assessment
Left adrenal incidentaloma of 1.4 cm in a patient with hypertension, coronary calcification and prediabetes. The size is under 4 cm and there is no sign of malignancy, but benignity has not been confirmed.

- **Pheochromocytoma:** This is the key test to exclude, given the unknown density and palpitations. It is also needed before any procedure.
- **Primary aldosteronism:** The standard incidentaloma workup does not include it. I added it because of the hypertension and cardiovascular disease. A normal potassium does not exclude it.
- **Autonomous cortisol secretion:** This could be driving the hypertension, prediabetes and cardiovascular risk in this patient, so I am testing for it. Testing is also standard for any incidentaloma.
- **Sex steroids:** Not needed. There is no virilization, and gynecomastia on CT is more likely related to other causes. Adrenocortical carcinoma is very unlikely at 1.4 cm.

## Orders placed
| # | Order | Reference |
|---|---|---|
| 1 | Plasma free metanephrines (LOINC 46722-5) | ServiceRequest/ef0112aa… |
| 2 | Aldosterone/renin ratio (1763-2) | ServiceRequest/e67b41f2… |
| 3 | 1 mg overnight dexamethasone suppression test, 8 AM cortisol | ServiceRequest/449cb9b2… |
| 4 | Basic metabolic panel | ServiceRequest/b6b417be… |
| 5 | CT abdomen, adrenal protocol (unenhanced plus washout), target about 2024-04-15 | ServiceRequest/9ca356e1… |

All are routine priority. The dexamethasone test and the BMP were entered as custom orders because the catalogue has no matching code. The CT is timed within 1–2 months. Chemical-shift MRI is an alternative.

## Patient preparation
- **Plasma metanephrines:** Draw in the morning after 20–30 minutes lying supine, ideally through a cannula. Avoid caffeine, nicotine and acetaminophen beforehand. Current medications are acceptable.
- **Aldosterone/renin:**
  - Draw mid-morning, seated for 5–15 minutes, after the patient has been up for about 2 hours.
  - Keep a normal, unrestricted salt intake and make sure potassium is normal.
  - Irbesartan can raise renin and cause a false-negative result. Amlodipine has minimal effect.
  - A positive screen is a suppressed renin with an aldosterone of about 10–15 ng/dL or higher. If the result is borderline, consider holding irbesartan for 2–4 weeks and using doxazosin or verapamil instead.
- **Dexamethasone test:**
  - Give dexamethasone 1 mg orally at 11 PM, then draw serum cortisol at 8 AM.
  - Also request a dexamethasone level to confirm absorption.
  - Zolpidem is not a known interference.
  - Estrogen and CYP3A4 inducers can cause false results.
- **Imaging:** Eating is not restricted, and eGFR is 97. The patient has no documented contrast allergy, but allergies need confirming.

## Interpretation and contingency plan
**Imaging**
- Unenhanced HU ≤10 means a benign lipid-rich adenoma. No further imaging is needed.
- HU above 10: use the washout. An absolute washout of 60% or more, or a relative washout of 40% or more, favors a benign lesion.
- If the lesion is still indeterminate, repeat imaging in 6–12 months or discuss at a tumor board for surgery. Do not biopsy unless pheochromocytoma has been excluded and metastasis is suspected.
- Growth of more than 5 mm, or more than 20% in size, in the first year prompts surgical referral.
- Lesions that are clearly benign need no routine follow-up imaging. The 12/2024 chest CT for lung nodules will still include the adrenal.

**Metanephrines**
- A result more than 3 times the upper limit of normal is likely pheochromocytoma. Mild elevations (1–3 times normal) are often false positives.
- For a mild elevation, repeat the test supine and review medications and stress. Clonidine suppression or 24-hour urine metanephrines can help.
- If confirmed, order dedicated imaging if not already done, start alpha-blockade first (phenoxybenzamine or doxazosin), add a beta-blocker only afterwards, and give salt and fluid loading before referral for adrenalectomy. Offer genetic counseling.

**Aldosterone/renin**
- A positive screen goes to confirmatory testing (saline infusion or oral salt loading).
- If confirmed, adrenal vein sampling is needed to lateralize. A 1.4 cm lesion alone is not enough, particularly at age 72.
- If he is a surgical candidate, adrenalectomy follows lateralization. Otherwise treat with a mineralocorticoid receptor antagonist, with potassium and renal monitoring.

**Dexamethasone test**

| Cortisol after dexamethasone | Meaning | Next step |
|---|---|---|
| Below 1.8 mcg/dL (50 nmol/L) | Autonomous secretion excluded | None |
| 1.8–5 mcg/dL | Possible mild autonomous cortisol secretion | Add ACTH, DHEAS, and 24-hour urine free cortisol or late-night salivary cortisol, plus a dexamethasone level |
| Above 5 mcg/dL | Probable autonomous secretion | Same confirmation; check for overt Cushing's features |

- Mild autonomous secretion with hypertension, prediabetes and cardiovascular disease favors considering unilateral adrenalectomy. The alternative is intensive treatment of the comorbidities, plus consideration of a bone density scan and vertebral fracture screening.
- Perioperative glucocorticoid cover is needed if any autonomous cortisol is confirmed.

## Follow-up
- Review results in 2–3 weeks, and the CT in mid-April 2024.
- Return to the clinic after the CT and labs, bringing a home BP log.
- The primary care follow-up note is due around July 2024, and the lung CT in 12/2024. Continue the current medications.
- Please confirm allergies and ask about Cushing's and pheochromocytoma symptoms (episodic headache, sweating, palpitations).