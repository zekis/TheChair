# The Chair — Game Design Document

## 1. Overview

**Title:** The Chair
**Genre:** Space Station Management / Simulation / MMO
**Platform:** Web Browser (WebGL/WebGPU)
**Players:** Massively Multiplayer (persistent universe)
**Perspective:** 3D isometric / free camera
**Inspiration:** Eve Online × The Sims × Dwarf Fortress × Rimworld

## 2. Core Fantasy

You're the commander. You sit in The Chair. Everything that happens on your station — every decision, every trade, every crisis — flows through you. Your crew trusts you (or doesn't). Your station thrives (or crumbles). The galaxy watches (or ignores you).

The name is the promise: **you're in charge, and it matters.**

## 3. Game Loop

### Minute-to-Minute
- Assign crew to tasks (mining, research, maintenance, trade)
- Monitor station systems (power, oxygen, food, morale)
- Handle events (docking requests, crew conflicts, equipment failures)
- Interact with crew (conversations, decisions, promotions)

### Hour-to-Hour
- Design and build new station modules
- Send exploration ships to discover new sectors
- Negotiate trade deals with other players
- Research new technologies
- Manage station economy (pricing, supply chains)

### Day-to-Day
- Expand into new sectors
- Build alliances or rivalries with other commanders
- Develop crew careers (specialists, leaders, troublemakers)
- Pursue long-term goals (megastructures, trade monopolies, exploration records)

### Week-to-Week
- Shape the galactic economy through trade networks
- Participate in server-wide events (invasions, discoveries, crises)
- Build reputation and influence
- Compete on leaderboards (wealth, exploration, crew happiness)

## 4. Station Building

### Module Types
| Category | Examples | Purpose |
|----------|----------|---------|
| **Core** | Command, Life Support, Power Plant, Reactor | Essential station functions |
| **Habitation** | Quarters, Mess Hall, Recreation, Medical Bay | Crew needs and morale |
| **Industry** | Refinery, Factory, Workshop, Recycler | Processing and manufacturing |
| **Commerce** | Market, Docking Bay, Warehouse, Bank | Trade and storage |
| **Science** | Lab, Observatory, Scanner Array, Archive | Research and exploration |
| **Defence** | Shields, Turrets, Armoury, Brig | Protection and security |

### Construction
- Drag-and-drop modular placement on a 3D grid
- Modules connect via corridors and airlocks
- Power and life support networks (must be designed, can fail)
- Visual exterior and interior — zoom from galaxy map down to individual rooms
- Stations grow organically based on player decisions

### Station Classes (progression)
1. **Outpost** — 5-10 modules, 10-20 crew
2. **Station** — 20-50 modules, 50-200 crew
3. **Hub** — 50-200 modules, 200-1000 crew
4. **Citadel** — 200+ modules, 1000+ crew, sector influence

## 5. Crew System

### Individual Crew Members
Every crew member is a simulated individual with:

**Needs** (Sims-inspired, space-flavoured)
- Hunger → Food quality and variety matters
- Rest → Quarters quality, shift management
- Social → Relationships, loneliness in deep space
- Purpose → Meaningful work, career progression
- Safety → Station condition, threat level
- Comfort → Gravity, temperature, personal space

**Skills** (level through experience)
- Engineering, Science, Combat, Medical, Piloting, Trade, Leadership, Social

**Personality Traits**
- Brave/Cautious, Social/Loner, Ambitious/Content, Loyal/Mercenary
- Traits affect performance, relationships, and events

**Relationships**
- Crew form friendships, rivalries, and romances
- Cliques and factions emerge naturally
- Commander reputation affects recruitment and retention

### Crew Lifecycle
1. **Recruitment** — Hire from passing ships, station applicants, or poach from rivals
2. **Training** — Assign to mentors, specialise, cross-train
3. **Career** — Promotions, department heads, specialist roles
4. **Events** — Personal crises, achievements, conflicts
5. **Departure** — Retirement, transfer, mutiny, or worse

### Morale System
- Station-wide morale based on aggregate crew happiness
- Low morale → inefficiency, accidents, theft, mutiny
- High morale → bonuses, innovation, loyalty, recruitment magnet
- Commander decisions directly impact morale (hard choices matter)

## 6. Economy

### Resources
| Tier | Examples | Source |
|------|----------|--------|
| **Raw** | Ore, Ice, Gas, Biomass | Mining, harvesting |
| **Processed** | Metal, Fuel, Polymers, Food | Refining, manufacturing |
| **Advanced** | Electronics, Medicine, Weapons, AI Cores | Factories, research |
| **Luxury** | Art, Exotic Food, Entertainment, Artefacts | Trade, exploration |

### Player-Driven Market
- **No NPC price floors or ceilings** — pure supply and demand
- Regional markets (prices vary by sector)
- Trade routes emerge from geography and player activity
- Arbitrage opportunities for traders
- Market manipulation is possible (cornering supply, price wars)
- Contracts between players (recurring supply deals)

### Revenue Streams for Stations
- Docking fees from passing ships
- Refining/manufacturing services
- Market tax on trades conducted at your station
- Exploration data sales
- Crew training services
- Defence contracts

### Currency
- **Credits** — universal currency
- **Influence** — non-tradeable reputation score, unlocks governance
- **Research Points** — earned through science, spent on tech tree

## 7. Exploration

### Galaxy Structure
- Procedurally generated sectors
- Star systems with planets, asteroids, anomalies
- Some sectors are well-mapped, others are frontier
- Deep space gets more dangerous and more rewarding

### Exploration Gameplay
- Equip and send exploration ships (crew + equipment)
- Ships report back findings over time (async)
- Discover: new sectors, resource deposits, derelicts, alien artefacts, anomalies
- First-discovery bonuses (naming rights, exploration points)
- Some discoveries create server-wide events

### Points of Interest
- **Derelicts** — Abandoned stations/ships to salvage or restore
- **Anomalies** — Spatial phenomena with unique properties or dangers
- **Ancient Sites** — Alien ruins with tech/lore/artefacts
- **Wormholes** — Shortcuts between distant sectors (unstable)
- **Hazards** — Radiation zones, asteroid fields, pirate territory

## 8. Multiplayer

### Persistent Universe
- Single shared universe (or regional shards if scale requires)
- Stations persist when players are offline (crew continues, but fewer events)
- Time progresses at a fixed rate (not real-time, compressed)

### Player Interaction
- **Trade** — Direct deals, market listings, long-term contracts
- **Alliances** — Formal alliance structures with shared resources/defence
- **Communication** — In-game messaging, alliance chat, public boards
- **Conflict** — Piracy, blockades, station sieges (with meaningful consequences)
- **Politics** — Sector governance, voting, faction leadership

### Social Features
- Station visiting (tour other players' stations)
- Crew exchange programs
- Leaderboards (multiple categories)
- Player-run events and competitions

## 9. Progression

### No Level Cap
- Progression is horizontal, not vertical
- A small station with happy crew is as valid as a trade empire
- Multiple paths: builder, trader, explorer, military, diplomat, scientist

### Tech Tree
- Branching research paths (can't unlock everything — choices matter)
- Some tech requires collaboration between players
- Periodic tech discoveries from exploration create new branches

### Milestones
- Achievement system tied to station/crew accomplishments
- Some milestones unlock cosmetics, titles, or unique modules
- Community milestones (server-wide goals)

## 10. Monetisation

### Free-to-Play Core
- Full game accessible without payment
- No pay-to-win mechanics

### Revenue Model (TBD — options to explore)
- **Cosmetics** — Station skins, module aesthetics, crew outfits, UI themes
- **Premium subscription** — QoL features (extra station slots, advanced analytics, offline crew management)
- **Expansion content** — New sectors, module types, storylines
- **Station showcase** — Featured station spots, custom descriptions

## 11. Technical Considerations

See [ARCHITECTURE.md](ARCHITECTURE.md) for detailed technical design.

### Key Requirements
- Browser-based (no install)
- 3D graphics (WebGL 2.0 / WebGPU)
- Persistent world (server-authoritative)
- Scalable to thousands of concurrent players
- Mobile-friendly (responsive, touch controls)
- Offline progression (station continues when player is away)

## 12. Open Questions

- [ ] Time compression ratio — how fast does the game world move?
- [ ] PvP rules — full loot? Safe zones? Consensual only?
- [ ] Station destruction — can stations be permanently destroyed?
- [ ] AI crew vs player crew — can other players crew your station?
- [ ] Narrative — procedural stories or hand-crafted campaign?
- [ ] Scale — single shard or multiple servers?
- [ ] Naming — "The Chair" as final name?
