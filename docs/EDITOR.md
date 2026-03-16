# The Chair — Composite Animation Editor

## What This Is

A development tool for building, previewing, and iterating on composite camera animations. It reads scene definition files (YAML), renders them through the same compositing pipeline the game will use, and lets you edit scenes visually. An AI image generation plugin (DALL-E) lets you generate layer assets inline — describe what you want, generate it, drop it into a layer.

This is the first thing we build. The editor produces the content; the game engine consumes it.

## How It Relates to the Game

```
┌─────────────────────┐          ┌──────────────────┐
│   EDITOR (this)     │          │   GAME ENGINE     │
│                     │  YAML +  │   (later)         │
│  Build scenes       │──assets──▶  Load scenes      │
│  Preview composites │          │  Drive from state  │
│  Generate art       │          │  Render live       │
└─────────────────────┘          └──────────────────┘
```

The editor is standalone — no game server needed. You author scenes, preview them, export YAML + assets. Later, the game engine reads the same format but drives layer visibility/animation from live server state.

## Editor Layout

```
┌──────────────────────────────────────────────────────────┐
│  Toolbar: [New] [Open] [Save] [Export] [Undo] [Redo]     │
├────────────┬─────────────────────────────┬───────────────┤
│            │                             │               │
│  LAYERS    │       CANVAS PREVIEW        │  PROPERTIES   │
│  PANEL     │                             │  PANEL        │
│            │   (live composite render)   │               │
│  [+] Add   │                             │  Selected     │
│  layer     │   ┌─────────────────────┐   │  layer props: │
│            │   │                     │   │  - position   │
│  ☑ Overlay │   │  Engine Room Feed   │   │  - scale      │
│  ☑ Effects │   │  with robots and    │   │  - opacity    │
│  ☑ Robot 3 │   │  fire and overlays  │   │  - blend mode │
│  ☑ Robot 1 │   │                     │   │  - animation  │
│  ☑ Props   │   └─────────────────────┘   │               │
│  ☑ Env     │                             │               │
│  ☑ BG      │                             │               │
│            ├─────────────────────────────┤  AI GENERATE  │
│            │       TIMELINE             │  PANEL        │
│            │  ──●────●──────●───▶       │               │
│            │  0s    2s      5s    10s   │  [prompt]     │
│            │  keyframes for selected    │  [generate]   │
│            │  layer                     │  [apply]      │
├────────────┴─────────────────────────────┴───────────────┤
│  Status: Scene loaded | 12 layers | 30fps | 320×240      │
└──────────────────────────────────────────────────────────┘
```

## Scene Definition Format (YAML)

A scene file defines everything needed to render one camera feed composite.

```yaml
# scenes/engine-room-fire.yaml
scene:
  id: engine-room-fire
  name: "Engine Room — Fire Emergency"
  canvas:
    width: 640
    height: 480
    fps: 30

layers:
  - id: bg
    type: background
    src: backgrounds/engine-room.png
    position: [0, 0]

  - id: env-fire
    type: environment
    src: effects/fire-sprite.png
    position: [300, 180]
    spritesheet:
      frame_width: 128
      frame_height: 128
      frame_count: 8
      fps: 12
      loop: true
    opacity: 0.8
    blend: additive

  - id: prop-crate
    type: prop
    src: props/crate.png
    position: [450, 320]
    scale: [1.0, 1.0]

  - id: robot-007
    type: character
    src: robots/worker-panic.png
    position: [120, 280]
    spritesheet:
      frame_width: 64
      frame_height: 64
      frame_count: 6
      fps: 8
      loop: true
    animation:
      - keyframe: 0
        position: [120, 280]
      - keyframe: 3000
        position: [400, 280]
        easing: ease-in-out
      - keyframe: 5000
        position: [500, 280]
        easing: ease-out

  - id: robot-012
    type: character
    src: robots/engineer-extinguish.png
    position: [280, 260]
    spritesheet:
      frame_width: 64
      frame_height: 64
      frame_count: 4
      fps: 6
      loop: true

  - id: overlay
    type: overlay
    template: camera-hud
    data:
      camera_id: "ENG-CAM-01"
      status: "REC"

post_processing:
  scanlines:
    enabled: true
    intensity: 0.3
    gap: 2
  noise:
    enabled: true
    intensity: 0.15
    animated: true
  vignette:
    enabled: true
    intensity: 0.4
  color_grade:
    saturation: 0.8
    brightness: 1.0
    contrast: 1.1
    tint: [1.0, 0.95, 0.85]  # warm shift
  crt:
    enabled: false
    curvature: 0.02
  chromatic_aberration:
    enabled: false
    offset: 2
```

## Layer Types

| Type | Description | Properties |
|------|-------------|------------|
| `background` | Base image, fills canvas | `src`, `position`, `parallax` |
| `environment` | Ambient effects (fire, steam, lighting) | `src`, `spritesheet`, `blend`, `opacity` |
| `prop` | Static or simple-animated objects | `src`, `position`, `scale`, `spritesheet` |
| `character` | Robots, NPCs — animated with keyframes | `src`, `spritesheet`, `animation` |
| `effect` | Particle-like overlays | `src`, `spritesheet`, `blend`, `opacity` |
| `overlay` | Camera HUD chrome | `template`, `data` |
| `post_processing` | Full-frame shaders (applied globally) | N/A — defined at scene level |

## Animation System

### Spritesheet Playback
Each layer can reference a spritesheet with:
- `frame_width`, `frame_height` — frame dimensions in the sheet
- `frame_count` — total frames
- `fps` — playback rate
- `loop` — whether to loop

### Keyframe Animation
Layers can define positional/property keyframes:
```yaml
animation:
  - keyframe: 0        # time in ms
    position: [100, 200]
    scale: [1.0, 1.0]
    opacity: 1.0
  - keyframe: 2000
    position: [300, 200]
    easing: ease-in-out
  - keyframe: 4000
    opacity: 0.0
    easing: ease-out
```

Supported properties: `position`, `scale`, `opacity`, `rotation`
Supported easings: `linear`, `ease-in`, `ease-out`, `ease-in-out`

### Scene Timeline
- Total scene duration derived from latest keyframe across all layers
- Global playback controls: play, pause, scrub, loop
- Per-layer keyframe editing in timeline panel

## AI Image Generation Plugin

### Interface
The AI panel sits in the properties sidebar. Workflow:

1. Select a layer (or create new)
2. Open AI Generate panel
3. Enter a prompt describing what you want
4. System prepends style context: *"Cartoon style, Minions-inspired, bold outlines, bright colors, game asset on transparent background, [layer type context]"*
5. Choose size (matches layer dimensions or standard sizes)
6. Generate → preview → accept/regenerate
7. Accepted image saved to `assets/` and assigned to layer `src`

### API Integration
- OpenAI DALL-E 3 API (via `openai` npm package)
- API key stored in `.env` (never committed)
- Style presets saved in config:
  ```yaml
  # config/ai-presets.yaml
  style_prefix: "Cartoon style, rounded friendly characters, bold outlines, bright colors, Minions-inspired aesthetic"

  layer_context:
    background: "interior room illustration, game background, no characters"
    character: "single character sprite, transparent background, side view"
    prop: "single object, transparent background, game prop"
    effect: "visual effect, transparent background, seamless tile"
    environment: "environmental effect overlay, transparent background"
  ```
- Generated images cached locally in `assets/generated/`
- Generation history for undo/comparison

### Sprite Sheet Generation
For animated layers, the plugin supports:
1. Generate a single frame, then use it as reference
2. Request variations for animation frames
3. Arrange into sprite sheet automatically
4. Preview animation before accepting

## Editor Architecture

### Tech Stack
| Component | Tech | Rationale |
|-----------|------|-----------|
| Framework | Svelte + Vite | Reactive UI, fast dev, aligns with game stack |
| Canvas | PixiJS | GPU-accelerated 2D, sprite/filter support, same engine game will use |
| Scene format | YAML (js-yaml) | Human-readable, git-friendly |
| AI API | openai npm package | DALL-E 3 for image generation |
| State management | Svelte stores | Simple, reactive |
| File handling | File System Access API + drag-drop | Browser-native |

### Component Map
```
src/
├── App.svelte                 — Main layout shell
├── lib/
│   ├── engine/
│   │   ├── compositor.ts      — PixiJS layer compositor (THE core engine)
│   │   ├── scene-loader.ts    — YAML → scene object
│   │   ├── animation.ts       — Keyframe interpolation, spritesheet playback
│   │   ├── post-process.ts    — Scanlines, noise, CRT, colour grading
│   │   └── types.ts           — Scene/layer type definitions
│   ├── editor/
│   │   ├── LayerPanel.svelte  — Layer list, add/remove/reorder/toggle
│   │   ├── Canvas.svelte      — PixiJS viewport wrapper
│   │   ├── Properties.svelte  — Selected layer property editor
│   │   ├── Timeline.svelte    — Keyframe editor, playback controls
│   │   ├── Toolbar.svelte     — File ops, undo/redo
│   │   └── AIPanel.svelte     — Image generation interface
│   ├── ai/
│   │   ├── generate.ts        — DALL-E API wrapper
│   │   ├── presets.ts         — Style prefix management
│   │   └── spritesheet.ts     — Multi-frame generation + assembly
│   └── stores/
│       ├── scene.ts           — Current scene state (reactive)
│       ├── selection.ts       — Selected layer/keyframe
│       ├── history.ts         — Undo/redo stack
│       └── settings.ts        — Editor preferences
├── assets/                    — Bundled default assets
└── config/
    └── ai-presets.yaml        — AI generation style config
```

### Key Engine Details

**Compositor (the core)**
- PixiJS Application with a single stage
- Each layer = a PixiJS Container with Sprite(s) inside
- Layer order = container z-index
- Blend modes map to PixiJS blend modes (NORMAL, ADD, MULTIPLY, SCREEN)
- Post-processing via PixiJS filters (custom shaders for scanlines/noise/CRT)
- Renders at scene `canvas.width × canvas.height`, scaled to fit editor viewport

**Animation loop**
- `requestAnimationFrame` drives the compositor
- Each frame: interpolate keyframes → update sprite positions/properties → update spritesheets → render
- Timeline scrubbing sets the current time manually

**Scene state**
- YAML parsed into a Svelte store
- Editor mutations update the store → PixiJS reacts
- Save = serialize store back to YAML
- Undo/redo = store snapshots

## File I/O

### Project Structure (on disk)
```
my-scene/
├── scene.yaml          — Scene definition
└── assets/
    ├── backgrounds/
    ├── characters/
    ├── props/
    ├── effects/
    └── generated/      — AI-generated assets (gitignored or not)
```

### Save/Load
- **Save:** Serialize scene store → YAML, write to disk via File System Access API
- **Load:** Open YAML file, parse, resolve asset paths relative to YAML location
- **Export:** Bundle YAML + referenced assets into a folder ready for the game engine
- **Drag & drop:** Drop images onto canvas to create new layers

## Build Milestones

### E1: Canvas + Compositor
- [ ] Vite + Svelte project scaffolding
- [ ] PixiJS canvas rendering in editor viewport
- [ ] Load a scene YAML, render background + one sprite layer
- [ ] Layer z-ordering working
- [ ] Basic post-processing (scanlines + noise filter)
- **Deliverable:** Static composite renders from YAML

### E2: Layer Panel + Properties
- [ ] Layer list panel (show/hide, reorder via drag, select)
- [ ] Properties panel (position, scale, opacity, blend mode)
- [ ] Edit properties → live canvas update
- [ ] Add/remove layers
- **Deliverable:** Visually editable layer stack

### E3: Animation
- [ ] Spritesheet playback (frame stepping)
- [ ] Keyframe system (position, scale, opacity, rotation)
- [ ] Timeline panel with playback controls (play/pause/scrub)
- [ ] Easing functions
- **Deliverable:** Animated composite scenes

### E4: AI Generation Plugin
- [ ] AI panel UI (prompt input, size selector, generate button)
- [ ] DALL-E 3 API integration
- [ ] Style preset system (auto-prepend context)
- [ ] Generated image → layer assignment
- [ ] Generation history / comparison view
- **Deliverable:** Generate art and drop it into scenes

### E5: Polish + File Ops
- [ ] Save/load scene YAML (File System Access API)
- [ ] Undo/redo
- [ ] Drag & drop images onto canvas
- [ ] Export scene bundle
- [ ] Camera overlay template rendering
- **Deliverable:** Usable tool for building camera feed content

## Open Questions

- [ ] Spine2D / DragonBones support — add later or prototype with sprite sheets?
- [ ] Multi-scene editing — tabs for switching between scenes?
- [ ] Asset library panel — browse available assets visually?
- [ ] Collaborative editing — needed or solo tool?
- [ ] Electron wrapper — for native file access, or stay browser-only?
