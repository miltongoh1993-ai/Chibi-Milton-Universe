---
title: AI Developer Start Here
document_id: 010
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
  - 002_ART_STYLE_GUIDE.md
  - 003_AUDIO_STYLE_GUIDE.md
  - 020_PROJECT_STATE.md
implementation_status: Active
---

# AI Developer Start Here

## Mandatory Instruction

Read this document completely before modifying any code, scene, asset, configuration file, documentation file, build setting, or repository structure.

Do not begin implementation until you understand the current project state, world boundaries, save architecture, canon, and regression requirements.

When uncertain, inspect the repository and ask for clarification rather than inventing requirements.

---

# Repository Purpose

This repository is the long-term development and intellectual-property knowledge base of the Chibi Milton Universe.

It contains:

- Production game code
- Godot scenes and scripts
- Shared framework systems
- World-specific systems
- Universe canon
- Character canon
- Design documentation
- Technical documentation
- Visual references
- Approved future plans
- Release and regression guidance

Treat documentation as part of the product.

---

# Required Reading Order

Before starting any new task, read:

1. `docs/000_UNIVERSE_CANON.md`
2. `docs/001_DEVELOPMENT_STANDARDS.md`
3. `docs/002_ART_STYLE_GUIDE.md`
4. `docs/003_AUDIO_STYLE_GUIDE.md`
5. `docs/020_PROJECT_STATE.md`
6. The relevant world README
7. Every relevant world document in numerical order
8. Any feature-specific document related to the task
9. Existing technical documentation for scenes, scripts, autoloads, inputs, saves, analytics, deployment, performance, and testing

For Grace Garden work, read the complete Grace Garden documentation before changing shared or production systems.

For Dark Forest work, preserve all existing `docs/dark-forest` documentation and read it fully before implementation.

---

# Current High-Level State

## Grace Garden

Status:

- Released
- Publicly playable
- Production foundation
- Must remain functional

Grace Garden is the peaceful home world of the Chibi Milton Universe.

Do not treat it as a disposable prototype.

## Immersive Devotional Experience

Status:

- Approved
- Immediate high-priority development plan

The feature includes Sacred Focus Mode, the interactive Chibi Milton Devotional Book, weekly devotional content, sky writing, narration support, and final sky-frame persistence.

## Dark Forest

Status:

- Pre-production documentation exists
- Separate world
- Separate build
- Separate save data

Dark Forest must not overwrite or merge Grace Garden progression.

---

# Non-Negotiable Architecture

The Chibi Milton Universe uses:

- Shared engineering patterns
- Reusable framework components where practical
- Independent world gameplay
- Independent world progression
- Independent world save data

Grace Garden and Dark Forest must not share a save database.

They may use similar save architecture, but their save files, achievements, collectibles, and progression remain separate.

---

# Existing Dark Forest Documentation

The repository already contains Dark Forest documentation.

Do not:

- Delete it
- Replace it
- Rename it without approval
- Flatten it into Grace Garden documentation
- Assume it is incomplete without reading it
- Overwrite it during repository reorganization

Any documentation reorganization must preserve all Dark Forest files and history.

---

# Grace Garden Protection Rule

Before changing shared systems, verify that the following Grace Garden features remain operational:

- Title screen
- Start Game flow
- Background Story
- Enter Player Code
- Settings
- Credits
- Player movement
- Camera
- Jumping
- Swimming
- Diving
- Benches
- Outdoor bed
- Futuristic Plane
- Holy Spirit Bird companion
- Living Scripture Fragments
- Scripture popups
- Golden Scripture text in the sky
- Shiny Stars
- Achievement system
- Premium unlocks
- Golden Orb ability
- Grace Garden save data
- Mobile controls
- Browser build

Do not remove an existing feature merely because it appears inefficient or unfamiliar.

---

# Immediate Priority: Immersive Devotional Experience

The next major Grace Garden feature is the Immersive Devotional Experience.

Its signature mode is called:

**Sacred Focus Mode**

The approved player flow includes:

1. The player approaches the glowing Chibi Milton Devotional Book.
2. The prompt appears:

   **“Do you want to read through Chibi Milton’s Devotional Book?”**

3. The prompt contains:
   - Yes
   - No
4. Selecting Yes opens the devotional interface.
5. Content rotates weekly, not daily.
6. Supported experiences include:
   - Read
   - Read in Sky
   - Read to Me
7. Sacred Focus Mode keeps these elements sharp:
   - Chibi Milton
   - Holy Spirit Bird
   - Devotional Book
   - Sky text
8. The remaining world gently darkens and blurs.
9. Chibi Milton lies on the nearby makeshift bed.
10. Background music fades to approximately 30 percent.
11. Ambient nature sounds continue.
12. Holy Spirit Bird flies in a zigzag writing path.
13. Golden sparkles trace the writing path.
14. Devotional text appears in readable golden sky frames.
15. When the sequence ends, only the final text frame remains visible in the sky.
16. That final frame remains for the rest of the current Grace Garden gameplay run unless intentionally replaced by another devotional.

The supplied devotional book GLB is a proposed production asset and must be enhanced with:

- Soft golden emissive glow
- Floating golden particles
- Subtle pulsing light
- Controlled bloom
- Gentle page shimmer
- Optional subtle hovering motion

Do not obscure the model with excessive effects.

---

# Canon Reminders

## Chibi Milton

- Black hair
- No spectacles unless explicitly approved for a special variation
- Friendly and recognizable
- Default appearance must remain available

## Holy Spirit Bird

- White dove-like companion
- Halo
- Wings only
- No human arms or hands
- Approximately one-third the size of Chibi Milton
- Gentle and uplifting

## Content

The universe remains:

- Christ-centered
- Grace-based
- Family-friendly
- Free from gore, profanity, sexual content, and disturbing imagery

---

# Change Discipline

Before modifying code:

1. Inspect the current implementation.
2. Identify all affected scenes and scripts.
3. Determine whether each dependency is global, shared, or world-specific.
4. Create a safe Git checkpoint.
5. Preserve existing public interfaces where practical.
6. Implement the smallest coherent change.
7. Test the affected system.
8. Run regression checks.
9. Update documentation.

Avoid large speculative rewrites.

---

# Shared Versus World-Specific Systems

## Appropriate Shared Systems

Potentially reusable:

- Character controller
- Camera framework
- Input framework
- Audio framework
- Analytics framework
- Scene loading
- Transition system
- Settings framework
- Save framework pattern
- UI framework

## World-Specific Systems

Grace Garden examples:

- Living Scripture Fragments
- Scripture Sky
- Shiny Stars
- Grace Garden achievements
- Sacred Focus Mode content state

Dark Forest examples:

- Shadow Wisp combat
- Zone progression
- Boss progression
- Dark Forest collectibles
- Dark Forest achievements
- Dark Forest save data

Do not move world-specific logic into global autoloads without a clear architectural reason.

---

# Save Safety

Before changing any save-related code:

1. Identify the Grace Garden save location and format.
2. Identify the Dark Forest save location and format.
3. Confirm they are isolated.
4. Preserve existing field names where practical.
5. Add migration logic when changing persistent data.
6. Test old saves.
7. Never reset player progress silently.

---

# Asset Safety

Before optimizing, replacing, deleting, renaming, or moving an asset:

1. Search all references.
2. Check scenes, scripts, imports, materials, animations, and export dependencies.
3. Preserve the original.
4. Compare visual quality before and after.
5. Verify browser performance.
6. Confirm no textures or materials are missing.

Do not repeat prior destructive optimization mistakes where needed textures are removed from working models.

---

# Browser and Mobile Priority

Grace Garden and Dark Forest are browser-based experiences.

Always consider:

- Web build size
- Mobile controls
- Touch usability
- Browser autoplay restrictions
- Loading time
- GLB size
- Texture memory
- Mobile Safari behavior
- Responsive UI
- Performance on older devices

Desktop-only success is not sufficient.

---

# Analytics Rule

Analytics events should:

- Identify the originating world
- Avoid exposing private data
- Track meaningful gameplay actions
- Remain lightweight
- Never block gameplay

Examples include:

- Game start
- Session completion
- Achievement unlock
- Collectible completion
- Player code usage
- Sacred Focus Mode start and completion
- Dark Forest zone completion

Grace Garden and Dark Forest analytics may share a framework while keeping clear world identifiers.

---

# Definition of Done

A task is not complete until:

- [ ] The requested behavior works
- [ ] Existing Grace Garden systems still work
- [ ] Dark Forest documentation and architecture remain intact
- [ ] Independent save data remains intact
- [ ] Mobile and browser behavior are checked where relevant
- [ ] No missing resources are introduced
- [ ] No significant visual regression is introduced
- [ ] Documentation is updated
- [ ] Git changes are reviewed
- [ ] A concise implementation summary is provided

---

# Required Final Report for Codex Tasks

At the end of a task, report:

1. What changed
2. Files modified
3. New files created
4. Tests performed
5. Known limitations
6. Documentation updated
7. Any risks requiring Milton’s attention

Do not claim testing was completed when it was not.

---

# If Requirements Conflict

Use this priority:

1. Milton’s latest direct instruction
2. Current verified production behavior
3. Universe canon
4. Approved world documentation
5. Approved visual references
6. Older prompts or experimental notes

Stop and ask for clarification when the conflict could cause destructive or irreversible changes.

---

# Final Instruction

Preserve first.

Understand second.

Extend third.

The goal is not merely to make code run. The goal is to build the Chibi Milton Universe faithfully, safely, and sustainably.

---

# Related Documents

- 000_UNIVERSE_CANON.md
- 001_DEVELOPMENT_STANDARDS.md
- 002_ART_STYLE_GUIDE.md
- 003_AUDIO_STYLE_GUIDE.md
- 020_PROJECT_STATE.md

---

# Revision History

## Version 1.0

- Established mandatory onboarding and reading order for AI development agents.
- Defined current priorities, architecture, save isolation, Grace Garden protection rules, and Sacred Focus Mode requirements.
- Added required task completion and reporting standards.
