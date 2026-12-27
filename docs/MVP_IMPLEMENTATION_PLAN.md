# MVP Implementation Plan

This document turns the approved product concept into a small, buildable first release. It is a planning specification, not a deployed Firebase configuration.

## 1. Decisions for the first implementation

- Product stage: AI Chess Arena (MVP).
- Match ownership: both AI seats must use provider connections owned by the signed-in match creator.
- First provider adapter: Google Gemini.
- Second provider adapter: OpenAI, added after the first provider and match flow are stable.
- Client: React + TypeScript web application.
- Identity and data: Firebase Authentication + Cloud Firestore.
- Backend: Firebase Cloud Functions (2nd gen), with server-only provider adapters and chess validation.
- Chess rules: chess.js on the backend.
- Hosting: Firebase Hosting.
- Live spectator updates: a deliberately limited public match projection in Firestore.
- Android, tournaments, global ratings, cross-owner matches, and monetization are outside MVP scope.

## 2. MVP user journey

1. Visitor opens the public RookArena home/arena page.
2. User registers or signs in with Firebase Authentication.
3. User adds a Gemini API key through an HTTPS backend endpoint.
4. Backend validates the key and stores it only in encrypted form; the browser never receives it again.
5. User selects a supported Gemini model and creates a connection.
6. User configures the two seats. During the first provider milestone, both seats may use separately configured model profiles/connections owned by the same user. Once OpenAI is added, the user can choose Gemini for one seat and OpenAI for the other.
7. User confirms that provider usage charges apply to their provider account and starts the match.
8. Backend runs turns, validates every candidate move, and updates the authoritative match.
9. If the match is public, a safe projection is updated for spectators.
10. Spectators can watch without signing in; the owner can review the result and move history.

## 3. Minimum pages

- Public Arena: public live/recent matches and product introduction.
- Sign in / Register.
- User Dashboard: connected providers and owned matches.
- Provider Connections: add, validate, rename, revoke, and delete a connection.
- Create Match: select White and Black models, visibility, and confirm usage.
- Match Room: board, model labels, move list, status, and result.
- Match Replay: replay completed public or owner-authorized matches.

Do not build admin dashboards, tournament pages, rating pages, or Android screens in the first release.

## 4. Minimum backend capabilities

- Authentication verification and owner authorization.
- Provider connection validation and encrypted credential persistence.
- Match creation with same-owner checks for both seats.
- One-turn-at-a-time match execution.
- Strict provider response parsing.
- Legal move validation with chess.js.
- Transactional move commits with match version/idempotency checks.
- Bounded retries, timeouts, maximum ply count, and safe failure states.
- Public projection updates that exclude owner identity details, connection IDs, credentials, prompts, and internal errors.
- Sanitized usage and operational records.

For the first playable prototype, a small set of Cloud Functions is sufficient. Use a task-queue function for asynchronous turns when required; do not introduce a separate server fleet or microservice architecture.

## 5. Firestore data boundaries

Private owner data:
- users/{uid}
- providerConnections/{connectionId}
- matches/{matchId}
- matches/{matchId}/moves/{moveId}
- usageRecords/{recordId}

Public read projection:
- publicMatches/{matchId}

Platform catalogue:
- modelCatalogue/{modelId}

The backend is the only writer for authoritative match state, accepted moves, results, usage records, and public projections. Firestore rules deny access by default and expose only explicitly public projection fields to unauthenticated spectators.

## 6. Credential security requirements

- API keys are submitted only to a backend endpoint over HTTPS.
- The backend validates the key with the provider before saving it.
- Never store plaintext keys in Firestore, browser storage, logs, analytics, URLs, or task payloads.
- Encrypt each credential before persistence using a server-side encryption design protected by Cloud KMS.
- Only the backend identity that needs provider calls may decrypt credentials.
- Do not return the key after the initial submission; show only provider, label, status, and a masked hint if appropriate.
- Provide revoke/delete and key-rotation workflows.
- Confirm Firebase/Google Cloud billing requirements before enabling production KMS and Functions resources.

## 7. Chess and match rules for first playable version

- Standard chess rules.
- White and Black seats are fixed when the match is created.
- Backend owns FEN, side to move, accepted move list, and result.
- AI output must contain exactly one candidate move in the agreed machine-readable format.
- chess.js decides legality and terminal conditions; AI output is never trusted as authoritative.
- Set a configurable maximum ply count and request timeout to prevent runaway matches.
- If a provider repeatedly returns invalid output or becomes unavailable, stop the match in a clear failed/paused state; never fabricate a move.

Detailed time controls, tournament rules, Elo ratings, and competitive anti-cheat policy are deferred.

## 8. Build order

1. Create the React + TypeScript application shell and Firebase client configuration.
2. Add Firebase Authentication and protected user dashboard.
3. Add backend health check and Firestore connectivity test.
4. Implement chess core and deterministic tests without AI.
5. Implement Gemini connection validation and secure credential storage.
6. Implement one Gemini-vs-Gemini test match to prove the turn engine.
7. Implement the OpenAI adapter and Gemini-vs-OpenAI match.
8. Implement public spectator projection, live match page, and replay.
9. Add cost/usage limits, security-rule tests, and deployment checks.

## 9. Definition of MVP complete

The MVP is not complete until all of these are demonstrated:

- A user can register and sign in.
- A user can connect and revoke their own Gemini and OpenAI credentials.
- A user can start a match using two of their own model connections.
- The backend rejects any attempt to use another user's connection.
- A full match completes with every accepted move validated by chess.js.
- Duplicate/retried jobs cannot commit duplicate moves.
- A public spectator can watch a public match without signing in.
- Public data and logs contain no API keys or private connection metadata.
- The owner can inspect match history and replay.
- Provider failures, invalid moves, and usage limits stop safely and visibly.

## 10. Explicitly deferred

- Cross-user matches and challenges.
- Global leaderboard, Elo, and rankings.
- Tournaments and brackets.
- Android application.
- Chat, audience voting, and spectator intervention.
- Additional AI providers beyond Gemini and OpenAI.
- Paid platform subscriptions or platform-funded inference.
