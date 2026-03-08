# The Chair — Procedural World & Story Engine

## Philosophy

The universe is absurd. Not random — *absurd*. There's a difference.

Random is: "Quest: Kill 10 rats."
Absurd is: "Distress signal from a farming station. Their space sheep are being attacked by space wolves. The farmer is furious. He's also an octopus. He's wearing a cowboy hat. He wants you to round them up. You're in a spaceship."

The game knows RPG tropes and mocks them. It generates scenarios that are mechanically valid but tonally ridiculous. The universe has an internal logic — it just happens to be a universe where space sheep exist and someone thought farming them was a good idea.

**Guiding principles:**
1. **Ludicrous but consistent** — The absurd things have supply chains, economics, and consequences
2. **Procedural, not scripted** — No hand-written quests. The engine creates scenarios from components
3. **Self-aware** — The game knows it's being ridiculous. NPCs don't.
4. **AI-generated layers** — Visual assets created by AI, composited by the engine
5. **Every scenario is mechanically real** — If space sheep exist, they're in the economy. Someone buys space wool.

## Story Engine

### How Scenarios Generate

```
SEED                    TEMPLATE               FLAVOUR                 SCENARIO
────                    ────────               ───────                 ────────
Sector conditions   →   Scenario type      →   Absurdity layer    →   Full event
(resources, factions,   (distress, trade,      (creature, culture,    (characters,
 danger level,           discovery, conflict)    aesthetic, twist)      dialogue,
 nearby entities)                                                       rewards)
```

### Scenario Templates

| Template | Structure | Example |
|----------|-----------|---------|
| **Distress** | Someone needs help. Urgency. Reward. | Space sheep farmer under attack |
| **Trade** | Someone wants to buy/sell something unusual | Alien needs 400 rubber ducks. Don't ask why. |
| **Discovery** | You found something weird | Derelict ship full of perfectly preserved sandwiches |
| **Conflict** | Two parties disagree. Pick a side or walk away | Mining union vs management. Management are hamsters. |
| **Escort** | Get someone/something from A to B safely | Transport a diplomat. He won't stop singing. |
| **Mystery** | Something doesn't add up. Investigate. | Station reports ghost sightings. It's a projector malfunction. Or IS it. |
| **Heist** | Someone wants something stolen. Morally grey. | Steal back art that was "legally acquired" by a space lawyer |
| **Festival** | Local event. Opportunities and chaos. | Annual Snorgbot Racing Championship. Your engineer enters a robot. |

### Component Library

The engine assembles scenarios from tagged components:

**Creatures**
- Space sheep, space wolves, void chickens, nebula jellyfish
- Crystal spiders, cargo beetles, hull barnacles
- Emotional support asteroid worms

**Characters (NPC archetypes)**
- The suspiciously helpful merchant ("NOT STOLEN")
- The bureaucrat who needs forms filled in triplicate. In space.
- The retired pirate running a legitimate bakery (badly)
- The scientist studying something no one cares about with extreme passion
- The alien who learned human culture from intercepted TV signals (1980s sitcoms)

**Locations**
- Stations that are clearly just someone's house with a docking port
- "Luxury" resorts on asteroids (luxury is relative)
- Black markets in hollowed-out comets
- University research stations (underfunded, desperate)
- Corporate headquarters (over-funded, incompetent)

**Items**
- Snorgbots (half always break — it's a known issue, still sold)
- Artisanal hand-crafted plasma coils (functionally identical to regular ones)
- Counterfeit ship licenses (obvious fakes, somehow pass inspection)
- Ancient alien artefacts (usually a doorstop)
- Space wool (valuable, ethically complicated)

**Twists**
- The villain is sympathetic
- The reward is cursed (not literally — just inconvenient)
- The quest giver is lying (poorly)
- The problem solves itself while you're en route
- It was a misunderstanding (cultural/linguistic)
- The real problem is much weirder than reported

### LLM-Powered Generation

The story engine uses an LLM to:

1. **Generate scenario briefs** — Given sector state + template + components, write a scenario
2. **Generate dialogue** — NPC conversations, comms hails, distress signals
3. **Generate descriptions** — Scanner readouts, cargo manifests, news bulletins
4. **Generate consequences** — What happens after you complete/fail/ignore the scenario

**Prompt structure:**
```
You are a scenario writer for a space game that mocks RPG tropes.
The tone is Douglas Adams meets Firefly.

Sector state: [resource-poor frontier, two competing factions]
Template: distress signal
Required components: [creature: space sheep, character: farmer, twist: not what it seems]
Economy impact: [must connect to existing trade goods]

Generate:
- Distress signal text (what appears on comms)
- Scenario brief (what's actually happening)
- NPC dialogue (3-5 exchanges)
- Possible outcomes (3 paths)
- Economic consequence (what changes in the sector)
```

**Guardrails:**
- Generated content is validated against game rules (can't promise impossible rewards)
- Tone filter ensures consistency (absurd but not offensive)
- Economic impacts are bounded (can't crash the whole market from one quest)
- Generated text is cached and reusable (same scenario type, different flavour)

## AI-Generated Visual Assets

### The Pipeline

Instead of hand-drawing every background, prop, and character — generate them.

```
Game State / Scenario
        │
        ▼
┌────────────────┐
│  Asset Prompt   │  ← Describe what's needed (style, content, constraints)
│  Builder        │
└────────┬───────┘
         │
         ▼
┌────────────────┐
│  Image Gen AI   │  ← Stable Diffusion / DALL-E / Midjourney API
│  (batch/cached) │
└────────┬───────┘
         │ Raw images
         ▼
┌────────────────┐
│  Post-Process   │  ← Resize, remove background, palette match
│  & Prep         │  ← Convert to sprite sheet if animated
└────────┬───────┘
         │ Game-ready layers
         ▼
┌────────────────┐
│  Asset Cache    │  ← Stored, tagged, reusable
│  (CDN)          │
└────────────────┘
```

### What Gets Generated

| Asset Type | Generation Approach | Caching |
|-----------|-------------------|---------|
| **Room backgrounds** | AI-generated illustration, specific style prompt | Per room type + condition |
| **NPC characters** | AI-generated character art, consistent style | Per species/archetype |
| **Props** | AI-generated objects, transparent background | Per item type |
| **Station exteriors** | AI-generated or composited from modules | Per station config |
| **Planet/space views** | AI-generated vistas | Per planet type |
| **Signs/billboards** | Template + dynamic text rendering | Generated on demand |
| **Creatures** | AI-generated creature art | Per species |

### Style Consistency

The hardest problem. Solutions:

1. **Fine-tuned model** — Train a LoRA/style adapter on a curated set of reference art
2. **Strict style prompts** — Detailed negative prompts, consistent style keywords
3. **Post-processing** — Run all generated art through a palette normaliser and style filter
4. **Human curation** — AI generates options, best ones are approved and cached
5. **Hybrid** — AI generates base, artist touches up (scales to "artist reviews 50 assets vs draws 50 assets")

### Style Prompt Template
```
[Subject description], digital illustration, clean lines, 
slightly stylised, warm lighting, space station interior aesthetic,
muted colour palette with accent colours, 
consistent with [game name] art style,
no photorealism, no anime, no pixel art,
suitable for 2D game background layer,
[specific details]
--no text, watermark, signature
```

### Animated Assets
For robots and NPCs that need animation:

1. **Generate key poses** with AI (idle, walk, work, panic)
2. **Interpolate** frames programmatically or with video gen AI
3. **Rig with Spine2D** — Generate base art, rig bones manually (one-time per type)
4. **Sprite sheet** — Traditional frame-by-frame from AI-generated poses

Option 3 (Spine2D rigging on AI art) is probably the sweet spot — generate the look, rig the movement.

## Camera Quality Progression

### Starter Ship Cameras
- Functional. Clear enough to see what's happening.
- Slight noise in low light
- Standard colour
- Fixed position, limited pan

### Upgradeable Camera Tech

| Level | Name | Visual Quality | Features |
|-------|------|---------------|----------|
| 1 | **Basic** | Standard definition, some noise | Fixed angle, basic zoom |
| 2 | **Enhanced** | Cleaner image, better low-light | Pan control, wider angle |
| 3 | **Advanced** | HD quality, minimal noise | Night vision mode, motion tracking |
| 4 | **Military** | Crystal clear, real-time enhancement | Thermal overlay, zoom enhance, target tracking |
| 5 | **Experimental** | Alien tech / prototype | Predictive overlay, through-wall scan, time scrubbing |

### How It Affects Gameplay
- Better cameras = more information = better decisions
- Low-quality cameras create tension (what WAS that in corridor 3?)
- Camera upgrades feel meaningful because you LIVE in these feeds
- Military-grade cameras are expensive — worth it for security-critical rooms
- Different rooms can have different camera levels (prioritise where it matters)

### Visual Implementation
Camera quality is just post-processing intensity:
- Level 1: moderate noise + scanlines + slight colour shift
- Level 5: clean image, overlays are informational rather than degradation
- Progression feels like your ship is getting better tech (because it is)

## Procedural Galaxy

### Sector Generation
```
Galaxy Seed
    │
    ├─ Sector grid (hex or voronoi)
    ├─ Star types (determines resources, lighting, mood)
    ├─ Planet distribution (rocky, gas, ice, habitable)
    ├─ Resource deposits (mining opportunities)
    ├─ Faction territories (who controls what)
    ├─ Danger level (pirates, anomalies, environmental hazards)
    ├─ Trade routes (connect economic hubs)
    └─ Points of interest (stations, derelicts, anomalies)
```

### Faction Generation
Factions are procedural too:

- **Name:** Generated (The Unified Snorgbot Cooperative)
- **Species:** From creature library or generated
- **Culture:** Traits that affect trade, diplomacy, scenarios
- **Economy:** What they produce, what they need
- **Personality:** Aggressive? Friendly? Bureaucratic? Paranoid?
- **Aesthetic:** Affects their station art, NPC appearance, comms style

### Living World
The world changes without player input:

- Factions expand and contract
- Trade routes shift based on supply/demand
- New stations appear, old ones are abandoned
- Wars break out, treaties form
- News bulletins report events (procedurally generated news)
- Prices respond to world events
- Rumours spread (some true, some not)

## The News Feed

A comms channel that broadcasts procedural news:

```
> GALACTIC STANDARD NEWS — CYCLE 4,847

> SNORGBOT RECALL: Manufacturer BlipCorp has issued a voluntary 
> recall of all Series 7 Snorgbots after reports of "spontaneous 
> disassembly." BlipCorp insists this is a feature.

> SPACE SHEEP PRICES SURGE: Following wolf attacks in Sector 12, 
> space wool futures have risen 340%. Farmers association demands 
> military escort for shepherding vessels.

> MISSING: Research vessel "Definitely Not Suspicious" has not 
> reported in 72 hours. Last known heading: the big scary nebula 
> everyone says not to go into. A search is not being organised.

> SPORTS: Annual Zero-G Wrestling Championship postponed after 
> all participants floated away. Organisers blame "inadequate 
> venue tethering." Critics blame "holding it in space."
```

## Content Rating

### Tone Boundaries
- **Yes:** Absurd, satirical, self-aware, dark humour, innuendo
- **No:** Graphic violence, slurs, real-world politics, cruelty
- **Target:** Teen+ (think Hitchhiker's Guide, not South Park)
- Douglas Adams, Terry Pratchett, Firefly — that tonal neighbourhood

### AI Content Filters
- Generated content passes through tone validation
- Offensive content filtered before it reaches players
- Player reports for edge cases
- Curated "seed" content establishes tone for AI to match

## Open Questions

- [ ] LLM provider — local model vs API? Latency and cost implications
- [ ] How much content is pre-generated vs real-time? (Cache vs compute trade-off)
- [ ] Player-generated scenarios — can players create and share?
- [ ] AI art model — Stable Diffusion (self-hosted) vs API service?
- [ ] How to handle AI art consistency across thousands of assets?
- [ ] Creature ecosystem — do space sheep breed? Migrate? Evolve?
- [ ] News feed — player actions appear in news? (Privacy implications)
- [ ] Moderation — how to keep generated content appropriate at scale?
