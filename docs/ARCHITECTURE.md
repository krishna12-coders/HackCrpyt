# System Architecture — MediPulse AI

## High-Level Data & Decision Pipeline

```mermaid
flowchart LR
    A["Data Sources<br/>(Admissions, Beds, Shifts, Inventory)"] --> B["Data Layer<br/>(API/CSV Ingestion, Validation, RBAC)"]
    B --> C["Prediction Engine<br/>(Baseline / ML + Confidence Bands)"]
    C --> D["Optimization Engine<br/>(OR-Tools CP-SAT: Beds, Skills, Stock)"]
    D --> E["Alert & Command Dashboard<br/>(Explainability + Human Approval/Override)"]
    E --> F["Audit Trail<br/>(Accepted / Edited / Rejected Log)"]
```

## Three Intelligence Engines

1. **Prediction Engine**
   - Ingests time-stamped ward admissions, discharges, and live occupancy.
   - Generates 24–72 hour demand outlooks with confidence ranges.
   - Tracks rolling **MAE** and **WAPE** using chronological hold-out validation.
   - Raises **Warning (≥ 80% BOR)** and **Critical (≥ 85% BOR)** shortage-risk alerts before shifts begin.

2. **Optimization Engine**
   - Consumes predicted ward demand, staff rosters/skills, and medical inventory.
   - Uses **OR-Tools CP-SAT** to compute feasible bed, staff, and equipment assignments with **0 hard-constraint violations**.
   - Attaches plain-language explanations (top demand drivers and constraint rationale) to every recommendation.

3. **Human-in-the-Loop & Audit Layer**
   - Surfaces recommendations in a prioritized **Action Queue**.
   - Clinicians and hospital administrators can **Approve**, **Edit**, or **Override** any proposed plan.
   - Logs every decision (`actor`, `timestamp`, `action`, `override_reason`) for accountability and governance.
