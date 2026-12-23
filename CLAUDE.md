# MigraProof

Read `docs/PROJECT_INSTRUCTION.md` before planning or implementing; it is the source of truth for scope and phases. It is a local-only file: never commit it. If it is missing, ask the developer for it.

## Current phase

Phase 0 (scaffold) is done. Next is Phase 1: planning only (section 23). Do not write application code until the developer approves the architecture.

## Rules that are easy to break

- C#/.NET for the backend and AI orchestration. A Python service needs an ADR.
- The LLM never mutates target data and never produces SQL that runs automatically.
- Modular monolith plus background workers; no extra microservices.
- One vertical slice at a time, tests first.
- Never fabricate test, benchmark, or evaluation results.
- Synthetic data only. No employer code, schemas, credentials, or customer records.

## Conventions

- Package versions live in `Directory.Packages.props`; shared build settings in `Directory.Build.props`.
- Record architectural decisions in `docs/adr/`, copied from `0000-template.md`.
- Repository documentation is written in English.
