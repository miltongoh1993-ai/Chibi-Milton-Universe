---
title: Grace Garden Documentation Index
document_id: GG-README
status: AUTHORITATIVE
version: 1.0
owner: Milton Goh
last_updated: 2026-07
applies_to:
  - Chibi Milton — Grace Garden
priority: Critical
related_documents:
  - ../../000_UNIVERSE_CANON.md
  - ../../001_DEVELOPMENT_STANDARDS.md
  - ../../010_AI_DEVELOPER_START_HERE.md
  - ../../020_PROJECT_STATE.md
implementation_status: Active
---

# Chibi Milton — Grace Garden

## Purpose of This Directory

This directory is the authoritative design, gameplay, technical, visual, and implementation reference for the existing **Chibi Milton — Grace Garden** browser game.

Grace Garden was developed before Dark Forest and serves as the production foundation of the wider Chibi Milton Universe game ecosystem.

Codex, developers, technical artists, designers, writers, and future collaborators must study this directory before modifying Grace Garden or building systems that may affect it.

Grace Garden is not a disposable prototype.

It is a released, publicly playable world whose existing functionality must remain stable while future features and worlds are developed.

---

# Production Status

Grace Garden is:

- Released
- Publicly playable
- Browser-based
- Actively maintained
- The current production foundation
- The peaceful home world of the Chibi Milton Universe

Primary playable URL:

`garden.miltongoh.net`

The current verified playable build and current repository implementation are important evidence when documentation and assumptions differ.

---

# Core Development Principle

> Dark Forest and future worlds must extend the Chibi Milton Universe without damaging, replacing, or destabilizing Grace Garden.

Grace Garden must continue functioning after new worlds, shared framework improvements, analytics, new UI systems, save-framework changes, or technical refactors are introduced.

---

# Authority and Source Priority

When information conflicts, use this priority:

1. Milton Goh’s latest direct instruction
2. Current verified production behavior
3. Current repository implementation
4. Universe-level canon and development standards
5. Approved Grace Garden documentation
6. Approved visual reference images and videos
7. Older prompts, experiments, temporary notes, or assumptions

Do not treat unused files, abandoned scripts, placeholder resources, or old concepts as proof of intended behavior.

If documentation and the live project disagree in a way that could affect player progress or working features, report the discrepancy before making destructive changes.

---

# Grace Garden’s Role

Grace Garden establishes:

- Chibi Milton as the main playable character
- Holy Spirit Bird as his permanent companion
- The visual and emotional identity of the game
- The current title-screen flow
- The player-code system
- Exploration and traversal mechanics
- Swimming and diving
- Environmental interactions
- Living Scripture Fragments
- Golden Scripture text in the sky
- Shiny Stars
- Achievements
- Premium supporter unlocks
- Browser and mobile deployment expectations
- The foundation for the Immersive Devotional Experience
- The foundation from which shared engineering patterns may be identified

Grace Garden should feel joyful, peaceful, warm, beautiful, safe, hopeful, spiritually encouraging, and enjoyable to revisit.

---

# Current Verified Feature Set

Grace Garden currently includes:

- Chibi Milton as the playable character
- Holy Spirit Bird as a companion
- Third-person exploration
- Walking
- Running
- Jumping
- Falling and respawning
- Swimming
- Diving
- Sitting on two benches
- Sleeping on an outdoor bed
- Moving platforms
- Futuristic Plane Vehicle
- Living Scripture Fragments
- Scripture popups
- Golden Scripture text appearing in the sky
- Shiny Stars
- Achievement menu
- Premium Player Code system
- Futuristic Chibi Milton costume
- Golden Orb ability
- Mobile touch controls
- Browser deployment
- Settings, credits, story, and menu flows

Each system is documented in greater detail in its corresponding file.

---

# Current Achievement Set

Grace Garden currently contains eight verified achievements:

1. Leap of Faith
2. Deep Diver
3. Rest and Relax
4. Garden Explorer
5. Mind Rescuer
6. Touch the Stars
7. Chibi Milton Universe Supporter
8. I Need a Nap

Achievement requirements and progress rules are documented separately.

---

# Premium Player Code

Current official premium code:

`Future7`

The code is case-insensitive.

It unlocks:

- Futuristic Chibi Milton costume
- Futuristic Plane Vehicle
- Shiny Stars mini-game
- Two paid-member achievement badges
- Golden Orb ability

These unlocks belong to Grace Garden.

They must not silently become Dark Forest progression or shared cross-world save data.

---

# Immediate Planned Feature

## Immersive Devotional Experience

Status:

- Approved
- High priority
- Immediate Grace Garden development milestone

The signature experience is called:

**Sacred Focus Mode**

The complete vision is documented in:

`113_IMMERSIVE_DEVOTIONAL_EXPERIENCE.md`

Codex must read that file before implementing the devotional book, sky writing, narration, blur, weekly content, particle effects, or final sky-frame persistence.

---

# Save Isolation Rule

Grace Garden and Dark Forest do not share a save database.

Grace Garden maintains independent save data.

Dark Forest maintains independent save data.

They may follow similar architectural patterns, but their:

- Achievements
- Collectibles
- Player-code unlocks
- Progression
- Completion status
- World-specific state

must remain separate.

---

# Existing Dark Forest Documentation

Comprehensive Dark Forest documentation already exists in the repository under:

`docs/dark-forest`

Do not overwrite, delete, rename, flatten, or reorganize those files without explicit approval.

The Grace Garden documentation pack is intended to complement the existing Dark Forest documentation, not replace it.

---

# Required Reading Order

For Grace Garden work, read the files in this order:

1. `README.md`
2. `100_WORLD_OVERVIEW.md`
3. `101_CURRENT_BUILD_STATUS.md`
4. `102_GAMEPLAY_SYSTEMS.md`
5. `103_UI_AND_PLAYER_EXPERIENCE.md`
6. `104_WORLD_LAYOUT_AND_LOCATIONS.md`
7. `105_CHARACTERS_AND_ENTITIES.md`
8. `106_INTERACTIVE_SYSTEMS.md`
9. `107_COLLECTIBLES_AND_PROGRESSION.md`
10. `108_SAVE_DATA_AND_PERSISTENT_STATE.md`
11. `109_DARK_FOREST_INTEGRATION_CONTRACT.md`
12. `110_DEVELOPMENT_PRINCIPLES.md`
13. `111_FEATURE_RATIONALE.md`
14. `113_IMMERSIVE_DEVOTIONAL_EXPERIENCE.md`
15. `115_FUTURE_ROADMAP.md`
16. Engineering documents beginning at `120_`

Also read the universe-level documents in `/docs` before beginning work.

---

# Planned Documentation Set

## Design and Gameplay

- `100_WORLD_OVERVIEW.md`
- `101_CURRENT_BUILD_STATUS.md`
- `102_GAMEPLAY_SYSTEMS.md`
- `103_UI_AND_PLAYER_EXPERIENCE.md`
- `104_WORLD_LAYOUT_AND_LOCATIONS.md`
- `105_CHARACTERS_AND_ENTITIES.md`
- `106_INTERACTIVE_SYSTEMS.md`
- `107_COLLECTIBLES_AND_PROGRESSION.md`
- `108_SAVE_DATA_AND_PERSISTENT_STATE.md`
- `109_DARK_FOREST_INTEGRATION_CONTRACT.md`
- `110_DEVELOPMENT_PRINCIPLES.md`
- `111_FEATURE_RATIONALE.md`
- `113_IMMERSIVE_DEVOTIONAL_EXPERIENCE.md`
- `115_FUTURE_ROADMAP.md`

## Engineering

- `120_SCENE_DIRECTORY.md`
- `121_SCRIPT_DIRECTORY.md`
- `122_AUTOLOADS_AND_GLOBAL_SYSTEMS.md`
- `123_INPUT_ACTIONS.md`
- `124_ANALYTICS_AND_TELEMETRY.md`
- `125_WEB_BUILD_AND_DEPLOYMENT.md`
- `126_PERFORMANCE_AND_OPTIMIZATION.md`
- `127_ASSET_MANIFEST.md`
- `128_TESTING_AND_REGRESSION.md`
- `129_RELEASE_CHECKLIST.md`

## Reference Assets

Recommended structure:

```text
references/
├── images/
├── videos/
├── concept-art/
├── models/
├── diagrams/
└── ui/
```

Reference assets may include:

- Title-screen screenshot
- Achievement-screen screenshot
- Scripture-popup screenshot
- Bench-interaction screenshot
- Bed-interaction screenshot
- Plane-flight screenshot
- Grace Garden walkthrough videos
- Visual map videos
- Sacred Focus Mode mockup
- Chibi Milton Devotional Book GLB

---

# Documentation Status Labels

The following labels are used:

## AUTHORITATIVE

Highest-priority approved guidance.

Do not change casually.

## VERIFIED

Confirmed in the current build, repository, or approved visual evidence.

## PARTIALLY VERIFIED

Some behavior is confirmed, but technical inspection is still required.

## PLANNED

Approved for future implementation.

## IN DEVELOPMENT

Currently being built.

## CONCEPT

Not yet approved for implementation.

## DEPRECATED

Retained for history but no longer active.

## UNKNOWN

Requires inspection or clarification.

Codex must not describe a `PLANNED` or `CONCEPT` feature as already implemented.

---

# Non-Negotiable Canon Rules

## Chibi Milton

- Black hair
- No spectacles unless explicitly approved for a special variation
- Friendly and recognizable
- Chibi proportions
- Default appearance remains available

## Holy Spirit Bird

- White dove-like companion
- Halo
- Wings only
- No human arms or hands
- Approximately one-third the size of Chibi Milton
- Gentle, peaceful, and uplifting

## Content Standards

Grace Garden must remain:

- Family-friendly
- Christ-centered
- Grace-based
- Free from gore
- Free from profanity
- Free from sexual content
- Free from disturbing imagery
- Suitable for children and families

---

# Codex Rules

Before modifying Grace Garden:

1. Read this directory.
2. Inspect the current Godot project.
3. Identify shared and world-specific systems.
4. Check save implications.
5. Create a safe Git checkpoint.
6. Preserve working features.
7. Avoid speculative rewrites.
8. Test on web and mobile where relevant.
9. Update documentation.
10. Report unresolved uncertainty.

Never delete or replace a working feature merely because it appears inefficient.

---

# Maintenance Rule

Whenever a Grace Garden system is added, removed, renamed, relocated, or substantially changed:

- Update the relevant design document
- Update the scene directory
- Update the script directory
- Update the asset manifest when assets change
- Update the save documentation when persistent data changes
- Update analytics documentation when events change
- Update testing and release checklists
- Review the Dark Forest integration contract
- Record the change in documentation history

Outdated documentation should be treated as a defect.

---

# Grace Garden Regression Baseline

Before and after major work, verify:

- [ ] Title screen loads
- [ ] Start Game works
- [ ] Background Story opens
- [ ] Enter Player Code works
- [ ] Settings work
- [ ] Credits open
- [ ] Chibi Milton moves correctly
- [ ] Camera behaves correctly
- [ ] Jumping works
- [ ] Swimming works
- [ ] Diving works
- [ ] Both benches work
- [ ] Outdoor bed works
- [ ] Futuristic Plane works
- [ ] Holy Spirit Bird follows correctly
- [ ] Living Scripture Fragments work
- [ ] Scripture popup appears
- [ ] Corresponding Scripture appears in the sky
- [ ] Shiny Stars work
- [ ] Achievements work
- [ ] Premium unlocks persist
- [ ] Grace Garden save data remains intact
- [ ] Mobile controls work
- [ ] Browser build loads
- [ ] Existing Dark Forest documentation remains untouched

---

# Final Principle

Grace Garden is the heart and peaceful home of the Chibi Milton Universe.

Future development should make the universe larger without making Grace Garden smaller, weaker, less stable, or less recognizable.

---

# Related Documents

- `../../000_UNIVERSE_CANON.md`
- `../../001_DEVELOPMENT_STANDARDS.md`
- `../../010_AI_DEVELOPER_START_HERE.md`
- `../../020_PROJECT_STATE.md`

---

# Revision History

## Version 1.0

- Established Grace Garden documentation index.
- Recorded production status, feature baseline, reading order, save isolation, and regression requirements.
- Added Immersive Devotional Experience onboarding.
