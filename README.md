[Home](./README.md) | [Domain 1 >](./1_Data_Preparation_Feature_Engineering/README.md)
***

# Snowflake SnowPro Advanced: MLOps Engineer Study Notes

Comprehensive study notes for the SnowPro Advanced: MLOps Engineer certification exam (MLA-B01), covering data preparation, MLOps infrastructure, model serving, pipeline orchestration, and governance on the Snowflake ML platform.

## Exam Overview

| Detail | Value |
|---|---|
| **Exam Code** | MLA-B01 |
| **Questions** | ~65 (multiple-choice, multi-select, scenario-based) |
| **Duration** | 115 minutes |
| **Cost** | $375 USD |
| **Prerequisite** | Active SnowPro Core (COF-C02/C03) certification |
| **Language** | English |
| **Delivery** | Online proctored |

## Domain Topics (Exam Weighting)

| # | Domain | Weight | Link |
|---|--------|--------|------|
| 1 | Operationalize Data Preparation and Feature Engineering | 20% | [Domain 1](./1_Data_Preparation_Feature_Engineering/README.md) |
| 2 | MLOps Infrastructure and Management | 24% | [Domain 2](./2_MLOps_Infrastructure_Management/README.md) |
| 3 | Model Serving and Deployment Operations | 18% | [Domain 3](./3_Model_Serving_Deployment/README.md) |
| 4 | Pipeline Orchestration and Automation (CI/CD) | 22% | [Domain 4](./4_Pipeline_Orchestration_CICD/README.md) |
| 5 | Governance, Security, and Monitoring | 16% | [Domain 5](./5_Governance_Security_Monitoring/README.md) |

## Quick Access to Key Topics

### Data Preparation and Feature Engineering
- [Feature Engineering Pipelines](./1_Data_Preparation_Feature_Engineering/1.1_Feature_Engineering_Pipelines.md)
- [Feature Store Architecture](./1_Data_Preparation_Feature_Engineering/1.2_Feature_Store_Architecture.md)
- [Temporal Integrity](./1_Data_Preparation_Feature_Engineering/1.3_Temporal_Integrity.md)

### MLOps Infrastructure
- [ML Infrastructure (Compute, Jobs, HPO)](./2_MLOps_Infrastructure_Management/2.1_ML_Infrastructure.md)
- [Snowflake Workspaces](./2_MLOps_Infrastructure_Management/2.2_Snowflake_Workspaces.md)
- [Experiment Tracking](./2_MLOps_Infrastructure_Management/2.3_Experiment_Tracking.md)

### Model Serving and Deployment
- [Model Registry Operations](./3_Model_Serving_Deployment/3.1_Model_Registry_Operations.md)
- [Inference and Deployment Patterns](./3_Model_Serving_Deployment/3.2_Inference_Deployment_Patterns.md)
- [Platform Migrations](./3_Model_Serving_Deployment/3.3_Platform_Migrations.md)

### Pipeline Orchestration
- [ML Workflow Orchestration](./4_Pipeline_Orchestration_CICD/4.1_ML_Workflow_Orchestration.md)
- [CI/CD and Version Control](./4_Pipeline_Orchestration_CICD/4.2_CICD_Version_Control.md)
- [Retraining and Troubleshooting](./4_Pipeline_Orchestration_CICD/4.3_Retraining_Troubleshooting.md)

### Governance and Monitoring
- [Security Policies](./5_Governance_Security_Monitoring/5.1_Security_Policies.md)
- [Model Health and Compliance](./5_Governance_Security_Monitoring/5.2_Model_Health_Compliance.md)
- [Cost Attribution and Optimization](./5_Governance_Security_Monitoring/5.3_Cost_Attribution_Optimization.md)

## Key Snowflake ML Components

| Component | Purpose | Key API |
|---|---|---|
| **Feature Store** | Feature engineering, serving, reuse | `snowflake.ml.feature_store` |
| **Model Registry** | Model versioning, metadata, deployment | `snowflake.ml.registry` |
| **ML Observability** | Drift detection, performance monitoring | `snowflake.ml.monitoring` |
| **Container Runtime** | GPU/CPU compute for notebooks and training | Snowflake Notebooks + Compute Pools |
| **ML Jobs** | Batch ML workloads at scale | `snowflake.ml.jobs` |
| **ML Functions** | SQL-native forecasting, anomaly detection, classification | `SNOWFLAKE.ML.*` |
| **Datasets** | Immutable, versioned training data snapshots | `snowflake.ml.dataset` |

## Exam Preparation

- [Complete Study Guide (Quick Reference)](./exam_prep/Study_Guide.md)
- [Practice Questions (65 questions)](./exam_prep/Practice_Questions.md)
- [Exam Strategy Guide](./exam_prep/Exam_Strategy.md)

## How to Use This Guide

1. **Start with Domain Overviews** — Read each domain's README.md to understand scope and objectives
2. **Follow the Weight** — Domains 2 (24%) and 4 (22%) carry the most weight; allocate study time accordingly
3. **Learn the APIs** — Know the Python imports and key method signatures for Feature Store, Registry, and Jobs
4. **Hands-On Practice** — Build pipelines in a Snowflake trial account with Container Runtime access
5. **Test Your Knowledge** — Work through all 65 practice questions and review explanations
6. **Review the Study Guide** — Use it as a quick-reference cheat sheet before the exam

## Study Tips

- **Master the ML Lifecycle:** Feature engineering, training, deployment, monitoring — understand the complete flow
- **Know the Python APIs:** `snowflake-ml-python` package (Feature Store, Model Registry, ML Jobs, Observability)
- **Understand Compute Options:** Virtual warehouses vs. compute pools vs. Container Runtime vs. SPCS
- **Practice Pipeline Orchestration:** Task Graphs, Git integration, Snowflake CLI, OIDC auth
- **Know Cost Implications:** Compute pool sizing, warehouse credits, storage costs, cost attribution
- **Differentiate Similar Concepts:** Managed vs external FV, generate_training_set vs generate_dataset, ML Functions vs Registry models

## Additional Resources

### Official Documentation
- [Snowflake ML Documentation](https://docs.snowflake.com/en/developer-guide/snowflake-ml/overview)
- [Feature Store Docs](https://docs.snowflake.com/en/developer-guide/snowflake-ml/feature-store/overview)
- [Model Registry Docs](https://docs.snowflake.com/en/developer-guide/snowflake-ml/model-registry/overview)
- [Container Runtime Docs](https://docs.snowflake.com/en/developer-guide/snowflake-ml/container-runtime-ml)
- [ML Observability Docs](https://docs.snowflake.com/en/developer-guide/snowflake-ml/model-registry/model-observability)
- [ML Jobs Docs](https://docs.snowflake.com/en/developer-guide/snowflake-ml/ml-jobs)

### Hands-On Practice Checklist
- Build a Feature Store with managed and external feature views
- Log a model to the Model Registry and run inference (Python + SQL)
- Set up ML Observability monitors for drift detection
- Orchestrate an ML pipeline with Task Graphs
- Use ML Functions (FORECAST, ANOMALY_DETECTION) on time-series data
- Deploy an ML Job with custom dependencies

---

**Note:** This guide assumes familiarity with basic Snowflake concepts and Python ML development. An active SnowPro Core certification is required before attempting the Advanced MLOps Engineer exam.

***
[Home](./README.md) | [Domain 1 >](./1_Data_Preparation_Feature_Engineering/README.md)
