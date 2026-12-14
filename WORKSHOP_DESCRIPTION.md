[h1]Ambitious & Reactive AI (v2.0.1 — EU4 Coalition & Native Rules Overhaul)[/h1]
[b]Make CK3 AI rulers, allies, vassals, and unlanded courtiers think and act strategically — built on CK3 1.21 native engine systems, with ZERO cheats, ZERO .gui overwrites, and 11 independent Game Rules in their own dedicated tab.[/b]

Vanilla CK3 AI is often too passive: rulers casually give away genius kinsmen in matrilineal marriages, let unrelated foreign lowborns marry noble daughters for zero benefit, never recruit counter-units against your Men-at-Arms spam, ignore high-value trade-good centers, never form real defensive coalitions against rapid conquerors, and treat capable unlanded courtiers like disposable tools.

[b]Ambitious & Reactive AI (ARAI)[/b] upgrades AI behavior purely through native CK3 1.21 scripts and engine systems — no free gold, no free troops, no artificial stat buffs.

[h2]What's New in v2.0.0 – v2.0.1[/h2]
[list]
[*] [b]Brand-New EU4-Style Aggressive Expansion (AE) × Native CK3 1.21 Confederation Coalitions[/b]: Replaced static size-based alliances with true conquest-driven AE (visible on your character sheet at 20 / 40 / 70+ AE), stacking neighbor AE opinion hits, instant coalition formation on conquest victory using CK3 1.21's native defensive [i]Confederation[/i] system (attacking 1 member pulls in the whole coalition; 3rd-party wars never drag them in), full EU4 counterplay (truces, alliances, improving opinion to +25, yearly decay, and succession reset), and clear interface alerts!
[*] [b]Full Native-Rule Audit & CK3 1.21 Engine Fixes (v2.0.1)[/b]: Replaced removed pre-1.21 triggers with native CK3 1.21 [i]prosperity_level[/i] and [i]has_special_district[/i] (zero error.log lines!). Dynasty Survival now checks actual Partition succession laws and native [i]take_vows_available_trigger[/i] with real piety/opinion costs; Unlanded Talent migration never breaks marriages, wards, dynasties, or heirs; Auto-Guardians use CK3's true education formula (same faith/culture priority, Genius/Intelligent traits, primary stat × 2 + Learning, avoiding toxic traits); Ally Withdrawal respects war score (<50%) & family/friend ties and pays real Prestige/Opinion penalties; Counter-MaA ignores allies and trivial neighbors; Post-Battle Politics scales dynamically with realm strength; CB valuation uses fast O(1) capital-core checks; War Chest balanced to 0.55 for healthy peacetime growth.
[/list]

[h2]Core Features (All Toggleable in the Dedicated "Ambitious & Reactive AI" Game Rules Tab)[/h2]
[list]
[*] [b]EU4-Style AE & Anti-Hegemon Coalitions (包圍網)[/b]: Offensive conquests generate visible Aggressive Expansion (AE). At 40+ AE, hostile non-allied, non-truced neighbors unite into a native defensive Confederation strictly against the hegemon — dissolving automatically once AE cools below 25 or diplomacy/truces break it apart.
[*] [b]Dynastic Ambition, Realistic Marriage Politics & Proposal Quality Gate[/b]: AI protects male dynasty members, congenital-trait kinsmen, and talented courtiers from casual matrilineal poaching, while allowing realistic exceptions for landed female ruler/heir consort matches and non-linear Title Rarity prestige draws (Duke +5, King +15, Emperor +30, Hegemon +40). Stops AI from spamming absurd mediocre marriage offers at players.
[*] [b]Reactive Counter-Recruiting Men-at-Arms AI[/b]: AI scans war enemies, rivals, and threatening non-allied neighbors (≥40% strength) and dynamically recruits counter-regiments without hurting Siege Weapon ratios. Works automatically with third-party unit packs!
[*] [b]Contested High-Value Prizes & CK3 1.21 Trade-Good Resource Wars[/b]: Fast capital-core valuation makes AI covet special buildings/mines, high-development centers, fertile farmlands/floodplains, wealthy realms, luxury Trade Goods (Gold, Silver, Gems, Silk, Spices, Jade, Ivory, Jewelry), and missing strategic military goods (Iron & Horses) — while defenders fight with heightened resolve.
[*] [b]AI Eugenics & CK3-Accurate Smart Guardian Assignment[/b]: AI values Genius/Herculean/Beautiful traits in marriage, avoids negative genetic traits, and assigns guardians weighted by Primary Stat × 2 + Learning + Intellect + Same Faith/Culture + Mentor traits.
[*] [b]Realistic Ally Self-Preservation[/b]: Allies pulled into secondary offensive wars (<50% war score, non-family/non-friend) withdraw if their own homeland is attacked or they fall into tier-scaled bankruptcy — paying real -150 Prestige and -30 opinion penalties.
[*] [b]Dynasty Survival (Anti-Partition)[/b]: Smart/ambitious AI rulers under Partition succession whose faith permits monastic vows encourage compliant spare sons to take vows (paying piety & opinion costs).
[*] [b]Era-Scaled Post-Battle Vassal Politics & Opportunism[/b]: Wartime army wipes or major defeats under personal command shake vassal loyalty, while decisive victories reinforce authority (scaled dynamically to realm strength). Healthy AI pounces on weakened neighbors; indebted/multi-front AI stays cautious.
[*] [b]Unlanded Ambition & Meritocracy[/b]: Valued unlanded councillors and knights gain prestige and reputation; idle single unappreciated talents may depart for wealthier patrons (never breaking families, wards, or dynasties); restless claimants flee to rival courts; strong landless adventurers push to conquer land.
[*] [b]Smarter Economy, Stationing & Intrigue[/b]: Focuses building spend on top-scoring buildings, stations MaA in highest Damage/Toughness provinces, balances war chest (0.55) with peacetime investment, and plots more actively.
[*] [b]Optional Player QoL — Smart Auto-Assign Court Guardians[/b]: Automatically matches unassigned children (age 6–15) in your court with the best faith/culture-safe, intellect-weighted guardian (defaults to [i]Non-Heir Children Only[/i]; toggleable to All or Off).
[/list]

[h2]Strongly Recommended Companion Mods & Collection[/h2]
[b]One-Click Steam Collection:[/b] [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3855621142]Strategic & Immersive CK3 (1.21 Florin)[/url]
[list]
[*] [b]More Interactive Vassals (MIV)[/b] (Workshop ID: 2712590542) — MIV lets vassals choose to join wars, stay neutral, or switch sides; ARAI makes rulers, allies, dynasties, and unlanded talents think strategically.
[*] [b]Smart Building Conversion[/b] — Our companion QoL mod that preserves building levels when using CK3's native Replace Building button!
[/list]

[b]Load Order with More Interactive Vassals:[/b]
[olist]
[*] More Interactive Vassals
[*] [b]Ambitious & Reactive AI[/b] [i](place BELOW MIV so ARAI's reactive counter-recruiting weights take priority cleanly)[/i]
[/olist]

[h2]Compatibility & Languages[/h2]
[list]
[*] [b]CK3 Version[/b]: 1.21.* (Florin) — zero error.log errors verified!
[*] [b]Zero .gui overwrites[/b]: 100% compatible with UI mods.
[*] [b]Zero 00_maa_types.txt / CB file overwrites[/b]: Compatible with unit packs & most overhauls.
[*] [b]Languages[/b]: English & Traditional Chinese (繁體中文).
[/list]

[h2]Open Source & Feedback[/h2]
GitHub Repository: https://github.com/SeaKaByt/ck3-ambitious-reactive-ai
This is a community-driven project — please share your balance feedback, compatibility reports, and strategic AI ideas in the comments or on GitHub!
