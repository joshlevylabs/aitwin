# PRD-030: Chat & Messaging (Human ↔ Aidentity, Human ↔ Human via Aidentity)

## Goal
Enable messaging:
- Human ↔ own Aidentity
- Human ↔ other user identity (permissioned)

## Functional Requirements
- Conversation threads
- Messages stored with metadata:
  - sender_type: human | identity
  - sender_user_id / sender_identity_id
  - content
  - timestamps
- Basic realtime: WebSocket preferred; polling acceptable for MVP
- Message delivery guarantees: store-first, then broadcast
- Aidentity response generation stubbed initially (can be deterministic placeholder); later PRDs refine.

## API (minimum)
- POST /api/v1/conversations
- GET /api/v1/conversations
- GET /api/v1/conversations/{id}
- POST /api/v1/conversations/{id}/messages
- WS /api/v1/ws (or equivalent)

## UI
- Conversation list
- Chat view with streaming/typing indicator (optional)
- Start chat with another identity (from profile)

## Acceptance Criteria
- User can chat with their identity (identity responds even if stubbed)
- User can initiate a conversation with another identity (permission required)
- Messages persist and reload correctly
- Tests cover conversation creation + message persistence
