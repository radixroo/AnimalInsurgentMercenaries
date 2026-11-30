# Network Payload Infrastructure

**Task type:** Programming

Set up the custom networking layer: payload registration, the shared `ActionResultS2C` feedback payload, and the
client-side dispatch pattern that later UI tasks reuse ([09 — Technical architecture](../09-technical-architecture.md#networking)).

## Scope

- `network/` package with a registration class subscribed to `RegisterPayloadHandlersEvent` (protocol version `"1"`).
- `ActionResultS2C` (success flag + translation key + optional args) and a client handler that forwards it to whichever
  mod screen is open (a small interface the Board and Job Book screens will implement).
- A client-only handler class so client classes are never loaded on a dedicated server.
- A helper for server handlers: "run on main thread, get the `ServerPlayer`, validate, reply with `ActionResultS2C`".

Not covered: the individual feature payloads (`PinContractC2S`, snapshot, Job Book actions); each is added by the task
that needs it.

## Prerequisites

- [01-project-setup](01-project-setup.md)

## Acceptance Criteria

- `runClient` and `runServer` both start with the payload registrar active; no client classes are loaded on the server
  (dedicated server log has no `NoClassDefFoundError` / "attempted to load class ... for invalid dist").
- A temporary debug trigger (e.g. a command or log hook) sends an `ActionResultS2C` to a player and the client handler
  receives it on the main thread. Remove the trigger before closing the task.
- Connecting a client with a mismatched protocol version is refused with a clear disconnect message (NeoForge default).

## Technical Background

- `RegisterPayloadHandlersEvent` (mod bus) → `event.registrar("1")` returns a `PayloadRegistrar`.
  `registrar.playToClient(TYPE, STREAM_CODEC, handler)` / `playToServer(...)` / `playBidirectional(...)`.
- A payload is a `record` implementing `CustomPacketPayload` with a static
  `CustomPacketPayload.Type<T>(ResourceLocation.fromNamespaceAndPath(MODID, "name"))` and a
  `StreamCodec<RegistryFriendlyByteBuf, T>` (build with `StreamCodec.composite(...)` and `ByteBufCodecs`).
- Handlers receive `(payload, IPayloadContext ctx)`. In 1.21.1 handlers already run on the main thread by default;
  `ctx.enqueueWork` exists for explicit scheduling. `ctx.player()` is the sender (`ServerPlayer` on the server).
- Sending: `PacketDistributor.sendToPlayer(serverPlayer, payload)` and `PacketDistributor.sendToServer(payload)`.
- Dist safety: register the S2C handler via a reference into a class annotated/used only on the client (e.g.
  `@EventBusSubscriber(value = Dist.CLIENT)` setup, or a `DistExecutor`-free indirection such as checking
  `FMLEnvironment.dist`) so `Minecraft`/`Screen` classes are never class-loaded on a dedicated server.
- Never trust client data: every C2S handler must re-validate ownership, state and amounts server-side.
