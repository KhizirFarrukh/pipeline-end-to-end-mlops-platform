# Pipeline: End-to-End MLOps Platform

Productionize one of the earlier models with the full operational stack: DVC data versioning, MLflow tracking, FastAPI serving, Docker, CI/CD, Evidently drift monitoring, and automated retraining triggers.

> **Status: planning.** This repository currently holds the project documentation. There is no code and there are no results yet.

## What it does

A model creates value only when it can be deployed, monitored and retrained reliably.

| | |
|---|---|
| **Input** | Code and data changes |
| **Output** | a tested, deployed and monitored prediction service |
| **Category** | MLOps |
| **Difficulty** | Expert |

## Planned work

1. **Version**
2. **Track**
3. **Serve**
4. **Automate**
5. **Monitor and retrain**

The end product: a running service with dashboards and a runbook.

## Data

The Telco churn set, with Online Retail as a second stream for drift simulation.

- <https://www.kaggle.com/datasets/blastchar/telco-customer-churn>
- <https://archive.ics.uci.edu/dataset/352/online+retail>

Data is not stored in this repository. Download it into `data/` (git-ignored) and follow each source's licence and terms.

## Getting started

```bash
git clone <this-repository-url>
cd pipeline-end-to-end-mlops-platform
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
```

Run instructions will be added as the code is written.

**Planned stack:** DVC, MLflow, FastAPI, Docker, GitHub Actions, Evidently

## Planned layout

```text
data/        raw and processed data (not committed)
notebooks/   exploration
src/         pipeline, training and evaluation code
tests/       unit tests
reports/     figures and written results
```

## Documentation

- [plan.md](plan.md): how the work will be done
- [info.md](info.md): full project description
