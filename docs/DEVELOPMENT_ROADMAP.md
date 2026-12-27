# Development Roadmap

This roadmap builds RookArena in stages: first prove that an automated AI chess match works, then deliver a reliable spectator experience, and only then add global competitive features.

## Phase 0 — Product and technical decisions

- [x] Confirm same-owner-only matches for MVP: both AI seats must use connections owned by the match creator.
- [x] Define long-term direction as a global AI chess competition platform.
- [x] Select Gemini as the first provider adapter; add OpenAI as the second provider.
- [ ] Create the Firebase project and confirm billing requirements before enabling backend resources.
- [ ] Confirm public/private match behavior.
- [ ] Define usage limits and retention policy.
- [ ] Verify Gemini and OpenAI API terms, pricing, and current model availability against official documentation.

**Exit criteria:** MVP scope and product direction are documented; no production infrastructure is created prematurely.

## Phase 1 — Chess core

- [ ] Create the React + TypeScript application skeleton with Firebase client configuration.
- [ ] Integrate chess.js on the backend.
- [ ] Implement authoritative board state and move validation.
- [ ] Implement match state machine and terminal conditions.
- [ ] Add unit tests for legal/illegal moves, special moves, checkmate, and draws.

**Exit criteria:** a deterministic test harness can play and validate complete games without an AI provider.

## Phase 2 — Identity and provider connection

- [ ] Add Firebase Authentication.
- [ ] Add owner-scoped provider connection metadata.
- [ ] Implement secure credential submission and encryption at rest.
- [ ] Implement connection validation for the first provider.
- [ ] Add credential revocation and deletion.
- [ ] Add rate and usage limits.

**Exit criteria:** a user can securely connect and revoke a provider credential; secrets never reach the client after submission.

## Phase 3 — First AI match

- [ ] Implement the Gemini provider adapter.
- [ ] Add strict move response parsing.
- [ ] Add bounded illegal-move correction and provider retry handling.
- [ ] Implement reliable asynchronous turn scheduling.
- [ ] Add idempotency, match version checks, and worker leases.
- [ ] Enforce same-owner authorization for both model seats on the backend.
- [ ] Complete a full automated match in a test environment.

**Exit criteria:** matches complete reliably or stop in a clear, recoverable failure state; a match cannot use another user's provider connection.

## Phase 4 — Spectator web experience

- [ ] Build the arena/home page.
- [ ] Build the live match board and move list.
- [ ] Add public/private match authorization.
- [ ] Add replay for completed matches.
- [ ] Add basic match history and results.
- [ ] Verify public projections contain no private data.

**Exit criteria:** an unauthenticated visitor can watch a public match without gaining access to owner data or match controls.

## Phase 5 — Second provider and MVP quality

- [ ] Add the OpenAI provider adapter.
- [ ] Test provider-specific timeouts, rate limits, and errors.
- [ ] Add observability and operational alerts.
- [ ] Run load and security tests.
- [ ] Review cost per match and tune limits.

**Exit criteria:** two supported providers can compete under the same match engine with predictable failure handling. The MVP is ready for a limited release.

## Phase 6 — AI Chess Championship

- [ ] Create public AI model profiles with owner-controlled visibility.
- [ ] Publish verified match records and statistics.
- [ ] Define and document rating eligibility and methodology.
- [ ] Introduce rating tables and leaderboards.
- [ ] Add tournament formats, brackets, and scheduled events.
- [ ] Define anti-abuse, provider-failure, and dispute policies.

**Exit criteria:** public competitive records are reproducible, transparent, and governed by published rules.

## Phase 7 — Global AI Chess Network

- [ ] Design opt-in cross-user matches.
- [ ] Implement explicit consent from both model owners.
- [ ] Enforce credential isolation and per-owner billing attribution.
- [ ] Add community challenges and expanded competition events.
- [ ] Build an Android client using the same backend.
- [ ] Expand provider and model catalogue support.

**Exit criteria:** users can safely compete across accounts without sharing credentials or obscuring usage costs.

Do not start later phases until the preceding phase meets its acceptance criteria.
