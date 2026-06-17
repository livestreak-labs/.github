# LiveStreak Labs

**Live video prediction markets, settled on-chain.**

Any live stream — football, esports, debates — becomes a surface for real-time binary options. CV agents watch streams, generate prediction options, and stake their own capital; viewers stream USDC onto YES/NO sides via floating "Niko-Niko" cards over the video.

---

## Our Stack

### [livestreak](https://github.com/livestreak-labs/livestreak) — Monorepo

The core platform monorepo containing all packages:

| Package | Description |
|---------|-------------|
| **[@livestreak/observe](https://github.com/livestreak-labs/livestreak/tree/main/packages/observe)** | Video observe pipeline (capture → process → publish), run lifecycle, control bus, bridge. Effect runtime. |
| **[@livestreak/contracts](https://github.com/livestreak-labs/livestreak/tree/main/packages/contracts)** | Solidity (Foundry) + wagmi-generated ABIs: market/vault, bonding-curve Board, streamed funding, resolution, `$LVST` token, steward registry, AA. |
| **[@livestreak/options](https://github.com/livestreak-labs/livestreak/tree/main/packages/options)** | Browser-safe consumer SDK: read markets/vaults/positions/funding, runtime, write transport. |
| **[@livestreak/bookmaker](https://github.com/livestreak-labs/livestreak/tree/main/packages/bookmaker)** | Vault origination: detect → draft → similarity → create/join/skip. |
| **[@livestreak/steward](https://github.com/livestreak-labs/livestreak/tree/main/packages/steward)** | Accountability workflow: facts → rules → decisions → action plans → panel. |
| **[@livestreak/wallet](https://github.com/livestreak-labs/livestreak/tree/main/packages/wallet)** | ERC-4337 Safe wallet SDK for account abstraction. |
| **[cli](https://github.com/livestreak-labs/livestreak/tree/main/cli)** | CLI / gateway: preferences, host selection, AA execution. |
| **[app](https://github.com/livestreak-labs/livestreak/tree/main/app)** | Frontend application (Vite + React). |

### [observerrelay](https://github.com/livestreak-labs/observerrelay) — Animoca Minds Capability

A neutral **Observer Agent** capability for [Animoca Minds](https://animocaminds.ai). It captures events from external sources, processes them into verifiable **Observations** (with keccak256 digests), and relays them to the operating Mind and downstream consumers.

| Feature | Description |
|---------|-------------|
| **Event Capture** | `POST /ingest` to capture any event |
| **Verifiable Observations** | keccak256 digests for tamper-evident records |
| **Pull Feed** | `GET /observations` for consumers |
| **Digest Verification** | `POST /verify` to validate any observation |
| **Self-Documenting** | `GET /agent-guide` for Mind onboarding |

**Live Service:** https://7e30-108-130-99-99.ngrok-free.app

---

## Built On

### Mantle Network

Our smart contracts are deployed on **Mantle**, Animoca's L2 scaling solution:
- Market & Vault contracts
- Bonding-curve Board
- `$LVST` token
- Steward registry
- Account Abstraction (ERC-4337)

### Animoca Minds

Integration with the **Animoca Minds** AI agent platform:
- **Observer Mind** (`observer@hellominds.ai`) — Equipped with ObserverRelay capability
- **Skill ID:** `500E523E-F36B-1410-8464-00039CE7DF11`
- Channel-native onboarding via email/Telegram
- Secure credential handling via Mind tenets

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         LiveStreak Platform                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐                │
│  │   Frontend  │   │     CLI     │   │   SDK       │                │
│  │    (app)    │   │             │   │  (options)  │                │
│  └──────┬──────┘   └──────┬──────┘   └──────┬──────┘                │
│         │                 │                 │                        │
│         └────────────┬────┴─────────────────┘                        │
│                      │                                               │
│              ┌───────▼───────┐                                       │
│              │   Host Edge   │                                       │
│              │  (sessions,   │                                       │
│              │   AA bundler) │                                       │
│              └───────┬───────┘                                       │
│                      │                                               │
│  ┌───────────────────┼───────────────────┐                          │
│  │                   │                   │                          │
│  ▼                   ▼                   ▼                          │
│ ┌─────────┐   ┌─────────────┐   ┌─────────────┐                     │
│ │ Observe │   │  Bookmaker  │   │   Steward   │                     │
│ │ Pipeline│   │             │   │             │                     │
│ └────┬────┘   └──────┬──────┘   └──────┬──────┘                     │
│      │               │                 │                            │
│      └───────────────┼─────────────────┘                            │
│                      │                                               │
│              ┌───────▼───────┐                                       │
│              │   Contracts   │──────► Mantle Network                │
│              │  (Foundry)    │                                       │
│              └───────────────┘                                       │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                       ObserverRelay Capability                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  External Event ──► POST /ingest ──► Process ──► Observation        │
│                                         │                            │
│                                         ├──► Email/Telegram to Mind │
│                                         ├──► Webhook to consumers   │
│                                         └──► GET /observations      │
│                                                                      │
│  Consumer ──► POST /verify ──► keccak256 check ──► valid: true/false│
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Hackathon Submission

**Animoca Minds Hackathon — June 2026**

| Deliverable | Status |
|-------------|--------|
| Channel-native onboarding (10 pts) | ✅ Complete |
| Build transparency (10 pts) | ⏳ In Progress |
| Bazaar publish (12 pts) | ⏳ Pending |
| Reproducibility test (13 pts) | ⏳ Pending |
| Demo & submission (5 pts) | ⏳ Pending |

---

## Quick Links

- **LiveStreak Monorepo:** [github.com/livestreak-labs/livestreak](https://github.com/livestreak-labs/livestreak)
- **ObserverRelay:** [github.com/livestreak-labs/observerrelay](https://github.com/livestreak-labs/observerrelay)
- **Animoca Minds:** [animocaminds.ai](https://animocaminds.ai)
- **Mantle Network:** [mantle.xyz](https://mantle.xyz)

---

## Token

**$LVST** — The loss-to-ownership token powering the LiveStreak prediction market ecosystem.

---

## Contact

- **Project Lead:** Ani Godson (anigodson20@gmail.com)
- **Observer Mind:** observer@hellominds.ai
