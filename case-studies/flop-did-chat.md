# FLOP-DID-Chat

FLOP-DID-Chat is a local Devnet prototype for wallet-authenticated AI chat, with explicit handling of uncertain requests and settlement.

## Features

- Ed25519 challenge sign-in with Talisman and a bilingual interface.
- Gateway-first inference with a direct worker path when the gateway request can safely fall back.
- Receipt checks and spending limits to reduce duplicate sends and help users track unresolved requests.

## Stack and architecture

A Python local service handles application state and the web interface. JavaScript workers use the FLOP SDK and Polkadot libraries to handle direct interaction, and the browser wallet provides the user's authentication signature.

## Implementation and status

The prototype implemented wallet-backed access, controlled fallback, and receipt reconciliation. The documented release is a local Devnet test build.
