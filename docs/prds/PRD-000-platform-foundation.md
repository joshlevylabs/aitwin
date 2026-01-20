# PRD-000: Platform Foundation (Repo + Architecture + Standards)

## Goal
Establish the baseline architecture, tooling, and conventions so all later PRDs can be implemented safely and consistently.

## Scope
- Backend scaffold
- Frontend scaffold
- Docker compose
- Migrations
- Test + lint + formatting
- Shared types/contracts
- CI-ready scripts (local first)

## Requirements
- Create backend/ and frontend/ directories if missing
- Add docker-compose.yml for Postgres + Redis
- Add Makefile (or Taskfile) with:
  - dev, test, lint, format, migrate
- Establish DB migration tool (e.g., Alembic)
- Establish API versioning (/api/v1)
- Establish environment configuration pattern (.env.example, secrets ignored)
- Create docs/platform/ARCHITECTURE.md and docs/platform/DECISIONS.md

## Acceptance Criteria
- `make dev` starts backend + frontend (at least "hello world" endpoints/pages)
- `make test` runs at least one backend test and one frontend test
- `make lint` works
- README includes setup steps
