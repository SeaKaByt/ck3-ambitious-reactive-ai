# AGENTS.md — Low-Token Developer Guide (`Realpolitik AI`)

> **Target**: CK3 `1.21.* (Florin)` | **Current Version**: `1.0.0` | **Architecture Rules**: See [DESIGN_PRINCIPLES.md](DESIGN_PRINCIPLES.md).
> **Token Rule**: Never scan the whole vanilla `game/` folder or read unrelated mod files. Use the map below to open ONLY the 1–2 files you need.

---

## 1. Exact Local Paths

| Purpose | Path |
| --- | --- |
| **Live Mod (edit here)** | `C:\Users\user\Documents\Paradox Interactive\Crusader Kings III\mod\ambitious_reactive_ai` |
| **Launcher Descriptor** | `C:\Users\user\Documents\Paradox Interactive\Crusader Kings III\mod\ambitious_reactive_ai.mod` |
| **Git Mirror (`mod/` subdir!)** | `C:\Users\user\.gemini\antigravity\scratch\ck3-ambitious-reactive-ai\mod\` |
| **Vanilla CK3 `1.21.1.1`** | `D:\SteamLibrary\steamapps\common\Crusader Kings III\game\common\` |
| **Game Error Log (check FIRST)** | `C:\Users\user\Documents\Paradox Interactive\Crusader Kings III\logs\error.log` |

> **Repo layout rule**: All mod scripts live under `mod/` inside the git repo (`mod/common/`, `mod/localization/`, `mod/descriptor.mod`). Never mirror into the git repo root.

---

## 2. File Responsibility Map (Open Only What You Need)

| File (under `common/`, `events/`, or `localization/`) | Responsibility |
| --- | --- |
| `confederation_types/arai_coalition_confederation.txt` | **Deprecated / disabled** (commented out in `0.7.0-beta`; replaced by native `arai_coalition_crisis` Situation) |
| `situation/situations/arai_coalition_crisis.txt` | Native CK3 `1.21` Coalition Situation (`arai_coalition_crisis`): Red Hegemon / Gold Hegemon Allies / Blue Coalition Members, `map_mode = participant_groups`, 3 per-group phase `modifier_sets` (`hegemon`, `ally`, `member`) with `_concept` keys, catalysts |
| `situation/catalysts/arai_coalition_catalysts.txt` | Native Situation catalysts driving `arai_coalition_crisis` phase progression |
| `gui/window_arai_coalition_situation.gui` | Dedicated Situation window (auto `SetMapMode('situation')` on show / `'realms'` on hide, zero vanilla GUI overwrite) |
| `story_cycles/arai_coalition_tension_story.txt` | Native Story Cycle tracking `arai_coalition_tension` (0–100), Tension 50/75 warnings, and 100% Coalition Ultimatum trigger |
| `story_cycles/arai_grand_ambition_story.txt` | Native Story Cycle for stateful multi-year AI Grand Ambitions (Consolidator, Dynastic Puppeteer, Coalition Architect) |
| `casus_belli_types/arai_coalition_cb.txt` | `arai_coalition_punitive_war` multi-member Punitive Coalition War CB + 4-tier liberation settlement |
| `character_interactions/arai_coalition_interactions.txt` | Two-way player coalition interactions (`arai_join_coalition_interaction`, `arai_leave_coalition_interaction`) |
| `character_interactions/arai_status_interactions.txt` | Right-click Foreign Intelligence Brief interaction to inspect any ruler's AE, Tension, Grand Ambition, or Paper-Tiger state |
| `decisions/arai_status_decisions.txt` | **Deprecated / disabled** in `v1.0.0` (replaced by native dynamic character modifier tooltips & Situation panel) |
| `on_action/arai_war_coalition_on_actions.txt` | `on_war_won_attacker` per-county AE gain + neighbor opinion + recent conquest tagging; `on_death` 50% AE inheritance |
| `on_action/arai_miv_on_actions.txt` | MIV soft-integration pulse hooks for Paper-Tiger detection and fifth-column vassal funding |
| `on_action/arai_grand_ambition_on_actions.txt` | Grand Ambitions initialization and pulse hooks (up to 20 key Duke+ AI rulers) |
| `scripted_effects/arai_coalition_effects.txt` | `arai_sync_ae_modifiers_effect` (tier 1–3), `arai_evaluate_coalition_against_hegemon_effect`, 4-tier liberation helpers |
| `scripted_effects/arai_miv_effects.txt` | Paper-Tiger detection, vassal appeasement, and fifth-column vassal subsidy effects |
| `scripted_effects/arai_grand_ambition_effects.txt` | Grand Ambition target selection, 180-day agenda operations, and Spymaster intel leak handling |
| `scripted_effects/arai_unlanded_effects.txt` | Skill-vacancy talent migration, exiled claimant bargaining, free-company proxy funding, and 3-stage fair EP3 adventurer AI |
| `scripted_effects/arai_rivalry_effects.txt` | Geopolitical Rivalry establishment, dissolution, and Coalition common-foe reconciliation |
| `scripted_triggers/arai_miv_triggers.txt` | `has_global_variable = miv_is_loaded` dynamic MIV detection with clean vanilla fallback |
| `scripted_triggers/arai_rivalry_triggers.txt` | `arai_are_geopolitical_rivals_trigger`, `arai_in_same_coalition_against_third_trigger`, spark & eligibility triggers |
| `on_action/arai_yearly_on_actions.txt` | Yearly AE decay (`arai_on_yearly_ae_maintenance`), ally withdrawal, dynasty survival vows, opportunism, homeland defense |
| `on_action/arai_rivalry_on_actions.txt` | Yearly Geopolitical Rivalry maintenance (4 exit conditions + organic formation), Option A Uneasy Marriage Alliance (`arai_fragile_marriage_alliance`) escalation, 3 positive balance-of-power mindsets (`arai_seeking_defensive_ally`, `arai_balance_of_power_patron`, `arai_common_foe_entente`), and war-start peace counter reset |
| `on_action/arai_unlanded_on_actions.txt` | Unlanded meritocracy, safe talent leaving, restless claimants, adventurers |
| `on_action/arai_combat_politics_on_actions.txt` | Post-battle defeat/victory vassal politics (era-scaled, wipe/personal command) |
| `scripted_modifiers/z_arai_marriage_modifiers.txt` | Bloodline guarding, title rarity prestige, eugenics, rival houses, Option A Uneasy Marriage Alliance (`arai_fragile_marriage_alliance`) & 3 positive balance-of-power mindsets (`arai_seeking_defensive_ally`, `arai_balance_of_power_patron`, `arai_common_foe_entente`), Grand Ambition marriage steering, player proposal quality gate |
| `script_values/z_arai_maa_values.txt` | Counter-recruiting MaA weights (non-allied neighbors `>= 40%` strength, Grand Ambition weights, zero `00_maa_types.txt` overwrite) |
| `script_values/z_arai_cb_values.txt` | `O(1)` capital-core CB target valuation (`prosperity_level`, `has_special_district`, `1.21` Trade Goods) + Consolidator CB focus |
| `script_values/arai_coalition_values.txt` | Dynamic thresholds (`arai_coalition_min_anchor_strength`, `arai_maa_threat_min_strength`, `arai_battle_scale_threshold`) |
| `script_values/arai_guardian_values.txt` | CK3-accurate guardian scoring (`stat*2 + learning + intellect + same faith/culture + mentor traits`) |
| `scripted_effects/arai_guardian_effects.txt` | `arai_assign_best_guardian_to_child` |
| `modifiers/arai_ai_modifiers.txt` | Core behavioral & AE tier modifiers (`arai_ae_tier_1/2/3`, battle/war/meritocracy modifiers) |
| `modifiers/arai_rivalry_modifiers.txt` | Geopolitical Rivalry stance, Option A Uneasy Marriage Alliance (`arai_fragile_marriage_alliance`), and 3 positive balance-of-power mindsets (`arai_seeking_defensive_ally`, `arai_balance_of_power_patron`, `arai_common_foe_entente`) |
| `modifiers/arai_coalition_v02_modifiers.txt` | Coalition tension (`rising`/`critical`), `arai_containment_pact`, `arai_crushed_coalition` |
| `modifiers/arai_miv_modifiers.txt` | MIV soft-integration modifiers (`fractured_vassals`, `smells_blood`, `fifth_column_backing`) |
| `modifiers/arai_grand_ambition_modifiers.txt` | Grand Ambition postures (`consolidator`, `puppeteer`, `coalition_architect`, `disrupted`, `fortified`) |
| `modifiers/arai_unlanded_modifiers.txt` | Unlanded & adventurer modifiers (`patronized_minister`, `backed_claimant`, `adventurer_warlord_drive`, `funded_proxy_company`) |
| `opinion_modifiers/arai_opinion_modifiers.txt` | `arai_aggressive_expansion_opinion` (stacking), `arai_abandoned_ally_opinion`, `arai_forced_monastic_vows_opinion` |
| `opinion_modifiers/arai_miv_opinion_modifiers.txt` | Fifth-column sponsor/liege opinions and timely liege concession opinions |
| `opinion_modifiers/arai_unlanded_opinion_modifiers.txt` | Minister patronage, claimant goodwill, and adventurer hospitality/expulsion opinions |
| `defines/ai/z_arai_ai_defines.txt` | Targeted `NAI` defines (`PERCENTAGE_INTO_WAR_CHEST = 0.55`, stationing, rejection delay) |
| `game_rules/arai_game_rules.txt` | 13 independent Game Rules in dedicated `arai` tab |
| `events/arai_coalition_events.txt` | Coalition Ultimatum event (`arai_coalition.0001`) |
| `events/arai_grand_ambition_events.txt` | Spymaster Grand Ambition intel leak event (`arai_ambition.0001`) |
| `events/arai_status_events.txt` | **Deprecated / disabled** in `v1.0.0` (replaced by native dynamic character modifier tooltips & Situation panel) |
| `events/arai_unlanded_events.txt` | Retired unlanded popup placeholder (`namespace = arai_unlanded`; background mobility runs in `arai_unlanded_on_actions.txt`) |
| `localization/english/arai_l_english.yml` | Core English loc (**UTF-8 with BOM** required) |
| `localization/simp_chinese/arai_l_simp_chinese.yml` | Core **Traditional Chinese** loc (matches user's `[1.21.1]繁體中文` mod; **UTF-8 with BOM** required) |
| `localization/*/arai_{coalition_v02,miv,grand_ambition,unlanded,status}_l_*.yml` | Pillar-specific EN & Traditional Chinese loc (**UTF-8 with BOM** required, 100% EN/TC key parity) |

---

## 3. CK3 `1.21 (Florin)` Engine Gotchas (Do Not Violate)

- `development_level` was **REMOVED** → use `prosperity_level` (county scope: `40` medium / `60` good / `80` great).
- `has_special_building` was **REMOVED** → use `has_special_district = yes` (province scope).
- `add_building` on `province` scope **FAILS** → must be inside `district` scope (`random_built_regular_district` / `holding_district ?= {}`).
- `tenet_monasticism` → invalid in `1.21`; use native `take_vows_available_trigger = yes` + partition law checks.
- `independent_ruler_opinion` → **IS VALID** in CK3 `1.21.1.1` (use it for AE & Coalition Tension modifiers so foreign independent rulers react without penalizing your own vassals or courtiers!).
- `is_in_faction` → invalid trigger in `1.21`; use `is_a_faction_member = yes`.
- `story_cycle` `root` scope → inside `story_cycles/` `effect_group` and `on_setup`/`on_end`, `root` is the **story** itself, NOT the character! Always save `story_owner` to a scope (e.g., `story_owner = { save_scope_as = ... }`) before referencing character scopes.
- **UTF-8 with BOM**: Save BOTH `.yml` AND `.txt` mod files in UTF-8 with BOM (`EF BB BF`) to keep CK3's `error.log` completely clean.
- **Confederation creation order**: Inside `is_valid_member_character`, always wrap `var:arai_coalition_target` checks in `trigger_if = { limit = { exists = root.var:arai_coalition_target } ... }` so `create_confederation` does not reject the founder before variables are attached!
- **Docs Split**: Keep `WORKSHOP_DESCRIPTION.md` **short & evergreen** (linking to GitHub for details so the user doesn't have to constantly edit Steam Workshop); put all exact numbers, formulas & changelogs in `README.md` on GitHub.

---

## 4. Low-Token 3-Step Dev Workflow

1. **Verify before editing (bounded lookup, max 15 lines)**:
   ```powershell
   # Check live error.log for any arai_ errors first:
   Get-Content "$env:USERPROFILE\Documents\Paradox Interactive\Crusader Kings III\logs\error.log" | Select-String "arai_" | Select-Object -First 15
   # Verify any vanilla CK3 1.21 trigger/effect before using it:
   Select-String "D:\SteamLibrary\steamapps\common\Crusader Kings III\game\common\scripted_triggers\*.txt" -Pattern "<trigger_name>" | Select-Object -First 10
   ```
2. **Edit live mod files** (follow [DESIGN_PRINCIPLES.md](DESIGN_PRINCIPLES.md): native systems first, visible UI + counterplay, event-driven hooks, no flat-number era assumptions). Update both `descriptor.mod` and `../ambitious_reactive_ai.mod` when bumping versions.
3. **Validate & sync to git repo (`mod/`) before finishing**:
   ```powershell
   $m='C:\Users\user\Documents\Paradox Interactive\Crusader Kings III\mod\ambitious_reactive_ai'
   $r='C:\Users\user\.gemini\antigravity\scratch\ck3-ambitious-reactive-ai'
   Get-ChildItem "$m\common" -Filter *.txt -Recurse | ForEach-Object { $o=0;$c=0; Get-Content $_ | ForEach-Object { $s=($_ -split '#',2)[0]; $o+=([regex]::Matches($s,'\{')).Count; $c+=([regex]::Matches($s,'\}')).Count }; if($o -ne $c){ throw "Brace mismatch: $_ ($o/$c)" } }
   if (Get-ChildItem "$m\common" -Filter *.txt -Recurse | Select-String "development_level|has_special_building") { throw "Banned pre-1.21 trigger found!" }
   Get-ChildItem "$m\localization" -Filter *.yml -Recurse | ForEach-Object { $b=[IO.File]::ReadAllBytes($_); if($b[0]-ne 0xEF -or $b[1]-ne 0xBB -or $b[2]-ne 0xBF){ throw "Missing UTF-8 BOM: $_" } }
   robocopy "$m\common" "$r\mod\common" /MIR /NFL /NDL /NJH /NJS | Out-Null
   robocopy "$m\localization" "$r\mod\localization" /MIR /NFL /NDL /NJH /NJS | Out-Null
   Copy-Item "$m\descriptor.mod" "$r\mod\descriptor.mod" -Force
   ```

---

## 5. CK3 `1.21` Engine Gotchas (Verified)

- `is_head_of_faith` is a `landed_title` trigger, NOT `character` (use `NOT = { any_held_title = { is_head_of_faith = yes } }`).
- Never use `ROOT.GetPrimaryTitle.MakeScope.Var(...)` in localization — save title/character scopes and display vars in event `immediate = { ... }`.
- `story_owner` only resolves inside story scope — save to a scope (`save_scope_as`) before entering `any_situation_participant` or nested character loops.
- `ai_potential` on `character_interaction` requires `ai_frequency` or `ai_frequency_by_tier`.
- Dynamic `is_unique = no` Situations need `auto_add_rulers = no`, `auto_add_landless_rulers = no`, `geographical_regions`, and a dedicated `gui/window_*.gui` (copying ONLY lines 1–734 of `window_situation.gui`, stopping before `types Situation`) with `SetMapMode('situation')` on `_show` to auto-paint participant group colors.
- Always check `has_variable` inside `every_situation_participant` bodies if earlier iterations can remove that variable from another participant.
- All `.txt`, `.yml`, and `.gui` files MUST be UTF-8 with BOM (`EF BB BF`); Traditional Chinese goes in `*_l_simp_chinese.yml` with 100% EN/TC key parity.
- **Scope Leakage in `every_*` + `ordered_*`**: `save_scope_as = X` inside `ordered_*` persists across iterations of an enclosing `every_*` loop if a subsequent iteration finds 0 matches! Always execute the effect **directly inside** `ordered_*` with `check_range_bounds = no` AND re-verify `in_diplomatic_range` / `is_allied_to` / neighbor guards inside the called effect.
- **`add_character_modifier = { desc = ..._custom_desc }`**: CK3 automatically renders the base `modifier_key_desc` directly below `_custom_desc` — keep `_custom_desc` to a crisp 1-line dynamic header (e.g., live AE or `[SCOPE.sTitle(...).GetNameNoTier]`) to avoid duplicated prose.
- **Situation `modifier_sets` Future-Phase Labels & `_concept`**: Every `modifier_set` key requires `<key>_concept:0 "[situation|E]"` (otherwise raw `_concept` leaks). Split per-group effects into separate named `modifier_sets` with distinct icons so future-phase previews clearly identify each group despite vanilla's blank `SITUATION_PHASE_PARTICIPANT_GROUP_EFFECTS` preview quirk.
- **Situation Phase `on_start` Scope**: Inside `phases = { my_phase = { on_start = { ... } } }`, `root` is the `situation` scope (not `situation_sub_region`), and `character_interaction` with `ai_frequency_by_tier` also requires `ai_targets`.
