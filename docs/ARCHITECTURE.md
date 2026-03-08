# The Chair — Technical Architecture

## 1. The Core Insight

The game IS a web application. Not a 3D game engine rendering in a browser — an actual application with panels, terminals, data feeds, and camera viewports. The "game engine" is mostly a server simulation. The client is mostly a dashboard.

This changes everything about the tech stack.

## 2. High-Level Architecture

```
┌─────────────────────────────────┐
│         Browser Client          │
│  ┌─────┐ ┌─────┐ ┌──────────┐  │
│  │ NAV │ │COMMS│ │  CAMERA  │  │
│  │panel│ │panel│ │ viewport │  │
│  └─────┘ └─────┘ └──────────┘  │
│  ┌─────┐ ┌─────┐ ┌──────────┐  │
│  │CARGO│ │ ENG │ │  MARKET  │  │
│  │panel│ │panel│ │ terminal │  │
│  └─────┘ └─────┘ └──────────┘  │
└──────────────┬──────────────────┘
               │ WebSocket
               ▼
┌──────────────────────────────────┐
│          Game Gateway            │
│    Auth │ Routing │ Rate Limit   │
└──────────────┬───────────────────┘
               │
    ┌──────────┼──────────┐
    ▼          ▼          ▼
┌────────┐ ┌────────┐ ┌────────┐
│Sector  │ │Economy │ │ Comms  │
│Server  │ │Engine  │ │Service │
│(ships, │ │(market,│ │(chat,  │
│ robots,│ │ trade, │ │ msgs)  │
│ space) │ │pricing)│ │        │
└────┬───┘ └────────┘ └────────┘
     │
┌────┴───┐
│   DB   │
│Postgres│
│ Redis  │
└────────┘
```

## 3. Client Architecture

### Framework
- **Svelte or SolidJS** — reactive, minimal overhead, component-based
- Components map 1:1 to OS applications (NAV component, COMMS component, etc.)
- Each "app" is a draggable, resizable, tabbable panel
- Panel state persists between sessions (your layout is saved)

### Window Manager
- Custom window manager built into the client
- Panels: drag, resize, minimise, maximise, tab-group, snap
- Workspaces (save/load different panel layouts)
- Keyboard shortcuts for power users
- Feels like a real desktop environment

### Camera Viewports
- **WebGL canvas** — but small, contained within a panel (not fullscreen)
- Renders a 3D scene representing what the camera sees
- Post-processing: scanlines, noise, colour grading (lo-fi aesthetic)
- Multiple camera feeds can be open simultaneously (picture-in-picture)
- External cameras: simple space scene (skybox + nearby objects)
- Internal cameras: pre-rendered or low-poly room with animated robot models

### Camera Rendering Strategy
- Internal cameras: **2.5D / pre-rendered backgrounds** with animated sprites or low-poly 3D
- External cameras: **Simple 3D** (Three.js) — skybox, ship models, particle effects
- Probe cameras: **Procedural** — scanner-style wireframe renders
- All cameras render at reduced resolution with post-processing (diegetic lo-fi)
- This keeps GPU requirements minimal — the cameras are supposed to look like cameras

### Audio
- Spatial audio per panel (camera feeds have ambient sound)
- Alert sounds with priority levels
- Ambient ship hum (varies by system status)
- Comms audio (voice chat potential, or text-to-speech)
- Audio is a major immersion driver — design carefully

### Theming
- CSS custom properties for entire OS look
- Ship manufacturer themes (different aesthetics)
- Player-purchasable themes (monetisation)
- Dark mode default (space context)
- Accessibility modes (high contrast, large text)

## 4. Server Architecture

### The Simulation Is The Game
The server runs the universe. Everything that matters happens server-side:
- Ship positions, trajectories, fuel consumption
- Robot behaviour, task execution, maintenance
- Module systems (power flow, life support, production)
- Economy (market, trade matching, pricing)
- Exploration (sector generation, discovery)
- Combat resolution

### Sector Servers
- Universe divided into sectors
- Each sector process simulates all ships/stations within it
- Ships crossing sector boundaries = handoff between processes
- **Language:** Rust (performance, reliability, concurrency)
- **Tick rate:** 1Hz for most simulation, 10Hz during combat/docking

### Services Architecture
| Service | Purpose | Tech | Notes |
|---------|---------|------|-------|
| **Gateway** | WebSocket, auth, routing | Go | Horizontal scale |
| **Sector** | Ship/robot/space simulation | Rust | Per-sector process |
| **Economy** | Market matching, pricing | Rust | Latency-sensitive |
| **Comms** | Chat, messaging | Go + Redis | Pub/sub |
| **World** | Galaxy state, sector registry | Go | Coordination |
| **Auth** | Accounts, sessions, OAuth | Go | Standard |
| **Camera** | Render pipeline for camera feeds | Rust + WebGL | See below |
| **Analytics** | Telemetry, metrics | ClickHouse | Background |

### Camera Rendering (Server-Side Option)
For internal cameras, consider server-side rendering:
- Server renders the scene (what's happening in that room)
- Streams compressed video to client (like a real security camera)
- Reduces client GPU requirements to near zero
- Adds authentic latency and compression artefacts
- Trade-off: server compute cost vs client simplicity

Alternative: client-side rendering with server state updates (more traditional, less immersive)

**Recommendation:** Start with client-side 3D in small viewports. Evaluate server-side rendering later if performance requires it.

## 5. Data Layer

### PostgreSQL
- Player accounts, ship configurations, robot records
- Module layouts, cargo inventories
- Market history, trade logs
- Exploration data, sector maps

### Redis
- Active game state (ship positions, system status)
- Market order books (in-memory for speed)
- Session data
- Pub/sub for real-time updates (comms, alerts)

### TimescaleDB (Postgres extension)
- Economic time-series (price history, volume)
- Ship telemetry history (fuel, power, trajectory)
- Analytics data

## 6. Networking

### Client → Server
- **WebSocket** primary (persistent connection)
- **Binary protocol** (MessagePack) for game state
- **JSON** for UI/chat/non-critical
- **HTTP REST** for out-of-game (account, leaderboards)

### Bandwidth
- Much lower than traditional 3D MMO
- Most data is telemetry numbers, not positional updates
- Camera feeds are the heaviest (if server-rendered)
- Text-heavy game = naturally bandwidth-efficient
- Delta compression for system state updates

### Offline / Away
- Ship continues running with reduced simulation
- Robots maintain, basic operations continue
- Major events queue for review when player returns
- Ship LOG records everything (camera recordings, alerts, trades)
- Push notifications for critical events (optional)

## 7. Scale Targets

### Prototype
- 1 ship, 1 sector
- 5 OS apps (NAV, CAMS, ENG, CARGO, CREW)
- 3-4 camera feeds (1 external, 2-3 internal)
- Basic robot task assignment
- Single server, 1-5 test players

### Alpha
- Multiple ships, 50 sectors
- Full OS app suite
- Market system
- Comms between players
- Multi-process server

### Beta
- Fleet management
- Full economy
- Exploration
- 1000+ players
- Distributed servers

### Launch
- Procedural galaxy (10000+ sectors)
- 50000+ players
- Full feature set
- Regional shards if needed

## 8. Development Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Client Framework** | Svelte or SolidJS | Reactive, fast, component-based |
| **Client 3D** | Three.js (camera viewports only) | Lightweight, WebGL/WebGPU |
| **Client Build** | Vite | Fast dev, optimised builds |
| **Window Manager** | Custom (or adapt existing) | Unique requirement |
| **Server Simulation** | Rust | Performance, safety |
| **Server Services** | Go | Networking, services |
| **Database** | PostgreSQL + TimescaleDB | Reliable, time-series |
| **Cache** | Redis | State, pub/sub |
| **Auth** | OAuth2 (Google/Discord/Steam) | Standard |
| **Hosting** | Fly.io / Hetzner | Edge + bare metal |
| **CDN** | Cloudflare | Static assets |
| **CI/CD** | GitHub Actions | Automation |

## 9. Security

- Server-authoritative (client is just a display terminal)
- All commands validated server-side
- Rate limiting on all actions
- Anti-automation detection (for unfair scripting)
- Player automation scripts run in sandboxed environment
- Economy monitoring for market manipulation
- HTTPS + WSS everywhere

## 10. Open Technical Questions

- [ ] Camera rendering — client-side 3D or server-streamed video?
- [ ] Audio engine — Web Audio API sufficient or need a library?
- [ ] Mobile — responsive panels or dedicated mobile layout?
- [ ] Automation sandbox — how to safely run player scripts?
- [ ] Offline simulation fidelity — what runs when player is away?
- [ ] Voice comms — integrate or leave to Discord?
- [ ] Modding — expose theme API? Panel API? Full SDK?
