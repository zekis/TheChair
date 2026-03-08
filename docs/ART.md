# The Chair — Art Direction

## The Core Principle

**You're looking at an operating system, not a game world.**

Every visual element must feel like it belongs on a ship's terminal. Nothing should look like a "game UI" — it should look like software built by engineers for operators.

## Visual References

### The OS
- **Sci-fi terminals:** Alien (1979 Nostromo), Moon (2009), Oblivion (2013)
- **Real systems:** NASA mission control, submarine sonar displays, industrial SCADA
- **Hacker aesthetic:** Mr. Robot terminals, Watch Dogs interfaces
- **Desktop metaphor:** Early Linux window managers (functional, no chrome)

### The Camera Feeds
- **Security cameras:** Grainy, fixed angle, timestamp overlay
- **Mars rovers:** Lo-fi, compressed, delayed, precious
- **Deep sea ROV:** Dark, spotlight-lit, mysterious
- **ISS feeds:** Real but mundane — space is routine until it isn't

## OS Visual Language

### Typography
- **Primary:** Monospace (JetBrains Mono, IBM Plex Mono, Fira Code)
- **Secondary:** Clean sans-serif for headings (Inter, IBM Plex Sans)
- **Data:** Tabular figures, tight kerning
- **Size:** Small by default — information density matters

### Colour Palette

**Base (Dark Theme)**
```
Background:     #0a0e14  (near black, slight blue)
Surface:        #131820  (panel backgrounds)
Border:         #1e2530  (subtle dividers)
Text Primary:   #c5cdd8  (off-white, easy on eyes)
Text Secondary: #5c6773  (muted, labels)
```

**Accent Colours (System Status)**
```
Nominal:    #7fd962  (green — systems normal)
Warning:    #e6b450  (amber — attention needed)
Critical:   #f07178  (red — immediate action)
Info:       #39bae6  (blue — informational)
Comms:      #c79bf2  (purple — messages/social)
```

**Camera Feeds**
```
Camera overlay:  #00ff41 20% opacity  (green scanline tint)
Timestamp:       #00ff41  (classic CCTV green)
Static:          White noise pattern
Night vision:    Green monochrome
Thermal:         Blue → Yellow → Red gradient
```

### Panel Design
- Thin title bars with app name and status indicators
- No decorative elements — every pixel conveys information
- Subtle borders, no drop shadows (flat, functional)
- Scrollable content areas with minimal scrollbar
- Tab groups for related panels
- Blinking indicators for alerts (not animated — just blink)

### Icons
- Minimal, geometric, monoline
- Consistent stroke weight
- No colour in icons (colour is reserved for status)
- Small — 14-16px in most contexts

## Camera Feed Aesthetics

### Internal Cameras
- **Resolution:** Deliberately low (480p feel, even if rendered higher)
- **Post-processing:** Scanlines, subtle noise, slight vignette
- **Colour:** Slightly desaturated, cool cast
- **Overlay:** Camera ID, timestamp, module name, recording indicator
- **Lighting:** Room lighting — fluorescent, warm in habitation, harsh in engineering
- **Frame rate:** Slightly reduced (15-20fps feel, even if rendering 60)
- **Glitches:** Occasional frame skip, colour aberration near damage

### External Cameras
- **Resolution:** Better than internal (ship invested in external sensors)
- **Post-processing:** Lens flare from stars, subtle bloom
- **Colour:** Deep blacks, high contrast (space)
- **Overlay:** Bearing, distance markers, ship ID on contacts
- **Special:** Docking camera has alignment grid overlay
- **Probe cameras:** Wireframe/scanner aesthetic, data-heavy overlay

### Camera Damage
- Cracked lens effect (radial distortion)
- Colour channel separation
- Increasing static and noise
- Complete blackout (camera destroyed)
- IR fallback mode (if available)

## Ship Schematic View (Engineering)

- **Blueprint style** — dark background, light linework
- **Cross-section** view of ship layout
- Modules colour-coded by type
- Animated indicators for: power flow, atmosphere, damage
- Click a module → details panel opens
- Pulsing highlights for alerts
- Construction progress shown as partial outlines

## Star Charts (Navigation)

- **Dark background** with subtle grid
- Stars as small dots, colour-coded by type
- Known sectors: solid borders, named
- Unknown sectors: dashed borders, "UNCHARTED"
- Current position: pulsing marker
- Route: dotted line with waypoints
- Fuel range: circle overlay
- Nearby contacts: small icons with distance

## Market Terminal

- **Order book:** bid/ask columns, depth chart
- **Price chart:** candlestick or line, multiple timeframes
- **Cargo manifest:** list view with quantities and values
- **Trade history:** timestamped transaction log
- Looks like a Bloomberg terminal, not a game shop

## Audio Design (Critical for Immersion)

### Ambient
- Constant low ship hum (changes with power level)
- Air circulation whisper
- Distant mechanical sounds (robots working)
- Subtle electrical crackle near damaged systems

### Alerts
- Tiered alert sounds (info beep → warning tone → critical klaxon)
- Each system has a distinct alert character
- Comms: soft ping for messages, urgent pulse for distress
- Critical: low, ominous alarm — not annoying, but you CANNOT ignore it

### Camera Audio
- Each camera feed has diegetic audio from that room
- Engine room: mechanical, loud
- Habitation: quiet hum
- Cargo bay: echoing, metallic
- External: silence (space), occasional hull stress creaks
- Damaged areas: sparking, hissing, alarms

### Music
- Minimal to none during normal operations (the ship sounds ARE the soundtrack)
- Subtle ambient synth during exploration (wonder, mystery)
- Tension building during combat/emergencies
- Silence is used deliberately

## Boot Sequence

When you log in, the game doesn't load — **the ship boots up:**

```
> INITIALIZING SHIP OS v4.2.1
> REACTOR ONLINE ............. OK
> LIFE SUPPORT ............... OK  
> NAV COMPUTER ............... OK
> COMM ARRAY ................. OK
> CAMERA SYSTEM .............. 7/8 ONLINE (CAM-04 OFFLINE)
> CARGO MANIFEST ............. LOADED
> CREW STATUS ................ 4 ACTIVE, 1 CHARGING
> HULL INTEGRITY ............. 94%
> FUEL ...................... 67%
> 
> WELCOME BACK, COMMANDER.
> SHIP LOG: 3 NEW ENTRIES SINCE LAST SESSION
> COMMS: 2 UNREAD MESSAGES
> ALERT: MINOR HULL DAMAGE DETECTED (SECTION 4)
>
> [ENTER OS]
```

This IS the loading screen. It's world-building, it's status update, it's immersion.

## Monetisation Visuals

### OS Themes (Premium)
- **Military:** Olive/khaki palette, stencil fonts, NATO-style
- **Corporate:** Clean white, Helvetica, minimal (think Apple in space)
- **Retro:** Amber CRT, phosphor glow, 70s sci-fi
- **Cyberpunk:** Neon accents, glitch effects, kanji subtitles
- **Stealth:** Ultra-minimal, near-black, whisper-quiet alerts

### Camera Filters (Premium)
- Film grain intensity
- Colour grading presets
- Custom overlay graphics
- Artistic filters (oil paint, sketch, noir)

## Open Questions

- [ ] How much 3D in camera feeds vs 2D/pre-rendered?
- [ ] Sound budget — how much audio is feasible for browser?
- [ ] Boot sequence length — atmospheric but can't be annoying on repeat
- [ ] Custom OS themes — how much freedom for player creators?
- [ ] Accessibility — how to make a terminal-based game accessible?
