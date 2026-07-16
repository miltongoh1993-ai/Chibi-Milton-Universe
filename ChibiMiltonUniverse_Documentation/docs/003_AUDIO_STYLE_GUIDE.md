---
title: Audio Style Guide
document_id: 003
status: AUTHORITATIVE
version: 1.0
owner: Milton Goh
last_updated: 2026-07
applies_to:
  - Entire Chibi Milton Universe
priority: High
related_documents:
  - 000_UNIVERSE_CANON.md
  - 001_DEVELOPMENT_STANDARDS.md
  - 002_ART_STYLE_GUIDE.md
  - 010_AI_DEVELOPER_START_HERE.md
implementation_status: Active
---

# Chibi Milton Universe Audio Style Guide

## Purpose

This document defines the audio direction of the Chibi Milton Universe across games, animation, trailers, promotional videos, devotionals, and future media.

Its purpose is to preserve emotional consistency, clarity, family-friendly appeal, and technical quality while allowing each world to develop its own musical identity.

---

# Core Audio Identity

Audio in the Chibi Milton Universe should feel:

- Peaceful
- Uplifting
- Hopeful
- Warm
- Memorable
- Cinematic
- Spiritually encouraging
- Appropriate for children and families

Even in darker worlds, audio should remain purposeful rather than oppressive.

---

# Music Philosophy

Music should support the player’s emotional experience without overwhelming gameplay.

Music may communicate:

- Peace
- Wonder
- Worship
- Adventure
- Courage
- Reflection
- Victory

Avoid music that feels needlessly harsh, chaotic, frightening, or exhausting.

---

# Grace Garden Music Direction

Grace Garden music should feel:

- Peaceful
- Bright
- Relaxing
- Hopeful
- Gentle
- Welcoming

The music should encourage the player to remain in the world and explore at an unhurried pace.

The current Grace Garden music identity is connected to:

- “Holy Spirit My Trustworthy Guide”
- Golden-hour atmosphere
- Peaceful exploration
- Scripture meditation
- Rest

---

# Darker World Music Direction

Darker worlds may use:

- Lower registers
- Controlled tension
- Sparse percussion
- Dark ambient textures
- Strong contrast between darkness and divine light

However, audio should not become horror-focused.

When light or victory appears, the music should clearly shift toward hope, courage, and triumph.

---

# Sacred Focus Mode Audio Direction

Sacred Focus Mode requires a distinct audio treatment.

When Sacred Focus Mode begins:

1. Current background music smoothly fades to approximately 30% volume.
2. Ambient sounds continue naturally.
3. Narration, if active, becomes the dominant audio source.
4. UI sounds remain soft and unobtrusive.
5. Music returns gradually after the experience ends.

Approved ambient sounds include:

- Birds
- Wind
- Leaves
- Water
- Gentle environmental movement

The overall result should feel intimate, peaceful, and immersive.

---

# Narration Standards

Narration for devotionals should be:

- Warm
- Calm
- Clear
- Unhurried
- Easy to understand
- Emotionally sincere

Avoid:

- Overly theatrical delivery
- Aggressive preaching tone
- Excessive volume variation
- Distracting reverb
- Fast pacing

Narration should support spiritual reflection.

---

# Voice Treatment

Voice recordings should use:

- Clean noise reduction
- Gentle compression
- Consistent loudness
- Minimal room echo
- Clear pronunciation
- Comfortable listening level

Do not over-process voices.

The natural warmth of the speaker should remain.

---

# Sound Effects Philosophy

Sound effects should be:

- Clear
- Pleasant
- Readable
- Short
- Consistent in volume
- Appropriate for children

Avoid sharp, startling, or overly aggressive effects unless intentionally required by gameplay.

---

# Approved Sound Effect Categories

## UI Sounds

Examples:

- Button hover
- Button select
- Menu open
- Menu close
- Achievement unlock
- Confirmation prompt

UI sounds should be subtle and polished.

## Collectible Sounds

Examples:

- Living Scripture Fragment pickup
- Shiny Star pickup
- Achievement completion
- Premium unlock

Collectible sounds should feel rewarding without becoming loud or repetitive.

## Divine Light Sounds

Examples:

- Golden orb
- Scripture appearing in the sky
- Holy Spirit Bird writing
- Portal activation
- Sacred Focus Mode activation

These should use clean, luminous, sparkling, or airy textures.

## Vehicle Sounds

Examples:

- Plane start
- Plane flight
- Ascend
- Descend
- Landing

Vehicle sounds should be readable but not overpower the music.

## Environment Sounds

Examples:

- Water
- Birds
- Wind
- Leaves
- Soft footsteps
- Gentle world ambience

These should help the world feel alive.

---

# Holy Spirit Bird Audio

Holy Spirit Bird may use:

- Gentle wing sounds
- Soft chimes
- Light sparkle sounds
- Peaceful movement cues

Avoid:

- Harsh bird screeches
- Aggressive flapping
- Human-like vocalizations unless explicitly approved

The audio should preserve the character’s peaceful symbolism.

---

# Achievement Audio

Achievement unlocks should feel celebratory.

Preferred qualities:

- Short
- Bright
- Golden
- Memorable
- Non-intrusive

The sound should not interrupt the player for too long.

---

# Devotional Book Audio

The Chibi Milton Devotional Book should have its own audio identity.

Approved sounds may include:

- Soft magical hum
- Gentle page shimmer
- Subtle sparkle loop
- Quiet activation chime
- Page-turn sound
- Sacred Focus Mode entry cue

The book should sound inviting, not mysterious or ominous.

---

# Dynamic Audio Rules

Audio transitions should be smooth.

Use fades for:

- Scene changes
- Sacred Focus Mode
- Narration start and stop
- Portal travel
- World transitions

Avoid abrupt audio cuts unless required for technical recovery.

---

# Loudness and Mixing Priorities

Priority order during normal gameplay:

1. Critical dialogue or narration
2. Important gameplay cues
3. Music
4. Ambient sounds
5. Decorative sound effects

During Sacred Focus Mode:

1. Narration
2. Holy Spirit Bird writing cues
3. Ambient sounds
4. Reduced music
5. UI sounds

---

# Mobile and Browser Considerations

Audio must remain efficient for web deployment.

Preferred practices:

- Use compressed formats where appropriate
- Avoid unnecessarily long uncompressed files
- Loop ambience cleanly
- Prevent duplicate audio instances
- Respect browser autoplay restrictions
- Resume audio only after valid user interaction
- Test on mobile browsers

---

# Music File Standards

Music files should:

- Loop cleanly when intended
- Avoid clipping
- Use consistent loudness
- Be compressed without obvious quality loss
- Include clear filenames
- Avoid duplicate exports

Recommended naming examples:

GraceGarden_MainTheme.ogg

DarkForest_GameMusic.ogg

SacredFocus_Ambience.ogg

---

# Sound File Naming Standards

Use descriptive PascalCase or snake_case consistently.

Examples:

AchievementUnlock.ogg

ScriptureFragmentPickup.ogg

DevotionalBookActivate.ogg

HolySpiritBird_WriteSparkle.ogg

Avoid:

sound1.wav

newaudio.mp3

testfinal2.ogg

---

# Accessibility

Audio systems should support:

- Music volume
- Sound effect volume
- Narration volume
- Mute options
- Future subtitles
- Future narration speed controls

Accessibility improvements should be added without disrupting the base experience.

---

# AI Audio Generation Rules

AI-generated music or sound effects may be used only after review.

Check for:

- Emotional fit
- Audio artifacts
- Repetition
- Inappropriate lyrics
- Copyright risk
- Excessive harshness
- Poor looping
- Loudness inconsistency

AI-generated audio is not automatically approved.

---

# Regression Checklist

Before approving an audio change, verify:

- [ ] No clipping or distortion
- [ ] Music volume is comfortable
- [ ] Narration remains clear
- [ ] Sacred Focus Mode fades correctly
- [ ] Browser autoplay behavior is respected
- [ ] Mobile audio works
- [ ] Ambient loops are seamless
- [ ] UI sounds are not too loud
- [ ] No duplicate tracks play simultaneously
- [ ] World identity remains consistent

---

# Codex Notes

Codex must not replace approved music or sound files without explicit instruction.

Before modifying audio routing:

1. Identify all buses and managers affected.
2. Preserve user volume settings.
3. Test browser behavior.
4. Confirm Sacred Focus Mode ducking still works.
5. Update this document if the architecture changes.

---

# Related Documents

- 000_UNIVERSE_CANON.md
- 001_DEVELOPMENT_STANDARDS.md
- 002_ART_STYLE_GUIDE.md
- 010_AI_DEVELOPER_START_HERE.md

---

# Revision History

## Version 1.0

- Established franchise-wide music, sound effect, narration, mixing, and browser audio standards.
- Added Sacred Focus Mode audio behavior.
- Defined devotional book and Holy Spirit Bird audio direction.
