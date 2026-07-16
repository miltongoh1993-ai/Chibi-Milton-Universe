# 22. Design Decision Log

## DF-001 - Separate Web Project
**Decision:** Dark Forest is a separate Godot web build and Netlify site.  
**Reason:** Smaller builds, independent updates, reduced regression risk, and better browser performance.

## DF-002 - No Connected Save
**Decision:** No Grace Garden save or Patreon reward transfer.  
**Reason:** Each world is self-contained and has independent rewards.

## DF-003 - Zone Gating
**Decision:** The next zone opens only when all assigned fragments and Wisps are cleared.  
**Reason:** Prevents running to Zone 9, aggroing everything, or clearing multiple zones with Circle of Light.

## DF-004 - Circle of Light AoE
**Decision:** Circle of Light is centred on the player rather than fired forward.  
**Reason:** Better matches the approved concept, functions as meaningful crowd control, and feels distinct from Golden Light Orb.

## DF-005 - Weather Restoration
**Decision:** Rain, thunder, and lightning stop after Chibi Devil’s defeat.  
**Reason:** Makes restoration complete and emotionally visible.

## DF-006 - Faced Tree Replacement
**Decision:** Every faced tree becomes a faceless tree after victory.  
**Reason:** Visibly removes Chibi Devil’s influence throughout the entire map.

## DF-007 - Map Bookend
**Decision:** The Map of Human Plans appears in the opening and is released at the ending.  
**Reason:** Gives the spiritual theme a tangible visual symbol and clear narrative resolution.

## DF-008 - Music Transition
**Decision:** Music changes to `Holy Spirit My Trustworthy Guide.mp3` after victory.  
**Reason:** Reinforces the emotional shift from conflict to restoration and peace.
