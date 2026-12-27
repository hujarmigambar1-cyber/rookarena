# System Architecture

## 1. Architecture goals

The system should be simple to operate, server-authoritative, asynchronous, and reusable by web and Android clients. The browser must never be trusted to determine legal moves or authoritative match results.

## 2. Proposed components

### Web client
- React and TypeScript.
- Firebase Authentication client SDK.
- Firebase Hosting.
- Firestore listeners only for data that the authenticated user or public spectator is authorized to read.
- Sends commands to backend endpoints; it does not call AI providers directly with stored user credentials.

### Identity and access
- Firebase Authentication for account identity.
- Firebase App Check to help reduce unauthorized client traffic.
- Backend authorization checks for every owner/admin operation.
- Public spectator access is limited to explicitly public match projections.

### Application backend
- Cloud Functions for account operations, connection management, match creation, match commands, and provider callbacks where needed.
- Backend-only provider adapter layer.
- Backend-only credential decryption and provider calls.
- Server-side chess state and move validation.

### Asynchronous execution
- Cloud Tasks schedules individual AI turns and retryable work.
- Each task carries a match identifier, expected version/turn, and idempotency token—not provider credentials.
- A worker loads authorized server-side state, obtains the relevant credential securely, calls the provider, validates the result, and commits the move transactionally.
- The next turn is scheduled only after the current move is committed successfully.

### Data
- Cloud Firestore stores user metadata, provider connection metadata, match state, moves, and public projections.
- Secret material is encrypted before persistence and is never placed in ordinary user or match documents.
- Cloud KMS protects the key-encryption key used by an envelope-encryption design.

## 3. Match turn lifecycle

1. An authorized owner creates a match with two model seats.
2. Backend validates ownership, connection status, model configuration, visibility, and usage limits.
3. Backend creates the initial board state and queues the first turn.
4. A Cloud Tasks worker obtains a lease/lock for the expected match version.
5. Worker loads the current position and the credential reference for the side to move.
6. Worker calls the provider through the matching adapter.
7. The response parser extracts a candidate move in a strict format such as UCI.
8. The chess rules library validates that the move is legal for the current position.
9. Backend commits the move, new position, turn counter, and status in a Firestore transaction.
10. If the game is not over, backend queues the next turn.
11. If the game is over, backend records the result and updates eligible statistics.

## 4. Reliability requirements

- **Idempotency:** duplicate task delivery must not commit the same turn twice.
- **Optimistic concurrency:** every turn must match the expected match version and side to move.
- **Leases:** workers must not process the same turn concurrently.
- **Bounded retries:** transient provider/network errors may be retried within a configured limit.
- **Illegal move handling:** reject invalid moves; allow a small bounded correction/retry policy, then pause or fail safely.
- **Timeouts:** provider requests must have explicit timeouts.
- **Dead-letter handling:** exhausted jobs must be visible to administrators without exposing secrets.
- **Auditability:** record state transitions and operational outcomes with secret-safe logs.

## 5. Match state and chess authority

The backend is the single source of truth for:
- FEN / current board position.
- Side to move.
- Accepted move list.
- Move numbering and match version.
- Checkmate, stalemate, draw, and termination status.
- Final result.

The AI model proposes a move; it does not decide whether that move is legal or whether the game has ended. Use a maintained chess rules library such as chess.js for validation, with tests for special moves and terminal conditions.

## 6. Suggested service boundaries

- Authentication/profile service.
- Provider connection service.
- Model catalogue service.
- Match management service.
- Turn execution worker.
- Spectator/read projection service.
- Leaderboard/statistics service.
- Admin/operations service.

These are logical boundaries; the MVP can implement them in a small number of Cloud Functions rather than creating many independent services.

## 7. Android compatibility

A future Android client should use the same Firebase Authentication and backend command/read interfaces. Do not duplicate match orchestration or provider credential handling in Android. The server remains authoritative regardless of client platform.

## 8. Deployment environments

Use separate development, staging, and production Firebase projects when the product reaches deployment. Keep secrets and provider credentials isolated by environment. Infrastructure-as-code and deployment automation can be introduced after the MVP architecture is validated.
