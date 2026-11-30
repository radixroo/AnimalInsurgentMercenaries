# Project Setup

**Task type:** Integration

Turn the NeoForge MDK template into the `aimmercs` project on Minecraft 1.21.1 / NeoForge 21.1.x, remove every piece of
template example content, and confirm the build, client run and datagen run all work. This is milestone M0 in
[12 — Roadmap](../12-roadmap.md).

## Scope

- Update `gradle.properties`:
  - `minecraft_version=1.21.1`, `minecraft_version_range=[1.21.1]`.
  - `neo_version` = latest stable 21.1.x from projects.neoforged.net.
  - `parchment_minecraft_version` / `parchment_mappings_version` = a Parchment release for 1.21.1.
  - `mod_id=aimmercs`, `mod_name=Animal Insurgent Mercenaries`, `mod_group_id=com.radixroo.aimmercs`, `mod_license`
    as the owner decides, a real `mod_description` in the mods.toml template.
- Move sources from `com.example.examplemod` to `com.radixroo.aimmercs`; main class `AimMercs` with
  `public static final String MODID = "aimmercs"`.
- Delete the template's example block, item, creative tab and example `Config` entries.
- Move lang to `src/main/resources/assets/aimmercs/lang/en_us.json` (an empty `{}` is fine for now).
- Confirm the existing `data` run in `build.gradle` writes to `src/generated/resources/` and that folder is a resource
  source dir (already present in the template; just verify it runs with the new mod id).
- Confirm `.github/workflows/build.yml` still passes with the new versions.

Not covered: any registry content (see [02-registry-scaffolding](02-registry-scaffolding.md)), the config spec
(see [02-server-config](02-server-config.md)), mixins (see [02-mixin-setup](02-mixin-setup.md)).

## Prerequisites

- None.

## Acceptance Criteria

- `gradlew build` succeeds.
- `gradlew runClient` launches; the Mods list shows **Animal Insurgent Mercenaries** with id `aimmercs`.
- A singleplayer world can be created and loaded with no errors or warnings from the mod in the log.
- `gradlew runData` completes successfully (it may generate nothing yet).
- No `examplemod` / `com.example` identifiers remain in the source tree or resources.

## Technical Background

- **ModDevGradle** (`net.neoforged.moddev`) drives the build. Versions come from `gradle.properties` and are expanded
  into `src/main/templates/META-INF/neoforge.mods.toml` by the `generateModMetadata` task.
- The NeoForge version must match the Minecraft version (21.1.x ↔ 1.21.1). Parchment mappings are optional
  quality-of-life parameter names; the Parchment Minecraft version must be one Parchment publishes for 1.21.1.
- The `@Mod(AimMercs.MODID)` annotated class is the entry point. Its constructor receives `IEventBus modEventBus` and
  `ModContainer modContainer`; later tasks register `DeferredRegister`s, config and payload handlers from here.
- Two event buses exist: the **mod bus** (registration, setup, client setup, data gen) and the **game bus**
  (`NeoForge.EVENT_BUS`: ticks, entity events, commands). Later tasks rely on this split.
- The `data` run invokes `GatherDataEvent` on the mod bus; output in `src/generated/resources/` is merged with
  `src/main/resources/` at build time.
- The `run/` folder is the dev game directory; deleting `run/saves` gives a clean test world.
