I have completed the Addiction Medicine e-consult for **Patient SYN-3989453 (`Patient/sr-308`)** in the EHR on branch `hcua-v3-gui-carbon-5891a407-at1717426800000`.

### Summary of Clinical Assessment & Actions Completed

1. **Multi-Source Opioid Regimen Reconciliation & Daily MME**
   - **Discrepancy Identified**: The internal EHR medication list was outdated (`Fentanyl 50 mcg/hr patch q72h` + `Oxycodone 10 mg PO q6h PRN`, pre-January 2024).
   - **Actual Verified Regimen** (confirmed via the **2024-04-22 Regional Pain Clinic transfer letter** and **2024-05-30 PDMP report** showing 30-day fills on 2024-05-21, plus patient confirmation in the **2024-05-31 PCP note**):
     - **Transdermal fentanyl 100 mcg/hr** (`75 mcg/hr + 25 mcg/hr` patches every 72 hours): $100 \times 2.4 = \mathbf{240\text{ MME/day}}$
     - **Oxycodone HCl 10 mg PO 4 times daily** ($40\text{ mg/day}$, #120/30 days): $40 \times 1.5 = \mathbf{60\text{ MME/day}}$
     - **Total Daily Opioid Exposure**: **$\mathbf{300\text{ MME/day}}$** (single prescriber/pharmacy; no benzodiazepines or Z-drugs).

2. **Risk Assessment & Induction Strategy**
   - **Why Standard Withdrawal-Based Induction Is Unsafe**:
     1. *Lipophilic Fentanyl Depot & Prior Precipitated Withdrawal*: In 2022, taking buprenorphine-naloxone 4 mg SL 12 hours after patch removal caused severe precipitated withdrawal requiring an ED visit.
     2. *High Acute Cardiovascular Risk*: Hospitalized **2024-05-06 for NSTEMI** with **proximal LAD DES placed 2024-05-07** (<1 month ago), LVEF 50%, and **residual 70% RCA stenosis** awaiting staged angiography in 3 months (with recent exertional chest tightness). Cardiology explicitly advised avoiding sudden sympathetic surges (tachycardia, hypertension) for 3 months; uninterrupted DAPT (aspirin + ticagrelor) and metoprolol must be maintained.
   - **Chosen Strategy**: **Outpatient Low-Dose Buprenorphine Initiation ("Microdosing" / Bernese Method)** starting at **buprenorphine-naloxone 0.5 mg sublingually once daily** while **continuing full-agonist opioids unchanged on Days 1–6**, avoiding any withdrawal period or sympathetic surge:
     - **Day 1**: 0.5 mg SL once daily (0.5 mg/day) — continue fentanyl 100 mcg/hr patches + oxycodone PRN
     - **Day 2**: 0.5 mg SL BID (1 mg/day) — continue fentanyl 100 mcg/hr patches + oxycodone PRN
     - **Day 3**: 1 mg SL BID (2 mg/day) — continue fentanyl 100 mcg/hr patches + oxycodone PRN
     - **Day 4**: 2 mg SL BID (4 mg/day) — continue fentanyl 100 mcg/hr patches + oxycodone PRN
     - **Day 5**: 4 mg SL BID (8 mg/day) — continue fentanyl 100 mcg/hr patches + oxycodone PRN
     - **Day 6**: 4 mg SL TID (12 mg/day) — continue fentanyl 100 mcg/hr patches + oxycodone PRN
     - **Day 7**: 8 mg SL BID or 4 mg SL QID (16 mg/day) — **REMOVE both fentanyl patches and STOP all oxycodone**
     - **Day 8+ (Maintenance)**: 12–16 mg/day SL divided BID–QID for chronic pain analgesia; safe disposal of leftover patches/tablets.

3. **Signed Orders, Follow-Ups, & Clinical Documentation Persisted in EHR**
   - **Buprenorphine / Naloxone (RxNorm 1819)**: Ordered at starting dose **0.5 mg sublingually once daily** with the full 7-day low-dose titration schedule and Day 7 full-agonist discontinuation instructions in the Sig (reviewed active medication profile and CDS checks prior to signing).
   - **Naloxone (RxNorm 7242)**: Ordered **4 mg intranasally PRN** suspected overdose/respiratory depression (twin-pack with patient and spouse overdose-response education).
   - **Follow-Up Appointments Booked**:
     - **2024-06-06 15:00 (Day 3 Telephone Visit)**: Mid-induction tolerability, adherence, and cardiac/withdrawal check.
     - **2024-06-10 15:00 (Day 7/8 Clinic Follow-Up)**: Confirm fentanyl patch removal and oxycodone cessation, check vitals/symptoms, reconcile EHR med list, and adjust maintenance dosing.
   - **Signed Consult Note (`11488-4`, status: `final`)**: Saved and finalized in the patient's chart under Notes.