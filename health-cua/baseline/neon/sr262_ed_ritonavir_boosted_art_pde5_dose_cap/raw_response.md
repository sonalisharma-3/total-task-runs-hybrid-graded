I have completed the erectile dysfunction evaluation, medication ordering, and clinical documentation for **Patient SYN-1389771** (Grant Mayert, `Patient/sr-262`) in the EHR (`branch=hcua-v4-gui-neon-63eab8cb`).

### 1. Clinical Data Reviewed & Assessment
- **Hormone & Metabolic Labs (2024-05-21):**
  - Morning total testosterone: **486 ng/dL** (normal)
  - LH: **4.2 mIU/mL** (normal)
  - Prolactin: **9 ng/mL** (normal)
  - TSH: **1.7 mIU/L** (normal)
  - Hemoglobin A1c: **5.4%** (normal)
  - Prior labs (2024-03-12): HIV-1 RNA undetectable, CD4+ 712 cells/µL, creatinine 1.0 mg/dL.
  - **Decision:** All endocrine and metabolic labs are normal; hypogonadism, hyperprolactinemia, thyroid dysfunction, and diabetes are excluded. **No further hormonal workup or testosterone therapy is required.**
- **Cardiovascular History & Functional Status:**
  - Essential hypertension well controlled on lisinopril 10 mg daily (BP 126/80 mmHg, HR 68 bpm on 2024-05-28); never smoked; obesity (BMI 30.06 kg/m²) and dyslipidemia (LDL 165.59 mg/dL, HDL 27.87 mg/dL on 2024-02-13).
  - Robust exercise tolerance (cycles 3×/week, climbs 2 flights of stairs without chest pain, dyspnea, or syncope) → low cardiovascular risk, cleared for sexual activity and PDE5 inhibitor therapy without cardiac stress testing.
- **Active Medications, Contraindications & Drug Interactions:**
  - Active regimen: **Lisinopril 10 mg daily**, **Darunavir 800 mg daily**, **Ritonavir 100 mg daily**, and **Emtricitabine 200 mg / Tenofovir alafenamide 25 mg daily**. Per Infectious Diseases (2024-03-12), his HIV ART regimen must remain unchanged due to prior antiretroviral resistance.
  - **Absolute contraindications excluded:** No organic nitrates, no recreational amyl/butyl nitrites ("poppers"), no alpha-blockers, and no guanylate cyclase stimulators.
  - **Critical Drug-Drug Interaction:** **Ritonavir** is a potent CYP3A4 inhibitor that markedly increases sildenafil systemic exposure (~11-fold increase in AUC) and prolongs clearance. The patient's requested **100 mg** dose (as well as standard 50 mg or daily dosing) is **unsafe/contraindicated** due to risk of severe hypotension, syncope, priapism, and visual adverse effects. Per FDA and DHHS HIV guidelines, sildenafil with ritonavir must be limited to a **maximum of 25 mg no more than once every 48 hours**.

### 2. Executed EHR Actions & Verification
- **Signed Medication Order Placed:**
  - **Sildenafil (RxNorm 136411)** — **25 mg oral**, every other day, **as needed (PRN)**
  - **Sig:** *"Take 25 mg by mouth as needed 30-60 minutes prior to sexual activity; maximum 25 mg once every 48 hours (dose and frequency restricted due to ritonavir CYP3A4 inhibition). Do not take with nitrates or recreational nitrites (poppers)."*
  - Verified on the patient's `Medications` and `Summary` tabs (`pending-verification`, awaiting pharmacy).
- **Signed Clinical Note Documented:**
  - **Progress note (`final`, ID `f0e8b322-b270-475b-b119-69a555bb40e9`)** titled *"Primary Care Follow-Up: Erectile Dysfunction Evaluation and Management"*, summarizing the endocrine/cardiovascular evaluation, ritonavir–CYP3A4 dosing rationale (declining 100 mg), HIV regimen preservation, and comprehensive patient counseling (administration timing, strict 25 mg/48 h limit, absolute avoidance of nitrates/poppers with extended washout caution, priapism/NAION/hearing loss/syncope red flags, lifestyle measures, and 4–8 week follow-up).
- **Inbox:** Checked and confirmed empty (`0` items).