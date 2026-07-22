# Architecture Overview

## Purpose

The Stock Trades Platform is a cloud-first research system that connects market-data ingestion, feature engineering, model evaluation, signal serving, and user-facing workflows.

## Logical layers

### 1. Data providers

The platform supports a provider-aware policy:

- Long historical backfills use a historical market-data provider.
- Recent incremental refreshes use a separate API provider.
- A fallback path prevents an incremental provider failure from stopping the full workflow.

### 2. Data lake

Data is organized into logical layers:

```text
raw/
curated/bars/
curated/ml_features/
artifacts/models/
artifacts/walkforward/
artifacts/experiment_tracking/
artifacts/run_manifests/
```

Ticker symbols are normalized consistently before storage and processing.

### 3. Feature and model pipelines

The research workflow supports:

- Configurable feature groups
- Single-symbol and cross-symbol scopes
- Chronological train, validation, and test splits
- Out-of-sample holdout metrics
- Walk-forward evaluation
- Experiment deduplication and ranking
- Model-quality warnings and safeguards

### 4. Service layer

FastAPI exposes controlled endpoints for platform status, ticker status, feature metadata, validation, pipeline jobs, model comparison, signals, and experiments.

### 5. Experience layer

The interface adapts to Guided, Trader, and Quant use cases.

## Deployment direction

```text
Private source repository
        |
        v
CI/CD build
        |
        v
Private Amazon ECR
        |
        v
Amazon ECS
        |
        v
Load balancer and controlled public demo
```

Secrets are supplied at runtime rather than embedded in source code or container images.
