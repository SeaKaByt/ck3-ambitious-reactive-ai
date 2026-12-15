# Ambitious & Reactive AI (Crusader Kings III)

> **Make CK3 AI rulers, allies, vassals, and unlanded courtiers think and act strategically — built on CK3 `1.21 (Florin)` native engine systems, with ZERO cheats, ZERO `.gui` overwrites, and 13 independent Game Rules in their own dedicated tab.**

[![CK3 Version](https://img.shields.io/badge/CK3-1.21.*%20(Florin)-gold)](https://www.paradoxinteractive.com/games/crusader-kings-iii)
[![Version](https://img.shields.io/badge/Release-v1.0.0--rc1-brightgreen)](https://github.com/SeaKaByt/ck3-ambitious-reactive-ai)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> **For Contributors & AI Agents**: Read [AGENTS.md](AGENTS.md) (low-token quick-start & file map) and [DESIGN_PRINCIPLES.md](DESIGN_PRINCIPLES.md) before modifying or adding features.

---

## Why This Mod Exists

In vanilla Crusader Kings III, the AI often feels passive and exploitable:
- Rulers casually marry away younger sons and genius kinsmen matrilineally, or let unrelated foreign lowborns marry noble daughters for zero benefit.
- Neighbors never recruit Men-at-Arms that counter your dominant regiments (e.g., never building Pikemen when you spam Heavy Cavalry).
- Rapid conquerors face zero EU4-style Aggressive Expansion or organized defensive coalitions.
- AI war targeting ignores rich capital hubs, mines, and CK3 `1.21` Trade Goods.
- Allies march across the continent to die unconditionally even when their own homeland is burning.
- Capable unlanded courtiers sit around like disposable tools instead of striving upward.

**Ambitious & Reactive AI (ARAI)** fixes these behaviors purely through **native CK3 `1.21` scripts and engine mechanics** — no free AI gold, no free AI troops, no fake stat buffs, and **100% toggleable via a dedicated `Ambitious & Reactive AI` Game Rules tab**.

---

## Core Architecture (`v1.0.0-rc1`)

### Pillar 1: EU4-Style Aggressive Expansion (AE), Tension Story Cycle & Punitive Coalitions (包圍網)
- **Actual Conquered-Land AE (`on_war_won_attacker` via `list = target_titles`)**: Instead of penalizing you based on the defender's primary rank, AE inspects every county inside `target_titles` that actually changed hands:
  - **Each seized county**: `+6` base AE + **that county's own** prosperity (`+2` at `>= 40`, `+4` at `>= 60`) + special district (`+4`).
  - **CB Legitimacy**: `+8` for Conquest/Holy War vs `+0` for Claims/De Jure (single territorial war capped at `55` AE).
  - **Vassalization / Subjugation fallback**: Uses `target_titles` highest tier (`+6/+15/+24/+35`) when no direct counties flip.
  - **Non-territorial CBs** (Tributary, Humiliate, Artifact, and `arai_coalition_punitive_war`): Minimal `+3` AE (or `0` for punitive wars) and zero neighbor opinion shock.
- **Distance & Faith-Tiered Shock**: Direct Ring-1 neighbors sharing the defeated ruler's faith suffer double shock (`-24`), different-faith Ring-1 neighbors `-12`, and Ring-2 co-religionists two hops away suffer `-10` distant alarm.
- **Foreign-Only AE Penalties (`independent_ruler_opinion`)**: Visible AE tiers (**Aggressive Expansionist** `25–49` `-5`, **Infamous Conqueror** `50–84` `-15`, **Menace to the Realm** `85+` `-30`) penalize **foreign independent rulers only** — zero penalty to your own vassals or courtiers!
- **Uncapped, Tiered Defensive Confederations (`50+` Regional / `85+` Global)**:
  - **50–84 AE (Regional)**: Kingdom+ (`20+` realm) conquerors trigger an uncapped Ring-1 coalition (`Anti-<Realm> Coalition` / `反<國名>包圍網`) of weaker (`<= 80%` strength), non-Empire alarmed neighbors.
  - **85+ AE (Menace to the Realm)**: Expands to **Ring-2** neighbors and weaker Empires (`<= 75%` target strength) in an uncapped Global Coalition.
- **Offensive Coalition Tension Story Cycle, Ultimatum & Punitive War CB**:
  - Active coalitions with `>= 2` members track **Coalition Tension (`0–100`)** via a native Story Cycle (`story_arai_coalition_tension`), firing alerts & visible modifiers at **50%** (`arai_coalition_tension_rising`, `-5` foreign opinion) and **75%** (`arai_coalition_tension_critical`, `-10` foreign opinion, `-15` AI Boldness).
  - At **100% Tension**, the coalition leader issues a **Coalition Ultimatum** (`arai_coalition.0001`) demanding return of recent conquests or liberation of non-de-jure/disloyal border vassals (never stripping your capital duchy or core de-jure heartland) plus a 10-year **Containment Pact** (`-50%` AI War Chance, `-25` AI Boldness). Refusing triggers a multi-member **`arai_coalition_punitive_war`** CB!
- **Two-Way Player Interactions & Full Counterplay**: Players can **Join**, **Leave**, or **Form** an Anti-Hegemon Coalition via right-click diplomatic interactions. Truces, alliances, or `+25` opinion remove members; losing an offensive war cools `-25` AE; White Peace cools `-10`; yearly decay (`-5` base, `-2` Diplomacy `15+`, `-2` at peace) and 50% succession inheritance dissolve coalitions below `30` AE.

### Pillar 2: Stateful Multi-Year AI Grand Ambitions
- Up to **20 key Duke+ AI rulers** run a native Story Cycle (`story_arai_grand_ambition`) pursuing one multi-year strategic agenda toward a chosen target:
  - **Consolidator / Usurper** (`+20` Boldness, `+20%` War Chance): `+1.5` CB focus on chosen target (`-0.75` vs distractions), `+75` counter-MaA weight, `-40` marriage reluctance toward target.
  - **Dynastic Puppeteer** (`+20` Rationality, `+20` Greed, `-20` Honor): `+25` dynastic marriage steering toward target plus 180-day murder/hook/vassal-bribe operations.
  - **Coalition Architect** (`+30` Rationality, `+15` Boldness): 180-day diplomatic networking (`+15` mutual opinion with other neighbors of a hegemon), `+75` counter-MaA weight, `-40` marriage reluctance toward hegemon.
- **Spymaster Intel Leaks**: Players targeted by an AI's Grand Ambition can receive Spymaster warnings (`arai_ambition.0001`) to spend gold disrupting the network (`arai_ambition_disrupted`, pausing pulse actions for 3 years) or fortify border garrisons (`arai_fortified_against_ambition`).

### Pillar 3: Unlanded Ambition, Meritocracy & Adventurers
- **Valued talent climbs & petitions**: Respected unlanded councillors and knights (`skill 15+` or `prowess 16+`) steadily gain prestige and *Rising Pillar of the Realm*, or petition for patronage (`arai_unlanded.0001` → *Patronized Minister*).
- **Unappreciated talent leaves (safely)**: Elite single unlanded courtiers (`skill 17+` or `prowess 18+`) left idle with `< 40` opinion may depart (`20%`/yr) — **never** breaking marriages, wards, dynasties, or title heirs.
- **Exiled Claimants & Landless Adventurers**: Disgruntled claimants bargain with rival courts (`arai_unlanded.0010`), and strong landless adventurers (`has_ep3_dlc_trigger`, `is_landless_adventurer = yes`) strive to conquer land (`arai_adventurer_warlord_drive`) or accept proxy funding (`arai_unlanded.0020` → *Sponsored Free Company*).

### MIV Vassal Loyalty Soft-Integration (Zero-Error Dynamic Bridge)
- Automatically detects *More Interactive Vassals* via `has_global_variable = miv_is_loaded` (with clean vanilla fallback when MIV is absent — zero `error.log` spam).
- **Paper-Tiger Detection**: Realms with defiant or faction-aligned powerful vassals receive `arai_miv_fractured_vassals` (`-35%` War Chance, `-20` Boldness), forcing defensive stabilization and 75-gold vassal appeasement.
- **Opportunistic Neighbors & Fifth-Column Backing**: Neighbors gain `arai_miv_smells_blood` (`+25` Boldness, `+25%` War Chance) or `arai_miv_smells_blood_major` (`+40` Boldness, `+40%` War Chance) and can secretly fund rebellious vassals (`arai_fifth_column_backing`: `+0.3` Monthly Prestige, `+25` Boldness, `-15` Liege Opinion), detectable by the liege's Spymaster.

### On-Demand Player Inspection & Transparent Tooltips
- **Zero-GUI-Overwrite Inspectability**:
  - **Native Story Cycle Tension Bar**: Tracks Coalition Tension (`0–100%`) directly in the native Story Cycle UI.
  - **Strategic Intelligence Decision** (`decisions/arai_status_decisions.txt`): Zero-cost player decision to inspect your exact AE, Coalition Tension, active Coalition threats, and Paper-Tiger status anytime.
  - **Right-Click Foreign Intelligence Brief** (`character_interactions/arai_status_interactions.txt`): Right-click any ruler to inspect their exact AE, Tension, Grand Ambition target/agenda, or internal vassal stability.
- **Transparent Modifier Tooltips**: Every behavioral modifier (`_desc`) in both English and Traditional Chinese explicitly displays its exact hidden `ai_*` weights (`ai_boldness`, `ai_war_chance`, `ai_rationality`, `ai_honor`, `ai_greed`) and scripted mechanical behavior.

### Core Strategic AI & QoL Systems
- **Dynastic Ambition & Player Marriage Quality Gate**: Bloodline guarding for male kinsmen/traits, non-linear Title Rarity prestige draws, block on unrelated foreign lowborn poaching, and a 36-month anti-spam quality gate for AI-to-player proposals.
- **Reactive Counter-Recruiting Men-at-Arms AI**: Scans war enemies, rivals, and threatening non-allied neighbors (`>= 40%` strength) via universal `base_type` checks (zero `00_maa_types.txt` overwrite; third-party unit packs work automatically).
- **Contested High-Value Prizes & CK3 `1.21` Trade-Good Wars**: `O(1)` capital-core valuation for `prosperity_level`, `has_special_district`, farmlands/floodplains, and rare Trade Goods (**Gold, Silver, Gems, Silk, Spices, Jade, Ivory, Jewelry, Iron, Horses**), plus *Defending the Crown Jewels* (`+20` Boldness, `+25` Rationality).
- **AI Eugenics, Guardian Scoring & Player Auto-Guardians**: `(Primary Stat × 2) + Learning + Intellect traits + Same Faith/Culture + Mentor traits`. Optional player QoL defaults to **Non-Heir Children Only**.
- **Realistic Ally Self-Preservation, Dynasty Survival & Post-Battle Politics**: Allies withdraw from secondary offensive wars (at `-150` Prestige & `-30` opinion cost) when their homeland is attacked or they fall into severe bankruptcy; Partition-faith AI uses `take_vows_available_trigger = yes` cleanly; era-scaled battlefield defeats (`35%` realm strength, floor `800`) shake vassal loyalty.
- **Balanced Economy & Intrigue (`NAI` Defines)**: `PERCENTAGE_INTO_WAR_CHEST = 0.55`, smart MaA stationing, decisive mercenary hiring (`1.35`), and active intrigue (`MURDER_BASE_CHANCE = 16`).

---

## 13 Modular Game Rules (Dedicated `Ambitious & Reactive AI` Tab)

1. **ARAI: Dynastic Ambition & Bloodline Guarding** (`Normal` / `Strict` / `Disabled`)
2. **ARAI: Reactive Counter-Recruiting AI** (`Enabled` / `Disabled`)
3. **ARAI: EU4-Style AE & Anti-Hegemon Coalitions** (`Enabled` / `Disabled`)
4. **ARAI: Offensive Coalition Tension & Punitive Wars** (`Enabled` / `Disabled`)
5. **ARAI: MIV Vassal Loyalty Soft-Integration** (`Enabled` / `Disabled`)
6. **ARAI: Stateful Multi-Year AI Grand Ambitions** (`Enabled` / `Disabled`)
7. **ARAI: AI Eugenics & Smart Heir Education** (`Enabled` / `Disabled`)
8. **ARAI: Opportunism & War Economy** (`Enabled` / `Disabled`)
9. **ARAI: Realistic Ally Self-Preservation** (`Enabled` / `Disabled`)
10. **ARAI: Post-Battle Vassal Politics** (`Enabled` / `Disabled`)
11. **ARAI: Unlanded Ambition & Meritocracy** (`Enabled` / `Disabled`)
12. **ARAI: Auto-Assign Player Court Guardians** (`Non-Heir Children Only` / `All Court Children` / `Disabled`)
13. **ARAI: Contested High-Value Prizes** (`Enabled` / `Disabled`)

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
