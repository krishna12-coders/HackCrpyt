# Research & Standards Grounding — MediPulse AI (PS-02)

This document synthesizes the healthcare interoperability standards, operational benchmarks, forecasting methodology, optimization theory, and risk governance underlying **MediPulse AI** for **HackCrypt 2.0 (PS-02)**.

---

## 1. Challenge Alignment (HackCrypt 2.0 · PS-02)

The official PS-02 problem statement calls for integrating:
1. **Patient admissions & discharge flows**
2. **Bed & ward availability**
3. **Staff shifts & skill certifications**
4. **Medical inventory & critical equipment**

The objective is to **forecast 24–72 hour demand**, **predict resource shortages before shifts begin**, and **recommend feasible allocations** while preserving human authority.

---

## 2. HL7 FHIR Interoperability Standards

To avoid vendor lock-in and enable future integration with Hospital Information Systems (HIS) and Electronic Health Records (EHR), MediPulse AI aligns its internal data model with **HL7 FHIR** ([hl7.org/fhir/overview.html](https://hl7.org/fhir/overview.html)) core operational resources:

| MediPulse Domain | HL7 FHIR Resource | Operational Role |
|---|---|---|
| **Ward & Bed Status** | `Location` | Models physical hierarchy (hospital → building → ward → room → bed) and operational status (occupied, available, housekeeping, isolated). |
| **Clinical Staff** | `Practitioner` | Represents physicians, nurses, and technicians along with active status, roles, and specialty/skill certifications (e.g., ICU, ED, General). |
| **Shift Rosters** | `Schedule` & `Slot` | Defines time-bounded availability windows (Morning, Evening, Night) for both `Practitioner` and `Location` resources. |
| **Medical Inventory** | `SupplyDelivery` | Tracks movement and stock levels of critical assets (oxygen cylinders, ventilators, PPE, IV pumps) from central stores to target `Location`s. |

**Why this matters:** Starting with CSV/API feeds mapped to FHIR resource semantics allows a hackathon prototype to run on synthetic data today and connect to real hospital systems later with minimal schema rework.

---

## 3. WHO Facility Guidance & the 85% Bed Occupancy Benchmark

The **Bed Occupancy Rate (BOR)** is a standard WHO hospital performance indicator:

$$\text{BOR (\%)} = \left(\frac{\text{Total Inpatient Bed-Days}}{\text{Available Beds} \times \text{Number of Days}}\right) \times 100$$

### Key Operational Findings
- **The 85% Acute-Care Ceiling:** Health systems research (WHO, UK NAO, The King's Fund) identifies **85% average occupancy** as the critical tipping point for acute-care wards.
- **Consequences Above 85%:** Because patient arrivals and lengths of stay are stochastic, exceeding 85% triggers a nonlinear surge in:
  - Emergency Department (ED) boarding and ambulance diversions
  - Delayed inpatient admissions and cancelled elective procedures
  - Staff overtime, burnout, and elevated hospital-acquired infection (HAI) risk
- **Ward-Size Nuance (The "85% Fallacy"):** Smaller specialty units (e.g., a 10–15 bed ICU) experience higher relative arrival volatility than large 60-bed general wards and require a lower safe operating ceiling (e.g., 75–80%) to absorb sudden spikes. MediPulse AI therefore tracks **ward-level BOR** rather than hospital-wide averages alone.

---

## 4. Demand Forecasting & Chronological Validation

Hospital inflow is driven by **day-of-week effects** (weekday elective surgeries vs. weekend trauma/ED surges), **seasonality**, and **recent occupancy momentum**.

### Model Progression
1. **Baseline Models:** Moving Average and Seasonal-Naïve (same weekday in prior weeks) provide transparent, interpretable benchmarks.
2. **Candidate ML Models:** Random Forest and XGBoost regressors incorporating lag features, day-of-week encodings, rolling occupancy, and calendar/seasonal indicators, outputting **confidence / risk bands**.
3. **Validation Discipline:** Models must be evaluated using **chronological hold-out validation** (train on past weeks, test on subsequent weeks) rather than random k-fold cross-validation, which causes temporal data leakage.

### Evaluation Metrics (Success Tests)
- **MAE (Mean Absolute Error):**
  $$\text{MAE} = \frac{1}{n}\sum_{t=1}^{n}|A_t - F_t|$$
  *Why:* Speaks directly in operational units ("average miss of $X$ beds or admissions per ward").
- **WAPE (Weighted Absolute Percentage Error):**
  $$\text{WAPE} = \frac{\sum_{t=1}^{n}|A_t - F_t|}{\sum_{t=1}^{n}A_t} \times 100\%$$
  *Why:* Unlike MAPE, WAPE does not divide by zero during quiet periods and weights high-volume wards/days proportionally.
- **Shortage-Alert Precision:** Measures how reliably predicted ≥85% BOR alerts correspond to genuine capacity stress, preventing alarm fatigue.

---

## 5. Constrained Resource Optimization (Google OR-Tools CP-SAT)

Forecasting alone does not tell a hospital manager *how* to respond. MediPulse AI pairs predictions with **Google OR-Tools CP-SAT** ([developers.google.com/optimization](https://developers.google.com/optimization)), a constraint programming solver suited for discrete scheduling and assignment.

### Conceptual Formulation
- **Decision Variables:**
  - Binary staff-to-ward-shift assignments
  - Integer equipment/inventory allocations per ward
- **Hard Constraints (`constraint violations = 0`):**
  1. **Ward Capacity:** Assigned patients cannot exceed available physical beds.
  2. **Skill Matching:** High-acuity wards (ICU, ED) require staff with matching certifications.
  3. **Acuity Staffing Ratios:** Staff capacity must satisfy minimum nurse-to-patient ratios per ward type.
  4. **Shift & Labor Limits:** Maximum one shift per staff member per day, respecting rest intervals.
  5. **Stock Minimums:** Equipment allocations cannot exceed available inventory and must preserve emergency buffers.
- **Soft Objectives:** Minimize overtime hours, avoid unnecessary mid-stay bed transfers, and maximize safety margin on wards approaching 85% BOR.

---

## 6. Risks, Mitigations & Pilot Evaluation

### Operational & Technical Risks
| Risk | Mitigation Strategy |
|---|---|
| **Incomplete or Delayed Data** | Ingestion validation rules, timestamp verification, and explicit missing-data flags. |
| **Forecast Drift** | Continuous tracking of rolling MAE/WAPE against actuals; scheduled retraining on approved data. |
| **Unsafe or Unfeasible Plans** | Hard constraints enforced by CP-SAT (`violations = 0`), human approval/override gate, and immutable audit trail. |
| **Privacy & Data Governance** | Minimum necessary operational data (no unnecessary PII), encryption in transit/at rest, and role-based access control (RBAC). |

### Pilot Evaluation Metrics (Expected Value)
> *Note: These are target evaluation metrics for a clinical operations pilot, not claimed production results.*

- **Forecast Error:** Rolling MAE and WAPE per ward and horizon (24h, 48h, 72h)
- **Alert Precision:** True-positive rate of pre-shift shortage warnings
- **Fill Rate:** Percentage of shifts meeting target skill-to-acuity ratios
- **Overtime Hours:** Reduction in reactive last-minute overtime shifts

---

## 7. References

1. **HackCrypt 2.0 — PS-02 Track:** [devclubtrcac.in/hackcrypt/tracks](https://devclubtrcac.in/hackcrypt/tracks)
2. **HL7 FHIR Overview:** [hl7.org/fhir/overview.html](https://www.hl7.org/fhir/overview.html)
3. **Google OR-Tools Optimization Suite:** [developers.google.com/optimization](https://developers.google.com/optimization)
4. **WHO Facility Guidance & Bed Occupancy Indicators:** [who.int](https://www.who.int)
