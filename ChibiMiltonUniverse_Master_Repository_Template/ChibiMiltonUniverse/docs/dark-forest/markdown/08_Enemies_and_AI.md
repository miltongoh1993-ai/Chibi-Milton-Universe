# 8. Enemies and AI

## Shadow Wisp Creature

One approved GLB model is reused everywhere. No variants, alternate colours, elite forms, or size changes.

Statistics:

- 1 HP
- Melee claw swipe only
- 1 HP damage
- Defeated by one Golden Light Orb

Defeat sequence:

1. Monster roar sound
2. Hit reaction
3. Movement and attacks disabled
4. Dissolve animation and particles
5. Vanish
6. Zone counter updates

Suggested AI states:

Dormant -> Detect -> Pursue -> Attack -> Recover -> Hit Reaction -> Defeated

AI should activate only near the player or within the active zone.

## Crows

Ambient only. Crows caw, perch, hop, take off, fly, land, and disappear or cull at distance. They never attack.
