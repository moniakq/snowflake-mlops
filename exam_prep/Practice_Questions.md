[< Exam Strategy](./Exam_Strategy.md) | **Practice Questions** | [Study Guide >](./Study_Guide.md)
***

**DISCLAIMER:** These are AI-generated practice questions for study purposes only. They do not contain actual exam content. If they happen to match exam questions, it is purely coincidental.

# SnowPro Advanced: MLOps Engineer Practice Questions

100 questions distributed by domain weight. Answers with explanations at the bottom.

---

## Domain 1: Data Preparation and Feature Engineering (Questions 1-20)

**Q1.** Which `snowflake-ml-python` namespace contains the Feature Store classes?

A) `snowflake.ml.data`
B) `snowflake.ml.modeling`
C) `snowflake.ml.registry`
D) `snowflake.ml.feature_store`

**Q2.** What distinguishes a managed feature view from an external feature view?

A) Managed requires dbt; external uses Snowflake SQL
B) Managed uses views; external uses dynamic tables
C) Managed has `refresh_freq` set; external has `refresh_freq=None`
D) Managed is free; external costs credits

**Q3.** Which parameter enables point-in-time correctness when generating a training set from the Feature Store?

A) `point_in_time=True`
B) `asof_col`
C) `spine_timestamp_col`
D) `temporal_join=True`

**Q4.** When generating a training set that includes time-windowed (tiled) feature views, what additional parameter is required?

A) `tiled=True`
B) `windowed_join=True`
C) `temporal_mode="tiled"`
D) `join_method="cte"`

**Q5.** Which Feature class methods are available for time-windowed aggregation? (SELECT 3)

A) `Feature.median(column, window)`
B) `Feature.sum(column, window)`
C) `Feature.avg(column, window)`
D) `Feature.count(column, window)`
E) `Feature.mode(column, window)`

**Q6.** A team uses dbt to compute customer features and wants to register them in the Feature Store. Which approach is correct?

A) Import the dbt DAG into Snowflake Task Graph
B) Use StreamSource pointing to the dbt output
C) Create an external feature view referencing the dbt-maintained table
D) Create a managed feature view referencing the dbt output table

**Q7.** What is the `feature_granularity` parameter in time-windowed feature views?

A) The minimum window size allowed
B) The number of decimal places in feature values
C) The tile size — how frequently partial aggregates are computed
D) The precision of the timestamp column

**Q8.** Which function produces a versioned, immutable training dataset from the Feature Store?

A) `fs.create_snapshot()`
B) `fs.generate_dataset()`
C) `fs.materialize_features()`
D) `fs.generate_training_set()`

**Q9.** What happens after a feature view is registered?

A) It immediately starts serving online features
B) Its feature definitions can be freely modified
C) Its feature definitions are immutable; create a new version to change
D) It must be manually refreshed for the first time

**Q10.** A data engineer needs features accessible from both Snowflake and Spark. Which storage option should they use?

A) External feature view backed by a standard table
B) Dataset object with cross-engine flag
C) Managed feature view with `refresh_freq="1h"`
D) Iceberg-backed feature view

**Q11.** How do you resolve column name conflicts when joining multiple feature views in a training set?

A) Column conflicts cause an automatic error with no workaround
B) Only one feature view can be joined at a time
C) Rename columns in the source DataFrame
D) Use `auto_prefix=True` or `.with_name()` on feature views

**Q12.** What does the `offset` parameter do in time-windowed features?

A) Shifts the lookback window into the past for comparison features (e.g., WoW)
B) Delays feature refresh by the offset duration
C) Offsets the timestamp column by the specified amount
D) Adds a buffer to handle late-arriving data

**Q13.** Which preprocessing class from `snowflake.ml` would you use to scale numeric features to a [0, 1] range?

A) `Normalizer`
B) `RobustScaler`
C) `MinMaxScaler`
D) `StandardScaler`

**Q14.** What is the purpose of the `spine` DataFrame when generating training sets from the Feature Store?

A) It defines the feature transformations to apply
B) It provides the entity keys and timestamps for point-in-time joins
C) It specifies which feature views to include
D) It stores the output schema of the training set

**Q15.** Which method retrieves a previously registered feature view from the Feature Store?

A) `fs.load_feature_view(name, version)`
B) `fs.get_feature_view(name, version)`
C) `fs.retrieve_feature_view(name, version)`
D) `fs.read_feature_view(name, version)`

**Q16.** What is the role of an `Entity` in the Snowflake Feature Store?

A) It defines the data types of feature columns
B) It specifies the refresh schedule for feature views
C) It represents the join key(s) used to look up features
D) It stores metadata about feature lineage

**Q17.** How does the Feature Store handle schema evolution for managed feature views?

A) Columns can be added or removed freely at any time
B) A new version of the feature view must be created for schema changes
C) Schema changes are applied automatically via ALTER TABLE
D) The dynamic table is dropped and recreated on schema change

**Q18.** Which Dataset method returns a Snowpark DataFrame for downstream processing?

A) `ds.to_snowpark_dataframe()`
B) `ds.read.to_snowpark_dataframe()`
C) `ds.as_dataframe()`
D) `ds.load()`

**Q19.** What happens if you call `generate_dataset` with the same name and version that already exists?

A) It overwrites the existing dataset
B) It raises an error because datasets are immutable
C) It appends new data to the existing dataset
D) It creates a new version automatically

**Q20.** Which parameter in a managed feature view controls how often the underlying dynamic table refreshes?

A) `schedule_interval`
B) `refresh_freq`
C) `target_lag`
D) `update_frequency`

---

## Domain 2: MLOps Infrastructure and Management (Questions 21-40)

**Q21.** A data scientist wants to train an XGBoost model using GPU compute. Which compute option should they use?

A) Virtual warehouse with GPU
B) ML Functions with GPU parameter
C) Compute pool with GPU_NV_S instance
D) Snowpark Container Services only

**Q22.** Where do Python cells execute in a Container Runtime notebook?

A) Snowflake serverless
B) Compute pool
C) Virtual warehouse
D) Local client

**Q23.** What is the maximum session duration for a Container Runtime notebook?

A) 72 hours
B) 30 days
C) 7 days
D) 24 hours

**Q24.** Which search algorithm in the HPO API works ONLY with `uniform` sampling?

A) GridSearch
B) RandomSearch
C) All algorithms support all sampling types
D) BayesOpt

**Q25.** How does the HPO training function report results back to the tuner?

A) `tuner.log_metric("accuracy", value)`
B) `mlflow.log_metric("accuracy", value)`
C) `ctx.report(metrics={"accuracy": value}, model=model)`
D) `return {"accuracy": value}`

**Q26.** What is required to install pip packages in a Container Runtime notebook? (SELECT 2)

A) A custom Docker image
B) Network Rule allowing the package source
C) ACCOUNTADMIN role at runtime
D) External Access Integration (EAI)

**Q27.** A data scientist has a search space with both continuous (`learning_rate`) and discrete (`n_layers`) parameters. Which search algorithm should they use?

A) BayesOpt (most efficient for all types)
B) GridSearch (only option for discrete)
C) RandomSearch (supports mixed param types)
D) BayesOpt with type casting

**Q28.** Which distributed training class is used for XGBoost in Snowflake?

A) `XGBoostDistributor`
B) `DistributedXGBoost`
C) `XGBEstimator`
D) `XGBScaler`

**Q29.** Which `DataConnector` method produces a PyTorch-compatible dataset?

A) `connector.as_pytorch()`
B) `connector.to_torch_dataset()`
C) `connector.to_pytorch()`
D) `connector.get_torch_loader()`

**Q30.** How do you submit an ML Job to run on a compute pool?

A) `CREATE ML_JOB ... ON COMPUTE_POOL ...`
B) Submit via SPCS service definition
C) Use the `@remote` decorator with `compute_pool` parameter
D) `EXECUTE JOB ... USING COMPUTE_POOL ...`

**Q31.** In the HPO API, what function does the trainable call to access its trial's hyperparameters?

A) `trial.params`
B) `get_tuner_context()`
C) `config.get_hyperparams()`
D) `get_params()`

**Q32.** A company wants to reduce costs for their ML training compute pool that is idle 80% of the time. Which setting is most effective?

A) Set MIN_NODES = 0
B) Change to a smaller INSTANCE_FAMILY
C) Set AUTO_SUSPEND_SECS = 300
D) Reduce MAX_NODES to 1

**Q33.** Which of the following correctly describes a `CustomModel` in Snowflake ML?

A) Any scikit-learn model wrapped in a Snowpark UDF
B) A model deployed to SPCS with a custom Docker image
C) A user-defined class extending `custom_model.CustomModel` with `@inference_api` methods
D) A model trained exclusively using Snowflake ML Functions

**Q34.** What is the correct way to track experiments in Snowflake ML?

A) Use the built-in `snowflake.ml.experiment` module
B) Write experiment results to a standard Snowflake table
C) Log model versions with metrics/tags via the Model Registry
D) Use MLflow with a Snowflake tracking server

**Q35.** Which compute pool instance family provides GPU access for deep learning?

A) `HIGHMEM_*`
B) `GPU_NV_*`
C) `STANDARD_*`
D) `COMPUTE_*`

**Q36.** A notebook user gets an error that packages cannot be installed. What is the most likely missing configuration?

A) The compute pool is too small
B) Package caching is disabled
C) No External Access Integration (EAI) or Network Rule configured
D) The user lacks ACCOUNTADMIN role

**Q37.** What is the minimum number of nodes a compute pool can scale down to when `AUTO_SUSPEND_SECS` is configured?

A) 0 (all nodes suspended)
B) 1 (at least one node stays active)
C) Equal to MIN_NODES setting
D) Half of MAX_NODES

**Q38.** Which statement about Container Runtime notebooks and warehouses is TRUE?

A) SQL cells run on the compute pool alongside Python cells
B) Python cells use the warehouse; SQL cells use the compute pool
C) SQL cells run on the attached warehouse; Python cells run on the compute pool
D) Both SQL and Python cells require only a warehouse

**Q39.** What does the `@remote` decorator's `stage` parameter specify?

A) The output location for model artifacts
B) The Git repository stage for version control
C) The Snowflake stage used for uploading code and dependencies
D) The staging area for intermediate computation results

**Q40.** Which HPO metric goal instructs the tuner to find the minimum value?

A) `goal="min"`
B) `goal="minimize"`
C) `direction="minimize"`
D) `optimize="min"`

---

## Domain 3: Model Serving and Deployment Operations (Questions 41-55)

**Q41.** What is the SQL syntax for calling inference on a registered model?

A) `SELECT predict(DB.SCHEMA.MODEL_NAME, columns...)`
B) `EXECUTE MODEL DB.SCHEMA.MODEL_NAME(columns...)`
C) `SELECT DB.SCHEMA.MODEL_NAME!PREDICT(columns...)`
D) `CALL MODEL.predict(data)`

**Q42.** Which Python method runs batch inference on a model version?

A) `mv.predict(df)`
B) `mv.execute(df, method="predict")`
C) `mv.run(df, function_name="predict")`
D) `mv.inference(df)`

**Q43.** Which frameworks can be logged to the Snowflake Model Registry? (SELECT 3)

A) Spark MLlib (native)
B) scikit-learn
C) PyTorch
D) XGBoost
E) SNOWFLAKE.ML.FORECAST models

**Q44.** Which method shows available inference functions for a model version?

A) `mv.list_methods()`
B) `mv.describe()`
C) `mv.show_functions()`
D) `mv.get_api()`

**Q45.** A model needs to serve real-time predictions via REST API. Which approach is most appropriate?

A) Task Graph with streaming
B) ML Functions
C) SPCS service with custom container
D) Model Registry with warehouse inference

**Q46.** How do you set a model version as the production endpoint using aliases?

A) `model.promote(mv, "production")`
B) `registry.set_production(model, mv)`
C) `mv.set_alias("production")`
D) `mv.set_tag("env", "production")`

**Q47.** What is the correct approach to roll back a model to a previous version?

A) Drop and recreate the model object
B) Change the default version or update the alias to point to the previous version
C) Delete the current version and re-register the old one
D) Use `registry.rollback(model, version)`

**Q48.** Where are ML Function models (FORECAST, ANOMALY_DETECTION) stored?

A) In an internal stage
B) In the Snowflake Model Registry
C) As SQL model objects (NOT in Model Registry)
D) In Snowpark Container Services

**Q49.** What is the correct way to create a multi-series forecasting model?

A) Pass multiple `TARGET_COLNAME` values
B) Use the `MULTI_SERIES=TRUE` flag
C) Use `SERIES_COLNAME` parameter in the CREATE statement
D) Create separate models for each series

**Q50.** A team wants to migrate a model from MLflow to Snowflake. What is the recommended approach?

A) Deploy the MLflow model server as an SPCS service
B) Convert to a Snowflake ML Function
C) Log the model artifact using `registry.log_model()` with the appropriate framework handler
D) Export as ONNX and upload to a stage

**Q51.** What privilege is needed to run inference on a model you do not own?

A) EXECUTE on the model
B) SELECT on the model
C) USAGE on the model
D) OPERATE on the model

**Q52.** Which statement about model versions is TRUE?

A) Versions are automatically deleted after 90 days
B) Only the default version can be used for inference
C) Each version is immutable once logged — metrics and tags can be updated but artifacts cannot
D) A model can have unlimited versions with no storage overhead

**Q53.** What is the difference between a model's `default` version and an `alias`?

A) There is no difference; they are synonyms
B) Default is set at creation; aliases cannot be changed after assignment
C) Default is the version used when no version is specified; aliases are named pointers to any version
D) Aliases are only for SPCS-deployed models

**Q54.** Which method deletes a specific model version from the registry?

A) `model.drop_version(version_name)`
B) `model.delete_version(version_name)`
C) `registry.remove_model_version(model, version)`
D) `mv.delete()`

**Q55.** What happens when you call inference on a model alias that points to a version?

A) It runs inference on the version the alias currently points to
B) It creates a copy of the version and runs on the copy
C) It always uses the default version regardless of alias
D) Aliases cannot be used for inference directly

---

## Domain 4: Pipeline Orchestration and Automation (Questions 56-72)

**Q56.** In a Task Graph, which task has the SCHEDULE property?

A) The final task
B) All tasks
C) Root task only
D) Child tasks only

**Q57.** What SQL command starts (resumes) a Task Graph DAG?

A) `START TASK root`
B) `ALTER TASK root RESUME`
C) `EXECUTE TASK root`
D) `CREATE TASK root RESUME`

**Q58.** What does the `WHEN` clause do in a Task definition?

A) Defines the task timeout
B) Sets the timezone for scheduling
C) Specifies when the task was created
D) Conditionally executes the task based on a boolean expression

**Q59.** How do you make a task execute only when new data arrives in a stream?

A) `TRIGGER ON INSERT`
B) `WHEN SYSTEM$STREAM_HAS_DATA('stream_name')`
C) `WHEN NEW_DATA = TRUE`
D) `AFTER data_task IF CHANGED`

**Q60.** Which SQL command fetches the latest code from a Git repository in Snowflake?

A) `UPDATE REPOSITORY my_repo`
B) `REFRESH GIT REPOSITORY my_repo`
C) `ALTER GIT REPOSITORY my_repo FETCH`
D) `CALL GIT_PULL('my_repo')`

**Q61.** How do you execute a SQL script stored in a Git repository stage?

A) `CALL EXECUTE_FILE(@repo/branches/main/deploy.sql)`
B) `SOURCE @repo/branches/main/deploy.sql`
C) `EXECUTE IMMEDIATE FROM @repo/branches/main/deploy.sql`
D) `RUN SCRIPT @repo/branches/main/deploy.sql`

**Q62.** What authentication method allows GitHub Actions to connect to Snowflake without storing passwords?

A) OAuth client credentials
B) SAML SSO
C) Key-pair authentication with encrypted private key
D) OIDC (OpenID Connect) with security integration

**Q63.** Which Snowflake CLI command deploys a Snowpark stored procedure?

A) `snow deploy --type procedure`
B) `snow snowpark deploy`
C) `snow procedure deploy`
D) `snow object create procedure`

**Q64.** In a CI/CD pipeline, what is the correct order of stages for ML model deployment?

A) Deploy, Train, Validate, Test
B) Train, Test, Validate, Deploy
C) Deploy, Monitor, Retrain, Validate
D) Test code, Build/Train model, Validate metrics, Deploy

**Q65.** A production model's accuracy has dropped below the threshold. Which automation pattern triggers retraining?

A) Model Registry webhook
B) Resource monitor alert
C) Compute pool auto-scaling
D) Task Graph with WHEN clause checking a metric table/stream

**Q66.** Which approach implements blue/green deployment for ML models in Snowflake?

A) Create duplicate Task Graphs and switch schedules
B) Use model aliases — swap the "production" alias between versions
C) Deploy two separate SPCS services and swap DNS
D) Use Snowflake Streams to route traffic

**Q67.** What is the purpose of `CREATE API INTEGRATION` in the context of Git repositories?

A) Create a REST API for the ML pipeline
B) Connect to an external MLflow server
C) Allow Snowflake to access the external Git provider (GitHub, GitLab, etc.)
D) Authenticate API calls to the model endpoint

**Q68.** A Task Graph has tasks A (root) -> B -> C -> D. Task C fails. What happens to Task D?

A) The entire graph restarts from A
B) Task D is skipped (not executed)
C) Task D runs but logs a warning
D) Task D runs with default values

**Q69.** Which command lists all tasks in a schema with their state?

A) `DESCRIBE TASKS IN my_schema`
B) `LIST TASKS`
C) `SHOW TASKS IN SCHEMA my_schema`
D) `SELECT * FROM INFORMATION_SCHEMA.TASKS`

**Q70.** What is the purpose of a finalizer task in a Task Graph?

A) It runs cleanup logic regardless of whether predecessor tasks succeeded or failed
B) It sends an email notification when the graph completes
C) It marks the graph as complete in the metadata store
D) It is the last task in the DAG by default

**Q71.** Which system function returns the current run's graph_run_group_id for task observability?

A) `SYSTEM$GET_TASK_RUN_ID()`
B) `SYSTEM$TASK_RUNTIME_INFO('CURRENT_ROOT_TASK_UUID')`
C) `SYSTEM$GET_GRAPH_ID()`
D) `CURRENT_TASK_GRAPH_RUN_GROUP_ID()`

**Q72.** How do you pass data between tasks in a Task Graph without using tables?

A) Use task return values with `SYSTEM$GET_PREDECESSOR_RETURN_VALUE('task_name')`
B) Use session variables shared across tasks
C) Use Snowflake Streams between tasks
D) Data cannot be passed between tasks without tables

---

## Domain 5: Governance, Security, and Monitoring (Questions 73-100)

**Q73.** Which model types does ML Observability currently support? (SELECT 2)

A) Multi-class classification
B) Regression
C) Binary classification
D) Clustering
E) Time-series forecasting

**Q74.** Can resource monitors suspend compute pools?

A) Only if the compute pool has AUTO_SUSPEND disabled
B) Yes, just like warehouses
C) No, resource monitors only suspend warehouses
D) Yes, but only with ACCOUNTADMIN

**Q75.** Which SQL statement sets a query tag for cost attribution?

A) `ALTER SESSION SET QUERY_TAG = 'ml_pipeline'`
B) `SET TAG QUERY = 'ml_pipeline'`
C) `ALTER QUERY SET TAG = 'ml_pipeline'`
D) `ALTER SESSION SET COST_TAG = 'ml_pipeline'`

**Q76.** Which ACCOUNT_USAGE view shows Container Runtime / SPCS compute costs?

A) `CONTAINER_RUNTIME_HISTORY`
B) `SNOWPARK_CONTAINER_SERVICES_HISTORY`
C) `WAREHOUSE_METERING_HISTORY`
D) `COMPUTE_POOL_USAGE`

**Q77.** What triggers automatic lineage capture in Snowflake ML?

A) Running a lineage DAG
B) Enabling lineage tracking at the account level
C) Feature Store and Model Registry operations (automatic)
D) Manual configuration via ALTER MODEL

**Q78.** Which privilege allows a role to start/stop a compute pool?

A) MONITOR
B) USAGE
C) OWNERSHIP
D) OPERATE

**Q79.** How are masking policies handled in Feature Store managed feature views (dynamic tables)?

A) They must be applied separately to the dynamic table
B) Masking policies are not supported on dynamic tables
C) They are inherited from the source table
D) They only apply during training set generation

**Q80.** A model's AUC has dropped from 0.92 to 0.78 over the past month. Which ML Observability dimension would surface this?

A) Drift
B) Volume
C) Latency
D) Performance

**Q81.** What is the correct approach to grant model inference access to an analyst role?

A) `GRANT SELECT ON MODEL ... TO ROLE analyst`
B) `GRANT EXECUTE ON MODEL ... TO ROLE analyst`
C) `GRANT PREDICT ON MODEL ... TO ROLE analyst`
D) `GRANT USAGE ON MODEL ... TO ROLE analyst`

**Q82.** Which combination of settings controls compute pool spending? (SELECT 2)

A) `CREDIT_QUOTA` on compute pool
B) `MAX_NODES`
C) Resource monitors
D) `AUTO_SUSPEND_SECS`
E) Dynamic scaling policies

**Q83.** What does the ML Observability "drift" metric measure?

A) The difference between training data distribution and current inference data distribution
B) The time delay between model training and deployment
C) The rate of change in model parameters over time
D) Network latency between the model and the client

**Q84.** Which ACCOUNT_USAGE view provides information about model inference volume?

A) `MODEL_INFERENCE_HISTORY`
B) `ML_MODEL_USAGE`
C) `QUERY_HISTORY` (filtered by model inference queries)
D) `MODEL_VERSION_HISTORY`

**Q85.** What is the purpose of `OBJECT_DEPENDENCIES` view in the context of ML pipelines?

A) It shows which models depend on which feature views and tables
B) It tracks the execution order of tasks
C) It lists all installed Python packages
D) It monitors compute pool resource allocation

**Q86.** Which role privilege allows viewing compute pool metrics without the ability to modify it?

A) OPERATE
B) MONITOR
C) USAGE
D) SELECT

**Q87.** How do you configure a model monitor to alert when prediction drift exceeds a threshold?

A) Create a resource monitor on the model
B) Set up a Snowflake Alert with a query checking drift metrics
C) Use `model.set_drift_threshold(0.1)`
D) Configure an email notification in the Model Registry

**Q88.** What is the relationship between Access History and ML lineage in Snowflake?

A) They are completely independent systems
B) Access History captures read/write patterns that feed into the lineage graph
C) ML lineage replaces Access History for ML objects
D) Access History only tracks warehouse queries, not ML operations

**Q89.** Which governance feature ensures that sensitive columns in source tables are protected when accessed through feature views?

A) Row Access Policies
B) Dynamic Data Masking (column-level masking policies)
C) Network Policies
D) Object Tagging

**Q90.** What is the recommended approach for cost allocation across multiple ML projects sharing a compute pool?

A) Create separate compute pools for each project
B) Use query tags combined with QUERY_HISTORY analysis
C) Assign different warehouses to each project
D) Resource monitors per project

**Q91.** Which view shows the lineage between Feature Store entities and Model Registry models?

A) `INFORMATION_SCHEMA.OBJECT_DEPENDENCIES`
B) `DATA_SHARING_USAGE`
C) `ACCESS_HISTORY` combined with `OBJECT_DEPENDENCIES`
D) `MODEL_LINEAGE_HISTORY`

**Q92.** What happens to model lineage when a feature view used in training is dropped?

A) The lineage is automatically deleted
B) The lineage record is preserved showing the historical dependency
C) The model is automatically invalidated
D) An error is raised preventing the drop

**Q93.** Which metric in ML Observability indicates that the model is receiving fewer predictions than expected?

A) Drift
B) Performance
C) Latency
D) Volume (prediction count anomaly)

**Q94.** How do you audit who accessed a specific model version for inference?

A) Check `QUERY_HISTORY` filtering for the model object reference
B) Use `MODEL_ACCESS_LOG` view
C) Check `LOGIN_HISTORY` for the model role
D) Model access is not auditable

**Q95.** What is the effect of revoking USAGE on a model from a role that is currently running inference?

A) Active queries complete; new queries are denied
B) Active queries are immediately terminated
C) The revocation is queued until all active queries finish
D) Nothing happens until the session ends

**Q96.** Which network security feature restricts which external endpoints a compute pool can access?

A) IP Allow Lists
B) Network Policies
C) Network Rules with External Access Integrations
D) Security Integrations

**Q97.** What is the purpose of `ENABLE_SCHEMA_EVOLUTION` in the context of ML data pipelines?

A) It allows dynamic tables to automatically adapt to upstream schema changes
B) It enables model versioning in the registry
C) It permits feature views to add new features without re-registration
D) It tracks schema changes in the lineage graph

**Q98.** Which privilege is required to create a compute pool?

A) CREATE COMPUTE POOL on the account
B) SYSADMIN role or higher
C) CREATE WAREHOUSE privilege
D) MANAGE COMPUTE POOLS privilege

**Q99.** How do you monitor the health status of nodes in a compute pool?

A) `SHOW COMPUTE POOLS` and check the `state` column
B) `DESCRIBE COMPUTE POOL my_pool` shows node-level status
C) `SELECT SYSTEM$GET_COMPUTE_POOL_STATUS('my_pool')`
D) Check the `COMPUTE_POOL_STATUS` ACCOUNT_USAGE view

**Q100.** What is the retention period for ML Observability metrics by default?

A) 30 days
B) 90 days
C) 12 months
D) Indefinite (until manually deleted)

---

## Answers

| Q | Answer | Explanation |
|---|---|---|
| 1 | D | Feature Store classes are in `snowflake.ml.feature_store` |
| 2 | C | Managed: `refresh_freq` set (dynamic table); External: `None` (view) |
| 3 | C | `spine_timestamp_col` enables point-in-time ASOF joins |
| 4 | D | `join_method="cte"` required for tiled feature views |
| 5 | B, C, D | `sum`, `count`, `avg` are supported; `median` and `mode` are not |
| 6 | C | External FVs are for externally-maintained tables (dbt, etc.) |
| 7 | C | `feature_granularity` is the tile computation interval |
| 8 | B | `generate_dataset` creates versioned immutable datasets |
| 9 | C | Feature views are immutable after registration |
| 10 | D | Iceberg-backed FVs enable cross-engine access (Spark, Trino) |
| 11 | D | `auto_prefix=True` or `.with_name()` resolves conflicts |
| 12 | A | `offset` shifts window into past for WoW/MoM comparisons |
| 13 | C | `MinMaxScaler` scales to [0, 1] range |
| 14 | B | The spine provides entity keys + timestamps for point-in-time feature lookups |
| 15 | B | `fs.get_feature_view(name, version)` retrieves a registered feature view |
| 16 | C | Entities define the join keys used for feature lookups |
| 17 | B | Feature views are immutable; schema changes require a new version |
| 18 | B | `ds.read.to_snowpark_dataframe()` returns a Snowpark DataFrame from a Dataset |
| 19 | B | Datasets are immutable; attempting to recreate with same name/version raises an error |
| 20 | B | `refresh_freq` controls the refresh interval of the underlying dynamic table |
| 21 | C | Compute pools with GPU instances for GPU training |
| 22 | B | Python cells execute on the compute pool |
| 23 | C | Maximum session is 7 days |
| 24 | D | BayesOpt only supports `uniform` sampling |
| 25 | C | `ctx.report(metrics={...}, model=model)` reports to tuner |
| 26 | B, D | EAI + Network Rule required for external pip installs |
| 27 | C | RandomSearch supports both continuous and discrete params |
| 28 | C | `XGBEstimator` from `snowflake.ml.modeling.distributors.xgboost` |
| 29 | B | `connector.to_torch_dataset()` |
| 30 | C | The `@remote` decorator with `compute_pool` submits ML Jobs |
| 31 | B | `get_tuner_context()` provides access to trial hyperparameters |
| 32 | C | `AUTO_SUSPEND_SECS` suspends idle nodes quickly to save cost |
| 33 | C | CustomModel extends the base class with `@inference_api` methods |
| 34 | C | Model Registry stores versions with metrics and tags for tracking |
| 35 | B | `GPU_NV_*` instance families provide NVIDIA GPU access |
| 36 | C | Missing EAI/Network Rule prevents external package installation |
| 37 | C | Compute pool scales down to MIN_NODES; nodes below MIN_NODES are suspended |
| 38 | C | SQL cells use the warehouse; Python cells run on the compute pool |
| 39 | C | The `stage` parameter specifies where code/dependencies are uploaded |
| 40 | B | `goal="minimize"` instructs the tuner to minimize the metric |
| 41 | C | `DB.SCHEMA.MODEL_NAME!PREDICT(columns...)` |
| 42 | C | `mv.run(df, function_name="predict")` |
| 43 | B, C, D | sklearn, XGBoost, PyTorch. ML Function models cannot be logged to Registry |
| 44 | C | `mv.show_functions()` lists available inference methods |
| 45 | C | SPCS service with container for real-time REST endpoints |
| 46 | C | `mv.set_alias("production")` sets the alias |
| 47 | B | Change default version or update alias to previous version |
| 48 | C | ML Function models are SQL objects, NOT stored in Model Registry |
| 49 | C | `SERIES_COLNAME` parameter for multi-series forecasting |
| 50 | C | Log the model with `registry.log_model()` using appropriate handler |
| 51 | C | `USAGE` on model grants inference access |
| 52 | C | Versions are immutable; metrics/tags can update but artifacts cannot |
| 53 | C | Default is used when no version specified; aliases are named pointers to any version |
| 54 | A | `model.drop_version(version_name)` removes a specific version |
| 55 | A | Inference on an alias runs on whichever version the alias currently points to |
| 56 | C | Only the root task has SCHEDULE |
| 57 | B | `ALTER TASK root RESUME` starts the DAG |
| 58 | D | WHEN conditionally executes based on boolean expression |
| 59 | B | `SYSTEM$STREAM_HAS_DATA('stream_name')` checks for new data |
| 60 | C | `ALTER GIT REPOSITORY my_repo FETCH` pulls latest |
| 61 | C | `EXECUTE IMMEDIATE FROM @repo/branches/main/deploy.sql` |
| 62 | D | OIDC with security integration for passwordless CI/CD auth |
| 63 | B | `snow snowpark deploy` deploys Snowpark procedures |
| 64 | D | Test code, Build/Train, Validate metrics, Deploy |
| 65 | D | Task Graph with WHEN clause monitoring metric stream |
| 66 | B | Swap model aliases between versions for blue/green |
| 67 | C | API integration authenticates Snowflake access to external Git |
| 68 | B | Downstream tasks are skipped when upstream fails |
| 69 | C | `SHOW TASKS IN SCHEMA my_schema` lists tasks |
| 70 | A | Finalizer tasks run cleanup logic regardless of predecessor success/failure |
| 71 | B | `SYSTEM$TASK_RUNTIME_INFO('CURRENT_ROOT_TASK_UUID')` returns the run group ID |
| 72 | A | `SYSTEM$GET_PREDECESSOR_RETURN_VALUE` passes data between tasks without tables |
| 73 | B, C | Only regression and binary classification supported |
| 74 | C | Resource monitors only suspend warehouses, not compute pools |
| 75 | A | `ALTER SESSION SET QUERY_TAG = 'value'` |
| 76 | B | `SNOWPARK_CONTAINER_SERVICES_HISTORY` tracks SPCS/compute pool costs |
| 77 | C | Lineage is automatically captured from FS/Registry operations |
| 78 | D | OPERATE allows start/stop/resize of compute pools |
| 79 | C | Masking policies are inherited from source tables in dynamic tables |
| 80 | D | AUC dropping is a performance degradation metric |
| 81 | D | `GRANT USAGE ON MODEL` for inference access |
| 82 | B, D | `AUTO_SUSPEND_SECS` + `MAX_NODES` control compute pool costs |
| 83 | A | Drift measures distribution difference between training and inference data |
| 84 | C | Filter QUERY_HISTORY for model inference queries to track volume |
| 85 | A | OBJECT_DEPENDENCIES shows lineage between models, feature views, and tables |
| 86 | B | MONITOR privilege allows viewing metrics without modify access |
| 87 | B | Snowflake Alerts with drift-checking queries provide threshold-based alerting |
| 88 | B | Access History captures read/write patterns that feed into lineage |
| 89 | B | Dynamic Data Masking protects sensitive columns through feature views |
| 90 | B | Query tags + QUERY_HISTORY enable per-project cost attribution |
| 91 | C | ACCESS_HISTORY + OBJECT_DEPENDENCIES together show ML lineage |
| 92 | B | Lineage records are preserved even after source objects are dropped |
| 93 | D | Volume anomaly indicates fewer predictions than expected |
| 94 | A | QUERY_HISTORY filtered by model object reference shows who accessed the model |
| 95 | A | Active queries complete normally; new queries are denied after revocation |
| 96 | C | Network Rules + EAIs control which external endpoints compute pools can reach |
| 97 | A | ENABLE_SCHEMA_EVOLUTION allows dynamic tables to adapt to upstream changes |
| 98 | A | CREATE COMPUTE POOL privilege on the account is required |
| 99 | A | `SHOW COMPUTE POOLS` displays state information for compute pools |
| 100 | C | ML Observability metrics are retained for 12 months by default |

***
[< Exam Strategy](./Exam_Strategy.md) | **Practice Questions** | [Study Guide >](./Study_Guide.md)
