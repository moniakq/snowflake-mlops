# Domain 2: MLOps Infrastructure and Management (24%)

[< Domain 1: Data Preparation & Feature Engineering](../1_Data_Preparation_Feature_Engineering/README.md) | **Domain 2** | [Domain 3: Model Serving & Deployment >](../3_Model_Serving_Deployment/README.md)

---

## Overview

This is the **heaviest domain** on the MLA-B01 exam, accounting for approximately 16 questions. It covers the infrastructure foundations required to build, train, and manage ML workloads in Snowflake — from compute pools and container services to experiment tracking and hyperparameter optimization.

## Learning Objectives

After studying this domain, you should be able to:

- Deploy custom model runtime environments using containerized images
- Operate ML Jobs (submit, monitor, retrieve results)
- Configure compute pools and understand instance family selection
- Distinguish between warehouse-based and container-based ML execution
- Train models within Snowflake Notebooks using Container Runtime
- Use DataConnector for efficient data loading into ML frameworks
- Structure experiments with nested runs and metadata logging
- Execute hyperparameter optimization workflows
- Implement CustomModel API for external model integration

## Exam Focus Areas

| Topic | Weight | Key Concepts |
|-------|--------|-------------|
| ML Infrastructure | High | Compute pools, ML Jobs, SPCS, Snowpark-optimized warehouses |
| Workspaces | Medium | Notebooks, Container Runtime, DataConnector, EAI |
| Experiment Tracking | High | Experiments, HPO (Tuner), CustomModel API, dataset versioning |

## Topics

| # | Topic | File |
|---|-------|------|
| 2.1 | Manage Infrastructure for ML | [2.1_ML_Infrastructure.md](2.1_ML_Infrastructure.md) |
| 2.2 | Utilize Snowflake Workspaces | [2.2_Snowflake_Workspaces.md](2.2_Snowflake_Workspaces.md) |
| 2.3 | Track Experiments and Metadata | [2.3_Experiment_Tracking.md](2.3_Experiment_Tracking.md) |

## Key Distinctions to Remember

- **Snowpark-optimized warehouse**: Large memory nodes for DataFrame operations — no GPUs, no custom images
- **Compute Pool (SPCS)**: Container-based, supports GPUs, custom Docker images, network access
- **ML Jobs**: Asynchronous execution on compute pools — fire and forget
- **Container Runtime (Notebooks)**: Interactive GPU access within Workspaces, session-based
- **Warehouse execution**: SQL cells in notebooks, batch inference, standard Snowpark

---

[< Domain 1: Data Preparation & Feature Engineering](../1_Data_Preparation_Feature_Engineering/README.md) | **Domain 2** | [Domain 3: Model Serving & Deployment >](../3_Model_Serving_Deployment/README.md)
