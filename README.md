# Realpolitik AI (Crusader Kings III)

> **Coalitions, Geopolitical Rivalries, Grand Ambitions, Realpolitik Drama & Living Courts — make CK3 AI rulers, allies, vassals, unlanded talents, and EP3 adventurers think and act strategically, built on CK3 `1.21 (Florin)` native engine systems with ZERO cheats, ZERO `.gui` overwrites, and 9 consolidated Game Rules in a dedicated tab.**

[![CK3 Version](https://img.shields.io/badge/CK3-1.21.*%20(Florin)-gold)](https://www.paradoxinteractive.com/games/crusader-kings-iii)
[![Version](https://img.shields.io/badge/Release-v1.2.0-brightgreen)](https://steamcommunity.com/sharedfiles/filedetails/?id=3855532713)
[![Steam Workshop](https://img.shields.io/badge/Steam%20Workshop-3855532713-blue)](https://steamcommunity.com/sharedfiles/filedetails/?id=3855532713)
![License: All Rights Reserved](https://img.shields.io/badge/License-All%20Rights%20Reserved-red.svg)

> **Steam Workshop**: **[Realpolitik AI (ID: 3855532713)](https://steamcommunity.com/sharedfiles/filedetails/?id=3855532713)** | **Collection**: **[Strategic & Immersive CK3 (1.21 Florin)](https://steamcommunity.com/sharedfiles/filedetails/?id=3855621142)**

---

## Why Realpolitik AI Exists

In vanilla Crusader Kings III, the AI often feels passive and exploitable:
- Rulers casually marry away younger sons and genius kinsmen matrilineally, or let unrelated foreign lowborns marry noble daughters for zero benefit.
- Neighbors never recruit Men-at-Arms that counter your dominant regiments (e.g., never building Pikemen when you spam Heavy Cavalry).
- Rapid conquerors face zero EU4-style Aggressive Expansion or organized defensive coalitions.
- AI war targeting ignores rich capital hubs, mines, and CK3 `1.21` Trade Goods, and empires rarely collude in partition pacts, proxy wars, or succession opportunism.
- Allies march across the continent to die unconditionally even when their own homeland is burning.
- Capable unlanded courtiers sit around passively instead of striving upward.

**Realpolitik AI** fixes these behaviors purely through **native CK3 `1.21` scripts and engine mechanics** — no free AI gold, no free AI troops, no fake stat buffs, and **100% toggleable via a dedicated `Realpolitik AI` Game Rules tab**.

---

## Core Systems & Player Experience

### 1. Aggressive Expansion (AE), Native Situation Coalitions & Punitive Wars (包圍網)
- **Conquered-Land AE**: Winning offensive wars builds *Aggressive Expansion* scaled by actual seized counties, county prosperity, special districts, and casus belli legitimacy.
- **Distance & Faith-Tiered Shock**: Direct neighbors sharing the defeated ruler's faith suffer stronger shock than distant or different-faith realms.
- **Foreign-Only AE Penalties (`independent_ruler_opinion`)**: Escalating AE tiers (*Aggressive Expansionist*, *Infamous Conqueror*, *Menace to the Realm*) penalize **foreign independent rulers only** — zero penalty to your own vassals or courtiers.
- **Native CK3 `1.21` Coalition Situation (`arai_coalition_crisis`)**: Crossing regional or global thresholds launches the native **`arai_coalition_crisis` Situation** (`window_situation` HUD) with an automatic **Red (Hegemon) / Gold (Hegemon Allies) / Blue (Coalition Members)** map mode, three escalating per-group phase `modifier_sets`, and an Escalation Catalyst bar driven by conquest and coalition drama.
- **Active Coalition Tension, Ultimatums & Punitive War CB**: Active coalitions track **Coalition Tension** via a native Story Cycle, firing rising and critical alerts before issuing a **Coalition Ultimatum** demanding return of recent conquests or liberation of overextended non-de-jure border vassals (never stripping your capital duchy or core de-jure heartland) plus a long-term **Containment Pact**. Refusing triggers a multi-member **`arai_coalition_punitive_war`** CB.
- **Observer/Drama Pacing & Full Counterplay**: Coalitions escalate briskly in active campaigns (and can be dialed up further via the **EU4-Style AE & Anti-Hegemon Coalitions** Game Rule). Players can **Join** or **Leave** Anti-Hegemon Coalitions against AI hegemons via right-click diplomatic interactions, while hardened Coalition war resolution, Containment Pact truces, alliances, high opinion, wartime setbacks, peacetime decay, and succession naturally shrink or dissolve coalitions.

### 2. Peer-Gated Multi-Slot Geopolitical Rivalries & Balance-of-Power Diplomacy
- **Peer-Gated Multi-Slot Rivalries (`arai_geopolitical_rival_stance`)**: Comparable independent realms (`Kingdom+` or major Duchies) with a real geopolitical spark (overlapping de jure claims, active war, personal hostility, or Grand Ambitions) lock into reciprocal **Geopolitical Rivalries** — with **multi-slot capacity** for major powers to juggle multiple peer rivals simultaneously, focusing CB priority, counter-MaA recruitment, and sovereign marriage reluctance (decoupled from vassals so ambitious vassals remain free to scheme and marry abroad).
- **Same-Liege Realm Rivalries**: Powerful Vassals in `Kingdom+` realms and player `Duke+` vassals can form internal **Realm Rivalries** against peer vassals under the same liege, driving internal CB focus, counter-MaA recruitment, and mutual marriage barriers.
- **Direct Player Declare & Revoke**: Players can directly **Declare** or **Revoke** Geopolitical Rivals from the right-click diplomacy menu (visible right on the main menu, not buried under *More*).
- **Uneasy Marriage Alliances (`arai_fragile_marriage_alliance`)**: Geopolitical rivals bound by a marriage alliance enter an uneasy truce that resists renewal and **auto-escalates** back into full Geopolitical Rivalry the moment the marriage tie breaks.
- **Positive Balance-of-Power Mindsets**: Vulnerable or threatened rulers actively seek protective marriages (*Seeking Defensive Ally*), regional powers patronize weaker buffer states to contain threats (*Balance-of-Power Patron*), and coalition partners bond over shared foes (*Common-Foe Entente*).
- **Four Natural Exit Conditions**: Rivalries dissolve organically through **Power Eclipse**, **Common Greater Threat** (both rivals uniting inside the same Anti-Hegemon Coalition Situation), **Border & Claim Resolution**, or **Generational Détente** via diplomacy.

### 3. Realpolitik Drama, Covert Diplomacy & Zero-Cheat AI Expansion Engine
- **Proxy War Backing**: Both AI powers and players can covertly or openly bankroll an enemy's wartime foe, sustaining proxy conflicts without committing their own levies.
- **Secret Partition Pacts**: Ambitious neighbors and rivals can forge secret pacts to coordinate strikes and carve up a weakened or isolated realm.
- **Revanchism**: Realms defeated in major territorial wars nurse revanchist grudges, prioritizing reclamation of lost lands when the balance of power shifts.
- **Succession Crisis Opportunism**: Neighbors actively exploit fragile new reigns, child rulers, and disputed successions to press claims or destabilize rivals.
- **Treacherous Betrayal & Oathbreaker Fallout**: Desperate or ruthless schemers can execute treacherous marriage/feast-style betrayals with Spymaster warning counterplay — and severe, lasting **Oathbreaker** diplomatic fallout for perpetrators.
- **Diplomatic Sow Discord**: Players and AI can covertly sow discord within a rival's court and vassalage, eroding internal loyalty before a strike.
- **Zero-Cheat AI Expansion Engine**: Smarter AI war-target evaluation, war-chest discipline, and counter-MaA prioritization that helps ambitious AI consolidate and contest borders using strictly **real gold, real troops, and real diplomatic openings**.

### 4. Stateful Multi-Year AI Grand Ambitions
- Key independent Duke+ AI rulers run a native Story Cycle pursuing a multi-year strategic agenda toward a chosen target:
  - **Consolidator / Usurper**: Focuses CB weights, counter-MaA recruitment, and war posture on a primary expansion target.
  - **Dynastic Puppeteer**: Steers dynastic marriages, hooks, and intrigue schemes toward dominating a target realm's succession.
  - **Coalition Architect**: Networks with fellow threatened neighbors to build anti-hegemon resistance.
- **Spymaster Intel Leaks**: Players targeted by an AI's Grand Ambition can receive Spymaster warnings to disrupt the network or fortify border defenses.

### 5. Systemic Unlanded Ambition, Claimant Bombs & Fair EP3 Adventurer AI
- **Skill-Vacancy Talent Migration**: Elite single unlanded courtiers left idle with low opinion quietly depart (**never** breaking marriages, wards, dynasties, title heirs, or clergy) and **seek neighboring lords who actually need their top skill**, with an interface alert if leaving a player's court.
- **Active Claimant-War Backing**: Restless claimants fleeing to rival courts actively steer their host's CB weights toward pressing their claim against weakened or rival realms.
- **Fair, Zero-Cheat EP3 Landless Adventurer AI (`Roads to Power`)**: Uses **real recruited troops** and native EP3 mechanics (zero free doomstacks or cheat gold): capable adventurers awaken as warlord camps, relocate (`move_domicile`) toward fractured or indebted border realms, and launch genuine county or duchy invasions.

### 6. Calibrated Paper-Tiger & MIV Vassal Loyalty Soft-Integration
- Automatically detects *More Interactive Vassals* via `has_global_variable = miv_is_loaded` (with clean vanilla fallback when MIV is absent — zero `error.log` spam).
- **Calibrated Paper-Tiger Detection**: Flags genuinely fractured Duke+ realms (active civil wars or multiple defiant/hostile powerful vassals), tempting opportunistic neighbors and fifth-column vassal funding.

### 7. Core Strategic AI, Dynastic Guarding & Economy
- **Dynastic Ambition & Player Marriage Quality Gate**: Bloodline guarding for male kinsmen and congenital traits, non-linear Title Rarity prestige draws, block on unrelated foreign lowborn poaching, and an anti-spam quality gate for AI-to-player proposals.
- **Reactive Counter-Recruiting Men-at-Arms AI**: Scans war enemies, rivals, and threatening non-allied neighbors via universal `base_type` checks (zero `00_maa_types.txt` overwrite; third-party unit packs work automatically).
- **Contested High-Value Prizes & CK3 `1.21` Trade-Good Wars**: `O(1)` capital-core valuation for prosperity, special districts, rich terrain, and rare Trade Goods (**Gold, Silver, Gems, Silk, Spices, Jade, Ivory, Jewelry, Iron, Horses**), plus *Defending the Crown Jewels*.
- **AI Eugenics & Smart Heir Education**: AI values positive congenital traits in marriage, avoids negative genetic traits, and assigns competent guardians to unassigned AI primary heirs.
- **Realistic Ally Self-Preservation & Post-Battle Politics**: Allies withdraw from secondary offensive wars when their own homeland is attacked or they fall into severe bankruptcy; era-scaled battlefield defeats shake vassal loyalty.

---

## Player Inspection Tools & Historical Immersion

- **World Geopolitical Chronicle**: Optional diplomatic-range or global observer feed for major coalitions, wars, peer rivalries, succession crises, partition pacts, and oathbreakers, plus an on-demand **World Geopolitical Chronicle Digest** decision.
- **Historical Legacies & Memories**: Decisive victories and infamy forge permanent **Historical Legacies** (*Coalition-Breaker*, *The Partitioner*, *The Oathbreaker*) with custom character memories and rare nicknames.
- **Native Coalition Situation Panel & Map**: Track Coalition Escalation, Red/Gold/Blue participant groups, and 3-stage phase effects directly in the native CK3 `1.21` Situation window.
- **Cleaner Live Portrait Modifier Tooltips**: Redundant portrait clutter is pruned so hovering any ruler's character modifiers shows crisp, live dynamic context (exact Aggressive Expansion, Geopolitical Rival titles, or Uneasy Ally context) without clunky menus.
- **Foreign Ruler Intelligence Brief**: Right-click any ruler to inspect their AE, Coalition Tension, Grand Ambition posture, or Paper-Tiger vulnerability.

---

## 9 Consolidated Game Rules (Dedicated `Realpolitik AI` Tab)

1. **Realpolitik AI: EU4-Style AE & Anti-Hegemon Coalitions** (`Enabled` / `Drama / Observer (40 AE, 12+ Counties)` / `Defensive Only (No Punitive Wars)` / `Disabled`)
2. **Realpolitik AI: Geopolitical Rivalries** (`Enabled` — Peer Foreign Rivalries & Same-Liege Realm Rivalries / `Disabled`)
3. **Realpolitik AI: High-Drama Diplomacy & Opportunism** (`Enabled` / `Disabled`)
4. **Realpolitik AI: Stateful Multi-Year AI Grand Ambitions** (`Enabled` / `Disabled`)
5. **Realpolitik AI: Vassal Politics & MIV Soft-Integration** (`Enabled` / `Disabled`)
6. **Realpolitik AI: Unlanded Ambition & Meritocracy** (`Enabled` / `Disabled`)
7. **Realpolitik AI: Dynastic Ambition, Eugenics & Heir Education** (`Normal (Recommended)` / `Strict` / `Disabled`)
8. **Realpolitik AI: Military Realism, Counter-MaA & Contested Prizes** (`Enabled` / `Disabled`)
9. **Realpolitik AI: World Chronicle Feed** (`Diplomatic Range (Recommended)` / `Global (Observer)` / `Disabled`)

---

## Companion Mods & Load Order

**One-Click Recommended Collection (Steam Workshop):**
- **[Strategic & Immersive CK3 (1.21 Florin)](https://steamcommunity.com/sharedfiles/filedetails/?id=3855621142)** — Curated modlist combining **More Interactive Vassals**, **Realpolitik AI**, **Smart Building Conversion**, and **Court Education Manager**.

1. **[More Interactive Vassals (MIV)](https://steamcommunity.com/sharedfiles/filedetails/?id=2712590542)** — MIV lets vassals join wars, stay neutral, or switch sides; Realpolitik AI makes rulers, allies, dynasties, and unlanded talents think strategically.
2. **[Smart Building Conversion](https://steamcommunity.com/sharedfiles/filedetails/?id=3855618383)** — Companion QoL mod that preserves building levels when using CK3's native Replace Building button.
3. **Court Education Manager** — Standalone Decision-based companion QoL mod for automated player court guardian assignment.

**Required Load Order (if using MIV):**
1. `More Interactive Vassals`
2. **`Realpolitik AI`** *(place BELOW MIV so Realpolitik AI's reactive counter-recruiting weights take priority cleanly)*

---

## Compatibility & Localization

- **CK3 Version**: `1.21.* (Florin)` — zero `error.log` errors verified.
- **Zero `.gui`, `00_maa_types.txt`, or CB file overwrites**.
- **Languages**: English & Traditional Chinese (`繁體中文`).

