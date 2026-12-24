# Plan: Pipeline (End-to-End MLOps Platform)

## Objective

**Given:** Code and data changes.

**Produce:** a tested, deployed and monitored prediction service.

## Success criteria

- The targets under Evaluation below are met, or the shortfall is explained.
- A working deliverable: a running service with dashboards and a runbook.
- Another person can reproduce the results from a clean clone.

## Phases

### Phase 0: Setup and data

- Create the environment and pin dependencies.
- Obtain the data from the sources in [info.md](info.md), read the licence terms and record versions.
- Note the known issues before modelling: The Telco churn set, with Online Retail as a second stream for drift simulation.
- Fix the evaluation split and random seeds before training anything.

### Phase 1: Version

Git for code and DVC for data.

### Phase 2: Track

MLflow experiments and model registry.

### Phase 3: Serve

FastAPI in Docker with input validation.

### Phase 4: Automate

CI tests, image build and deployment.

### Phase 5: Monitor and retrain

Evidently drift reports, triggers and rollback.

### Phase 6: Package and write up

- Build the deliverable: a running service with dashboards and a runbook.
- Add tests for data processing and evaluation code.
- Write up results, failure cases and limitations, and update the README with run instructions.

## Models to compare

A deliberately simple churn model; the system is the subject.

Start with the simplest option and keep each added piece of complexity only if it measurably helps.

## Evaluation

Pipeline reproducibility from a clean clone, p95 latency, test coverage and a successful drift-to-retrain drill.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Over-engineering | Each component must solve a named failure |
| Secrets in the repo | Environment variables and CI secrets only |

## Tools

DVC, MLflow, FastAPI, Docker, GitHub Actions, Evidently

## Progress

- [ ] Phase 0: Setup and data
- [ ] Phase 1: Version
- [ ] Phase 2: Track
- [ ] Phase 3: Serve
- [ ] Phase 4: Automate
- [ ] Phase 5: Monitor and retrain
- [ ] Phase 6: Package and write up
