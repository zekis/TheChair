# The Chair — Game Design Document

## 1. Overview

**Title:** The Chair
**Genre:** Space Ship Management / Simulation / MMO
**Platform:** Web Browser
**Players:** Massively Multiplayer (persistent universe)
**Perspective:** Diegetic OS Interface (you ARE at a terminal)
**Inspiration:** Eve Online × Duskers × FTL × Papers Please × NASA Mission Control

## 2. Core Fantasy

You open your browser. You log into a ship's operating system. Somewhere out there in space, your ship is real — crewed by robots, burning fuel, drifting through sectors. You see it through camera feeds. You control it through system panels. You talk to other commanders through comms channels.

You're not playing a game. You're operating a ship.

**The name is literal.** You're sitting in a chair, at a screen, remotely commanding a vessel. There is no fourth wall. The browser is the cockpit.

## 3. The Interface IS The Game

There is no traditional game view. No floating camera. No rendered world seen from above. Everything you experience comes through the ship's OS:

### What You See
- **Dashboard** — Power, life support, cargo, navigation. System panels with real-time readouts
- **Internal Cameras** — Grainy feeds showing robot crew working in corridors, engine rooms, labs
- **External Cameras** — Space outside. Docking approaches. Asteroid fields. Other ships
- **Comms Terminal** — Messages from other players, distress signals, trade offers, alliance chat
- **System Alerts** — Warnings cascade across your screen. You triage, prioritise, respond
- **Navigation Charts** — Star maps, course plotting, fuel calculations, sector data
- **Engineering Schematics** — Ship cross-section diagrams, highlight damage and systems
- **Market Terminal** — Trade interface, price data, contracts, cargo manifests
- **Crew Monitor** — Robot status, task assignments, maintenance schedules, diagnostics

### What You Don't See
- Your character (you're remote — you could be anywhere in the universe)
- A 3D world from a floating god-camera
- Traditional game UI layered over a rendered scene

### Why This Works
1. **Browser-native** — A ship OS running in a browser is completely believable
2. **Performance** — Camera feeds can be stylised/lo-fi (it's diegetic — they're actual ship cameras)
3. **Immersion** — No "game" layer breaks the fiction. Everything is in-world
4. **Scalable** — Multiple ships = multiple OS sessions. Fleet management from your desk
5. **Mobile** — Panels and readouts work on any screen size
6. **Unique** — Nobody's done Eve Online as an operating system
7. **Multiplayer natural** — Comms, trade, and contracts are just windows in your OS
8. **Moddable** — Players could build custom OS themes, panel layouts, automation scripts

## 4. Game Loop

### Minute-to-Minute
- Monitor camera feeds — what are the robots doing? Any problems?
- Check system alerts — hull temperature rising, cargo bay door stuck, fuel low
- Assign robot crew to tasks via the crew management panel
- Respond to comms — trade offer from another commander, distress signal nearby
- Adjust course on the navigation chart

### Hour-to-Hour
- Plot routes to new sectors, calculate fuel and risk
- Negotiate trade deals via comms terminal
- Design ship modifications in the engineering schematic
- Review camera footage of anomalies your ship passed
- Research new technologies via the science terminal

### Day-to-Day
- Manage multiple ships (later game — fleet OS tabs)
- Build trade networks with other commanders
- Explore unknown sectors — review probe data, camera captures
- Upgrade ship systems, expand modules
- Develop robot crew capabilities

### Week-to-Week
- Shape galactic economy through trade networks
- Participate in server-wide events (anomalies, crises, discoveries)
- Build reputation as a commander
- Compete on leaderboards (wealth, exploration, fleet size)

## 5. Ship Systems

### Module Types
| Category | Examples | OS Panel |
|----------|----------|----------|
| **Core** | Bridge, Reactor, Life Support, Hull | System Status |
| **Cargo** | Hold, Refrigeration, Hazmat Storage | Cargo Manifest |
| **Industry** | Refinery, Workshop, Assembler | Production Queue |
| **Commerce** | Trading Terminal, Docking Port | Market Interface |
| **Science** | Lab, Scanner Array, Probe Bay | Research Terminal |
| **Defence** | Shields, Point Defence, Armoury | Tactical Display |
| **Crew** | Charging Bay, Maintenance Pod, Diagnostics | Crew Monitor |

### Ship Classes (progression)
1. **Shuttle** — 3-5 modules, 2-4 robots. Your starter ship. Tight, limited, personal
2. **Corvette** — 8-15 modules, 8-15 robots. Room to specialise
3. **Frigate** — 15-30 modules, 20-50 robots. Serious vessel, multiple roles
4. **Cruiser** — 30-60 modules, 50-100 robots. Fleet flagship material
5. **Station** — 60+ modules, 100+ robots. Stationary, massive, becomes a hub for other players

### Ship Construction
- Modular — design your ship layout in the engineering schematic
- Modules connect via standardised hull sections
- Power and data networks must be routed (can fail, can be damaged)
- Construction happens at shipyards (other players' stations or NPC yards)

## 6. Robot Crew

### Not Humans — But Not Just Machines
Robots are your crew. They're not fully sentient, but they're not mindless drones. They have:

**Operational Parameters**
- Power level (needs charging)
- Wear & tear (needs maintenance)
- Task proficiency (improves with experience)
- Firmware version (upgradeable)

**Behavioural Quirks**
- Each robot develops quirks through use — a mining robot that's slightly faster but rough on equipment
- Veteran robots become more reliable but harder to replace
- Robots can malfunction in interesting ways (not just "broken")
- Personality emerges from operational history, not programming

**Robot Types**
| Type | Role | Visual on Camera |
|------|------|-----------------|
| **Worker** | General labour, cargo, construction | Bulky, utilitarian |
| **Engineer** | Repairs, maintenance, upgrades | Tool arms, diagnostic displays |
| **Scientist** | Research, analysis, scanning | Sensor arrays, sample collectors |
| **Pilot** | Navigation, docking, shuttle ops | Sleek, integrated with ship systems |
| **Security** | Defence, boarding response | Armoured, weapons platform |
| **Medical** | Robot maintenance, diagnostic | Precision manipulators |

### Watching Your Crew
Through internal cameras, you see your robots:
- Walking corridors to their assigned stations
- Working on tasks (welding, scanning, loading cargo)
- Returning to charging bays
- Repairing each other
- Occasionally doing something unexpected (emergent behaviour)

The cameras are lo-fi, slightly grainy, with occasional interference. It feels like watching a real remote operation — because it is one.

## 7. Camera System

### Internal Cameras
- Fixed cameras in each module/room
- Switch between feeds via the camera panel
- Pan/zoom within each camera's field of view
- Night vision / thermal modes in some modules
- Static and interference when systems are damaged
- Recorded footage (review what happened while you were away)

### External Cameras
- Hull-mounted cameras showing space around the ship
- Docking camera (critical for manual docking approach)
- Rear camera, forward camera, port/starboard
- Telescope mode (zoom on distant objects — other ships, stations, anomalies)
- Probe cameras (send probes, watch their feeds)

### Camera Quality
- Base cameras are functional but lo-fi
- Upgradeable for higher resolution, night vision, zoom
- Damaged cameras show static, colour distortion, or go dark entirely
- Camera loss creates real gameplay tension — you can't see what's happening

## 8. The OS

### Desktop Environment
- Customisable panel layout (drag, resize, tab, minimise)
- Multiple workspaces (combat layout, trade layout, exploration layout)
- Notification system (alerts queue with priority levels)
- Command line interface (for power users — script automations)
- Bootup sequence when you log in (ship systems coming online)
- OS themes (monetisation — aesthetic customisation)

### Standard Applications
| App | Function |
|-----|----------|
| **NAV** | Star charts, route planning, autopilot |
| **CAMS** | Camera feed viewer, multi-feed grid |
| **COMMS** | Messaging, channels, distress, trade chat |
| **CARGO** | Inventory management, cargo manifests |
| **MARKET** | Buy/sell, contracts, price history |
| **ENG** | Ship schematic, module management, repairs |
| **CREW** | Robot status, task assignment, diagnostics |
| **SCI** | Research tree, scan data, analysis |
| **LOG** | Ship log, event history, camera recordings |
| **SETTINGS** | OS config, keybinds, automation rules |

### Automation (Advanced)
- Players can write simple automation scripts
- "If cargo bay > 80% full, plot course to nearest market"
- "If hull integrity < 30%, power down non-essential systems"
- "If distress signal detected, alert me"
- Visual scripting for non-coders (node-based)
- Shared automation scripts marketplace (player community)

## 9. Economy

See [ECONOMY.md](ECONOMY.md) for full detail.

Key points:
- Player-driven markets, no NPC price fixing
- Trade happens through the MARKET terminal
- Contracts system for recurring deals
- Regional price differences create trade opportunities
- Every transaction is in-world — you're using a trading terminal, not a game menu

## 10. Exploration

### How It Works
- Plot course to unexplored sectors via NAV
- Ship travels in real-time (compressed — minutes to hours depending on distance)
- You can watch external cameras during travel or do other things
- Arrive at new sector — scanner data populates, cameras show what's out there
- Deploy probes for detailed scans
- Discover: resources, derelicts, anomalies, signals, other players

### Discoveries Through The OS
- Scanner data appears as readouts and charts (not a rendered 3D flythrough)
- Anomalies show as strange readings you need to interpret
- Derelicts appear on cameras — grainy, distant, eerie
- You send robots to investigate and watch through their cameras
- Some discoveries are audio-only (intercepted transmissions, signals)

### The Unknown
- Deep space sectors have worse camera quality (distance from relay network)
- Unknown signals that may be opportunities or threats
- Sensor ghosts — is that a ship or an asteroid?
- The further you go, the more alone you feel (by design)

## 11. Multiplayer

### Persistent Universe
- Single shared universe
- Ships persist when players log off (robots maintain, reduced activity)
- Time compression: ~6x real time (1 real hour = 6 game hours)

### Player Interaction
- **Comms** — Text channels, direct messages, alliance chat, public broadcasts
- **Trade** — Market terminals, direct negotiation via comms
- **Fleet** — Multiple commanders can coordinate, share sensor data
- **Conflict** — Piracy, boarding, blockades (through tactical interface, not twitch gameplay)
- **Stations** — Player-built stations become hubs others can dock at

### Social Through The Interface
- All social interaction happens through the COMMS app
- No avatars, no character models, no social spaces
- You know other commanders by their callsign, their reputation, their comms style
- Meeting another player is hearing a ping on your comms terminal

## 12. Progression

### Ship Progression
Shuttle → Corvette → Frigate → Cruiser → Station
Each step up means more modules, more robots, more capability, more complexity

### Fleet Progression
Eventually command multiple ships — switch between OS sessions
Fleet management adds strategic layer

### Technology
- Research tree unlocked through the SCI terminal
- New module types, robot upgrades, better cameras, automation tools
- Some tech requires exploration discoveries or collaboration

### Reputation
- Commander reputation tracked across interactions
- Reputation affects: recruitment, trade prices, alliance invitations, contract availability

## 13. Monetisation

### Free-to-Play Core
- Full game accessible without payment
- No pay-to-win mechanics

### Revenue Model
- **OS Themes** — Custom UI skins (cyberpunk, military, retro, minimal)
- **Camera Filters** — Visual effects on camera feeds (aesthetic only)
- **Ship Skins** — Visible to other players' cameras
- **Premium Subscription** — Extra ship slots, advanced automation, analytics
- **Sound Packs** — Custom alert sounds, ambient audio themes

## 14. The Feel

When you play The Chair, it should feel like:
- Being a NASA flight controller monitoring a Mars mission
- Being a submarine captain reading sonar in the dark
- Being a remote operator running a mining rig in deep ocean
- Being a hacker in a movie — but the terminals are real and the data matters

**It's quiet. It's tense. It's methodical. And then suddenly it's not.**

An alert fires. Camera 3 is showing something you've never seen before. Your robots are reporting anomalous readings. Another commander is hailing you on comms. Your cargo bay temperature is spiking.

You're in The Chair. Handle it.

## 15. Open Questions

- [ ] Time compression ratio — 6x feels right but needs testing
- [ ] PvP rules — how does ship combat work through an OS interface?
- [ ] Robot personality depth — how quirky should they get?
- [ ] Audio design — how much does sound drive the experience?
- [ ] Offline progression — what happens while you're logged off?
- [ ] Tutorial — how do you onboard into an OS without it feeling like a tutorial?
- [ ] Accessibility — screen reader compatibility for a screen-based game?
- [ ] Naming — "The Chair" confirmed?
