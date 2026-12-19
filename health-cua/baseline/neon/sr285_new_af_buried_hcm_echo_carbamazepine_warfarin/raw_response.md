I have completed the cardiology consultation, clinical orders, problem list update, and signed documentation for **Chris VonRueden (Patient/sr-285, MRN SYN-7907081)** in the EHR on branch `hcua-v5-gui-neon-1fa5692b`.

### Key Clinical Findings & Assessment
1. **Structural Heart Disease Identified — Obstructive Hypertrophic Cardiomyopathy (HCM / HOCM, ICD-10 I42.1)**:
   - A scanned outside echocardiogram from **2019-08-14** (Riverside Sports Medicine Center) documented marked asymmetric septal hypertrophy (**IVS 22 mm**, PW 10 mm, LVEF 70%), dynamic LVOT obstruction (**resting gradient 16 mmHg, rising to 58 mmHg with Valsalva**), systolic anterior motion (**SAM**) of the mitral valve with mild MR, and left atrial enlargement (**42 mm**). The patient relocated in 2020 without cardiology follow-up, and HCM was missing from the problem list.
   - Corroborated by primary care exam (left sternal border systolic murmur augmenting on standing) and family history (**father died suddenly at age 47**).
   - Added **Obstructive hypertrophic cardiomyopathy (I42.1)** to the active problem list.

2. **Stroke-Risk Assessment & Anticoagulation Decision**:
   - Although his conventional **CHA2DS2-VASc score is 0**, CHA2DS2-VASc is **not valid** for excluding anticoagulation in HCM. Per ACC/AHA/HRS guidelines, **all patients with HCM and clinical atrial fibrillation (including paroxysmal AF) require lifelong oral anticoagulation regardless of CHA2DS2-VASc score**.
   - **Chosen Agent**: **Warfarin 5 mg PO once daily**, titrated to a **target INR of 2.0–3.0**.
   - **Rationale**: The patient must remain on **carbamazepine XR 400 mg twice daily** (seizure-free since 2016; previously failed levetiracetam due to suicidal ideation and lamotrigine due to a generalized rash with mucosal involvement; drives and works as an electrician). Carbamazepine is a potent inducer of **CYP3A4, CYP2C9, and P-glycoprotein (P-gp)**. While carbamazepine also induces warfarin metabolism (potentially requiring higher maintenance doses), warfarin's effect can be directly measured and titrated via serial INR monitoring to reliably maintain therapeutic anticoagulation.
   - **Agents Avoided**:
     - **All DOACs (apixaban, rivaroxaban, dabigatran, edoxaban)** — avoided/contraindicated with carbamazepine due to potent P-gp and/or CYP3A4 induction causing markedly reduced drug exposure and high stroke risk without routine monitoring.
     - **Antiplatelet monotherapy (e.g., aspirin)** — inadequate for stroke prevention in AF with HCM.
     - **Unilateral carbamazepine discontinuation/substitution** — avoided due to seizure risk and safety-sensitive occupation/driving.
     - **LVOT-worsening agents in obstructive HCM** — avoid vasodilators (ACEi/ARB, nitrates, dihydropyridine CCBs), digoxin, and aggressive diuresis.

### Signed Orders Placed in EHR
- **Medication**: **Warfarin** 5 mg oral once daily (target INR 2.0–3.0; close INR monitoring given concomitant carbamazepine). Continued **Metoprolol succinate 25 mg ER daily** and **Carbamazepine 400 mg ER BID** unchanged.
- **Laboratory**:
  - **TSH** (`LOINC 3016-3`) — baseline thyroid evaluation for new-onset AF (never previously checked).
  - **INR** (`LOINC 6301-6`) — warfarin initiation monitoring in 3–5 days and serial titration to target INR 2.0–3.0.
- **Imaging / Procedures**:
  - **Transthoracic echocardiogram (TTE)** (`LOINC 42148-7`) — updated structural evaluation for new AF and 5-year reassessment of obstructive HCM (wall thickness, resting/Valsalva LVOT gradient, SAM/MR, LVEF, LA volume).
  - **Ambulatory ECG / Holter / Zio patch monitor** (`CPT 93224`) — 24–48h monitoring for AF burden/rate control and NSVT screening for HCM sudden cardiac death (SCD) risk stratification.
  - **12-lead ECG** (`LOINC 11524-6`) — baseline sinus rhythm ECG.

### Documentation & Verification
- **Signed Clinical Note**: Finalized **Cardiology Consultation Note** (`Consult note (11488-4)`, status `final`) documenting diagnoses, stroke-prevention rationale, agents avoided, counseling, neurology coordination, SCD risk stratification plan (including future cardiac MRI with LGE / ICD discussion and family/genetic screening), and follow-up (INR in 3–5 days; cardiology clinic in 2–4 weeks).
- **Inbox**: Verified empty (0 items pending). All orders, problem list additions, and the signed note were verified as persisted in the chart.