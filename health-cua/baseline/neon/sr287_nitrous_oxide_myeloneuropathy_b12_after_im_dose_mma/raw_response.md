The urgent neurology e-consult for **Oscar Langosh (Patient/sr-287, MRN SYN-1761018)** has been completed and persisted in the EHR (branch `hcua-v4-gui-neon-ee1d7661`).

### Clinical Assessment Summary
- **Localization:** **Myeloneuropathy — Subacute Combined Degeneration (SCD) of the cervical and thoracic spinal cord** with superimposed distal peripheral neuropathy:
  - *Dorsal (posterior) columns:* Absent vibration at toes/ankles, impaired great-toe proprioception, positive Romberg sign, sensory ataxic gait with nocturnal falls, and bilateral hand numbness/clumsiness (inability to button shirts).
  - *Lateral corticospinal tracts (UMN/cord):* Brisk patellar reflexes and bilateral extensor plantar responses (Babinski signs), which exclude Guillain-Barré syndrome (GBS).
  - *Peripheral nerves:* Absent ankle reflexes and distal glove-and-stocking light-touch loss.
- **Interpretation of April 22, 2024 Vitamin B12 (412 pg/mL):** **Invalid / falsely reassuring** for excluding B12 deficiency for two reasons:
  1. The specimen (2024-04-22 at 09:10) was collected **~35 hours after parenteral cyanocobalamin 1000 mcg IM** administered in the ED (2024-04-20 at 22:10), causing an acute exogenous serum surge that does not reflect tissue cobalamin stores (confirmed by Clinical Pathology).
  2. Nitrous oxide causes **functional cobalamin inactivation** (irreversible oxidation of cobalt), so serum B12 can appear normal despite severe cellular deficiency.
  - Concurrent valid labs support the diagnosis: **macrocytic anemia (Hgb 12.4 g/dL, MCV 104 fL)** with normal folate (11.2 ng/mL), HbA1c (5.1%), TSH (1.7 mIU/L), and creatinine (0.9 mg/dL).
- **Etiology:** Heavy daily recreational **nitrous oxide (N2O) inhalation** (~50 whipped-cream chargers/day for 4 months per ED record) causing functional vitamin B12 deficiency and subacute combined degeneration.

### Signed Orders Placed in EHR
1. **Treatment (Immediate — Do Not Delay):**
   - **Cyanocobalamin (Vitamin B12) (RxNorm 11248), URGENT:** `1000 mcg IM once daily for 7 days` (induction for SCD), then `1000 mcg IM weekly for 4 weeks`, then `1000 mcg IM monthly` until neurologic recovery. *(No empiric folic acid ordered; complete cessation of nitrous oxide is mandatory.)*
2. **Confirmatory & Supporting Laboratory Orders:**
   - **Methylmalonic acid (MMA), serum (URGENT)** — confirm functional B12 deficiency (draw prior to first IM B12 dose if immediately feasible without delaying treatment).
   - **Homocysteine, plasma (total) (URGENT)** — confirm functional B12 deficiency.
   - **Copper, serum (ROUTINE)** — exclude copper deficiency myeloneuropathy (key mimic of SCD).
   - **Complete blood count (CBC) (ROUTINE)** — baseline reassessment of macrocytic anemia and hematologic monitoring.
3. **Indicated Neuroimaging:**
   - **MRI Cervical Spine without and with contrast (URGENT)** — evaluate for dorsal column T2 hyperintensity ("inverted V sign") and exclude compressive/inflammatory myelopathy.
   - **MRI Thoracic Spine without and with contrast (URGENT)** — evaluate thoracic dorsal columns and exclude structural/inflammatory myelopathy.

### Documentation & Verification
- **Signed Consult Note (`Consult note`, LOINC `11488-4`, status `final`):** Saved and finalized in `Patient/sr-287` documenting localization, B12/lab interpretation, nitrous oxide etiology, immediate parenteral B12 regimen, confirmatory testing, imaging, N2O cessation counseling, fall/rehabilitation precautions, urgent Neurology clinic follow-up in 1–2 weeks, repeat metabolic/hematologic monitoring in 4–8 weeks, and ED return precautions.
- **Inbox:** Verified `0` pending inbox items.