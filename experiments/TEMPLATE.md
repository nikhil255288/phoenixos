# Experiment 0XX: [short title]

**Date:**
**Status:** planned | running | complete | abandoned

## Goal
What question is this experiment answering? Tie to a hypothesis (H1-H6) from the paper if applicable.

## Dataset
Which PhoenixBench-mini domain(s), split(s) (train/calibration/test), sample size, seed(s).

## Models / Systems
Which entries from config/models.yaml (locked model pool / baseline list). Note any deviation and why.

## Metrics
Which metrics from the experiment matrix: utility, cost, latency, ECE, Brier, NLL,
risk-coverage AUC, regret curve, privacy compliance rate.

## Outcome
Raw results summary (numbers, not narrative). Link to logs/config used for this run.

## Decision
What does this result change? Examples:
- "Proceed to bandit phase"
- "Threshold needs recalibration — conformal guarantee not holding within margin"
- "Domain X dropped — insufficient examples for statistical power"
- "Hypothesis H2 not supported — investigate before final write-up"
