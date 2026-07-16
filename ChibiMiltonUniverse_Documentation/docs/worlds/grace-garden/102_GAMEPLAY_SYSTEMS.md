\---

title: Grace Garden Gameplay Systems
document\_id: 102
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
* 101\_CURRENT\_BUILD\_STATUS.md
* 103\_UI\_AND\_PLAYER\_EXPERIENCE.md
* 106\_INTERACTIVE\_SYSTEMS.md
* 107\_COLLECTIBLES\_AND\_PROGRESSION.md
* 108\_SAVE\_DATA\_AND\_PERSISTENT\_STATE.md
* 113\_IMMERSIVE\_DEVOTIONAL\_EXPERIENCE.md
implementation\_status: Active

\---

# Chibi Milton — Grace Garden

## Gameplay Systems

## Purpose

This document describes the major player-facing gameplay systems currently implemented in Grace Garden.

It focuses on:

* What the player can do
* How major systems behave
* Why each system exists
* Which systems are required for completion
* Which systems are optional or premium
* Which systems must remain separate from Dark Forest

Exact scene names, node paths, script paths, autoloads, and implementation details belong in the engineering documentation and must be verified from the repository.

\---

# Gameplay Philosophy

Grace Garden is a peaceful exploration experience.

Players are rewarded for:

* Exploring
* Discovering
* Interacting
* Resting
* Reading Scripture
* Collecting
* Experimenting
* Enjoying the environment

Grace Garden does not require combat to progress.

Its gameplay identity is built around curiosity, wonder, peace, and Scripture engagement.

\---

# Core Gameplay Loop

The current loop is:

1. Enter Grace Garden.
2. Explore freely.
3. Discover interaction points.
4. Collect Living Scripture Fragments.
5. Read Scripture popups.
6. See Scripture appear in the sky.
7. Collect Shiny Stars if premium content is unlocked.
8. Sit, sleep, swim, dive, climb, and fly.
9. Unlock achievements.
10. Continue exploring without pressure.

The player may pursue completion goals or simply remain in the world.

\---

# Player Movement

Status: VERIFIED

Chibi Milton supports:

* Walking
* Running
* Jumping
* Falling
* Landing
* Swimming
* Diving
* Entering and exiting selected interactions
* Vehicle use

Movement should feel:

* Responsive
* Smooth
* Child-friendly
* Forgiving
* Easy to understand

Movement should prioritize comfort and enjoyment over realism.

\---

# Jumping

Status: VERIFIED

Jumping supports:

* Basic traversal
* Platform navigation
* Access to elevated areas
* Collectible discovery
* Exploration of moving platforms

Jump timing and responsiveness should remain suitable for touch controls.

\---

# Falling and Respawn

Status: VERIFIED

The player may fall off the edge of the world.

This triggers safe recovery rather than a traditional game-over sequence.

Related achievement:

**Leap of Faith**

Unlock requirement:

Fall off the edge of the world one time.

Grace Garden uses this as playful exploration feedback rather than punishment.

\---

# Camera System

Status: VERIFIED

The game uses a third-person camera.

The camera should:

* Keep Chibi Milton visible
* Support free exploration
* Remain comfortable on mobile
* Avoid disorienting movement
* Preserve readability in the environment
* Work during vehicle use where applicable

The current camera feel should not be radically changed without comparison testing.

\---

# Open Exploration

Status: VERIFIED

Grace Garden allows open exploration without a mandatory linear quest.

The player may choose to:

* Search for collectibles
* Visit interaction points
* Fly
* Swim
* Rest
* Explore scenic areas
* Spend time in the world

The game should not pressure the player to move constantly.

\---

# Holy Spirit Bird Companion System

Status: VERIFIED

Holy Spirit Bird accompanies Chibi Milton.

Current gameplay function:

* Permanent visual companion
* Emotional support
* Spiritual symbolism
* Environmental presence
* Guidance identity

Holy Spirit Bird should remain close enough to feel present without blocking movement or camera visibility.

Future approved function:

* Participate in Sacred Focus Mode
* Fly in a zigzag writing path
* Leave golden sparkles
* Help materialize devotional text in the sky

\---

# Interaction System

Status: VERIFIED

Grace Garden contains multiple interaction types.

Current verified examples:

* Sit on benches
* Sleep on the outdoor bed
* Board and use the Futuristic Plane
* Collect Living Scripture Fragments
* Collect Shiny Stars
* Open menus
* Redeem a Player Code

Interactions should:

* Be easy to understand
* Use clear prompts
* Avoid accidental repeated triggering
* Return player control cleanly
* Work on both desktop and mobile

\---

# Bench System

Status: VERIFIED

Current number of benches:

2

Player action:

Sit.

Purpose:

* Encourage rest
* Support environmental appreciation
* Reinforce peaceful world identity
* Contribute to achievement completion

Related achievement:

**Rest and Relax**

Requirement:

Sit on all benches in Grace Garden.

Progress target:

2 of 2.

\---

# Outdoor Bed System

Status: VERIFIED

Player action:

Lie down or sleep.

Purpose:

* Encourage slowing down
* Reinforce rest as a positive action
* Support achievement completion
* Provide the physical location for planned Sacred Focus Mode

Related achievement:

**I Need a Nap**

Requirement:

Sleep on the outdoor bed at least once.

Future approved use:

During Sacred Focus Mode, Chibi Milton lies on the nearby makeshift bed while Holy Spirit Bird writes devotional content in the sky.

\---

# Swimming System

Status: VERIFIED

The player can enter the water and swim.

The swimming system should:

* Transition naturally from land movement
* Keep controls understandable
* Preserve camera comfort
* Support mobile input
* Allow access to diving

Water is an explorable part of the environment, not merely decoration.

\---

# Diving System

Status: VERIFIED

The player can dive underwater.

Purpose:

* Expand exploration
* Reward curiosity
* Support the Deep Diver achievement

Related achievement:

**Deep Diver**

Requirement:

Touch the bottom of the riverbed.

The system should avoid trapping the player underwater.

\---

# Moving Platform System

Status: VERIFIED

Moving platforms provide:

* Vertical traversal
* Platforming variety
* Access to elevated collectibles
* Scenic viewpoints
* Exploration challenge without combat

Moving platforms should remain readable and forgiving.

\---

# Futuristic Plane System

Status: VERIFIED

The Futuristic Plane is a premium vehicle unlocked through the Player Code.

Current gameplay functions include:

* Boarding
* Flying
* Ascending
* Descending
* Landing
* Exiting

Purpose:

* Joyful traversal
* Aerial exploration
* Supporter reward
* Access to elevated areas
* Strong replay value

The plane should feel fun and easy to control rather than highly realistic.

\---

# Living Scripture Fragment System

Status: VERIFIED

Current total:

10

The system is one of Grace Garden’s signature mechanics.

## Collection Flow

1. The player touches a Living Scripture Fragment.
2. The fragment is collected.
3. The fragment disappears from the world.
4. The collection counter updates.
5. A Scripture popup appears.
6. The player reads the verse.
7. The player closes the popup.
8. The corresponding Scripture appears as glowing golden text in the sky.
9. The text remains visible for the rest of the current gameplay run.

## Purpose

* Reward exploration with God’s Word
* Encourage Scripture meditation
* Transform the environment
* Support the theme of renewing the mind

## Completion Reward

Achievement:

**Mind Rescuer**

Requirement:

Collect all 10 Living Scripture Fragments.

\---

# Scripture Popup System

Status: VERIFIED

When a Living Scripture Fragment is collected, a popup displays the corresponding verse.

The popup should:

* Pause or safely limit conflicting gameplay input
* Remain readable on mobile
* Present Scripture clearly
* Include an obvious close action
* Transition cleanly into the Scripture Sky result

The popup is part of a larger devotional loop, not an isolated notification.

\---

# Scripture Sky System

Status: VERIFIED

After the player closes a Scripture popup, the corresponding verse appears as glowing golden text in the sky.

The text should:

* Be readable
* Use warm golden colouring
* Glow gently
* Remain visible throughout the current run
* Avoid obstructing normal movement
* Preserve browser performance

The sky gradually fills with Scripture as the player explores.

This system is the conceptual foundation for the planned Immersive Devotional Experience.

\---

# Shiny Stars System

Status: VERIFIED

Current total:

10

Availability:

Premium Grace Garden content.

## Collection Flow

1. The player touches a Shiny Star.
2. The star is collected.
3. The star disappears.
4. Progress updates.
5. Save state updates according to current implementation.
6. Achievement progress is checked.

## Completion Reward

Achievement:

**Touch the Stars**

Requirement:

Collect all 10 Shiny Stars.

## Purpose

* Reward thorough exploration
* Encourage climbing and flying
* Add optional premium replay value
* Provide a clear collection goal

\---

# Achievement System

Status: VERIFIED

Grace Garden achievements reward:

* Exploration
* Rest
* Curiosity
* Time spent in the world
* Scripture collection
* Star collection
* Premium supporter unlocks
* Experimentation

Current achievements:

1. Leap of Faith
2. Deep Diver
3. Rest and Relax
4. Garden Explorer
5. Mind Rescuer
6. Touch the Stars
7. Chibi Milton Universe Supporter
8. I Need a Nap

The system should display:

* Achievement icon
* Achievement title
* Unlock description
* Progress where applicable
* Locked or unlocked state

\---

# Time-in-World Tracking

Status: VERIFIED

Related achievement:

**Garden Explorer**

Requirement:

Spend 5 minutes playing in the Grace Garden map.

The timer should count valid Grace Garden playtime according to the current implementation.

Exact pause, menu, tab-background, and idle behavior must be verified from the repository before modification.

\---

# Premium Player Code System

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

## Design Rule

The premium code adds optional content.

It must not prevent free players from experiencing the core Grace Garden world.

\---

# Costume System

Status: VERIFIED

Current alternate appearance:

* Futuristic Chibi Milton

The default Chibi Milton appearance must remain available.

Cosmetic unlocks should not silently replace the canonical default character.

\---

# Golden Orb Ability

Status: VERIFIED

The Golden Orb ability is unlocked through the premium Player Code.

In Grace Garden, it functions as an optional bonus ability.

It is not required for base completion.

Dark Forest may use separate attack logic, balancing, animation integration, and progression.

Do not merge Grace Garden’s premium Golden Orb save state with Dark Forest combat progression.

\---

# Victory Animation

Status: VERIFIED

Chibi Milton has a victory or celebration animation.

Potential uses:

* Achievement celebration
* Feature completion
* Future cutscenes
* Devotional completion
* World completion moments

Any new use should preserve current animation references.

\---

# Menu and Pause Interaction

Status: VERIFIED

The game contains:

* Title screen
* Pause access
* Help access
* Achievement interface
* Settings
* Credits
* Background Story
* Player Code entry

UI systems are documented separately.

Gameplay input should not continue unpredictably while modal interfaces are open.

\---

# Mobile Control System

Status: VERIFIED

Grace Garden supports touch input.

The mobile control system includes:

* Virtual movement joystick
* Context-sensitive action buttons
* Jump or action controls
* Vehicle controls such as Ascend and Land

Mobile control behavior must be tested after changes to:

* Input mapping
* UI scaling
* Player controller
* Vehicle controller
* Camera
* Interaction prompts

\---

# Browser Audio Activation

Status: VERIFIED AS A REQUIREMENT

Browsers may require user interaction before audio begins.

Gameplay systems must not assume audio can autoplay immediately.

The title-screen interaction may be used to satisfy browser audio activation requirements.

\---

# Save and Persistence

Status: VERIFIED AT DESIGN LEVEL

Grace Garden persistent state may include:

* Achievement progress
* Living Scripture Fragment progress
* Shiny Star progress
* Premium unlocks
* Settings

Session state may include:

* Current player location
* Current vehicle position
* Active animations
* Temporary visual effects
* Scripture currently displayed during the run
* Sacred Focus Mode current frame in future implementation

Exact technical behavior must be verified in the repository.

\---

# Session-Based Scripture Visibility

Status: VERIFIED

Collected Scripture text remains visible in the sky for the rest of the current gameplay run.

This is distinct from persistent collection completion.

The player may retain collection progress across sessions while the visible sky presentation is rebuilt or managed according to current session behavior.

Do not assume the same persistence rules apply to both collection state and sky display state.

\---

# Planned Sacred Focus Mode

Status: PLANNED — APPROVED

Sacred Focus Mode extends Grace Garden’s existing Scripture-in-the-sky philosophy.

Approved gameplay flow:

1. Approach the glowing devotional book.
2. Confirm:

   **“Do you want to read through Chibi Milton’s Devotional Book?”**

3. Select Yes or No.
4. Select weekly devotional content.
5. Choose:

   * Read
   * Read in Sky
   * Read to Me
6. Enter Sacred Focus Mode when appropriate.
7. Chibi Milton lies on the nearby bed.
8. The world blurs and darkens except for key focus elements.
9. Holy Spirit Bird writes in the sky.
10. Golden sparkles form text frames.
11. The final text frame remains after the sequence.
12. Normal exploration resumes.

This feature is not yet part of the verified current build.

\---

# Failure-State Philosophy

Grace Garden contains no traditional combat failure loop.

There is:

* No health bar
* No enemy damage
* No boss defeat state
* No death screen
* No combat restart loop

Falling off the world triggers recovery and can unlock an achievement.

Future Grace Garden additions should preserve the world’s low-pressure identity unless Milton explicitly approves otherwise.

\---

# Completion Philosophy

Grace Garden completion is driven by:

* Collectibles
* Achievements
* Interactions
* Exploration
* Premium optional content
* Time in the world

The player should never feel forced to rush.

\---

# Dark Forest Separation

Dark Forest contains separate systems such as:

* Enemy combat
* Health
* Damage
* Zone progression
* Boss progression
* Dark Forest collectibles
* Dark Forest achievements
* Dark Forest save data

These systems do not belong in Grace Garden unless explicitly approved as shared framework components.

\---

# Gameplay Regression Checklist

After modifying gameplay systems, verify:

* \[ ] Walking works
* \[ ] Running works
* \[ ] Jumping works
* \[ ] Falling and respawn work
* \[ ] Camera remains comfortable
* \[ ] Holy Spirit Bird follows correctly
* \[ ] Both benches work
* \[ ] Outdoor bed works
* \[ ] Swimming works
* \[ ] Diving works
* \[ ] Moving platforms work
* \[ ] Plane boarding works
* \[ ] Plane flight works
* \[ ] Plane landing works
* \[ ] Living Scripture Fragments work
* \[ ] Scripture popups work
* \[ ] Scripture appears in the sky
* \[ ] Shiny Stars work
* \[ ] All achievements remain obtainable
* \[ ] Player Code remains case-insensitive
* \[ ] Premium unlocks remain intact
* \[ ] Golden Orb ability still works
* \[ ] Mobile controls remain usable
* \[ ] Grace Garden save data remains independent
* \[ ] Dark Forest systems are unaffected

\---

# Codex Notes

Before changing a gameplay system:

1. Inspect the current implementation.
2. Identify every dependent scene and script.
3. Identify save implications.
4. Identify mobile UI implications.
5. Identify browser implications.
6. Create a Git checkpoint.
7. Make the smallest coherent change.
8. Test the system directly.
9. Run regression checks.
10. Update this document.

Do not rewrite working systems solely for stylistic preference.

\---

# Related Documents

* `README.md`
* `100\\\_WORLD\\\_OVERVIEW.md`
* `101\\\_CURRENT\\\_BUILD\\\_STATUS.md`
* `103\\\_UI\\\_AND\\\_PLAYER\\\_EXPERIENCE.md`
* `106\\\_INTERACTIVE\\\_SYSTEMS.md`
* `107\\\_COLLECTIBLES\\\_AND\\\_PROGRESSION.md`
* `108\\\_SAVE\\\_DATA\\\_AND\\\_PERSISTENT\\\_STATE.md`
* `113\\\_IMMERSIVE\\\_DEVOTIONAL\\\_EXPERIENCE.md`

\---

# Revision History

## Version 1.0

* Documented the current Grace Garden gameplay loop.
* Defined movement, traversal, interaction, collectible, achievement, premium, save, and mobile systems.
* Recorded Sacred Focus Mode as a planned extension rather than a current feature.

