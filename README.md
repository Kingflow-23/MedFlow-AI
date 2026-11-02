# MedFlow AI

An ambient-intelligence prototype for clinician-supervised clinical workflows.

MedFlow AI aims to reduce consultation documentation effort by turning a
consultation into a transcript, a structured draft note, and proposed follow-up
actions. The clinician remains responsible for reviewing and approving all
generated content.

See [PROJECT_BRIEF.md](PROJECT_BRIEF.md) for the MVP scope, architecture
boundaries, safeguards, and current development status.

## Repository structure

- `backend/app/` — planned API, services, workflow orchestration, tools,
  provider integrations, schemas, and persistence.
- `backend/tests/` — planned unit, integration, and workflow tests.
- `frontend/src/` — planned consultation, transcript, documentation, and review
  interface.
- `data/` — placeholders for raw, processed, sample, and synthetic data.
- `docs/` — architecture, research, data, agent, integration, and development
  documentation.
- `infrastructure/` — placeholders for Docker assets, scripts, and monitoring.

## Development status

The repository is currently a scaffold: these directories are in place, but the
MVP application workflow has not yet been implemented. The MVP includes an
explicit workflow state machine and bounded agentic orchestration for one
simulated consultation workflow; optional integrations remain out of the
initial build.
