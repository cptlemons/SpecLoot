# Changelog

## [12.1.7-01]

### Patch 12.1.7 Compatibility
- **TOC Update**: Updated interface version to `120107` for World of Warcraft Patch 12.1.7.

## [12.1.5-01]

### Patch 12.1.5 Support & The Unbinding of Kith'ix
- **Patch 12.1.5 Compatibility**: Updated TOC interface version to `120105`.
- **New Single-Boss Raid Support**: Added *The Unbinding of Kith'ix* (`UOK`) raid instance (journalInstanceId `1324`, instanceId `2669`) and its encounter *Kith'ix* (encounter ID `3513`).
- **Raid Track & Rank 3 Scaling**: Added explicit encounter rank scaling (`rank = 3`) to support Kith'ix 3/6 upgrade track loot across all difficulties:
  - Raid Finder: 3/6 Veteran (item level 285, bonus ID 12827)
  - Normal: 3/6 Champion (item level 298, bonus ID 12835)
  - Heroic: 3/6 Hero (item level 311, bonus ID 12843)
  - Mythic: 3/6 Myth (item level 324, bonus ID 12851)
- **Role Trinket Class & Spec Metadata**: Added item metadata in `Data.lua` for the three Kith'ix role trinkets:
  - *Lightbearer's Shield Fragment* (Tank, item `280617`): Blood DK, Prot Paladin, Prot Warrior, Guardian Druid, Brewmaster Monk, Vengeance DH.
  - *Sigil of the Impending Eclipse* (Healer, item `280835`): Holy/Disc Priest, Holy Paladin, Resto Druid, Resto Shaman, Mistweaver Monk, Pres Evoker.
  - *Twisted Horror's Tendril* (DPS, item `281215`): All damage specializations across all 13 classes.
- **Scraper & Manifest Updates**:
  - Registered *The Unbinding of Kith'ix* in `tools/fetchloot/manifest.json`.
  - Incremented `SCRAPE_VERSION` to `15` to automatically invalidate stale caches and trigger an in-game Encounter Journal re-scrape on login.

## [12.1.0-05]

### Bonus Rolls & Scraper Safeguards
- **Ula'tek Omni-Token Filtering**: Excluded the *Slumbering Coil Curio* (omni-token, item 270909) from Bonus Rolls mode, aligning with in-game mechanics where curios are direct boss drops and cannot be obtained from bonus rolls. The curio remains visible and tracked in Normal Loot mode.
- **Heroic Raid Bonus Roll Scaling**: Fixed Heroic raid bonus rolls to consistently display and attribute rewards at **1/6 Myth** (item level 318, bonus ID 12849), rather than scaling across boss ranks.
- **Class Armor Proficiencies & Scraper Safeguards**:
  - Implemented `addonTable.IsItemValidForClass` enforcing primary armor proficiencies (Plate, Mail, Leather, Cloth) across all 13 playable classes.
  - Added render-time guards in `DoesItemDropForSpec` to ensure off-armor items (e.g. cloth/leather/mail on a plate wearer) can never render in class loot columns.
  - Hardened the Encounter Journal scraper with filter verification (`EJ_GetLootFilter`) and leak detection to prevent asynchronous journal updates from attributing full boss loot tables to the player's class.
  - Added automatic SavedVariables cache sanitization on startup to detect and repair any existing cross-armor classification corruption.

## [12.1.1]

### Bug Fixes & UI Layering
- **Frame Strata & Custom UI Compatibility**: Set the main SpecLoot frame strata to `DIALOG` to ensure the window renders above custom HUD elements, player/target unit frames, WeakAuras, and cooldown managers (such as Ellesmere UI).
- **Output Popup Layering**: Configured `SpecLootOutputFrame` with an elevated frame level (`100`) so debug and probe output dialogs remain above the main SpecLoot window.

## [12.1.0 - Season 2]

### UI & Layout Modernization
- **Equipment Slot Headers**: Grouped loot by equipment slot (Head, Neck, Shoulder, Back, Chest, Wrist, Hands, Waist, Legs, Feet, Weapon, Off-hand, Ring, Trinket, Curio, Token) with horizontally aligned rows across all spec columns in both Normal Loot mode and Bonus Rolls mode.
- **Unified Mage & Warlock View**: In Normal Loot mode, pure caster DPS classes (Mage and Warlock) automatically collapse into a single unified wide panel with centered slot headers and all 3 spec icons displayed side-by-side at the bottom (`[Arcane] [Fire] [Frost] All Specializations (<total>)`). In Bonus Rolls mode, they remain 3 distinct columns for independent spec tracking.
- **Druid 4-Spec Overrun Fix**: Resized window width to 840px and implemented dynamic column width calculations (`201px` for 4 specs, `269px` for 3 specs), ensuring item frame text, hover highlights, and dividers never bleed into adjacent columns.

### Item Stats, Weapons & Cantrip Identifiers
- **Secondary Stats Tagging**: Displays secondary stat pairs in grey text next to item names, strictly prioritized in order: **Crit** > **Haste** > **Vers** > **Mast** (e.g. `Crit/Mast`, `Haste/Vers`, `Vers/Mast`, `Crit/Haste`).
- **Weapon Primary Stats**: Prepends primary stats (`Str`, `Agi`, `Int`) before secondary stats for weapons and off-hands (e.g. `Str/Agi Haste/Mast`, `Agi/Int Crit/Haste`, `Int Crit/Mast`, `Str Crit/Vers`).
- **Cantrip Effects**: Appends `Cantrip` to non-trinket armor and weapons with on-equip or on-use proc effects (e.g. `Str Haste Cantrip`, `Crit Cantrip`, `Mast Cantrip`). Trinkets remain clean without stat tags.

### Visual Highlighting & Track Banners
- **Spec-Exclusive Highlighting**: Highlights items that only drop for a single spec within that class (e.g. Guardian tank trinkets, Retribution 2H weapons, Holy shields) with a warm gold background tint, a left-edge accent bar, and a `★ Spec-Exclusive Item` tooltip note in both Normal and Bonus Rolls modes.
- **Upgrade Track Banners**: Added top banners across all columns in both modes:
  - **Normal Mode**: Displays drop track levels (e.g. `"Loot drops at 1/6 Myth"`, `"Loot drops at 3/6 Hero"`).
  - **Bonus Rolls Mode**: Displays reward track levels (e.g. `"Bonus rolls give 1/6 Myth loot"`).
- **Dynamic Spec Footer Counts**:
  - **Bonus Rolls Mode**: Shows remaining unobtained items in rotation (`SpecName (<remaining>)`), updating in real time when marking items.
  - **Normal Mode**: Shows total items in that spec's loot table (`SpecName (<total>)`).

### Season 2 Loot & Encounters
- Updated for World of Warcraft Patch 12.1.0 and Season 2.
- Replaced Season 1 dungeons and raids with the complete Season 2 rotation, encounters, and item manifests.
- Added accurate upgrade tracks and per-boss difficulty scaling for Season 2 raids and Mythic+ keystones.
- Supported tier tokens and omni-tokens (such as *Slumbering Coil Curio* and *Venomcured Remnant*).
- Filtered out non-equipment bonus loot, including cosmetic weapons/armor (e.g. *Dawnblade's Glaives*), patterns, mounts, pets, and fluff curios.

### Bonus Rolls & Great Vault Tracking
- Added **Bonus Rolls Mode** with a dedicated header checkbox toggle.
- Displays Great Vault / Bonus Roll upgrade tracks and scaled item levels (e.g. M+ 10 displays `1/6 Myth`, Heroic Raid displays `1/6 Myth` .. `4/6 Myth`, Mythic Raid displays `6/6 Myth` / `9/6 Myth`).
- Right-click any item in Bonus Rolls mode to mark it as received / obtained, applying a strikethrough line and desaturating the icon to indicate it is removed from the active bonus roll pool.
- Marking items is scoped per-spec, allowing shared items to be marked in one spec while remaining in rotation for others.
- Bonus roll progress is stored per-character (`SpecLootCharDB`) and persists throughout the season across UI reloads and updates.
- Added `/sl clear` and `/sl reset` commands to reset all marked bonus rolls for the logged-in character.

### Misc UI Tweaks
- Miscellaneous UI tweaks, dropdown alignment, text centering, spacing buffers, and layout adjustments.
