# FLOP-Operator-Monitor

FLOP-Operator-Monitor gives an operator a view of node and infrastructure health, records incidents, and sends alerts when important conditions change.

## Features

- Node, service and connectivity checks with a persistent incident record.
- Telegram notifications and stored health context for troubleshooting.
- Commissioning, backup and recovery tooling with automated checks.

## Stack and architecture

Python implements the agent and backend. The agent gathers operational observations, the backend persists state in SQLite, and a notification component delivers meaningful changes. Docker and systemd support deployment and background operation.

## Implementation and status

The project includes commissioning and recovery evidence and distinguishes monitoring failures from node incidents. It remains a private operator tool.
