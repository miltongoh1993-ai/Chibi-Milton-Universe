\---

title: Grace Garden UI and Player Experience
document\_id: 103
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
* 102\_GAMEPLAY\_SYSTEMS.md
* 106\_INTERACTIVE\_SYSTEMS.md
* 113\_IMMERSIVE\_DEVOTIONAL\_EXPERIENCE.md
implementation\_status: Active

\---

# Chibi Milton — Grace Garden

## UI and Player Experience

## Purpose

This document defines the current Grace Garden user interface, player-facing flows, interaction prompts, HUD behavior, mobile controls, and experience principles.

Its purpose is to preserve:

* Clarity
* Ease of use
* Child-friendly navigation
* Mobile readability
* Consistent visual language
* Stable menu flow
* Accessibility across browsers and devices

Exact node paths, scene names, script names, anchors, containers, and control properties must be verified from the Godot project before technical changes.

\---

# Player Experience Principles

Grace Garden UI should feel:

* Clear
* Calm
* Friendly
* Uncluttered
* Easy to understand
* Suitable for children
* Readable on mobile
* Consistent with the world’s peaceful identity

The interface should support the experience without dominating it.

Players should rarely need external instructions.

\---

# Title Screen

Status: VERIFIED

The title screen is the first major player-facing interface.

Current verified options:

* Start Game
* Background Story
* Enter Player Code
* Settings
* Credits

The title screen should preserve:

* Strong readability
* Clear button hierarchy
* Grace Garden visual identity
* Easy touch interaction
* Consistent spacing
* A welcoming tone

\---

# Title Screen Visual Direction

The title screen uses Grace Garden’s established visual identity.

Approved qualities include:

* Golden sky
* Rainbow artwork
* Bright and hopeful atmosphere
* Large centered title
* Family-friendly layout
* Clear call-to-action buttons

Verified subtitle:

> Explore, collect, and walk with the Holy Spirit Bird.

Do not replace the title screen’s emotional tone with a dark or combat-focused presentation.

\---

# Start Game Flow

Status: VERIFIED

Selecting **Start Game** begins the Grace Garden experience.

Expected flow:

1. Player selects Start Game.
2. Required audio or browser interaction state is initialized.
3. Grace Garden loads.
4. Player enters the world.
5. HUD and controls appear.
6. Gameplay begins.

The transition should avoid:

* Duplicate scene loads
* Missing controls
* Frozen input
* Multiple music tracks
* Black screens without feedback
* Unnecessary delays

\---

# Background Story

Status: VERIFIED

The title screen contains a **Background Story** option.

Purpose:

* Introduce the Grace Garden setting
* Explain the spiritual conflict behind the world
* Provide context for Living Scripture Fragments
* Explain the role of Holy Spirit Bird
* Prepare the player emotionally before exploration

The story interface should remain readable and optional.

Players should be able to return to the title screen easily.

\---

# Enter Player Code

Status: VERIFIED

The title screen contains an **Enter Player Code** option.

Current official code:

`Future7`

The code is case-insensitive.

Successful redemption unlocks:

* Futuristic Chibi Milton costume
* Futuristic Plane Vehicle
* Shiny Stars mini-game
* Two premium achievement badges
* Golden Orb ability

The interface should clearly communicate:

* Input field
* Submit or confirm action
* Success state
* Invalid-code state
* Already-unlocked state where applicable
* Easy return to the title screen

Do not expose internal save fields or debugging information to players.

\---

# Player Code Feedback

Status: VERIFIED AT DESIGN LEVEL

Recommended feedback behavior:

## Valid Code

Display a clear success message.

Confirm the unlocked content.

## Invalid Code

Display a polite error message.

Allow the player to try again.

## Existing Unlock

Do not remove or reset existing premium content.

The system may confirm that the content is already unlocked.

Exact current wording must be verified from the project before revision.

\---

# Settings

Status: VERIFIED

The title screen contains a **Settings** option.

Current or expected settings may include:

* Music volume
* Sound effects volume
* Mute behavior
* Graphics or performance options where applicable
* Future accessibility controls

Settings should:

* Be understandable
* Save appropriately
* Avoid technical jargon
* Use large touch-friendly controls
* Return cleanly to the previous menu

\---

# Credits

Status: VERIFIED

The title screen contains a **Credits** option.

Purpose:

* Acknowledge creators
* Acknowledge contributors
* Acknowledge tools, music, assets, or support where required

Credits should remain readable and easy to exit.

\---

# In-Game HUD

Status: VERIFIED

The Grace Garden HUD is intentionally minimal.

Verified HUD elements include:

## Top-Left

* Living Scripture Fragment counter
* Shiny Star counter when premium content is active

## Top-Right

* Pause button
* Help button represented by `?`

## Mobile Gameplay Area

* Virtual joystick
* Jump or action controls
* Context-sensitive buttons
* Vehicle controls when using the plane

The HUD should preserve the world’s visibility.

\---

# Living Scripture Fragment Counter

Status: VERIFIED

The HUD tracks collected Living Scripture Fragments.

Current total:

10

The counter should:

* Update immediately after collection
* Display clear progress
* Remain readable against the environment
* Avoid covering important gameplay areas
* Support mobile layouts

\---

# Shiny Star Counter

Status: VERIFIED

The HUD tracks Shiny Stars when the premium system is unlocked.

Current total:

10

The counter should:

* Remain hidden or inactive when the system is unavailable, according to current design
* Update after collection
* Support achievement completion
* Remain visually distinct from Scripture Fragments

Exact conditional-visibility behavior must be confirmed from the project.

\---

# Pause Interface

Status: VERIFIED

The pause button is available during gameplay.

The pause system should:

* Suspend or safely limit gameplay
* Prevent accidental movement
* Avoid duplicate audio
* Preserve the player’s current state
* Offer a clear resume action
* Avoid corrupting save data

Exact pause-menu options must be verified before modification.

\---

# Help Interface

Status: VERIFIED

A help button represented by `?` appears in the HUD.

Purpose:

* Explain controls
* Help players understand interaction
* Support mobile users
* Reduce confusion

Help content should remain concise and readable.

\---

# Living Scripture Popup

Status: VERIFIED

Collecting a Living Scripture Fragment displays a Scripture popup.

The popup should:

* Present the verse clearly
* Include the Scripture reference
* Use readable text size
* Support mobile screens
* Prevent conflicting gameplay input
* Include a clear close action
* Transition into the Scripture Sky result

Example verified verse presentation:

> Your word is a lamp to my feet and a light to my path.  
> Psalm 119:105

The exact translation and current verse list are documented separately.

\---

# Scripture Popup Flow

Approved behavior:

1. Player collects a fragment.
2. HUD counter updates.
3. Popup appears.
4. Verse and reference are readable.
5. Player closes the popup.
6. Corresponding golden text appears in the sky.
7. Normal exploration resumes.

The popup should not trap the player or reopen repeatedly.

\---

# Achievement Interface

Status: VERIFIED

The achievement screen displays all current Grace Garden achievements.

Expected elements:

* Badge icon
* Achievement title
* Unlock requirement
* Current progress where applicable
* Locked or unlocked state

Current total:

8 achievements

The interface should help the player understand what remains to be completed.

\---

# Current Achievement Display Requirements

The UI must support these current achievements:

* Leap of Faith
* Deep Diver
* Rest and Relax
* Garden Explorer
* Mind Rescuer
* Touch the Stars
* Chibi Milton Universe Supporter
* I Need a Nap

Progress examples include:

* 2 of 2 benches
* 10 of 10 fragments
* 10 of 10 stars
* 1 of 1 supporter unlock

Achievement badges must load correctly from saved player data.

Known bug risk:

* Touch the Stars badge loading
* I Need a Nap badge loading

These require regression testing when save or UI code changes.

\---

# Mobile Virtual Joystick

Status: VERIFIED

The mobile interface includes a virtual joystick.

The joystick should:

* Use intuitive direction mapping
* Support smooth movement
* Avoid inverted vertical behavior
* Remain visible
* Scale appropriately
* Avoid blocking the world unnecessarily
* Work across supported mobile devices

Historical issue:

Joystick up and down behavior has previously been inverted.

This must remain in the regression checklist.

\---

# Mobile Jump and Action Buttons

Status: VERIFIED

Mobile controls include jump or context-sensitive action buttons.

These controls should:

* Remain reachable by thumb
* Be large enough to tap
* Avoid overlapping one another
* Change context clearly
* Remain visible on different aspect ratios

Historical issue:

Some devices have previously failed to display jump or joystick UI.

Test on multiple device sizes.

\---

# Vehicle Controls

Status: VERIFIED

When using the Futuristic Plane, the interface includes vehicle-specific controls.

Verified labels include:

* Ascend
* Land

Additional context-sensitive controls may include:

* Descend
* Exit
* Steering or movement controls

Vehicle controls should replace or supplement standard controls without leaving duplicate conflicting buttons.

\---

# Interaction Prompts

Status: VERIFIED AT DESIGN LEVEL

Interaction prompts should:

* Appear when the player is in valid range
* Use simple language
* Support keyboard and touch
* Avoid flickering
* Avoid reopening immediately after dismissal
* Disappear when the player leaves range
* Prevent duplicate activation

The prompt system should be reusable without becoming world-specific where practical.

\---

# Planned Devotional Book Prompt

Status: PLANNED — APPROVED

When the player approaches the Chibi Milton Devotional Book, show this exact prompt:

> Do you want to read through Chibi Milton’s Devotional Book?

Buttons:

* Yes
* No

Behavior:

## Yes

Open the Devotional Library.

## No

Close the prompt and return control to the player.

The prompt should not automatically reopen until:

* The player leaves and re-enters the interaction range, or
* The player deliberately interacts with the book again

Do not change the wording without Milton’s approval.

\---

# Planned Devotional Library

Status: PLANNED — APPROVED

The library should support weekly featured content.

Approved content categories may include:

* Weekly Devotional
* Sermon Notes
* Articles
* Bible Studies
* Testimonies
* Archive

The system is weekly, not daily.

\---

# Planned Reading Mode Interface

Status: PLANNED — APPROVED

Approved modes:

* Read
* Read in Sky
* Read to Me

The mode-selection interface should explain each option clearly.

## Read

Open a standard reading interface.

## Read in Sky

Begin Sacred Focus Mode.

## Read to Me

Begin narrated playback.

\---

# Planned Narration Controls

Status: PLANNED

Required controls:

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

Controls should remain readable and unobtrusive.

\---

# Sacred Focus Mode UI Behavior

Status: PLANNED — APPROVED

During Sacred Focus Mode:

* Standard gameplay HUD may fade or hide where appropriate
* Essential exit or playback controls remain available
* Chibi Milton stays in focus
* Holy Spirit Bird stays in focus
* The devotional book stays in focus
* Sky text stays readable
* The remaining world blurs and darkens
* Input is constrained to the devotional experience
* Normal controls return cleanly after completion or exit

The interface must not leave the player trapped in the mode.

\---

# Final Sky Frame Behavior

Status: PLANNED — APPROVED

After the devotional sequence ends:

* Only the final text frame remains in the sky
* Earlier frames are removed or replaced
* Normal gameplay resumes
* The final frame remains visible for the rest of the current Grace Garden run
* A new devotional may intentionally replace it

The final frame is a world presentation state, not a modal UI window.

\---

# UI Visual Style

Grace Garden UI should use:

* Dark or semi-transparent panels
* Gold accents
* Clear button states
* Large readable text
* Generous spacing
* Strong contrast
* Consistent rounded shapes where appropriate

Avoid:

* Dense menus
* Tiny text
* Excessive ornament
* Unclear icons
* Low contrast
* Overlapping touch targets

\---

# Typography

UI typography should prioritize:

* Mobile readability
* Clear hierarchy
* Strong contrast
* Comfortable line spacing
* Readable Scripture presentation

Sky text may use a more elegant style, but interface text should remain highly practical.

\---

# Responsive Layout Requirements

UI must work across:

* Desktop browsers
* Mobile browsers
* Tablets
* Different aspect ratios
* Portrait-oriented screens where applicable

Test:

* Anchors
* Containers
* Safe margins
* Text wrapping
* Button spacing
* Virtual controls
* Popup dimensions

Do not rely on one device resolution.

\---

# Browser Audio UX

Status: VERIFIED AS A REQUIREMENT

Because browsers may block autoplay:

* Use valid player interaction to initialize audio
* Avoid silent launches without feedback
* Preserve settings after activation
* Do not spawn duplicate music instances

The title-screen flow should support browser audio activation.

\---

# Error and Confirmation Messaging

Messages should be:

* Polite
* Clear
* Brief
* Non-technical
* Actionable

Avoid exposing:

* Stack traces
* File paths
* Internal save keys
* Debug labels
* Developer-only terminology

\---

# Accessibility Direction

Future accessibility support may include:

* Adjustable text size
* Subtitle support
* Narration volume
* Narration speed
* Reduced motion
* High-contrast mode
* Input remapping
* Simplified control display

Accessibility additions should not disrupt the base layout.

\---

# UI State Safety

When a modal UI is open:

* Prevent duplicate input
* Prevent unintended movement
* Prevent multiple copies of the same popup
* Preserve current game state
* Return focus correctly
* Restore controls when closed
* Avoid changing save data until a valid action occurs

\---

# Player Experience Success Criteria

The interface succeeds when:

* Children can understand it
* Mobile players can use it comfortably
* Players know what to do next
* Scripture remains readable
* Menus feel consistent
* Premium redemption is clear
* Sacred Focus Mode feels peaceful
* The world remains the visual focus

\---

# UI Regression Checklist

* \[ ] Title screen displays correctly
* \[ ] Start Game works
* \[ ] Background Story opens and closes
* \[ ] Player Code entry works
* \[ ] Valid-code feedback works
* \[ ] Invalid-code feedback works
* \[ ] Settings work
* \[ ] Credits open and close
* \[ ] HUD counters display
* \[ ] Scripture counter updates
* \[ ] Star counter updates when applicable
* \[ ] Pause works
* \[ ] Help works
* \[ ] Scripture popup displays correctly
* \[ ] Scripture popup closes correctly
* \[ ] Achievement badges load from save data
* \[ ] Touch the Stars badge loads
* \[ ] I Need a Nap badge loads
* \[ ] Virtual joystick appears
* \[ ] Joystick direction is correct
* \[ ] Jump button appears
* \[ ] Vehicle controls appear correctly
* \[ ] No controls overlap
* \[ ] UI scales across supported devices
* \[ ] Browser audio activates correctly
* \[ ] No duplicate modal windows appear
* \[ ] Gameplay input returns after closing UI

\---

# Codex Notes

Before modifying UI:

1. Inspect the current Control-node hierarchy.
2. Identify anchors and containers.
3. Identify desktop and mobile variants.
4. Identify scripts controlling visibility.
5. Identify save-linked UI states.
6. Create a Git checkpoint.
7. Test at multiple resolutions.
8. Test keyboard, mouse, and touch.
9. Check achievement badge loading.
10. Update this document.

Do not redesign the entire interface to solve one isolated bug.

\---

# Related Documents

* `README.md`
* `100\\\_WORLD\\\_OVERVIEW.md`
* `101\\\_CURRENT\\\_BUILD\\\_STATUS.md`
* `102\\\_GAMEPLAY\\\_SYSTEMS.md`
* `106\\\_INTERACTIVE\\\_SYSTEMS.md`
* `113\\\_IMMERSIVE\\\_DEVOTIONAL\\\_EXPERIENCE.md`

\---

# Revision History

## Version 1.0

* Documented Grace Garden title screen, HUD, menus, popups, achievements, mobile controls, and player-code UX.
* Added approved devotional-book prompt and Sacred Focus Mode UI requirements.
* Added mobile and achievement-loading regression checks.

