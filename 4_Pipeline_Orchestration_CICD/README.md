# Domain 4: Pipeline Orchestration and Automation - CI/CD (22%)

[< Domain 3](../3_Model_Serving_Deployment/README.md) | **Domain 4** | [Domain 5 >](../5_Governance_Security_Monitoring/README.md)

---

## Overview

This domain covers 22% of the SnowPro Advanced: MLOps Engineer exam (~14 questions). It is the second-heaviest domain and focuses on automating end-to-end ML workflows, implementing CI/CD for ML assets, and building robust retraining and troubleshooting systems.

## Learning Objectives

After studying this domain, you should be able to:

- Orchestrate end-to-end ML workflows using Task Graphs and ML Jobs
- Configure Git integration and Snowflake CLI for CI/CD pipelines
- Deploy ML assets across environments using Snowflake-native promotion workflows
- Implement automated retraining triggered by drift, performance, or schedule
- Troubleshoot pipeline failures across warehouses, containers, and data dependencies

## Exam Focus Areas

| Topic | Weight | Key Concepts |
|-------|--------|--------------|
| ML Workflow Orchestration | High | Task Graphs (DAGs), ML Jobs, triggered tasks |
| CI/CD & Version Control | High | Git integration, Snowflake CLI, OIDC, project definitions |
| Retraining & Troubleshooting | High | Drift-triggered retraining, champion/challenger, failure debugging |

## Table of Contents

| # | Topic | File |
|---|-------|------|
| 4.1 | ML Workflow Orchestration | [4.1_ML_Workflow_Orchestration.md](4.1_ML_Workflow_Orchestration.md) |
| 4.2 | CI/CD & Version Control | [4.2_CICD_Version_Control.md](4.2_CICD_Version_Control.md) |
| 4.3 | Retraining & Troubleshooting | [4.3_Retraining_Troubleshooting.md](4.3_Retraining_Troubleshooting.md) |

## Key Services & Tools

- **Task Graphs**: DAG orchestration with `CREATE TASK ... AFTER`
- **ML Jobs**: `snowflake.ml.jobs` for batch ML workloads
- **Git Integration**: `CREATE GIT REPOSITORY` for code sync
- **Snowflake CLI**: `snow` command for automation and deployment
- **Project Definitions**: `snowflake.yml` for declarative configuration
- **Alerts**: Trigger retraining based on drift/performance thresholds
- **ML Observability**: Monitor model performance and data drift

---

[< Domain 3](../3_Model_Serving_Deployment/README.md) | **Domain 4** | [Domain 5 >](../5_Governance_Security_Monitoring/README.md)
