# BetterCharacterStats for Turtle WoW (Client-Mods Fork)

Displays expanded character statistics not shown in the default Vanilla 1.12 UI, tailored for Turtle WoW and serving as the shared stat and item-scanning engine for **BetterCharacterPanel** and **VanillaRatingBuster**.

Fork of [pepopo978/BetterCharacterStats](https://github.com/pepopo978/BetterCharacterStats) (base version **1.15.3**).

## Required and Optional Client Mods

| Client Mod | Needed? | Used For |
|---|---|---|
| **ClassicAPI** | Optional | `C_Item.RequestLoadItemDataByID` and `ITEM_DATA_LOAD_RESULT` to warm uncached weapons so weapon skill and crit cap do not fall back to Unarmed |
| **Nampower** | Optional | `UNIT_INVENTORY_CHANGED_GUID` (player-filtered) to avoid 40-man raid `UNIT_INVENTORY_CHANGED` event floods in both `BetterCharacterStats` and `BCSItemScan` |

All core stat scanning, hidden enchant-stat lookup (`EnchantStats`), and `BCSItemScan` item tooltip parsing work on stock 1.12 without any client mod.

## Features

- **Base Stats:** Strength, Agility, Stamina, Intellect, Spirit, Armor.
- **Melee & Melee vs Boss:** Weapon skill (MH/OH), damage, attack speed, attack power, hit rating (including weapon-skill hit bonus), crit, haste, armor penetration, glance/dodge/crit cap vs level 63 boss.
- **Ranged Combat:** Weapon skill, damage, speed, attack power, ranged hit, ranged crit (including hidden enchants such as Facetted Crystal Scope), haste.
- **Spell Combat & Spell Schools:** Spell power, healing power, spell hit, spell crit (with class-specific breakdowns), spell haste, spell penetration, MP5, regen while casting (including Innervate), and per-school spell power (Arcane, Fire, Frost, Holy, Nature, Shadow).
- **Defenses & Defenses vs Boss:** Armor, defense skill, dodge, parry, block, block value, and boss-adjusted total avoidance.
- **Shared Engine (`BCSItemScan` + Public API):**
  - Stateless tooltip scanner `BCSItemScan:ScanTooltip(tooltip, opts)` (never mutates equipped `bonuses` or `bonuses_details`).
  - Per-slot equipped cache `BCSItemScan:GetEquippedSlotStats(slotName, ignoreEnchants)` and `BCSItemScan.active_sets` piece counts for zero-duplication consumption by **VanillaRatingBuster**.
  - Live level-63 boss cap status `BCS:GetStatCapStatus()` (Melee Hit, Ranged Hit, Spell Hit, Defense).
  - Lightweight callback bus `BCS:RegisterCallback(eventName, fn)` (`"GEAR_UPDATED"`, `"STATS_UPDATED"`, `"ITEMSCAN_UPDATED"`) for synchronized single-pass updates across **BetterCharacterPanel** and **VanillaRatingBuster**.

## What Was Added & Improved vs Upstream (1.15.3)

| Area | Upstream (1.15.3) | This Fork |
|---|---|---|
| Hidden enchant stats (Facetted Crystal Scope, enchant `450`) | Missed because no tooltip line is added | Tracked via `BCS.EnchantStats` keyed by permanent enchant ID (`+2%` ranged crit on slot 18); exposed to VanillaRatingBuster |
| Gear & set-bonus caching (`ItemCache`) | Cached set items permanently by `itemLink` (causing stale or missing set bonuses) and overwrote duplicate set-bonus lines | Only non-set items are cached by `itemLink`; set bonuses accumulate cleanly and all 6 school-specific spell power set bonuses are scanned |
| `GetCritChance()` spellbook scan | Double-offset `SPELLS_PER_PAGE * (currentPage - 1)` skipped spells past page 1 | Fixed to `spell + offset` |
| Aura & debuff scanning | 0-based `UnitBuff` mismatch, only 7 debuff slots scanned, stale `AuraCache` read on `PLAYER_AURAS_CHANGED` / `CHAT_MSG_ADDON`, Innervate `castingFromAura` ignored, dual haste `value2` ignored | Uses `GetPlayerBuffTexture`/`GetPlayerBuffApplications`, scans all 16 debuff slots, refreshes `AuraCache` before Tree of Life checks, applies Innervate casting regen and dual spell haste properly |
| Boss Avoidance, Block Value & Tooltips | `SetTotalAvoidance` ignored `leveldiff` in `missChance`; `SetBossCritCap` missing tooltip; Warlock Fire crit hidden when `spell3 == spell1`; `GetBlockValue` missed capitalized `"Block Value"`; `OnShow` cancelled debounce without updating | All fixed; offhand weapon oil scan (`slot 17`) and `Block Value` gear scan integrated into `ScanAllGear()` |
| `BCSItemScan` & Cross-Addon Synergy | Mutated `bonuses_details` on `ScanItem`; no per-slot cache or callbacks | Stateless `ScanTooltip()`, per-slot equipped cache (with/without green enchants), `GetStatCapStatus()`, `RegisterCallback()`, and Nampower `UNIT_INVENTORY_CHANGED_GUID` raid-flood filtering |
| Uncached weapons & weapon skill | Fell back to Unarmed until hovered | Requests uncached weapons via ClassicAPI `C_Item.RequestLoadItemDataByID` and rescans on `ITEM_DATA_LOAD_RESULT` |

## Credits

Original addon by Moh, Bennylava, Lexie, Spit, Pepopo, and MarcelineVQ. `BCSItemScan` parsing engine ported from BonusScanner by Crowley.
