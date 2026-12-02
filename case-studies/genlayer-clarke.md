# GenLayer Clarke

This infrastructure project deployed a Clarke testnet full node with local AI inference and monitoring suited to continuous operation.

## Features

- A pinned, signature-verified node release and independent chain identity checks.
- Local GPU text and image inference evaluated with four representative test cases.
- Service supervision, a storage-placement guard, and dedicated health notifications.

## Stack and architecture

Docker Compose runs the GenLayer node and its browser worker. systemd manages startup and recovery. Ollama serves local GPU inference over a restricted connection, and Python probes report node, synchronization and inference conditions.

## Implementation and status

At verification, the full node was synchronized and its settlement block hash matched the network reference. Local inference and a controlled service restart passed checks. Validator registration and Foundation-recognized qualifying days are pending.
