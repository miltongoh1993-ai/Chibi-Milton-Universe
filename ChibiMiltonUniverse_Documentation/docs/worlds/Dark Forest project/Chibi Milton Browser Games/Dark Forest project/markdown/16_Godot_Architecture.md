# 16. Godot Technical Architecture

The Dark Forest should be a separate Godot project and separate Netlify deployment.

Recommended managers:

- `GameState`
- `AudioManager`
- `DialogueManager`
- `CutsceneManager`
- `WeatherManager`
- `RestorationManager`
- `WebNavigation`

Recommended root:

```text
DarkForestMain
├── WorldEnvironment
├── NavigationRegion3D
├── SkyManager
├── WeatherManager
├── RestorationManager
├── Zones
├── ChibiMilton
├── HolySpiritBird
├── VFXPool
├── ProjectilePool
├── EnemyPool
└── UI
```

Each zone owns its fragments, Wisps, triggers, barrier, and completion state.

Boss threshold flags must be one-time booleans and checked using less-than-or-equal logic.

All dialogue should be data-driven. Major cutscenes should use isolated sequence controllers instead of embedding cinematic logic inside enemy AI.
