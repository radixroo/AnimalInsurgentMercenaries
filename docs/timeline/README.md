# Timeline

The implementation plan for Animal Insurgent Mercenaries, broken into units of work. Each file in this folder is one
task, written from [TEMPLATE.md](TEMPLATE.md) and derived from the design docs in [`docs/`](../README.md).

## How to use it

- **The numeric prefix is precedence.** Every task's prerequisites have a strictly lower number, so any unfinished task
  with the lowest number can be started without waiting on anything else.
- **Tasks that share a number are independent** and can be worked in parallel.
- **Pick up work** by taking the lowest-numbered task nobody has claimed. Its *Prerequisites* section lists only the
  tasks it directly builds on; its *Acceptance Criteria* say when it is done.
- **Adding a task:** give it a number one higher than its highest-numbered prerequisite, name the file
  `NN-title-in-kebab-case.md` to match its `# Title`, and add it to the tables and the diagram below.

## Task types

| Type | Meaning | Count |
|---|---|---|
| **Programming** | Writing the code that puts the feature in the mod. | 33 |
| **Asset** | Art or copy needed to present a feature (textures, models, lang text). | 6 |
| **Config** | Data/resource files the code or players consume (tags, recipes, models, loot tables, config defaults). | 4 |
| **Integration** | Project and tooling changes needed before code or config work (Gradle, versions, Mixin). | 2 |

## Dependency overview

The 45 tasks grouped into work areas. An arrow means tasks in the lower area build on tasks in the upper one; arrows
already implied through another area are left out (for example, art also feeds the board, Broker and overlay, via
*Items and tags*). Levels show which precedence numbers each area spans. Areas overlap in time — use the task numbers,
not this chart, to pick the next task.

```mermaid
flowchart TB
  setup["Project setup<br/><small>2 tasks · levels 01–02</small>"]
  art["Art assets<br/><small>5 tasks · level 01</small>"]
  core["Core data, config, networking, clock<br/><small>8 tasks · levels 02–06</small>"]
  items["Items and tags<br/><small>3 tasks · levels 03–04</small>"]
  board["Mercenary Board and pinning<br/><small>4 tasks · levels 04–06</small>"]
  broker["Broker<br/><small>3 tasks · levels 03–06</small>"]
  merc["Merc core: Pillager and Vindicator<br/><small>6 tasks · levels 06–08</small>"]
  book["Job Book data and actions<br/><small>2 tasks · levels 05–08</small>"]
  types["Evoker, Witch, Ravager<br/><small>3 tasks · level 09</small>"]
  life["Grace, dismissal, blacklist<br/><small>3 tasks · levels 08–09</small>"]
  finish["Arrival, desertion, overlay, Job Book screen<br/><small>4 tasks · level 10</small>"]
  polish["Lang review and balance<br/><small>2 tasks · level 11</small>"]

  setup --> core
  art --> items
  core --> items
  items --> board
  board --> broker
  items --> merc
  board --> book
  merc --> book
  merc --> types
  book --> life
  life --> finish
  types --> finish
  broker --> polish
  finish --> polish

  classDef area fill:#eef2ff,stroke:#4338ca,color:#1e1b4b
  classDef art fill:#fce7f3,stroke:#be185d,color:#3b0a22
  class setup,core,items,board,broker,merc,book,types,life,finish,polish area
  class art art
```

<details>
<summary><strong>Full task graph</strong> (every task and direct prerequisite)</summary>

Arrows point from a prerequisite to the task that needs it; arrows already implied by a longer path are omitted, so
each task's *Prerequisites* section can list more than its arrows show. Dashed arrows are optional (the screens fall
back to plain panels without the background art). The three hired types share all their prerequisites and dependents,
so they are drawn as one box.

```mermaid
flowchart TB
  t01_broker_texture["01 · Broker Texture"]
  t01_item_textures["01 · Item Textures"]
  t01_mercenary_board_model_and_texture["01 · Mercenary Board Model and Texture"]
  t01_mercenary_overlay_textures["01 · Mercenary Overlay Textures"]
  t01_project_setup["01 · Project Setup"]
  t01_screen_background_textures["01 · Screen Background Textures"]
  t02_contract_domain_model["02 · Contract Domain Model"]
  t02_mixin_setup["02 · Mixin Setup"]
  t02_network_payload_infrastructure["02 · Network Payload Infrastructure"]
  t02_registry_scaffolding["02 · Registry Scaffolding"]
  t02_server_config["02 · Server Config"]
  t03_broker_entity["03 · Broker Entity"]
  t03_entity_type_tags["03 · Entity Type Tags"]
  t03_job_book_and_contract_items["03 · Job Book and Contract Items"]
  t03_mercenary_saved_data["03 · Mercenary Saved Data"]
  t04_contract_service["04 · Contract Service"]
  t04_item_tags_and_models["04 · Item Tags and Models"]
  t04_mercenary_board_block["04 · Mercenary Board Block"]
  t05_board_menu_and_screen["05 · Board Menu and Screen"]
  t05_broker_spawning_and_lifecycle["05 · Broker Spawning and Lifecycle"]
  t05_debug_commands["05 · Debug Commands"]
  t05_job_book_snapshot["05 · Job Book Snapshot"]
  t05_mercenary_board_data_files["05 · Mercenary Board Data Files"]
  t06_broker_trading["06 · Broker Trading"]
  t06_contract_clock["06 · Contract Clock"]
  t06_mercenary_framework["06 · Mercenary Framework"]
  t06_pinning_and_cancellation["06 · Pinning and Cancellation"]
  t07_mercenary_death_and_orphans["07 · Mercenary Death and Orphans"]
  t07_mercenary_factions["07 · Mercenary Factions"]
  t07_mercenary_orders["07 · Mercenary Orders"]
  t07_mercenary_weapons["07 · Mercenary Weapons"]
  t08_grace_effects["08 · Grace Effects"]
  t08_job_book_server_actions["08 · Job Book Server Actions"]
  t08_mercenary_targeting["08 · Mercenary Targeting"]
  t09_blacklist_and_pvp_targeting["09 · Blacklist and PvP Targeting"]
  t09_dismissal["09 · Dismissal"]
  t10_desertion["10 · Desertion"]
  t10_job_book_screen["10 · Job Book Screen"]
  t10_mercenary_arrival["10 · Mercenary Arrival"]
  t10_mercenary_overlay_layer["10 · Mercenary Overlay Layer"]
  t11_balance_pass["11 · Balance Pass"]
  t11_lang_copy_review["11 · Lang Copy Review"]
  subgraph g09_hired_types["09 · Remaining merc types"]
    direction LR
    t09_hired_evoker_and_vex["Hired Evoker and Vex"]
    t09_hired_witch["Hired Witch"]
    t09_hired_ravager["Hired Ravager"]
  end

  t08_mercenary_targeting --> g09_hired_types
  t01_project_setup --> t02_contract_domain_model
  t01_project_setup --> t02_mixin_setup
  t01_project_setup --> t02_network_payload_infrastructure
  t01_project_setup --> t02_registry_scaffolding
  t01_project_setup --> t02_server_config
  t01_broker_texture --> t03_broker_entity
  t02_registry_scaffolding --> t03_broker_entity
  t02_server_config --> t03_broker_entity
  t02_registry_scaffolding --> t03_entity_type_tags
  t01_item_textures --> t03_job_book_and_contract_items
  t02_registry_scaffolding --> t03_job_book_and_contract_items
  t02_server_config --> t03_job_book_and_contract_items
  t02_contract_domain_model --> t03_mercenary_saved_data
  t02_server_config --> t03_mercenary_saved_data
  t03_mercenary_saved_data --> t04_contract_service
  t03_job_book_and_contract_items --> t04_item_tags_and_models
  t02_registry_scaffolding --> t04_mercenary_board_block
  t03_mercenary_saved_data --> t04_mercenary_board_block
  t01_screen_background_textures -.-> t05_board_menu_and_screen
  t02_network_payload_infrastructure --> t05_board_menu_and_screen
  t04_contract_service --> t05_board_menu_and_screen
  t04_item_tags_and_models --> t05_board_menu_and_screen
  t04_mercenary_board_block --> t05_board_menu_and_screen
  t03_broker_entity --> t05_broker_spawning_and_lifecycle
  t04_mercenary_board_block --> t05_broker_spawning_and_lifecycle
  t04_contract_service --> t05_debug_commands
  t02_network_payload_infrastructure --> t05_job_book_snapshot
  t03_job_book_and_contract_items --> t05_job_book_snapshot
  t04_contract_service --> t05_job_book_snapshot
  t01_mercenary_board_model_and_texture --> t05_mercenary_board_data_files
  t04_mercenary_board_block --> t05_mercenary_board_data_files
  t03_job_book_and_contract_items --> t06_broker_trading
  t05_broker_spawning_and_lifecycle --> t06_broker_trading
  t05_debug_commands --> t06_broker_trading
  t05_debug_commands --> t06_contract_clock
  t03_entity_type_tags --> t06_mercenary_framework
  t05_debug_commands --> t06_mercenary_framework
  t05_board_menu_and_screen --> t06_pinning_and_cancellation
  t06_mercenary_framework --> t07_mercenary_death_and_orphans
  t02_mixin_setup --> t07_mercenary_factions
  t06_mercenary_framework --> t07_mercenary_factions
  t06_mercenary_framework --> t07_mercenary_orders
  t04_item_tags_and_models --> t07_mercenary_weapons
  t06_mercenary_framework --> t07_mercenary_weapons
  t06_contract_clock --> t08_grace_effects
  t07_mercenary_orders --> t08_grace_effects
  t05_job_book_snapshot --> t08_job_book_server_actions
  t06_pinning_and_cancellation --> t08_job_book_server_actions
  t07_mercenary_orders --> t08_job_book_server_actions
  t07_mercenary_factions --> t08_mercenary_targeting
  t07_mercenary_orders --> t08_mercenary_targeting
  t08_job_book_server_actions --> t09_blacklist_and_pvp_targeting
  t08_mercenary_targeting --> t09_blacklist_and_pvp_targeting
  t08_job_book_server_actions --> t09_dismissal
  t08_mercenary_targeting --> t09_dismissal
  g09_hired_types --> t10_desertion
  t06_contract_clock --> t10_desertion
  t08_grace_effects --> t10_job_book_screen
  t09_dismissal --> t10_job_book_screen
  g09_hired_types --> t10_mercenary_arrival
  t06_pinning_and_cancellation --> t10_mercenary_arrival
  g09_hired_types --> t10_mercenary_overlay_layer
  t01_mercenary_overlay_textures --> t10_mercenary_overlay_layer
  t08_job_book_server_actions --> t10_mercenary_overlay_layer
  t06_broker_trading --> t11_balance_pass
  t09_blacklist_and_pvp_targeting --> t11_balance_pass
  t10_desertion --> t11_balance_pass
  t10_job_book_screen --> t11_balance_pass
  t10_mercenary_arrival --> t11_balance_pass
  t10_mercenary_overlay_layer --> t11_balance_pass
  t06_broker_trading --> t11_lang_copy_review
  t10_job_book_screen --> t11_lang_copy_review
  t10_mercenary_arrival --> t11_lang_copy_review

  classDef programming fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3a
  classDef asset fill:#fce7f3,stroke:#be185d,color:#3b0a22
  classDef config fill:#dcfce7,stroke:#15803d,color:#0a2e16
  classDef integration fill:#fef3c7,stroke:#b45309,color:#3a2104
  class t02_contract_domain_model,t02_network_payload_infrastructure,t02_registry_scaffolding,t02_server_config,t03_broker_entity,t03_job_book_and_contract_items,t03_mercenary_saved_data,t04_contract_service,t04_mercenary_board_block,t05_board_menu_and_screen,t05_broker_spawning_and_lifecycle,t05_debug_commands,t05_job_book_snapshot,t06_broker_trading,t06_contract_clock,t06_mercenary_framework,t06_pinning_and_cancellation,t07_mercenary_death_and_orphans,t07_mercenary_factions,t07_mercenary_orders,t07_mercenary_weapons,t08_grace_effects,t08_job_book_server_actions,t08_mercenary_targeting,t09_blacklist_and_pvp_targeting,t09_dismissal,t09_hired_evoker_and_vex,t09_hired_ravager,t09_hired_witch,t10_desertion,t10_job_book_screen,t10_mercenary_arrival,t10_mercenary_overlay_layer programming
  class t01_broker_texture,t01_item_textures,t01_mercenary_board_model_and_texture,t01_mercenary_overlay_textures,t01_screen_background_textures,t11_lang_copy_review asset
  class t03_entity_type_tags,t04_item_tags_and_models,t05_mercenary_board_data_files,t11_balance_pass config
  class t01_project_setup,t02_mixin_setup integration
```

Colors: blue = programming, pink = asset, green = config, amber = integration.

</details>

## Tasks by level

### Level 01 — Foundations and art

| Task | Type | Delivers |
|---|---|---|
| [Project Setup](01-project-setup.md) | Integration | MDK converted to `aimmercs` on 1.21.1 / NeoForge 21.1.x; build, client and datagen runs working. |
| [Broker Texture](01-broker-texture.md) | Asset | The Broker's 64×64 illager-layout skin. |
| [Mercenary Overlay Textures](01-mercenary-overlay-textures.md) | Asset | Grayscale company-color overlays for the five merc types. |
| [Mercenary Board Model and Texture](01-mercenary-board-model-and-texture.md) | Asset | The board's block model and textures. |
| [Item Textures](01-item-textures.md) | Asset | Icons for the Job Book and the five contracts. |
| [Screen Background Textures](01-screen-background-textures.md) | Asset | *Optional.* Board and Job Book screen backgrounds. |

### Level 02 — Core scaffolding

| Task | Type | Delivers |
|---|---|---|
| [Mixin Setup](02-mixin-setup.md) | Integration | Mixin config and access transformer wired into the project. |
| [Registry Scaffolding](02-registry-scaffolding.md) | Programming | Deferred registers, creative tab, tag keys. |
| [Server Config](02-server-config.md) | Programming | Every server config key from doc 10. |
| [Contract Domain Model](02-contract-domain-model.md) | Programming | Enums and the `ContractRecord` type with codecs. |
| [Network Payload Infrastructure](02-network-payload-infrastructure.md) | Programming | Payload registration, `ActionResultS2C`, client-safe dispatch. |

### Level 03 — Data and first content

| Task | Type | Delivers |
|---|---|---|
| [Mercenary Saved Data](03-mercenary-saved-data.md) | Programming | World-global per-player data and the board registry. |
| [Entity Type Tags](03-entity-type-tags.md) | Config | Targeting tags (`merc_never_target`, `melee_avoid`, …). |
| [Job Book and Contract Items](03-job-book-and-contract-items.md) | Programming | The six items with tooltips. |
| [Broker Entity](03-broker-entity.md) | Programming | Broker entity, model, renderer and wandering AI. |

### Level 04 — Services and the board

| Task | Type | Delivers |
|---|---|---|
| [Contract Service](04-contract-service.md) | Programming | Single entry point for record changes; currency helpers; auto-names. |
| [Mercenary Board Block](04-mercenary-board-block.md) | Programming | Board block, block entity, ownership, registry entry. |
| [Item Tags and Models](04-item-tags-and-models.md) | Config | Currency, weapon and contract tags; item models. |

### Level 05 — Tools, screens and Broker life

| Task | Type | Delivers |
|---|---|---|
| [Debug Commands](05-debug-commands.md) | Programming | `/aimmercs list / time / spawn / brokerxp / reset`. |
| [Mercenary Board Data Files](05-mercenary-board-data-files.md) | Config | Board recipe, blockstate, item model, loot table. |
| [Broker Spawning and Lifecycle](05-broker-spawning-and-lifecycle.md) | Programming | Broker spawns at boards, respawns, leaves. |
| [Board Menu and Screen](05-board-menu-and-screen.md) | Programming | Board screen in owner and read-only views. |
| [Job Book Snapshot](05-job-book-snapshot.md) | Programming | The Job Book opens with live server data. |

### Level 06 — Core loops

| Task | Type | Delivers |
|---|---|---|
| [Contract Clock](06-contract-clock.md) | Programming | Term clock and ACTIVE → GRACE → DESERTED on records. |
| [Mercenary Framework](06-mercenary-framework.md) | Programming | Shared merc base plus Hired Pillager and Hired Vindicator. |
| [Pinning and Cancellation](06-pinning-and-cancellation.md) | Programming | Pin with escrow, cancel, board-break cancellation. |
| [Broker Trading](06-broker-trading.md) | Programming | Owner-only trading with the per-player unlock ladder. |

### Level 07 — Merc behavior basics

| Task | Type | Delivers |
|---|---|---|
| [Mercenary Orders](07-mercenary-orders.md) | Programming | Idle / Follow / Guard / Stay and in-person cycling. |
| [Mercenary Factions](07-mercenary-factions.md) | Programming | Raiders hunt mercs; golems and villagers accept them. |
| [Mercenary Weapons](07-mercenary-weapons.md) | Programming | Weapon equip and swap rules. |
| [Mercenary Death and Orphans](07-mercenary-death-and-orphans.md) | Programming | Death ends contracts; stale mercs are discarded. |

### Level 08 — Combat and remote management

| Task | Type | Delivers |
|---|---|---|
| [Mercenary Targeting](08-mercenary-targeting.md) | Programming | Hostile rule, target priorities, per-order ranges. |
| [Job Book Server Actions](08-job-book-server-actions.md) | Programming | Validated pay, order, cancel, color and blacklist actions. |
| [Grace Effects](08-grace-effects.md) | Programming | Unpaid mercs sulk: particles, forced Idle, refused orders. |

### Level 09 — Remaining types and endings

| Task | Type | Delivers |
|---|---|---|
| [Hired Evoker and Vex](09-hired-evoker-and-vex.md) | Programming | Evoker merc and its persistent, friendly vexes. |
| [Hired Witch](09-hired-witch.md) | Programming | Witch merc that heals its allies. |
| [Hired Ravager](09-hired-ravager.md) | Programming | Riderless Ravager merc. |
| [Dismissal](09-dismissal.md) | Programming | Dismissed mercs walk away and vanish. |
| [Blacklist and PvP Targeting](09-blacklist-and-pvp-targeting.md) | Programming | Hostility to blacklisted players; server PvP setting respected. |

### Level 10 — Feature complete

| Task | Type | Delivers |
|---|---|---|
| [Mercenary Arrival](10-mercenary-arrival.md) | Programming | Mercs spawn out of sight, walk to the board and sign. |
| [Desertion](10-desertion.md) | Programming | Unpaid mercs turn back into wild mobs. |
| [Mercenary Overlay Layer](10-mercenary-overlay-layer.md) | Programming | Company-color overlay rendering. |
| [Job Book Screen](10-job-book-screen.md) | Programming | The full four-tab Job Book UI. |

### Level 11 — Polish

| Task | Type | Delivers |
|---|---|---|
| [Lang Copy Review](11-lang-copy-review.md) | Asset | Final wording for every player-facing string. |
| [Balance Pass](11-balance-pass.md) | Config | Playtested config defaults and updated docs. |

## Roadmap milestones

How the tasks map onto the milestones in [12 — Roadmap](../12-roadmap.md). Milestones are not precedence: tasks from
several milestones can share a level.

| Milestone | Tasks |
|---|---|
| M0 Project setup | Project Setup, Mixin Setup |
| M1 Data model, config, clock | Server Config, Contract Domain Model, Mercenary Saved Data, Contract Service, Debug Commands, Contract Clock |
| M2 Items, board, Broker, trading | Registry Scaffolding, Job Book and Contract Items, Item Tags and Models, Mercenary Board Block, Mercenary Board Data Files, Broker Entity, Broker Spawning and Lifecycle, Broker Trading |
| M3 Pillager and Vindicator | Entity Type Tags, Mercenary Framework, Mercenary Orders, Mercenary Factions, Mercenary Targeting, Mercenary Weapons |
| M4 Evoker, Witch, Ravager | Hired Evoker and Vex, Hired Witch, Hired Ravager |
| M5 Pinning and arrival | Board Menu and Screen, Pinning and Cancellation, Mercenary Arrival |
| M6 Job Book UI and networking | Network Payload Infrastructure, Job Book Snapshot, Job Book Server Actions, Job Book Screen |
| M7 Lifecycle | Grace Effects, Desertion, Dismissal, Mercenary Death and Orphans, Blacklist and PvP Targeting |
| M8 Overlay, assets, balance | Mercenary Overlay Layer, all five art tasks, Lang Copy Review, Balance Pass |
