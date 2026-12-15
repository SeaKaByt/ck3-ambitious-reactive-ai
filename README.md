# Ambitious & Reactive AI (Crusader Kings III)

> **Make CK3 AI rulers, allies, vassals, and unlanded courtiers think and act strategically — built on CK3 `1.21 (Florin)` native engine systems, with ZERO cheats, ZERO `.gui` overwrites, and 11 independent Game Rules in their own dedicated tab.**

[![CK3 Version](https://img.shields.io/badge/CK3-1.21.*%20(Florin)-gold)](https://www.paradoxinteractive.com/games/crusader-kings-iii)
[![Status](https://img.shields.io/badge/Status-Early%20Beta%20(Pre--1.0%20Redesign)-orange)](https://github.com/SeaKaByt/ck3-ambitious-reactive-ai)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> [!WARNING]
> **Early Beta / Pre-1.0 Work-in-Progress Notice:** Even though the current Steam Workshop build carries legacy version number `2.3.0`, this mod is honestly in **Early Beta (Pre-1.0)** and currently undergoing a major architectural redesign.
>
> Right now, it provides a clean, `error.log`-verified, zero-overwrite baseline of AI behavioral tuning + a **defensive-only** Coalition prototype (`confederation_types`). It is **not** yet a finished `1.0` grand-strategy AI overhaul — see the active redesign roadmap below for where the mod is headed.

> **For Contributors & AI Agents**: Read [AGENTS.md](AGENTS.md) (low-token quick-start & file map) and [DESIGN_PRINCIPLES.md](DESIGN_PRINCIPLES.md) before modifying or adding features.

---

## Road to True v1.0 (`0.x.y` Redesign Plan)

To earn a real **`v1.0.0`**, ARAI must deliver **at least 3 complete, interconnected systems** that genuinely showcase AI ambition and strategic intelligence across **every tier of CK3 society** — from empires down to unlanded characters — with **zero cheats**:

1. **Pillar 1 (Macro — Geopolitics): Complete Offensive + Defensive Coalition System**
   - Upgrade the current defensive-only Confederation with an escalating **Coalition Tension** `story_cycle` (`0 → 100`, with visible `50%`/`75%` alerts), a faction-style **Coalition Ultimatum**, a custom **Punitive Coalition War CB** (zero vanilla overwrite), fair 4-tier non-core / recent-conquest liberation stakes, and two-way player participation & counterplay.
2. **Pillar 2 (Meso — Rulers & Vassals): Stateful Multi-Year AI Grand Ambitions + Soft MIV Bridge**
   - Give key ambitious `Duke+` AI rulers persistent multi-stage `story_cycle` plans (**Consolidator/Usurper**, **Habsburg-Style Dynastic Puppeteer**, **Coalition Architect**) backed by Spymaster intel leaks — unifying counter-MaA, marriage, and CB weights around a single long-term target.
   - Optional soft-compatible bridge for ***More Interactive Vassals (MIV)*** (`2712590542`) reading Loyalty / `Defiant` / `Treacherous` vassal states for fifth-column subversion & internal crisis awareness (with clean vanilla fallback when MIV is not installed).
3. **Pillar 3 (Micro — Unlanded): Living Unlanded Ambition & Upward Mobility (Full Remake)**
   - Replace passive yearly teleports with real unlanded agency: **rising ministers negotiating for land/marriage/rewards** (or defecting to rivals who need them), **exiled claimants pitching deals to hostile patrons**, and **opportunistic Landless Adventurers** (proxy funding & frontier *foederati* settlement where DLC is active).

### Pre-1.0 Semantic Versioning (`0.x.y`)

| Milestone | Scope | Exit Gate |
| --- | --- | --- |
| **`v0.1.0`** | **Baseline Reset & Triage** | Re-baseline legacy Workshop build `2.3.0` to `0.1.0`; prune shallow fluff; verify MIV & CK3 `1.21` primitives. |
| **`v0.2.0`** | **Pillar 1 — Offensive + Defensive Coalition** | Tension `story_cycle` + Ultimatum + Punitive CB + 4-tier non-core liberation + player join/split interactions. |
| **`v0.3.0`** | **MIV Soft-Integration Bridge** | Zero-error MIV Loyalty/Treacherous integration (with vanilla fallback or tiny optional compatch if needed). |
| **`v0.4.0`** | **Pillar 2 — AI Grand Ambitions** | Multi-year `story_cycle` agendas driving MaA/marriage/CB weights + Spymaster discovery + FPS-safe cap. |
| **`v0.5.0`** | **Pillar 3 — Unlanded Ambition Remake** | Minister negotiations, active exiled claimants, and DLC-safe smart Landless Adventurers. |
| **`v0.9.0`** | **Release Candidate** | 100–200 year observer balance tests (867 & 1066), Game Rules cleanup, `neutral-review` audit, EN/ZH polish. |
| **`v1.0.0`** | **True v1.0 Release** | All 3 flagship pillars verified, balanced, and `error.log`-clean. |

*(Every milestone is built modularly behind its own Game Rule with a documented fallback Plan B if any CK3 engine or cross-mod constraint arises.)*

---

## Why This Mod Exists

In vanilla Crusader Kings III, the AI often feels passive and exploitable:
- Rulers casually marry away younger sons and genius kinsmen matrilineally, or let unrelated foreign lowborns marry noble daughters for zero benefit.
- Neighbors never recruit Men-at-Arms that counter your dominant regiments (e.g., never building Pikemen when you spam Heavy Cavalry).
- Rapid conquerors face zero EU4-style Aggressive Expansion or organized defensive coalitions.
- AI war targeting ignores rich capital hubs, mines, and CK3 `1.21` Trade Goods.
- Allies march across the continent to die unconditionally even when their own homeland is burning.
- Capable unlanded courtiers sit around like disposable tools instead of striving upward.

**Ambitious & Reactive AI (ARAI)** addresses these behaviors purely through **native CK3 `1.21` scripts and engine mechanics** — no free AI gold, no free AI troops, no fake stat buffs, and **100% toggleable via a dedicated `Ambitious & Reactive AI` Game Rules tab**.

---

## Currently Implemented in Current Workshop Build (`build 2.3.0` — Early Beta Baseline)

### 1. EU4-Style Aggressive Expansion (AE) & Target-Named Ring-1/Ring-2 Coalitions (包圍網) — *Per-County `target_titles` Formula in v2.3.0*
- **Actual Conquered-Land AE (`on_war_won_attacker` via `list = target_titles`)**: Instead of penalizing you based on the defender's primary rank (no more `+35` Emperor AE just for taking 1 border county from the HRE!), AE inspects every county inside `target_titles` that actually changed hands:
  - **Each seized county**: `+6` base AE + **that county's own** prosperity (`+2` at `>= 40`, `+4` at `>= 60`) + special district (`+4`).
  - **CB Legitimacy**: `+8` for Conquest/Holy War vs `+0` for Claims/De Jure (single territorial war capped at `55` AE).
  - **Vassalization / Subjugation fallback**: Uses `target_titles` highest tier (`+6/+15/+24/+35`) when no direct counties flip.
  - **Non-territorial CBs** (Tributary, Humiliate, Artifact): Minimal `+3` AE and zero neighbor opinion shock.
- **Distance & Faith-Tiered Shock**: Direct Ring-1 neighbors sharing the defeated ruler's faith suffer double shock (`-24`), different-faith Ring-1 neighbors `-12`, and Ring-2 co-religionists two hops away suffer `-10` distant alarm.
- **Full Transparency**: Conquerors receive an instant post-war report (`X counties seized | +Y AE | Total / 50`), and character sheets display visible AE tiers (**Aggressive Expansionist** `25–49`, **Infamous Conqueror** `50–84`, **Menace to the Realm** `85+`). Every coalition is dynamically named after its exact target (**`Anti-<Realm> Coalition`** / **`反<國名>包圍網`**).
- **Uncapped, Tiered Scope (`50+` Regional / `85+` Global)**:
  - **50–84 AE (Regional)**: Kingdom+ (`20+` realm) conquerors trigger an uncapped Ring-1 coalition of weaker (`<= 80%` strength), non-Empire alarmed neighbors.
  - **85+ AE (Menace to the Realm)**: Expands to **Ring-2** neighbors and even allows genuinely weaker Empires (`<= 75%` target strength) to unite in an uncapped Global Coalition — without ever letting superpowers like Song China join petty border blobs!
- **Real EU4 Counterplay, Defeat Cooldown & Decay**: Truces, alliances, or `+25` opinion remove members. Losing an offensive war (`on_war_won_defender`) cools AE by **`-25`**; White Peace cools **`-10`**; AE decays yearly (`-5` base, `-2` Diplomacy `15+`, `-2` at peace), halves on succession, and dissolves automatically below `30` AE.

### 2. Dynastic Ambition, Realistic Marriage Politics & Proposal Quality Gate
- **Bloodline Guarding**: AI protects male dynasty members, congenital-trait kinsmen, and talented courtiers from casual matrilineal poaching — with realistic exceptions for landed Countess/Duchess/Queen consort matches plus non-linear Title Rarity prestige draws (Duke `+5`, King `+15`, Emperor `+30`, Hegemon `+40`) when offering close family.
- **No Unrelated Foreign Lowborn Exploits**: Foreign rulers can no longer dump unrelated unlanded lowborns with zero alliance value onto noble daughters.
- **AI-to-Player Proposal Quality Gate**: Stops absurd marriage spam sent to players (36-month rejection cooldown + quality gate requiring an equal/higher-tier alliance, Tier 2–3 congenital traits, or favorable dynasty lineality).

### 3. Reactive Counter-Recruiting Men-at-Arms AI
- AI rulers scan **war enemies, rivals, and threatening non-allied neighbors (`>= 40%` own strength)** (`number_maa_regiments_of_base_type`) and boost counter-regiment weights without hurting Siege Weapon ratios or wasting slots countering allies/tiny counts.
- Uses universal `base_type` checks (zero overwrite of `00_maa_types.txt`), so **third-party unit packs work automatically**.

### 4. Contested High-Value Prizes & CK3 `1.21` Trade-Good Resource Wars
- **Fast `O(1)` Capital-Core Valuation**: Evaluates defender capitals for special districts/mines (`has_special_district`), high prosperity (`40+`/`60+`, CK3 `1.21` `prosperity_level`), fertile farmlands/floodplains, wealthy income (`15+/mo`), rare luxury Trade Goods (**Gold, Silver, Gems, Silk, Spices, Jade, Ivory, Jewelry**), and missing strategic military goods (**Iron & Horses**) without late-game full-realm loop lag.
- **Homeland Protection**: Rulers holding prized capital cores proactively seek defensive alliances (`+25`) and gain *Defending the Crown Jewels* resolve when invaded.

### 5. AI Eugenics & CK3-Accurate Weighted Guardian Assignment
- AI values Genius/Herculean/Beautiful traits in marriage, avoids negative genetic traits, and assigns guardians using CK3's actual education formula: `(Primary Stat × 2) + Learning + Intellect traits + Same Faith/Culture priority + Mentor traits` (avoiding toxic traits like Sadistic/Paranoid/Shy).

### 6. Realistic Ally Self-Preservation (With Real Oath-Breaking Costs)
- AI allies pulled into secondary offensive wars withdraw if their **own homeland comes under defensive attack** or they fall into **tier-scaled severe bankruptcy** — **only** when the war is not already nearly won (`< 50%` war score) and **never** abandoning close family or friends. Withdrawing carries real `-150` Prestige and `-30` *Abandoned Me Mid-War* opinion penalties plus a clear player alert.

### 7. Dynasty Survival (Native Partition & Vows Rules)
- Only activates for AI rulers actually under **Partition succession laws** whose faith supports **`take_vows_available_trigger = yes`**, excluding ambitious/cynical/arrogant sons, and paying real piety (`-50`) and opinion (`-25`) costs.

### 8. Era-Scaled Post-Battle Vassal Politics & Opportunism
- Triggers **Humiliating Battlefield Defeat** only on real wartime army wipes or major defeats under **personal command** (scaled dynamically to `35%` of realm strength, floor `800` — works identically in 867 and 1350).
- Healthy AI pounces on weakened neighbors; indebted or multi-front AI becomes cautious.

### 9. Unlanded Ambition & Meritocracy
- **Valued talent climbs**: Respected unlanded councillors and knights (`skill 15+` or `prowess 16+`) steadily gain prestige and *Rising Pillar of the Realm*.
- **Unappreciated talent leaves (safely)**: Elite single unlanded courtiers (`skill 17+` or `prowess 18+`) left idle with `< 40` opinion may depart (`20%`/yr) — **never** breaking marriages, wards, dynasties, or title heirs.
- **Restless claimants & ambitious adventurers**: Disgruntled claimants flee to rival courts; strong landless adventurers push to conquer land.

### 10. Optional Player QoL — Smart Auto-Assign Court Guardians
- Automatically matches unassigned children (age `6–15`) in your court using the same CK3-accurate weighted guardian scoring (same faith/culture priority, intellect traits, mentor personality, primary stat × 2 + learning). Defaults to **Non-Heir Children Only**.

### 11. Balanced Economy, Stationing & Intrigue Tuning (`NAI` Defines)
- Focuses building spend on top-scoring buildings (`0.90`), stations MaA in highest Damage/Toughness provinces, maintains a balanced war chest (`0.55` so peacetime economic growth stays strong), hires mercenaries decisively (`1.35`), and plots more actively (`MURDER_BASE_CHANCE = 16`).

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
