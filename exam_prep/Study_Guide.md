[< Practice Questions](./Practice_Questions.md) | **Complete Study Guide** | [Exam Strategy >](./Exam_Strategy.md)
***

# Complete Study Guide — SnowPro Advanced: MLOps Engineer

Quick reference aligned to all 5 exam domains. Use this as a last-minute review before the exam.

---

## Key Python Imports

```python
# Feature Store
from snowflake.ml.feature_store import FeatureStore, FeatureView, Entity, Feature
from snowflake.ml.feature_store import RollupConfig
from snowflake.ml.feature_store.feature_view import StorageConfig, StorageFormat

# Model Registry
from snowflake.ml.registry import Registry

# ML Jobs
from snowflake.ml.jobs import remote, MLJob

# Data Loading
from snowflake.ml.data.data_connector import DataConnector

# Distributed Training
from snowflake.ml.modeling.distributors.xgboost import XGBEstimator, XGBScalingConfig
from snowflake.ml.modeling.distributors.lightgbm import LightGBMEstimator, LightGBMScalingConfig
from snowflake.ml.modeling.distributors.pytorch import PyTorchDistributor, PyTorchScalingConfig, WorkerResourceConfig, get_context

# Hyperparameter Optimization
from snowflake.ml.modeling.tune import Tuner, TunerConfig, get_tuner_context
from snowflake.ml.modeling.tune import uniform, loguniform, randint, choice
from snowflake.ml.modeling.tune.search import BayesOpt, RandomSearch, GridSearch

# ML Observability
from snowflake.ml.monitoring import ModelMonitor

# Datasets
from snowflake.ml.dataset import Dataset

# Custom Model
from snowflake.ml.model import custom_model
```

---

## Domain 1: Data Preparation and Feature Engineering (20%)

### Feature Store API

| Operation | Code |
|---|---|
| Initialize | `FeatureStore(session, db, schema, default_warehouse)` |
| Create entity | `Entity(name, keys=[...])` |
| Register entity | `fs.register_entity(entity)` |
| Managed FV | `FeatureView(..., refresh_freq="1h")` |
| External FV | `FeatureView(..., refresh_freq=None)` |
| Register FV | `fs.register_feature_view(fv, version, block=True)` |
| Get FV | `fs.get_feature_view(name, version)` |
| Training set | `fs.generate_training_set(spine_df, features, spine_timestamp_col, spine_label_cols)` |
| Dataset | `fs.generate_dataset(name, spine_df, features, version)` |
| Feature values | `fs.retrieve_feature_values(spine_df, features)` |
| Delete FV | `fs.delete_feature_view(fv)` |
| List FVs | `fs.list_feature_views()` |

### Preprocessing Functions

| Function | Purpose |
|---|---|
| `MinMaxScaler` | Scale features to [0, 1] range |
| `StandardScaler` | Standardize to zero mean, unit variance |
| `OrdinalEncoder` | Encode categorical as integers |
| `OneHotEncoder` | One-hot encode categorical features |
| `LabelEncoder` | Encode target labels |

### Storage Method Decision

| Scenario | Method |
|---|---|
| Snowflake manages refresh | Managed FV (`refresh_freq` set) |
| External tool manages data (dbt) | External FV (`refresh_freq=None`) |
| Cross-engine access needed | Iceberg-backed FV |
| Versioned immutable snapshot | `fs.generate_dataset()` |
| Ad-hoc experimentation | `fs.generate_training_set()` |

### Time-Windowed Features

- `Feature.sum(col, window)`, `Feature.count(col, window)`, `Feature.avg(col, window)`, `Feature.last_n(col, window)`, `Feature.approx_count_distinct(col, window)`
- `feature_granularity` = tile size (partial aggregate interval)
- `offset` shifts window into the past (must be multiple of granularity)
- `join_method="cte"` required when generating training set with tiled FVs

---

## Domain 2: MLOps Infrastructure and Management (24%)

### Compute Options Comparison

| | Virtual Warehouse | Compute Pool | Container Runtime |
|---|---|---|---|
| Hardware | CPU only | CPU + GPU | CPU + GPU |
| Use for | SQL, ML Functions, Registry inference | SPCS services, ML Jobs | Notebooks, interactive training |
| Scaling | Auto (multi-cluster) | Manual (MIN/MAX_NODES) | Per-notebook nodes |
| Suspend | AUTO_SUSPEND (seconds) | AUTO_SUSPEND_SECS | Session timeout (max 7 days) |
| Packages | Snowflake-managed only | Any (custom containers) | pip/conda (via EAI) |
| Cost model | Credits/second (min 60s) | Credits/second per node | Credits/second per node |

### ML Jobs API

```python
from snowflake.ml.jobs import remote

@remote(
    packages=["scikit-learn", "pandas"],
    stage="@MY_STAGE",
    compute_pool="MY_POOL",
    num_instances=1
)
def train_model(data_table: str) -> dict:
    # training logic
    return {"accuracy": 0.95}

job = train_model("MY_TABLE")  # returns MLJob
job.status   # PENDING, RUNNING, DONE, FAILED
job.result   # blocks until complete, returns result
job.cancel()
```

### HPO API

```python
tuner = Tuner(
    trainable=train_fn,
    config=TunerConfig(
        search_space={"lr": uniform(0.001, 0.1), "epochs": randint(10, 100)},
        search_alg=RandomSearch(),
        num_trials=20
    ),
    session=session,
    compute_pool="MY_POOL"
)
results = tuner.run()
best = results.best_result
```

| Algorithm | Supports | Notes |
|---|---|---|
| BayesOpt | `uniform` ONLY | Most efficient for continuous |
| RandomSearch | All (uniform, randint, choice, loguniform) | Best for mixed types |
| GridSearch | Explicit lists | Exhaustive, expensive |

### CustomModel Pattern

```python
from snowflake.ml.model import custom_model

class MyModel(custom_model.CustomModel):
    def __init__(self, context: custom_model.ModelContext):
        super().__init__(context)
        # load artifacts from context.path("model_artifact")

    @custom_model.inference_api
    def predict(self, input_df: pd.DataFrame) -> pd.DataFrame:
        # inference logic
        return pd.DataFrame({"prediction": results})
```

---

## Domain 3: Model Serving and Deployment Operations (18%)

### Model Registry API

| Operation | Code |
|---|---|
| Initialize | `Registry(session, db, schema)` |
| Log model | `registry.log_model(model, name, version, metrics, tags, conda_dependencies)` |
| Get model | `registry.get_model(name)` |
| Get version | `model.version(version_name)` |
| List versions | `model.versions()` |
| Set default | `model.default = model.version("v2")` |
| Set alias | `mv.set_alias("production")` |
| Python inference | `mv.run(df, function_name="predict")` |
| SQL inference | `SELECT DB.SCHEMA.MODEL!PREDICT(col1, col2)` |
| Get metric | `mv.get_metric("auc")` |
| Set metric | `mv.set_metric("auc", 0.95)` |
| Show methods | `mv.show_functions()` |
| Delete model | `registry.delete_model(name)` |

### Inference Syntax

**Python:**
```python
mv = registry.get_model("my_model").version("v1")
predictions = mv.run(input_df, function_name="predict")
```

**SQL:**
```sql
SELECT DB.SCHEMA.MY_MODEL!PREDICT(col1, col2, col3) AS prediction
FROM my_table;
```

### Deployment Pattern Decision Matrix

| Requirement | Solution |
|---|---|
| Batch predictions on table | `mv.run(df)` or SQL `MODEL!PREDICT()` |
| Scheduled batch inference | Task Graph calling inference SQL |
| Real-time REST API | SPCS service with custom container |
| Low-latency single predictions | Model Registry with warehouse inference |
| A/B testing | Multiple versions with alias routing |
| Rollback | Change default version or alias |

---

## Domain 4: Pipeline Orchestration and Automation (22%)

### Task Graph SQL Patterns

```sql
-- Root task (has SCHEDULE)
CREATE OR REPLACE TASK ml_pipeline_root
  WAREHOUSE = 'ML_WH'
  SCHEDULE = 'USING CRON 0 6 * * * America/Los_Angeles'
AS SELECT 1;

-- Child task (has AFTER)
CREATE OR REPLACE TASK feature_refresh
  WAREHOUSE = 'ML_WH'
  AFTER ml_pipeline_root
AS CALL refresh_features();

-- Conditional child
CREATE OR REPLACE TASK train_model
  WAREHOUSE = 'ML_WH'
  AFTER feature_refresh
  WHEN SYSTEM$STREAM_HAS_DATA('new_data_stream')
AS CALL train_and_log_model();

-- Resume (starts the DAG)
ALTER TASK ml_pipeline_root RESUME;
```

### Git Integration SQL

```sql
-- Create API integration for Git
CREATE OR REPLACE API INTEGRATION git_api
  API_PROVIDER = git_https_api
  API_ALLOWED_PREFIXES = ('https://github.com/myorg/')
  ENABLED = TRUE;

-- Create Git repository
CREATE OR REPLACE GIT REPOSITORY my_ml_repo
  API_INTEGRATION = git_api
  ORIGIN = 'https://github.com/myorg/ml-pipeline.git';

-- Fetch latest
ALTER GIT REPOSITORY my_ml_repo FETCH;

-- Execute from repo
EXECUTE IMMEDIATE FROM @my_ml_repo/branches/main/deploy/train.sql;
```

### Snowflake CLI Commands

```bash
# Connection management
snow connection list
snow connection test

# Snowpark operations
snow snowpark build
snow snowpark deploy
snow snowpark execute

# Git repository
snow git fetch my_ml_repo
snow git list-files @my_ml_repo/branches/main/

# Object management
snow object list tasks --database ML_DB --schema PIPELINES
```

### CI/CD Patterns

| Pattern | Implementation |
|---|---|
| OIDC auth (no secrets) | GitHub Actions + security integration + `snow connection add` |
| Model validation gate | Task with WHEN clause checking metric threshold |
| Blue/green deploy | Swap aliases between model versions |
| Automated retraining | Task Graph triggered by schedule or stream |
| Schema migration | Git-versioned SQL scripts executed via `EXECUTE IMMEDIATE FROM` |

---

## Domain 5: Governance, Security, and Monitoring (16%)

### Key Privileges

| Object | Privilege | Allows |
|---|---|---|
| Model | USAGE | Run inference |
| Compute Pool | USAGE | Use for training/notebooks |
| Compute Pool | OPERATE | Start, stop, resize |
| Compute Pool | MONITOR | View status |
| Feature Store schema | USAGE + CREATE TABLE | Register entities/FVs |
| Task | OPERATE | Resume/suspend |
| Task | MONITOR | View execution history |

### Cost Attribution Views (ACCOUNT_USAGE)

| View | Tracks |
|---|---|
| `WAREHOUSE_METERING_HISTORY` | Warehouse credits |
| `SNOWPARK_CONTAINER_SERVICES_HISTORY` | Compute pool / SPCS credits |
| `DYNAMIC_TABLE_REFRESH_HISTORY` | Dynamic table (managed FV) refresh costs |
| `TASK_HISTORY` | Task execution details |
| `QUERY_HISTORY` | Per-query cost (with QUERY_TAG) |

### Monitoring APIs

```python
# ML Observability
from snowflake.ml.monitoring import ModelMonitor

monitor = ModelMonitor(
    session=session,
    name="my_monitor",
    source_config={...},
    model_monitor_config={...}
)
# Supported: regression, binary classification ONLY
```

```sql
-- Query tag for cost attribution
ALTER SESSION SET QUERY_TAG = 'ml_pipeline:training';

-- Resource monitor (warehouses only)
CREATE RESOURCE MONITOR ml_monitor
  WITH CREDIT_QUOTA = 100
  TRIGGERS ON 90 PERCENT DO NOTIFY
           ON 100 PERCENT DO SUSPEND;
```

### Security Policies

| Policy | Purpose |
|---|---|
| Masking Policy | Column-level data masking (inherited by dynamic tables) |
| Row Access Policy | Row-level filtering |
| Network Policy | IP allowlisting |
| External Access Integration (EAI) | Control outbound network from compute |
| Network Rule | Define allowed external endpoints |

---

## Top 20 Must-Remember Facts

1. `FeatureStore(session, db, schema, default_warehouse)` — 4 required params
2. `refresh_freq` set = managed FV (dynamic table); `None` = external FV (view)
3. `spine_timestamp_col` enables point-in-time correctness (ASOF join)
4. `join_method="cte"` required for time-windowed (tiled) feature views
5. `Feature.sum/count/avg/last_n/approx_count_distinct` — 5 aggregation types for tiled FVs
6. `offset` must be a multiple of `feature_granularity`
7. BayesOpt works with `uniform` ONLY; use RandomSearch for mixed param types
8. ML Functions (FORECAST, etc.) are NOT in Model Registry — they are separate SQL objects
9. SQL cells use warehouse; Python cells use compute pool in Container Runtime
10. `mv.run(df, function_name="predict")` for batch inference in Python
11. SQL inference: `DB.SCHEMA.MODEL!METHOD(cols...)` — note the `!` separator
12. ML Observability supports regression + binary classification ONLY
13. Resource monitors can suspend WAREHOUSES but NOT compute pools
14. Task Graph: only ROOT task has SCHEDULE; children use AFTER
15. Container Runtime max session: 7 days; idle timeout: 1hr default, 72hr max
16. One notebook per user per compute node (set MAX_NODES > 1 for multiple users)
17. `GRANT USAGE ON MODEL` allows inference access to other roles
18. Feature views are immutable after registration — new version required for changes
19. `AUTO_SUSPEND_SECS` + `MAX_NODES` are the levers for compute pool cost control
20. `ALTER SESSION SET QUERY_TAG = 'value'` for cost attribution in QUERY_HISTORY

---

## Key Differences Tables

### Managed vs External Feature Views

| | Managed | External |
|---|---|---|
| Backing object | Dynamic Table | View |
| `refresh_freq` | Required (e.g., "1h") | `None` |
| Maintenance | Snowflake auto-refreshes | You manage (dbt, scripts) |
| Storage cost | Yes (materialized) | No |
| Incremental refresh | Yes (with change tracking) | N/A |
| Best for | Snowflake-native pipelines | External orchestration |

### Warehouse vs Compute Pool

| | Virtual Warehouse | Compute Pool |
|---|---|---|
| Hardware | CPU only | CPU + GPU |
| Use for | SQL, ML Functions, Registry inference | Training, notebooks, SPCS, ML Jobs |
| Scaling | Auto multi-cluster | Manual MIN/MAX_NODES |
| Suspend control | AUTO_SUSPEND (seconds) | AUTO_SUSPEND_SECS |
| Custom packages | No | Yes (pip, conda, containers) |
| Resource monitors | Yes | No |

### generate_training_set vs generate_dataset

| | generate_training_set | generate_dataset |
|---|---|---|
| Output | Snowpark DataFrame | Dataset object |
| Materialized | No (lazy, unless saved) | Always materialized |
| Immutable | No | Yes |
| Versioned | No | Yes |
| Use case | Experimentation | Production pipelines |

### ML Functions vs Model Registry Models

| | ML Functions | Model Registry |
|---|---|---|
| Created via | SQL (`CREATE SNOWFLAKE.ML.*`) | Python (`registry.log_model()`) |
| Stored as | SQL model objects | Registry model versions |
| Invoked via | `CALL model!METHOD()` | `mv.run()` or `MODEL!PREDICT()` |
| Frameworks | Built-in algorithms only | Any (sklearn, XGB, PyTorch, custom) |
| Training | Automatic (SQL params) | You train externally |
| GPU support | No | Yes (via compute pool) |

***
[< Practice Questions](./Practice_Questions.md) | **Complete Study Guide** | [Exam Strategy >](./Exam_Strategy.md)
