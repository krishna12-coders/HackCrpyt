# MediPulse AI — Research & Architecture (HackCrypt 2.0 · PS-02)

> **Predict demand. Allocate smarter. Keep care moving.**

**Challenge:** PS-02 — *Predictive Hospital Intelligence & Dynamic Resource Optimization System*  
**Theme:** Healthcare & MedTech · AI / ML · HealthTech  
**Team MediPulse AI:** Krishna Maurya (Leader), Parth Pawar, Anisha Purkait  
**Institute:** Thakur Ramnarayan College of Arts & Commerce, Dahisar (East), Mumbai  

---

## Overview

**MediPulse AI** is a proposed unified hospital operational intelligence layer that transforms fragmented hospital data—admissions, bed/ward status, staff rosters, and medical inventory—into **24–72 hour demand forecasts**, **shortage-risk alerts**, and **constraint-verified resource allocation plans**, while keeping clinicians and hospital administrators in full control.

> **Core Guardrail:** Decision support only — no autonomous clinical diagnosis or triage. Staff approve, edit, or override every recommendation with a full audit trail.

---

## The Core Loop

```
[ INGEST ] ──▶ [ PREDICT ] ──▶ [ OPTIMIZE ] ──▶ [ ALERT ]
Hospital Data   Demand Outlook  Resource Plan   Action Queue
```

1. **Predict Patient Inflow:** Forecast admissions and emergency arrivals using historical patterns, day-of-week effects, seasonality, and live occupancy.
2. **See Capacity Clearly:** Unify bed status, ward capacity, staff rosters, and equipment/inventory availability into one operational view.
3. **Optimize Allocation:** Recommend feasible bed, staff, and equipment assignments respecting skill, capacity, shift, and stock constraints.
4. **Human-in-the-Loop Control:** Alerts explain top demand drivers; managers approve or override every action.

---

## Repository Contents

- [docs/RESEARCH.md](docs/RESEARCH.md) — Comprehensive domain research covering HL7 FHIR interoperability, WHO Bed Occupancy Rate (BOR) benchmarks, time-series forecasting & chronological validation (MAE/WAPE), constrained optimization (OR-Tools CP-SAT), and clinical governance/risk mitigations.
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — Proposed system architecture, data pipeline, three intelligence engines, and human-in-the-loop safeguards.

---

## Proposed Tech Stack (Reference Architecture)

- **Frontend:** React command dashboard (occupancy, forecast bands, shortage alerts, action queue)
- **Backend & API:** Python + FastAPI
- **Database:** PostgreSQL (time-stamped operational records & audit trail)
- **Forecasting:** `scikit-learn` (Seasonal-Naïve / Moving Average baseline, Random Forest / XGBoost candidates)
- **Optimization:** Google OR-Tools CP-SAT solver
- **Interoperability:** HL7 FHIR-compatible resource schemas (`Location`, `Practitioner`, `Schedule`, `SupplyDelivery`)

---

## Phased Implementation Roadmap

| Phase | Focus | Key Deliverable |
|---|---|---|
| **Phase 1 · Simulate** | Synthetic / de-identified data | Validate schema, data quality, and dashboard flow without live patient records |
| **Phase 2 · Predict** | Baseline & ML forecasting | Chronological hold-out validation, confidence bands, and 85% BOR shortage alerts |
| **Phase 3 · Optimize** | Constrained resource plans | Zero-violation bed, staff, and equipment recommendations with manager approval/override |

---

## Assumptions & Governance

- Initial prototype relies on **synthetic or de-identified operational data** only.
- Live hospital deployment requires institutional approval, security review, encryption, role-based access control (RBAC), and clinical workflow validation.
