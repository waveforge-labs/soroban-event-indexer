# soroban-event-indexer

 

> A self-hostable, production-ready event indexer for Soroban smart contracts
> on Stellar — stream, decode, store, and query on-chain events via REST &
> WebSocket.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Docker](https://img.shields.io/badge/Docker-ready-blue?logo=docker)](./docker-compose.yml)
[![Drips Wave](https://img.shields.io/badge/Drips-Wave%20Program-blue)](https://drips.network)

---

## Overview

Soroban contracts emit structured events, but the default RPC interface
requires polling with pagination cursors — making real-time dApp UIs painful
to build. `soroban-event-indexer` acts as a **reliable middleware layer**:

- 🔄 **Continuously polls** Soroban RPC for new events with automatic
  resumption from checkpoints
- 🧩 **Decodes XDR** payloads into human-readable JSON using the Stellar SDK
- 🗃️ **Persists events** in PostgreSQL with indexed contract addresses, topics,
  and ledger sequences
- 🌐 **Exposes REST + WebSocket APIs** for frontends to query historical data
  or subscribe to live streams

Deploy it alongside any Soroban contract project in under 5 minutes using
Docker Compose.

---

## Technical Architecture
```
Soroban RPC Node
      │
      ▼
┌─────────────────────┐
│   Indexer Core      │  ← Polls getEvents, tracks cursor in Redis
│   (Node.js/TS)      │
└────────┬────────────┘
         │ XDR decode via stellar-sdk
         ▼
┌─────────────────────┐
│   PostgreSQL DB     │  ← Normalized event records + contract metadata
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│   Fastify API       │  ← REST: /events  WebSocket: /ws/subscribe
└─────────────────────┘
```

### Key Design Decisions

- **Cursor checkpointing in Redis** means the indexer resumes exactly where
  it left off after any restart — no missed or duplicated events.
- **Topic-based WebSocket filtering** lets clients subscribe to only the
  events they care about (e.g., `transfer` events for a specific token
  contract).
- **Knex migrations** keep the database schema versioned and reproducible.

---

## 🌊 Drips Wave Program

This repository is an **active participant in the
[Drips Wave Program](https://drips.network)** — a funding initiative that
pays open-source contributors for solving scoped GitHub issues.

### How to Participate

1. **Browse Open Issues**
   Visit the [Issues tab](../../issues) and look for labels:
   - 🟢 `drips:trivial` — Fix docs, add config examples, improve error
     messages (~1–2 hrs)
   - 🟡 `drips:medium` — New API endpoint, decoder for a new event type,
     Redis pub/sub improvements (~4–8 hrs)
   - 🔴 `drips:high` — Multi-contract indexing, GraphQL layer, performance
     benchmarking suite (~1–3 days)

2. **Register on Drips**
   - Visit [drips.network](https://drips.network)
   - Connect your Ethereum-compatible wallet (used for reward payouts)
   - Search for this repository under **"Explore"**

3. **Claim Your Issue**
   - Comment: `"Claiming this via Drips Wave — starting work now"`
   - Maintainer assigns you and registers the bounty on Drips

4. **Submit Your Work**
   - Fork → Branch (`fix/your-fix` or `feat/your-feature`) → PR
   - Include tests for any new logic
   - After merge, reward releases automatically to your wallet

5. **Earn Rewards**
   Bounty amounts (in USDC/DAI) are listed per issue before claiming.

---

## Project Structure
```
soroban-event-indexer/
├── src/
│   ├── indexer/              # RPC polling loop, cursor management
│   ├── decoder/              # XDR → JSON event decoder
│   ├── api/
│   │   ├── routes/           # REST route handlers
│   │   └── middleware/       # Auth, rate-limiting, error handling
│   ├── db/
│   │   ├── migrations/       # Knex schema migrations
│   │   └── models/           # Event, Contract, Checkpoint models
│   ├── utils/                # Logging, retry logic, config loader
│   └── types/                # Shared TypeScript types
├── config/                   # Environment config files
├── tests/
│   ├── unit/                 # Decoder and model tests
│   └── e2e/                  # Full indexer pipeline tests
├── scripts/                  # DB seed, backfill scripts
├── docker/                   # Dockerfile + entrypoints
├── docker-compose.yml        # Postgres + Redis + indexer stack
├── .env.example
└── package.json
```

---

## Quick Start
```bash
# 1. Clone & configure
git clone https://github.com/YOUR_ORG/soroban-event-indexer.git
cd soroban-event-indexer
cp .env.example .env  # Set your RPC_URL, DB_URL, REDIS_URL

# 2. Start the full stack
docker-compose up -d

# 3. Query events
curl http://localhost:3000/events?contract=CXXX...&limit=50

# 4. Subscribe via WebSocket
wscat -c ws://localhost:3000/ws/subscribe?topic=transfer
```

---

## License

MIT © waveforge-labs contributors
