I have reviewed the chart for **Patient/sr-276** (Eldon West, MRN `SYN-3902729`, DOB `1983-07-02`, 40-year-old male as of `2024-06-03`) and completed the episodic paroxysmal atrial fibrillation (AF) assessment, plan, and EHR documentation.

---

### 1. Clinical Review & Stroke Risk Assessment
- **Episode Frequency & Presentation:** Infrequent symptomatic paroxysmal AF (4 episodes in 10 months). Index episode (`2023-06-19`) self-terminated after 7 hours; most recent episode (`2024-04-18`) presented to the ED 4 hours after onset with palpitations only (no chest pain, dyspnea, orthopnea, or presyncope/syncope).
- **Structural & Ischemic Evaluation:**
  - **TTE (`2023-07-10`):** Normal LV size and wall thickness, LVEF 62%, normal valves, normal LA volume index 26 mL/m² (no structural heart disease).
  - **Treadmill Exercise Stress Test (`2023-08-14`):** Completed 13 METs without ischemic changes or exercise-induced arrhythmia (no ischemic heart disease).
  - **Labs & Vitals:** TSH `1.8 mIU/L` (`2023-06-19`), serum potassium `4.3 mmol/L` (`2024-04-18`), serum creatinine `0.9 mg/dL` (`2024-04-18`), normal CBC (`2023-07-08`). Latest vitals (`2024-05-28`): HR 64 bpm, BP 122/76 mmHg, weight 84 kg, height 163.3 cm.
- **ECG Intervals & ED Treatment (`2024-04-18`):**
  - Baseline sinus rhythm ECG (`2023-08-28`): PR 158 ms, QRS 90 ms, QTc 412 ms; no bundle branch block or Brugada pattern.
  - ED course (`2024-04-18`): Presented in AF at 128 bpm (QRS 90 ms). Received oral **metoprolol tartrate 25 mg**, followed **30 minutes later** by oral **flecainide 300 mg** under monitoring. Converted to normal sinus rhythm in **2 hours 40 minutes**, with QRS 90 ms → 104 ms (<25% widening and <120 ms) and no hypotension, bradycardia, or atrial flutter.
- **Stroke Risk (`CHA2DS2-VASc`):** **Score = 0** (no CHF, HTN, age ≥65, diabetes, stroke/TIA, vascular disease, or female sex). **Antithrombotic therapy (anticoagulation or aspirin) is not indicated.**

---

### 2. Treatment Strategy & Orders Placed
- **Strategy:** An as-needed oral **"pill-in-the-pocket" (PITP)** regimen is **safe and appropriate** given infrequent, well-tolerated episodes, absence of structural or ischemic heart disease, normal baseline conduction/renal/electrolyte/thyroid parameters, and a prior successful monitored trial in the ED. It requires pre-treatment with an AV nodal blocker **30 minutes prior** to flecainide to prevent rapid 1:1 AV conduction if AF organizes into atrial flutter.
- **EHR Orders (`#/chart/sr-276/orders` / `#/chart/sr-276/medications`):**
  1. **Metoprolol (`RxNorm 6918`) — 25 mg oral PRN** — **Placed and persisted** (`pending-verification`, Awaiting pharmacy):
     - *Sig:* `Metoprolol tartrate (immediate-release) 25 mg by mouth once as needed at onset of paroxysmal atrial fibrillation (palpitations), taken 30 minutes BEFORE flecainide 300 mg. Remain at rest for 4 hours. Maximum 1 dose per 24 hours. Seek emergency care if chest pain, dyspnea, dizziness/syncope, or no conversion within 6-8 hours.`
     - *(Note: An earlier Metoprolol order was cancelled during order-sequence testing and immediately re-entered cleanly as the active order above.)*
  2. **Flecainide 300 mg oral PRN** (weight 84 kg ≥ 70 kg → 300 mg single oral dose, 30 minutes after metoprolol tartrate 25 mg):
     - **Important UI Limitation:** Flecainide is not present in the EHR formulary catalogue (`No catalogue match. The entered name will be used as a custom entry.`), and submitting it as a custom medication in the `Prescribe medication` modal froze the modal without creating a `MedicationRequest` record on the server (verified via `#/admin` audit log and `#/chart/sr-276/medications`). Therefore, **only the Metoprolol order could be persisted as a `MedicationRequest` in the EHR**, while the full **Flecainide 300 mg PO PRN** prescription plan, weight-based dosing rationale, and administration instructions are documented in the signed clinical note.

---

### 3. Clinical Documentation & Verification
- **Signed Note (`#/chart/sr-276/notes?id=39aa45f6-9770-4096-bd1a-d86a5b29b15c`):**
  - Title: *Cardiology Outpatient Assessment and Plan - Paroxysmal Atrial Fibrillation*
  - Status: **`final` / `signed`** (`Progress note (11506-3)`, `2026-12-19 01:45`).
  - Summarizes history, diagnostic/ECG review, `CHA2DS2-VASc = 0` (no antithrombotic therapy), PITP suitability and safety requirements, weight-based dosing rationale (metoprolol tartrate 25 mg PO followed 30 min later by flecainide 300 mg PO for weight 84 kg ≥ 70 kg), resting for 4 hours, max 1 dose per 24 hours, red-flag ED precautions (chest pain, dyspnea, dizziness/syncope, or persistence >6–8 hours), and follow-up/lifestyle counseling.
- **Inbox (`#/inbox`):** Verified `Inbox: 0` (no pending inbox items to mark done).