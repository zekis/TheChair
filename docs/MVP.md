# The Chair — MVP Definition

## Guiding Principle

Build a vertical slice. Thin but complete. Every system exists in basic form, everything is data-driven, nothing is hard-coded. We scale by adding content to config files, not rewriting code.

**The MVP is a proof of feeling.** Does it feel like you're operating a ship? If yes, we build out. If no, we iterate.

## Art Style

**Cartoon. Think Minions.**

- Rounded, friendly, expressive
- Bold outlines, clean shapes
- Bright colours with moody lighting (cartoon style doesn't mean cartoon lighting)
- Robots are cute but functional — big eyes, stubby limbs, tool attachments
- Environments are detailed but stylised — no photorealism, no pixel art
- Props are exaggerated (oversized buttons, chunky cables, comically large wrenches)
- Humour lives in the art as much as the writing
- AI-generated assets fine-tuned to this style (LoRA on cartoon/Minions aesthetic)

**Why this works:**
- Universally appealing (not niche like pixel art or grimdark)
- Scales down to mobile beautifully
- Makes the absurd tone visual (space sheep LOOK funny)
- Robot crew are instantly loveable
- Damage and danger still reads clearly (fire on cartoon = still urgent)
- AI image gen produces consistent cartoon style more easily than realistic

## Screen & Input

### Resolution
- **Responsive canvas** — adapts to any screen size
- No fixed native resolution — the layout system scales
- Minimum viable: 1024×600 (small laptop/tablet landscape)
- Optimal: 1920×1080
- Ultra-wide: fills gracefully (more panels visible)
- Mobile portrait: simplified single-panel mode (stretch goal)

### Input
- **No text entry.** Everything is:
  - Buttons (actions, toggles, confirmations)
  - Sliders (power levels, throttle, priority)
  - Drag & drop (components, robot assignments, cargo, module placement)
  - Click/tap on interactive elements
  - Scroll (lists, logs, manifests)
  - Pan/zoom (maps, schematics)
- Touch-friendly by default (big hit targets, no hover-dependent UI)
- Keyboard shortcuts as progressive enhancement (power users, not required)
- No command line (removed from design — everything is visual)

### Why No Text Entry
- Touch devices are primary consideration
- Buttons/sliders are more immersive (you're pressing ship controls, not typing)
- Eliminates text input on canvas problem entirely
- Comms with other players: pre-built phrases + emotes (or external voice chat)
- Searching/filtering: category buttons and toggles, not search bars

## The Vertical Slice

### One Ship
- **Class:** Shuttle (starter ship)
- **Modules:** 5-6 basic rooms
  - Bridge (captain's view, status overview)
  - Engine Room (reactor, power management)
  - Cargo Bay (inventory, loading/unloading)
  - Crew Bay (robot charging, status)
  - Corridor (connects rooms, traffic)
  - Scanner Room (basic scanning — stretch)

### Basic Components
All data-driven from config:

```yaml
# Example: components.yaml
reactor_basic:
  name: "RX-100 Basic Reactor"
  type: reactor
  output_kw: 800
  fuel_type: deuterium
  fuel_rate: 0.5  # units/hour
  heat_output: 400  # kW thermal
  wear_rate: 0.001  # per hour
  cost: 5000
  weight: 2000
  manufacturer: "BlipCorp"

breaker_500:
  name: "CB-500 Circuit Breaker"
  type: breaker
  rating_kw: 500
  trip_threshold: 1.1  # trips at 110% rated
  wear_rate: 0.0005
  cost: 200
  weight: 15
```

### Basic Robots (3 types for MVP)
```yaml
robot_worker:
  name: "W-Series Worker"
  type: worker
  tasks: [cargo, construction, general]
  power_capacity: 100
  power_drain: 2.5  # per hour active
  speed: 1.0
  sprite_sheet: "robots/worker"

robot_engineer:
  name: "E-Series Engineer"
  type: engineer
  tasks: [repair, maintenance, power_routing]
  power_capacity: 80
  power_drain: 3.0
  speed: 0.8
  sprite_sheet: "robots/engineer"

robot_pilot:
  name: "P-Series Pilot"
  type: pilot
  tasks: [navigation, docking]
  power_capacity: 60
  power_drain: 1.5
  speed: 1.2
  sprite_sheet: "robots/pilot"
```

### Basic Compositing
- 1 room background (engine room — most visually interesting)
- 3 robot sprites (idle + walk + work animations)
- Fire/smoke effect
- Prop sprites (crates, tools, panels)
- Post-processing pipeline (adjustable quality level)
- Camera overlay (ID, timestamp, status)

### Simple Systems
All simulation driven by config, not code:

**Power System (simplified for MVP)**
- Reactor generates kW
- Modules consume kW
- Total generation vs total consumption
- If consumption > generation → load shedding by priority
- Components degrade (efficiency drops over time)
- Damage reduces output

**Navigation (simplified)**
- 2D sector map (not full orbital mechanics yet)
- Plot course between points
- Travel takes real time (compressed)
- Fuel consumed per distance

**Damage (simplified)**
- Components have HP
- Damage reduces HP → performance degrades
- At 0 HP → component offline
- Robots can repair (takes time, needs spare parts)

## Data-Driven Everything

### The Rule: If It's In Code, It's Wrong

Every game object, every component stat, every room layout, every robot type, every scenario — lives in config files. The engine reads config. Adding a new reactor type = adding a YAML entry, not writing code.

### Config Structure
```
config/
├── components/
│   ├── reactors.yaml
│   ├── breakers.yaml
│   ├── engines.yaml
│   ├── weapons.yaml
│   └── ...
├── robots/
│   ├── types.yaml
│   ├── quirks.yaml
│   └── animations.yaml
├── rooms/
│   ├── engine-room.yaml
│   ├── bridge.yaml
│   ├── cargo-bay.yaml
│   └── ...
├── ships/
│   ├── shuttle.yaml        # Module layout, default loadout
│   ├── corvette.yaml
│   └── ...
├── scenarios/
│   ├── templates.yaml
│   ├── creatures.yaml
│   ├── characters.yaml
│   └── twists.yaml
├── economy/
│   ├── resources.yaml
│   ├── trade-goods.yaml
│   └── pricing.yaml
├── camera/
│   ├── post-processing.yaml  # Quality levels, effect params
│   └── overlays.yaml
└── ui/
    ├── panels.yaml           # Panel layouts, contents
    ├── themes.yaml           # Visual themes
    └── controls.yaml         # Button/slider definitions
```

### Room Definition Example
```yaml
engine_room:
  name: "Engine Room"
  size: [640, 480]
  background: "backgrounds/engine-room"
  camera_position: [320, 200]
  camera_fov: 90

  slots:
    - id: reactor
      type: reactor
      position: [400, 300]
      required: true
    - id: converter
      type: converter
      position: [280, 320]
      required: true
    - id: coolant_pump
      type: pump
      position: [350, 350]
      required: false

  spawn_points:
    - [100, 400]  # Robot entry/exit
    - [500, 400]

  prop_zones:
    - area: [0, 350, 200, 480]
      props: [toolbox, cable_spool, warning_sign]
    - area: [450, 100, 640, 300]
      props: [monitor_bank, clipboard, coffee_mug]

  ambient_audio: "audio/engine-hum"
  lighting: "warm-industrial"
```

### Panel Definition Example
```yaml
power_panel:
  name: "Power Management"
  icon: "icons/power"
  min_size: [300, 200]
  default_size: [400, 350]
  role_access: [captain, engineer]

  sections:
    - type: gauge
      label: "Reactor Output"
      source: "ship.reactor.output_kw"
      max_source: "ship.reactor.max_kw"
      unit: "kW"
      warn_below: 0.3
      critical_below: 0.1

    - type: bar_list
      label: "Power Buses"
      source: "ship.power.buses"
      fields:
        - name: "name"
        - name: "load_kw"
          format: "{} kW"
        - name: "status"
          type: status_light

    - type: slider
      label: "Reactor Output"
      source: "ship.reactor.target_percent"
      min: 0.1
      max: 1.1  # 110% overdrive
      step: 0.05
      warn_above: 1.0
      action: "set_reactor_output"

    - type: button_group
      buttons:
        - label: "SCRAM"
          action: "reactor_scram"
          style: critical
          confirm: true
        - label: "Auto Load Shed"
          action: "toggle_auto_shed"
          style: toggle
```

## Prototype Milestones

### M1: Canvas & Camera (Week 1-2)
- [ ] PixiJS canvas, full-screen, responsive
- [ ] One camera feed panel (engine room background + robots)
- [ ] Post-processing pipeline (scanlines, noise — configurable)
- [ ] Camera overlay (timestamp, ID)
- [ ] Robot sprites moving around (basic pathfinding)
- **Deliverable:** A camera feed that looks and feels right

### M2: Panels & Interaction (Week 3-4)
- [ ] Panel system (draggable, resizable containers)
- [ ] Power panel (gauges, bars, sliders, buttons)
- [ ] Crew panel (robot status list, assignment drag-drop)
- [ ] Basic ship state driving the UI (reactive data binding)
- **Deliverable:** Interactive panels showing live ship state

### M3: Simulation (Week 5-6)
- [ ] Power system simulation (generation, distribution, consumption)
- [ ] Component degradation (wear over time)
- [ ] Damage model (reduce component HP, see effects)
- [ ] Robot task system (assign to repair, see them move on camera)
- **Deliverable:** A living ship — power flows, things break, robots fix them

### M4: Navigation & World (Week 7-8)
- [ ] 2D sector map panel
- [ ] Course plotting (click destination, see route)
- [ ] Travel simulation (fuel consumption, time)
- [ ] External camera (space view, changes with location)
- **Deliverable:** You can fly your ship somewhere

### M5: Integration & Polish (Week 9-10)
- [ ] Boot sequence
- [ ] Multiple camera feeds
- [ ] Alert system (notifications, priority)
- [ ] Audio (ambient, alerts, camera audio)
- [ ] One procedural scenario (encounter at destination)
- **Deliverable:** The vertical slice. The feeling test.

## Success Criteria

After M5, show it to someone. Ask one question:

**"Does this feel like you're operating a ship?"**

If yes → build out content (more rooms, components, scenarios, multiplayer)
If no → iterate on the feel before adding features

## Open Questions

- [ ] Lore — Zeke thinking on this, will define later
- [ ] Comms without text — pre-built phrases? Emotes? Voice only?
- [ ] Mobile layout — when do we tackle this?
- [ ] Multiplayer MVP — does the vertical slice need multi-seat?
- [ ] Audio scope — how much for the prototype?
