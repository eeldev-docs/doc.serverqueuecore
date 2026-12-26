---
sidebar_position: 4
title: Server examples
---

# Server examples

Blueprint examples for the server: the **Server Queue Subsystem**, the **Server Queue Beacon Host Subsystem** and
**Create Server Queue Session**. They run on the server, for example in the game mode. The functions are described in
[Server](server).

## Create the session

The engine's **Create Session** node needs a logged in player, so it does not work on a dedicated server. **Create
Server Queue Session** creates the game session on a dedicated or listen server with the default online subsystem.
**Server Name** is shown as the session's owner, **Max Players** of 0 uses **Total Slots**, and **Settings** are
advertised in the session, so clients read them with **Get Session Setting** (see the
[server browser example](client-examples#server-browser)). When the game session already exists, it succeeds without
creating another.

![Create the session](/img/blueprints/bp-server-create-session.png)

## Queue status

**On Queue Status Changed** fires when the number of waiting or playing players changes (at most every 2 seconds), for
example to publish the numbers to your own server list. The getters read the queue at any time: **Is Active**, **Get Queue Length** (places, a party counts once),
**Get Num Waiting Players** (party members included), **Get Num Players In Game** and **Get Num Free Slots** for the
public or reserved pool.

![Bind On Queue Status Changed](/img/blueprints/bp-server-status-bind.png)

![On Queue Status Changed](/img/blueprints/bp-server-status-changed.png)

![Read the queue](/img/blueprints/bp-server-status-print.png)

## Admin tools

**Remove Player** takes a waiting player out of the queue, and they get **On Join Refused** with **Removed By
Admin**. **Set Player Priority** sets a player's priority until the next reload. **Get Player Priority** checks that
the player who asks for an admin action is an admin, here before **Reload Settings**.

![Remove Player](/img/blueprints/bp-server-admin-remove.png)

![Set Player Priority](/img/blueprints/bp-server-admin-vip.png)

![Get Player Priority and Reload Settings](/img/blueprints/bp-server-admin-reload.png)

## Trusted identity

When your own backend has checked a player, **Mark Player Verified** trusts their identity, so their priority, reserved
slots and priority kick apply. **Clear Player Verified** takes the mark away, and **Is Player Trusted** tells whether a
player is trusted. See [Trusted identity](../features/player-verification#trusted-identity).

A player's queue priority is read when they join the queue, and a slot keeps the priority it was given. A mark set at
login, as in the graphs below, therefore counts for **Get Player Priority** while they play (for admin checks), not for
the slot they already have. To give verified players priority in the queue, use an
[auth provider](../features/player-verification).

![Mark Player Verified on login](/img/blueprints/bp-server-trusted-login.png)

![Clear Player Verified on logout](/img/blueprints/bp-server-trusted-logout.png)

## Beacon host

With **Auto Start Beacon Host** off, or for a world that becomes a listen server later, **Start Beacon Host** starts
the queue beacon; **Get Beacon Port** gives its port. **Stop Beacon Host** stops it. Before the server quits, **Shut
Down Queue** tells the connected players that the server is shutting down; **Is Hosting** and **Is Shutting Down**
keep it from running twice.

![Start Beacon Host](/img/blueprints/bp-server-beacon-start.png)

![Stop Beacon Host](/img/blueprints/bp-server-beacon-stop.png)

![Shut Down Queue](/img/blueprints/bp-server-beacon-shutdown.png)
