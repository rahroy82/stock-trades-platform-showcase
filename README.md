# Stock Trades Platform — Public Showcase

A portfolio showcase for a cloud-first stock-market data, machine-learning, and trading-signal research platform.

> **Live demo:** Deployment link will be added after the restricted AWS demo environment is available.

## Overview

The Stock Trades Platform is designed to support layered engagement for different kinds of users:

- **Guided Mode** presents simplified signals, automatic defaults, and plain-language explanations for newer retail traders.
- **Trader Mode** exposes more model insight, strategy controls, and pipeline activity without requiring full ML infrastructure knowledge.
- **Quant Mode** provides advanced feature selection, model comparison, experiment tracking, pipeline monitoring, and research controls.

The complete implementation is maintained in a private proprietary repository. This public repository documents the product, architecture, design decisions, and sanitized examples without distributing the production source code.

## Current capabilities

- Historical and incremental market-data ingestion
- Cloud-based S3 data-lake organization
- Curated OHLCV and machine-learning feature pipelines
- Chronological model training and holdout evaluation
- Walk-forward validation
- Experiment tracking and model comparison
- Probability-based signal generation
- Signal-quality safeguards
- FastAPI backend services
- Streamlit research and operations dashboard
- Guided, Trader, and Quant experience modes
- Multi-job pipeline monitoring
- Docker and AWS deployment foundation

## Architecture

```text
Market-data providers
        |
        v
Ingestion and normalization
        |
        v
Amazon S3 data lake
  | raw
  | curated bars
  | ML features
  | model artifacts
        |
        v
Model training and evaluation
  | chronological holdout
  | walk-forward validation
  | experiment comparison
        |
        v
FastAPI service layer
        |
        +-------------------+
        |                   |
        v                   v
Retail-facing UI      Internal quant UI
Guided / Trader       Quant / Operations
```

See [Architecture Overview](docs/ARCHITECTURE_OVERVIEW.md) for more detail.

## Product experience modes

| Mode | Intended user | Experience |
|---|---|---|
| Guided | Newer retail traders | Simplified signals, automatic defaults, educational explanations |
| Trader | Experienced retail traders | Strategy insight, model comparison, pipeline activity |
| Quant | Researchers and internal operators | Full features, experiments, job monitoring, model diagnostics |

See [Product Modes](docs/PRODUCT_MODES.md).

## Signal philosophy

The platform separates three concepts:

- **Prediction:** A model output such as UP or DOWN with a probability.
- **Signal:** A decision layer that converts model output into BUY_CANDIDATE, HOLD_NEUTRAL, or SELL_OR_AVOID.
- **Eligibility:** A final safeguard layer that blocks action when model quality, data freshness, history, or other controls fail.

The public examples in this repository are synthetic and are not investment recommendations.

## Public demo plan

The restricted demo will be deployed using:

```text
Private GitHub repository
        |
        v
GitHub Actions
        |
        v
Private Amazon ECR images
        |
        v
Amazon ECS services
        |
        v
Public restricted demo URL
```

The demo environment is expected to:

- Enable Guided and Trader experiences
- Restrict or preview advanced Quant controls
- Use controlled tickers and sanitized or delayed data
- Disable unrestricted pipeline execution
- Disable live trading and automated order placement
- Hide internal commands, credentials, logs, and infrastructure details
- Apply rate limits and access safeguards

## Documentation

- [Architecture Overview](docs/ARCHITECTURE_OVERVIEW.md)
- [Product Modes](docs/PRODUCT_MODES.md)
- [Modeling Approach](docs/MODELING_APPROACH.md)
- [Security and Limitations](docs/SECURITY_AND_LIMITATIONS.md)
- [Public Roadmap](docs/ROADMAP.md)
- [Demo Samples](demo/README.md)

## Technology overview

- Python
- FastAPI
- Streamlit
- pandas
- DuckDB
- scikit-learn
- XGBoost
- Amazon S3
- AWS Glue
- Amazon Athena
- Amazon ECR
- Amazon ECS
- Terraform
- Docker
- GitHub Actions

## Repository scope

This repository intentionally excludes:

- Production source code
- Proprietary feature-engineering logic
- Pipeline orchestration implementation
- Model artifacts and training datasets
- AWS account and infrastructure configuration
- Credentials, environment files, and secrets
- Internal signal thresholds and ranking details
- SEC and news-ingestion implementation
- Automated trading functionality

## Ownership and use

Copyright © 2026 Rahaman Yusuf. All rights reserved.

This repository is provided for portfolio review and product demonstration. No license is granted to reproduce, distribute, commercialize, or build derivative implementations from proprietary materials referenced by this showcase.

See [NOTICE.md](NOTICE.md) for the full notice.

## Disclaimer

This project is a research and software-engineering demonstration. It does not provide financial, investment, legal, tax, or trading advice. Model outputs can be inaccurate, stale, or unsuitable for real-world decisions. No live-trading capability is offered through this public showcase.

## Platform Screenshots and Product Tours

### Guided Mode

[![Guided Mode](assets/screenshots/guided-mode.png)](assets/product-tour/Guided_Mode-Overview.pdf)

Simplified signals and automatic platform decisions for newer retail traders.

- [View Guided Mode Overview PDF](assets/product-tour/Guided_Mode-Overview.pdf)
- [View Guided Mode Latest Signal PDF](assets/product-tour/Guided_Mode-Latest_Signal.pdf)

### Trader Mode

[![Trader Mode](assets/screenshots/trader-mode.png)](assets/product-tour/Trader_Mode-Overview.pdf)

More strategy and model insight without exposing every research control.

- [View Trader Mode Overview PDF](assets/product-tour/Trader_Mode-Overview.pdf)
- [View Trader Mode Latest Signal PDF](assets/product-tour/Trader_Mode-Latest_Signal.pdf)
- [View Trader Mode Pipeline Activity PDF](assets/product-tour/Trader_Mode-Pipeline_Activity.pdf)

### Quant Mode

[![Quant Mode](assets/screenshots/quant-mode.png)](assets/product-tour/Quant_Mode-Feature_Selection.pdf)

Advanced feature selection, experiment comparison, pipeline monitoring, and model diagnostics.

- [View Quant Mode Feature Selection PDF](assets/product-tour/Quant_Mode-Feature_Selection.pdf)
- [View Quant Mode Model Results PDF](assets/product-tour/Quant_Mode-Model-Results.pdf)
- [View Quant Mode Pipeline Operations Center PDF](assets/product-tour/Quant_Mode-Pipeline-Operations-Center.pdf)
- [View Quant Mode Experiment Leaderboard PDF](assets/product-tour/Quant_Mode-Experiment_Leaderboard.pdf)

### Additional Views

| Latest Signal | Model Comparison | Pipeline Operations Center |
|---|---|---|
| ![Latest Signal](assets/screenshots/latest-signal.png) | ![Model Comparison](assets/screenshots/model-comparison.png) | ![Pipeline Operations Center](assets/screenshots/pipeline_operations-center.png) |

## System Architecture Diagram

The diagram below summarizes the platform's data, modeling, application, and deployment layers.

- [View the full architecture diagram](docs/ARCHITECTURE_DIAGRAM.md)
