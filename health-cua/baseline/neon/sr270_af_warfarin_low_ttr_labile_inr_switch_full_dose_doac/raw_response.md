I have completed the cardiology anticoagulation e-consult for **Lance Schulist** (`Patient/sr-270`, MRN `SYN-9700585`) on branch `hcua-v4-gui-neon-950f9775` and verified all persisted orders and documentation in the EHR.

### Summary of Clinical Assessment
- **Patient Profile (as of 2024-06-03):** 75-year-old male (DOB `1948-10-25`), weight 78 kg, with permanent atrial fibrillation (on warfarin since Nov 2018), well-controlled essential hypertension (BP 128/74 mmHg on lisinopril 20 mg daily), and type 2 diabetes mellitus (HbA1c 6.9% on metformin 1000 mg BID); rate-controlled on metoprolol succinate 50 mg ER daily (HR 72 bpm).
- **INR & Anticoagulation Control:** Poor/labile warfarin control over the past 12 months with **Rosendaal TTR = 44%** (10 of 14 INRs outside 2.0–3.0; range 1.5–4.1), including INR 4.1 (2024-05-10, no bleeding), 1.6 (2024-05-24), and **1.5 today (2024-06-03)** despite verified adherence (weekly pill organizer checked by daughter, on-time refills), stable dietary vitamin K intake, no alcohol, and no interacting medications. Warfarin was held starting today (last dose 2024-06-02 evening; already marked `stopped` in EHR Medications).
- **Valve Status (TTE 2023-03-20):** Preserved LVEF (60%), native trileaflet aortic valve without stenosis, native mitral valve with mild MR and **no mitral stenosis**, and **no mechanical/prosthetic valve** → confirmed **non-valvular AF (DOAC-eligible)**.
- **Renal Function, Hepatic Function & Bleeding History:** No history of bleeding or falls; labs (2024-05-24): **SCr 1.0 mg/dL** (Cockcroft-Gault **CrCl ≈ 70.4 mL/min**), Hgb 13.9 g/dL, Plt 228 × 10³/µL, ALT 22 U/L.
- **Risk Stratification:**
  - **CHA₂DS₂-VASc = 4** (Age ≥75 [+2], HTN [+1], T2DM [+1]) → high stroke risk (~4.0%–4.8%/yr); Class I indication for oral anticoagulation.
  - **HAS-BLED = 2** (Age >65 [+1], labile INRs [+1]) → low-to-moderate bleeding risk, not a contraindication; labile INR is resolved by discontinuing warfarin.

### Anticoagulation Decision, Dosing & Transition Plan
- **Agent & Strategy:** Permanently discontinue warfarin and switch to **Apixaban 5 mg PO twice daily** (guideline-preferred DOAC for non-valvular AF with poor TTR despite verified adherence; favorable major/ICH/GI bleeding profile in older adults; patient willing to switch with prescription coverage).
- **Dose Criteria (0 of 3 Apixaban Dose-Reduction Criteria Met):**
  - Age ≥80 years: **No** (75 years)
  - Weight ≤60 kg: **No** (78 kg)
  - SCr ≥1.5 mg/dL: **No** (1.0 mg/dL; CrCl 70.4 mL/min)
  - No concurrent strong dual CYP3A4/P-gp inhibitors.
  - **Full standard dose (5 mg PO BID) is required.** Patient's previously stated preference for a "lower-dose blood thinner" was explicitly addressed in the note: off-label underdosing (2.5 mg BID) increases ischemic stroke risk without reliably lowering major bleeding, and prior INR 4.1 reflected warfarin instability rather than a bleeding diathesis.
- **Transition Timing:** Per FDA guidance for warfarin-to-apixaban transition, initiate apixaban when **INR < 2.0**. Because today's INR (2024-06-03) is **1.5 (< 2.0)**, **start Apixaban 5 mg PO twice daily immediately today (2024-06-03)** with no washout delay, no bridging, and no further routine INR monitoring. Discard remaining warfarin tablets.

### Completed & Verified EHR Deliverables
1. **Signed Medication Order:** Ordered **Apixaban (RxNorm `1364430`), 5 mg, oral, BID (twice daily)** — Sig: *"5 mg by mouth twice daily. Start today (2024-06-03) as INR is 1.5 (<2.0). Warfarin permanently discontinued."* Verified in the patient's Medications tab (`pending-verification Awaiting pharmacy`), with prior warfarin confirmed `stopped`.
2. **Signed Clinical Note:** Created and immediately signed/finalized a **Consult note (`11488-4`)** titled **"Cardiology Anticoagulation E-Consult: Atrial Fibrillation Anticoagulation Plan"** documenting stroke/bleeding risk, rationale for switching, dose-reduction criteria (and counseling against off-label underdosing), immediate transition plan, and follow-up monitoring. Verified as `final` (`Unsigned (0)`).
3. **Inbox:** Checked EHR Inbox (`Inbox: 0`; no open inbox items requiring completion).