# AI Provider Integration

## 1. Adapter pattern

Each provider integration should implement a common backend interface so match orchestration does not depend on provider-specific request formats.

Conceptual interface:
- `validateConnection(credentials)`
- `listSupportedModels()` or resolve against the platform catalogue
- `generateMove(position, gameContext, modelConfig)`
- `normalizeUsage(response)`
- `mapProviderError(error)`

The exact interface should be finalized in code after the first provider is selected.

## 2. Move contract

The model should return one candidate chess move in a strict, machine-readable format, preferably UCI. The backend must:
1. Parse the response.
2. Reject missing, malformed, or ambiguous moves.
3. Validate the move against the authoritative current board.
4. Commit only a legal move.
5. Apply a bounded retry/correction policy for invalid output.

The model's explanation is optional and must not be required to complete a turn.

## 3. Prompt construction

Provide only the information required to choose a move, such as:
- Current FEN.
- Side to move.
- Legal moves, if the chosen prompting strategy includes them.
- Relevant match constraints and output schema.

Do not include provider credentials, account data, unrelated user information, or hidden platform secrets in prompts.

Prompts should explicitly request a single legal move in the required format. However, prompt instructions are not a security boundary: backend validation remains mandatory.

## 4. Initial provider candidates

Gemini and OpenAI are candidates for the first integration milestone. Anthropic Claude, Groq, and OpenRouter may be evaluated later.

Before implementation, verify for each provider:
- Current official API endpoint and authentication method.
- Current model identifiers and availability.
- Structured output / JSON support and limitations.
- Rate limits, context limits, and request timeouts.
- Usage reporting and billing behavior.
- Applicable terms for automated chess competition and public display.
- Whether an official OAuth flow exists and is suitable for this use case.

Do not promise OAuth support unless the provider officially supports the required authorization flow. Manual API-key entry is the baseline proposal.

## 5. Credential handling

- Accept credentials only over HTTPS.
- Validate credentials through the backend.
- Encrypt credentials using an envelope-encryption design protected by Cloud KMS.
- Keep key-encryption material and decryption permissions server-side.
- Decrypt only when making a provider request.
- Never send credentials to the browser after submission.
- Never log credentials, authorization headers, or full secret-bearing request objects.
- Support credential revocation/deletion and rotation.
- Keep provider errors sanitized before displaying them to users.

## 6. Cost and rate controls

- Show a clear confirmation before a match can generate provider usage.
- Apply per-account, per-connection, and per-match limits.
- Limit turn retries and total match duration/plies.
- Respect provider rate limits and retry-after guidance.
- Record usage metadata when available.
- Never treat estimated cost as an exact bill.
- Provide safe pause/failure behavior when limits are reached.

## 7. Provider error categories

Normalize errors into categories such as:
- Authentication failure.
- Permission or model access failure.
- Rate limit.
- Insufficient quota/billing issue.
- Invalid request or unsupported model.
- Timeout/network failure.
- Provider service unavailable.
- Invalid model output.

Keep raw provider diagnostics in restricted, redacted operational logs only when necessary.
