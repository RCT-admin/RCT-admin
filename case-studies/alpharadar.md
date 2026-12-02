# AlphaRadar

AlphaRadar is a crypto research terminal that collects market and ecosystem signals and organizes the evidence behind events for human review.

## Features

- Data ingestion, entity and event registries, feature storage, and scoring.
- Evidence-backed alerts, dashboard views, and replay for investigating historical signals.
- Optional AI briefings and explanations, with Telegram and WebSocket delivery for relevant updates.

## Stack and architecture

The TypeScript monorepo uses pnpm and Turborepo. Workers ingest data and run scheduled jobs, a PostgreSQL-backed NestJS API serves evidence and scores, and a separate web application presents results and alerts. Docker Compose supports local orchestration.

## Implementation and status

The repository documents a release through the optional AI briefing layer, with ingest rate limits, webhook guards and replay tooling. The terminal remains a private research project.
