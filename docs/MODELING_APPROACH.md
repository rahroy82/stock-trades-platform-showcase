# Modeling Approach

## Research target

The current research workflow focuses on next-period directional classification. Models produce an estimated probability of an upward outcome.

## Evaluation principles

- Chronological data splits
- Separate training, validation, and test periods
- Out-of-sample holdout ranking
- Walk-forward evaluation
- No ranking based on training performance
- Duplicate experiment collapse by model, target, and feature set

## Signal layer

A model prediction does not automatically become an actionable signal. The platform applies a separate decision layer using prediction probability, model quality, dataset sufficiency, data freshness, warning limits, and other safeguards.

## Planned signal families

- Technical and price-action signals
- News sentiment
- SEC filing and XBRL fundamentals
- Filing-language change detection
- Signal attribution
- Backtesting with transaction costs
- Multi-signal fusion

Specific proprietary thresholds and implementation details are intentionally omitted.
