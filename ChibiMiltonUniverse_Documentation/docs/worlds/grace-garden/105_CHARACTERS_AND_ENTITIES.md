\---

title: Grace Garden Characters and Entities
document\_id: 105
status: VERIFIED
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
* 104\_WORLD\_LAYOUT\_AND\_LOCATIONS.md
* 106\_INTERACTIVE\_SYSTEMS.md
* 113\_IMMERSIVE\_DEVOTIONAL\_EXPERIENCE.md
implementation\_status: Active

\---

# Chibi Milton — Grace Garden

## Characters and Entities

## Purpose

This document defines the characters, companions, vehicles, collectibles, and major interactive entities used in Grace Garden.

It exists to preserve:

* Character canon
* Visual consistency
* Gameplay roles
* Behavioral expectations
* Relationships between entities
* Future compatibility with Dark Forest and other Chibi Milton Universe media

Exact scene names, model paths, animation libraries, skeleton structures, materials, scripts, and resource dependencies must be verified from the repository before technical changes.

\---

# Current Character Roster

Grace Garden currently centers on:

* Chibi Milton
* Futuristic Chibi Milton
* Holy Spirit Bird

Important non-character entities include:

* Futuristic Plane Vehicle
* Living Scripture Fragments
* Shiny Stars
* Benches
* Outdoor Bed
* Moving Platforms
* Scripture Sky text
* Planned Chibi Milton Devotional Book

\---

# Chibi Milton

Status: VERIFIED

## Role

Chibi Milton is the main playable character.

The player experiences Grace Garden through him.

He is the central playable identity of the Chibi Milton Universe game experience.

## Canon Appearance

Required qualities:

* Black hair
* No spectacles unless Milton explicitly approves a special variation
* Friendly and approachable face
* Chibi proportions
* Recognizable silhouette
* Clean and family-friendly appearance
* Default appearance remains available

## Personality

Chibi Milton should communicate:

* Curiosity
* Kindness
* Joy
* Courage
* Humility
* Teachability
* Faith
* Childlike wonder

He should not appear cruel, arrogant, frightening, or cynical.

## Gameplay Role

Chibi Milton can:

* Walk
* Run
* Jump
* Fall
* Swim
* Dive
* Sit
* Sleep
* Ride moving platforms
* Board and fly the Futuristic Plane
* Collect Living Scripture Fragments
* Collect Shiny Stars
* Use the Golden Orb ability when unlocked
* Participate in planned Sacred Focus Mode

## Animation Direction

Animations should feel:

* Expressive
* Playful
* Readable
* Family-friendly
* Appropriate for chibi proportions

Current or known animation uses include:

* Idle
* Walking
* Running
* Jumping
* Falling
* Landing
* Sitting
* Sleeping
* Swimming
* Diving
* Vehicle use
* Victory cheer or celebration

Do not replace working animations without checking all references.

\---

# Futuristic Chibi Milton

Status: VERIFIED

## Role

Futuristic Chibi Milton is an alternate premium costume.

## Unlock Method

Official Player Code:

`Future7`

The code is case-insensitive.

## Design Rule

The Futuristic costume:

* Adds optional supporter content
* Must preserve Chibi Milton’s recognizability
* Must not silently replace the default appearance
* Belongs to Grace Garden progression
* Must not automatically become Dark Forest progression

## Technical Notes

Before modifying the Futuristic model:

* Inspect skeleton compatibility
* Inspect animation compatibility
* Check material references
* Check player-code unlock logic
* Check save persistence
* Verify browser performance

\---

# Holy Spirit Bird

Status: VERIFIED

## Role

Holy Spirit Bird is Chibi Milton’s permanent companion.

The character is one of the defining visual and spiritual symbols of Grace Garden.

## Canon Appearance

Holy Spirit Bird must remain:

* White
* Dove-like
* Equipped with a halo
* Approximately one-third the size of Chibi Milton
* Without human arms
* Without human hands
* Animated using wings
* Gentle and expressive

## Personality

Holy Spirit Bird should communicate:

* Peace
* Wisdom
* Encouragement
* Comfort
* Guidance
* Patience
* Joy
* Love

The character should never appear cruel, demonic, frightening, or aggressive.

## Current Gameplay Role

Current verified role:

* Follows Chibi Milton
* Provides visual companionship
* Reinforces Grace Garden identity
* Represents spiritual guidance
* Supports the emotional atmosphere

Holy Spirit Bird is not a combat pet in Grace Garden.

## Planned Sacred Focus Mode Role

Status: PLANNED — APPROVED

During Sacred Focus Mode, Holy Spirit Bird will:

1. Remain in focus
2. Take off near Chibi Milton
3. Fly upward
4. Move in a zigzag writing path
5. Leave golden sparkles
6. Help devotional text materialize in the sky
7. Pause or rest near completed text where appropriate
8. Return to normal companion behavior after completion

The writing animation itself is part of the devotional experience.

The text should not appear instantly without Holy Spirit Bird’s visible participation.

## Audio Direction

Approved audio qualities may include:

* Gentle wing sounds
* Soft chimes
* Light sparkle sounds
* Peaceful movement cues

Avoid harsh screeches or aggressive flapping.

\---

# Chibi Milton and Holy Spirit Bird Relationship

Status: AUTHORITATIVE

Their relationship is:

* Trusted companionship
* Guidance without domination
* Encouragement
* Friendship
* Peaceful spiritual support

Holy Spirit Bird accompanies Chibi Milton rather than controlling him.

Their relationship is central to the emotional identity of Grace Garden.

\---

# Futuristic Plane Vehicle

Status: VERIFIED

## Role

The Futuristic Plane is a premium vehicle.

## Unlock Method

Official Player Code:

`Future7`

## Gameplay Functions

* Boarding
* Flight
* Ascending
* Descending
* Landing
* Exiting
* Aerial exploration
* Reaching elevated areas
* Searching for premium collectibles

## Design Direction

The plane should feel:

* Fun
* Futuristic
* Readable
* Family-friendly
* Easy to control

It should not feel like a realistic flight simulator.

## Entity Safety

Before modifying the plane:

* Check boarding trigger
* Check player attachment
* Check camera behavior
* Check mobile controls
* Check save unlock state
* Check collision
* Check landing behavior
* Check browser performance

\---

# Living Scripture Fragments

Status: VERIFIED

## Entity Type

Collectible devotional object.

## Current Total

10

## Purpose

* Reward exploration
* Encourage Scripture meditation
* Renew the mind through God’s Word
* Transform the environment
* Support Mind Rescuer

## Interaction Result

When collected:

1. The fragment disappears
2. Progress updates
3. A Scripture popup appears
4. The player closes the popup
5. The corresponding Scripture appears as glowing golden text in the sky
6. The text remains visible for the rest of the current run

## Related Achievement

**Mind Rescuer**

Requirement:

Collect all 10 Living Scripture Fragments.

## Entity Rules

Each fragment must maintain:

* Unique identity
* Correct verse mapping
* Correct save tracking
* Correct achievement progress
* Correct popup
* Correct sky-text output

\---

# Shiny Stars

Status: VERIFIED

## Entity Type

Premium exploration collectible.

## Current Total

10

## Unlock Requirement

Premium Player Code:

`Future7`

## Purpose

* Reward thorough exploration
* Encourage climbing and flying
* Add replay value
* Support premium supporter rewards

## Related Achievement

**Touch the Stars**

Requirement:

Collect all 10 Shiny Stars.

## Entity Rules

Each star must maintain:

* Unique tracking
* Correct collection state
* Correct save state
* Correct achievement progress
* Reachable placement
* Visible reward feedback

\---

# Benches

Status: VERIFIED

## Entity Type

Interactive environment prop.

## Current Total

2

## Gameplay Function

The player can sit.

## Purpose

* Encourage rest
* Encourage scenic appreciation
* Reinforce Grace Garden’s peaceful identity
* Support achievement progression

## Related Achievement

**Rest and Relax**

Requirement:

Sit on both benches.

## Entity Rules

Each bench must:

* Remain reachable
* Maintain a working interaction trigger
* Use the correct sitting alignment
* Track separately
* Count toward the achievement

\---

# Outdoor Bed

Status: VERIFIED

## Entity Type

Interactive environment prop.

## Current Gameplay Function

The player can lie down or sleep.

## Purpose

* Reinforce rest
* Support peaceful interaction
* Support achievement progression

## Related Achievement

**I Need a Nap**

Requirement:

Sleep on the outdoor bed at least once.

## Planned Sacred Focus Mode Function

The bed will support Chibi Milton’s resting pose during the devotional experience.

The Devotional Book should be placed near the bed without blocking the existing sleep interaction.

\---

# Moving Platforms

Status: VERIFIED

## Entity Type

Traversal object.

## Gameplay Function

* Carry the player
* Support vertical movement
* Provide platforming variety
* Lead to elevated collectibles or viewpoints

## Entity Rules

Moving platforms should:

* Remain predictable
* Avoid trapping the player
* Maintain safe collision
* Work with mobile controls
* Preserve collectible access

\---

# Scripture Sky Text

Status: VERIFIED

## Entity Type

World-space devotional presentation.

## Purpose

* Display collected Scripture
* Keep God’s Word visible during exploration
* Transform the sky into a devotional space
* Support Grace Garden’s signature identity

## Behavior

* Golden
* Glowing
* Large
* Readable
* Persistent for the current gameplay run

## Planned Expansion

Sacred Focus Mode will use the sky to display devotional text in frames.

Only the final devotional frame remains after the sequence ends.

\---

# Chibi Milton Devotional Book

Status: PLANNED — APPROVED

## Entity Type

Interactive devotional environment object.

## Proposed Source Asset

`Meshy\\\_AI\\\_Chibi\\\_Milton\\\_Devotion\\\_0715144248\\\_texture.glb`

## Purpose

* Entry point to the Immersive Devotional Experience
* Visual landmark near the outdoor bed
* Access to weekly devotional content
* Access to Read, Read in Sky, and Read to Me

## Approved Visual Effects

The book must receive:

* Soft golden emissive glow
* Floating golden particles
* Gentle pulsing light
* Controlled bloom
* Subtle page shimmer
* Optional slight hovering motion

The effects should enhance the model without hiding it.

## Approved Prompt

> Do you want to read through Chibi Milton’s Devotional Book?

Buttons:

* Yes
* No

## Entity Safety

Before implementation:

* Preserve the original GLB
* Inspect scale
* Inspect orientation
* Inspect pivot
* Inspect materials
* Inspect textures
* Inspect polygon count
* Add collision and interaction area carefully
* Test browser performance
* Test mobile readability
* Ensure it does not block the outdoor bed

\---

# Entity Classification Rules

Entities should be classified as:

* Character
* Companion
* Vehicle
* Collectible
* Interactive Prop
* Traversal Object
* UI Entity
* World-Space Text
* Visual Effect
* Planned Feature Entity

This helps keep scene and script responsibilities clear.

\---

# Future Compatibility

Future Chibi Milton Universe characters may include:

* White Angel
* Empowered White Angel
* Chibi White Angel
* Chibi Jesus
* Chibi Devil
* Horned Devil
* Mutated Horned Devil
* Black Dragon Demon
* Devil Dragon
* Nine-Headed Black Serpent Demon

These characters are not automatically part of Grace Garden.

They may exist in other worlds, comics, animations, or approved future events.

Their existence must not alter Grace Garden’s peaceful identity without explicit approval.

\---

# Character Canon Rules

## Chibi Milton

* Black hair
* No spectacles unless explicitly approved
* Friendly appearance
* Chibi proportions
* Default appearance remains available

## Holy Spirit Bird

* White dove-like body
* Halo
* Wings only
* No human arms
* No human hands
* Approximately one-third Chibi Milton’s size
* Gentle behavior

## Angels

* Male unless explicitly approved otherwise
* Strong, dignified, protective, and family-friendly

## Enemies and Demons

* Stylized
* Non-gory
* Family-friendly
* Visually intense only within approved limits

\---

# Asset and Entity Change Checklist

Before modifying a character or entity:

* \[ ] Identify every scene reference
* \[ ] Identify every script reference
* \[ ] Identify animation dependencies
* \[ ] Identify material dependencies
* \[ ] Identify save identifiers
* \[ ] Identify achievement dependencies
* \[ ] Identify interaction triggers
* \[ ] Preserve the original asset
* \[ ] Test mobile visibility
* \[ ] Test browser performance
* \[ ] Update the asset manifest
* \[ ] Update this document

\---

# Regression Checklist

* \[ ] Chibi Milton loads correctly
* \[ ] Default costume remains available
* \[ ] Futuristic costume unlocks correctly
* \[ ] Holy Spirit Bird follows correctly
* \[ ] Holy Spirit Bird scale is correct
* \[ ] Holy Spirit Bird has no human arms or hands
* \[ ] Plane boards correctly
* \[ ] Plane flies correctly
* \[ ] All 10 Scripture Fragments work
* \[ ] All 10 Shiny Stars work
* \[ ] Both benches work
* \[ ] Outdoor bed works
* \[ ] Moving platforms work
* \[ ] Scripture Sky remains readable
* \[ ] No entity is missing materials
* \[ ] No entity is missing textures
* \[ ] No entity is accidentally duplicated
* \[ ] Save-linked entities preserve progress
* \[ ] Planned devotional book does not block existing interactions

\---

# Codex Notes

Before changing characters or entities:

1. Read this file.
2. Inspect current scenes and imports.
3. Search all references.
4. Preserve source assets.
5. Avoid destructive mesh edits.
6. Keep world-specific logic isolated.
7. Test existing achievements.
8. Test premium unlocks.
9. Test mobile and browser builds.
10. Update documentation.

Do not infer canon from unused or experimental assets.

\---

# Related Documents

* `README.md`
* `100\\\_WORLD\\\_OVERVIEW.md`
* `102\\\_GAMEPLAY\\\_SYSTEMS.md`
* `104\\\_WORLD\\\_LAYOUT\\\_AND\\\_LOCATIONS.md`
* `106\\\_INTERACTIVE\\\_SYSTEMS.md`
* `113\\\_IMMERSIVE\\\_DEVOTIONAL\\\_EXPERIENCE.md`

\---

# Revision History

## Version 1.0

* Defined the Grace Garden character and entity roster.
* Recorded Chibi Milton, Futuristic Chibi Milton, Holy Spirit Bird, Plane, collectibles, props, and planned Devotional Book.
* Added future compatibility characters and canon rules.

