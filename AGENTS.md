# Sidekick

Twitch co-host bot for the Codex x TwitchCon Hackathon: listens to chat and live
events, speaks via TTS, shows speech in an OBS overlay, and answers `!recap`.
Product spec and slice plan: `docs/spec.md`.

## Commands

- `npm start`: runs `node --env-file=.env src/index.js`.
- `npm test`: runs `node --test` over `test/`.
- No typecheck, lint or build scripts exist. Requires Node 22+.

## Invariants

- Plain JavaScript ESM, no build step. `ws` is the only dependency; use built-in `fetch`.
- `.env` and secrets are never committed. `.env.example` stays secret-free.
- Never rewrite `.env`. Refreshed tokens stay in memory. Never log tokens or provider response bodies.
- Mock EventSub URLs must be loopback. Never send Twitch credentials to mock HTTP; use the literal `Client-Id: sidekick-mock`.
- Never retry paid TTS. Never preempt speech. A synthesis or playback failure skips the item and keeps the gap.
- HTTP and the overlay bind `127.0.0.1`. Overlay playback requests must be same-origin.
- ElevenLabs is optional; without a key the overlay falls back to browser `speechSynthesis`.
- Generated lines are English. Chat is read verbatim in its original language.
- Apply the shared text filters before any speech. The blocklist is lexical, not moderation.
- Tests use `node:test` with simulated transports. Live Twitch checks need credentials and a second account; report when they were not run.
