# Ambitious & Reactive AI (Crusader Kings III)

> **Make CK3 AI rulers, allies, vassals, and unlanded courtiers think and act strategically — with ZERO cheats, ZERO `.gui` overwrites, and ZERO vanilla unit-file overwrites.**

[![CK3 Version](https://img.shields.io/badge/CK3-1.21.*%20(Florin)-gold)](https://www.paradoxinteractive.com/games/crusader-kings-iii)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## Why This Mod Exists

In vanilla Crusader Kings III, the AI often feels passive and exploitable:
- Rulers casually marry away younger sons and genius kinsmen matrilineally.
- Neighbors never recruit Men-at-Arms that counter your dominant regiments (e.g., never building Pikemen when you spam Heavy Cavalry).
- Weaker neighbors wait to be eaten one by one instead of uniting against a Napoleonic/Nobunaga-style hegemon.
- Allies march across the continent to die unconditionally even when their own homeland is burning.
- Capable unlanded courtiers sit around like disposable tools instead of striving upward.

**Ambitious & Reactive AI (ARAI)** fixes these behaviors purely through **native CK3 scripts** — no free AI gold, no free AI troops, no fake stat buffs, and **100% toggleable via 9 Game Rules**.

---

## Core Features (`v1.4.0`)

### 1. Dynastic Ambition & Bloodline Guarding
- AI rulers actively protect male dynasty members (not just 1st–3rd heirs), congenital-trait kinsmen, and talented courtiers from casual matrilineal poaching.
- Prestigious & ambitious houses resist marrying their daughters patrilineally to lower-tier or unlanded suitors.
- **Rival Great Houses & Grudge Memory**: Neighboring top-splendor kings/emperors compete rather than casually allying, and wronged dynasties remember rivals and disputed claims.

### 2. Reactive Counter-Recruiting Men-at-Arms AI
- AI rulers dynamically scan **war enemies, rivals, and threatening neighbors** (`number_maa_regiments_of_base_type`) and boost counter-regiment weights:
  - Heavy / Light Cavalry threats → **Pikemen & Crossbowmen**
  - Heavy Infantry threats → **Crossbowmen & Archers**
  - Archer threats → **Light Cavalry**
  - Pikemen threats → **Heavy Infantry**
- Uses universal `base_type` checks (zero overwrite of `00_maa_types.txt`), so **third-party unit packs work automatically**.

### 3. Active Anti-Hegemon Coalitions (Encirclement / 包圍網)
- Applies **equally to AI AND player hegemons**: when any non-allied Kingdom+/25+ realm-size power exceeds a neighbor's strength by `1.8x`, threatened neighbors proactively forge defensive alliances (`create_alliance`) to contain expansion (10-year cooldown, max 2 allies cap to avoid permanent map-wide hugboxes).
- Also grants a `+40` marriage-alliance bonus for neighbors facing a common oversized threat.

### 4. AI Eugenics & Smart Heir Education
- AI rulers actively value good congenital traits (Genius/Intelligent/Quick, Herculean/Robust/Hale, Beautiful/Pretty/Comely) and avoid negative genetic traits in marriage.
- Unassigned primary heirs (age 6–14) are automatically matched with the court's highest-skill guardian (or the ruler if skilled).

### 5. Realistic Ally Self-Preservation
- AI allies pulled into secondary offensive wars will withdraw to defend themselves if their **own homeland comes under defensive attack** or they fall into severe bankruptcy (`< -200g`, unless bound by strong honor traits like Brave/Just/Honest).

### 6. Dynasty Survival (Anti-Partition)
- Smart/ambitious monastic-faith AI rulers with 3+ healthy adult sons encourage compliant spare sons to take vows, helping great dynasties survive across generations.

### 7. Post-Battle Vassal Politics & Opportunism
- Suffering a major defeat or army wipe triggers **Humiliating Battlefield Defeat** (`-15` direct vassal opinion, `+25%` short reign penalty for 2 years), emboldening factions; decisive victories reinforce authority (`+8` direct vassal opinion).
- Financially healthy AI pounces on weakened neighbors (at war, child rulers, bankrupt) and recruits elite wandering commanders (paying real gold), while indebted or multi-front AI becomes cautious.

### 8. Unlanded Ambition & Meritocracy
- **Valued talent climbs**: Respected unlanded councillors and knights (`skill 15+` or `prowess 16+`) steadily build prestige and gain *Rising Pillar of the Realm*.
- **Unappreciated talent leaves**: Elite unlanded courtiers (`skill 17+` or `prowess 18+`) left idle without a council seat or knighthood will depart for wealthier patrons (applies to both player and AI courts!).
- **Restless claimants**: Disgruntled unlanded claimants flee to rival neighboring courts.
- **Ambitious Landless Adventurers**: Strong, ambitious adventurers push to conquer land and found new houses.

### 9. Smart Economy, Stationing & Intrigue Tuning (`NAI` Defines)
- Concentrates building spend on top-scoring buildings (`BUILDING_MIN_SCORE_COMPARED_TO_BEST = 0.90`).
- Stations Men-at-Arms in provinces with highest **Damage & Toughness** bonuses.
- Healthier war-chest saving (`0.70`), decisive mercenary hiring (`1.35`), wider spouse search, and more active strategic murder plotting (`MURDER_BASE_CHANCE = 16`).

---

## Recommended Companion Mod & Load Order

We **strongly recommend** playing **Ambitious & Reactive AI** alongside:
- **[More Interactive Vassals (MIV)](https://steamcommunity.com/sharedfiles/filedetails/?id=2712590542)** — MIV lets vassals join wars, stay neutral, or switch sides; ARAI makes rulers, allies, dynasties, and unlanded courtiers think strategically. Together, every major war becomes a true medieval political drama.

**Required Load Order (if using MIV):**
1. `More Interactive Vassals`
2. **`Ambitious & Reactive AI`** *(place BELOW MIV so ARAI's reactive counter-recruiting MaA weights take priority cleanly)*

---

## Compatibility & Localization

- **Zero `.gui` overwrites**: 100% compatible with UI mods.
- **Zero `00_maa_types.txt` overwrites**: Compatible with unit packs & most overhauls.
- **Languages**: English & Traditional Chinese (`繁體中文`, compatible with `[1.21.1]繁體中文 Traditional Chinese`).
- **CK3 Version**: Built and verified on **`1.21.1.1 (Florin)`**.

---

## Feedback & Contributing

This is an open, community-driven project! Please open an **Issue** or **Discussion** on GitHub (or comment on Steam Workshop) with:
- Balance suggestions (too harsh / too subtle?)
- New strategic AI ideas
- Compatibility reports with other major mods
