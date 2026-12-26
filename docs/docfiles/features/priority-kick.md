---
sidebar_position: 4
title: Priority kick
---

# Priority kick

With **Allow Priority Kick** on (or `-QueuePriorityKick` on the server command line), a player with at least
**Priority Kick Min Priority** (Admin by default) gets a slot right away when they join the queue and no slot is free
for them. They must queue alone and be first in line.

The slot comes from:

1. a lower priority player in their grace period, if there is one,
2. otherwise the lowest priority player in the game who joined last.

If nobody has a lower priority than the new player, they wait like everybody else.

The player in the game is kicked with **Priority Kick Message** and gets no grace period. To show them the message,
override `ClientWasKicked_Implementation` in a C++ player controller.

The slot is handed over once the kicked player has actually left, so the server never holds more players than
**Total Slots**.

The kick happens when the player joins. Raising the priority of somebody who is already waiting does not kick anyone.
Parties never kick; they wait for free slots.

:::caution Needs a trusted identity
Priority kick only works for players whose identity is trusted (see
[Trusted identity](player-verification#trusted-identity)). Setup validation reports an error when priority kick is on
without an auth provider or **Trust Player Identity**. If you only use **Mark Player Verified**, that error stays, but
the kick works for the players you marked.
:::
