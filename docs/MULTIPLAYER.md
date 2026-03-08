# The Chair — Multiplayer Design

## The Vision

It's Friday night. You message the group chat: "I found a derelict in Earth orbit. I've hacked into its OS. Who's in?"

Four browsers open. Four logins. One ship.

You're the Captain. You see everything — every camera, every system, the big picture. Your navigator pulls up star charts, plots a course. Mars. Why not. Your engineer's screen is alive with power routing diagrams, hull integrity readouts, robot work orders — his robots are already moving, soldering circuits, patching hull breaches you can hear through the camera audio. The pilot has the helm — thrust vectors, trajectory arcs, a countdown timer.

"Engage."

The reactor output graph spikes. Camera feeds shake. External cameras white out, then resolve — Mars filling the viewport, red and enormous. The hum of the drive winding down. Earth is a dot on the rear camera.

Science officer on Discord: "Captain... I'm being hailed."

**That's The Chair.**

## Crew Roles (Multi-Seat)

The ship OS supports multiple simultaneous operators. Each role sees different panels, controls different systems, commands different robots.

### Role Definitions

| Role | Panels | Controls | Robots |
|------|--------|----------|--------|
| **Captain** | All (read), Command, Comms, Log | Ship-wide decisions, comms, crew assignment override | All (override) |
| **Pilot** | Helm, NAV, External Cams | Thrust, heading, docking, evasive manoeuvres | Pilot robots |
| **Engineer** | ENG, Power Grid, Internal Cams | Power routing, repairs, module management, construction | Engineer + Worker robots |
| **Science** | SCI, Scanner, Probe Cams | Scans, research, probe deployment, data analysis | Science robots |
| **Tactical** | Tactical Display, External Cams, Comms | Shields, weapons, threat assessment, security | Security robots |
| **Ops** | CARGO, Market, Logistics | Cargo management, trade, supply chain, docking ops | Worker robots |

### Captain's Privilege
- Can view any panel (read-only on other roles' controls)
- Override any robot assignment
- Lock/unlock ship systems
- Initiate ship-wide alerts
- Final say on navigation (can override pilot)
- The Captain's screen has a command line that others don't

### Permission System
- Ship owner assigns roles on login
- Roles can be changed mid-session
- Custom roles possible (combine permissions)
- Guest access: read-only cameras and comms (spectator mode)
- Trust levels: Owner → Officer → Crew → Guest

## How It Works

### Login Flow
```
> SHIP OS v4.2.1 — MULTI-CREW SESSION
> AUTHENTICATING: Commander_Zeke
> ROLE ASSIGNED: CAPTAIN
> 
> ACTIVE CREW:
>   CAPTAIN ........ Commander_Zeke [ONLINE]
>   PILOT .......... NavKing_42 [ONLINE]
>   ENGINEER ....... WrenchMonkey [CONNECTING...]
>   SCIENCE ........ Dr_Curious [ONLINE]
>   TACTICAL ....... (VACANT)
>   OPS ............ (VACANT)
>
> ALL STATIONS REPORT READY
> YOU HAVE THE CONN, CAPTAIN.
```

### Shared Experience, Different Views
Everyone is logged into the same ship. Same universe. Same moment. But each person sees it through their role's lens:

**Captain sees:**
- All camera feeds (grid view)
- Ship status overview
- Comms terminal (hails, distress, trade)
- Crew status (who's online, what they're doing)
- The big picture

**Pilot sees:**
- Helm controls (thrust, heading, orbit)
- Navigation charts (zoomed in on current trajectory)
- External cameras (forward, docking)
- Fuel and trajectory calculations
- Speed, bearing, ETA

**Engineer sees:**
- Ship schematic (power flow, damage overlay)
- Module status (every system's health)
- Robot work queue (assign, prioritise, monitor)
- Internal cameras (watching robots work)
- Power budget (generation vs consumption)

**Science sees:**
- Scanner readouts (spectral analysis, mass detection)
- Probe control panel
- Research terminal (tech tree, experiments)
- Anomaly database
- Probe camera feeds

### Voice Comms
- Built-in voice chat optional (WebRTC)
- Most crews will use Discord (that's fine — it's authentic)
- In-game text comms for role-play / immersion
- Ship intercom system (text or voice, broadcasts to all stations)

## Shared Moments

### The Things That Make Stories

**Navigation:**
Captain: "Navigator, plot a course to the signal source in Sector 7."
*Pilot's screen lights up with route options. Fuel calculations. Risk assessment.*
Pilot: "Two routes. Direct is 4 hours but passes through an asteroid field. Safe route is 9 hours."
Captain: "We don't have 9 hours. Direct. Engineer, how's the hull?"
*Engineer checks integrity readouts, watches a robot finishing a weld on camera 4.*
Engineer: "Seventy-eight percent. She'll hold. Probably."

**Combat:**
*Tactical display lights up — unknown contact approaching.*
Tactical: "Captain, contact bearing 270. Closing fast. No transponder."
*Captain switches to external camera — nothing visible yet.*
Captain: "Shields up. Engineer, full power to shields. Pilot, evasive pattern."
*Engineer's power grid panel shifts — reactor output climbs, non-essential systems dim.*
*Pilot's helm responds — thrust vectors change, g-force indicators spike.*
*On internal cameras, robots brace against bulkheads.*

**Discovery:**
*Science officer's scanner shows an anomalous reading.*
Science: "Captain, I'm getting something... it's not natural. Metallic. Huge. Dead ahead."
*Captain pulls up external forward camera. Grainy. Dark. Then the shape resolves...*
Captain: "Everyone, cameras forward. Are you seeing this?"
*Four people, four screens, all showing the same camera feed. Silence.*
Science: "...it's not in any database."

### The Quiet Moments
- Cruising through empty space, chatting about nothing
- Engineer watching robots do repairs while pilot adjusts course
- Captain reviewing the ship log while science runs experiments
- Someone spots something on a camera and calls it out
- The ship hum. The occasional beep. Mars getting closer on the forward cam.

## Solo to Multi — Seamless

### Solo Play
- You control everything
- All panels available
- All robots under your command
- It's your ship, your pace

### Invite a Friend
- Open the crew panel, generate an invite link
- Friend opens link, logs in, gets assigned a role
- Your panels reduce to your role; theirs appear
- The ship doesn't change — just who's at the controls

### Scale Up
- 2 players: Captain + one other role
- 3-4 players: Core bridge crew
- 5-6 players: Full crew (this is the sweet spot)
- More: Multiple ships in a fleet (each ship is a separate session)

### AI Fill
- Vacant roles run on autopilot (basic automation, not brilliant)
- Science auto-scans, pilot holds course, engineer runs maintenance queue
- When a human takes a role, AI steps back
- AI competence is deliberately limited — humans are better (incentive to recruit friends)

## Fleet Play

### Multiple Ships
- Late game: own multiple ships
- Each ship is a separate OS session (separate browser tab)
- Captain can switch between ship tabs
- Fleet coordination through comms channels
- Assign friends as permanent commanders of your other ships

### Fleet Operations
- Coordinated exploration (fan out, report back)
- Trade convoys (safety in numbers)
- Combined operations (one ship mines, one transports, one guards)
- Fleet-wide comms channel

## Social Design

### No Avatars. Just Voices and Terminals.
You never see another player. You hear them on comms. You see their name in the crew panel. You know them by their decisions, their skill, their camera catches.

This is more intimate than any avatar-based game. When your engineer says "she'll hold," you believe them because you've watched them manage power through three crises.

### Reputation
- Commander reputation visible to all
- "Has completed 47 voyages. Crew survival rate: 94%. Trade rating: Reliable."
- Other players can endorse or flag
- Reputation affects: recruitment, trade trust, alliance invitations

### Finding Crew
- LFG board (Looking For Crew)
- Post: "Need a pilot for a deep space run. 8pm Friday. Estimated 3 hours. Split profit."
- Or bring your own friends. Or solo it.
- Public ships: anyone can join as crew (risky, exciting)

## Technical Implications

### Architecture
- Ship state is server-side (all clients read from same source)
- Role-based WebSocket subscriptions (you get the data your role needs)
- Inputs are role-gated server-side (engineer can't fire weapons)
- State updates broadcast to all connected clients
- Latency tolerance: 100-200ms fine (it's a terminal, not an FPS)

### Bandwidth
- Multiple clients per ship = more WebSocket connections
- But each client gets a SUBSET of data (role-filtered)
- Camera feeds are the heavy part — each client only streams cameras they have open
- Text/data panels are negligible bandwidth

### Session Management
- Ship owner creates session
- Invite links with role pre-assignment
- Drop-in/drop-out (role reverts to AI on disconnect)
- Session persists as long as ship owner is online (or set to persist)

## Open Questions

- [ ] Max crew size per ship — 6? 8? More for stations?
- [ ] Crew compensation — do friends earn credits for their time?
- [ ] Mutiny mechanic — can crew vote to override the captain?
- [ ] PvP crewing — can you board and control an enemy ship?
- [ ] Cross-platform voice — build it in or rely on Discord?
- [ ] Spectator mode — let people watch a ship's cameras without a role?
- [ ] Scheduling — built-in "mission planning" for coordinating sessions?
