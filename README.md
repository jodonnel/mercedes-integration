# Mercedes-Benz Connected Vehicle Integration

**Enterprise Edge-to-Cloud Architecture**
Red Hat OpenShift + SAP Business Technology Platform + Mercedes-Benz Developer APIs

---

## Project Overview

This project demonstrates enterprise-grade integration of connected vehicle telemetry with SAP Business Technology Platform (BTP) using Red Hat OpenShift as the orchestration layer.

Built in collaboration with **Red Hat** and **SAP**, this reference architecture proves how modern enterprises can leverage vehicle data for asset management, predictive maintenance, and operational intelligence.

## Live Demo

**Landing Page:** https://jodonnel.github.io/mercedes-integration/
**Demo Dashboard:** https://north-qr-demo-qa.apps.cluster-nlthm.nlthm.sandbox3528.opentlc.com/dashboard

## Architecture

```
Mercedes-Benz Vehicle (VIN: W1NKM4HB0PU012482)
  ↓ OAuth2 (Vehicle Status 1.5 API)
  ↓ CloudEvents (fuel, odometer, location, diagnostics)
    ↓
Red Hat OpenShift (qr-demo-qa namespace)
  • Flask API (gunicorn, 2 pods, horizontal scaling)
  • Redis (pub/sub + persistence)
  • nginx (static assets + reverse proxy)
    ↓
SAP Business Technology Platform
  • SAP Event Mesh (CloudEvents ingestion)
  • SAP Integration Suite (EIC routing)
  • SAP S/4HANA (PM: Maintenance, EAM: Asset Management)
  • SAP SuccessFactors (Mileage tracking)
```

## Business Context

SAP customers face two critical platform migrations by December 31, 2027:
- **SAP PI/PO** (Process Integration) → SAP Integration Suite
- **SAP MII/ME** (Manufacturing Integration) → SAP Digital Manufacturing

This creates an urgent need for proven edge-to-cloud patterns. Our Mercedes-Benz integration demonstrates how **any connected asset** can flow through the same OpenShift → SAP BTP pipeline.

## Use Cases

- **Predictive Maintenance:** Vehicle diagnostics → SAP PM work orders
- **Fleet Asset Management:** Real-time location + status → SAP EAM
- **Expense Management:** Mileage data → SAP SuccessFactors
- **Operational Intelligence:** Fuel consumption, utilization metrics, location analytics

## Technology Stack

- Red Hat OpenShift 4.x
- Python 3.12 (Flask + gunicorn)
- Redis 7.x
- nginx (unprivileged)
- CloudEvents 1.0
- Mercedes-Benz API Platform
- SAP Business Technology Platform

## Demonstration Venues

- **SAP Insider Las Vegas** (March 2026) — Live vehicle telemetry integration
- **Red Hat Summit** (2026) — Edge-to-cloud reference architecture
- **SAP Customer Briefings** — RISE/BTP migration patterns

## Contact

**Jim O'Donnell**
Red Hat / SAP Solutions Architecture
Email: jodonnel@redhat.com

---

This project is built in collaboration with Red Hat and SAP to demonstrate enterprise integration patterns for connected assets and SAP Business Technology Platform.

**Project Status:** Mercedes-Benz Vehicle Status 1.5 Business API approval pending

---

**Repository:** https://github.com/jodonnel/mercedes-integration
**License:** Reference Architecture (Red Hat + SAP collaboration)
