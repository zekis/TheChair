# The Chair — Economy Design

## Philosophy

The economy is not a feature — it's the connective tissue. Every action in the game has economic consequences. Every player decision creates ripples. The economy should feel **alive** — not balanced by developers, but balanced by players.

**Guiding principles:**
1. **Player-driven** — No NPC price fixing. Prices reflect real supply and demand.
2. **Scarcity matters** — Resources are finite. Location matters. Transport costs matter.
3. **Every playstyle earns** — Builders, traders, explorers, fighters all participate in the economy.
4. **Consequences are real** — Bad economic decisions hurt. Good ones compound.
5. **Emergent complexity** — Simple rules create complex economic behaviour.

## Resource Chain

```
EXTRACTION          PROCESSING          MANUFACTURING        CONSUMPTION
─────────          ──────────          ─────────────        ───────────
Asteroid Mining ──▶ Ore Refining ──▶ Metal Alloys ──────▶ Station Modules
Gas Harvesting ──▶ Fuel Processing ──▶ Engine Fuel ──────▶ Ship Operations
Ice Mining ──────▶ Water/Oxygen ───▶ Life Support ──────▶ Crew Needs
Biomass ─────────▶ Food Processing ──▶ Meals ────────────▶ Crew Needs
Salvage ─────────▶ Component Strip ──▶ Electronics ──────▶ Advanced Modules
Exploration ─────▶ Data Analysis ───▶ Research Points ──▶ Tech Unlocks
```

## Market System

### Order Book
- Standard bid/ask order book (like a stock exchange)
- Limit orders and market orders
- Order expiry (configurable by player)
- Partial fills

### Regional Markets
- Each station with a Market module IS a market
- Prices are local — no global price
- Arbitrage between stations is intended gameplay
- Transport creates natural price differentials
- Information asymmetry (you don't see all prices unless you scout)

### Market Fees
- Station owner sets the trade tax (0-15%)
- Low tax attracts traders, high tax generates revenue
- Competition between stations keeps fees reasonable
- Listing fee (anti-spam, destroyed on cancel)

## Trade

### Direct Trade
- Player-to-player trades (items + credits)
- Contract system (recurring deliveries, futures)
- Escrow for trustless transactions

### Trade Routes
- Emerge from player activity (not scripted)
- Profitable routes attract competition
- Pirates create risk on trade routes
- Convoy mechanics for protection

### Contracts
- **Supply contracts** — "Deliver X units of Y to my station every week for Z credits"
- **Bounty contracts** — "Destroy pirate station X, reward Z credits"
- **Exploration contracts** — "Survey sector X, reward Z credits"
- **Crew contracts** — "Train my crew member in Engineering for Z credits"
- Enforceable via escrow system

## Station Economics

### Revenue
| Source | Description | Player Skill |
|--------|-------------|-------------|
| Docking fees | Per-ship, per-day | Location, reputation |
| Market tax | % of trades at your station | Pricing strategy |
| Refining services | Process ore for other players | Infrastructure investment |
| Manufacturing | Build items on contract | Tech tree, efficiency |
| Crew training | Train other players' crew | Specialist facilities |
| Exploration data | Sell survey/scan results | Exploration investment |

### Expenses
| Cost | Description |
|------|-------------|
| Crew wages | Based on skill level and market rate |
| Maintenance | Modules degrade, need parts and labour |
| Power | Reactors consume fuel |
| Life support | Oxygen, water, food ongoing costs |
| Defence | Turret ammo, shield power, security crew |
| Insurance | Optional, covers partial loss |

### Profit & Loss
- Stations have a real P&L
- Players can view financial dashboards
- Cash flow management is core gameplay
- Bankruptcy is possible (station enters receivership — other players can buy)

## Currency & Inflation

### Credits
- Universal currency
- Created through: NPC bounties, exploration rewards, discovery bonuses
- Destroyed through: market fees, maintenance costs, insurance, module construction
- **Sink > Faucet design** — slight deflationary pressure keeps credits valuable

### Inflation Control
- Dynamic NPC pricing adjusts based on money supply
- Credit sinks scale with player wealth (luxury purchases)
- No credit duplication exploits (server-authoritative)
- Economic dashboard visible to all players (transparency)

## Economic Roles

### The Miner
- Extract raw resources from asteroids and planets
- Sell to refineries or process locally
- Deep space mining is more lucrative but dangerous

### The Manufacturer
- Buy processed materials, manufacture advanced goods
- Efficiency through tech tree and crew skills
- Specialisation creates competitive advantage

### The Trader
- Buy low, sell high between regional markets
- Information is power — scouting prices is valuable
- Transport risk (pirates, route length)
- Build trade networks and supply contracts

### The Station Mogul
- Build the best station in the sector
- Attract traders with low fees and good facilities
- Build a brand — reputation matters
- Multiple stations for supply chain control

### The Pirate
- Raid trade routes, demand tolls, sell stolen goods
- Risk: bounties, reputation loss, defensive alliances
- Reward: high margins on stolen goods
- Black markets for illicit trade

## Economic Events

- **Resource discovery** — New mining site found, local prices crash
- **Supply disruption** — Station destroyed, supply chain breaks
- **Trade war** — Alliances embargo each other
- **Market crash** — Oversupply or panic selling
- **Boom** — New sector opens, demand spikes for construction materials
- **Pirate surge** — Trade routes become dangerous, prices spike

## Open Questions

- [ ] Starting credits — how much do new players begin with?
- [ ] Credit generation rate — how fast does money enter the system?
- [ ] Insurance mechanics — how much protection from total loss?
- [ ] Player loans — should players be able to borrow credits?
- [ ] Market history visibility — how much price data is public?
- [ ] Economic AI — should NPCs participate in markets at all?
