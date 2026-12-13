---
sidebar_position: 5
title: Provider and UI examples
---

# Provider and UI examples

## Blueprint permission provider

Make a Blueprint with **Blueprint Permission Provider** as parent and override **Get Priority**. It gets the player's
info (player key, player id, id type and auth ticket) and returns their priority. Here the ids come from two array
variables, **AdminIds** and **VipIds**, set in the class defaults. Add the class to **Permission Providers** in Project
Settings. See [Priorities](../features/priorities).

![Blueprint permission provider](/img/blueprints/bp-permission-provider.png)

## Blueprint auth provider

Make a Blueprint with **Blueprint Auth Provider** as parent and override **Is Player Valid**. It gets the same player
info, with the ticket the client set with **Set Auth Ticket**, and returns whether the player is verified. The example
only checks that a ticket was sent; replace it with your own check. Set the class as **Auth Provider** in Project
Settings. See [Player verification](../features/player-verification).

![Blueprint auth provider](/img/blueprints/bp-auth-provider.png)

## Queue panel

A Widget Blueprint with **Server Queue Widget** as parent. The widgets named `AddressBox`, `JoinButton`, `LeaveButton`,
`StatusText`, `PositionText` and `WaitText` are driven by the panel without any graph. See
[Queue panel](../features/queue-panel).

![Queue panel designer](/img/blueprints/bp-queue-panel-designer.png)

**On Display Updated** runs after every update, for anything else you want to show. Here an extra text shows how many
players are ahead while queued, and **Get Problem Text** when the player is not queued. Your own buttons can call the
panel's **Join Queue** and **Leave Queue**.

![On Display Updated](/img/blueprints/bp-queue-panel-display-updated.png)

![Your own button](/img/blueprints/bp-queue-panel-retry.png)
