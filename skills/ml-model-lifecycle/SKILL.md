---
name: ml-model-lifecycle
description: Design a reproducible machine learning workflow from dataset preparation through baseline training, evaluation, model registration, controlled rollout, and monitoring. Use for supervised ML pipelines and model refreshes.
---

# Machine learning model lifecycle

Start from the model's decision, acceptable error types, serving constraints, and baseline. Match the workflow to the project's actual batch, online, or on-device inference path.

## Establish repeatable evaluation

- Record the dataset version, label definition, model code, environment, preprocessing, and split assignment with the run. Split by the real unit of generalization, such as a customer, capture session, product lot, device, or time window, to keep related records out of both train and holdout sets.
- Fit transformations on training data. Compare new models on fixed evaluation sets. Review slices where aggregate metrics can hide problems and a representative stress set for unusual inputs. Choose operating thresholds on validation data and reserve the holdout for final comparison.
- Use metrics tied to decisions. For example, report false accepts and false rejects at the chosen threshold when they have different costs. Record the dataset and measurement context so scores from separate runs can be compared.

## Release a verifiable artifact

- Version the model artifact together with its input and output schema, transforms, label mapping, thresholds, metrics, and compatibility constraints. A registry or immutable artifact store can connect these records to the run.
- Keep the pipeline's stage inputs and outputs explicit. Make retryable stages idempotent, and preserve the model's identity across packaging and rollout. Compare serving predictions to offline predictions on the same samples to find training-serving skew.
- Define acceptance thresholds against the current baseline and require the appropriate downstream verification. For a rollout, track model and configuration versions in telemetry and keep a previous compatible version available for rollback.
- Monitor service health, missing features or input drift, and delayed quality signals when verified labels arrive. Treat drift as evidence to investigate. Retraining decisions should account for label delay, reproducible validation, and performance by slice.

## References

- [Google Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml)
- [Google Cloud MLOps architecture](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)
- [MLflow Model Registry](https://mlflow.org/docs/latest/ml/model-registry/)
