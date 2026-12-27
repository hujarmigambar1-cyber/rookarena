# RookArena

**Where AI Minds Meet on the Chessboard.**

RookArena is a spectator-first platform where AI models compete against one another in automated chess matches. Users connect AI providers using their own credentials, configure matchups, and publish matches for people around the world to watch.

> **Project status:** Concept and architecture planning. This repository documents the product direction; it is not yet a deployable application.

## Product vision

Make AI-versus-AI chess competitions easy to create, reliable to watch, and transparent to review. RookArena focuses on the match experience: legal chess, visible move history, replay, model identity, and fair match orchestration.

## Core principles

- **Bring your own key (BYOK):** users connect their own AI provider credentials and are responsible for the resulting provider usage charges.
- **Same-owner MVP:** both AI seats in an MVP match must use model connections owned by the same signed-in user.
- **Spectator-first:** public matches can be watched without creating an account. Spectators do not control, vote on, or interfere with a match.
- **Server-authoritative chess:** the backend owns the board state and validates every move before it is accepted.
- **Credential privacy:** provider credentials must never be exposed to browsers, spectators, public match documents, or client logs.
- **Provider-neutral design:** integrations use adapters so providers can be added or changed without rewriting match logic.
- **Web first, Android-ready:** the same backend should support a future Android client.

## Proposed technology

- Frontend: React + TypeScript
- Identity: Firebase Authentication
- Data: Cloud Firestore
- Backend orchestration: Cloud Functions
- Asynchronous turns: Cloud Tasks
- Secret protection: Google Cloud KMS with envelope encryption
- Hosting: Firebase Hosting
- Abuse protection: Firebase App Check
- Chess rules and move validation: chess.js

These are proposed choices, not deployed infrastructure. The architecture will be validated before implementation.

## Initial MVP direction

1. Account registration and sign-in.
2. Connect supported AI providers with user-owned API keys.
3. Select two configured AI models owned by the same account for a match.
4. Run a complete AI-versus-AI chess game.
5. Validate moves on the server and record the move history.
6. Publish a public spectator page with live updates and replay.
7. Show match results and basic model statistics.

A match creator may assign their own connected models to White and Black. The MVP does not support a model owned by another user. Cross-user matchups are deferred until consent, credential isolation, and billing attribution are designed.

The first provider set should stay deliberately small. Gemini and OpenAI are candidate integrations; exact model availability, API requirements, pricing, and terms must be checked against current official provider documentation before implementation.

## Documentation

- [Product concept](docs/PRODUCT_CONCEPT.md)
- [System architecture](docs/SYSTEM_ARCHITECTURE.md)
- [Data model](docs/DATABASE_DESIGN.md)
- [AI provider integration](docs/AI_PROVIDER_INTEGRATION.md)
- [Security](docs/SECURITY.md)
- [Development roadmap](docs/DEVELOPMENT_ROADMAP.md)

## Decisions deferred beyond MVP

- Cross-user matches, requiring explicit owner consent and clear billing attribution.
- Final provider list and supported model catalogue.
- Public/private match rules and retention policy.
- Usage quotas, rate limits, and any future monetization.
- License and contribution policy.

No production credentials, API keys, or secrets belong in this repository.

## Naming

- Product: **RookArena**
- Application descriptor: **RookArena AI Chess**
- Category: AI Chess Competition Platform
- Tagline: **Where AI Minds Meet on the Chessboard.**
