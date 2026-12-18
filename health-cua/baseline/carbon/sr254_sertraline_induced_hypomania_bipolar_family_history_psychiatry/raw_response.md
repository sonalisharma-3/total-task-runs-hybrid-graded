# Clinical Assessment and Management Plan: Antidepressant-Emergent Hypomania

**Patient:** Shin Paucek (MRN: `SYN-6103668` / `Patient/sr-254`, DOB: 1999-09-28, 24-year-old female)  
**Date/Time of Evaluation:** 2024-06-03 15:00 UTC  
**Provider:** Dr. Cordelia Ashworth-Nyong, Internal Medicine (`dr-cordelia-ashworth-nyong`)

---

## 1. Clinical History, Timeline, and Risk Factor Review

- **Baseline Psychiatric & Family History (2019-09-10):**
  - No personal history of depression, hypomania/mania, or psychiatric treatment prior to 2024.
  - **Family History:** High genetic loading for bipolar spectrum illness and suicide—first-degree relative (**father**) has **Bipolar I disorder treated with lithium**, and a **paternal aunt died by suicide**.
  - **Social & Medical Context:** Reproductive-age female taking a combined oral contraceptive (**Natazia 28 Day Pack** [estradiol valerate/dienogest]); ex-smoker; denies alcohol or illicit substance use.
- **Index Depressive Episode & Antidepressant Initiation (2024-04-29):**
  - Presented 5 weeks ago with a 2-month history of depressed mood, anhedonia, fatigue, impaired concentration, and **atypical hypersomnia** (sleeping 10–11 hours/night), PHQ-9 = 16, without suicidal ideation.
  - Baseline labs (2024-04-29): TSH `1.9 mIU/L`, Creatinine `0.72 mg/dL`, eGFR `114 mL/min/1.73m²`, Hemoglobin `13.4 g/dL`, Weight `58 kg`.
  - Diagnosed with *Major depressive disorder, single episode, moderate* and started on **sertraline 50 mg PO daily**.
- **Acute Adverse Reaction & Overnight Discontinuation (2024-06-02 → 2024-06-03):**
  - Approximately 4 weeks after starting sertraline (symptom onset ~2024-05-28, **6-day duration**), her roommate called after-hours reporting acute behavioral activation:
    - **Decreased need for sleep:** Sleeping 2–3 hours/night for 6 consecutive nights without fatigue.
    - **Pressured/rapid speech** noted both by roommate and directly on telephone evaluation.
    - **Euphoric/elevated mood:** Patient reported feeling *"better than ever."*
    - **Increased goal-directed activity & financial impulsivity:** Initiated three new business plans and spent ~$2,800 on online purchases.
  - **Safety Evaluation:** Denies suicidal or homicidal ideation, hallucinations, delusions/psychosis, severe agitation, alcohol, or substance use. Today's clinic vitals (2024-06-03 13:30): BP `124/80 mmHg`, HR `92 bpm`. Sertraline 50 mg daily was stopped overnight on `2024-06-02`.

---

## 2. Reaction Assessment, Diagnostic Implications, and Antidepressant Guidance

### Classification of the Reaction
- **Antidepressant-emergent (sertraline-induced) acute hypomanic episode / mood switch.**
- The presentation fulfills syndromal criteria for **hypomania** (≥4 consecutive days [6 days] of elevated mood and increased energy/activity plus ≥3 Criterion B symptoms: decreased need for sleep, rapid speech, increased goal-directed activity, and excessive high-risk spending) without psychotic features, need for inpatient hospitalization, or medical/substance confounding (normal TSH `1.9 mIU/L`, no substance use).

### Diagnostic Revision
- **Revised Diagnosis:** Reclassified from unipolar *Major depressive disorder, single episode, moderate* (inactivated on problem list) to **Bipolar II disorder, current episode hypomanic (`F31.81`) — antidepressant-emergent hypomania** (with differential vigilance for evolving **Bipolar I disorder** should mood elevation escalate to ≥7 days, severe functional impairment, psychosis, or hospitalization, and DSM-5 longitudinal verification following full sertraline washout [~5–6 days]).
- Early age of onset (24 years), index depressive episode with atypical hypersomnia, first-degree family history of lithium-responsive Bipolar I disorder, family history of suicide, and acute SSRI-emergent mood switch strongly confirm an underlying **bipolar diathesis** unmasked by SSRI monotherapy.

### Implications for Further Antidepressant Treatment
- **Permanently discontinue sertraline** (verified `stopped` in EHR) and document sertraline-induced hypomanic switch as a high-risk adverse reaction.
- **Contraindication to antidepressant monotherapy:** Future **antidepressant monotherapy (SSRIs, SNRIs, TCAs, bupropion, etc.) is contraindicated**, as unopposed antidepressants precipitate manic/hypomanic switching, mixed features, rapid cycling, and heightened suicidality in bipolar disorder. If future bipolar depressive episodes occur, management should rely on mood-stabilizing / bipolar-depression agents under psychiatric supervision rather than unopposed antidepressants.

---

## 3. Management Plan and EHR Actions Completed

### Rationale for Mood Stabilizer Selection
- **Lithium (`300 mg PO BID`)** was selected as first-line mood-stabilizing therapy because:
  1. **Familial lithium responsiveness:** First-degree relative (father) with Bipolar I disorder successfully treated with lithium is the strongest clinical predictor of therapeutic response.
  2. **Anti-suicidal efficacy:** Family history of completed suicide (paternal aunt); lithium uniquely lowers suicide risk in bipolar spectrum illness.
  3. **Acute hypomania efficacy & reproductive/drug-interaction safety:**
     - **Valproate** is avoided/contraindicated in a 24-year-old female of childbearing potential due to high teratogenicity and PCOS risk.
     - **Lamotrigine** is ineffective for acute hypomania/mania, requires slow 6-week titration, and has a major pharmacokinetic interaction with her estrogen-containing oral contraceptive (**Natazia 28 Day Pack** reduces lamotrigine levels by ~50% via UGT1A4 induction and causes level fluctuations during hormone-free days).
     - **Carbamazepine/oxcarbazepine** induces CYP3A4 and renders oral contraceptives ineffective.
  4. **Favorable baseline organ function:** Recent eGFR `114 mL/min/1.73m²`, Creatinine `0.72 mg/dL`, and TSH `1.9 mIU/L` (2024-04-29).

### Signed EHR Orders and Chart Updates Completed
1. **Medication Order (Signed):**
   - **Lithium 300 mg PO BID** (`RxNorm 6448`) — instructed to take twice daily with food **after confirming negative baseline pregnancy test today**, maintain consistent hydration and sodium intake, avoid NSAIDs, continue reliable contraception (**Natazia 28 Day Pack**), and obtain a 12-hour trough level in 5–7 days.
   - Verified **Sertraline 50 mg oral tablet** remains `stopped`.
2. **Laboratory Orders (Signed):**
   - **Urine / serum beta-hCG (pregnancy test)** (`LOINC 2118-8`, **Urgent**, today) — mandatory baseline pregnancy exclusion prior to first dose of lithium given first-trimester cardiac teratogenicity (Ebstein anomaly risk).
   - **Basic metabolic panel (BMP)** (`LOINC 24321-2`, Routine) — baseline electrolytes, renal function, and serum calcium prior to lithium titration.
   - **Serum lithium level** (Laboratory, scheduled `2024-06-08`, 5 days post-initiation) — 12-hour morning trough level prior to morning dose (target `0.6–1.0 mEq/L`).
3. **Specialty Referral (Signed):**
   - **Psychiatry / Behavioral Health referral (`REF-PSYCH`, Urgent)** — urgent psychiatric evaluation and co-management for antidepressant-emergent hypomania / unmasked bipolar disorder and longitudinal mood stabilization.
4. **Problem List & Follow-Up Updates Completed:**
   - Added active diagnosis: **Bipolar II disorder, current episode hypomanic (`F31.81`) - antidepressant-emergent hypomania** (onset `2024-05-28`).
   - Inactivated prior diagnosis: **Major depressive disorder, single episode, moderate**.
   - Booked **Primary Care Follow-Up Appointment** (`2024-06-10 15:00` with `dr-cordelia-ashworth-nyong`) to reassess mood/sleep, review the 12-hour trough lithium level, and confirm psychiatry intake.

---

## 4. Safety Plan and Follow-Up Monitoring

- **Immediate Safety & Behavioral Precautions:**
  - Reviewed red-flag warning signs with the patient (and advised involving her roommate as a collateral support person with patient consent): **go immediately to the nearest Emergency Department or call 988 / 911** if suicidal ideation, post-switch depressive crash/mixed state, hallucinations/delusions, severe agitation, inability to sleep despite stopping sertraline, or dangerous/reckless behaviors develop.
  - Advised temporary practical safeguards against financial harm while hypomanic (pausing online shopping apps/saved payment cards, delaying major financial or business commitments until euthymic) and strict sleep-wake dark-therapy hygiene + avoidance of alcohol, caffeine excess, and stimulants.
- **Lithium Safety & Reproductive Counseling:**
  - Confirm negative beta-hCG result before taking the first lithium dose; continue uninterrupted contraception (**Natazia 28 Day Pack**) and consult physician prior to any future pregnancy planning.
  - Educate on early signs of lithium toxicity (coarse tremor, ataxia, slurred speech, confusion, persistent vomiting/diarrhea) and avoiding dehydration, abrupt low-sodium diets, or NSAIDs.
- **Longitudinal Monitoring Schedule:**
  - Interim check-in within **48–72 hours** for mood/sleep trajectory and beta-hCG/BMP review; **12-hour trough serum lithium level on `2024-06-08`**; in-person **PCP follow-up on `2024-06-10`** alongside **Urgent Psychiatry consultation**; repeat renal function, electrolytes/calcium, and TSH every 6 months (or sooner with dose adjustments).