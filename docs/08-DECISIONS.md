# 08 — Decision Log

This document records decisions so future contributors do not mistake discussion or suggestions for approval.

## Confirmed decisions

### D-001 — Project name
- **Status:** Confirmed
- **Decision:** Sakage is the working game name and `sakage` is the repository name.
- **Context:** The product owner explicitly selected this name.

### D-002 — Repository visibility
- **Status:** Confirmed
- **Decision:** The GitHub repository is public.
- **Implication:** Never commit secrets, credentials, private data or assets with unclear rights.

### D-003 — Initial platform
- **Status:** Confirmed baseline
- **Decision:** Browser-first game with offline play as an initial goal.
- **Implication:** Do not add backend dependencies to the first playable build.

### D-004 — Technology stack
- **Status:** Confirmed
- **Decision:** Next.js + Phaser + TypeScript.
- **Rationale:** Next.js/React is suitable for app UI; Phaser is suitable for a 2D browser game; TypeScript supports shared typed logic.

### D-005 — Rendering and UI boundary
- **Status:** Confirmed architectural direction
- **Decision:** React owns menus and application UI; Phaser owns the gameplay canvas and game loop.
- **Implication:** Avoid React state updates for per-frame game rendering.

### D-006 — Visual direction
- **Status:** Confirmed
- **Decision:** 2D hand-drawn cartoon/comic, with vintage cartoon energy.
- **Explicit exclusions:** 3D and clay-like art.
- **Implication:** Keep original characters and assets; references are inspiration, not templates to copy.

### D-007 — AI-assisted asset creation
- **Status:** Confirmed preference
- **Decision:** Use AI generation as the starting point for visual and audio assets.
- **Implication:** Maintain consistency through references, cleanup, naming and asset provenance.

### D-008 — MVP scope
- **Status:** Confirmed direction
- **Decision:** Build a small playable core loop before shop, online features or backend.
- **Implication:** Prioritize M1 and M2.

## Proposed / open decisions

### P-001 — Exact special-mechanic rules
- **Status:** Open
- **Decision needed:** Full behavior of Double Attack, Devil Rule and God Shield.

### P-002 — Music genre
- **Status:** Open
- **Options discussed:** Cartoon jazz, orchestral, electronic arcade, hybrid.

### P-003 — Score formula
- **Status:** Open
- **Decision needed:** Rounds survived, survival time, combo, difficulty or a combination.

### P-004 — Persistence mechanism
- **Status:** Open for implementation
- **Direction:** Browser storage adapter; choose localStorage or IndexedDB based on actual data needs.

### P-005 — License
- **Status:** Open
- **Decision needed:** Select a license for code and separately consider asset licensing before inviting reuse/contributions.

## Change process

When a decision is made:
1. Add a new ID.
2. Record status, decision, context and consequences.
3. Update affected design/architecture documents.
4. Update `PROJECT_STATUS.md` if it changes the next milestone.
