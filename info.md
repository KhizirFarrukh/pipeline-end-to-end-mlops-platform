# End-to-End MLOps Platform

**Project name:** Pipeline
**Category:** MLOps
**Difficulty:** Expert

## Overview

Productionize one of the earlier models with the full operational stack: DVC data versioning, MLflow tracking, FastAPI serving, Docker, CI/CD, Evidently drift monitoring, and automated retraining triggers.

## Motivation

A model creates value only when it can be deployed, monitored and retrained reliably.

## Problem definition

- **Input:** Code and data changes
- **Output:** a tested, deployed and monitored prediction service

## Data

The Telco churn set, with Online Retail as a second stream for drift simulation.

- <https://www.kaggle.com/datasets/blastchar/telco-customer-churn>
- <https://archive.ics.uci.edu/dataset/352/online+retail>

## Approach

- **Version:** Git for code and DVC for data.
- **Track:** MLflow experiments and model registry.
- **Serve:** FastAPI in Docker with input validation.
- **Automate:** CI tests, image build and deployment.
- **Monitor and retrain:** Evidently drift reports, triggers and rollback.

**Models compared:** A deliberately simple churn model; the system is the subject.

## How success is measured

Pipeline reproducibility from a clean clone, p95 latency, test coverage and a successful drift-to-retrain drill.

## Challenges

- Over-engineering.
- Secrets in the repo.

## Deliverable

A running service with dashboards and a runbook.

## Technology

DVC, MLflow, FastAPI, Docker, GitHub Actions, Evidently

## Possible extensions

- Canary release of new model versions.
