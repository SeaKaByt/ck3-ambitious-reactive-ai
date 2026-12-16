# Realpolitik AI (Crusader Kings III)

> **Coalitions, Geopolitical Rivalries, Grand Ambitions & Living Courts — make CK3 AI rulers, allies, vassals, unlanded talents, and EP3 adventurers think and act strategically, built on CK3 `1.21 (Florin)` native engine systems with ZERO cheats, ZERO `.gui` overwrites, and 13 independent Game Rules in a dedicated tab.**

[![CK3 Version](https://img.shields.io/badge/CK3-1.21.*%20(Florin)-gold)](https://www.paradoxinteractive.com/games/crusader-kings-iii)
[![Version](https://img.shields.io/badge/Release-v1.0.0-brightgreen)](https://steamcommunity.com/sharedfiles/filedetails/?id=3855532713)
[![Steam Workshop](https://img.shields.io/badge/Steam%20Workshop-3855532713-blue)](https://steamcommunity.com/sharedfiles/filedetails/?id=3855532713)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> **Steam Workshop**: **[Realpolitik AI (ID: 3855532713)](https://steamcommunity.com/sharedfiles/filedetails/?id=3855532713)** | **Collection**: **[Strategic & Immersive CK3 (1.21 Florin)](https://steamcommunity.com/sharedfiles/filedetails/?id=3855621142)**
> **For Contributors**: Read [AGENTS.md](AGENTS.md) and [DESIGN_PRINCIPLES.md](DESIGN_PRINCIPLES.md) before modifying or adding scripts.

---

## Why Realpolitik AI Exists

In vanilla Crusader Kings III, the AI often feels passive and exploitable:
- Rulers casually marry away younger sons and genius kinsmen matrilineally, or let unrelated foreign lowborns marry noble daughters for zero benefit.
- Neighbors never recruit Men-at-Arms that counter your dominant regiments (e.g., never building Pikemen when you spam Heavy Cavalry).
- Rapid conquerors face zero EU4-style Aggressive Expansion or organized defensive coalitions.
- AI war targeting ignores rich capital hubs, mines, and CK3 `1.21` Trade Goods.
- Allies march across the continent to die unconditionally even when their own homeland is burning.
- Capable unlanded courtiers sit around passively instead of striving upward.

**Realpolitik AI** fixes these behaviors purely through **native CK3 `1.21` scripts and engine mechanics** — no free AI gold, no free AI troops, no fake stat buffs, and **100% toggleable via a dedicated `Realpolitik AI` Game Rules tab**.

---

## Shipped Systems & How They Work

### 1. EU4-Style Aggressive Expansion (AE), Native Situation Coalitions & Punitive Wars (包圍網)
- **Actual Conquered-Land AE (`on_war_won_attacker` via `list = target_titles`)**: Instead of penalizing you based on the defender's primary rank, AE inspects every county inside `target_titles` that actually changed hands:
  - **Each seized county**: `+6` base AE + **that county's own** prosperity (`+2` at `>= 40`, `+4` at `>= 60`) + special district (`+4`).
  - **CB Legitimacy**: `+8` for Conquest/Holy War vs `+0` for Claims/De Jure (single territorial war capped at `55` AE).
  - **Vassalization / Subjugation fallback**: Uses `target_titles` highest tier (`+6/+15/+24/+35`) when no direct counties flip.
  - **Non-territorial CBs** (Tributary, Humiliate, Artifact, and `arai_coalition_punitive_war`): Minimal `+3` AE (or `0` for punitive wars) and zero neighbor opinion shock.
- **Distance & Faith-Tiered Shock**: Direct Ring-1 neighbors sharing the defeated ruler's faith suffer double shock (`-24`), different-faith Ring-1 neighbors `-12`, and Ring-2 co-religionists two hops away suffer `-10` distant alarm.
- **Foreign-Only AE Penalties (`independent_ruler_opinion`)**: Visible AE tiers (**Aggressive Expansionist** `25–49` `-5`, **Infamous Conqueror** `50–84` `-15`, **Menace to the Realm** `85+` `-30`) penalize **foreign independent rulers only** — zero penalty to your own vassals or courtiers.
- **Native CK3 `1.21` Coalition Situation (`arai_coalition_crisis`)**:
  - **50–84 AE (Regional)** / **85+ AE (Global)**: Spawns the native **`arai_coalition_crisis` Situation** (`window_situation` HUD) with an automatic Red (Hegemon) / Gold (Hegemon Allies) / Blue (Coalition Members) map mode, 3-stage per-group phase `modifier_sets`, and a single-source `0/100` Escalation Catalyst bar.
- **Offensive Coalition Tension Story Cycle, Ultimatum & Punitive War CB**:
  - Active coalitions with `>= 2` members track **Coalition Tension (`0–100`)** via a native Story Cycle (`story_arai_coalition_tension`), firing alerts and visible modifiers at **50%** (`arai_coalition_tension_rising`, `-5` foreign opinion) and **75%** (`arai_coalition_tension_critical`, `-10` foreign opinion, `-15` AI Boldness).
  - At **100% Tension**, the coalition leader issues a **Coalition Ultimatum** (`arai_coalition.0001`) demanding return of recent conquests or liberation of non-de-jure/disloyal border vassals (never stripping your capital duchy or core de-jure heartland) plus a 10-year **Containment Pact** (`-50%` AI War Chance, `-25` AI Boldness). Refusing triggers a multi-member **`arai_coalition_punitive_war`** CB.
- **Two-Way Player Interactions & Full Counterplay**: Players can **Join**, **Leave**, or **Form** an Anti-Hegemon Coalition via right-click diplomatic interactions. Truces, alliances, or `+25` opinion remove members; losing an offensive war cools `-25` AE; White Peace cools `-10`; yearly decay (`-5` base, `-2` Diplomacy `15+`, `-2` at peace) and 50% succession inheritance dissolve coalitions below `30` AE.

### 2. Geopolitical Rivalries, Uneasy Alliances & Balance-of-Power Mindsets
- **Organic Realm-Anchored Rivalries (`arai_geopolitical_rival_stance`)**: Comparable independent realms (`Kingdom+` or `10+` county Duchies) with a real geopolitical spark (overlapping de jure claims, active war, personal rivalry/hostility, or Grand Ambitions) lock into a reciprocal **Geopolitical Rivalry** (`+1.25` CB priority, `+60` counter-MaA weight, `-50` marriage reluctance).
- **Uneasy Marriage Alliances (`arai_fragile_marriage_alliance`)**: Geopolitical rivals bound by a marriage alliance enter an uneasy truce (`-40` opinion, `-35` marriage reluctance) that **auto-escalates** back into full Geopolitical Rivalry if the alliance breaks.
- **3 Positive Balance-of-Power Mindsets**: Vulnerable or threatened rulers actively seek protective marriages (`arai_seeking_defensive_ally`), regional powers patronize weaker neighbors to contain threats (`arai_balance_of_power_patron`), and coalition partners bond over shared foes (`arai_common_foe_entente`).
- **4 Natural Exit Conditions**: Rivalries dissolve organically through **Power Eclipse** (`< 35%` strength or vassalization), **Common Greater Threat** (both rivals joining the same anti-hegemon Coalition Situation reconcile for 10 years under `arai_rivalry_common_foe_pact`), **Border & Claim Resolution** (15 years with no border or de jure overlap), or **Generational Détente** (25 continuous years of peace).

### 3. Stateful Multi-Year AI Grand Ambitions
- Up to **20 key Duke+ AI rulers** run a native Story Cycle (`story_arai_grand_ambition`) pursuing one multi-year strategic agenda toward a chosen target:
  - **Consolidator / Usurper** (`+20` Boldness, `+20%` War Chance): `+1.5` CB focus on chosen target (`-0.75` vs distractions), `+75` counter-MaA weight, `-40` marriage reluctance toward target.
  - **Dynastic Puppeteer** (`+20` Rationality, `+20` Greed, `-20` Honor): `+25` dynastic marriage steering toward target plus 180-day murder/hook/vassal-bribe operations.
  - **Coalition Architect** (`+30` Rationality, `+15` Boldness): 180-day diplomatic networking (`+15` mutual opinion with other neighbors of a hegemon), `+75` counter-MaA weight, `-40` marriage reluctance toward hegemon.
- **Spymaster Intel Leaks**: Players targeted by an AI's Grand Ambition can receive Spymaster warnings (`arai_ambition.0001`) to spend gold disrupting the network (`arai_ambition_disrupted`, pausing pulse actions for 3 years) or fortify border garrisons (`arai_fortified_against_ambition`).

### 4. Systemic Unlanded Ambition, Claimant Bombs & Fair EP3 Adventurer AI
- **Valued talent climbs**: Respected unlanded councillors and knights (`skill 15+` or `prowess 16+`) steadily gain prestige and *Rising Pillar of the Realm*.
- **Skill-Vacancy Talent Migration**: Elite single unlanded courtiers (`skill 16+` or `prowess 18+`) left idle with `< 40` opinion quietly depart (`20%`/yr, **never** breaking marriages, wards, dynasties, title heirs, or clergy/realm priests) and **seek neighboring lords who actually need their top skill** (`martial`/`stewardship`/`diplomacy`/`intrigue` vacancy or `< 12` councillor), with an interface alert if leaving a player's court.
- **Active Claimant-War Backing**: Restless claimants fleeing to rival courts (`arai_harboring_rival_claimant`) actively steer their host's CB weights (`+1.5`) toward pressing their claim against weakened or rival realms.
- **Fair, Zero-Cheat EP3 Landless Adventurer AI (`has_ep3_dlc_trigger`)**: Uses **real recruited troops** and native EP3 mechanics (zero free doomstacks or cheat gold):
  1. **Warlord Awakening**: Capable adventurers shift from passive camp purposes to `camp_purpose_legitimists` or `camp_purpose_mercenaries` and earn `ep3_lust_for_land_modifier`.
  2. **Opportunistic Frontier Relocation**: Moves camp (`move_domicile`) toward fractured, indebted, or war-torn border realms (`arai_adventurer_eyeing_weakness`).
  3. **Real Opportunistic Land-Grab**: Launches native `ep3_laamp_adventurer_county_invasion` or `ep3_laamp_adventurer_duchy_invasion` wars against weakened targets using their real host.

### 5. Calibrated Paper-Tiger & MIV Vassal Loyalty Soft-Integration
- Automatically detects *More Interactive Vassals* via `has_global_variable = miv_is_loaded` (with clean vanilla fallback when MIV is absent — zero `error.log` spam).
- **Calibrated Paper-Tiger Detection**: Triggers only when a Duke+ realm is genuinely fractured (active civil war, `2+` defiant/faction-aligned powerful vassals, or `3+` hostile powerful vassals `<= -30` opinion), applying `arai_miv_fractured_vassals` (`-35%` War Chance, `-20` Boldness) and prompting defensive stabilization.
- **Opportunistic Neighbors & Fifth-Column Backing**: Neighbors gain `arai_miv_smells_blood` / `arai_miv_smells_blood_major` and can secretly fund rebellious vassals (`arai_fifth_column_backing`), detectable by the liege's Spymaster.

### 6. Core Strategic AI & Economy Systems
- **Dynastic Ambition & Player Marriage Quality Gate**: Bloodline guarding for male kinsmen/traits, non-linear Title Rarity prestige draws, block on unrelated foreign lowborn poaching, and a 36-month anti-spam quality gate for AI-to-player proposals.
- **Reactive Counter-Recruiting Men-at-Arms AI**: Scans war enemies, rivals, and threatening non-allied neighbors (`>= 40%` strength) via universal `base_type` checks (zero `00_maa_types.txt` overwrite; third-party unit packs work automatically).
- **Contested High-Value Prizes & CK3 `1.21` Trade-Good Wars**: `O(1)` capital-core valuation for `prosperity_level`, `has_special_district`, farmlands/floodplains, and rare Trade Goods (**Gold, Silver, Gems, Silk, Spices, Jade, Ivory, Jewelry, Iron, Horses**), plus *Defending the Crown Jewels* (`+20` Boldness, `+25` Rationality).
- **AI Eugenics & Smart Heir Education**: AI values positive congenital traits in marriage, avoids negative genetic traits, and assigns high-skill guardians to unassigned AI primary heirs using `(Primary Stat × 2) + Learning + Intellect traits + Same Faith/Culture + Mentor traits`.
- **Realistic Ally Self-Preservation & Post-Battle Politics**: Allies withdraw from secondary offensive wars (at `-150` Prestige & `-30` opinion cost) when their homeland is attacked or they fall into severe bankruptcy; era-scaled battlefield defeats (`35%` realm strength, floor `800`) shake vassal loyalty.
- **Balanced Economy & Intrigue (`NAI` Defines)**: `PERCENTAGE_INTO_WAR_CHEST = 0.55`, smart MaA stationing, decisive mercenary hiring (`1.35`), and active intrigue (`MURDER_BASE_CHANCE = 16`).

---

## Player Inspection Tools

- **Native Coalition Situation Panel & Map**: Track Coalition Escalation (`0–100`), Red/Gold/Blue participant groups, and 3-stage phase effects directly in the native CK3 `1.21` Situation window.
- **Live Portrait Modifier Tooltips**: Hovering any ruler's character modifiers shows live dynamic context (exact Aggressive Expansion, Geopolitical Rival title, or Uneasy Ally title) without clunky menus.
- **Foreign Ruler Intelligence Brief (Character Interaction)**: Right-click any ruler (`Inspect Strategic Intelligence`) to view their AE, Coalition status, internal stability, and suspected Grand Ambitions.

---

## 13 Modular Game Rules (Dedicated `Realpolitik AI` Tab)

1. **Realpolitik AI: Dynastic Ambition & Bloodline Guarding** (`Normal` / `Strict` / `Disabled`)
2. **Realpolitik AI: Reactive Counter-Recruiting AI** (`Enabled` / `Disabled`)
3. **Realpolitik AI: EU4-Style AE & Anti-Hegemon Coalitions** (`Enabled` / `Disabled`)
4. **Realpolitik AI: Offensive Coalition Tension & Punitive Wars** (`Enabled` / `Disabled`)
5. **Realpolitik AI: MIV Vassal Loyalty Soft-Integration** (`Enabled` / `Disabled`)
6. **Realpolitik AI: Stateful Multi-Year AI Grand Ambitions** (`Enabled` / `Disabled`)
7. **Realpolitik AI: AI Eugenics & Smart Heir Education** (`Enabled` / `Disabled`)
8. **Realpolitik AI: Opportunism & War Economy** (`Enabled` / `Disabled`)
9. **Realpolitik AI: Realistic Ally Self-Preservation** (`Enabled` / `Disabled`)
10. **Realpolitik AI: Post-Battle Vassal Politics** (`Enabled` / `Disabled`)
11. **Realpolitik AI: Unlanded Ambition & Meritocracy** (`Enabled` / `Disabled`)
12. **Realpolitik AI: Contested High-Value Prizes** (`Enabled` / `Disabled`)
13. **Realpolitik AI: Geopolitical Rivalries** (`Enabled` / `Disabled`)

---

## Companion Mods & Load Order

**One-Click Recommended Collection (Steam Workshop):**
- **[Strategic & Immersive CK3 (1.21 Florin)](https://steamcommunity.com/sharedfiles/filedetails/?id=3855621142)** — Curated modlist combining **More Interactive Vassals**, **Realpolitik AI**, **Smart Building Conversion**, and **Court Education Manager**.

1. **[More Interactive Vassals (MIV)](https://steamcommunity.com/sharedfiles/filedetails/?id=2712590542)** — MIV lets vassals join wars, stay neutral, or switch sides; Realpolitik AI makes rulers, allies, dynasties, and unlanded talents think strategically.
2. **[Smart Building Conversion](https://github.com/SeaKaByt/ck3-smart-building-conversion)** — Companion QoL mod that preserves building levels (`Old - 1` or `100%`) when using CK3's native Replace Building button.
3. **Court Education Manager** — Standalone Decision-based companion QoL mod for automated player court guardian assignment.

**Required Load Order (if using MIV):**
1. `More Interactive Vassals`
2. **`Realpolitik AI`** *(place BELOW MIV so Realpolitik AI's reactive counter-recruiting weights take priority cleanly)*

---

## Compatibility & Localization

- **CK3 Version**: `1.21.* (Florin)` — zero `error.log` errors verified.
- **Zero `.gui`, `00_maa_types.txt`, or CB file overwrites**.
- **Languages**: English & Traditional Chinese (`繁體中文`).
