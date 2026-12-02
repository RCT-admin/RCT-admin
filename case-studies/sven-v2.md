# Sven-V2

Sven-V2 explored a local-first AI workspace where people could authenticate with a decentralized identity and keep private drafts in local storage.

## Features

- Browser DID sign-in and per-user conversation handling.
- Local storage for drafts and conversation state.
- AI capability checks and inference attempt tracking.

## Stack and architecture

A JavaScript browser interface talks to a Node.js service backed by SQLite. Authentication and persistence are separated from the optional Hermes and FLOP inference integration. The repository includes tests for identity and conversation handling.

## Implementation and status

The implementation established a working path from wallet-backed identity to local conversation storage and tracked inference attempts. Development has ended.
