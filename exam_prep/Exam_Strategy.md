[< Study Guide](./Study_Guide.md) | **Exam Strategy** | [Home >](../README.md)
***

# SnowPro Advanced: MLOps Engineer — Exam Strategy Guide

## Exam Overview

| Detail | Value |
|---|---|
| **Exam Code** | MLA-B01 |
| **Questions** | ~65 (multiple-choice, multi-select, scenario-based) |
| **Duration** | 115 minutes (~1.75 min/question) |
| **Cost** | $375 USD |
| **Prerequisite** | Active SnowPro Core (COF-C02/C03) |
| **Delivery** | Online proctored |

## Domain Weights and Time Allocation

| Domain | Weight | ~Questions | Suggested Time |
|---|---|---|---|
| 1. Data Preparation and Feature Engineering | 20% | 13 | 20 min |
| 2. MLOps Infrastructure and Management | **24%** | 16 | 26 min |
| 3. Model Serving and Deployment Operations | 18% | 12 | 20 min |
| 4. Pipeline Orchestration and Automation (CI/CD) | **22%** | 14 | 24 min |
| 5. Governance, Security, and Monitoring | 16% | 10 | 17 min |
| | | | **+ 8 min review** |

Domain 2 (24%) and Domain 4 (22%) together account for nearly half the exam. Prioritize these.

## Question Type Distribution

| Type | Description | Strategy |
|---|---|---|
| **Scenario-based** | "A data scientist needs to..." | Identify requirement first, then map to Snowflake component |
| **API syntax** | Exact imports, method names, parameters | Memorize key patterns (see Study Guide) |
| **Concept comparison** | "Which is TRUE about X vs Y?" | Know the differences tables cold |
| **Multi-select** | "SELECT 2/3 that apply" | Eliminate clearly wrong options first |
| **Best practice** | "What is the MOST appropriate..." | Consider cost, latency, complexity tradeoffs |

## Domain-by-Domain Strategy

### Domain 1: Data Preparation and Feature Engineering (20%)

**Focus areas:**
- Feature Store initialization (`FeatureStore(session, db, schema, default_warehouse)`)
- Managed vs external feature views — know the backing objects and when to use each
- Time-windowed features: `Feature.sum/count/avg`, `feature_granularity`, `offset`, `join_method="cte"`
- Point-in-time correctness: `spine_timestamp_col` and ASOF joins
- `generate_training_set` vs `generate_dataset` — output types and use cases

**Common traps:**
- `refresh_freq=None` means EXTERNAL (not "no refresh needed")
- Feature views are immutable after registration
- `offset` must be a multiple of `feature_granularity`
- Only 5 aggregation types for tiled FVs (no median, no mode)

### Domain 2: MLOps Infrastructure and Management (24%)

**Focus areas:**
- Compute options: warehouse (CPU/SQL) vs compute pool (GPU/training) vs Container Runtime (notebooks)
- ML Jobs: `@remote` decorator, `compute_pool`, `packages`, job lifecycle
- HPO: BayesOpt (uniform only) vs RandomSearch (all types) vs GridSearch
- Container Runtime: max 7 days, EAI+Network Rule for pip, SQL=warehouse/Python=compute pool
- CustomModel pattern: extend base class, `@inference_api` decorator

**Common traps:**
- BayesOpt ONLY works with `uniform` — discrete params need RandomSearch
- Virtual warehouses do NOT support GPU or custom pip packages
- One notebook per user per compute node
- `get_tuner_context()` (not `get_params()`) accesses hyperparameters in trainable

### Domain 3: Model Serving and Deployment Operations (18%)

**Focus areas:**
- Model Registry CRUD: `log_model`, `get_model`, `version()`, `show_functions()`
- Inference: `mv.run(df, function_name="predict")` and `DB.SCHEMA.MODEL!PREDICT()`
- Aliases and defaults for version management
- ML Functions are separate SQL objects — NOT in Registry
- Framework support: sklearn, XGBoost, PyTorch, LightGBM, custom models

**Common traps:**
- SQL inference uses `!` separator: `MODEL!METHOD()`
- ML Function models (FORECAST, etc.) CANNOT be logged to Registry
- `GRANT USAGE ON MODEL` (not SELECT or EXECUTE) for inference access
- Model versions are immutable (artifacts), but metrics/tags can be updated

### Domain 4: Pipeline Orchestration and Automation (22%)

**Focus areas:**
- Task Graphs: root has SCHEDULE, children have AFTER, WHEN for conditional
- `SYSTEM$STREAM_HAS_DATA()` for data-driven triggers
- Git integration: API integration, `CREATE GIT REPOSITORY`, `ALTER ... FETCH`, `EXECUTE IMMEDIATE FROM`
- Snowflake CLI: `snow snowpark deploy`, `snow git fetch`
- OIDC for CI/CD (no stored passwords)
- Retraining patterns: scheduled vs metric-driven vs data-driven

**Common traps:**
- Only ROOT task has SCHEDULE — children inherit execution via AFTER
- `ALTER TASK root RESUME` starts the DAG (not EXECUTE TASK)
- Downstream tasks are SKIPPED (not errored) when upstream fails
- `EXECUTE IMMEDIATE FROM` (not RUN SCRIPT) for stage files

### Domain 5: Governance, Security, and Monitoring (16%)

**Focus areas:**
- ML Observability: regression + binary classification ONLY
- Resource monitors: suspend WAREHOUSES only (not compute pools)
- Compute pool cost control: `AUTO_SUSPEND_SECS` + `MAX_NODES`
- Cost attribution: `ALTER SESSION SET QUERY_TAG`, `SNOWPARK_CONTAINER_SERVICES_HISTORY`
- Privileges: USAGE (inference), OPERATE (start/stop), MONITOR (view status)
- Masking policies inherited from source in dynamic tables

**Common traps:**
- Resource monitors do NOT work on compute pools
- ML Observability does NOT support multi-class classification or clustering
- Lineage is captured AUTOMATICALLY (no manual setup needed)
- `QUERY_TAG` (not COST_TAG) for cost attribution

## Time Management Strategy

1. **First pass (80 min):** Answer questions you know immediately (~1.2 min each). Flag uncertain ones.
2. **Second pass (25 min):** Return to flagged questions. Eliminate wrong answers, make best guess.
3. **Final review (10 min):** Check multi-select questions (did you select the right number?). Verify no blanks.

**Pace check:**
- At 30 min mark: should have answered ~17 questions
- At 60 min mark: should have answered ~34 questions
- At 90 min mark: should have answered ~51 questions

## Key Facts to Memorize Before the Exam

### APIs and Syntax
- `FeatureStore(session, db, schema, default_warehouse)` — 4 params
- `mv.run(df, function_name="predict")` — batch inference
- `DB.SCHEMA.MODEL!PREDICT(cols)` — SQL inference (note `!`)
- `@remote(packages=[...], compute_pool="...", stage="@...")` — ML Jobs
- `ALTER SESSION SET QUERY_TAG = 'value'` — cost attribution
- `ALTER TASK root RESUME` — start a Task Graph
- `EXECUTE IMMEDIATE FROM @repo/path/file.sql` — run from Git

### Numbers
- 115 minutes, ~65 questions
- 7 days max Container Runtime session
- 72 hours max idle timeout (1 hour default)
- 5 tiled aggregation types: sum, count, avg, last_n, approx_count_distinct
- MIN_NODES minimum for compute pool: 1

### Key Distinctions
- Managed FV = dynamic table; External FV = view
- ML Functions = SQL objects; Registry models = Python-logged artifacts
- `generate_training_set` = DataFrame (lazy); `generate_dataset` = immutable materialized
- Resource monitors = warehouses only; `AUTO_SUSPEND_SECS` + `MAX_NODES` = compute pools
- BayesOpt = continuous only; RandomSearch = mixed types

***
[< Study Guide](./Study_Guide.md) | **Exam Strategy** | [Home >](../README.md)
