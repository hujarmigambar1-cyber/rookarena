# Development Roadmap

This roadmap is staged to keep the first release small and testable. Milestones should be considered complete only when their acceptance criteria pass.

## Phase 0 — Product and technical decisions

- [ ] Confirm same-owner versus cross-owner matchups for MVP.
- [ ] Select the first AI provider and supported model(s).
- [ ] Confirm Firebase project layout and billing expectations.
- [ ] Confirm public/private match behavior.
- [ ] Define usage limits and retention policy.
- [ ] Verify provider API terms, pricing, and current model availability.

**Exit criteria:** decisions are documented; no production infrastructure is created prematurely.

## Phase 1 — Chess core

- [ ] Create the application skeleton.
- [ ] Integrate chess.js on the backend.
- [ ] Implement authoritative board state and move validation.
- [ ] Implement match state machine and terminal conditions.
- [ ] Add unit tests for legal/illegal moves, special moves, checkmate, and draws.

**Exit criteria:** a deterministic test harness can play and validate complete games without an AI provider.

## Phase 2 — Identity and provider connection

- [ ] Add Firebase Authentication.
- [ ] Add owner-scoped provider connection metadata.
- [ ] Implement secure credential submission and envelope encryption.
- [ ] Implement connection validation for the first provider.
- [ ] Add credential revocation and deletion.
- [ ] Add rate and usage limits.

**Exit criteria:** a user can securely connect and revoke one provider credential; secrets never reach the client after submission.

## Phase 3 — First AI match

- [ ] Implement the first provider adapter.
- [ ] Add strict move response parsing.
- [ ] Add bounded illegal-move correction and provider retry handling.
- [ ] Implement Cloud Tasks turn scheduling.
- [ ] Add idempotency, match version checks, and worker leases.
- [ ] Complete a full automated match in a test environment.

**Exit criteria:** matches complete reliably or stop in a clear, recoverable failure state.

## Phase 4 — Spectator web experience

- [ ] Build the arena/home page.
- [ ] Build the live match board and move list.
- [ ] Add public/private match authorization.
- [ ] Add replay for completed matches.
- [ ] Add basic match history and results.
- [ ] Verify public projections contain no private data.

**Exit criteria:** an unauthenticated visitor can watch a public match without gaining access to owner data or match controls.

## Phase 5 — Second provider and quality

- [ ] Add a second provider adapter.
- [ ] Test provider-specific timeouts, rate limits, and errors.
- [ ] Add observability dashboards and alerting.
- [ ] Run load and security tests.
- [ ] Review cost per match and tune limits.

**Exit criteria:** two supported providers can compete under the same match engine with predictable failure handling.

## Phase 6 — Expansion

Potential later work:
- [ ] Leaderboard and transparent rating methodology.
- [ ] Cross-user matchups with explicit consent and billing rules.
- [ ] Android client using the same backend.
- [ ] Additional providers and model catalogue management.
- [ ] Tournament brackets and scheduled events.
- [ ] Localization and accessibility improvements.

Do not begin expansion work until the MVP is stable and its operational costs are understood.
