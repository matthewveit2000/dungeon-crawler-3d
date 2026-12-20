# User Feedback Log

> **Status:** `Living document — append-only` (rule `D-045`, see [`AGENTS.md`](../AGENTS.md) §4).
> Every comment, request, bug report or direction the User (Product Owner) gives is recorded here **before** work
> starts, with what was done and what now guards it against regressing. Before changing any system, search this
> log for it and make sure the change keeps every earlier request satisfied. Earlier pre-production alignment
> answers live in [`ALIGNMENT_LOG.md`](ALIGNMENT_LOG.md).

**How to add an entry:** next `FB-###` id, date, the User's words (verbatim or as close as possible), then each
distinct request as its own line with its status (`Done`, `Partial`, `Open`, `Process`), the decision it produced
(`D-###`), and the regression guard (automated test, or the manual check if it cannot be automated).

---

## 2026-11-20

### FB-001 — "Check all PRs is everything merged to main?"
- Process: audited PRs and branches. PR #4 (D-037 animation overhaul) was open. — `Process`

### FB-002 — "Merge it yourself"
- Process: merged PR #4 after confirming CI green and clean mergeability. — `Process`

### FB-003 — "Does deleting other branches lose their history forever? If not delete all merged branches"
- Answered (merged history lives in `main`); the cloud session cannot delete remote branches, so the User was given the steps. — `Process`

### FB-004 — "I want the main gimmick of the game to be a challenge to see if the player can power scale enough by end of the floor. They should always be able to reset their progress to any floor and each floor will ramp up in difficulty so it's important that they get good gear and level up heavily in between floors and not get behind"
- Core gimmick = power-scaling race; floors ramp up in difficulty. — `Done (design)` — `D-038`
- Always able to reset progress to the start of any floor reached. — `Open` (designed, not yet implemented)
- Guard: `D-038` in `AGENTS.md` core rules, `GAME_DESIGN.md` §3.1.

### FB-005 — "Every play through should use the same seed so the layout, loot, etc should be the same if they die and the floor resets"
- Fixed seed; identical layout and loot on every attempt; loot independent of opening order. — `Done` — `D-039`
- Guard: `test_d039_floor_reset_replays_identical_layout_and_loot`, `test_d039_container_loot_does_not_depend_on_open_order`.

### FB-006 — First-person animations: "the battle axe is facing side ways, the sword swings does feel like they are swinging away from the player, the hands are off, the hand is facing the player when casting spells, the bow draw looks off, etc. take a pass at reviewing all animations with a focus on the first person ones … from the perspective of the player. Do this in a branch and give me videos"
- Battleaxe edge forward, both fists on the wraps. — `Done` — `D-040`
- Sword cuts travel out away from the player. — `Done` — `D-040`
- Hands/forearms anatomically placed (arm IK, upper-arm sleeves). — `Done` — `D-040`
- Spell palms face the target. — `Done` — `D-040`
- Bow draw (nock on draw, anchor at cheek, arrow along the sightline). — `Done` — `D-040`
- Third-person animations reviewed (no changes needed). — `Done`
- Guard: `game/tests/test_fp_viewmodel.gd` (6 tests), `test_power_attack_charge_continuity_and_bow_sightline_alignment`; manual: `./scripts/fp-pose-probe.sh`, `./scripts/record-anim-review.sh`.

### FB-007 — "merge to main and then give me the command line to merge my local file"
- Merged; gave `git checkout main` / `git pull origin main` (+ `git stash` for Godot import churn). — `Process`

### FB-008 — "Merge everything"
- Merged PR #6 (D-039) after resolving doc conflicts. — `Process`

### FB-009 — "The game is too dark. Put way more light sources around. Merge everything to main once you're done."
- Denser, brighter torches; corner braziers; room fill lights; brighter ambient/exposure; less fog. — `Done` — `D-041`
- Guard: `test_dungeon_is_dressed_and_lit` (dense torches, braziers).

### FB-010 — "The boss loot room is not accessible even after beating the boss. Also I want the floor to feel larger and more dense."
- Vault access after the boss: not reproducible; vault landmark + self-heal added. — `Done` — `D-042`
- Larger, denser floors. — `Done` (superseded by FB-012) — `D-042`, `D-044`
- Guard: `test_vault_is_walkable_after_boss_defeat`.

### FB-011 — "The boss loot room is still blocked and now I can't leave the room either. Merge once done"
- Boss gates open first on boss death; watchdog opens gates whenever the boss is gone; arena only seals around a living boss; open gates leave all collision layers. — `Done` — `D-043`
- Guard: `test_real_boss_fight_opens_both_gates`, `test_gates_open_even_if_the_boss_vanishes_without_a_death_callback`.

### FB-012 — "Make the world way bigger. The player should not realistically be able to explore even 25% of the map in one run. Space out staircases, boss rooms, etc so they're sparse but so the player can still find them. Make sure this is also noted in your documentation"
- Vast floors (336x336 tiles, ~650 rooms); 25% takes longer than the floor clock allows. — `Done` — `D-044`
- Sparse landmarks (3 stairwells, boss + vault far away, 9 safe rooms), all reachable; compass far-sense. — `Done` — `D-044`
- Documented in `AGENTS.md`, vision, GDD, architecture, changelogs. — `Done`
- Guard: `game/tests/test_vast_floors.gd`.

### FB-013 — "Rings don't equip they just disappear, the game is too easy it should feel very hard at the beginning of floors and easier as the player scales their power in the floor, one handed items should be equipable to both hands (i.e. I should be able to duel wield spells, or have a spell and a shield, etc), the enemies should wonder and should attack at further distances, looting chests and bodies does not work in third person, the mini-map needs to lock onto the player, I want a test mode where I can spawn in anything including enemies, items, rooms, etc. I should able to do all game testing in this mode. Make sure now and going forward all comments I make are logged so they are can be referenced in the future and avoid regressing when making changes."
- Rings disappear instead of equipping. — `Done` — `D-046` — Guard: `test_rings_equip_into_visible_ring_slots_instead_of_vanishing`
- Very hard at the start of a floor, easier as the player scales within it. — `Done` — `D-046` — Guard: `test_floor_starts_very_hard_and_gets_easier_as_the_player_scales`
- Any one-handed item in either hand (dual spells, spell + shield, …). — `Done` — `D-046` — Guard: `test_one_handed_items_go_in_either_hand`
- Enemies wander and engage from further away. — `Done` — `D-046` — Guard: `test_enemies_wander_and_engage_from_further_away`
- Looting chests and bodies works in third person. — `Done` — `D-046` — Guard: `test_looting_works_in_third_person`
- Map locks onto / follows the player (map centred on the player + new corner minimap). — `Done` — `D-046` — Guard: `test_map_and_minimap_are_locked_on_the_player`
- Test Mode: spawn enemies, items, rooms, props; all game testing possible there. — `Done` — `D-047` — Guard: `test_test_mode_can_spawn_anything_and_never_touches_the_real_save`
- Log every comment, now and going forward, and check the log to avoid regressions. — `Done` — `D-045` (this file + `AGENTS.md` §4 rule)

### FB-014 — "The chest and shield have holes in them. i.e. you can see inbetween the wood planks. The enemies get stuck on things. make their path finding better. Replace the rarities with normal RPG rarities. some of the weapons are still facing side ways in FPV. Note that blades face away from the player. Duel welding animations are broken in third person view. The item menu cuts off the side of the screen in some scenarios. maybe when I have too many items. The bow animation is broken in third person. The spell casting animation is broken in third person"
- Chest and shield: no see-through gaps between planks (inner linings / backing board). — `Done` — `D-048` — Guard: manual visual QA (props/gear close-ups)
- Enemies path around walls and props instead of getting stuck (A* + unstick). — `Done` — `D-048` — Guard: `test_enemy_paths_around_walls_to_reach_the_player`, `test_enemy_unsticks_itself_from_props_in_the_way`, `test_enemy_faces_where_it_walks_while_chasing`
- Normal RPG rarities (Common / Uncommon / Rare / Epic / Legendary). — `Done` — `D-048` — Guard: `test_rarities_are_the_normal_rpg_tiers`, `test_old_saves_with_sponsored_items_become_legendary`
- **Standing rule: blades face away from the player in first person** (edge forward, never the flat of a blade sideways at rest). — `Done` — `D-048` — Guard: `test_blades_face_away_from_the_player_at_rest`, `test_battleaxe_edge_faces_forward_at_rest_and_leads_the_chop`
- Dual-wield animations in third person (left blade swings, both on guard). — `Done` — `D-048` — Guard: `test_third_person_dual_wield_swings_the_hand_that_attacks`
- Item (inventory) menu never cuts off the screen side, however many items (cause: Interface Scale shrinking the layout space). — `Done` — `D-048` — Guard: `test_menus_fit_a_720p_screen` (incl. 150 % interface scale with a full bag)
- Bow animation in third person (draw-up clip, aim camera over the shoulder). — `Done` — `D-048` — Guard: `test_third_person_bow_draws_up_and_the_camera_frames_the_aim`
- Spell-casting animation in third person (casting hand thrusts; both for dual spells). — `Done` — `D-048` — Guard: `test_third_person_spells_cast_from_the_hand_holding_them`

### FB-015 — "I want the game to feel like you are constantly discovering new weapons, spells, armor, etc. I don't want generic tiered loot where one tier is the same. I want a large variety of loot with higher rarities having more powerful and unique powers. For now I want all loot to be common but with the ability to level up as you use it and later on we will add more interesting higher rarity loot with more unique and powerful abilities. As you level up loot it should not only come more powerful but it should gain new abilities, i.e. shock may gain the ability to chain to multiple mobs, fire may gain the ability to explode, maybe single hand weapons gain a dash attack and duel wield weapons gain a block, maybe bows gain a slow time on draw, things like this. I want the player to want to invest time into each weapon, skill, etc to see what new abilities they will gain. Same concept goes for enemies I want enemies to be unique like you are always discovering a new interesting enemy. I want enemies to have different levels with each type having a minimum and maximum possible level. We should add a bestiary to the game. Make these changes and document this idea."
- Discovery-driven loot: a large variety of distinct weapons, spells and armor instead of generic tiers (38 items, 21 new models, per-item drop weights). — `Done` — `D-049` — Guard: `test_world_loot_is_all_common_and_varied`, `test_every_gear_item_has_its_own_mastery_track`
- For now all loot drops Common; higher rarities (more powerful, unique powers) come later. — `Done` (higher rarities `Open`, future) — `D-049` — Guard: `test_world_loot_is_all_common_and_varied`
- Item mastery: every item levels up with use, growing stronger and unlocking new abilities (e.g. shock chains, fire explodes, one-handed dash attack, dual-wield block, bow slows time on draw). — `Done` — `D-049` — Guard: `test_mastery_grows_stats_and_unlocks_abilities_with_use`, `test_items_earn_mastery_from_hits_and_kills_in_game`, `test_shock_learns_to_chain_to_multiple_enemies`, `test_fire_learns_to_explode`, `test_one_handed_lunge_and_dual_wield_cross_guard`, `test_bow_learns_to_slow_time_on_full_draw`, `test_axe_bleeds_and_statuses_tick`, `test_item_card_shows_mastery_and_hides_undiscovered_abilities`
- Unique enemies: many distinct enemy types, each with its own minimum/maximum level. — `Done` — `D-049` — Guard: `test_enemy_types_have_level_ranges_and_floors_introduce_new_ones`, `test_spawned_levels_scale_stats_and_replay_identically`, `test_enemy_traits_make_each_type_play_differently`
- Bestiary in game. — `Done` — `D-049` — Guard: `test_bestiary_records_discoveries_and_survives_floor_resets`, `test_bestiary_tab_lists_every_creature_with_unknowns_hidden`
- Document the idea. — `Done` — `D-049` (`GAME_DESIGN.md` §6.1–6.2, `AGENTS.md` core rules, decision log, changelogs)

### FB-016 — "merge to main"
- Merged PR #15 (FB-015 / `D-049`) into `main` after CI passed (merge commit `295f1c7`). — `Process`

### FB-017 — "note that I always want you edit main directly. Just keep good notes so we can back track if needed"
- **Standing rule: work directly on `main`** (no feature branches or pull requests). — `Done` — `D-050`
- Keep good notes for backtracking: new `docs/WORK_LOG.md` (every change with commit SHA(s) and how to revert), plus `CHANGELOG.md` / domain changelogs and this log. — `Done` — `D-050`
- Guard: `AGENTS.md` workflow rule, `docs/ROLES_AND_GOVERNANCE.md` §6, `.cursorrules`, Copilot instructions.

### FB-018 — "You're going to help me brainstorm and document a variety of enemies, items, etc to put in the game. Enemies: As enemies level up their unique abilities should upgrade. (i.e. spells get better, split more time, etc) - I want an enemy that flys towards you and explodes on impact - I want an enemy that splits when you kill it - I want an enemy that casts spells. The enemy should spawn with a couple random spells and its AI should have a way of determining how to use them - I want an enemy that is tanky - I want an enemy throws rocks at you and runs away quickly when you get too close (goblin). Magic tomes: - I want a seeking missle. as it levels up the number of missle increases and as it levels up more each missle gets a different ability - I want a variety of magic tomes that summon mods to fight on your side. As this levels up you can summon higher levels and higher quantities of mobs - I want a spell that puts poinsion on the ground that damages enemies that walk on it - I want a spell that speeds to player up for a period - I want a spell that paralyzes enemies (as it levels up it paralyzes for longer and effects higher power enemies). Items: - I want a one handed weapon called the swift blade that launches the player forward before swinging. As it levels up it goes further and the launch ability has a faster cool down. - I want a two handed axe that knocks enemies back. as it level up it knocks them back further and works on more powerful enemies. I want it noted that a core idea of this game will be to build unique spells, enemies, weapons, areanas, etc so we need to keep the game as flexible as possible. All entities should have a variety of stats that help us manage the abilities (i.e. knockback resistance, poison resistance, fire resistance, mana, stamina, armor, etc). You are the technical lead so I will let you determine how to implement things but I want this noted so we keep it in mind when building the game. Don't edit the game itself just edit the documentation"
- Core architectural principle: keep the game maximally flexible & data-driven for continuously adding unique spells, enemies, weapons, arenas, and hazards; give all entities a rich unified stat & resistance sheet (knockback resistance, poison/fire/frost/shock/paralysis resistance, mana, stamina, armor, power tier, etc.). — `Done (design)` — `D-051` — Guard: `AGENTS.md`, `docs/ARCHITECTURE.md` §3, `docs/GAME_DESIGN.md` §6.3, `docs/CONTENT_CATALOG.md` §1.
- Enemies upgrade their unique abilities as they level up (not just HP/damage). — `Done (design)` / `Open (impl)` — `D-052`
- Planned enemy: Flying exploder (flies at player and explodes on impact, scaling with level). — `Done (design)` / `Open (impl)` — `D-052`
- Planned enemy: Splitter (splits on death; more splits/depth at higher levels). — `Done (design)` / `Open (impl)` — `D-052`
- Planned enemy: Adaptive spellcaster (spawns with 2+ seeded random spells and tactical AI that evaluates when/how to use them; upgrades spells with level). — `Done (design)` / `Open (impl)` — `D-052`
- Planned enemy: Tanky juggernaut (high HP/armor/knockback & CC resistance, scaling defensive abilities). — `Done (design)` / `Open (impl)` — `D-052`
- Planned enemy: Rock-throwing skirmisher goblin (throws rocks from range and sprints away when approached). — `Done (design)` / `Open (impl)` — `D-052`
- Planned magic tome: Seeking Missile (more missiles per level; higher levels give each missile a distinct secondary ability). — `Done (design)` / `Open (impl)` — `D-052`
- Planned magic tomes: Summoning family (summon allied mobs; mastery increases summon level and quantity). — `Done (design)` / `Open (impl)` — `D-052`
- Planned magic tome: Poison Ground (ground hazard zone damaging enemies that walk on it). — `Done (design)` / `Open (impl)` — `D-052`
- Planned magic tome: Haste / Swiftness (temporarily boosts player speed). — `Done (design)` / `Open (impl)` — `D-052`
- Planned magic tome: Paralyze (immobilizes enemies; mastery increases duration and max enemy power/resistance affected). — `Done (design)` / `Open (impl)` — `D-052`
- Planned item: Swift Blade (1H weapon that launches player forward before swinging; mastery increases lunge distance and lowers cooldown). — `Done (design)` / `Open (impl)` — `D-052`
- Planned item: Knockback 2H Axe (heavy 2H axe that knocks enemies back; mastery increases knockback distance and overcomes higher enemy knockback resistance / power tiers). — `Done (design)` / `Open (impl)` — `D-052`
- Documentation-only pass (zero edits to `game/` or `art/`). — `Done`

### FB-019 — "I want a spell that slows enemies, I want a variety of bows that apply different effects on enemies, I want a spell that puts glue on the floor, I want a variety of bombs that do different things, (bombs and potions should be created through a crafting system in the future), I want a spell that erects a temporary wall, I want an ability system for things like becoming enraged, an ability that flings all enemies back, an ability that makes you invonrable for a short periods, etc. I want each floor to have a theme. The theme should drive the vibe of the floor, the enemies, the loot, etc. I want a shield bash attack as it level up the bash does more damage or pushes the enemy back futher or moves the player futher, etc. I want Glock. We need to make sure that unique items feel rare so they don't get boring or overwhelming. They should have low drop rates and high prices. We should have a system for organizing all items, enemies, etc by rarity which drives their spawn rate, price, etc. I want a shield spell that erects a shield in front of the player that only the players spells and arrows can go through. I want a system for mounts and compainions with them being wacky like maybe your companion is a flying bat that smacks people. note everything above. We are not implementing these features this are just ideas for the future. I want you to organize the documentation such that I can word vomit ideas for things I want to add in the future so they won't be lost and so we can build on them and eventually implement them into the game."
- Dedicated Future Ideas Backlog (`docs/IDEAS_BACKLOG.md`) organized for frictionless "word-vomit" idea capture so nothing is lost and ideas can be expanded and promoted to implementation later. — `Done` — `D-053`
- Future spell: Slow enemies. — `Done (logged)` / `Open (future)` — `D-054` (`IDEA-001`)
- Future items: Variety of bows applying different effects on enemies. — `Done (logged)` / `Open (future)` — `D-054` (`IDEA-002`)
- Future spell: Glue on the floor (sticky movement-trap ground hazard). — `Done (logged)` / `Open (future)` — `D-054` (`IDEA-003`)
- Future items & system: Variety of bombs with different effects + Crafting System for bombs and potions. — `Done (logged)` / `Open (future)` — `D-054` (`IDEA-004`, `IDEA-005`)
- Future spell: Temporary wall (erects a physical barrier). — `Done (logged)` / `Open (future)` — `D-054` (`IDEA-006`)
- Future system: Active Ability System (e.g., Enrage, radial knockback fling, brief invulnerability, etc.). — `Done (logged)` / `Open (future)` — `D-054` (`IDEA-007`)
- Future world pillar: Floor Themes (each floor has a theme driving vibe/visuals, enemies, loot, hazards). — `Done (logged)` / `Open (future)` — `D-054` (`IDEA-008`)
- Future combat mechanic: Shield Bash attack that scales with level (more damage, further enemy pushback, further player lunge, etc.). — `Done (logged)` / `Open (future)` — `D-054` (`IDEA-009`)
- Future weapon (DCC goofy payload): Glock. — `Done (logged)` / `Open (future)` — `D-054` (`IDEA-010`)
- Future economy/organization system: Unified Rarity & Scarcity System across items, enemies, etc. driving spawn/drop rates and prices so unique items stay rare (low drop rates, high prices) and exciting. — `Done (logged)` / `Open (future)` — `D-054` (`IDEA-011`)
- Future spell: One-way front shield barrier (blocks enemy attacks/projectiles while allowing only the player's spells and arrows to pass through). — `Done (logged)` / `Open (future)` — `D-054` (`IDEA-012`)
- Future system: Wacky Mounts & Companions (e.g., a flying bat companion that smacks enemies). — `Done (logged)` / `Open (future)` — `D-054` (`IDEA-013`)
- Documentation-only pass (zero edits to `game/` or `art/`). — `Done`

### FB-020 — "Implement these changes all in one refactor. make sure it makes now changes to how the game plays."
- Implement all proposed architectural refactor upgrades in one cohesive pass with **zero changes to how the game plays** (same seeds, layouts, visuals, combat feel, loot, prices, animations, and passing test/visual QA baselines): — `Done` — `D-055`
  1. Unified `EntityStats` + `StatusComponent` (shared stat & resistance sheet for player, enemies, bosses, and future summons/companions, plus shared power-vs-resistance resolution).
  2. Modular `CombatActor` architecture for `EnemyActor` (faction support, pluggable `ActorLocomotion`, pluggable `ActorBrain` incl. utility-scoring readiness, data-driven `AbilityScaling` tiers).
  3. Reusable world combat primitives (`GroundZone`, `Barrier`, `AbilityExecutor`, `CombatResolver`) extracted out of `main.gd`, plus `ViewmodelRig` extracted cleanly out of `player_controller.gd`.
  4. First-class `FloorTheme` & `RarityTable` data packs (`rarities.json`, `themes.json`, `abilities.json`) + modular folder-capable `DataLoader`, driving `DungeonBuilder` and `LootGenerator`/`DungeonGenerator`/`TestModePanel` with 100% identical runtime output.
- Guard: Full 5-layer `./scripts/run-tests.sh` green (**20 scripts, 116/116 tests, 135,916 assertions** — all 109 existing tests unchanged + 7 new tests in `game/tests/test_architecture_refactor_d055.gd`) + live Player-POV Visual QA (`01`–`06`, `09_corridor`) & tri-view `./scripts/fp-pose-probe.sh` motion inspection (`D-028`).

### FB-021 — "Note that I always want you to give me the command to sync my local folder with github after an edit. If a branch is used I want the command to sync to the branch"
- **Standing rule: Always include the exact local GitHub sync command after every edit** (for `main`, or for the specific branch if a branch is used). — `Done` — `D-056`
- Guard: `AGENTS.md` §2 & §3, `docs/ROLES_AND_GOVERNANCE.md` §6, `docs/DECISION_LOG.md` (`D-056`).


## 2026-11-21

### FB-022 — Feedback round (13 requests)
> "Enemies seem to have their life completely go away at around half health. I want way more enemies but make them less powerful to keep it scaled. Lets fully remove all direct references to dungeon crawler carl. The only thing I want kept is the dark atmosphere with goofy enemies and themes. Get rid of all references to it being a show to the syndicate, etc. I want a hot bar for weapons and consumables. enemies seem to walk in a stairstep pattern towards me. they should walk straight towards me unless it is part of their character (i.e. evading, running way, etc). I want each item to tell me what has to happen to level it up. I want a list of all temporary status effects on the player to be visable with count downs. I want an easy way to power scale the game. I'm thinking every entity, item, etc should have a scaling number that we can move up or down to scale it correctly. Consumable, ingredients, etc should stack in your inventory. When buying/selling stackable items you should be able to set the amount you want to buy/sell. Saferooms should have maps of the surrounding area, it should update the players map showing them points of interest, treasure, etc. All items should have a level 1 ability. Make boss fights more common"
> Follow-up in the same round: "in addition to my comments earlier I want damage over time to be more visable"
- Enemy health bars emptied at ~half health (cause: billboarded bar quads ignore scale, so the fill only slid sideways). Now one shader-drawn bar reads the exact ratio. — `Done` — `D-057` — Guard: `test_enemy_health_bar_drains_exactly_with_health`
- Way more enemies, each less powerful to keep it scaled (2.5× count; ~0.42× health, ~0.55× damage, ~0.45× xp/gold; spawned only near the player). — `Done` — `D-057` — Guard: `test_floors_have_far_more_but_weaker_enemies`, `test_enemies_are_created_only_near_the_player`
- Fully remove direct *Dungeon Crawler Carl* references; keep only the dark atmosphere with goofy enemies and themes; no show / Syndicate / sponsors. — `Done` (game, data, art, living docs; append-only history logs keep their records) — `D-057` — Guard: `test_no_tv_show_or_sponsor_theme_left_in_the_game`, `test_old_saves_with_renamed_items_still_load`
- Hotbar for weapons and consumables (keys 1–8, assign from the inventory). — `Done` — `D-057` — Guard: `test_hotbar_equips_weapons_and_uses_consumables`
- Enemies walk straight at the player instead of stair-stepping, unless it's their character (string-pulled paths; ranged kiting/fleeing unchanged). — `Done` — `D-057` — Guard: `test_enemies_walk_straight_at_the_player_across_open_ground`, `test_paths_are_string_pulled_into_straight_lines` (+ FB-014 pathfinding guards)
- Each item tells you what has to happen to level it up. — `Done` — `D-057` — Guard: `test_every_item_says_how_to_level_it_and_has_a_level_one_ability`
- Visible list of all temporary status effects on the player with countdowns. — `Done` — `D-057` — Guard: `test_status_effects_are_listed_with_countdowns`
- Easy power-scaling: a scaling number on every entity, item, etc. (`data/balance.json` globals × floor `power_scale` × per-enemy/per-item `power_scale`). — `Done` — `D-057` — Guard: `test_power_scale_knobs_scale_entities_and_items`
- Consumables, ingredients, etc. stack in the inventory (8 new consumables/ingredients with Blender models). — `Done` — `D-057` — Guard: `test_consumables_and_ingredients_stack_and_trade_in_any_amount`
- Buy/sell any amount of a stack at vendors (quantity box, −/+/Max). — `Done` — `D-057` — Guard: same test
- Safe rooms have maps of the surrounding area that update the player's map with points of interest and treasure (and champion lairs, landmarks). — `Done` — `D-057` — Guard: `test_safe_rooms_reveal_the_surrounding_area_and_points_of_interest`, `test_interactive_chest_area_map_vendor_and_audit_console_shortcuts`
- All items have a level-1 ability. — `Done` — `D-057` — Guard: `test_every_item_says_how_to_level_it_and_has_a_level_one_ability`
- Boss fights more common (champion lairs: titled mini-bosses with a boss health bar, roar, enrage and guaranteed loot). — `Done` — `D-057` — Guard: `test_champion_lairs_make_boss_fights_common`
- Damage over time more visible (burning / bleeding / poison / frost effects on the body, coloured tick numbers, status line under the name, DoT-coloured health bar). — `Done` — `D-057` — Guard: `test_damage_over_time_shows_numbers_effects_and_a_status_line`
- Regression check: the FB-013 guard "very hard at the start of a floor, easier as you scale" now measures a typical pack (two weak draugr ≈ the old single draugr; three overwhelm a fresh player) and still requires the same pack to become clearly easier once scaled. — `Done` — Guard: `test_floor_starts_very_hard_and_gets_easier_as_the_player_scales`

### FB-023 — "merge to main. you should always automatically merge to main unless I tell you to create a branch"
- Merged the FB-022 work (branch `claude/adoring-pascal-57hgro`) into `main`. — `Done` — `D-058`
- **Standing rule (reaffirms `D-050`):** always land work on `main` automatically, even when a tool or session starts on a branch; only keep work on a separate branch when the User explicitly asks for one. — `Done` — `D-058` — Guard: `AGENTS.md` §2, `docs/ROLES_AND_GOVERNANCE.md` §6

### FB-024 — "Note that you should always give me commands broken out by line item in the same code block so that I can just copy and paste the entire thing into the command line"
- **Standing rule:** every set of commands for the User goes in ONE code block, one command per line, so the whole block can be pasted into the terminal at once (PowerShell-friendly: no `&&`). — `Done` — `D-059` — Guard: `AGENTS.md` §2, `docs/ROLES_AND_GOVERNANCE.md` §6

### FB-025 — "There still appears to be remainders of our old rarity system. I want each weapon, spell, item, enemy, room, etc to have an assigned rarity. Basically everything that is procedurally generated in the game should have a rarity. Rarity is how we will assign spawn rates for everything. More powerful items, enemies, etc will have greater rarities. Higher rarity things will become more common on lower floors. Lower rarity items should have lower level ceilings and less abilities. once a weapon, armor, etc (non-stackable item) is received it should be pulled from the loot pool so players don’t receive duplicate items." (aligned via `/grill-me`)
- Remove old rarity remainders (random rarity rolling, prefixes/suffixes, random legendary effects, common-only lock, `floor_mult` on item stats/values, ad-hoc per-item `drop_weight` / per-enemy `spawn_weight`). — `Done` — `D-060` (`test_no_old_rarity_remainders_exist`, `test_inherent_rarity_and_fixed_base_value_across_floors`)
- Assign inherent RPG rarity (`common` / `uncommon` / `rare` / `epic` / `legendary`) to every procedurally generated thing: all items (weapons, spells, shields, armor, accessories, consumables, ingredients), enemies, combat room variants, chest tiers, traps, and room props/dressing. — `Done` — `D-060` (`test_everything_procedurally_generated_has_assigned_rarity`)
- Rarity weights drive spawn rates across the game; stronger items/enemies/rooms have higher rarities, and higher rarities become more common on deeper floors (with source boosts for rare chests, champions, bosses, and vaults). — `Done` — `D-060` (`test_higher_rarities_become_more_common_on_deeper_floors`, `test_rarity_table_floor_theme_and_modular_data_loader`)
- Mastery level ceilings & ability counts scale by rarity (`common`: Lv 3 / 1–2, `uncommon`: Lv 5 / 2–3, `rare`: Lv 7 / 3–4, `epic`: Lv 9 / 4–5, `legendary`: Lv 10 / 5–6; all keep a Lv 1 ability). — `Done` — `D-060` (`test_lower_rarities_have_lower_mastery_ceilings_and_fewer_abilities`, `test_every_item_says_how_to_level_it_and_has_a_level_one_ability`)
- Pull owned non-stackable items from the loot & vendor pools (including starting gear); selling returns an item to the pool; Floor-Entry Snapshots save/restore ownership; exhausted rarity pools step downward then fall back to consumables/ingredients + gold. — `Done` — `D-060` (`test_owned_non_stackables_are_pulled_from_loot_and_vendor_pools`, `test_d039_container_loot_does_not_depend_on_open_order`)

### FB-026 — "I want a google sheet file maintained with comprehensive information on this game. things like mobs, weapons, items, rooms, etc should all have dedicated tabs in the sheets file. I want a comment box where I can request changes. Occasionally, I’ll ask you to implement the changes I requested in the file which you will make and then clear the comment field. the above are my thoughts but you’re the technical lead so you decide how to structure this. You decide the most useful way of implementing this. start by asking questions to align"
- Maintain a comprehensive Google Sheet with dedicated live-game tabs (`Overview & Requests`, `Weapons & Shields`, `Spells`, `Armor & Accessories`, `Consumables & Ingredients`, `Item Mastery Tracks`, `Enemies & Bosses`, `Rooms, Chests & Props`, `Rarities & Loot Odds`, `Player & Progression`, `Balance & Knobs`, `World & Floors`, `Completed Log`), with repo `game/data/*.json` as source of truth. — `Done` — `D-061` (`scripts/test-sync-game-sheet.py::test_builds_all_13_tabs_with_complete_game_coverage`)
- Every row on every data tab has a `Change Request` column plus a `General Requests` table on `Overview & Requests`; syncing preserves unread `Change Request` comments by stable row ID, and implementing requests clears the comment cell and logs a 1-line receipt in `Completed Log`. — `Done` — `D-061` (`scripts/test-sync-game-sheet.py::test_preserves_unread_change_requests_and_completed_log_across_sync`)
- Save the Sheet ID in the repo (`docs/GAME_SHEET.json`) and establish a standing rule (`AGENTS.md` §4) + repeatable script (`scripts/sync-game-sheet.py`) so future sessions automatically keep the sheet synced after editing game data. — `Done` — `D-061` (`scripts/test-sync-game-sheet.py::test_formatting_requests_cover_all_tabs`)

## 2026-12-20

### FB-027 — "Let’s start by fixing the character and mobs. They need to look much better. Start by reviewing each one and recommending the highest value ways of making them look better. Send me images of each one followed by your recommendationss"
- Review all characters and mobs with individual images and highest-value visual upgrade recommendations. — `In Progress`
- Overhaul character and mob visuals so they look dramatically better (pending approval of recommendations). — `Open`
