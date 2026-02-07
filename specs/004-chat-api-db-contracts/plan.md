# Implementation Plan: Chat API & Database Contracts

**Branch**: `004-chat-api-db-contracts` | **Date**: 2026-01-28 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/004-chat-api-db-contracts/spec.md`

## Summary

This plan implements the Phase III conversational interface infrastructure:
1. **Database Extensions**: Add `conversations` and `messages` tables to existing Neon PostgreSQL
2. **Chat API Endpoint**: Stateless `POST /api/{user_id}/chat` endpoint
3. **Stateless Request Flow**: Context reconstruction from database per request
4. **Integration**: Connect API to OpenAI Agent via MCP tools (defined in 003-agent-mcp-tools)

## Technical Context

**Language/Version**: Python 3.13+
**Primary Dependencies**: FastAPI, SQLModel, OpenAI Agents SDK, MCP SDK
**Storage**: Neon Serverless PostgreSQL (extending existing Phase II database)
**Testing**: pytest with async support
**Target Platform**: Linux server (cloud deployment ready)
**Project Type**: Web application (backend API + frontend chat)
**Performance Goals**: <5s end-to-end response time per chat message
**Constraints**: Stateless backend, database as single source of truth, no in-memory session state
**Scale/Scope**: Single-user conversations, 50 messages context window

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### I. Spec-First Development (§2.1)
- [x] Is there a corresponding feature specification in `specs/`?
  - ✅ `specs/004-chat-api-db-contracts/spec.md` exists with 58 requirements
- [x] Does this plan directly address the requirements in the spec?
  - ✅ Plan implements DER-001 to DER-023, ACR-001 to ACR-017, SFR-001 to SFR-013, PGR-001 to PGR-005

### II. No Manual Coding (§2.2)
- [x] Is the implementation strategy designed for agent execution?
  - ✅ All code will be generated via `/sp.tasks` → Claude Code
- [x] Are we avoiding any manual code generation?
  - ✅ No manual coding planned

### III. Reusable Intelligence (§2.3)
- [x] Are new capabilities abstracted into reusable skills?
  - ✅ MCP tools are reusable (defined in 003-agent-mcp-tools)
- [x] Is behavior separated from execution tools?
  - ✅ Agent behavior (003) separate from API/DB infrastructure (004)

### IV. Deterministic Architecture (§2.4)
- [x] Are the outputs and behaviors predictable and testable?
  - ✅ All state in database, reproducible given same DB state
- [x] Is there any hidden or implicit logic?
  - ✅ No hidden state per SFR-001, PGR-003

### V. Progressive Evolution (§2.5)
- [x] Does this implementation build on the previous phase without skipping steps?
  - ✅ Extends Phase II database (users, tasks tables reused)
- [x] Is forward compatibility maintained?
  - ✅ Stateless design compatible with Phase IV (Kubernetes)

### VI. Phase III Specific Constraints (§14)
- [x] Agent-Tool Determinism (§14.2.2)?
  - ✅ All task mutations via MCP tools only
- [x] Statelessness with Persistent Memory (§14.2.3)?
  - ✅ SFR-001 to SFR-005 enforce this
- [x] Observability & Traceability (§14.2.4)?
  - ✅ tool_calls included in API responses (ACR-012)
- [x] Data & Model Integrity (§14.5)?
  - ✅ DER-019 to DER-023 enforce FK constraints, no orphans

**Constitution Check Result**: ✅ PASS (All gates satisfied)

## Project Structure

### Documentation (this feature)

```text
specs/004-chat-api-db-contracts/
├── spec.md              # Feature specification (complete)
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output
│   └── chat-api.yaml    # OpenAPI spec for chat endpoint
└── tasks.md             # Phase 2 output (/sp.tasks)
```

### Source Code (repository root)

```text
backend/
├── src/
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user.py           # Existing Phase II (reused)
│   │   ├── task.py           # Existing Phase II (reused)
│   │   ├── conversation.py   # NEW: Conversation model
│   │   └── message.py        # NEW: Message model
│   ├── services/
│   │   ├── __init__.py
│   │   ├── conversation_service.py  # NEW: Conversation CRUD
│   │   ├── message_service.py       # NEW: Message persistence
│   │   └── chat_service.py          # NEW: Chat orchestration
│   ├── api/
│   │   ├── __init__.py
│   │   ├── routes/
│   │   │   ├── __init__.py
│   │   │   ├── auth.py       # Existing Phase II (reused)
│   │   │   ├── tasks.py      # Existing Phase II (reused)
│   │   │   └── chat.py       # NEW: POST /api/{user_id}/chat
│   │   └── dependencies.py   # Auth dependencies (reused)
│   └── mcp/
│       ├── __init__.py
│       ├── server.py         # MCP server entry point
│       └── tools/
│           ├── __init__.py
│           ├── add_task.py
│           ├── list_tasks.py
│           ├── complete_task.py
│           ├── delete_task.py
│           └── update_task.py
└── tests/
    ├── contract/
    │   └── test_chat_api.py
    ├── integration/
    │   ├── test_conversation_flow.py
    │   └── test_stateless_recovery.py
    └── unit/
        ├── test_conversation_service.py
        └── test_message_service.py

frontend/
├── src/
│   ├── app/
│   │   └── chat/
│   │       └── page.tsx              # Chat page (protected route)
│   ├── components/
│   │   ├── chat/
│   │   │   ├── ChatContainer.tsx     # Main chat wrapper
│   │   │   ├── ChatBubble.tsx        # Message bubble component
│   │   │   ├── ChatMessageList.tsx   # Scrollable message list
│   │   │   ├── ChatInput.tsx         # Text input with send button
│   │   │   ├── VoiceInput.tsx        # Mic button with Web Speech API
│   │   │   ├── chat.module.css       # Chat styles
│   │   │   └── __tests__/
│   │   │       ├── ChatContainer.test.tsx
│   │   │       └── VoiceInput.test.tsx
│   │   └── navigation/               # Nav with chat link
│   ├── hooks/
│   │   ├── useChat.ts                # Chat state management
│   │   └── useSpeechRecognition.ts   # Speech-to-text hook
│   └── services/
│       └── chatService.ts            # API communication
└── ...
```

**Structure Decision**: Web application structure with separate backend/frontend. Backend extends existing Phase II structure with new models, services, and chat route. MCP tools added as separate module.

## Complexity Tracking

> No constitution violations requiring justification.

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| N/A | N/A | N/A |

## Dependencies

| Dependency | Spec | Status |
|------------|------|--------|
| Agent & MCP Tools | 003-agent-mcp-tools | ✅ Spec complete |
| Phase II Database | 001-web-todo-phase2 | ✅ Frozen |
| Phase II Frontend | 001-web-todo-phase2 | ✅ Frozen (Next.js App Router) |
| Constitution v2.0.0 | .specify/memory/constitution.md | ✅ Ratified |

## Frontend Dependencies

| Package | Purpose |
|---------|---------|
| @openai/chatkit (or equivalent) | Chat UI components |
| react | Component framework (existing) |
| next | App framework (existing Phase II) |
| Web Speech API | Browser-native speech recognition |
