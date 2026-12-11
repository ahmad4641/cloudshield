# CloudShield Pakistan

**An Infrastructure Intelligence, Geospatial Risk & Cross-Sector Resilience Platform**

CloudShield Pakistan integrates external meteorological feeds, live official PMD Flood Forecasting Division (FFD) river telemetry, PostGIS geospatial boundaries, deterministic hazard risk scoring, and NetworkX infrastructure dependency tracing inside **one unified Command & Control Center** covering six national infrastructure sectors.

> **Institutional Complementarity Notice:** CloudShield Pakistan strictly **complements** official Pakistani authorities including **NDMA**, **PMD**, and **SUPARCO**. It does **not** replace official government flood warnings or emergency directives.
>
> **Engineering & AI Transparency Notice:** Risk assessments use a transparent **deterministic rule-based scoring engine (`rule-based-engine-v1`)** paired with **NetworkX graph cascade analysis**. No trained machine learning or XGBoost/SHAP models are deployed (`ml/` holds planning documentation only). Production AWS infrastructure (`infra/` placeholders) is **proposed / not yet deployed**.

---

## Verified Platform Capabilities & Honest Status

| Domain / Component | Actual Verified Status | Implementation Highlights |
|---|---|---|
| **Unified Command Center & 18 Routes** | **Fully Implemented & Verified** | White + Pakistan Green SPA (`React 19`, `TypeScript`, `Tailwind v4`, `CesiumJS 3D`), single sidebar & global filter bar |
| **Database Layer (`41` Tables)** | **Fully Implemented & Verified** | Alembic migrations `0001`–`0004`, PostGIS `SRID 4326` + SQLite local dev/test parity |
| **Disaster & Weather + PMD FFD Telemetry** | **Fully Implemented & Verified** | Open-Meteo, NASA POWER, PMD FFD JSON (`/flood-assistant/rivers` + `/station/{id}` across 22 Indus Basin gauges) & bulletins |
| **Smart Water, Electricity, Healthcare, RoadPulse, SupplySense** | **Module CRUD & Analytics Complete (Closed Partner Feeds Awaiting Auth)** | Full `POST`/`PATCH`/`DELETE` CRUD, exposure/accessibility/connectivity analytics, threshold sweepers & UI; live closed agency feeds (WAPDA, NHA, DISCOs, Provincial Health/PASSCO) await institutional authorization |
| **Real-Time Event Engine & Cross-Sector Scenarios** | **Fully Implemented & Verified** | Async polling + webhooks, 4 NetworkX scenarios (`/cross-sector-scenarios`), 14-stage alert lifecycle, manual `/recover-failed` recovery trigger, SLA escalations (`ALLOW_EXTERNAL_OFFICIAL_DISPATCH=false`) |
| **Docker Containers & AWS Terraform IaC** | **Deployment Ready (AWS Unprovisioned)** | Full-stack `docker-compose.yml` (`backend/Dockerfile`, `frontend/Dockerfile`), `infra/terraform/` (`VPC`, `ALB`, `ECS`, `ECR`, `RDS PostGIS`, `S3`, `CloudWatch`), deploy & `pg_dump` backup scripts; ML (`ml/`) remains future phase |

---

## Technology Stack (Verified)

- **Frontend:** React 19, TypeScript, Tailwind CSS v4, React Router DOM 7, CesiumJS 1.147, Lucide Icons, Vite 8 (`Vitest` + `oxlint`)
- **Backend:** Python 3.12, FastAPI, Uvicorn, SQLAlchemy 2, GeoAlchemy2, Alembic, HTTPX, Pandas, NetworkX, Pydantic v2 (`Pytest`)
- **Database:** PostgreSQL 16 + PostGIS 3.4 (via `infra/docker-compose.postgis.yml`) with SQLite local development fallback (`cloudshield_local.db`)
- **Auth & Security:** `bcrypt` password hashing, `HS256` JWT Bearer tokens, 5-role server-side RBAC (`admin`, `operator`, `coordinator`, `analyst`, `viewer`), rate limiting, audit logging

---

## Quick Start (Local Development)

### 1. Start Backend (`http://127.0.0.1:8000`)
```bash
cd d:\Cloudshield
pip install -r backend\requirements.txt
python -m uvicorn app.main:app --app-dir d:\Cloudshield\backend --host 127.0.0.1 --port 8000
```
*(In SQLite dev mode, startup automatically creates all 41 tables and seeds representative Pakistan districts, sectors, policies, and demo operator accounts.)*

### 2. Start Frontend (`http://127.0.0.1:5173`)
```bash
cd d:\Cloudshield\frontend
npm install
npm run dev -- --host 127.0.0.1 --port 5173
```

### 3. Run Verification Tests
```bash
# Backend (33 passed verified)
python -m pytest backend\tests -v

# Frontend (5 Vitest tests passed, 0 oxlint errors, Vite build OK verified)
cd d:\Cloudshield\frontend
npm run test
npm run lint
npm run build
```

---

## Complete Documentation & Presentation Deliverables

- **Master Documentation Folder:** [docs/CloudShield-Documentation/](file:///d:/Cloudshield/docs/CloudShield-Documentation/01_Project_Overview.md) (`01`–`16` detailed technical documents, editable Mermaid `.mmd` + PNG diagrams, and real UI screenshots)
- **Complete Audit & Implementation Status:** [docs/PROJECT_AUDIT_AND_IMPLEMENTATION_STATUS.md](file:///d:/Cloudshield/docs/PROJECT_AUDIT_AND_IMPLEMENTATION_STATUS.md)
- **System Architecture:** [docs/SYSTEM_ARCHITECTURE.md](file:///d:/Cloudshield/docs/SYSTEM_ARCHITECTURE.md)
- **Database Documentation:** [docs/DATABASE_DOCUMENTATION.md](file:///d:/Cloudshield/docs/DATABASE_DOCUMENTATION.md)
- **API & FFD Integration Documentation:** [docs/API_INTEGRATION_DOCUMENTATION.md](file:///d:/Cloudshield/docs/API_INTEGRATION_DOCUMENTATION.md)
- **Six-Module Reference:** [docs/MODULE_DOCUMENTATION.md](file:///d:/Cloudshield/docs/MODULE_DOCUMENTATION.md)
- **User Manual:** [docs/USER_MANUAL.md](file:///d:/Cloudshield/docs/USER_MANUAL.md)
- **Installation & Deployment:** [docs/INSTALLATION_AND_DEPLOYMENT.md](file:///d:/Cloudshield/docs/INSTALLATION_AND_DEPLOYMENT.md)
- **Testing & Validation:** [docs/TESTING_AND_VALIDATION.md](file:///d:/Cloudshield/docs/TESTING_AND_VALIDATION.md)
- **Limitations & Future Roadmap:** [docs/PROJECT_LIMITATIONS_AND_ROADMAP.md](file:///d:/Cloudshield/docs/PROJECT_LIMITATIONS_AND_ROADMAP.md)
- **Combined Technical PDF:** `CloudShield-Pakistan-Project-Documentation.pdf`
- **Editable PowerPoint Deck:** `CloudShield-Pakistan-Professional-Presentation.pptx`
