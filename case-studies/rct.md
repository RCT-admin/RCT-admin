# RCT

RCT is a booking and operations web application. It brings customer-facing booking and administrative workflows into a single codebase, with shared interfaces and independent testing for each application.

## Features

- Localized booking and vehicle presentation, including currency formatting and enquiry flows.
- Administrative workflows with session handling and end-to-end coverage.
- Development and production container configurations, plus backup and restore checks.

## Stack and architecture

A TypeScript npm-workspaces monorepo separates the Next.js web application, NestJS API and end-to-end tests. Shared types and UI packages connect them. Prisma manages schema and migration work against PostgreSQL, and Docker Compose runs the application services.

## Implementation and status

The repository records localization and currency checks, vehicle-card layout verification, and recovery drills. It is maintained as a private application.
