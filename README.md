# MigraProof

AI-assisted data migration and reconciliation workbench, built with C#/.NET.

> **Status: planning.** This repository currently contains the project structure only. No application code has been written yet.

## What it is for

The reference scenario is a company moving learner, course, enrollment, and learning-progress data between two LMS/TMS platforms. The scenario is simulated and uses synthetic data.

The planned workflow is: onboard and profile a source, map its schema to the target, investigate conflicts, validate, approve, migrate, and reconcile.

## Design principle

AI proposes; deterministic code decides. A model may suggest mappings and investigate ambiguous records with read-only tools. Validation, authorization, approvals, execution, and final verification stay in deterministic code. The model never writes to target data.

## Repository layout

| Path | Purpose |
| --- | --- |
| `src/` | .NET backend and workers |
| `tests/` | Unit, integration, and failure-injection tests |
| `web/` | TypeScript workbench UI |
| `evals/` | Golden dataset and AI evaluation |
| `benchmarks/` | k6 scripts and batch benchmarks |
| `deploy/` | Docker, Helm, and observability configuration |
| `docs/` | Design documents and ADRs |

Code directories are empty until the architecture is approved.

## Documentation

- [ADR template](docs/adr/0000-template.md)

## Prerequisites

.NET 10 SDK. Further requirements will be listed as they are introduced.
