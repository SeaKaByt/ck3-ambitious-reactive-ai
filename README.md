# Ambitious & Reactive AI (Crusader Kings III)

> **Make CK3 AI rulers, allies, vassals, and unlanded courtiers think and act strategically — with ZERO cheats, ZERO `.gui` overwrites, and 11 independent Game Rules in their own dedicated tab.**

[![CK3 Version](https://img.shields.io/badge/CK3-1.21.*%20(Florin)-gold)](https://www.paradoxinteractive.com/games/crusader-kings-iii)
[![Version](https://img.shields.io/badge/Release-v1.6.4-brightgreen)](https://github.com/SeaKaByt/ck3-ambitious-reactive-ai)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## Why This Mod Exists

In vanilla Crusader Kings III, the AI often feels passive and exploitable:
- Rulers casually marry away younger sons and genius kinsmen matrilineally, or let unrelated foreign lowborns marry noble daughters for zero benefit.
- Neighbors never recruit Men-at-Arms that counter your dominant regiments (e.g., never building Pikemen when you spam Heavy Cavalry).
- AI war targeting ignores rich mines, high development, and CK3 `1.21` Trade Goods.
- Weaker neighbors wait to be eaten one by one instead of uniting against a hegemon.
- Allies march across the continent to die unconditionally even when their own homeland is burning.
- Capable unlanded courtiers sit around like disposable tools instead of striving upward.

**Ambitious & Reactive AI (ARAI)** fixes these behaviors purely through **native CK3 scripts** — no free AI gold, no free AI troops, no fake stat buffs, and **100% toggleable via a dedicated `Ambitious & Reactive AI` Game Rules tab**.

---

## Core Features (`v1.6.4`)

### 1. Dynastic Ambition, Realistic Marriage Politics & Proposal Quality Gate
- **Bloodline Guarding**: AI protects male dynasty members (not just 1st–3rd heirs), congenital-trait kinsmen, and talented courtiers from casual matrilineal poaching — with realistic exceptions for landed Countess/Duchess/Queen consort matches plus non-linear Title Rarity prestige draws (Duke +5, King +15, Emperor +30, Hegemon +40) when offering close family (or is 32+ / Humble / Content).
- **No Unrelated Foreign Lowborn Exploits**: Foreign rulers can no longer dump unrelated unlanded lowborns with zero alliance value onto noble daughters.
- **Dynastic Expansion, Rival Great Houses & Grudges**: Prestigious/ambitious houses resist marrying daughters patrilineally to lesser realms; neighboring top-splendor kings/emperors compete; wronged dynasties remember rivals and disputed claims.
- **AI-to-Player Proposal Quality Gate**: Drastically reduces absurd marriage spam sent to players (36-month rejection cooldown + AI only bothers proposing to players when offering an equal/higher-tier alliance, Tier 2–3 congenital traits, or favorable dynasty lineality).

### 2. Reactive Counter-Recruiting Men-at-Arms AI
- AI rulers dynamically scan **war enemies, rivals, and threatening neighbors** (`number_maa_regiments_of_base_type`) and boost counter-regiment weights without hurting Siege Weapon ratios:
  - Heavy / Light Cavalry threats → **Pikemen & Crossbowmen**
  - Heavy Infantry threats → **Crossbowmen & Archers**
  - Archer threats → **Light Cavalry**
  - Pikemen threats → **Heavy Infantry**
- Uses universal `base_type` checks (zero overwrite of `00_maa_types.txt`), so **third-party unit packs work automatically**.

### 3. Contested High-Value Prizes & CK3 `1.21` Trade-Good Resource Wars
- **Aggression Toward Prizes**: AI strongly prioritizes conquering realms holding special buildings/mines, high-development centers (`25+`/`40+`), fertile farmlands/floodplains, wealthy income (`15+/mo`), rare luxury Trade Goods (**Gold, Silver, Gems, Silk, Spices, Jade, Ivory, Jewelry**), or missing strategic military goods (**Iron & Horses**).
- **Homeland Protection**: Rulers holding prized mines, luxury Trade Goods, or wealthy hubs proactively seek defensive alliances (`+25`) and fight with heightened resolve (`Defending the Crown Jewels`) when invaded.

### 4. Active Anti-Hegemon Coalitions (Encirclement / 包圍網)
- Applies **equally to AI AND player hegemons**: when any non-allied Kingdom+ / `25+` realm-size power exceeds a neighbor's strength by `1.8x`, threatened independent neighbors proactively forge defensive alliances (`create_alliance`, 10-year cooldown, max 2 allies cap).
- **5x Mongol-Scale Fear Threshold**: Tiny realms facing a `5x+` military monster won't suicidally join a coalition unless Brave, Ambitious, Stubborn, or Zealous.

### 5. AI Eugenics & Smart Heir Education
- AI actively values Genius/Herculean/Beautiful traits in marriage, avoids negative genetic traits, and automatically assigns high-skill guardians to unassigned primary heirs (age 6–14).

### 6. Realistic Ally Self-Preservation
- AI allies pulled into secondary offensive wars withdraw to defend themselves if their **own homeland comes under defensive attack** or they fall into **tier-scaled severe bankruptcy** (Count `-150g`, Duke `-300g`, King `-500g`, Emperor `-800g`, unless Brave/Just/Honest).

### 7. Dynasty Survival (Anti-Partition)
- Smart/ambitious Christian & Buddhist AI rulers with 3+ healthy adult sons encourage compliant spare sons to take vows so great dynasties survive across generations.

### 8. Post-Battle Vassal Politics & Opportunism
- Major defeats or army wipes trigger **Humiliating Battlefield Defeat** (`-15` direct vassal opinion, `+25%` short reign penalty for 2 years); decisive victories grant **Victorious Momentum** (`+8` direct vassal opinion).
- Healthy AI pounces on weakened neighbors and pays real gold (`50g`) to recruit elite wandering commanders; indebted/multi-front AI becomes cautious.

### 9. Unlanded Ambition & Meritocracy
- **Valued talent climbs**: Respected unlanded councillors and knights (`skill 15+` or `prowess 16+`) steadily gain prestige and *Rising Pillar of the Realm*.
- **Unappreciated talent leaves**: Elite unlanded courtiers (`skill 17+` or `prowess 18+`) left idle without a council seat, knighthood, court position, friendship, or `40+` opinion depart for wealthier patrons (applies to both player and AI courts!).
- **Restless claimants & ambitious adventurers**: Disgruntled claimants flee to rival courts; strong landless adventurers push to conquer land.

### 10. Optional Player QoL — Smart Auto-Assign Court Guardians
- Automatically matches unassigned children (age 6–15) in your court with the highest-skill available guardian for their education focus (**defaults to Non-Heir Children Only** so you keep control of your Primary Heir; toggleable to All or Off).

### 11. Smart Economy, Stationing & Intrigue Tuning (`NAI` Defines)
- Focuses building spend on top-scoring buildings (`0.90`), stations MaA in highest Damage/Toughness provinces, saves healthier war chests (`0.70`), hires mercenaries decisively (`1.35`), and plots more actively (`MURDER_BASE_CHANCE = 16`).

---

## Recommended Companion Mods & Load Order

**One-Click Recommended Collection (Steam Workshop):**
- **[Strategic & Immersive CK3 (1.21 Florin)](https://steamcommunity.com/sharedfiles/filedetails/?id=3855621142)** — Curated, verified modlist combining **More Interactive Vassals**, **Ambitious & Reactive AI**, and **Smart Building Conversion**.

1. **[More Interactive Vassals (MIV)](https://steamcommunity.com/sharedfiles/filedetails/?id=2712590542)** — MIV lets vassals join wars, stay neutral, or switch sides; ARAI makes rulers, allies, dynasties, and unlanded talents think strategically.
2. **[Smart Building Conversion](https://github.com/SeaKaByt/ck3-smart-building-conversion)** — Companion QoL mod that preserves building levels (`Old - 1` or `100%`) when using CK3's native Replace Building button.

**Required Load Order (if using MIV):**
1. `More Interactive Vassals`
2. **`Ambitious & Reactive AI`** *(place BELOW MIV so ARAI's reactive counter-recruiting weights take priority cleanly)*

---

## Compatibility & Localization

- **CK3 Version**: `1.21.* (Florin)` — zero `error.log` errors verified.
- **Zero `.gui`, `00_maa_types.txt`, or CB file overwrites**.
- **Languages**: English & Traditional Chinese (`繁體中文`).
