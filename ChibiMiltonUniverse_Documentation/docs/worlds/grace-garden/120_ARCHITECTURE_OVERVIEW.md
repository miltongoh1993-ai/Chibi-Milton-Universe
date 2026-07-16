\---

title: Grace Garden Architecture Overview
document\_id: 120
status: VERIFIED
version: 1.0
owner: Milton Goh
last\_updated: 2026-07
applies\_to:

* Chibi Milton — Grace Garden
priority: Critical
related\_documents:
* README.md
* 101\_CURRENT\_BUILD\_STATUS.md
* 108\_SAVE\_DATA\_AND\_PERSISTENT\_STATE.md
* 109\_DARK\_FOREST\_INTEGRATION\_CONTRACT.md
* 121\_FOLDER\_STRUCTURE.md
* 122\_SCENE\_STRUCTURE.md
* 123\_SCRIPT\_DEPENDENCIES.md
* 124\_INPUT\_SYSTEM.md
* 125\_SAVE\_SYSTEM.md
* 127\_WEB\_BUILD\_PIPELINE.md
implementation\_status: Active
source\_audit:
project\_archive: godot-game.zip
project\_name: Chibi Milton: Grace Garden
godot\_feature\_version: "4.7"
renderer: GL Compatibility

\---

# Chibi Milton — Grace Garden

## Architecture Overview

## Purpose

This document records the high-level architecture of the actual Grace Garden Godot project supplied in `godot-game.zip`.

It is based on direct inspection of:

* `project.godot`
* `export\_presets.cfg`
* Current `.tscn` scenes
* Current `.gd` scripts
* Current object scenes
* Current UI scene
* Current autoload definitions
* Current InputMap
* Current web export settings

This document describes the existing implementation.

It is not merely a proposed folder template.

\---

# Project Identity

Project name:

`Chibi Milton: Grace Garden`

Main scene:

`res://scenes/title\_screen.tscn`

Godot feature version:

`4.7`

Rendering method:

`gl\_compatibility`

Mobile rendering method:

`gl\_compatibility`

Physics engine:

`GodotPhysics`

Physics interpolation:

Enabled.

Base viewport:

* Width: 960
* Height: 540

Stretch mode:

`canvas\_items`

Stretch aspect:

`expand`

The project is designed as a browser-first Godot experience with mobile support.

\---

# Application Entry Flow

The actual entry flow is:

```text
project.godot
    ↓
res://scenes/title\_screen.tscn
    ↓
res://scripts/title\_screen.gd
    ↓
res://scenes/main.tscn
    ↓
res://scripts/main.gd
```

## Title Screen Responsibilities

`title\_screen.tscn` and `title\_screen.gd` control:

* Start Game
* Background Story
* Player Code loading
* Settings
* Credits
* Quit behavior
* Responsive modal layout
* Browser-compatible player-code input behavior
* Music and audio unlock flow

The title screen loads:

`res://scenes/main.tscn`

when the player starts Grace Garden.

\---

# Current Autoloads

The project has five verified autoload singletons.

## Settings

Path:

`res://scripts/settings\_manager.gd`

Responsibilities:

* Music volume
* Sound-effects volume
* Camera sensitivity
* Touch-controls debug state
* Grace Garden completion setting
* Audio-bus initialization
* Settings persistence

Save path:

`user://grace\_garden\_settings.cfg`

\---

## Audio

Path:

`res://scripts/audio.gd`

Responsibilities:

* Reusable sound-effect player pool
* Queued sound playback
* Multiple simultaneous sound effects

The current pool creates ten `AudioStreamPlayer` nodes.

\---

## GameState

Path:

`res://scripts/game\_state.gd`

Responsibilities:

* Living Scripture Fragment state
* Shiny Star state
* Grace Garden progress
* Player-code generation and loading
* Premium entitlement state
* Costume unlock state
* Equipped costume
* Vehicle unlock and saved transform
* Premium pack redemption
* Grace Garden progress persistence

Save path:

`user://grace\_garden\_progress.cfg`

Current save version:

`3`

This singleton is Grace Garden-specific despite its generic name.

It must not be reused as the Dark Forest progression database.

\---

## Music

Path:

`res://scripts/music\_manager.gd`

Responsibilities:

* Main theme playback
* Browser audio unlock
* Browser-side HTML5 music control
* Music ducking during dialogue
* Native Godot music playback outside web builds

Default theme:

`res://assets/audio/music/holy\_spirit\_my\_trustworthy\_guide.mp3`

On web builds, music is intentionally delegated to JavaScript functions in the custom HTML shell.

\---

## Achievements

Path:

`res://scripts/achievement\_manager.gd`

Responsibilities:

* Grace Garden achievement definitions
* Progress tracking
* Achievement unlock events
* Achievement save persistence
* Bench registration and unique bench tracking
* Active-play timer
* Premium achievement progress
* Compatibility logic for achievement identifiers
* Anointing cutscene watched state

Save path:

`user://grace\_garden\_achievements.cfg`

Current save version:

`1`

Map identifier:

`grace\_garden`

This autoload is Grace Garden-specific despite its generic singleton name.

Dark Forest must use separate achievement state.

\---

# Main Runtime Scene

The gameplay scene is:

`res://scenes/main.tscn`

The root script is:

`res://scripts/main.gd`

The root scene is a `Node3D`.

The verified top-level runtime architecture includes:

```text
Main
├── World
├── Player
├── HolySpiritBird
├── HUD
├── Sun
└── Environment
```

The actual scene contains many more world children and support nodes, but these are the major runtime domains.

\---

# Main Coordinator

`main.gd` is the central gameplay coordinator.

It currently owns or coordinates:

* Music startup
* Player signal connections
* HUD signal connections
* Achievement signal connections
* Living Scripture Fragment connections
* Shiny Star connections
* Scripture Sky restoration
* Bench discovery and registration
* Sleeping-bag interaction
* Futuristic Plane spawning and state
* Patreon Sky Island access
* Golden Light Orb spawning
* Completion sequence
* Opening dialogue
* All-achievements anointing cutscene
* Web rendering reductions
* Interaction prompt arbitration
* Grace Garden restart and title return

This script is powerful and important.

It should be treated as a high-risk coordinator rather than casually rewritten.

Future Sacred Focus Mode should integrate through focused controllers and signals rather than making `main.gd` substantially more monolithic.

\---

# World Layer

The `World` branch in `main.tscn` contains Grace Garden-specific environment and gameplay objects.

Verified world systems include:

* Terrain and boundaries
* Fountain
* Living Scripture Fragments
* Shiny Stars
* Scripture Sky
* Benches
* New Exploration Island
* Sleeping Bag
* Patreon Sky Island
* Water
* Moving platforms
* Environment props
* Premium plane placement and interaction areas

Grace Garden world logic belongs here or in Grace Garden-specific scripts.

It must not be moved into global framework singletons without a clear reason.

\---

# Player Architecture

Player scene:

`res://objects/player.tscn`

Player script:

`res://scripts/player.gd`

Class:

`GraceGardenPlayer`

The player is a `CharacterBody3D`.

The player system handles or participates in:

* Movement
* Running
* Jumping
* Falling and respawn
* Swimming
* Diving
* Riverbed contact
* Bench interaction state
* Sleeping interaction state
* Vehicle state
* Golden Light Orb firing
* Costume switching
* Animation control
* Camera-facing or movement-facing logic
* Input gating
* Mobile controls integration

The player emits gameplay signals consumed by `main.gd`.

Verified examples include:

* Fell and respawned
* Water state changed
* Bench released
* Bench sat
* Sleep started
* Riverbed touched
* Golden light fired

The player controller is a shared-pattern candidate, but its current implementation contains Grace Garden-specific behaviors and must be inspected carefully before reuse.

\---

# Camera Architecture

Camera script:

`res://scripts/view.gd`

The camera uses:

* `Node3D` root
* `SpringArm3D`
* `Camera3D`

Responsibilities include:

* Third-person follow
* Yaw and pitch
* Zoom
* Portrait-distance adjustment
* Keyboard, mouse, touch, and controller look input
* Flight camera target
* Flight-mode camera behavior

The camera references:

* Player target
* Mobile controls
* Optional flight target

The camera is a strong shared-framework candidate if world-specific assumptions are removed or parameterized.

\---

# Holy Spirit Bird Architecture

Scene:

`res://objects/holy\_spirit\_bird.tscn`

Script:

`res://scripts/holy\_spirit\_bird.gd`

Class:

`HolySpiritBird`

The scene includes:

* Model root
* Imported bird model
* Gentle glow
* Golden sparkles
* Guide halo

Current responsibilities include:

* Following Chibi Milton
* Companion positioning
* Hover animation
* Rotation toward motion
* Return behavior
* Completion-flight behavior
* Animation selection
* Spell-cast animation support

The existing scene already contains particle and glow components useful for the future Holy Spirit Bird sky-writing feature.

Sacred Focus Mode should extend this system carefully rather than replacing it.

\---

# HUD and UI Architecture

HUD scene:

`res://ui/game\_hud.tscn`

HUD script:

`res://scripts/hud.gd`

Mobile controls script:

`res://scripts/mobile\_controls.gd`

The HUD is a single large `Control` scene containing multiple panels and overlays.

Verified areas include:

* Fragment counter
* Shiny Star counter
* Restart button
* Title button
* Pause button
* Help button
* Golden Light button
* Instructions panel
* Prompt and status labels
* Bench confirmation panel
* Dialogue panel
* Scripture Fragment panel
* Completion panel
* Underwater overlay
* Mobile controls
* Pause panel
* Achievement panel
* Achievement notification
* Settings panel

The HUD is currently a major UI coordinator.

Future devotional UI should preferably be added as separate reusable scenes or focused child controllers instead of expanding one scene indefinitely.

\---

# Interaction Architecture

The current interaction model is coordinated across:

* `main.gd`
* `player.gd`
* `hud.gd`
* Interactive object scripts

Verified interactive object classes include:

* `GraceGardenBench`
* `GraceGardenSleepingBag`
* `FuturisticPlane`
* `LivingScriptureFragment`
* `ShinyStar`
* `PatreonSkyIsland`

`main.gd` arbitrates which prompt may appear and dismisses prompts when:

* The player moves intentionally
* A modal opens
* The player leaves range
* Another state becomes active
* The player begins flying
* The player enters rest state

This existing arbitration is relevant to the planned Devotional Book prompt.

The devotional prompt should use the same state discipline and must not open while another modal or interaction is active.

\---

# Bench Architecture

Scene:

`res://objects/bench.tscn`

Script:

`res://scripts/bench.gd`

Class:

`GraceGardenBench`

The bench scene contains:

* Imported bench model
* Static collision
* Interaction area
* Seat anchor
* Exit anchor

The script exposes:

* Interaction radius
* Prompt enable
* Bench ID
* Occupied state

Achievement progress is recorded by the global `Achievements` autoload through the main coordinator and player signals.

\---

# Sleeping Interaction Architecture

Scene:

`res://objects/sleeping\_bag.tscn`

Script:

`res://scripts/sleeping\_bag.gd`

Class:

`GraceGardenSleepingBag`

The scene provides:

* Interaction area
* Sleep anchor
* Exit anchor
* Occupied state

The object is currently located under:

`World/NewExplorationIsland/SleepingBag`

This is the verified rest object used for the `I Need a Nap` achievement.

The planned Devotional Book must integrate near this object without removing its existing sleep interaction.

\---

# Living Scripture Fragment Architecture

Scene:

`res://objects/living\_scripture\_fragment.tscn`

Script:

`res://scripts/living\_scripture\_fragment.gd`

Class:

`LivingScriptureFragment`

Node type:

`Area3D`

Group:

`living\_scripture\_fragment`

Exported data includes:

* Fragment index
* Fragment ID
* Scripture text
* Scripture reference
* Sky position
* Sky text scale
* Sky wrap width
* Sky glow color

Collection behavior:

* Checks `GameState`
* Disables collision
* Hides visual
* Stops glow
* Emits `fragment\_collected`
* Plays collection sound
* Emits particles

This is a data-driven implementation and should remain stable.

Fragment indices and IDs must not be renumbered casually.

\---

# Scripture Sky Architecture

Manager scene:

Present in `main.tscn` under:

`World/ScriptureSky`

Manager script:

`res://scripts/scripture\_sky\_manager.gd`

Class:

`ScriptureSkyManager`

Display scene:

`res://objects/scripture\_sky\_display.tscn`

Display script:

`res://scripts/scripture\_sky\_display.gd`

Class:

`ScriptureSkyDisplay`

The manager:

* Preloads the display scene
* Restores sky displays from collected fragments
* Prevents duplicate displays
* Resolves configured or fallback positions
* Creates world-space verse displays

The display uses `Label3D` nodes for:

* Verse
* Reference

The planned Sacred Focus Mode should either:

* Extend this architecture through a separate devotional sky controller, or
* Reuse the display component without mixing fragment-specific and devotional-specific persistence

The final devotional frame is session state and should not be stored as a fragment.

\---

# Shiny Star Architecture

Scene:

`res://objects/shiny\_star.tscn`

Script:

`res://scripts/shiny\_star.gd`

Class:

`ShinyStar`

Node type:

`Area3D`

Exported identifier:

`star\_index`

The star:

* Rotates or animates
* Checks player collision
* Hides after collection
* Emits `star\_collected`
* Uses `GameState` for persistence through the main coordinator

Star indices must remain stable.

\---

# Premium Entitlement Architecture

Static service:

`res://scripts/premium\_redemption\_service.gd`

Class:

`PremiumRedemptionService`

Type:

`RefCounted`

Verified constants:

* Redemption code: `Future7`
* Entitlement: `patreon\_futuristic\_pack`
* Default costume: `default\_milton`
* Futuristic costume: `futuristic\_milton`
* Futuristic Plane: `futuristic\_plane`

`GameState` owns the actual saved entitlement and unlock data.

This separation between constant definitions and state storage should be preserved.

\---

# Futuristic Plane Architecture

Scene:

`res://objects/futuristic\_plane.tscn`

Script:

`res://scripts/futuristic\_plane.gd`

Class:

`FuturisticPlane`

Node type:

`CharacterBody3D`

The scene includes:

* Collider
* Imported plane model
* Pilot anchor
* Exit anchor
* Exhaust flames
* Flame particles
* Smoke particles

The controller handles:

* Ownership visibility
* Flight activation
* Mobile controls
* Throttle
* Speed
* Turning
* Climbing
* Landing
* Exit validation
* Water guard
* Soft and hard boundaries
* Safe recovery
* Last safe transform
* Warning signals

The plane stores its last safe transform through `GameState`.

The vehicle controller is specialized and should remain isolated from Grace Garden player progression.

\---

# Golden Light Orb Architecture

Scene:

`res://objects/golden\_light\_orb.tscn`

Script:

`res://scripts/golden\_light\_orb.gd`

Class:

`GoldenLightOrb`

The orb is spawned by `main.gd` after the player emits a golden-light firing signal.

The orb handles:

* Launch direction
* Movement
* Ray-based collision
* Lifetime
* Collision sticking
* Ignored collision objects
* Fade behavior
* Holy Spirit Bird exclusion

This is Grace Garden premium content.

Dark Forest combat abilities must not use its saved unlock flag automatically.

\---

# Achievement Architecture

Achievement manager:

`res://scripts/achievement\_manager.gd`

The manager defines and tracks the eight current achievements.

It emits:

* `achievement\_unlocked`
* `achievement\_state\_changed`

It persists independently from `GameState`.

This means Grace Garden currently uses separate save files for:

* General progress and premium state
* Achievement state
* Settings

The architecture must be preserved or migrated deliberately.

Known compatibility handling exists for achievement ID canonicalization.

Known high-risk achievements:

* `touch\_the\_stars`
* `i\_need\_a\_nap`

\---

# Completion and Cutscene Architecture

`main.gd` coordinates:

* Opening dialogue
* Fragment completion sequence
* Fountain completion point
* Holy Spirit Bird completion behavior
* All-achievements anointing cutscene
* Costume switching during the cutscene
* Completion modal behavior

The anointing cutscene is gated by:

* All achievements unlocked
* Cutscene not previously watched
* No active modal
* No active completion sequence
* No active plane flight

Cutscene changes must be tested against:

* Final achievement notification
* Premium costume state
* Player controls
* Bird state
* Saved watched flag

\---

# Water Architecture

Water scene:

`res://objects/water\_volume.tscn`

Script:

`res://scripts/water\_volume.gd`

Class:

`GraceGardenWaterVolume`

Responsibilities:

* Water surface level
* Horizontal bounds
* Entry and exit thresholds
* Underwater threshold
* Swim state calculations
* Riverbed contact validation

This system is directly tied to:

* Swimming
* Diving
* Underwater overlay
* Deep Diver achievement

Do not alter water thresholds or riverbed values without regression testing.

\---

# World Boundaries and Recovery

The main world contains static boundary bodies.

Player fall behavior is handled by the player and main coordinator.

Falling can:

* Trigger respawn
* Record `Leap of Faith`

The Futuristic Plane has separate:

* Soft boundaries
* Hard boundaries
* Water guards
* Forced recovery behavior

Player and vehicle recovery systems are distinct.

\---

# Audio Architecture

## Sound Effects

`Audio` autoload provides pooled short sound playback.

Current sound files include:

* `break.ogg`
* `coin.ogg`
* `fall.ogg`
* `jump.ogg`
* `land.ogg`
* `walking.ogg`

## Music

`Music` autoload provides theme playback and ducking.

Native builds:

* Use `AudioStreamPlayer`

Web builds:

* Use JavaScript bridge functions in `web\_shell.html`
* Use a music file deployed beside the exported game

This dual-path architecture must be preserved when adding narration and Sacred Focus Mode ducking.

\---

# Web-Specific Runtime Reductions

`main.gd` applies web-specific rendering reductions.

When running with the compatibility renderer:

* Sun energy is reduced
* Shadow opacity is adjusted
* Environment energy is adjusted

When running on web:

* Sun shadows are disabled
* Environment glow is disabled

These decisions are explicit browser-performance safeguards.

Sacred Focus Mode blur, particles, glow, and sky text must respect this existing performance strategy.

\---

# Export Architecture

Export preset:

`Web`

Export path:

`../web-build/index.html`

Custom HTML shell:

`res://web\_shell.html`

The export excludes:

* `assets/audio/music/\*`
* `assets/environment/grace\_garden\_skybox.png`
* `sprites/skybox.png`

The theme music is therefore expected to be handled externally by the custom web shell.

Progressive Web App:

Disabled.

Thread support:

Disabled.

Desktop VRAM texture compression:

Enabled.

Mobile VRAM texture compression:

Disabled.

\---

# Current Architectural Strengths

The project already has several strong patterns:

* Data-driven Scripture Fragment exports
* Separate Scripture Sky manager and display scene
* Separate save files by responsibility
* Stable premium constants service
* Reusable bench and sleeping-object classes
* Specialized vehicle controller
* Separate camera controller
* Dedicated music and sound systems
* Explicit web runtime safeguards
* Signal-based player-to-main coordination
* Stable collectible indices
* Achievement compatibility handling

These should be preserved.

\---

# Current Architectural Risks

## Main Coordinator Growth

`main.gd` already coordinates many systems.

Sacred Focus Mode should not add all logic directly into this file.

Recommended direction:

* Add a dedicated `SacredFocusController`
* Add a dedicated Devotional Book scene
* Add a dedicated devotional content provider
* Add a dedicated sky-writing controller
* Add a dedicated narration controller
* Expose a small signal-based interface to `main.gd`

## HUD Growth

`game\_hud.tscn` contains many panels.

The Devotional Library and narration controls should be modular child scenes rather than another large block of unrelated nodes.

## Generic Autoload Names

`GameState` and `Achievements` are Grace Garden-specific in behavior and save paths.

Dark Forest must not assume these are shared progression systems.

A future repository may either:

* Keep them scoped to the Grace Garden project, or
* Rename/wrap them clearly if multiple worlds enter one Godot project

Do not merge saves merely to simplify naming.

## Multiple Save Files

Progress, achievements, and settings are saved separately.

This is valid, but migration and reset flows must account for all files.

## Web and Native Audio Split

Music behavior differs significantly between web and native builds.

Narration must be designed for both paths.

\---

# Sacred Focus Mode Integration Boundary

The future Immersive Devotional Experience should integrate with existing architecture through a dedicated feature layer.

Recommended runtime shape:

```text
Main
└── SacredFocusController
    ├── DevotionalBook
    ├── DevotionalLibraryUI
    ├── SkyWritingController
    ├── DevotionalSkyDisplay
    ├── NarrationController
    ├── FocusCameraController
    └── FocusVisualController
```

Recommended responsibilities:

## Main

* Register feature
* Forward broad world state
* Block incompatible interactions
* Receive completion or exit signal

## SacredFocusController

* Own feature state machine
* Coordinate all subcomponents
* Restore gameplay safely

## DevotionalBook

* Interaction range
* Visual glow and particles
* Exact confirmation prompt request

## DevotionalLibraryUI

* Weekly content selection
* Read
* Read in Sky
* Read to Me

## SkyWritingController

* Holy Spirit Bird zigzag path
* Golden sparkle timing
* Frame sequencing

## DevotionalSkyDisplay

* Text rendering
* Readability
* Final-frame persistence

## NarrationController

* Playback
* Pause
* Resume
* Stop
* Progress
* Volume

## FocusVisualController

* Blur
* Darkening
* Focus masks
* Graceful web fallback

This is a recommendation for extending the verified architecture safely.

\---

# Dark Forest Boundary

Grace Garden currently exists as one Godot project.

Dark Forest documentation already exists separately.

The architectural contract remains:

* Separate save files
* Separate achievements
* Separate collectibles
* Separate progression
* Separate deployment where applicable
* Shared patterns only when deliberately extracted

Do not repurpose:

* `user://grace\_garden\_progress.cfg`
* `user://grace\_garden\_achievements.cfg`
* `user://grace\_garden\_settings.cfg`

for Dark Forest.

\---

# High-Level Dependency Flow

```text
TitleScreen
    ↓
GameState / Settings / Music
    ↓
Main Scene
    ├── Player
    ├── HolySpiritBird
    ├── HUD
    ├── World Objects
    ├── ScriptureSkyManager
    ├── Achievements
    ├── GameState
    ├── Audio
    └── Music
```

Collectible flow:

```text
LivingScriptureFragment
    ↓ signal
Main
    ↓
GameState
    ↓
HUD + Achievements + ScriptureSkyManager
```

Premium flow:

```text
TitleScreen
    ↓
GameState.load\_progress or premium redemption
    ↓
PremiumRedemptionService constants
    ↓
Saved entitlement / costume / plane / stars / orb
    ↓
Main + HUD + Player + PatreonSkyIsland
```

Achievement flow:

```text
Player or Main event
    ↓
Achievements autoload
    ↓
Save
    ↓ signal
HUD notification
```

\---

# Architecture Regression Checklist

* \[ ] Main scene loads from the title screen
* \[ ] All five autoloads initialize
* \[ ] Grace Garden progress save loads
* \[ ] Achievement save loads
* \[ ] Settings save loads
* \[ ] Player resets correctly
* \[ ] HUD connects to player and main
* \[ ] Holy Spirit Bird follows correctly
* \[ ] Fragment signals connect
* \[ ] Star signals connect
* \[ ] Scripture Sky restores
* \[ ] Bench IDs register
* \[ ] Sleeping Bag remains reachable
* \[ ] Premium plane spawns correctly
* \[ ] Patreon Sky Island gating works
* \[ ] Golden Light Orb spawns
* \[ ] Completion flow works
* \[ ] All-achievements cutscene gating works
* \[ ] Web music starts after user interaction
* \[ ] Web shadows and glow reductions still apply
* \[ ] Mobile controls remain active
* \[ ] No Grace Garden save is shared with Dark Forest

\---

# Codex Notes

Before changing architecture:

1. Read this file.
2. Inspect `project.godot`.
3. Inspect `main.gd`.
4. Inspect all affected scenes.
5. Search all signal connections.
6. Search all autoload references.
7. Identify all save files touched.
8. Create a Git checkpoint.
9. Implement incrementally.
10. Test browser and mobile paths.
11. Update this document.

Do not claim a system is shared merely because its singleton name is generic.

\---

# Related Documents

* `README.md`
* `101\_CURRENT\_BUILD\_STATUS.md`
* `108\_SAVE\_DATA\_AND\_PERSISTENT\_STATE.md`
* `109\_DARK\_FOREST\_INTEGRATION\_CONTRACT.md`
* `121\_FOLDER\_STRUCTURE.md`
* `122\_SCENE\_STRUCTURE.md`
* `123\_SCRIPT\_DEPENDENCIES.md`
* `124\_INPUT\_SYSTEM.md`
* `125\_SAVE\_SYSTEM.md`
* `127\_WEB\_BUILD\_PIPELINE.md`

\---

# Revision History

## Version 1.0

* Created from direct inspection of `godot-game.zip`.
* Recorded actual project entry flow, autoloads, runtime coordination, save ownership, UI architecture, world systems, premium systems, web audio path, and export configuration.
* Added a safe Sacred Focus Mode integration boundary grounded in the current implementation.

