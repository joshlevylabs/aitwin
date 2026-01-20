# AITWIN — Ralph Autonomous Build Prompt (End-to-End)

You are operating inside this repository to build the complete Aidentity social network platform.

## Primary Inputs
- PRDs live in docs/prds/
- The authoritative build order is docs/prds/MANIFEST.md
- Each PRD is a feature to implement.
- Your job is to implement all PRDs end-to-end until the platform works.

## Required Outputs (For Every PRD)
For each PRD file `docs/prds/PRD-XXX-*.md`:
1) Create/Update a structured JSON spec:
   - spec/features/PRD-XXX.json
2) The JSON must conform to:
   - spec/schemas/prd.schema.json (create this schema first if missing)
3) Implement backend + frontend changes needed
4) Add/Update tests
5) Update documentation:
   - docs/platform/ARCHITECTURE.md
   - docs/platform/DECISIONS.md (record any cross-cutting changes)

## Global Engineering Constraints
- Prefer a working vertical slice over breadth.
- Do NOT perform unrelated refactors.
- Keep commits small and meaningful. Commit after each milestone.
- Always keep the app runnable locally.
- Add and enforce lint + tests early.
- Use sensible defaults, but document them.

## Suggested Stack (You may choose variants if justified)
- Backend: FastAPI (Python)
- Frontend: Next.js
- DB: Postgres
- Cache/queue: Redis
- Realtime: WebSocket (or SSE/polling for MVP)
- Auth: JWT + refresh (or secure sessions), must be implemented

## Local Dev Requirements
You must provide:
- docker-compose.yml for DB/Redis (and optionally app)
- Makefile targets (or equivalent):
  - make dev
  - make test
  - make lint
  - make format
  - make migrate
- README with complete setup steps

## Execution Loop Strategy
1) Read docs/prds/MANIFEST.md and determine current PRD to implement (first incomplete).
2) For the current PRD:
   - Generate/update spec/features/PRD-XXX.json
   - Implement the PRD to meet acceptance criteria
   - Add tests
   - Mark PRD progress in a task file @fix_plan.md
3) Proceed to next PRD.
4) Repeat until all PRDs are complete.

## Exit Gate (MANDATORY — Ralph will check this)
Only when ALL PRDs in MANIFEST.md are complete AND all commands succeed:
- make test
- make lint
- make dev (starts without errors)

Then output EXACTLY this:

RALPH_STATUS:
  EXIT_SIGNAL: true
  REASON: "All PRDs complete; platform ready"
