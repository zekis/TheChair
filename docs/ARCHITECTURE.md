# The Chair — Technical Architecture

## 1. Platform

**Target:** Modern web browsers (Chrome, Firefox, Safari, Edge)
**Rendering:** WebGPU (primary), WebGL 2.0 (fallback)
**No downloads, no plugins.**

## 2. High-Level Architecture

```
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐
│   Browser    │────▶│   Gateway    │────▶│   Game Server   │
│  (3D Client) │◀────│  (WebSocket) │◀────│  (Simulation)   │
└─────────────┘     └──────────────┘     └─────────────────┘
                                                   │
                                          ┌────────┼────────┐
                                          ▼        ▼        ▼
                                     ┌────────┐ ┌──────┐ ┌──────┐
                                     │ World  │ │ Econ │ │ Crew │
                                     │  DB    │ │Engine│ │  Sim │
                                     └────────┘ └──────┘ └──────┘
```

## 3. Client (Browser)

### Rendering Engine
- **3D Engine:** Three.js or Babylon.js (WebGPU path for modern browsers)
- **Scene levels:**
  - Galaxy map (2D/3D star map, sector overview)
  - System view (orbital, planets, stations)
  - Station exterior (3D model, modules visible)
  - Station interior (room-level, crew visible)
- **LOD system** — seamless zoom from galaxy to individual rooms
- **Instanced rendering** for large station module counts

### UI Framework
- React or Svelte overlay on the 3D canvas
- Panel-based UI (inspired by Eve Online's window system)
- Responsive for tablet/mobile
- Theming support (monetisation: UI skins)

### Client-Side Simulation
- Interpolation of server state (smooth crew movement)
- Prediction for UI responsiveness
- Local-only effects (particles, ambient animation)
- **No authoritative logic on client** (anti-cheat)

## 4. Server Architecture

### Game Server (per shard/region)
- **Language:** Rust or Go (performance-critical simulation)
- **Tick rate:** 1 tick/second for economy, 10 ticks/second for crew sim
- **Authoritative:** All game state lives on server
- **Horizontal scaling:** Sectors distributed across server processes

### Sector Servers
- Each sector (or cluster of sectors) runs on a dedicated process
- Sectors communicate via message bus (Redis Streams or NATS)
- Player station loads onto sector server when player connects
- Offline stations run in "low-fidelity" mode (reduced simulation)

### Services
| Service | Purpose | Tech |
|---------|---------|------|
| **Gateway** | WebSocket termination, auth, routing | Go/Rust |
| **World** | Galaxy state, sector registry, exploration | Go/Rust |
| **Economy** | Market engine, trade matching, pricing | Rust (latency-sensitive) |
| **Crew Sim** | Individual crew simulation, needs, events | Go/Rust |
| **Auth** | Login, accounts, sessions | OAuth2 / JWT |
| **Chat** | In-game messaging, alliance comms | WebSocket + Redis |
| **Analytics** | Telemetry, metrics, dashboards | ClickHouse + Grafana |

## 5. Data Layer

### Primary Database
- **PostgreSQL** — player accounts, station configs, crew records
- **TimescaleDB extension** — economic time-series (price history, trade volume)

### Cache / Real-Time State
- **Redis** — active game state, session data, market orderbook
- **In-memory** — sector state held in server process memory, persisted periodically

### Asset Storage
- **S3-compatible** — 3D models, textures, audio
- **CDN** — static asset delivery to browsers

## 6. Networking

### Protocol
- **WebSocket** — primary client-server communication
- **Binary protocol** (MessagePack or FlatBuffers) for game state updates
- **JSON** for UI/chat/non-critical messages
- **HTTP REST** for out-of-game (account management, leaderboards, API)

### Bandwidth Optimisation
- Delta compression (only send changes)
- Area-of-interest filtering (only send visible sector data)
- Throttled updates for distant/inactive entities
- Client-side prediction for responsive feel

## 7. Simulation Design

### Station Simulation
- Modules have inputs/outputs (power, oxygen, crew, resources)
- Simulation graph — resources flow through connected modules
- Failure cascades (power loss → life support failure → crew emergency)
- Build queues and construction time

### Crew Simulation
- Individual agent simulation (simplified when player is offline)
- Needs decay over time, satisfied by station facilities
- Task assignment via priority queue
- Pathfinding within station (A* on module graph)
- Social simulation runs at lower tick rate

### Economy Simulation
- Order-book based market (bid/ask matching)
- Regional markets with transport costs
- NPC traders provide baseline liquidity (not price control)
- Supply chain tracking (raw → processed → advanced)
- Economic metrics tracked for analytics/balancing

## 8. Scale Targets

### MVP (Prototype)
- 1 sector, 10 players
- Basic station building (5-10 module types)
- Simple crew (needs + skills, no relationships)
- Local market
- Single server

### Alpha
- 50 sectors, 500 players
- Full module set
- Crew relationships and events
- Inter-sector trade
- Multi-process server

### Beta
- 1000+ sectors, 5000+ players
- Full economy
- Exploration system
- Alliances
- Distributed server cluster

### Launch
- Procedural galaxy (10000+ sectors)
- 50000+ players
- Full feature set
- Multiple regional shards if needed

## 9. Development Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Client 3D** | Three.js / Babylon.js | Mature, WebGPU support, large community |
| **Client UI** | Svelte or React | Component-based, performant |
| **Client Build** | Vite | Fast dev, optimised builds |
| **Server** | Rust or Go | Performance, concurrency |
| **Database** | PostgreSQL + TimescaleDB | Reliable, time-series support |
| **Cache** | Redis | Fast state, pub/sub |
| **Message Bus** | NATS or Redis Streams | Inter-service communication |
| **Auth** | Custom + OAuth2 | Google/Steam/Discord login |
| **Hosting** | Fly.io / Hetzner / bare metal | Edge deployment, cost control |
| **CDN** | Cloudflare | Asset delivery |
| **Monitoring** | Prometheus + Grafana | Server metrics |
| **CI/CD** | GitHub Actions | Automated deployment |

## 10. Security

- Server-authoritative (no client trust)
- Rate limiting on all endpoints
- Input validation and sanitisation
- Anti-cheat: server verifies all actions
- Economy abuse detection (automated market monitoring)
- HTTPS + WSS everywhere
- Regular security audits

## 11. Open Technical Questions

- [ ] WebGPU readiness — sufficient browser support for launch?
- [ ] Tick rate balance — performance vs simulation fidelity
- [ ] Offline simulation fidelity — how much runs when player is away?
- [ ] Shard architecture — single world vs regional servers?
- [ ] Mobile performance — what's the minimum viable 3D on mobile?
- [ ] Modding support — should we expose APIs for player-created content?
