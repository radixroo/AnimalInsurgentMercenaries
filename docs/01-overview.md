# 01 — Overview

## Vision

Raids are the illagers' war on villages. This mod lets the player turn that war around: hire the raiders
themselves as mercenaries. Mercs fight for whoever pays them, defend villages instead of burning them,
and — like any mercenary — turn on their employer when the money stops.

## Core loop

1. Craft a **Mercenary Board** and place it. A **Broker** (illager trader) arrives and lingers near it.
2. Buy a **Job Book** and **contracts** from the Broker with emeralds. Buying unlocks better contract types over time.
3. **Pin** a contract to the board and pay the first term's wage up front.
4. A merc of that type **walks in** from the wilderness, signs, and starts serving.
5. Command mercs (Idle / Follow / Guard / Stay), arm them with better weapons, and **pay wages** from the Job Book anywhere.
6. Miss a payment: the merc sulks (angry particles) for one term. Miss that too: it **deserts** and becomes a wild hostile illager again.

## v1 scope

- Five hireable types: Pillager, Vindicator, Evoker, Witch, Ravager.
- Mercenary Board block, Broker NPC with a villager-style unlock ladder, Job Book, five contract items.
- Emeralds as currency (behind an item tag so a custom currency can replace them later).
- Term clock that runs on world time, optionally only while the owner is online (server config).
- Orders: Idle, Follow, Guard, Stay.
- Faction rules: friendly with villagers and golems; enemies of wild raiders; passive to other players unless blacklisted.
- Player blacklist and company color in the Job Book.
- Weapon equipping for Pillagers and Vindicators.
- Hired Witches heal the owner and the owner's mercs.
- Tinted overlay texture on mercs in the owner's company color.
- Everything numeric is server-configurable.

## Non-goals for v1

See [14 — Future ideas](14-future-ideas.md) for the full list. Notably out of scope:

- Renaming mercs, riding Ravagers, armor on mercs, a custom currency item.
- Any chat or action-bar notifications (the Job Book is the only status surface, by design).
- Mercs following the owner across dimensions.
- Refunds of any kind for unused paid time.
