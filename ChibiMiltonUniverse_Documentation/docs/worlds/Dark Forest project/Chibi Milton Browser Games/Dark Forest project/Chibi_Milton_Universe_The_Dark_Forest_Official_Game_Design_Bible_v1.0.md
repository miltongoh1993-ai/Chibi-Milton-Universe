---
title: "Chibi Milton Universe - The Dark Forest Official Game Design Bible"
version: "1.0"
author: "Milton Goh"
status: "Approved Design Specification"
date: "2026-07-15"
---

# Chibi Milton Universe
## The Dark Forest
### Official Game Design Bible - Version 1.0

**Prepared by Milton Goh**  
**For the Chibi Milton Universe Development Team and Codex AI**


# Table of Contents

- [Preface](markdown/00_Preface.md)
- [1. Project Vision](markdown/01_Project_Vision.md)
- [2. Design Philosophy](markdown/02_Design_Philosophy.md)
- [3. Canon Rules](markdown/03_Canon_Rules.md)
- [4. Official Lore](markdown/04_Official_Lore.md)
- [5. Gameplay Overview](markdown/05_Gameplay_Overview.md)
- [6. Player Systems](markdown/06_Player_Systems.md)
- [7. World and Zone Design](markdown/07_World_Zones.md)
- [8. Enemies and AI](markdown/08_Enemies_and_AI.md)
- [9. Chibi Devil Boss Battle](markdown/09_Boss_Battle.md)
- [10. Cutscenes and Cinematic Direction](markdown/10_Cutscenes.md)
- [11. Dialogue Master List](markdown/11_Dialogue_Master_List.md)
- [12. Living Scripture Fragments](markdown/12_Scripture_Fragments.md)
- [13. Audio, Weather, and Sky](markdown/13_Audio_Weather_Sky.md)
- [14. Assets and Animation Requirements](markdown/14_Assets_Animations.md)
- [15. Visual Reference Catalogue](markdown/15_Visual_References.md)
- [16. Godot Technical Architecture](markdown/16_Godot_Architecture.md)
- [17. Web and Netlify Architecture](markdown/17_Web_Netlify.md)
- [18. Performance and Optimization](markdown/18_Performance.md)
- [19. Acceptance Criteria](markdown/19_Acceptance_Criteria.md)
- [20. Ordered Codex Task Sequence](markdown/20_Codex_Task_Sequence.md)
- [21. Creative Direction](markdown/21_Creative_Direction.md)
- [22. Design Decision Log](markdown/22_Design_Decision_Log.md)
- [Appendix A - Chibi Milton Universe Canon Bible](markdown/Appendix_A_Canon_Bible.md)


---

---
title: "Chibi Milton Universe - The Dark Forest Official Game Design Bible"
version: "1.0"
author: "Milton Goh"
status: "Approved Design Specification"
date: "2026-07-15"
---

# Preface

**The Dark Forest** is the second playable world in the Chibi Milton Universe. It is a separate Godot web project and a self-contained adventure reached through the Golden Portal in Grace Garden.

This Design Bible is the authoritative source for the world’s lore, gameplay, combat, cinematic direction, environmental restoration, asset production, audio, technical architecture, and Codex implementation sequence. A later approved revision supersedes this version; informal implementation guesses do not.

The project’s central theme is:

> **Renew your mind with God’s Word. Walk in His light. Overcome the darkness.**

The game must remain Christ-centred, hopeful, family-friendly, and faithful to the approved canonical episode imagery.


---

# 1. Project Vision

## Mission

Create a wholesome Christian browser adventure in which players experience biblical truth through exploration, collection, mild combat, environmental transformation, and restoration.

## Relationship to Grace Garden

Grace Garden is the public entry point and permanent home world. Players discover The Dark Forest by entering the Golden Portal. The Dark Forest is hosted separately at `forest.miltongoh.net`, while `garden.miltongoh.net` remains the promoted public entry.

There is no connected save system. Grace Garden rewards, the futuristic costume, and the plane do not carry into The Dark Forest.

## Audience

The primary audience is children, families, Christian players of all ages, and casual browser-game players. The experience must be understandable without advanced gaming knowledge.

## Gameplay Pillars

- **Explore:** Discover zones, atmosphere, Scripture, and environmental storytelling.
- **Renew:** Collect Living Scripture Fragments that visibly change the world.
- **Restore:** Every meaningful action contributes to healing the forest.
- **Overcome:** God’s light defeats darkness without gore or cruelty.
- **Return Home:** Grace Garden remains the emotional and narrative home.

## Success Criteria

Players should finish saying that the game was fun, memorable, spiritually encouraging, visually satisfying, and worth sharing with their families.


---

# 2. Design Philosophy

1. **Darkness is overcome by light, not greater violence.** Combat exists, but blood, gore, cruelty, and realistic injury do not.
2. **The greatest battle is within the heart and mind.** Every world represents a spiritual journey before it represents a physical location.
3. **God’s Word changes the environment.** Scripture collection must visibly lift fog, increase light, and weaken corruption.
4. **Holy Spirit Bird is the faithful Helper.** He teaches, guides, heals, encourages, and empowers without replacing the player’s responsibility to act.
5. **Failure is never the end.** Defeat offers a restart or return home, not condemnation.
6. **Darkness deceives before it attacks.** The Dark Forest begins with stubborn self-reliance, followed by confusion and corruption.
7. **Victory restores.** The purpose of combat is peace, truth, beauty, and hope.
8. **Evil is never glorified.** Chibi Devil may be dramatic, but his power is temporary and his defeat is humorous.
9. **Family-friendly is a design principle.** Tone, framing, audio, effects, and animations must remain suitable for children.
10. **Grace Garden is always home.**
11. **The world’s transformation is the player’s greatest reward.**
12. **Every world teaches one major biblical truth.**
13. **Gameplay should visualize spiritual truths rather than only explain them.**

## Guiding Question

> Does this feature help the player experience God’s light overcoming darkness?

If not, it should be revised or removed.


---

# 3. Canon Rules

- Grace Garden remains the permanent hub and public entry point.
- Every major world represents a biblical or spiritual journey.
- Living Scripture Fragments are expressions of God’s Word, not generic magical relics.
- Holy Spirit Bird never abandons Chibi Milton and is never portrayed as condemning him.
- Chibi Milton is imperfect but teachable, courageous, and willing to choose God’s wisdom.
- Darkness is never equal to God and never wins the completed story.
- Combat serves restoration.
- The game contains no blood, gore, mutilation, vulgarity, or disturbing horror.
- Villains are not killed graphically; Chibi Devil’s defeat is the canonical tree-hole gag.
- Every completed world ends with hope.
- Progress reflects renewed thinking and restored creation more than accumulating weapons.
- Future expansions must build on prior truths without replacing Grace Garden.
- Story consistency takes priority over technically impressive but thematically unsuitable features.


---

# 4. Official Lore

The Dark Forest is a manifestation of Chibi Milton’s stubbornness in choosing his own plans and ideas instead of seeking God’s wisdom and counsel.

Because of this stubborn disobedience, darkness was given an opportunity to spread throughout this realm of his mind. Here, Chibi Devil’s influence is at its strongest, and Shadow Wisp Creatures roam freely, keeping the forest trapped in fear, confusion, and darkness.

Seeing Chibi Milton’s need, Holy Spirit Bird lovingly opens a golden portal, allowing him to enter this world within his own mind - not to condemn him, but to restore what darkness has corrupted.

The player must help Chibi Milton bring God’s light back into The Dark Forest by collecting every Living Scripture Fragment, renewing his mind with God’s Word, releasing God’s holy anointing against the Shadow Wisp Creatures, confronting Chibi Devil, and restoring the realm before returning to Grace Garden.

## Symbolic Elements

- **Map of Human Plans:** Stubborn self-directed plans made without seeking God.
- **Fog:** Confusion and limited spiritual clarity.
- **Rain and storm:** The oppressive state of the corrupted realm.
- **Faced corrupted trees:** Chibi Devil’s active influence.
- **Dark Smoke barriers:** Spiritual obstacles that remain until each area is restored.
- **Golden Pathway:** Holy Spirit Bird’s faithful guidance after Chibi Milton rejects self-reliance.


---

# 5. Gameplay Overview

## Core Loop

Explore -> collect Scripture -> renew the mind -> unlock power -> defeat darkness -> restore the zone -> open the next path.

## World Structure

The Dark Forest is divided into nine sequential zones. The player may return to any cleared zone, but cannot skip ahead. Dark Smoke barriers block the next zone until all assigned Shadow Wisp Creatures are defeated and all assigned Living Scripture Fragments are collected.

## New Run

A new run begins with:

- Normal Chibi Milton
- 10 HP
- No attack ability
- No premium costume
- No Circle of Light
- All fragments, enemies, barriers, storm effects, faced trees, and boss phases reset

## Defeat

At 0 HP, show:

> **Chibi Milton has been defeated.**

Buttons:

- Restart Dark Forest
- Grace Garden Title Screen

There are no checkpoints and no connected Grace Garden save.


---

# 6. Player Systems

## Health

Chibi Milton has 10 HP. Each enemy hit causes 1 HP damage.

Damage sources:

- Shadow Wisp claw swipe
- Chibi Devil claw swipe
- Chibi Devil Dark Smoke

Environmental hazards do not damage the player.

A short damage-immunity window of approximately 0.75 seconds prevents accidental multi-hit loss from overlapping hitboxes.

## Golden Light Orb

The ability is locked at the beginning. It unlocks after collecting the first three Living Scripture Fragments.

- Normal Chibi Milton uses the existing Grace Garden **Mage Spell Cast** animation.
- Holy Warrior Chibi Milton releases the orb through an approved **sword slash**.
- Each orb deals 1 HP.
- A Shadow Wisp is defeated in one hit.
- Chibi Devil loses 1 HP per hit.

## Holy Warrior Costume

Entering the case-insensitive player code `Holylight7` unlocks Holy Warrior Chibi Milton for the current run only. It does not carry into Grace Garden or a new Dark Forest run.

## Circle of Light

Premium AoE ability:

- Unlocked through `Holylight7`
- Three uses per run
- No recharge
- Mage Spell Cast animation
- Golden pillar and expanding radiant ring
- Wide radius centred on the player
- 3 HP damage to valid enemies
- Cannot affect enemies beyond unopened zone barriers
- Does not trigger inactive or unloaded encounters

## Victory Animation

Use Chibi Milton’s existing **Victory Cheer** animation in the ending celebration.


---

# 7. World and Zone Design

## Global Atmosphere

Before victory:

- Blood-red sky
- Ominous grey clouds
- Lightweight ambient rain
- Thunder and lightning flashes
- Fog
- Crow cawing
- Wet ground and subtle reflections
- Dark Forest Game Music throughout exploration and the boss battle

After victory:

- Rain, thunder, and lightning stop
- Fog clears
- Golden-hour sky replaces the storm sky
- Lighting becomes warm
- Music changes to `Holy Spirit My Trustworthy Guide.mp3`
- All faced trees become faceless trees

## Canonical Fragment and Enemy Distribution

| Zone | Fragments | Shadow Wisps |
|---|---:|---:|
| 1 | 1 | 0 |
| 2 | 1 | 0 |
| 3 | 1 | 0 |
| 4 | 1 | 3 |
| 5 | 1 | 5 |
| 6 | 1 | 5 |
| 7 | 2 | 5 |
| 8 | 2 | 5 |
| 9 Boss Arena | 0 | 0 before boss |
| Boss reinforcement wave | 0 | 5 |

Pre-boss Wisp total: 23. Full-run total including reinforcements: 28.

## Zone Summaries

### Zone 1 - Forest Entrance
Arrival, the Map of Human Plans, and first Scripture Fragment. No enemies.

### Zone 2 - Fogbound Woodland
Second fragment, thicker fog, twisted roots, and storm ambience.

### Zone 3 - Edge of Corruption
Third fragment and Golden Light Orb unlock. The barrier to Zone 4 disperses.

### Zone 4 - Corrupted Grove
Chibi Devil runs out, summons three Shadow Wisps, delivers his line, runs back among the trees, disappears from camera view, then vanishes. First combat tutorial follows.

### Zone 5 - Whispering Ravine
Five Wisps distributed across multiple encounter pockets.

### Zone 6 - Dark Lake or Mist Marsh
Wet ground, shallow pools, mist, five Wisps, and one fragment.

### Zone 7 - Ancient Scripture Ruins
Two fragments, five Wisps, and environmental hints that truth once flourished here.

### Zone 8 - Chibi Devil’s Summoning Grounds
Two final fragments, five Wisps, heavier corruption, more faced trees, and intermittent purple flame.

### Zone 9 - Boss Arena
Open circular clearing with good visibility, no environmental damage, and enough space for claw attacks, smoke clouds, and reinforcements.


---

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


---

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


---

# 10. Cutscenes and Cinematic Direction

## Arrival

Chibi Milton and Holy Spirit Bird emerge from the Golden Portal. The camera moves behind Chibi Milton to reveal the corrupted forest.

## Map of Human Plans Opening

Chibi Milton uses the Collect Object animation to pick up and examine the map.

Chibi Milton:

> “All my stubborn plans caused this realm in my mind to become so corrupted?”

Holy Spirit Bird:

> “That is why I brought you here, Chibi Milton. Purify this forest through God’s Word and His power.”

Then show:

> **You have arrived in The Dark Forest.**

Buttons:

- Start a New Game
- Enter Player Code

## Opening Instruction

Holy Spirit Bird:

> “The darkness is thick here. I want to give you an ability to overcome the enemies, but you need to collect 3 Living Scripture Fragments first.”

## Golden Light Orb Unlock

After the third fragment:

> “Your mind has been renewed by God’s Word. Now release the anointing and overcome the enemies in this forest!”

## Zone 4 Introduction

Chibi Devil:

> “Chibi Milton, how dare you come here… My Shadow Wisp Creatures will consume you whole!”

He summons exactly three Wisps, runs back among the corrupted trees, disappears from the camera’s view, and only then vanishes.

Holy Spirit Bird’s first-combat tutorial uses a Close button and pauses enemies:

> “Fire golden light orb attacks at the enemies. Upon impact, they will be easily defeated. Be careful, as each hit from an enemy will reduce your health points by 1.”

## Boss Entrance

Chibi Devil emerges from purple flame:

> “Yield yourself fully to me, Chibi Milton. Stop fighting the dark thoughts!”

## Final Attack

At 0 boss HP:

1. Combat freezes.
2. Holy Spirit Bird flies forward.
3. Mage Spell Cast begins.
4. A golden pillar surrounds him.
5. A Golden Light Orb three times larger than Chibi Milton’s forms.
6. He fires it at Chibi Devil.
7. Chibi Devil flies backwards and becomes stuck headfirst inside a hollow faced tree.
8. His legs move comically.

## Full Restoration

- Reinforcement Wisps dissolve
- Smoke clouds vanish
- Barriers disappear
- Final distant thunder fades
- Rain stops
- Lightning stops
- Fog clears
- Storm sky changes to golden-hour sky
- Music crossfades to `Holy Spirit My Trustworthy Guide.mp3`
- All faced trees transform into faceless versions
- The boss tree transforms last while Chibi Devil remains stuck

## Golden Pathway and Map Release

Holy Spirit Bird performs Mage Spell Cast and creates a faint golden pathway.

The map reappears in Chibi Milton’s hand.

Chibi Milton:

> “I don’t need this map anymore. I choose God’s ways, not my own.”

The map blows away among the restored trees and vanishes. Only then does the Golden Pathway become fully radiant.

Holy Spirit Bird:

> “Well done, Chibi Milton. God’s light has overcome the darkness here. Come, let us return to the Grace Garden.”

Chibi Milton plays Victory Cheer.

## Completion Menu

> **Congratulations! You have completed The Dark Forest.**

Buttons:

- Return to Grace Garden
- Restart Dark Forest
- Continue Playing


---

# 11. Dialogue Master List

| ID | Speaker | Trigger | Text | Presentation |
|---|---|---|---|---|
| df_opening_map_chibi | Chibi Milton | Picks up map | All my stubborn plans caused this realm in my mind to become so corrupted? | Subtitle, no opaque box |
| df_opening_map_hsb | Holy Spirit Bird | After opening line | That is why I brought you here, Chibi Milton. Purify this forest through God’s Word and His power. | Subtitle |
| df_opening_instruction | Holy Spirit Bird | New run | The darkness is thick here. I want to give you an ability to overcome the enemies, but you need to collect 3 Living Scripture Fragments first. | Subtitle |
| df_orb_unlock | Holy Spirit Bird | Third fragment | Your mind has been renewed by God’s Word. Now release the anointing and overcome the enemies in this forest! | Subtitle |
| df_zone4_devil | Chibi Devil | First Zone 4 entry | Chibi Milton, how dare you come here… My Shadow Wisp Creatures will consume you whole! | Subtitle |
| df_zone4_tutorial | Holy Spirit Bird | After Devil retreats | Fire golden light orb attacks at the enemies. Upon impact, they will be easily defeated. Be careful, as each hit from an enemy will reduce your health points by 1. | Tutorial panel with Close |
| df_boss_intro | Chibi Devil | Boss entrance | Yield yourself fully to me, Chibi Milton. Stop fighting the dark thoughts! | Subtitle |
| df_boss_15 | Chibi Devil | 15 HP | Stop resisting, Chibi Milton. My dark smoke will trap you for sure. | Subtitle |
| df_boss_10 | Chibi Devil | 10 HP | Shadows will consume you. Give up now, Chibi Milton! | Subtitle |
| df_boss_5 | Chibi Devil | 5 HP | How can this be? I cannot lose, not like this! | Subtitle |
| df_map_release | Chibi Milton | Ending | I don’t need this map anymore. I choose God’s ways, not my own. | Subtitle |
| df_final_hsb | Holy Spirit Bird | Pathway radiant | Well done, Chibi Milton. God’s light has overcome the darkness here. Come, let us return to the Grace Garden. | Subtitle |

All dialogue should be stored in data resources rather than hard-coded into AI or cutscene scripts.


---

# 12. Living Scripture Fragments

There are exactly 10 fragments. The asset, float animation, glow, collection effect, collection sound, and Scripture presentation are reused from Grace Garden.

## Approved Reference Set

1. Psalm 119:105
2. John 8:12
3. Ephesians 5:8
4. Colossians 1:13
5. 1 Peter 2:9
6. 1 Thessalonians 5:5
7. John 1:5
8. 2 Corinthians 4:6
9. Romans 13:12
10. Psalm 27:1

The final displayed wording and Bible translation must be approved and stored separately from code. Codex must not silently substitute a translation.

## Environmental Progression

- 0/10: Dense fog, storm, darkest lighting
- 3/10: Visibility improves and attack unlocks
- 5/10: Warmer light begins filtering through the trees
- 8/10: The forest feels noticeably more hopeful
- 10/10: Only Chibi Devil’s final influence remains
- Boss defeated: Complete restoration


---

# 13. Audio, Weather, and Sky

## Music

Before Chibi Devil’s defeat:

`Dark Forest Game Music.mp3`

This is the renamed track originally titled “Devil Dragon’s Pride.”

After Chibi Devil’s defeat:

`Holy Spirit My Trustworthy Guide.mp3`

Crossfade over approximately three seconds. The restored track continues during the final attack, restoration, Golden Pathway, map release, completion menu, and Continue Playing state.

## Ambient Audio

- Crow cawing, not generic birds
- Light forest wind
- Lightweight rain
- Irregular thunder
- Footsteps
- Shadow Wisp roar supplied by Milton
- Healing sound supplied by Milton
- Ability launch and impact sounds

## Storm Weather

Use lightweight player-centred GPU rain particles. Rain causes no damage and does not affect movement.

Lightning is represented mainly through environmental flashes above the canopy. Avoid rapid flashes and support reduced-flash settings where practical.

## Restoration Weather Transition

After the boss is defeated:

1. Final thunder fades
2. Rain emission reduces
3. Existing drops finish falling
4. Thunder scheduling disables
5. Lightning disables
6. Fog clears
7. Storm sky transitions to golden-hour sky
8. Warm restored lighting activates

Rain, thunder, and lightning remain off during Continue Playing.


---

# 14. Assets and Animation Requirements

## Reuse from Grace Garden

- Normal Chibi Milton GLB
- Holy Spirit Bird GLB
- Golden Portal
- Living Scripture Fragment
- Golden Light Orb framework
- Player controller
- Camera
- Mobile controls
- Collect Object animation
- Mage Spell Cast animation
- Victory Cheer animation

## New Meshy Assets

- Holy Warrior Chibi Milton
- Chibi Devil
- Shadow Wisp Creature
- Corrupted Tree with neon-green face
- Corrupted Tree without face
- Crow
- Map of Human Plans prop

## Blender MCP Rigging and Animation

### Holy Warrior Chibi Milton
Idle, walk, run, jump, sword slash, Mage Spell Cast, damage, defeat, and compatibility with shared movement.

### Chibi Devil
Idle, run, claw swipe, summon, Dark Smoke cast, hit reaction, stagger, backward launch, tree-hole stuck pose, comedic leg movement.

### Shadow Wisp
Idle hover, pursuit, claw swipe, hit reaction, roar, dissolve setup.

### Holy Spirit Bird
Hover, fly, Mage Spell Cast, healing, pillar charge, final orb, Golden Pathway cast.

### Crow
Idle, hop, takeoff, flight, landing, perch.

## VFX

- Golden Light Orb
- Three-times-large final orb
- Circle of Light
- Healing aura
- Pillar of light
- Golden Pathway
- Dark Smoke barrier
- Dark Smoke attack cloud
- Shadow Wisp dissolve
- Faced-tree replacement shimmer


---

# 15. Visual Reference Catalogue

The final implementation must use the approved images as source-of-truth references and optimize them for web use before import.


![Chibi Milton reference](../assets/chibi_milton_reference.jpg)

*Official Chibi Milton character reference sheet.*



![Holy Spirit Bird reference](../assets/holy_spirit_bird_reference.jpg)

*Official Holy Spirit Bird character reference sheet.*



![Chibi Devil reference](../assets/chibi_devil_reference.jpg)

*Official Chibi Devil visual reference for Meshy model production.*



![Holy Warrior Chibi Milton](../assets/holy_warrior_official.jpg)

*Official Holy Warrior Chibi Milton design.*



![Holy Warrior attacks](../assets/holy_warrior_attack_concepts.jpg)

*Approved sword-slash Golden Light Orb and Circle of Light concepts.*



![Shadow Wisp Creature](../assets/shadow_wisp_official.jpg)

*Official Shadow Wisp Creature design with visible claws.*



![Corrupted Tree with face](../assets/corrupted_tree_with_face.jpg)

*Official faced corrupted tree reference.*



![Corrupted Tree without face](../assets/corrupted_tree_without_face.jpg)

*Official faceless corrupted tree reference.*



![Map of Human Plans](../assets/map_of_human_plans_views.jpg)

*Official front, back, and rolled-up views of the symbolic map.*



![Golden Pathway](../assets/golden_pathway_reference.jpg)

*Canonical episode reference for Holy Spirit Bird’s Golden Pathway.*



![Dark Smoke Attack](../assets/dark_smoke_episode_reference.jpg)

*Canonical episode reference for Chibi Devil’s Dark Smoke Attack.*



![Pillar of Light](../assets/pillar_of_light_reference.jpg)

*Canonical episode reference for Holy Spirit Bird’s pillar-of-light moment.*



![Storm skybox](../assets/storm_skybox_reference.png)

*Official pre-victory equirectangular skybox reference.*



![Golden-hour skybox](../assets/restored_skybox_reference.png)

*Official restored equirectangular skybox reference.*


---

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


---

# 17. Web and Netlify Architecture

Public entry:

`https://garden.miltongoh.net`

Dark Forest destination:

`https://forest.miltongoh.net`

The Grace Garden Golden Portal redirects the browser to the Dark Forest URL. The Dark Forest completion and defeat menus can redirect back to the Grace Garden title screen.

Each world has:

- Separate Godot web export
- Separate Netlify site
- Separate save scope
- Separate player codes
- Independent rewards and achievements

There is no cross-world save transfer for Version 1.0.


---

# 18. Performance and Optimization

Targets:

- Desktop: 60 FPS
- Mid-range mobile: 30-60 FPS

Rules:

- Use faceless trees for 80-90% of the forest
- Limit faced emissive trees to 10-20%
- Activate enemy AI only near the player or in the current zone
- Use instancing and shared materials for trees
- Use compressed GLBs and web-appropriate textures
- Use local rain rather than map-wide simulation
- Pool projectiles, smoke, and repeated VFX where practical
- Optimize both skyboxes before implementation
- Avoid unnecessary transparent materials and excessive draw calls
- Test on iPhone Safari, iPad Safari, Android Chrome, and desktop browsers


---

# 19. Acceptance Criteria

The Dark Forest release candidate is complete only when:

## Story
- Opening portal scene works
- Map of Human Plans opening and ending scenes work
- All approved dialogue is implemented
- Chibi Devil retreat in Zone 4 is hidden naturally by trees
- Final pillar, orb, tree-hole gag, restoration, and Golden Pathway work

## Gameplay
- 10 fragments are collectible
- 23 pre-boss Wisps are defeatable
- Zone gating prevents skipping
- Cleared zones remain accessible
- Golden Light Orb unlocks after three fragments
- Health begins at 10
- Boss has 20 HP
- Boss thresholds work even with Circle of Light
- Defeat, restart, return, and Continue Playing flows work

## Premium
- `Holylight7` is case-insensitive
- Holy Warrior activates only for the current run
- Circle of Light has three uses, no recharge
- New Game removes premium run state

## Restoration
- Rain, thunder, and lightning stop
- Fog clears
- Skybox changes
- Music changes
- Every faced tree becomes faceless
- Golden Pathway remains in Continue Playing


---

# 20. Ordered Codex Task Sequence

1. Audit the Grace Garden repository without changing files.
2. Create a protected Dark Forest branch and rollback point.
3. Add this Design Bible and approved images.
4. Create the separate Dark Forest Godot project.
5. Import verified reusable Grace Garden systems.
6. Implement GameState and full New Game reset.
7. Implement the new 10 HP player health system.
8. Block out nine zones and boss arena.
9. Implement storm sky, fog, rain, thunder, and lightning.
10. Import tree assets and register faced trees with RestorationManager.
11. Reuse the fragment system and place all ten fragments.
12. Implement Dark Smoke barriers and zone counters.
13. Create, rig, animate, and implement Shadow Wisps.
14. Implement opening portal, map, arrival menu, and tutorial scenes.
15. Implement Golden Light Orb for both normal and Holy Warrior animations.
16. Implement player code and Circle of Light.
17. Import, rig, and animate Chibi Devil.
18. Implement boss prerequisites, healing, phases, smoke, and reinforcements.
19. Implement Holy Spirit Bird’s final attack and the tree-hole ending.
20. Implement complete environmental restoration and music transition.
21. Implement Golden Pathway, map release, Victory Cheer, and completion menu.
22. Implement Continue Playing.
23. Optimize GLBs, skyboxes, weather, AI, particles, and mobile controls.
24. Complete desktop and mobile testing.
25. Export and deploy to Netlify.
26. Connect the Grace Garden portal and validate the return route.


---

# 21. Creative Direction

The emotional journey is:

Curiosity -> Discovery -> Responsibility -> Courage -> Hope -> Victory -> Peace

Before restoration, the world is stormy, cool, crimson, foggy, and corrupted. After restoration, it is clear, warm, golden, peaceful, and hopeful.

Animation should remain expressive, charming, and slightly exaggerated rather than overly realistic.

Holy Spirit Bird is a faithful Helper, never a disposable sidekick. Chibi Milton is not flawless; his willingness to learn and choose God’s wisdom is the real victory. Chibi Devil should be intimidating enough to create conflict but never so frightening that the game becomes traumatic.

## Design Motto

> **Every world begins with grace, every journey is transformed by God’s Word, and every victory points back to Him.**


---

# 22. Design Decision Log

## DF-001 - Separate Web Project
**Decision:** Dark Forest is a separate Godot web build and Netlify site.  
**Reason:** Smaller builds, independent updates, reduced regression risk, and better browser performance.

## DF-002 - No Connected Save
**Decision:** No Grace Garden save or Patreon reward transfer.  
**Reason:** Each world is self-contained and has independent rewards.

## DF-003 - Zone Gating
**Decision:** The next zone opens only when all assigned fragments and Wisps are cleared.  
**Reason:** Prevents running to Zone 9, aggroing everything, or clearing multiple zones with Circle of Light.

## DF-004 - Circle of Light AoE
**Decision:** Circle of Light is centred on the player rather than fired forward.  
**Reason:** Better matches the approved concept, functions as meaningful crowd control, and feels distinct from Golden Light Orb.

## DF-005 - Weather Restoration
**Decision:** Rain, thunder, and lightning stop after Chibi Devil’s defeat.  
**Reason:** Makes restoration complete and emotionally visible.

## DF-006 - Faced Tree Replacement
**Decision:** Every faced tree becomes a faceless tree after victory.  
**Reason:** Visibly removes Chibi Devil’s influence throughout the entire map.

## DF-007 - Map Bookend
**Decision:** The Map of Human Plans appears in the opening and is released at the ending.  
**Reason:** Gives the spiritual theme a tangible visual symbol and clear narrative resolution.

## DF-008 - Music Transition
**Decision:** Music changes to `Holy Spirit My Trustworthy Guide.mp3` after victory.  
**Reason:** Reinforces the emotional shift from conflict to restoration and peace.


---

# Appendix A - Chibi Milton Universe Canon Bible

## Core Mission

Create joyful, Christ-centred, Scripture-based, family-friendly adventures that encourage players to trust God, love His Word, and walk in His grace.

## Canonical Characters

- **Chibi Milton:** Main protagonist, imperfect but teachable.
- **Holy Spirit Bird:** Faithful Helper, guide, healer, and encourager.
- **Chibi Devil:** Recurring antagonist representing temptation, lies, discouragement, stubbornness, and self-reliance.
- **Shadow Wisp Creatures:** Manifestations of darkness without individuality.

## Canonical Objects

- Golden Portal
- Living Scripture Fragments
- Map of Human Plans, exclusive to The Dark Forest

## Canonical Locations

- Grace Garden: Home, rest, fellowship, and grace
- The Dark Forest: Stubborn self-reliance restored through God’s Word, wisdom, and power

## Canonical Ending Pattern

1. Darkness is removed
2. Environment is restored
3. Chibi Milton reflects on what he learned
4. Holy Spirit Bird encourages him
5. Grace Garden remains home

## Legacy Statement

> Chibi Milton Universe exists to glorify Jesus Christ by creating joyful, wholesome, Christ-centred adventures that inspire children, families, and believers around the world to love God’s Word, trust His wisdom, and walk in His grace.