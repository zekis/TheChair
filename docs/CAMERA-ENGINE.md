# The Chair — Camera Compositing Engine

## The Idea

Camera feeds aren't pre-rendered video. They're not full 3D scenes. They're **composited layers** — backgrounds, characters, objects, effects, overlays — stacked and rendered in real-time into what looks like a CCTV feed.

This means every camera feed is unique, reactive, alive, and often hilarious.

## Examples (Why This Matters)

### Engine Room — Birthday Party During Attack
```
Layer 0: Background — Engine room (static, pre-rendered)
Layer 1: Environment — Fire (animated sprite, spreading)
Layer 2: Environment — Sparking cables (particle effect)
Layer 3: Props — Balloons, streamers, party hats (sprite overlay)
Layer 4: Props — Birthday cake on workbench (static sprite)
Layer 5: Robot — R-003 in pieces on the floor (damaged state)
Layer 6: Robot — R-007 running past (panic animation, party hat)
Layer 7: Robot — R-012 with fire extinguisher (task: firefight)
Layer 8: Effects — Screen shake (hull impact)
Layer 9: Overlay — Camera ID, timestamp, "REC" indicator
Layer 10: Post-process — Scanlines, noise, colour shift
```

### Station Docking — Shady Alien Merchant
```
Layer 0: Background — Cluttered storeroom (pre-rendered)
Layer 1: Props — Stacked crates with "NOT STOLEN" labels
Layer 2: Props — Suspicious items half-covered by tarps
Layer 3: Character — Alien merchant (animated, gold chain, gesturing)
Layer 4: Props — Price tags (dynamic text, "BEST PRICE NO HAGGLE")
Layer 5: Environment — Flickering fluorescent light
Layer 6: Overlay — Comms subtitles (alien speech → translated text)
Layer 7: Post-process — Worse quality than your own cameras (their CCTV is cheap)
```

### Orbital View — Busy Planet
```
Layer 0: Background — Planet with rings (parallax layers)
Layer 1: Far traffic — Tiny ships moving in lanes (sprite paths)
Layer 2: Mid traffic — Larger ships, some queuing (animated)
Layer 3: Near traffic — Ship cutting across frame (event-driven)
Layer 4: Signs — Floating billboards ("HALF PRICE SNORGBOTS", "DOCKING QUEUE: 47 MIN")
Layer 5: Debris — Space junk drifting (slow parallax)
Layer 6: Effects — Engine flares on departing ships
Layer 7: Overlay — Distance markers, ship IDs, bearing
Layer 8: Post-process — Lens flare from star, slight bloom
```

### Corridor — Night Shift
```
Layer 0: Background — Dim corridor, emergency lighting
Layer 1: Lighting — Pools of light, shadows (overlay multiply)
Layer 2: Robot — R-007 rolling slowly, low power (dim status LED)
Layer 3: Environment — Steam from a vent (animated loop)
Layer 4: Detail — Crew notice board (has actual readable content)
Layer 5: Detail — Graffiti on wall ("R-003 WAS HERE")
Layer 6: Post-process — Higher noise (low light = worse camera quality)
```

## Architecture

### Layer Types

| Type | Description | Rendering | Examples |
|------|-------------|-----------|----------|
| **Background** | Static room/location | Pre-rendered image or parallax layers | Engine room, corridor, bridge |
| **Environment** | Ambient conditions | Animated sprites/shaders | Fire, smoke, steam, lighting changes |
| **Props** | Objects in the scene | Static or animated sprites | Crates, tools, decorations, signs |
| **Characters** | Robots, NPCs, creatures | Animated sprite sheets or spine2D | Your robots, alien merchants, pests |
| **Effects** | Visual effects | Particle systems, shaders | Sparks, explosions, energy fields |
| **Overlay** | HUD/camera chrome | DOM or canvas overlay | Timestamp, camera ID, status |
| **Post-process** | Full-frame effects | WebGL shaders | Scanlines, noise, colour, distortion |

### Composition Pipeline

```
Scene State (from server)
    │
    ▼
┌─────────────────┐
│  Scene Builder   │  ← Reads room state, decides what layers to show
│  (game logic)    │
└────────┬────────┘
         │ Layer list + params
         ▼
┌─────────────────┐
│  Compositor      │  ← Stacks layers onto a canvas
│  (renderer)      │  ← Handles z-order, blending, animation
└────────┬────────┘
         │ Raw frame
         ▼
┌─────────────────┐
│  Post-Process    │  ← Scanlines, noise, colour grading
│  (shaders)       │  ← Camera damage effects
└────────┬────────┘
         │ Final frame
         ▼
┌─────────────────┐
│  Camera Panel    │  ← DOM wrapper with timestamp, controls
│  (UI component)  │  ← Audio mix from scene layers
└─────────────────┘
```

### Scene State → Visual

The server tells the client:
```json
{
  "camera": "engine-room-01",
  "room": {
    "type": "engine-room",
    "condition": "damaged",
    "power": 0.6,
    "atmosphere": "smoky",
    "temperature": "hot"
  },
  "entities": [
    {"id": "R-003", "state": "destroyed", "position": [340, 280]},
    {"id": "R-007", "state": "panicking", "position": [120, 200], "props": ["party-hat"]},
    {"id": "R-012", "state": "firefighting", "position": [280, 220]}
  ],
  "props": [
    {"type": "balloons", "position": [200, 60]},
    {"type": "birthday-cake", "position": [380, 250]},
    {"type": "fire", "position": [300, 180], "intensity": 0.7}
  ],
  "events": ["hull-impact"],
  "camera_condition": "nominal"
}
```

The client compositor turns this into a layered frame. The server doesn't know or care about rendering — it just describes the scene.

## Art Pipeline

### Backgrounds
- Pre-rendered 2D illustrations (high quality, since they're static)
- Multiple variants per room type (clean, damaged, on fire, dark, decorated)
- OR: base background + overlay system (damage as a layer, not a variant)
- Parallax layers for depth (foreground elements move slightly on camera pan)

### Characters / Robots
- **Spine2D or DragonBones** — skeletal animation (smooth, small file size)
- Multiple animation states: idle, walking, working, panicking, celebrating, damaged
- Attachment system for props: hats, tools, damage effects
- Robot types have distinct silhouettes (readable even on grainy feed)
- Scale: 64-128px sprites at camera resolution

### Props
- Static sprites with optional simple animation (flickering sign, swaying balloons)
- Text props render dynamic content (signs, labels, price tags)
- Procedural placement within defined zones per room
- Some props are permanent (workbench), some are event-driven (birthday cake)

### Effects
- Particle systems for: fire, smoke, sparks, steam, explosions
- Shader effects for: energy fields, holographic displays, lighting changes
- Kept lightweight — multiple cameras may be compositing simultaneously

### Post-Processing Pipeline
Camera quality is NOT fixed at "grainy CCTV." Starter ship cameras are decent. Quality is a progression system — see [PROCEDURAL.md](PROCEDURAL.md) for camera tech levels.

```
Raw composite
    │
    ├─ Resolution scaling (based on camera tech level)
    ├─ Colour grading (per camera type: standard, night vision, thermal)
    ├─ Noise layer (intensity based on camera level + lighting conditions)
    ├─ Scanline overlay (subtle, reduced at higher tech levels)
    ├─ Vignette (darkened corners)
    ├─ Chromatic aberration (increases with camera damage)
    ├─ Glitch frames (damage-related, not constant)
    └─ Enhancement overlays (higher tech: motion tracking, target ID, thermal)
```

## Personality System

This is where the magic lives. The compositor doesn't just show game state — it shows **life**.

### Ambient Behaviours (Not Tied to Tasks)
Robots and NPCs do things that aren't gameplay-relevant but make the world feel alive:

- Robot stops at a viewport, pauses, then continues
- Two robots appear to "talk" (facing each other, blinking status LEDs)
- Robot arranges objects on a shelf (Collector quirk)
- Robot takes the long way around (Wanderer quirk)
- Robot taps a console rhythmically (idle behaviour)
- Alien merchant polishes his gold chain between customers

### Environmental Storytelling
What you see on cameras tells a story:

- **Graffiti evolves** — robots leave marks over time (serial numbers, tallies)
- **Notice boards update** — "Days since last accident: 3" → "Days since last accident: 0"
- **Wear and tear** — rooms look more used over time (scuff marks, patched panels)
- **Crew culture** — if morale is high, decorations appear. Low morale: vandalism, mess
- **Seasons/events** — the game world has holidays, decorations change

### Humour
The game should be funny without trying too hard:

- "NOT STOLEN" labels are never explained
- Alien merchant's prices are absurd but the UI lets you buy anyway
- Floating billboards in space have typos
- Robots celebrate birthdays (they don't have birthdays — who started this?)
- A robot wearing a party hat during a crisis is inherently funny because nobody scripted it
- Loading bay camera occasionally shows something alive in a crate. Just for a frame.

## Technical Prototype

### Goal
Prove the compositor works. Render a single camera feed with:
1. Static background (engine room)
2. 2-3 animated robots (different states)
3. Some props (dynamic)
4. Post-processing pipeline (scanlines, noise, timestamp overlay)

### Stack
- **Canvas:** HTML5 Canvas 2D (not WebGL — simpler, sufficient for 2D compositing)
- **Animation:** requestAnimationFrame loop
- **Sprites:** PNG sprite sheets (or Spine2D runtime for smooth animation)
- **Post-process:** Canvas filters + custom pixel manipulation (or small WebGL pass)
- **Audio:** Web Audio API (ambient per-room sound)

### Prototype Scope
```
[ ] Static engine room background (one illustration)
[ ] 3 robot sprites with idle + walk animations
[ ] Fire effect (animated sprite or particle)
[ ] Props: crate, tool rack, something funny
[ ] Post-process: scanlines, noise, colour grading
[ ] Overlay: camera ID, timestamp, REC indicator
[ ] Camera panel wrapper (draggable, resizable)
[ ] Scene state JSON → rendered frame pipeline
[ ] Bonus: camera damage mode (static, distortion)
```

### File Structure
```
prototype/
├── index.html
├── src/
│   ├── compositor.js      — Layer stacking engine
│   ├── scene-builder.js   — State → layer list
│   ├── post-process.js    — Scanlines, noise, grading
│   ├── camera-panel.js    — UI wrapper component
│   └── audio-mixer.js     — Per-camera audio
├── assets/
│   ├── backgrounds/       — Room illustrations
│   ├── robots/            — Sprite sheets
│   ├── props/             — Object sprites
│   ├── effects/           — Particle/effect sprites
│   └── audio/             — Ambient loops
└── scenes/
    └── engine-room.json   — Test scene definition
```

## Performance Budget

- Target: 4 camera feeds open simultaneously
- Each feed: 320×240 internal resolution (upscaled with filtering)
- 30fps composite (post-processed to look like 15-20fps)
- Total CPU: < 20% on mid-range laptop
- Memory: < 100MB for all loaded assets
- Canvas 2D should handle this easily

## Open Questions

- [ ] Canvas 2D vs WebGL for compositing — 2D simpler, WebGL more flexible for effects
- [ ] Spine2D vs sprite sheets — Spine is smoother, sprites are simpler to produce
- [ ] Asset art style — pixel art? Vector? Illustrated? Semi-realistic?
- [ ] How many unique backgrounds needed for MVP?
- [ ] Procedural background generation — possible? Rooms from modular tiles?
- [ ] Audio budget — how many simultaneous audio layers per camera?
- [ ] User-generated props/signs — let players customise their rooms?
