\---

title: Grace Garden Collectibles and Progression
document\_id: 107
status: VERIFIED
version: 1.0
owner: Milton Goh
last\_updated: 2026-07
applies\_to:

* Chibi Milton — Grace Garden
priority: Critical
related\_documents:
* README.md
* 101\_CURRENT\_BUILD\_STATUS.md
* 102\_GAMEPLAY\_SYSTEMS.md
* 104\_WORLD\_LAYOUT\_AND\_LOCATIONS.md
* 106\_INTERACTIVE\_SYSTEMS.md
* 108\_SAVE\_DATA\_AND\_PERSISTENT\_STATE.md
* 113\_IMMERSIVE\_DEVOTIONAL\_EXPERIENCE.md
implementation\_status: Active

\---

# Chibi Milton — Grace Garden

## Collectibles and Progression

## Purpose

This document defines the collectible systems, achievement progression, completion goals, premium unlock progression, and session-based devotional progress in Grace Garden.

Grace Garden does not progress through combat, enemy defeat, or boss completion.

Instead, progression is driven by:

* Exploration
* Scripture engagement
* Environmental interaction
* Rest
* Curiosity
* Time spent in the world
* Optional premium supporter content

Exact save keys, collectible identifiers, counters, achievement-manager logic, and persistence paths must be verified from the repository before technical changes.

\---

# Progression Philosophy

Grace Garden progression should feel:

* Peaceful
* Optional
* Rewarding
* Easy to understand
* Non-punitive
* Suitable for children
* Encouraging rather than stressful

The player may pursue full completion or simply enjoy the world.

The game should never pressure the player to rush.

\---

# Progression Categories

Grace Garden contains several types of progression:

## Exploration Progression

Discovering locations, viewpoints, platforms, water areas, and hidden spaces.

## Collectible Progression

Collecting:

* 10 Living Scripture Fragments
* 10 Shiny Stars

## Interaction Progression

Using:

* Both benches
* Outdoor bed
* Riverbed
* World boundary
* Futuristic Plane where applicable

## Time Progression

Spending at least 5 minutes in Grace Garden.

## Premium Progression

Redeeming the official Player Code and unlocking premium content.

## Achievement Progression

Completing all eight Grace Garden achievements.

## Session-Based Devotional Progression

Filling the sky with collected Scripture during the current gameplay run.

Future Sacred Focus Mode will add weekly devotional presentation and final-frame persistence.

\---

# Living Scripture Fragments

Status: VERIFIED

Current total:

10

## Purpose

Living Scripture Fragments are the primary devotional collectible in Grace Garden.

They:

* Reward exploration
* Present God’s Word
* Encourage meditation
* Transform the environment
* Support Mind Rescuer
* Establish the foundation for Sacred Focus Mode

## Collection Flow

1. Player touches the fragment.
2. Fragment is collected once.
3. Fragment disappears.
4. Progress counter updates.
5. Save state updates according to current implementation.
6. Scripture popup appears.
7. Player reads the verse.
8. Player closes the popup.
9. Corresponding Scripture appears as glowing golden text in the sky.
10. Scripture remains visible for the rest of the current gameplay run.

## Completion Reward

Achievement:

**Mind Rescuer**

Requirement:

Collect all 10 Living Scripture Fragments.

## Design Rule

Living Scripture Fragments are not ordinary coins or tokens.

Their reward is Scripture itself.

\---

# Scripture Sky Progression

Status: VERIFIED

The sky gradually fills with golden Scripture as fragments are collected.

This is a session-based visual progression layer.

## Behavior

* Each collected fragment adds its corresponding verse.
* Scripture remains visible during the current run.
* The sky becomes increasingly filled with God’s Word.
* The effect should remain readable and beautiful.
* Sky presentation must not interfere with movement or performance.

## Important Distinction

Collectible completion and sky visibility may use different persistence rules.

A player may retain fragment completion across sessions while the current sky display is rebuilt or managed as session state.

Do not assume these two systems share identical save behavior.

\---

# Shiny Stars

Status: VERIFIED

Current total:

10

Availability:

Premium Grace Garden content.

## Purpose

Shiny Stars:

* Reward careful exploration
* Encourage climbing
* Encourage use of the Futuristic Plane
* Add optional supporter replay value
* Support Touch the Stars

## Collection Flow

1. Player touches a star.
2. Star is collected once.
3. Star disappears.
4. Counter updates.
5. Save state updates.
6. Achievement progress is checked.
7. Completion feedback is shown when appropriate.

## Completion Reward

Achievement:

**Touch the Stars**

Requirement:

Collect all 10 Shiny Stars.

## Gating Rule

The Shiny Stars system belongs to Grace Garden premium progression.

It must not become free or Dark Forest progression accidentally through save-system refactoring.

\---

# Grace Garden Achievements

Status: VERIFIED

Current total:

8

Achievements reward exploration and interaction rather than combat.

\---

# Achievement 1: Leap of Faith

Status: VERIFIED

## Requirement

Fall off the edge of the world one time.

## Progress Type

Single event.

## Design Purpose

* Reward experimentation
* Turn a mistake into a playful discovery
* Reduce frustration around falling

## Regression Risk

Changing world boundaries or respawn behavior may break this achievement.

\---

# Achievement 2: Deep Diver

Status: VERIFIED

## Requirement

Touch the bottom of the riverbed.

## Progress Type

Single location trigger.

## Design Purpose

* Encourage underwater exploration
* Reward use of diving mechanics

## Regression Risk

Changing water depth, riverbed collision, or trigger placement may make it unobtainable.

\---

# Achievement 3: Rest and Relax

Status: VERIFIED

## Requirement

Sit on all benches.

## Current Target

2 of 2 benches.

## Progress Type

Unique interaction tracking.

## Design Purpose

* Reward rest
* Encourage scenic appreciation
* Reinforce the peaceful identity of Grace Garden

## Regression Risk

Renaming, replacing, duplicating, or moving benches may break unique tracking.

\---

# Achievement 4: Garden Explorer

Status: VERIFIED

## Requirement

Spend 5 minutes playing in Grace Garden.

## Progress Type

Time-based.

## Design Purpose

* Reward presence
* Encourage unhurried exploration
* Celebrate simply spending time in the world

## Technical Questions Requiring Inspection

* Does paused time count?
* Does title-screen time count?
* Does background-tab time count?
* Does Sacred Focus Mode time count?
* Does vehicle time count?

Do not change timer semantics without reviewing current behavior.

\---

# Achievement 5: Mind Rescuer

Status: VERIFIED

## Requirement

Collect all 10 Living Scripture Fragments.

## Progress Type

Collectible completion.

## Design Purpose

* Reward complete Scripture exploration
* Reinforce renewal of the mind
* Celebrate filling the world with God’s Word

## Regression Risk

Fragment identifiers, save fields, popup flow, and sky-text mapping must remain consistent.

\---

# Achievement 6: Touch the Stars

Status: VERIFIED

## Requirement

Collect all 10 Shiny Stars.

## Progress Type

Premium collectible completion.

## Design Purpose

* Reward thorough exploration
* Encourage flying and climbing
* Provide premium completion content

## Known Risk

This achievement badge has previously had loading issues with saved player data.

Regression testing is mandatory after save or UI changes.

\---

# Achievement 7: Chibi Milton Universe Supporter

Status: VERIFIED

## Requirement

Unlock the Futuristic Costume and Futuristic Plane Vehicle in Grace Garden.

Current displayed progress target may use:

1 of 1 supporter unlock.

## Progress Type

Premium unlock state.

## Design Purpose

* Thank supporters
* Celebrate premium participation
* Connect the Player Code system with visible achievement progress

## Regression Risk

Changes to Player Code validation or premium save fields may break this achievement.

\---

# Achievement 8: I Need a Nap

Status: VERIFIED

## Requirement

Sleep on the outdoor bed at least once.

## Progress Type

Single interaction event.

## Design Purpose

* Reward rest
* Reinforce Grace Garden’s peaceful identity
* Add humor and personality

## Known Risk

This achievement badge has previously had loading issues with saved player data.

Regression testing is mandatory after save or UI changes.

\---

# Premium Player Code Progression

Status: VERIFIED

Official code:

`Future7`

The code is case-insensitive.

## Unlocks

* Futuristic Chibi Milton costume
* Futuristic Plane Vehicle
* Shiny Stars mini-game
* Two paid-member achievement badges
* Golden Orb ability

## Progression Rule

Premium unlocks supplement Grace Garden.

They do not block free exploration.

They belong to Grace Garden save data.

They must not automatically unlock Dark Forest content.

\---

# Futuristic Costume Progression

Status: VERIFIED

The premium code unlocks Futuristic Chibi Milton.

The default appearance must remain available.

Costume state should persist according to the current save behavior.

Exact selection and persistence behavior must be verified from the project.

\---

# Futuristic Plane Progression

Status: VERIFIED

The premium code unlocks the Futuristic Plane.

The plane provides:

* Aerial traversal
* Elevated access
* Premium exploration
* Support for Shiny Star collection

The plane unlock must not be lost after save-system changes.

\---

# Golden Orb Progression

Status: VERIFIED

The premium code unlocks the Golden Orb ability in Grace Garden.

The ability is optional.

It is not required for base completion.

Dark Forest may use separate combat progression.

Do not reuse the Grace Garden premium flag as a Dark Forest attack-unlock flag unless Milton explicitly approves it.

\---

# Completion Model

Grace Garden does not require one single forced completion sequence.

A completion-focused player may aim to:

* Collect all 10 Living Scripture Fragments
* Collect all 10 Shiny Stars
* Unlock all 8 achievements
* Use both benches
* Sleep on the bed
* Reach the riverbed
* Fall off the world once
* Spend at least 5 minutes in the map
* Unlock premium supporter content
* Explore all major locations

The player may still enjoy Grace Garden without completing every goal.

\---

# Free and Premium Completion

## Free Experience

The free experience should remain meaningful and complete as an exploration world.

Free players can experience:

* Grace Garden exploration
* Holy Spirit Bird
* Living Scripture Fragments
* Scripture Sky
* Swimming
* Diving
* Benches
* Outdoor bed
* Non-premium achievements
* Core atmosphere and story

## Premium Experience

Premium content adds:

* Futuristic costume
* Futuristic Plane
* Shiny Stars
* Premium badges
* Golden Orb ability

Premium content adds value without invalidating the free experience.

\---

# Persistent Progress

Status: VERIFIED AT DESIGN LEVEL

Persistent progress may include:

* Achievement unlocks
* Achievement progress
* Collected Living Scripture Fragments
* Collected Shiny Stars
* Premium unlocks
* Costume availability
* Plane availability
* Golden Orb availability
* Settings

Exact storage behavior must be verified from the repository.

\---

# Session Progress

Status: VERIFIED

Session-based state may include:

* Scripture currently visible in the sky
* Player location
* Active vehicle position
* Current interaction state
* Temporary UI
* Temporary visual effects
* Current Sacred Focus Mode state in future implementation

\---

# Planned Weekly Devotional Progression

Status: PLANNED — APPROVED

The Immersive Devotional Experience uses weekly featured content.

It does not rotate daily.

Potential weekly progression data may include:

* Current featured content identifier
* Last opened weekly devotional
* Read completion
* Read in Sky completion
* Read to Me completion
* Final sky frame state during the current run

These fields should remain inside Grace Garden save or session architecture.

They must not merge with Dark Forest progression.

\---

# Sacred Focus Mode Progression

Status: PLANNED — APPROVED

Sacred Focus Mode is not intended as pressured progression.

Its primary reward is the experience itself.

Approved behavior:

1. Player opens the devotional book.
2. Player selects weekly content.
3. Player chooses a reading mode.
4. Holy Spirit Bird writes the text in the sky.
5. The sequence advances through frames.
6. The final frame remains visible for the current run.
7. The player resumes exploration.

Optional analytics may record completion.

Mandatory streaks, pressure, or punishment are not approved.

\---

# Progression Analytics

Where analytics are implemented, useful events may include:

* Living Scripture Fragment collected
* All fragments collected
* Shiny Star collected
* All stars collected
* Achievement unlocked
* Player Code redeemed
* Plane unlocked
* Costume unlocked
* Golden Orb unlocked
* Weekly devotional opened
* Sacred Focus Mode started
* Sacred Focus Mode completed
* Read to Me completed

All events should identify the world as Grace Garden.

Analytics must not alter save progression.

\---

# Progression Integrity Rules

Future development must never silently:

* Reset achievements
* Reset fragment progress
* Reset star progress
* Remove premium unlocks
* Change collectible totals
* Change achievement requirements
* Merge Grace Garden and Dark Forest progress
* Duplicate rewards
* Unlock achievements falsely
* Hide legitimate unlocked badges

Save migration is required when persistent formats change.

\---

# Adding New Collectibles

Before adding a collectible category:

1. Define its gameplay purpose.
2. Confirm it fits Grace Garden.
3. Assign unique identifiers.
4. Define save behavior.
5. Define session behavior.
6. Define achievement impact.
7. Define UI counter behavior.
8. Define analytics.
9. Confirm mobile accessibility.
10. Update documentation.

Do not add collectibles solely to increase quantity.

\---

# Adding New Achievements

New achievements should reward:

* Exploration
* Scripture engagement
* Rest
* Discovery
* Peaceful interaction
* Approved feature completion

Avoid achievements that encourage:

* Grinding
* Repetitive stress
* Exploits
* Accidental premium pressure
* Combat in Grace Garden

Every new achievement must include:

* Title
* Description
* Exact requirement
* Progress type
* Save field
* Badge asset
* UI state
* Analytics event
* Regression test

\---

# Progression Regression Checklist

* \[ ] All 10 Scripture Fragments can be collected
* \[ ] Fragment counter updates
* \[ ] Scripture popup appears
* \[ ] Corresponding Scripture appears in the sky
* \[ ] Mind Rescuer unlocks
* \[ ] All 10 Shiny Stars can be collected
* \[ ] Star counter updates
* \[ ] Touch the Stars unlocks
* \[ ] Leap of Faith unlocks
* \[ ] Deep Diver unlocks
* \[ ] Rest and Relax tracks both benches
* \[ ] Garden Explorer timer works
* \[ ] Chibi Milton Universe Supporter unlocks
* \[ ] I Need a Nap unlocks
* \[ ] Achievement badges load from save data
* \[ ] Touch the Stars badge loads
* \[ ] I Need a Nap badge loads
* \[ ] Player Code remains case-insensitive
* \[ ] Premium unlocks persist
* \[ ] Default costume remains available
* \[ ] Plane remains unlocked
* \[ ] Golden Orb remains unlocked
* \[ ] Grace Garden progress remains separate from Dark Forest
* \[ ] Existing saves remain compatible

\---

# Codex Notes

Before changing progression:

1. Inspect current save fields.
2. Inspect collectible identifiers.
3. Inspect achievement definitions.
4. Inspect badge loading.
5. Inspect Player Code logic.
6. Create a Git checkpoint.
7. Test an existing save.
8. Test a new save.
9. Test premium and non-premium states.
10. Update this document.

Do not change totals or requirements to solve an unrelated bug.

\---

# Related Documents

* `README.md`
* `101\\\_CURRENT\\\_BUILD\\\_STATUS.md`
* `102\\\_GAMEPLAY\\\_SYSTEMS.md`
* `104\\\_WORLD\\\_LAYOUT\\\_AND\\\_LOCATIONS.md`
* `106\\\_INTERACTIVE\\\_SYSTEMS.md`
* `108\\\_SAVE\\\_DATA\\\_AND\\\_PERSISTENT\\\_STATE.md`
* `113\\\_IMMERSIVE\\\_DEVOTIONAL\\\_EXPERIENCE.md`

\---

# Revision History

## Version 1.0

* Defined Grace Garden collectible and achievement progression.
* Documented all eight achievement requirements.
* Separated persistent, session, free, premium, and planned devotional progression.
* Added progression integrity and regression requirements.

