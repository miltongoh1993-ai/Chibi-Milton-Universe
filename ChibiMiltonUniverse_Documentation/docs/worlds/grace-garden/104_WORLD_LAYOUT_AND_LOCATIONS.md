\---

title: Grace Garden World Layout and Locations
document\_id: 104
status: PARTIALLY VERIFIED
version: 1.0
owner: Milton Goh
last\_updated: 2026-07
applies\_to:

* Chibi Milton — Grace Garden
priority: High
related\_documents:
* README.md
* 100\_WORLD\_OVERVIEW.md
* 102\_GAMEPLAY\_SYSTEMS.md
* 106\_INTERACTIVE\_SYSTEMS.md
* 107\_COLLECTIBLES\_AND\_PROGRESSION.md
* 113\_IMMERSIVE\_DEVOTIONAL\_EXPERIENCE.md
implementation\_status: Active

\---

# Chibi Milton — Grace Garden

## World Layout and Locations

## Purpose

This document defines the known physical structure, major landmarks, traversal routes, and location-specific gameplay functions of Grace Garden.

It is intended to help Codex and future developers understand:

* How the world is arranged
* Which landmarks support which systems
* Where important interactions occur
* How movement flows between areas
* Which parts of the map are safe to modify
* Which locations are connected to achievements, collectibles, and future features

The two uploaded Grace Garden walkthrough videos are considered important visual map references.

Exact coordinates, node names, transforms, collision shapes, and scene hierarchy must be verified from the Godot project before technical changes.

\---

# World Layout Philosophy

Grace Garden is designed as a peaceful open exploration world.

The player should be able to:

* Move freely
* Recognize important landmarks
* Discover elevated and hidden areas
* Return easily to central spaces
* Explore without a forced linear route
* Understand where interactive objects belong

The map should feel coherent rather than fragmented.

Future additions should strengthen the world without making navigation cluttered or confusing.

\---

# Overall World Structure

Grace Garden contains connected exploration areas rather than isolated levels.

Known world features include:

* Player spawn area
* Central garden spaces
* Open grassy areas
* Trees and flowers
* River and riverbed
* Benches
* Outdoor bed
* Moving platforms
* Elevated areas
* Futuristic Plane area
* Collectible locations
* Scripture Sky viewing space
* World boundaries
* Future devotional book location
* Future portal or expansion connection points

The current world does not require loading screens between these Grace Garden areas.

\---

# Spawn Area

Status: VERIFIED AT DESIGN LEVEL

Purpose:

* Establish the first impression
* Orient the player
* Introduce the world atmosphere
* Place Chibi Milton and Holy Spirit Bird safely
* Provide easy access to nearby exploration

Requirements:

* Safe
* Bright
* Clear
* Free from immediate hazards
* Readable on mobile
* Suitable for first-time players

The spawn location should not place the player inside geometry, water, or moving objects.

\---

# Central Garden

Status: VERIFIED AT DESIGN LEVEL

The central garden functions as the visual and emotional heart of the map.

Expected qualities:

* Open pathways
* Grass
* Trees
* Flowers
* Peaceful scenery
* Strong visibility
* Easy navigation
* Access to multiple directions

The central area should remain uncluttered enough for comfortable movement and camera control.

\---

# River and Water Area

Status: VERIFIED

Purpose:

* Swimming
* Diving
* Exploration
* Scenic atmosphere
* Achievement progression

Related achievement:

**Deep Diver**

Requirement:

Touch the bottom of the riverbed.

The water area must support:

* Safe entry
* Safe exit
* Clear camera behavior
* Reliable transition between land and swimming
* Reliable underwater movement
* A reachable riverbed

Do not alter the riverbed depth or collision in a way that makes Deep Diver unobtainable.

\---

# Riverbed

Status: VERIFIED

The riverbed is an achievement-related location.

Gameplay function:

* Supports diving
* Triggers or contributes to Deep Diver
* Encourages underwater exploration

Regression risk:

Changes to terrain, collision, water level, or trigger placement may break the achievement.

\---

# Bench Locations

Status: VERIFIED

Current count:

2 benches

Each bench is an interactive rest location.

Gameplay function:

* Sitting interaction
* Peaceful environmental appreciation
* Achievement progression

Related achievement:

**Rest and Relax**

Requirement:

Sit on both benches.

Both benches must remain:

* Reachable
* Interactable
* Distinctly tracked
* Counted correctly
* Free from obstruction

Moving or replacing a bench requires verifying its interaction identifier and achievement tracking.

\---

# Outdoor Bed Location

Status: VERIFIED

The outdoor bed is a relaxation location.

Gameplay function:

* Sleep or lie-down interaction
* Unlock I Need a Nap
* Reinforce the world’s rest theme

Related achievement:

**I Need a Nap**

Requirement:

Sleep on the outdoor bed at least once.

Approved future function:

The bed is intended to support Sacred Focus Mode by allowing Chibi Milton to lie down while devotional text is written in the sky.

The devotional book should be placed near enough to the bed for the experience to feel spatially connected.

\---

# Future Devotional Book Area

Status: PLANNED — APPROVED

The Chibi Milton Devotional Book will become a major interactive landmark.

Approved requirements:

* Use the supplied devotional book GLB
* Position it near the outdoor bed
* Make it visually noticeable
* Add soft golden glow
* Add floating golden particles
* Add gentle page shimmer
* Add controlled bloom
* Maintain sufficient space for player approach
* Avoid obstructing existing bed interaction
* Preserve camera readability
* Provide a clean interaction radius

The area should feel sacred, peaceful, inviting, and naturally integrated into Grace Garden.

\---

# Moving Platforms

Status: VERIFIED

Purpose:

* Vertical exploration
* Access to elevated areas
* Collectible placement
* Platforming variety
* Scenic viewpoints

Moving platforms should remain:

* Predictable
* Reachable
* Forgiving
* Visible
* Mobile-friendly

Changes to speed, route, collision, or timing may affect collectible accessibility.

\---

# Elevated Areas

Status: VERIFIED

Grace Garden contains elevated areas that reward exploration.

Possible functions include:

* Scenic viewpoints
* Living Scripture Fragment placement
* Shiny Star placement
* Plane access
* Moving-platform destinations
* Hidden exploration

Elevated locations should remain visually readable from the ground where practical.

\---

# Futuristic Plane Area

Status: VERIFIED

Purpose:

* Plane access
* Boarding
* Takeoff
* Landing
* Premium exploration

The plane area should provide:

* Enough space for boarding
* Clear takeoff path
* Clear landing path
* Minimal collision traps
* Good camera visibility
* Safe player exit

The plane should not spawn inside props or inaccessible terrain.

\---

# Plane Flight Space

Status: VERIFIED

The sky and open airspace support the Futuristic Plane.

Flight should allow the player to:

* View Grace Garden from above
* Reach elevated areas
* Search for Shiny Stars
* Enjoy Scripture in the sky
* Return safely to land

Future sky text must not create invisible collision or obstruct controls.

\---

# Living Scripture Fragment Locations

Status: VERIFIED AT SYSTEM LEVEL; EXACT POSITIONS REQUIRE PROJECT INSPECTION

Current total:

10

Placement principles:

* Encourage exploration
* Remain fair and discoverable
* Use varied elevation
* Support land, platform, and scenic discovery
* Avoid impossible or frustrating placement
* Remain collectible on mobile controls

Each fragment location must preserve:

* Unique identity
* Collection trigger
* Save tracking
* Popup behavior
* Scripture Sky behavior

A future annotated collectible map is recommended.

\---

# Shiny Star Locations

Status: VERIFIED AT SYSTEM LEVEL; EXACT POSITIONS REQUIRE PROJECT INSPECTION

Current total:

10

Placement principles:

* Reward thorough exploration
* Encourage climbing
* Encourage flying
* Support premium replay value
* Remain obtainable
* Avoid collision traps

Each star location must preserve:

* Unique tracking
* Save progress
* Achievement progress
* Visibility appropriate to intended challenge

A future annotated star map is recommended.

\---

# Scripture Sky Viewing Space

Status: VERIFIED

The open sky is a core gameplay and presentation space.

It displays:

* Collected Scripture
* Golden glowing text
* Future devotional frames
* Final persistent Sacred Focus Mode frame

Sky text should:

* Remain readable from important resting and viewing locations
* Avoid clipping into terrain
* Avoid overlapping excessively
* Avoid blocking player navigation
* Remain performant in browser builds

The outdoor bed and devotional book area should have a strong viewing angle toward the sky text.

\---

# World Boundaries

Status: VERIFIED

Grace Garden has playable boundaries.

Falling beyond the world triggers safe recovery.

Related achievement:

**Leap of Faith**

Requirement:

Fall off the edge of the world one time.

Boundary changes must preserve:

* Safe respawn
* Achievement trigger
* No permanent falling loops
* No inaccessible respawn location
* No save corruption

\---

# Scenic Landmarks

Status: PARTIALLY VERIFIED

Known scenic elements include:

* Golden-hour sky
* Rainbow
* Water
* Trees
* Flowers
* Open garden spaces
* Elevated platforms
* Scripture-filled sky

These landmarks help players orient themselves and reinforce Grace Garden’s identity.

Exact landmark names and positions should be added after repository and walkthrough review.

\---

# Exploration Flow

Grace Garden uses natural exploration rather than a mandatory route.

A common player flow may include:

1. Spawn
2. Explore central garden
3. Discover a bench
4. Approach the river
5. Swim or dive
6. Find moving platforms
7. Reach elevated collectibles
8. Use the outdoor bed
9. Unlock premium content
10. Board the plane
11. Search the sky and elevated areas
12. Continue collecting Scripture and stars

This flow is descriptive, not mandatory.

\---

# Visual Map References

Recommended repository locations:

```text
references/videos/grace-garden-walkthrough-01.mp4
references/videos/grace-garden-walkthrough-02.mp4
```

These videos should be treated as visual evidence for:

* Relative landmark positions
* Traversal routes
* Elevation changes
* Natural player flow
* World scale
* Collectible access
* Plane navigation
* Bed and bench locations

If the videos are added under different names, update this document.

\---

# Recommended Future Map Files

Create when practical:

```text
references/diagrams/world-map-overview.png
references/diagrams/living-scripture-fragment-map.png
references/diagrams/shiny-star-map.png
references/diagrams/achievement-location-map.png
references/diagrams/sacred-focus-mode-location.png
```

These should be annotated rather than decorative.

\---

# Landmark Index

|Landmark|Primary Purpose|Related Systems|
|-|-|-|
|Spawn Area|Player entry and orientation|Player spawn, camera, world load|
|Central Garden|Main exploration hub|Navigation, atmosphere|
|River|Swimming and diving|Water movement|
|Riverbed|Underwater achievement|Deep Diver|
|Bench 1|Sitting interaction|Rest and Relax|
|Bench 2|Sitting interaction|Rest and Relax|
|Outdoor Bed|Sleep interaction|I Need a Nap, Sacred Focus Mode|
|Devotional Book Area|Planned devotional entry|Sacred Focus Mode|
|Moving Platforms|Vertical traversal|Collectibles, exploration|
|Elevated Areas|Scenic and collectible access|Scripture Fragments, Shiny Stars|
|Plane Area|Vehicle access|Futuristic Plane|
|Open Sky|Scripture and devotional display|Scripture Sky, Sacred Focus Mode|
|World Edge|Safe fall and recovery|Leap of Faith|

\---

# Expansion Rules

Future additions may include:

* New peaceful activities
* New devotional interactions
* New collectibles
* New achievements
* Seasonal decorations
* Portal access
* Additional Scripture content

New additions must not:

* Block existing routes
* Hide existing interactions
* Make achievements unobtainable
* Reduce mobile readability
* Overcrowd the map
* Break plane flight
* Damage the world’s peaceful identity
* Merge Dark Forest content into Grace Garden

\---

# Location Change Checklist

Before moving or replacing a world object:

* \[ ] Identify all scripts attached
* \[ ] Identify achievement references
* \[ ] Identify save identifiers
* \[ ] Identify collectible index
* \[ ] Identify interaction area
* \[ ] Check collision
* \[ ] Check navigation
* \[ ] Check mobile access
* \[ ] Check camera visibility
* \[ ] Check plane access
* \[ ] Check sky text visibility
* \[ ] Update map documentation

\---

# Regression Checklist

* \[ ] Spawn works
* \[ ] Player is not trapped
* \[ ] River remains accessible
* \[ ] Riverbed remains reachable
* \[ ] Deep Diver remains obtainable
* \[ ] Both benches remain reachable
* \[ ] Rest and Relax remains obtainable
* \[ ] Outdoor bed remains usable
* \[ ] I Need a Nap remains obtainable
* \[ ] Moving platforms remain usable
* \[ ] Elevated collectibles remain reachable
* \[ ] Plane can take off
* \[ ] Plane can land
* \[ ] All 10 Scripture Fragments remain collectible
* \[ ] All 10 Shiny Stars remain collectible
* \[ ] Scripture remains readable in the sky
* \[ ] Leap of Faith still triggers correctly
* \[ ] Respawn works
* \[ ] Mobile controls remain usable
* \[ ] No new collision traps are introduced
* \[ ] Devotional Book placement does not block existing gameplay

\---

# Codex Notes

Before editing the Grace Garden map:

1. Inspect the scene tree.
2. Review both walkthrough videos.
3. Identify all achievement-related locations.
4. Identify every collectible transform.
5. Identify interaction triggers.
6. Create a Git checkpoint.
7. Make changes incrementally.
8. Test on desktop and mobile.
9. Test the plane.
10. Update this document and any annotated maps.

Do not reposition multiple critical landmarks in one unreviewed change.

\---

# Related Documents

* `README.md`
* `100\\\_WORLD\\\_OVERVIEW.md`
* `102\\\_GAMEPLAY\\\_SYSTEMS.md`
* `106\\\_INTERACTIVE\\\_SYSTEMS.md`
* `107\\\_COLLECTIBLES\\\_AND\\\_PROGRESSION.md`
* `113\\\_IMMERSIVE\\\_DEVOTIONAL\\\_EXPERIENCE.md`

\---

# Revision History

## Version 1.0

* Established the known Grace Garden world layout and landmark functions.
* Added achievement-sensitive location rules.
* Added the planned devotional book area near the outdoor bed.
* Added visual-map reference guidance and regression checks.

