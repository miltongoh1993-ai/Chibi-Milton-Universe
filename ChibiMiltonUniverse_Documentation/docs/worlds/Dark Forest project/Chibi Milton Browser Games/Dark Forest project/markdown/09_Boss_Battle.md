# 9. Chibi Devil Boss Battle

## Asset

Chibi Devil does not exist in Grace Garden. Milton will create a new Meshy GLB using the official reference design, after which Codex uses Blender MCP for rigging and animation.

## Statistics

- 20 HP
- Golden Light Orb damage: 1 HP
- Circle of Light damage: 3 HP
- Claw swipe damage: 1 HP
- Dark Smoke damage: 1 HP
- Dark Smoke stun: 3 seconds
- Dark Smoke duration: 5 seconds

## Trigger Conditions

The boss begins only when:

- All 10 fragments are collected
- All 23 pre-boss Wisps are defeated
- All previous zones are cleared
- The player enters the arena trigger

## Pre-Boss Healing

Holy Spirit Bird performs Mage Spell Cast, releases golden healing particles, plays Milton’s recovery sound, and restores Chibi Milton to 10 HP.

## Phases

### 20-16 HP
Claw swipe only.

### 15 HP
Dialogue:

> “Stop resisting, Chibi Milton. My dark smoke will trap you for sure.”

Dark Smoke enters the attack rotation. Each individual cloud may damage and stun Chibi Milton only once.

### 10 HP
Dialogue:

> “Shadows will consume you. Give up now, Chibi Milton!”

Five standard Shadow Wisps spawn as reinforcements.

### 5 HP
Dialogue:

> “How can this be? I cannot lose, not like this!”

No new ability; Chibi Devil becomes slightly more aggressive.

Threshold events use less-than-or-equal checks so Circle of Light cannot skip them.
