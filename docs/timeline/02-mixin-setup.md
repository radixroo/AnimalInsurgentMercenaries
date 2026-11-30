# Mixin Setup

**Task type:** Integration

Enable Mixin (and, if useful, an access transformer) in the project so later tasks can patch vanilla behavior that has no
NeoForge event or override point. The known consumer is the illager alliance fix (V1/V2 in
[09 — Technical architecture](../09-technical-architecture.md#vanilla-behaviors-to-verify-during-implementation)), handled
in [07-mercenary-factions](07-mercenary-factions.md).

## Scope

- Add `src/main/resources/aimmercs.mixins.json` (package `com.radixroo.aimmercs.mixin`, Java 21 compatibility level,
  `required: true`, empty `mixins` / `client` arrays for now).
- Declare the config in `src/main/templates/META-INF/neoforge.mods.toml` with a `[[mixins]]` entry.
- Create an (empty) `src/main/resources/META-INF/accesstransformer.cfg` and declare it with `[[accessTransformers]]` so
  later tasks can widen access to vanilla members (e.g. private Evoker goal classes) without touching build files.
- Add one trivial, harmless mixin (e.g. a log line injected at the end of a server-start method) to prove the pipeline,
  then remove it once verified.

Not covered: writing the actual alliance mixin or any other gameplay patch.

## Prerequisites

- [01-project-setup](01-project-setup.md)

## Acceptance Criteria

- `gradlew build`, `runClient` and `runServer` all start with the mixin config loaded and no Mixin errors or warnings.
- The temporary proof mixin is observed to apply (e.g. its log line appears), then is removed before the task closes.
- The empty access transformer file is picked up without errors.

## Technical Background

- NeoForge ships Mixin; no extra Gradle plugin is needed with ModDevGradle. A mod opts in by listing its mixin JSON in
  `neoforge.mods.toml`:
  ```toml
  [[mixins]]
  config = "${mod_id}.mixins.json"
  ```
- Mixin targets use **Mojang mapped** names in dev; ModDevGradle handles remapping for production, so no refmap
  configuration is required for 1.21.1 NeoForge.
- Mixins should be a last resort: prefer overriding a method in the merc subclass, a NeoForge event, or an access
  transformer. Keep each mixin minimal and well-commented with the vanilla behavior it changes.
- Access transformers (`public net.minecraft.world.entity.monster.Evoker$EvokerSummonSpellGoal` etc.) are declared in
  `mods.toml` via `[[accessTransformers]] file="META-INF/accesstransformer.cfg"` and require a Gradle refresh to apply
  in the IDE.
