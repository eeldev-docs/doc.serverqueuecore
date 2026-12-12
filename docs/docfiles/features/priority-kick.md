---
sidebar_position: 4
title: Priority kick
---

# Priority kick

With **Allow Priority Kick** on (or `-QueuePriorityKick` on the server command line), a player with at least
**Priority Kick Min Priority** (Admin by default) who queues on a full server gets a slot right away.

The slot comes from:

1. a lower priority player in their grace period, if there is one,
2. otherwise the lowest priority player in the game who joined last.

That player is kicked with **Priority Kick Message**. Implement `ClientWasKicked` in your player controller to show
the message to them.

The slot is handed over once the kicked player has actually left, so the server never holds more players than
**Total Slots**.

:::caution Needs a trusted identity
Priority kick only works for players whose identity is trusted (see
[Trusted identity](player-verification#trusted-identity)). Setup validation fails when priority kick is on without
an auth provider, **Trust Player Identity** or another way to trust players.
:::

Priority kick is for single players. Parties wait for free slots.
