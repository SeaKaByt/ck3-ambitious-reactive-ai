# CK3 Mod Design & Engineering Principles (Mandatory for Future Sessions)

> **Read this before proposing, implementing, or modifying ANY feature in `Ambitious & Reactive AI` (or companion CK3 mods).**
> Earlier `v1.x` iterations suffered from shallow, disconnected `yearly_playable_pulse` scripts that bypassed native CK3 mechanics and left players unable to feel or counter what happened (e.g., `v1.4`–`v1.6` "coalitions" that silently forged permanent `create_alliance` pairs on size alone with zero AE, zero truces, and zero visibility). Never repeat that pattern.

---

## The 7 Iron Rules

### 1. Native Engine Systems First — Never Hack Around Them
- **Before writing any script**, inspect the actual local CK3 installation (`D:\SteamLibrary\steamapps\common\Crusader Kings III\game\common\`) for native mechanics, triggers, and hooks.
- **Examples**:
  - Use CK3 `1.21`'s native `confederation_types` (`create_confederation`, `add_confederation_member`, `member_would_join_war`, `is_valid_confederation`, `is_valid_member_character`) for defensive coalitions — **never** abuse `create_alliance` (which makes permanent offensive+defensive alliances).
  - Use native `take_vows_available_trigger = yes` + actual partition succession law checks (`confederate_partition_succession_law`, etc.) — **never** hardcode religion tags or mutate sons into monks for free.
  - Use real `opinion_modifiers`, prestige/piety costs, and native `send_interface_message` types (`msg_joined_confederation`, `msg_war_ally_removed`, etc.).
  - **CK3 `1.21 (Florin)` breaking engine renames (NEVER use pre-1.21 syntax)**:
    - `development_level` was **removed** → use `prosperity_level` (county scope: `40` medium / `60` good / `80` great).
    - `has_special_building` was **removed** → use `has_special_district = yes` (province scope).
    - `add_building` on `province` scope **fails** → must be called inside `district` scope (`random_built_regular_district` or `holding_district`).

### 2. Zero Invisible Systems — Player Visibility & Counterplay Are Mandatory
- Every gameplay system MUST pass the **Feel & Counterplay Test**:
  1. **Can the player see WHY it happened in the UI?** (Visible Character Modifiers like `arai_ae_tier_1/2/3`, native Confederation icons & member lists, decaying opinion modifiers, clear interface alerts.)
  2. **Can the player actively counter or play around it?** (Truces block coalition entry; improving relations to `+25` or allying removes a member; waiting for AE decay cools tension; appointing talented courtiers prevents brain drain.)
- If a feature fires in the background and a playtester "can't even feel it", **redesign or cut it**.

### 3. Event-Driven Causality Over Delayed Yearly Pulses
- React on the **exact causal `on_action`** (`on_war_won_attacker`, `on_death`, `on_combat_end_loser/winner`) so diplomatic and political consequences hit **immediately** when the player acts.
- Reserve `yearly_playable_pulse` strictly for periodic decay, maintenance, and low-frequency ambient checks — never make a player wait 11 months to see the consequence of annexing a kingdom.

### 4. Full Edge-Case, Scale & Performance Hygiene
- **Never hardcode flat numbers across eras** (e.g., `1500` soldiers is huge in 867 and trivial in 1350 → use dynamic `script_values` scaled by `max_military_strength`).
- **Protect families, wards, dynasties, and heirs**: Never teleport married courtiers away from spouses/kids, guardians away from wards, or dynasty members/heirs to foreign courts.
- **Respect CK3's actual formulas**: Guardian selection must weight `(Primary Stat * 2) + Learning + Intellect traits + Same Faith/Culture + Mentor traits` — not raw single-stat sorting.
- **Protect late-game FPS**: Avoid nested `any_sub_realm_county` loops inside high-frequency AI hooks like `common_cb_ai_score_mult_additive`; prefer `O(1)` `capital_county` checks and strict scope guards.
- **No free actions**: Withdrawing from a war or forcing vows must carry real prestige/piety/opinion penalties.

### 5. Mandatory `neutral-review` Audit Before Major Releases
- Before shipping any minor/major version (`vX.Y.0`), run an independent outsider review (`neutral-review` skill):
  - Identify at least 2 things to **cut, soften, or simplify** (fight feature creep!).
  - Check second-order effects over 100+ year campaigns (e.g., `PERCENTAGE_INTO_WAR_CHEST = 0.70` starving AI peacetime economic growth).
  - Verify balanced braces, UTF-8 with BOM on `.yml`, valid vanilla icons/triggers, and clean `error.log`.

### 6. Documentation Split: Evergreen Workshop vs. Detailed GitHub
- **`WORKSHOP_DESCRIPTION.md` stays short, high-level, and evergreen**: summarize core pillars cleanly without fragile tuning numbers, and point players to the GitHub URL for full details so the user never has to manually re-edit the Steam Workshop page on every patch.
- **`README.md` (on GitHub) holds the full details**: exact numbers, formulas, rules, load order, and changelogs — keep this updated and pushed on every release.

### 7. Honest `0.x.y` Pre-1.0 Versioning & Fallback / Stop-Loss Discipline
- **Do NOT claim `v1.0.0` until all 3 flagship pillars (Macro Coalitions, Meso Grand Ambitions + MIV Bridge, Micro Unlanded Agency) are verified, error-free, and playtested.**
- **Strict `0.x.y` ladder**: Every `0.x.0` minor release ships **one** complete, self-contained system behind its own Game Rule after passing a `neutral-review` audit and `error.log` check; `0.x.y` patch versions are strictly bugfixes and tuning.
- **10-Minute Engine Probe Before Deep Coding**: Before implementing any pillar, run a minimal `-debug_mode` prototype to confirm CK3 `1.21` engine support (and MIV variable/script_value safety). If a native wall appears, switch cleanly to the documented **Fallback Plan B** instead of writing fragile hacks.
- **Modular Isolation & Git Branching**: Develop each `0.x.0` milestone on its own feature branch (`feat/v0.2-coalition`, etc.) so a single blocked or cut feature never destabilizes the playable `main` baseline.
