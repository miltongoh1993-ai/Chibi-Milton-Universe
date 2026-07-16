---
title: Project State
document_id: 020
status: AUTHORITATIVE
version: 1.0
owner: Milton Goh
last_updated: 2026-07
applies_to:
  - Entire Chibi Milton Universe Repository
priority: Critical
related_documents:
  - 000_UNIVERSE_CANON.md
  - 001_DEVELOPMENT_STANDARDS.md
  - 010_AI_DEVELOPER_START_HERE.md
  - worlds/grace-garden/100_WORLD_OVERVIEW.md
  - worlds/grace-garden/113_IMMERSIVE_DEVOTIONAL_EXPERIENCE.md
implementation_status: Active
---

# Chibi Milton Universe Project State

## Purpose

This document records the current state of the Chibi Milton Universe repository as of July 2026.

It exists to give developers, Codex sessions, collaborators, and future licensees an immediate understanding of:

- What has already been released
- What is currently being built
- What is planned next
- Which systems are stable
- Which systems must remain independent
- Which documentation already exists
- Which priorities must not be confused

This document should be updated whenever a major milestone changes status.

---

# Current Stable World

## Grace Garden

Status:

- Released
- Publicly playable
- Production foundation
- Browser-based
- Actively maintained

Grace Garden is the peaceful home world of the Chibi Milton Universe.

It is not a temporary prototype.

It establishes:

- Chibi Milton as the playable character
- Holy Spirit Bird as the companion
- The visual identity of the game universe
- The current movement and exploration systems
- The title screen and player-code flow
- Collectibles
- Achievements
- Premium unlocks
- Scripture-based environmental storytelling
- Browser and mobile deployment requirements

Future work must preserve Grace Garden.

---

# Grace Garden Public Access

Primary playable URL:

`garden.miltongoh.net`

Grace Garden is hosted as a browser game and must remain compatible with web deployment.

The repository documentation should treat the current playable experience as the production baseline.

---

# Grace Garden Core Features

The current Grace Garden build includes:

- Third-person Chibi Milton exploration
- Holy Spirit Bird companion
- Walking
- Running
- Jumping
- Swimming
- Diving
- Sitting on benches
- Sleeping on the outdoor bed
- Moving platforms
- Futuristic Plane Vehicle
- Living Scripture Fragments
- Scripture popup display
- Golden Scripture text appearing in the sky
- Shiny Stars
- Achievement system
- Premium Player Code system
- Futuristic Chibi Milton costume
- Futuristic Plane unlock
- Golden Orb ability
- Mobile controls
- Browser deployment

These systems must remain functional during future development.

---

# Current Grace Garden Achievements

Grace Garden currently contains eight verified achievements:

1. Leap of Faith
2. Deep Diver
3. Rest and Relax
4. Garden Explorer
5. Mind Rescuer
6. Touch the Stars
7. Chibi Milton Universe Supporter
8. I Need a Nap

Achievement requirements are documented in the Grace Garden documentation set.

---

# Current Grace Garden Collectibles

## Living Scripture Fragments

Current total:

10

Behavior:

1. The player collects a fragment.
2. The fragment disappears.
3. Progress updates.
4. A Scripture popup appears.
5. The player closes the popup.
6. The corresponding Scripture appears as glowing golden text in the sky.
7. The text remains readable throughout the rest of that gameplay run.

Completion achievement:

Mind Rescuer

## Shiny Stars

Current total:

10

Completion achievement:

Touch the Stars

The Shiny Stars system is part of the premium Grace Garden experience.

---

# Current Premium Player Code

Official code:

`Future7`

The code is case-insensitive.

It unlocks:

- Futuristic Chibi Milton costume
- Futuristic Plane Vehicle
- Shiny Stars collection mini-game
- Two paid-member achievement badges
- Golden Orb shooting ability

Premium unlocks belong to Grace Garden and must not silently become Dark Forest progression.

---

# Immediate Development Sprint

## Immersive Devotional Experience

Status:

- Approved
- High priority
- Ready for implementation
- Grace Garden feature

The signature mode is called:

**Sacred Focus Mode**

This is the immediate major feature to build on the new laptop before full Dark Forest implementation begins.

---

# Sacred Focus Mode Approved Vision

The player approaches the interactive Chibi Milton Devotional Book.

The book must be visually enhanced with:

- Soft golden emissive glow
- Floating golden particles
- Gentle pulsing light
- Controlled bloom
- Subtle page shimmer
- Optional slight hovering motion

The approved interaction prompt is:

**“Do you want to read through Chibi Milton’s Devotional Book?”**

Buttons:

- Yes
- No

Selecting Yes opens the devotional experience.

Selecting No closes the prompt and returns control to the player.

---

# Sacred Focus Mode Content Schedule

Content rotates weekly.

Do not implement daily content rotation unless Milton explicitly changes this requirement.

Approved content categories may include:

- Weekly Devotional
- Sermon Notes
- Articles
- Bible Studies
- Testimonies
- Archive

The initial implementation should remain modular so content can be updated without rewriting the feature.

---

# Sacred Focus Mode Reading Options

Approved modes:

- Read
- Read in Sky
- Read to Me

## Read

Displays the devotional in a readable interface.

## Read in Sky

Activates Sacred Focus Mode.

## Read to Me

Plays narration with appropriate playback controls.

---

# Sacred Focus Mode Visual Flow

When Sacred Focus Mode begins:

1. Chibi Milton lies on the nearby makeshift bed.
2. Holy Spirit Bird remains visible and in focus.
3. The devotional book remains visible and in focus.
4. The sky text remains visible and in focus.
5. The rest of the world gently darkens and blurs.
6. The sky shifts toward a peaceful twilight-blue mood.
7. Golden devotional text becomes the main visual focus.
8. Holy Spirit Bird flies in a zigzag writing path.
9. Golden sparkles trace the path.
10. Text appears in readable frames.
11. The final frame remains in the sky after the mode ends.
12. That final frame remains visible for the rest of the current gameplay run unless replaced by another devotional.

Only the final frame persists.

Earlier frames do not remain stacked in the sky.

---

# Sacred Focus Mode Audio Flow

During Sacred Focus Mode:

- Background music fades to approximately 30 percent
- Ambient birds, wind, leaves, and water remain audible
- Narration becomes the dominant audio source when enabled
- UI sounds remain subtle
- Music returns gradually after the experience ends

The experience should feel peaceful, intimate, and spiritually reflective.

---

# Sacred Focus Mode Success Criteria

The feature is successful when:

- The player naturally wants to remain in the experience
- Devotional text is highly readable
- Holy Spirit Bird’s writing animation feels beautiful and intentional
- The world blur increases focus without becoming disorienting
- Audio transitions are smooth
- The final sky frame remains visible correctly
- Existing Grace Garden systems remain intact
- Mobile and browser performance remain acceptable

---

# Devotional Book Asset

Proposed source model:

`Meshy_AI_Chibi_Milton_Devotion_0715144248_texture.glb`

This file is a proposed production asset.

Before implementation, Codex should inspect:

- Scale
- Orientation
- Pivot
- Materials
- Texture quality
- Geometry complexity
- Browser performance
- Collision needs
- Interaction placement

Do not destructively modify the only copy.

Preserve the original source asset.

---

# Dark Forest Status

## Dark Forest

Status:

- Pre-production
- Comprehensive documentation already exists
- Separate world
- Separate browser build
- Separate save data
- Next major world after Sacred Focus Mode reaches a stable state

Dark Forest should not be treated as a scene inside Grace Garden.

It is a separate standalone world that shares engineering patterns where practical.

---

# Existing Dark Forest Documentation

The repository already contains Dark Forest documentation under:

`docs/dark-forest`

Preserve all existing files.

Do not overwrite, rename, delete, flatten, or relocate them without explicit approval.

If the repository is reorganized into `docs/worlds/dark-forest`, perform the move only after:

1. Creating a Git checkpoint
2. Preserving file history where practical
3. Verifying all files are retained
4. Updating references
5. Receiving Milton’s approval

---

# Dark Forest Core Architecture

Dark Forest has:

- Independent progression
- Independent achievements
- Independent collectibles
- Independent combat systems
- Independent boss progression
- Independent save data
- Independent player-code system where applicable
- Independent web deployment

Grace Garden and Dark Forest may use similar framework patterns but must not share a save database.

---

# Save Architecture

## Grace Garden

Independent save data.

Contains Grace Garden-specific:

- Achievements
- Living Scripture Fragment progress
- Shiny Star progress
- Premium unlocks
- Settings where applicable

## Dark Forest

Independent save data.

Contains Dark Forest-specific:

- Zone progress
- Enemy progress
- Boss progress
- Collectibles
- Achievements
- Player-code unlocks where applicable

## Rule

Shared save architecture is encouraged.

Shared player progression is prohibited.

---

# Shared Framework Direction

Potentially reusable systems include:

- Character controller
- Camera
- Input abstraction
- UI framework
- Audio framework
- Analytics framework
- Scene loading
- Transition handling
- Settings framework
- Save framework pattern

Shared systems must remain modular and world-agnostic.

World-specific logic remains inside each world.

---

# Current Repository Documentation Milestone

The current documentation effort is building:

- Universe canon
- Development standards
- Art style guide
- Audio style guide
- AI onboarding
- Project state
- Grace Garden design bible
- Grace Garden technical bible
- Immersive Devotional Experience specification
- Shared framework references

Existing Dark Forest documentation remains in place.

---

# Current Documentation Priority

Complete the Grace Garden documentation package before switching laptops.

The new Codex environment should be able to understand:

- What Grace Garden already contains
- What must not be broken
- How Sacred Focus Mode should work
- How Dark Forest differs
- Why save data must remain separate
- Which systems may be shared
- Which assets and references are approved

---

# Current Development Order

Approved sequence:

1. Complete repository documentation baseline
2. Move or merge the documentation into the repository
3. Create a Git checkpoint
4. Set up the project on the new laptop
5. Implement the Immersive Devotional Experience
6. Stabilize and document Sacred Focus Mode
7. Begin full Dark Forest implementation
8. Continue expanding the Chibi Milton Universe

---

# Do Not Do Yet

Unless Milton explicitly changes priority, do not:

- Merge Grace Garden and Dark Forest saves
- Replace Grace Garden with Dark Forest
- Begin speculative future-world implementation
- Add unapproved future-world names to official documentation
- Delete Grace Garden systems
- Aggressively optimize assets without backups
- Overwrite existing Dark Forest documentation
- Treat Sacred Focus Mode as daily content
- Remove the final sky-frame persistence rule

---

# Current Risk Areas

Developers should pay particular attention to:

- Mobile control regressions
- Browser audio restrictions
- Missing textures after optimization
- Oversized GLB assets
- Shared-system coupling
- Save corruption
- UI scaling on different devices
- Sky text readability
- Performance cost of blur, bloom, particles, and large sky text
- Holy Spirit Bird animation behavior
- Cross-world documentation confusion

---

# Required Regression Baseline

Before and after major work, verify:

- [ ] Grace Garden launches
- [ ] Title screen works
- [ ] Start Game works
- [ ] Player Code works
- [ ] Existing premium unlocks remain available
- [ ] Player movement works
- [ ] Jumping works
- [ ] Swimming works
- [ ] Diving works
- [ ] Benches work
- [ ] Outdoor bed works
- [ ] Plane works
- [ ] Holy Spirit Bird follows correctly
- [ ] Living Scripture Fragments work
- [ ] Scripture popups work
- [ ] Scripture appears in the sky
- [ ] Shiny Stars work
- [ ] Achievements work
- [ ] Grace Garden save data remains intact
- [ ] Mobile controls work
- [ ] Web build loads
- [ ] No existing Dark Forest documentation is lost

---

# Project State Summary

## Grace Garden

Released and stable production foundation.

## Immersive Devotional Experience

Approved immediate priority.

## Dark Forest

Documented pre-production world to be implemented after Sacred Focus Mode stabilizes.

## Save Data

Separate per world.

## Shared Framework

Reusable patterns, not shared progression.

## Documentation

Actively being compiled into the repository for laptop migration and Codex onboarding.

---

# Related Documents

- 000_UNIVERSE_CANON.md
- 001_DEVELOPMENT_STANDARDS.md
- 010_AI_DEVELOPER_START_HERE.md
- worlds/grace-garden/100_WORLD_OVERVIEW.md
- worlds/grace-garden/113_IMMERSIVE_DEVOTIONAL_EXPERIENCE.md

---

# Revision History

## Version 1.0

- Recorded July 2026 project state.
- Defined Grace Garden release status.
- Defined Sacred Focus Mode as the immediate development priority.
- Recorded Dark Forest as the next separate world.
- Confirmed independent save architecture.
- Added documentation migration and regression requirements.
