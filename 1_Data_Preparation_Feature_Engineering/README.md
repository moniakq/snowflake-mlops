# Domain 1: Operationalize Data Preparation and Feature Engineering (20%)

[Home](../README.md) | **Domain 1** | [Domain 2 >](../2_MLOps_Infrastructure_Management/README.md)

---

## Overview

This domain covers 20% of the SnowPro Advanced: MLOps Engineer exam (~13 questions). It focuses on building production-grade feature engineering pipelines, managing features as reusable data assets, and ensuring data quality throughout the ML lifecycle.

## Learning Objectives

After studying this domain, you should be able to:

- Construct distributed feature engineering pipelines using Snowpark and ML preprocessing functions
- Implement and manage Snowflake Feature Store with entities, feature views, and datasets
- Ensure temporal integrity and prevent data leakage in training sets
- Configure automated ingestion with data quality monitoring
- Operationalize features as first-class, versioned data assets across environments

## Exam Focus Areas

| Topic | Weight | Key Concepts |
|-------|--------|--------------|
| Feature Engineering Pipelines | High | ML preprocessing, Snowpark DataFrames, storage selection |
| Feature Store | High | Entities, feature views (managed/external), datasets |
| Temporal Integrity | Medium | Point-in-time correctness, ASOF joins, leakage prevention |
| Ingestion & Data Quality | Medium | Snowpipe Streaming, DQ monitoring, lineage |
| Features as Data Assets | Medium | Versioning, promotion patterns, Dev/Test/Prod |

## Table of Contents

| # | Topic | File |
|---|-------|------|
| 1.1 | Feature Engineering Pipelines | [1.1_Feature_Engineering_Pipelines.md](1.1_Feature_Engineering_Pipelines.md) |
| 1.2 | Feature Store Architecture | [1.2_Feature_Store_Architecture.md](1.2_Feature_Store_Architecture.md) |
| 1.3 | Temporal Integrity | [1.3_Temporal_Integrity.md](1.3_Temporal_Integrity.md) |
| 1.4 | Ingestion & Data Quality | [1.4_Ingestion_Data_Quality.md](1.4_Ingestion_Data_Quality.md) |
| 1.5 | Features as Data Assets | [1.5_Features_As_Data_Assets.md](1.5_Features_As_Data_Assets.md) |

## Key Services & Tools

- **Snowpark ML**: `snowflake.ml.modeling.preprocessing` module
- **Feature Store**: `snowflake.ml.feature_store` module
- **Dynamic Tables**: Declarative, incremental feature pipelines
- **Snowpipe Streaming**: Near real-time ingestion
- **Data Quality Monitoring**: System DMFs and custom validation
- **Lineage**: `SNOWFLAKE.ACCOUNT_USAGE` views and Snowsight UI

---

[Home](../README.md) | **Domain 1** | [Domain 2 >](../2_MLOps_Infrastructure_Management/README.md)
