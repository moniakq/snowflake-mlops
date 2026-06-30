# Domain 3: Model Serving and Deployment Operations (18%)

[< Domain 2: MLOps Infrastructure & Management](../2_MLOps_Infrastructure_Management/README.md) | **Domain 3** | [Domain 4: Pipeline Orchestration & CI/CD >](../4_Pipeline_Orchestration_CICD/README.md)

---

## Overview

This domain covers approximately 12 questions on the MLA-B01 exam. It focuses on the Model Registry, inference deployment patterns (batch, real-time, and job-based), and migrating models from external platforms into Snowflake.

## Learning Objectives

After studying this domain, you should be able to:

- Register, version, alias, and manage model lifecycle in the Snowflake Model Registry
- Deploy models to SPCS endpoints for real-time inference
- Execute batch inference using registry-backed model versions
- Choose the appropriate inference pattern for a given scenario
- Migrate models from MLflow, SageMaker, and Vertex AI into Snowflake
- Identify Snowflake-native alternatives to external MLOps tools

## Exam Focus Areas

| Topic | Weight | Key Concepts |
|-------|--------|-------------|
| Model Registry Operations | High | Registration, versioning, aliases, promotion |
| Inference Deployment Patterns | High | Real-time (SPCS), batch (warehouse), job-based |
| Platform Migrations | Medium | CustomModel wrapping, tool mapping |

## Topics

| # | Topic | File |
|---|-------|------|
| 3.1 | Operate the Snowflake Model Registry | [3.1_Model_Registry_Operations.md](3.1_Model_Registry_Operations.md) |
| 3.2 | Implement Inference Deployment Patterns | [3.2_Inference_Deployment_Patterns.md](3.2_Inference_Deployment_Patterns.md) |
| 3.3 | Execute Platform Migrations | [3.3_Platform_Migrations.md](3.3_Platform_Migrations.md) |

## Key Distinctions to Remember

- **Model aliases** (e.g., `@prod`) decouple consumers from version numbers — consumers always call `@prod`, you update what it points to
- **Batch inference on warehouse**: Use `mv.run(df)` for large DataFrames on virtual warehouses
- **Real-time inference on SPCS**: Deploy to managed HTTPS endpoints for low-latency serving
- **Job-based batch on SPCS**: For large batch jobs that need GPU or custom runtime without creating a service
- **SQL inference syntax**: `DB.SCHEMA.MODEL_NAME!PREDICT(col1, col2, ...)`

---

[< Domain 2: MLOps Infrastructure & Management](../2_MLOps_Infrastructure_Management/README.md) | **Domain 3** | [Domain 4: Pipeline Orchestration & CI/CD >](../4_Pipeline_Orchestration_CICD/README.md)
