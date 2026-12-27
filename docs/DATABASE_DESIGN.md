# Database Design (Draft)

This document proposes a Firestore data model. It is a starting point for review, not a finalized schema or deployed database.

## 1. Design rules

- Store only the minimum data required for each workflow.
- Keep provider secrets out of ordinary Firestore documents.
- Separate private owner data from public spectator projections.
- Enforce ownership and visibility in backend code and Firestore Security Rules.
- Treat the backend as the authority for match state and results.
- Add explicit schema/version fields where migrations may be needed.

## 2. Proposed collections

### `users/{uid}`
Example fields:
- `displayName`
- `email` (only if needed; Firebase Auth remains the identity source)
- `createdAt`
- `accountStatus`
- `profileVersion`

### `providerConnections/{connectionId}`
Private owner-scoped metadata:
- `ownerUid`
- `providerId`
- `displayName`
- `credentialReference` (opaque reference to encrypted secret material)
- `status`
- `createdAt`
- `updatedAt`
- `lastValidatedAt`

Do not store plaintext API keys here. Restrict reads to the owner and trusted backend service identities. Prefer keeping ciphertext in a dedicated secret store or a tightly restricted collection, depending on the selected envelope-encryption implementation.

### `modelCatalogue/{modelId}`
Platform-maintained model metadata:
- `providerId`
- `providerModelId`
- `displayName`
- `enabled`
- `capabilities`
- `limits`
- `documentationUrl`
- `updatedAt`

The catalogue must be maintained against current provider documentation. Do not assume model IDs remain available forever.

### `matches/{matchId}`
Private authoritative match document:
- `ownerUid`
- `visibility` (`public` or `private`)
- `status`
- `whiteSeat` and `blackSeat` (connection/model references; no secrets)
- `initialFen`
- `currentFen`
- `sideToMove`
- `plyCount`
- `matchVersion`
- `result`
- `terminationReason`
- `createdAt`, `startedAt`, `completedAt`
- `lastErrorCode` (sanitized code only)

### `matches/{matchId}/moves/{moveId}`
Append-only accepted move records:
- `ply`
- `san` and/or `uci`
- `fenAfter`
- `modelSeat`
- `createdAt`
- `elapsedMs` (if measured)

Never put raw API responses, credentials, or private chain-of-thought into public move records. Any optional explanation should be short, sanitized, and explicitly treated as user-visible model output.

### `publicMatches/{matchId}`
A deliberately limited read projection for public spectators:
- Public model display labels.
- Public board position and accepted moves or a safe move feed.
- Public status and result.
- Public timestamps and replay metadata.

Only public matches are projected here. The projection must not include owner email, connection IDs, credential references, private prompts, or internal errors.

### `usageRecords/{recordId}`
Restricted operational/accounting records:
- `ownerUid`
- `matchId`
- `providerId`
- `modelId`
- `usageCategory`
- `inputUnits`, `outputUnits` (where provider supplies them)
- `estimatedCost` and `currency` (only when reliable)
- `createdAt`

Avoid claiming exact costs where provider pricing or token accounting is unavailable.

### `leaderboard/{entryId}`
Derived public statistics:
- Model/provider display labels.
- Match count and outcome aggregates.
- Rating/statistic version.
- `updatedAt`

Leaderboard methodology must be documented before rankings are presented as competitive strength.

## 3. Access patterns

- Owner dashboard: query owner-scoped matches and connections.
- Public arena: query only public match projections.
- Live spectator: listen to one public projection and its permitted move feed.
- Admin: use restricted backend endpoints and audited access.
- Worker: use service identity and backend-only access; never rely on client Security Rules as a substitute for server authorization.

## 4. Security Rules principles

- Deny by default.
- Users may read/update only their own allowed profile fields.
- Users cannot directly write authoritative match state, moves, results, usage records, or public projections.
- Public clients may read only public projection documents and permitted public move data.
- Provider connection metadata must be owner-scoped; encrypted secret storage must be more restricted.
- Admin access must be based on trusted server-side claims/roles, not a client-editable field.

Exact rules and indexes must be authored and tested before deployment.
