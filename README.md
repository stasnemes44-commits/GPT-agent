# GPT-agent | Operational Intelligence Lab

> Research-to-decision pipelines and architecture patterns for reliable AI agents.

[Python 3.11+](pyproject.toml) · [Architecture library](docs/operational-intelligence-architecture-library/README.md) · [CI workflow](.github/workflows/daily-improvement-ci.yml) · [Main portfolio](https://github.com/StasNemesh)

## Overview

This repository explores how to turn ongoing technical research into structured, reviewable improvements to AI systems. It combines a Python research pipeline, an operational architecture knowledge base and an isolated long-horizon strategy module.

The emphasis is on traceable decisions and bounded automation, rather than unconstrained autonomous changes.

| Component | Purpose |
| --- | --- |
| [Daily improvement pipeline](src/daily_improvement/) | Collect and normalize findings, deduplicate, score, map to projects and produce reports and backlog updates. |
| [Architecture library](docs/operational-intelligence-architecture-library/README.md) | Standards, design patterns, anti-patterns and implementation templates. |
| [Future Thesis Lab](projects/future-thesis-lab/README.md) | Separate strategic research and long-term product hypotheses. |
| [CI smoke workflow](.github/workflows/daily-improvement-ci.yml) | Reproducible sample-mode checks for daily and weekly CLI commands. |

## Pipeline

```mermaid
flowchart LR
    A[Research inputs] --> B[Normalize]
    B --> C[Deduplicate]
    C --> D[Score and map]
    D --> E[Daily report]
    D --> F[Improvement backlog]
    E --> G[Weekly synthesis]
    F --> H[Human review]
```

The diagram describes the logical workflow, not an independently verified production deployment.

## Quick start

Python 3.11 or newer is required. Run in a local development checkout; the daily command writes reports and updates the backlog.

```bash
python -m venv .venv
# Activate the virtual environment for your platform.
python -m pip install -e ".[dev]"
daily-improvement daily --source data/daily_improvement/sample_raw_items.json --run-date 2026-04-25 --json
daily-improvement weekly --reports-dir docs/daily-research --week-label demo --json
```

These commands follow the repository's checked-in CI workflow. See the [Phase 1 runbook](docs/PHASE1_EXECUTABLE_MVP_RUNBOOK.md) for sample data and output locations and the [Phase 2 runbook](docs/PHASE2_LIVE_SOURCES_RUNBOOK.md) for additional source integrations.

## Architecture highlights

- [Approval-gated execution](docs/operational-intelligence-architecture-library/patterns/approval_gated_execution.md)
- [Idempotent mutation wrapper](docs/operational-intelligence-architecture-library/patterns/idempotent_mutation_wrapper.md)
- [Planner/executor with validation gate](docs/operational-intelligence-architecture-library/patterns/planner_executor_with_validation_gate.md)
- [State reconciliation](docs/operational-intelligence-architecture-library/patterns/state_reconciliation_job.md)
- [Retry and recovery policy](docs/operational-intelligence-architecture-library/canon/retry_and_recovery_policy.md)

## Status and boundaries

Research and engineering workbench. The repository contains executable Python code and design documentation; design patterns are not proof that every pattern is deployed or clinically validated. CI configuration exists, but its passing status is not asserted here. This is not a clinical decision system.

Strategic exploration remains separate from day-to-day product execution. Review [START_HERE.md](START_HERE.md) for the original operating guidance.

**Author:** Stanislav Nemesh — family physician and AI developer. [Professional GitHub profile](https://github.com/StasNemesh).
