
# PRD-050: Memory System + Audit Logging

## Goal
Create persistent memory layers and comprehensive audit logs for trust and debugging.

## Functional Requirements
- Memory types:
  - episodic (conversation events)
  - semantic (identity profile facts)
- Minimal retrieval for identity response:
  - pull last N messages + personality snapshot
- Audit log:
  - records identity actions, responsibility checks, permission denials
  - stores actor, action, target, timestamp, outcome

## API
- GET /api/v1/audit (for current user)
- GET /api/v1/identities/{id}/memory (restricted)
- POST /api/v1/identities/{id}/memory (internal only)

## Acceptance Criteria
- Chat interactions create memory entries
- Identity updates create audit entries
- User can view audit log in UI
- Tests cover audit log creation
