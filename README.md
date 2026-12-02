# PSII-Modernization-Enhanced-ENG
This is an expanded version of the Modernization mod for Phantasy Star II

Database match: Phantasy Star II (USA, Europe) (Rev A)
Database: No-Intro: Genesis (v. 20210226-213851)
File/ROM SHA-1: 0711080E968490A6B8C5FAFBB9DB3E62BA597231
File/ROM CRC32: 904FA047

================================================================================
PHANTASY STAR II: MODERNIZATION — ENHANCED EDITION
List of Additions & Changes vs. Original "Phantasy Star II Modernization" Mod
================================================================================


================================================================================
(Listed in ascending order of significance — from minor additions to major features)
================================================================================

1. ORIGINAL KUERI & PIATA GEOGRAPHY RESTORED
--------------------------------------------
* Reverted the city swap introduced in Modernization back to original Phantasy
  Star II canon:
  - Kueri is located in southwest Motavia again, and Piata is in the southeast.
  - Town names are consistent across Teleport destinations, map titles, item
    descriptions, and NPC dialogue.

2. "DEXTRTY" RENAMED TO "ACCURCY"
---------------------------------
* Renamed the `DEXTRTY` stat to `ACCURCY` (and `DEX` to `ACC`) across status
  and equipment screens to accurately reflect its actual combat role—governing
  hit and miss rates rather than dexterity or turn order.

3. REDUCED FLASHING & CLEANER HIT FEEDBACK
------------------------------------------
* Removed full-screen red flashes when taking damage in combat.
* Character and enemy sprites now blink only once upon taking a hit, making
  battles much easier on the eyes.

4. FASTER BATTLE INTRO ANIMATION
--------------------------------
* Sped up the encounter transition animation so battles start much more
  snappily.

5. CENTERED CAMERA & PRESERVED PARTY CHAIN
------------------------------------------
* Centered the field camera directly on the party leader while walking instead
  of lagging behind.
* Exiting a battle now restores the party's walking formation trail instead of
  stacking all four characters onto the same tile.

6. MIXED-CASE KEYBOARD & CHARACTER RENAMING
-------------------------------------------
* Upgraded the name entry keyboard to support both uppercase and lowercase
  letters (`A-Z` / `a-z`) with quick case toggling (`Aa` or `A` button) and
  `B`-button backspace. All default character names now use proper
  capitalization (e.g., `Rolf`, `Nei`).
* Added a `NAMES` submenu inside `STATE`, allowing you to rename any party
  member at any point during the game.

7. COLOR-CODED USABLE EQUIPMENT
-------------------------------
* Equipment pieces that can be used as reusable items in combat (casting
  techniques or effects for free) are now highlighted with yellow text in menus.

8. COMPLETE DESCRIPTIONS FOR ALL TECHNIQUES & ITEMS
---------------------------------------------------
* Added single-line descriptions for all 60 Techniques in both field and battle
  menus, showing TP cost, target scope, element/effect, and approximate power.
* Added descriptions for all 127 Items across field menus, shops, equipment
  screens, and battle, clearly stating stat bonuses and special combat effects.

9. REWORKED SUPPORT & DEBUFF TECHNIQUES
---------------------------------------
* Improved underperforming status techniques and battle feedback:
  - `GELUN`: Reduces an enemy's current Attack by 25%, making it effective
    against strong late-game foes and bosses.
  - `SEALS`: Targets all enemies at once and reports whether techniques were
    sealed.
  - `DEBAN` & `SHINB`: Added consistent status messages in combat.

10. PARTY ORDER AGGRO MECHANIC
------------------------------
* Party formation (`STATE -> ORDER`) now directly determines enemy targeting
  weights: characters placed at the front are targeted much more frequently by
  single-target enemy attacks, while characters in the back are targeted far
  less often (with exact target odds displayed on screen).

11. FAST WALK (2X MOVEMENT SPEED)
---------------------------------
* Integrated 2x walking speed across overworlds, towns, and dungeons for brisk,
  modernized exploration without altering encounter rates.

12. INDIVIDUAL ENEMY TARGETING
------------------------------
* Overhauled the battle targeting system: single-target physical attacks,
  techniques, and items can now target any specific individual enemy on screen
  rather than only an entire monster group.

13. PHANTASY STAR IV-STYLE BATTLE MACROS
----------------------------------------
* Added a `MACRO` menu inside `STATE` allowing you to program custom battle
  macros for the entire party (Fight, specific Technique, specific Item, or
  Defense), inspired by Phantasy Star IV.
* Trigger your preset party strategy instantly in combat by pressing the `A`
  button from the main battle menu, keeping active skill/item icons visible
  across rounds as long as TP and supplies last.

14. INTERACTIVE AUTOMAP WITH FOG OF WAR
---------------------------------------
* Added a full-screen `MAP` feature to the main menu covering all 101 locations:
  - Starts covered in Fog of War and fills in organically as you explore on
    foot or by Jet Scooter.
  - Smooth directional scrolling (`Start` for fast scroll) and multi-floor
    dungeon browsing (`A` / `C` buttons), complete with unified floors for
    Roron Junkyard.
  - Displays entrances, directional stairs, opened/unopened treasure chests,
    bridges, seamless Motavia ocean wrap-around, party markers, and a unique
    mini-scooter icon showing where your unlocked Jet Scooter is parked.
