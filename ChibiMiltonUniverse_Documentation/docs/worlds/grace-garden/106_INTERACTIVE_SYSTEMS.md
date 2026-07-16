\---

title: Grace Garden Interactive Systems
document\_id: 106
status: VERIFIED
version: 1.0
owner: Milton Goh
last\_updated: 2026-07
applies\_to:

* Chibi Milton — Grace Garden
priority: Critical
related\_documents:
* README.md
* 102\_GAMEPLAY\_SYSTEMS.md
* 103\_UI\_AND\_PLAYER\_EXPERIENCE.md
* 104\_WORLD\_LAYOUT\_AND\_LOCATIONS.md
* 105\_CHARACTERS\_AND\_ENTITIES.md
* 107\_COLLECTIBLES\_AND\_PROGRESSION.md
* 113\_IMMERSIVE\_DEVOTIONAL\_EXPERIENCE.md
implementation\_status: Active

\---

# Chibi Milton — Grace Garden

## Interactive Systems

## Purpose

This document defines the player-facing interaction systems within Grace Garden.

An interactive system is any object, trigger, prompt, collectible, vehicle, menu, or world feature the player can:

* Activate
* Collect
* Enter
* Exit
* Sit on
* Sleep on
* Read
* Confirm
* Use
* Inspect

The purpose of this document is to preserve clear behavior, prevent duplicate or conflicting interactions, and give Codex a single reference for how existing and planned interactions should work.

Exact Godot node paths, signals, input actions, scripts, groups, and collision layers must be verified from the project before implementation changes.

\---

# Interaction Design Philosophy

Grace Garden interactions should encourage:

* Curiosity
* Exploration
* Rest
* Scripture engagement
* Discovery
* Delight
* Peaceful immersion

Interactions should not punish the player unnecessarily.

They should feel:

* Clear
* Responsive
* Forgiving
* Mobile-friendly
* Easy for children to understand

\---

# General Interaction Rules

Every interaction should:

1. Have a clear trigger.
2. Use understandable wording.
3. Avoid accidental repeated activation.
4. Work on desktop and mobile.
5. Return player control cleanly.
6. Avoid duplicate UI windows.
7. Avoid conflicting animations.
8. Preserve save integrity.
9. Respect the current player state.
10. Be regression-tested after changes.

\---

# Interaction State Safety

The player should not be allowed to enter multiple incompatible interactions at the same time.

Examples of conflicting states:

* Sitting while boarding the plane
* Sleeping while swimming
* Opening a Scripture popup while another modal is active
* Entering Sacred Focus Mode while already in another interaction
* Triggering the same collectible twice
* Redeeming a Player Code multiple times in one frame

Codex should identify the current interaction-state architecture before adding new systems.

\---

# Living Scripture Fragments

Status: VERIFIED

Current total:

10

## Purpose

Living Scripture Fragments reward exploration with God’s Word.

They are not ordinary collectibles.

They transform the environment by placing Scripture in the sky.

## Interaction Flow

1. Player enters the fragment’s collection area.
2. The fragment is collected once.
3. The fragment disappears.
4. Collection progress updates.
5. Save state updates according to current implementation.
6. A Scripture popup appears.
7. The player reads the verse.
8. The player closes the popup.
9. The corresponding Scripture appears as glowing golden text in the sky.
10. Normal exploration resumes.
11. The Scripture remains visible for the rest of the current gameplay run.

## Required Safeguards

* Prevent duplicate collection.
* Prevent duplicate popup creation.
* Preserve the verse-to-fragment mapping.
* Preserve the fragment’s unique identifier.
* Preserve achievement progress.
* Preserve save compatibility.
* Ensure the popup closes correctly.
* Ensure the sky text appears only after the intended flow.

## Related Achievement

**Mind Rescuer**

Requirement:

Collect all 10 Living Scripture Fragments.

\---

# Scripture Popup Interaction

Status: VERIFIED

The Scripture popup is a modal reading interaction.

## Required Behavior

* Display the verse.
* Display the Scripture reference.
* Remain readable on mobile.
* Pause or safely constrain conflicting input.
* Include a clear close action.
* Return control cleanly.
* Trigger the corresponding sky text after closing.

## Interaction Rule

The player should not accidentally dismiss the popup with the same input that collected the fragment.

A short input lock, release check, or equivalent safe pattern may be required.

\---

# Scripture Sky Interaction Result

Status: VERIFIED

The sky text is not directly collected.

It is the persistent visual result of the Living Scripture Fragment interaction.

## Behavior

* Golden
* Glowing
* Large
* Readable
* Visible for the current run
* Non-blocking
* Non-colliding
* Performance-conscious

The Scripture Sky must not capture input or interfere with movement.

\---

# Shiny Stars

Status: VERIFIED

Current total:

10

Availability:

Premium Grace Garden content.

## Interaction Flow

1. Player enters the star’s collection area.
2. The star is collected once.
3. The star disappears.
4. Progress updates.
5. Save state updates.
6. Achievement progress is checked.
7. Reward feedback appears or plays.

## Required Safeguards

* Prevent duplicate collection.
* Preserve unique star tracking.
* Preserve save state.
* Preserve achievement progress.
* Ensure the star is reachable.
* Ensure premium gating remains correct.

## Related Achievement

**Touch the Stars**

Requirement:

Collect all 10 Shiny Stars.

\---

# Bench Interactions

Status: VERIFIED

Current total:

2

## Player Action

Sit.

## Purpose

* Encourage rest
* Encourage scenic appreciation
* Reinforce Grace Garden’s peaceful identity
* Support achievement progression

## Interaction Flow

1. Player approaches the bench.
2. Interaction becomes available.
3. Player activates the interaction.
4. Chibi Milton aligns with the correct sitting position.
5. Sitting animation plays.
6. Bench progress is recorded if not already recorded.
7. Player exits the interaction.
8. Normal control resumes.

## Required Safeguards

* Prevent incorrect rotation.
* Prevent clipping into the bench.
* Prevent double-counting.
* Preserve separate identity for each bench.
* Prevent the player from remaining permanently locked.
* Restore camera and controls correctly.

## Related Achievement

**Rest and Relax**

Requirement:

Sit on both benches.

\---

# Outdoor Bed Interaction

Status: VERIFIED

## Player Action

Lie down or sleep.

## Purpose

* Reward rest
* Support peaceful roleplay
* Reinforce the world theme
* Support achievement progression
* Provide the physical resting location for Sacred Focus Mode

## Interaction Flow

1. Player approaches the bed.
2. Interaction becomes available.
3. Player activates the interaction.
4. Chibi Milton aligns with the correct lying position.
5. Sleep or resting animation plays.
6. Achievement progress is recorded if applicable.
7. Player exits.
8. Normal control resumes.

## Required Safeguards

* Avoid clipping into the bed.
* Preserve correct alignment.
* Prevent repeated achievement triggers.
* Restore player control.
* Avoid conflicts with the planned devotional book.
* Preserve the ordinary sleep interaction after Sacred Focus Mode is added.

## Related Achievement

**I Need a Nap**

Requirement:

Sleep on the outdoor bed at least once.

\---

# Swimming Interaction

Status: VERIFIED

Swimming is triggered by entering the water area.

## Required Behavior

* Transition from land movement to swimming.
* Preserve camera comfort.
* Use intuitive controls.
* Support mobile input.
* Allow safe exit from the water.
* Avoid unintended sinking.
* Avoid getting trapped against collision.

Swimming is a traversal state rather than a one-time interaction.

\---

# Diving Interaction

Status: VERIFIED

The player may dive underwater.

## Required Behavior

* Enter diving state intentionally.
* Maintain controllable movement.
* Allow return to the surface.
* Allow the player to reach the riverbed.
* Preserve the Deep Diver trigger.
* Avoid trapping the player.

## Related Achievement

**Deep Diver**

Requirement:

Touch the bottom of the riverbed.

\---

# Moving Platform Interaction

Status: VERIFIED

Moving platforms interact with the player through standing, carrying, or movement synchronization.

## Required Behavior

* Carry the player reliably.
* Avoid sliding the player off unexpectedly.
* Avoid launching the player.
* Preserve collision.
* Work with jumping.
* Remain predictable on mobile.
* Keep elevated collectibles reachable.

Exact implementation may use parenting, velocity transfer, platform motion, or another Godot-compatible method.

Do not rewrite it without verifying current behavior.

\---

# Futuristic Plane Interaction

Status: VERIFIED

Availability:

Premium Grace Garden content.

## Player Actions

* Board
* Fly
* Ascend
* Descend
* Land
* Exit

## Interaction Flow

1. Player approaches the plane.
2. Boarding interaction becomes available.
3. Player activates boarding.
4. Player state changes to vehicle mode.
5. Camera and controls switch appropriately.
6. Plane movement becomes active.
7. Vehicle-specific UI appears.
8. Player lands or exits.
9. Standard controls return.
10. Vehicle-specific UI hides.

## Required Safeguards

* Prevent boarding while already interacting.
* Prevent duplicate player models.
* Prevent input conflicts.
* Preserve camera state.
* Preserve player visibility according to current design.
* Restore standard controls after exit.
* Avoid spawning the player inside collision.
* Preserve premium unlock state.

\---

# Player Code Interaction

Status: VERIFIED

Location:

Title screen.

Official code:

`Future7`

The code is case-insensitive.

## Interaction Flow

1. Player opens Enter Player Code.
2. Input field becomes active.
3. Player enters a code.
4. Player confirms.
5. Code is normalized for case-insensitive validation.
6. System checks validity.
7. Success or invalid feedback appears.
8. Valid unlocks are saved.
9. Player returns to the menu or continues.

## Unlocks

* Futuristic Chibi Milton costume
* Futuristic Plane Vehicle
* Shiny Stars mini-game
* Two premium achievement badges
* Golden Orb ability

## Required Safeguards

* Do not reset existing unlocks.
* Do not expose internal validation logic.
* Prevent duplicate reward corruption.
* Preserve case-insensitive behavior.
* Preserve Grace Garden-only save ownership.
* Do not write Dark Forest progression.

\---

# Achievement Menu Interaction

Status: VERIFIED

The achievement menu allows the player to review progress.

## Required Elements

* Badge icon
* Achievement title
* Unlock description
* Progress value where applicable
* Locked or unlocked state

## Required Safeguards

* Load saved state correctly.
* Avoid showing false unlocks.
* Avoid hiding legitimate unlocks.
* Preserve badge references.
* Preserve all eight achievements.

Known regression risks:

* Touch the Stars badge loading
* I Need a Nap badge loading

\---

# Pause Interaction

Status: VERIFIED

The pause system should:

* Pause or safely constrain gameplay.
* Prevent unintended movement.
* Avoid duplicate menus.
* Preserve player state.
* Preserve vehicle state.
* Resume cleanly.

The exact pause semantics for animations, timers, music, and achievement tracking must be verified from the project.

\---

# Help Interaction

Status: VERIFIED

The `?` help button provides gameplay assistance.

The help interface should:

* Explain controls simply.
* Support mobile users.
* Remain concise.
* Close cleanly.
* Avoid conflicting with other modal interfaces.

\---

# Planned Chibi Milton Devotional Book Interaction

Status: PLANNED — APPROVED

## Entity

Interactive Chibi Milton Devotional Book.

## Approved Prompt

> Do you want to read through Chibi Milton’s Devotional Book?

Buttons:

* Yes
* No

## Prompt Flow

1. Player enters interaction range.
2. Book prompt becomes available.
3. Player activates the interaction.
4. Confirmation prompt appears.
5. Player selects Yes or No.

### Yes

Open the Devotional Library.

### No

Close the prompt and return control.

## Reopen Rule

The prompt must not automatically reopen immediately after No.

It may reopen when:

* The player leaves and re-enters the interaction area, or
* The player deliberately interacts again

\---

# Devotional Book Visual Interaction Feedback

Status: PLANNED — APPROVED

The book should attract attention through:

* Soft golden glow
* Floating golden particles
* Gentle pulsing light
* Controlled bloom
* Subtle page shimmer
* Optional low-amplitude hover

Effects should not:

* Hide the mesh
* Obscure the interaction prompt
* Cause excessive performance cost
* Create harsh flashing
* Spill excessive bloom across the scene

\---

# Devotional Library Interaction

Status: PLANNED — APPROVED

The library uses weekly content.

Approved categories may include:

* Weekly Devotional
* Sermon Notes
* Articles
* Bible Studies
* Testimonies
* Archive

The system is weekly, not daily.

## Approved Modes

* Read
* Read in Sky
* Read to Me

\---

# Read Mode

Status: PLANNED

The player reads content in a standard interface.

Required behavior:

* Readable text
* Clear scrolling
* Clear close action
* Mobile-friendly layout
* No forced Sacred Focus Mode
* Return to library or gameplay cleanly

\---

# Read in Sky Interaction

Status: PLANNED — APPROVED

Selecting Read in Sky begins Sacred Focus Mode.

## Flow

1. Confirm selected content.
2. Prepare player and companion states.
3. Move or align Chibi Milton to the nearby bed.
4. Enter resting pose.
5. Keep Chibi Milton in focus.
6. Keep Holy Spirit Bird in focus.
7. Keep the Devotional Book in focus.
8. Keep sky text in focus.
9. Blur and darken the remaining world.
10. Reduce background music to approximately 30 percent.
11. Keep ambient sounds.
12. Begin Holy Spirit Bird writing animation.
13. Display devotional text in frames.
14. End the sequence.
15. Restore normal gameplay.
16. Keep only the final text frame in the sky.

\---

# Read to Me Interaction

Status: PLANNED

Narration controls should include:

* Play
* Pause
* Resume
* Stop
* Next
* Previous
* Volume
* Progress bar

Future enhancement:

* Playback speed

Narration should not conflict with background music or duplicate audio.

\---

# Sacred Focus Mode Input Rules

Status: PLANNED — APPROVED

During Sacred Focus Mode:

* Standard movement input is constrained.
* Conflicting interactions are disabled.
* Exit or stop controls remain available.
* UI remains readable.
* The player cannot board the plane.
* The player cannot collect items accidentally.
* The player cannot trigger another interaction.
* Normal controls return after exit.

\---

# Final Sky Frame Interaction Result

Status: PLANNED — APPROVED

At the end of Sacred Focus Mode:

1. Earlier text frames are removed or replaced.
2. The final frame remains.
3. Chibi Milton returns to normal state.
4. Holy Spirit Bird returns to normal companion behavior.
5. Music returns gradually.
6. World blur and darkening end.
7. Standard HUD and controls return.
8. The final frame remains visible for the rest of the current run.
9. A new devotional may intentionally replace it.

The final frame must not be a modal UI window.

It is world-space sky text.

\---

# Interaction Priority

When multiple interactions overlap, use a clear priority system.

Suggested priority:

1. Active modal interface
2. Active Sacred Focus Mode
3. Vehicle interaction
4. Bed or bench interaction
5. Collectible interaction
6. General prompt
7. Passive world state

Exact priority should match the current architecture where practical.

\---

# Interaction Prompt Standards

Prompts should:

* Be concise
* Use approved wording
* Remain readable
* Support touch
* Avoid flickering
* Appear only in valid range
* Hide when invalid
* Avoid stacking
* Avoid repeated activation
* Respect current player state

\---

# Mobile Interaction Requirements

Every interaction must be tested for:

* Touch target size
* Button spacing
* Prompt readability
* Modal close behavior
* Virtual joystick conflicts
* Action-button conflicts
* Vehicle controls
* Device aspect ratio
* Orientation
* Mobile browser input

Desktop-only testing is not sufficient.

\---

# Interaction Analytics

Where analytics are implemented, useful events may include:

* Scripture Fragment collected
* Shiny Star collected
* Bench used
* Bed used
* Plane boarded
* Plane flight started
* Player Code redeemed
* Devotional Book opened
* Sacred Focus Mode started
* Sacred Focus Mode completed
* Read to Me started
* Devotional final frame displayed

Analytics must remain lightweight and identify the world as Grace Garden.

\---

# Interaction Regression Checklist

* \[ ] Collectibles trigger only once
* \[ ] Scripture popup appears once
* \[ ] Scripture sky text appears correctly
* \[ ] Both benches work
* \[ ] Bench progress counts separately
* \[ ] Bed interaction works
* \[ ] I Need a Nap unlocks
* \[ ] Swimming transition works
* \[ ] Diving works
* \[ ] Deep Diver remains obtainable
* \[ ] Moving platforms carry the player
* \[ ] Plane boarding works
* \[ ] Plane controls appear
* \[ ] Plane exit restores controls
* \[ ] Player Code remains case-insensitive
* \[ ] Premium unlocks persist
* \[ ] Achievement menu loads badges
* \[ ] Touch the Stars badge loads
* \[ ] I Need a Nap badge loads
* \[ ] Pause works
* \[ ] Help works
* \[ ] No interaction prompt flickers
* \[ ] No prompt opens repeatedly
* \[ ] No duplicate modal windows appear
* \[ ] Mobile controls remain usable
* \[ ] Save data remains intact
* \[ ] Dark Forest save data is unaffected

\---

# Codex Notes

Before adding or changing an interaction:

1. Inspect the current interaction architecture.
2. Identify player-state handling.
3. Identify input actions.
4. Identify mobile UI.
5. Identify save implications.
6. Identify achievement implications.
7. Identify analytics implications.
8. Create a Git checkpoint.
9. Implement incrementally.
10. Test all exit paths.
11. Update this document.

Never add a new interaction by bypassing the existing player-state system without a strong reason.

\---

# Related Documents

* `README.md`
* `102\\\_GAMEPLAY\\\_SYSTEMS.md`
* `103\\\_UI\\\_AND\\\_PLAYER\\\_EXPERIENCE.md`
* `104\\\_WORLD\\\_LAYOUT\\\_AND\\\_LOCATIONS.md`
* `105\\\_CHARACTERS\\\_AND\\\_ENTITIES.md`
* `107\\\_COLLECTIBLES\\\_AND\\\_PROGRESSION.md`
* `113\\\_IMMERSIVE\\\_DEVOTIONAL\\\_EXPERIENCE.md`

\---

# Revision History

## Version 1.0

* Documented current Grace Garden interactive systems.
* Added interaction-state safety, Player Code flow, vehicle flow, collectible flow, and achievement UI requirements.
* Added the complete planned Devotional Book and Sacred Focus Mode interaction flow.

