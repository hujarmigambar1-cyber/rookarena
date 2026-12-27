# Security Requirements

Security is a design requirement from the beginning, especially because users supply credentials for third-party AI services.

## 1. Secrets

- Never commit API keys, service-account keys, OAuth tokens, or production secrets.
- Never store plaintext provider credentials in Firestore or client-side storage.
- Use envelope encryption protected by Google Cloud KMS.
- Restrict decrypt permission to the smallest backend identity that needs it.
- Do not put secrets in Cloud Tasks payloads, URLs, analytics, crash reports, or logs.
- Provide a way to revoke and delete a provider connection.
- Rotate platform secrets and document incident response procedures.

## 2. Authorization

- Verify Firebase ID tokens on every protected backend request.
- Enforce owner checks on every connection and match operation.
- Use server-side role claims for administrators.
- Do not trust user-supplied owner IDs, role fields, match results, or visibility flags without authorization checks.
- Keep public spectator endpoints read-only and limited to public projections.

## 3. Chess integrity

- The backend owns the board state and validates every move.
- Clients cannot write accepted moves or final results.
- Use transaction/version checks and idempotency keys to prevent duplicate or out-of-order turns.
- Validate all provider output as untrusted input.
- Enforce bounded retries and safe failure states.

## 4. Application protection

- Use HTTPS for all application traffic.
- Enable Firebase App Check where appropriate.
- Apply rate limits to sign-in-adjacent operations, connection validation, match creation, and public endpoints.
- Validate and size-limit all inputs.
- Avoid exposing detailed internal errors to clients.
- Keep dependencies updated and scan for known vulnerabilities.
- Use separate Firebase projects and credentials for development, staging, and production.

## 5. Privacy and data minimization

- Do not expose owner email or private connection metadata on public match pages.
- Do not store or publish hidden reasoning / chain-of-thought. If a model supplies a short explanation, treat it as optional user-visible output and apply moderation/sanitization appropriate to the product.
- Define retention and deletion behavior for accounts, connections, matches, and usage records.
- Document what data is sent to each AI provider before users connect it.

## 6. Logging and monitoring

Logs may include:
- Match ID and turn number.
- Provider/model identifier.
- Sanitized error category.
- Latency and retry count.
- State transition and worker execution ID.

Logs must not include:
- API keys or access tokens.
- Authorization headers.
- Plaintext secret values.
- Unredacted provider request/response objects where secrets or personal data may appear.

## 7. Pre-release security checklist

- [ ] Firestore rules deny unauthorized access by default.
- [ ] Emulator/security-rule tests cover owner, spectator, and admin roles.
- [ ] Secret encryption/decryption is tested and audited.
- [ ] No secret appears in browser network responses or logs.
- [ ] Public match projection is verified to contain only public fields.
- [ ] Duplicate task delivery cannot duplicate a move.
- [ ] Provider output cannot bypass legal move validation.
- [ ] Rate, cost, timeout, and retry limits are enforced.
- [ ] Account deletion and credential revocation are tested.
- [ ] Incident response and backup/restore procedures are documented.
