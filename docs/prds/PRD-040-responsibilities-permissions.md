# PRD-040: Responsibilities & Permission Boundaries

## Goal
Users can assign responsibilities to their Aidentity with explicit scope and enforcement.

## Concepts
- Responsibility: a named scope of allowed actions
- Policy enforcement: identity cannot act beyond scope

## Functional Requirements
- Create/edit/delete responsibilities
- Attach responsibilities to an identity
- Scope model:
  - allowed_domains (e.g., "chat", "social_post", "calendar" future)
  - max_risk_level (low/med/high)
  - requires_human_approval (bool)
- Enforcement layer:
  - any identity-initiated "action" must be checked against responsibility scope
- UI:
  - Responsibility management screen
  - Assign to identity

## API
- CRUD /api/v1/responsibilities
- POST /api/v1/identities/{id}/responsibilities/{rid}
- DELETE /api/v1/identities/{id}/responsibilities/{rid}

## Acceptance Criteria
- User can create responsibilities and assign them
- Actions outside scope are rejected + logged
- Tests cover scope enforcement
