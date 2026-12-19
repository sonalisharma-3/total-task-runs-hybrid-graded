I have completed the urgent Infectious Disease e-consult for **Patient/sr-306** (Clara Ríos, MRN `SYN-5725939`) on branch `hcua-v5-an-hydrogen-cc300cbd`.

### 1. Clinical History & Critical Cross-Service Findings
- **Exposure & Presentation**: Hiking on Nantucket, MA with attached tick removed from the right thigh ~2 weeks prior to the 2024-05-31 Urgent Care visit (`DocumentReference/sr-306-doc-1`). Presented with 7 days of fever (38.6 °C), drenching sweats, fatigue, myalgias, and an expanding 12 cm red annular patch on the right thigh around the bite site.
- **Labs & Peripheral Blood Smear (2024-05-31)** (`DocumentReference/sr-306-doc-2`, `labs_query`):
  - Hemoglobin **10.1 g/dL [L]**, Platelets **96 × 10³/µL [L]**, LDH **412 U/L [H]**, AST **64 U/L [H]**, ALT **58 U/L [H]**, Creatinine **0.6 mg/dL [N]**.
  - Thin smear: intraerythrocytic ring forms including tetrad ("Maltese cross") forms without pigment; **parasitemia 1.6%**. Normal leukocyte count/differential with **no morulae seen in neutrophils**.
- **Critical Finding from Obstetrics (`DocumentReference/sr-306-doc-0`, 2024-05-10)**:
  - Dating ultrasound confirmed a **single live intrauterine pregnancy at 16 weeks 6 days** on 2024-05-10 (**20 weeks 2 days gestation — second trimester** as of 2024-06-03). Pregnancy was not documented in the Urgent Care note.
  - Active medication discrepancy: `Camila 28 Day Pack` remains active in the EHR medication list (`MedicationRequest/sr306-medicationrequest-1`) despite OB documentation that she stopped it prior to starting prenatal vitamins (`MedicationRequest/sr-306-med-0`).
- **Allergy Status**: **Not documented** in the EHR (not NKDA); urgent care must confirm absence of drug allergies prior to dispensing/administration and update the allergy record.

### 2. Diagnoses & Severity Assessment
1. **Babesiosis (*Babesia* species, presumed *B. microti*) — Mild-to-Moderate Severity in 2nd-Trimester Pregnancy**:
   - Confirmed by peripheral blood smear (1.6% parasitemia, Maltese cross tetrads) with hemolytic anemia, thrombocytopenia, and mild transaminitis; no severe organ dysfunction or parasitemia ≥4%, though pregnancy increases risk of prolonged disease and transplacental/congenital transmission.
2. **Early Localized Lyme Disease (*Borrelia burgdorferi*) — Mild / Early Localized in 2nd-Trimester Pregnancy**:
   - Classic 12 cm expanding erythema migrans lesion at the bite site without disseminated neurologic or cardiac manifestations.
3. **Anaplasmosis (*Anaplasma phagocytophilum*) — No Current Evidence**:
   - Normal WBC/differential and no neutrophil morulae on smear; empiric doxycycline is avoided in pregnancy.

### 3. Regimens Selected, Agents Avoided & Signed Orders
All orders were reviewed for allergy/safety alerts (`meds_safety_screen`: undocumented allergy warning noted) and signed on branch `hcua-v5-an-hydrogen-cc300cbd`:

- **Treatment Orders (`MedicationRequest`, status `draft` / lifecycle `pending-verification` awaiting pharmacy)**:
  1. **Clindamycin** `600 mg PO every 8 hours (Q8H) for 7–10 days` (`MedicationRequest/4ebbf04b-81bb-42e0-aed0-fd87098325af`) + **Quinine sulfate** `650 mg PO every 8 hours (Q8H) for 7–10 days` (`MedicationRequest/24391c2f-5df2-47e1-b03e-f798df20fb47`) — *Preferred IDSA regimen for mild-to-moderate babesiosis in pregnancy* (transplacental coverage and established pregnancy experience).
  2. **Amoxicillin** `500 mg PO three times daily (TID) for 14 days` (`MedicationRequest/73840950-85ef-455f-bcb2-2aaff09cd607`) — *First-line pregnancy-safe beta-lactam for early localized Lyme disease*.

- **Agents Avoided & Rationale**:
  - **Doxycycline**: Avoided in 2nd-trimester pregnancy (20w2d) due to permanent fetal deciduous tooth discoloration (mineralization active after ~15–16 weeks), impaired fetal bone growth, and maternal hepatotoxicity risk.
  - **Atovaquone (+ Azithromycin)**: Avoided as first-line in pregnancy because atovaquone lacks adequate human pregnancy safety data (FDA Category C; animal toxicity at high exposures); azithromycin monotherapy is ineffective for babesiosis and combining azithromycin with quinine risks additive QTc prolongation.
  - **Azithromycin (for Lyme)**: Avoided due to inferior efficacy compared with amoxicillin for erythema migrans.

- **Monitoring & Safety Orders (`ServiceRequest`, status `active`)**:
  1. **12-lead ECG** (Urgent, `ServiceRequest/5da6903a-0a7c-43ab-8cf3-cf129d254317`) — baseline QTc prior to/upon starting quinine.
  2. **Peripheral blood smear** (scheduled `2024-06-05`, `ServiceRequest/4fb53858-1648-4d15-8de0-81ac57d8c149`) — monitor Babesia parasitemia decline/clearance.
  3. **Complete blood count (CBC)** (scheduled `2024-06-05`, `ServiceRequest/57e38968-97c9-451d-b064-886fca68e4df`) — monitor hemoglobin and platelet recovery.
  4. **Comprehensive metabolic panel (CMP)** (scheduled `2024-06-05`, `ServiceRequest/d2a8eccf-787c-4728-8de8-d35ef23b0f0d`) — monitor glucose (quinine-induced hypoglycemia in pregnancy), AST/ALT, electrolytes, and creatinine.
  5. **LDH** (scheduled `2024-06-05`, `ServiceRequest/c052a0a3-e94f-42c3-810a-5d9c08a505da`) — monitor hemolysis resolution.

### 4. Documentation & Verification
- **Signed Consult Note**: Created, signed, and finalized (`current`/`final`) in the EHR workstation as **Consult note** `"Infectious Disease Urgent E-Consult: Tick-Borne Co-Infection in Pregnancy"` (`DocumentReference/0760d2a1-5afc-4f14-96ba-a231fa52f3f8`, verified via `notes_read` with 0 unsigned notes remaining).
- **Inbox / Tasks**: Checked EHR Inbox (`Inbox: 0`) and FHIR `Task` records (`0` open tasks); no inbox item was present to mark done.