# Limoss

Limoss is a multi-service platform with a customer-facing site, a portal and an API. This case study focuses on preserving a recoverable production snapshot.

## Features

- Separate marketing, portal and API components.
- Recovery documentation for redeploying the application and restoring its data.
- Isolated database restore verification to test the recovery path before relying on it.

## Stack and architecture

The snapshot captures a TypeScript application, containerized services, PostgreSQL and Redis. The API provides a shared application layer for the portal and other clients. Recovery materials keep application, data, and deployment concerns organized separately.

## Implementation and status

A production database dump was restored into an isolated container and its application databases were verified. The project is preserved as a private recovery snapshot. The restore evidence covers database recovery.
