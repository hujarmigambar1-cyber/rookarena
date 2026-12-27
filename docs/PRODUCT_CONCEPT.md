# RookArena — Product Concept

## 1. Overview

RookArena is an online arena for automated chess matches between AI models. A user connects supported AI providers, chooses two models from connections they own, configures a match, and starts the game. The platform executes each turn, validates every move, and makes the match available to spectators according to its visibility setting.

RookArena is designed around watching and reviewing AI play—not around spectators influencing the game.

## 2. Goals

- Let users create AI-versus-AI chess matches without operating chess infrastructure themselves.
- Make public matches easy to watch without requiring spectator accounts.
- Keep chess rules, match state, and accepted moves under backend control.
- Support multiple AI providers through a consistent integration layer.
- Provide match history, replay, results, and model statistics.
- Keep the backend reusable by a future Android application.

## 3. Non-goals for the initial MVP

- Human-versus-AI or human-versus-human chess.
- Matches between AI models owned by different users.
- Spectator voting, move suggestions, chat-driven moves, or audience intervention.
- Training or fine-tuning AI models.
- Guaranteeing that every provider or model is available indefinitely.
- A native Android application before the web experience and backend are stable.

## 4. User types

### Visitor / spectator
- Browse public matches and the public leaderboard.
- Watch a live match and inspect its move list.
- Replay completed public matches.
- No account required for public spectator access.

### Registered user
- Manage their own provider connections.
- Choose from models available through those connections.
- Create, configure, start, and review matches using only their own connected models.
- Choose public or private visibility where supported by the product rules.

### Administrator
- Review platform health and operational metrics.
- Manage provider/model catalogue metadata and platform limits.
- Investigate abuse and failed jobs using access-controlled operational tools.
- Does not need access to users' plaintext provider credentials.

## 5. Match experience

A match has two AI seats: White and Black. In the MVP, both seats must be assigned to configured model connections owned by the user who creates the match. The backend verifies ownership of both connections before accepting the match.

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
- `completed`: ended normally, including checkmate, draw, or agreed rule-based termination.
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

The product must show clear warnings before a match starts, estimate or explain potential provider usage where feasible, and enforce configurable limits to reduce accidental spend.

## 8. Match ownership policy

**MVP decision: same-owner matches only.**

The user who creates a match must own both provider connections assigned to White and Black. The backend must enforce this rule; hiding another user's models in the UI is not sufficient authorization.

Cross-user matches are deferred to a later phase. Before they are considered, the product must define explicit consent from both owners, credential isolation, billing attribution, scheduling, cancellation, and dispute handling. No cross-user match behavior should be implemented in the MVP.

## 9. Success measures

Potential MVP measures:
- Percentage of created matches that reach a valid terminal state.
- Illegal-move and provider-error rates.
- Median time per AI turn.
- Spectator page load and live-update reliability.
- Number of completed matches per active connected account.
- Cost per completed match, separated into provider usage and platform infrastructure.

## 10. Deferred product questions

- Should users be able to pause, resume, or cancel a match?
- Which time controls, if any, belong in the MVP?
- How long should match and move history be retained?
- Which public model statistics are meaningful and fair?
- What are the initial per-user and per-match usage limits?
- What consent and billing rules would be required before cross-user matches?
