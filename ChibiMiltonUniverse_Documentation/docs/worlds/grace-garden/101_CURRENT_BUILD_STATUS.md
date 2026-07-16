\---

title: Grace Garden Current Build Status
document\_id: 101
status: VERIFIED
version: 1.0
owner: Milton Goh
last\_updated: 2026-07
applies\_to:

* Chibi Milton — Grace Garden
priority: Critical
related\_documents:
* README.md
* 100\_WORLD\_OVERVIEW.md
* 102\_GAMEPLAY\_SYSTEMS.md
* 107\_COLLECTIBLES\_AND\_PROGRESSION.md
* 108\_SAVE\_DATA\_AND\_PERSISTENT\_STATE.md
* 113\_IMMERSIVE\_DEVOTIONAL\_EXPERIENCE.md
implementation\_status: Active

\---

# Chibi Milton — Grace Garden

## Current Build Status

## Purpose

This document records what is currently implemented, partially implemented, planned, deprecated, or still unknown in Grace Garden.

Its purpose is to stop Codex and future developers from confusing:

* Released features
* Planned features
* Experimental ideas
* Old assumptions
* Future-world systems

This file should be updated whenever a major feature changes status.

\---

# Overall Project State

Grace Garden is:

* Released
* Publicly playable
* Browser-based
* Production foundation
* Actively maintained

Grace Garden is not a prototype to be freely restructured.

Working systems must be preserved unless Milton explicitly approves their replacement.

\---

# Core Gameplay Loop

Status: VERIFIED

Current player flow:

1. Launch the game.
2. Enter the title screen.
3. Optionally review the Background Story.
4. Optionally enter a Player Code.
5. Start the game.
6. Explore Grace Garden freely.
7. Interact with the environment.
8. Collect Living Scripture Fragments.
9. Collect Shiny Stars if premium content is unlocked.
10. Unlock achievements.
11. Use the Futuristic Plane if unlocked.
12. Continue exploring at the player’s own pace.

Grace Garden intentionally does not use a combat-focused core loop.

\---

# Title Screen

Status: VERIFIED

The current title screen includes:

* Start Game
* Background Story
* Enter Player Code
* Settings
* Credits

The title screen presents Grace Garden as a peaceful, family-friendly Christian exploration game.

The existing UI flow should remain stable.

\---

# Player Controller

Status: VERIFIED

Implemented capabilities include:

* Walking
* Running
* Jumping
* Falling
* Landing
* Swimming
* Diving
* Interaction with selected world objects
* Vehicle use
* Character animation state changes

The player controller is a critical production system.

Changes require regression testing across desktop, mobile, and browser builds.

\---

# Camera

Status: VERIFIED

The current third-person camera supports exploration.

It should:

* Keep Chibi Milton visible
* Support mobile and desktop use
* Avoid excessive clipping
* Remain comfortable during movement
* Preserve readability during vehicle use

Exact implementation details must be confirmed from the repository before technical changes.

\---

# Holy Spirit Bird

Status: VERIFIED

Holy Spirit Bird exists as Chibi Milton’s permanent companion.

Current role:

* Visual companion
* Spiritual symbol
* Emotional support
* World identity
* Guidance presence

Holy Spirit Bird is not an enemy or combat pet in Grace Garden.

Future approved behavior includes participation in Sacred Focus Mode.

\---

# Open Exploration

Status: VERIFIED

Players can freely explore the Grace Garden map.

There are no enemies in the current Grace Garden experience.

There is no mandatory linear quest before exploration begins.

\---

# Bench Interactions

Status: VERIFIED

Current count:

2 benches

The player can sit on both benches.

Related achievement:

**Rest and Relax**

Requirement:

Sit on all benches on the map.

\---

# Outdoor Bed Interaction

Status: VERIFIED

The player can lie down and sleep on the outdoor bed.

Related achievement:

**I Need a Nap**

Requirement:

Sleep on the outdoor bed at least once.

The bed will also be used by the planned Sacred Focus Mode unless implementation constraints require an approved alternative.

\---

# Swimming

Status: VERIFIED

The player can enter water and swim.

Swimming is part of the normal exploration experience.

\---

# Diving

Status: VERIFIED

The player can dive underwater.

Related achievement:

**Deep Diver**

Requirement:

Touch the bottom of the riverbed.

\---

# Moving Platforms

Status: VERIFIED

Moving platforms support vertical traversal and access to elevated areas.

They may also support collectible placement and scenic exploration.

\---

# Futuristic Plane Vehicle

Status: VERIFIED

The Futuristic Plane can be unlocked through the premium Player Code.

Verified control concepts include:

* Board
* Fly
* Ascend
* Descend
* Land
* Exit

The plane is a premium traversal reward and a major exploration feature.

\---

# Living Scripture Fragments

Status: VERIFIED

Current total:

10

Interaction flow:

1. Player touches a fragment.
2. The fragment disappears.
3. Collection progress updates.
4. A Scripture popup appears.
5. The player reads the verse.
6. The player closes the popup.
7. The corresponding Scripture appears as glowing golden text in the sky.
8. The Scripture remains visible for the rest of the current gameplay run.

Completion achievement:

**Mind Rescuer**

Requirement:

Collect all 10 Living Scripture Fragments.

\---

# Scripture Sky

Status: VERIFIED

Collected Scriptures appear as glowing golden text in the sky.

This is one of Grace Garden’s signature systems.

The text remains visible during the current gameplay run.

It should not be treated as a temporary notification-only system.

\---

# Shiny Stars

Status: VERIFIED

Current total:

10

The Shiny Stars system is unlocked through the premium Player Code.

Completion achievement:

**Touch the Stars**

Requirement:

Collect all 10 Shiny Stars in Grace Garden.

\---

# Achievement System

Status: VERIFIED

Grace Garden currently contains eight verified achievements.

## Leap of Faith

Unlock requirement:

Fall off the edge of the world one time.

## Deep Diver

Unlock requirement:

Touch the bottom of the riverbed.

## Rest and Relax

Unlock requirement:

Sit on both benches.

Progress target:

2 of 2 benches.

## Garden Explorer

Unlock requirement:

Spend 5 minutes playing in Grace Garden.

## Mind Rescuer

Unlock requirement:

Collect all 10 Living Scripture Fragments.

## Touch the Stars

Unlock requirement:

Collect all 10 Shiny Stars.

## Chibi Milton Universe Supporter

Unlock requirement:

Unlock the Futuristic Costume and Futuristic Plane Vehicle in Grace Garden.

## I Need a Nap

Unlock requirement:

Sleep on the outdoor bed at least once.

Achievement persistence and exact implementation paths must be verified from the project.

\---

# Premium Player Code System

Status: VERIFIED

Official code:

`Future7`

The code is case-insensitive.

The code unlocks:

* Futuristic Chibi Milton costume
* Futuristic Plane Vehicle
* Shiny Stars mini-game
* Two paid-member achievement badges
* Golden Orb ability

Premium unlocks should remain available after successful redemption according to the current Grace Garden save behavior.

\---

# Futuristic Chibi Milton Costume

Status: VERIFIED

The premium code unlocks an alternate Futuristic Chibi Milton appearance.

The alternate costume must not permanently replace the default appearance.

\---

# Golden Orb Ability

Status: VERIFIED

The premium Player Code unlocks the Golden Orb ability.

In Grace Garden, it is an optional premium bonus.

It is not required to complete the base exploration experience.

Dark Forest may use a separate combat implementation and separate progression.

\---

# Victory Animation

Status: VERIFIED

Chibi Milton has a celebration or victory-cheer animation.

Potential uses include:

* Achievement celebration
* Completion moments
* Future cutscenes
* End-of-feature sequences

Do not delete or replace this animation without checking all references.

\---

# Browser Deployment

Status: VERIFIED

Grace Garden is deployed as a browser game.

Primary public address:

`garden.miltongoh.net`

Web compatibility remains a core requirement.

\---

# Mobile Controls

Status: VERIFIED, REQUIRES CONTINUED REGRESSION TESTING

Grace Garden supports mobile touch controls.

Known historical risk areas have included:

* Missing joystick or jump UI
* Inverted joystick direction
* Device-specific UI scaling
* Audio not starting correctly
* Controls behaving differently on specific devices

Mobile testing must remain part of every major release.

\---

# Save Data

Status: VERIFIED AT DESIGN LEVEL; TECHNICAL DETAILS REQUIRE REPOSITORY INSPECTION

Grace Garden maintains its own save data.

It does not share a save database with Dark Forest.

Grace Garden save responsibilities include:

* Achievement progress
* Living Scripture Fragment progress
* Shiny Star progress
* Premium unlocks
* Relevant settings or preferences

Exact save file names, paths, field names, and migration behavior must be confirmed from the repository.

\---

# Audio

Status: VERIFIED

Grace Garden uses peaceful background music and ambient audio.

The current music identity is connected to:

**“Holy Spirit My Trustworthy Guide”**

Browser autoplay behavior and mobile audio remain important technical considerations.

\---

# Visual Atmosphere

Status: VERIFIED

Grace Garden uses:

* Golden-hour lighting
* Warm sky tones
* Bright, peaceful scenery
* Golden Scripture text
* Family-friendly stylized visuals

Future lighting improvements must preserve the world’s identity.

\---

# Immersive Devotional Experience

Status: PLANNED — APPROVED HIGH PRIORITY

The next major Grace Garden feature is the Immersive Devotional Experience.

Its signature mode is:

**Sacred Focus Mode**

Approved elements include:

* Interactive Chibi Milton Devotional Book
* Golden glow and particle effects
* Exact Yes/No confirmation prompt
* Weekly content
* Read
* Read in Sky
* Read to Me
* World blur and darkening
* Chibi Milton lying on the nearby bed
* Holy Spirit Bird writing in the sky
* Zigzag flight path
* Golden sparkle trail
* Audio ducking
* Narration support
* Final sky frame remaining for the current gameplay run

This feature is planned, not yet verified as implemented.

\---

# Dark Forest

Status: PRE-PRODUCTION / SEPARATE WORLD

Dark Forest is not currently part of the verified Grace Garden build.

It has separate documentation and must maintain:

* Separate save data
* Separate progression
* Separate achievements
* Separate collectibles
* Separate combat systems
* Separate deployment

Dark Forest mechanics must not be described as current Grace Garden features.

\---

# Systems Intentionally Not Present in Grace Garden

Status: VERIFIED BY DESIGN

Grace Garden currently does not include:

* Enemy combat
* Health bar
* Damage system
* Boss battles
* Dark corruption progression
* Zone-gated enemy clearing
* Dark Forest boss logic
* Dark Forest save data
* Dark Forest player-code progression

These belong to Dark Forest or future approved systems.

\---

# Partially Verified Areas

The following require direct repository inspection before technical modification:

* Exact scene paths
* Exact script paths
* Autoload names
* Save file name and format
* Input action names
* Analytics implementation
* Audio bus structure
* Achievement manager structure
* Player-code validation path
* Web export settings
* Resource dependencies
* Asset import settings
* Mobile UI node structure

Do not invent these details.

\---

# Known Risk Areas

Current and historical risk areas include:

* Achievement badges failing to load from saved player data
* Mobile UI missing on some devices
* Joystick direction issues
* Browser audio start restrictions
* Large GLB files
* Texture loss during optimization
* UI scaling on different screen sizes
* Save compatibility
* Broken resource references after reorganization
* Performance cost from particles, bloom, blur, and sky text

\---

# Stability Rules

Codex must preserve:

* Existing title-screen flow
* Existing player movement
* Existing camera behavior
* Swimming
* Diving
* Bench interaction
* Outdoor bed interaction
* Plane functionality
* Holy Spirit Bird companion behavior
* Living Scripture Fragment collection
* Scripture popup flow
* Scripture Sky
* Shiny Stars
* Achievement system
* Premium Player Code system
* Premium unlocks
* Grace Garden save behavior
* Browser deployment
* Mobile controls

Breaking existing gameplay to implement a new feature is not acceptable.

\---

# Verification Policy

Every feature should use one of these labels:

* AUTHORITATIVE
* VERIFIED
* PARTIALLY VERIFIED
* PLANNED
* IN DEVELOPMENT
* CONCEPT
* DEPRECATED
* UNKNOWN

A planned feature must not be presented as implemented.

A verified feature should not be removed without explicit approval.

\---

# Codex Checklist Before Updating This File

* \[ ] Inspect the current project
* \[ ] Confirm the feature exists
* \[ ] Confirm the player-visible behavior
* \[ ] Confirm save implications
* \[ ] Confirm mobile behavior where relevant
* \[ ] Confirm browser behavior where relevant
* \[ ] Update related documents
* \[ ] Record the revision

\---

# Related Documents

* `README.md`
* `100\\\_WORLD\\\_OVERVIEW.md`
* `102\\\_GAMEPLAY\\\_SYSTEMS.md`
* `107\\\_COLLECTIBLES\\\_AND\\\_PROGRESSION.md`
* `108\\\_SAVE\\\_DATA\\\_AND\\\_PERSISTENT\\\_STATE.md`
* `113\\\_IMMERSIVE\\\_DEVOTIONAL\\\_EXPERIENCE.md`

\---

# Revision History

## Version 1.0

* Recorded the verified Grace Garden production feature set.
* Documented all eight current achievements and unlock criteria.
* Separated implemented systems from planned Sacred Focus Mode and Dark Forest systems.
* Added stability rules and known risk areas.

