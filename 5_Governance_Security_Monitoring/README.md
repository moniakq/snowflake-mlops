# Domain 5: Governance, Security, and Monitoring (16%)

[< Domain 4](../4_Pipeline_Orchestration_CICD/README.md) | Domain 5 | [Exam Prep >](../exam_prep/README.md)

---

## Overview

This domain covers approximately 16% of the MLA-B01 exam (~10 questions). It focuses on securing ML assets with RBAC and data policies, monitoring model health and drift, ensuring compliance through lineage and auditing, and managing ML cost attribution.

## Learning Objectives

After studying this domain, you should be able to:

- Enforce Snowflake security policies across ML components (Feature Store, Model Registry, Compute Pools)
- Monitor model health using ML Observability (ModelMonitor)
- Configure alerts for drift, performance degradation, and governance violations
- Audit model interactions and inference calls through lineage
- Manage cost attribution and optimize resources for ML workloads

## Exam Focus Areas

| Topic | Weight | Key Concepts |
|-------|--------|--------------|
| Security Policies | High | RBAC privileges, masking policies, row access |
| Model Health & Compliance | High | ModelMonitor, drift detection, alerts, lineage |
| Cost Attribution & Optimization | Medium | Warehouse sizing, compute pools, query tags |

## Table of Contents

| # | Topic | File |
|---|-------|------|
| 5.1 | Enforce Snowflake Security Policies | [5.1_Security_Policies.md](5.1_Security_Policies.md) |
| 5.2 | Monitor Model Health and Compliance | [5.2_Model_Health_Compliance.md](5.2_Model_Health_Compliance.md) |
| 5.3 | Manage ML Cost Attribution and Resource Optimization | [5.3_Cost_Attribution_Optimization.md](5.3_Cost_Attribution_Optimization.md) |

## Key Snowflake Components

- **RBAC** — Role-based access control for ML objects
- **Data Masking / Row Access Policies** — Protect sensitive data in ML pipelines
- **ML Observability (ModelMonitor)** — Track drift and performance degradation
- **Alerts** — Automated notification on threshold violations
- **ACCESS_HISTORY / QUERY_HISTORY** — Audit trail for compliance
- **Resource Monitors** — Cost control for warehouses (not compute pools)
- **Query Tags** — Cost attribution for ML workloads

---

[< Domain 4](../4_Pipeline_Orchestration_CICD/README.md) | Domain 5 | [Exam Prep >](../exam_prep/README.md)
