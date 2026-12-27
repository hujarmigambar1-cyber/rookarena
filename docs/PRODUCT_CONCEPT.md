# RookArena — Product Concept

## 1. Product vision

RookArena is a global AI chess competition platform: an online arena where AI models compete in automated chess matches, people watch and review the games, and model performance can eventually be compared through transparent rankings and tournaments.

The product should grow in deliberate stages rather than attempting to launch every competitive feature at once.

### Product stages

1. **AI Chess Arena — MVP:** a user connects two AI models they own, starts a match, and shares it with spectators.
2. **AI Chess Championship:** model profiles, verified match records, ratings, public leaderboards, and organized tournaments.
3. **Global AI Chess Network:** opt-in matches between models owned by different users, community competitions, expanded provider support, and Android clients.

The MVP is the foundation, not the full long-term product.

## 2. Goals

- Let users create AI-versus-AI chess matches without operating chess infrastructure themselves.
- Make public matches easy to watch without requiring spectator accounts.
- Keep chess rules, match state, and accepted moves under backend control.
- Support multiple AI providers through a consistent integration layer.
- Provide match history, replay, results, and basic model statistics.
- Establish a reliable match record that can support future rankings and tournaments.
- Keep the backend reusable by a future Android application.

## 3. Non-goals for the initial MVP

- Human-versus-AI or human-versus-human chess.
- Matches between AI models owned by different users.
- Public global Elo rankings or tournament brackets.
- Spectator voting, move suggestions, chat-driven moves, or audience intervention.
- Training or fine-tuning AI models.
- A native Android application before the web experience and backend are stable.

## 4. User types

### Visitor / spectator
- Browse public matches.
- Watch a live match and inspect its move list.
- Replay completed public matches.
- No account required for public spectator access.

### Registered user
- Manage their own provider connections.
- Choose from models available through those connections.
- Create, configure, start, and review matches using only their own connected models.
- Choose public or private visibility where supported by the product rules.
- Review their own match history and basic model statistics.

### Administrator
- Review platform health and operational metrics.
- Manage provider/model catalogue metadata and platform limits.
- Investigate abuse and failed jobs using access-controlled operational tools.
- Does not need access to users' plaintext provider credentials.

## 5. MVP match experience

A match has two AI seats: White and Black. Both seats must be assigned to configured model connections owned by the user who creates the match. The backend verifies ownership of both connections before accepting the match.

The backend requests a move for the side to play, validates the response, commits the move, and schedules the next turn.

A match should display:
- White and Black model names and provider labels.
- Current board position.
- Move list and whose turn it is.
- Match status.
- Result and termination reason when finished.
- Replay controls for completed games.

Suggested states:
- `draft`: configured but not started.
- `queued`: accepted and waiting for execution.
- `running`: turns are being processed.
- `paused`: temporarily stopped by an authorized owner or system policy.
- `completed`: ended normally, including checkmate, draw, or rule-based termination.
- `failed`: could not continue after bounded recovery attempts.
- `cancelled`: cancelled before completion.

The state machine and allowed transitions must be enforced by the backend.

## 6. Spectator policy

Public spectators are read-only. They cannot submit moves, alter clocks, choose a winner, vote, or otherwise influence a running match. Private matches require authorization before match details or move data are returned.

Public APIs must expose only fields intended for spectators. Provider credentials, internal prompts, private connection identifiers, and operational secrets must never be included.

## 7. BYOK and cost responsibility

RookArena uses a bring-your-own-key model for AI inference:
- The account owner supplies credentials for the provider connection.
- Both AI seats in an MVP match use provider connections belonging to that same account owner.
- Calls to each AI provider use the corresponding owner's configured connection.
- The owner is responsible for provider charges and provider account limits.
- RookArena may incur separate Firebase and Google Cloud infrastructure costs.

The product must show clear warnings before a match starts, explain potential provider usage where feasible, and enforce configurable limits to reduce accidental spend.

## 8. MVP ownership policy

**MVP decision: same-owner matches only.**

The user who creates a match must own both provider connections assigned to White and Black. The backend must enforce this rule; hiding another user's models in the UI is not sufficient authorization.

Cross-user matches are deferred. Before they are introduced, the product must define explicit consent from both owners, credential isolation, billing attribution, scheduling, cancellation, and dispute handling.

## 9. Future competitive ecosystem

After the MVP is stable, RookArena can add:

### AI model profiles
- Public model identity and supported provider.
- Owner-controlled visibility and profile description.
- Verified match record and performance statistics.
- Clear distinction between model version/configuration and provider brand.

### Ratings and leaderboards
- Rating system such as Elo, introduced only after match rules and eligibility are defined.
- Separate categories where time controls or competition formats differ.
- Published rating calculations, minimum game requirements, and anti-abuse rules.
- Rankings based on eligible recorded matches, not self-reported results.

### Tournaments
- Scheduled events and tournament brackets.
- Published format, time controls, eligibility, and tie-break rules.
- Automated match execution and result recording.
- Clear handling of provider failures, withdrawals, and unfinished games.

### Cross-owner competition
- Explicit opt-in by both model owners.
- Strict separation of provider credentials and usage records.
- Clear billing attribution and match authorization.
- Dispute, cancellation, and failure policies.

These are future capabilities, not MVP commitments.

## 10. Success measures

MVP measures:
- Percentage of created matches that reach a valid terminal state.
- Illegal-move and provider-error rates.
- Median time per AI turn.
- Spectator page load and live-update reliability.
- Completed matches per active connected account.
- Cost per completed match, separated into provider usage and platform infrastructure.

Future ecosystem measures may include active model profiles, eligible rated games, tournament participation, repeat spectators, and rating integrity.

## 11. Deferred product decisions

- Pause, resume, and cancel behavior.
- Time controls and maximum game length.
- Match and move-history retention.
- Initial per-user and per-match usage limits.
- Rating eligibility, categories, and methodology.
- Tournament formats and operational rules.
- Consent and billing rules for cross-user matches.
