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

**On Queue Status Changed** fires when the queue or the slots change, for example to publish the numbers to your own
server list. The getters read the queue at any time: **Is Active**, **Get Queue Length** (places, a party counts once),
**Get Num Waiting Players** (party members included), **Get Num Players In Game** and **Get Num Free Slots** for the
public or reserved pool.

![Queue status](/img/blueprints/bp-server-queue-status.png)

## Admin tools

**Remove Player** takes a waiting player out of the queue, and they get **On Join Refused** with **Removed By
Admin**. **Set Player Priority** sets a player's priority until the next reload. **Get Player Priority** checks that
the player who asks for an admin action is an admin, here before **Reload Settings**.

![Admin tools](/img/blueprints/bp-server-admin.png)

## Trusted identity

When your own backend has checked a player, **Mark Player Verified** trusts their identity, so their priority, reserved
slots and priority kick apply. **Clear Player Verified** takes the mark away, and **Is Player Trusted** tells whether a
player is trusted. See [Trusted identity](../features/player-verification#trusted-identity).

![Trusted identity](/img/blueprints/bp-server-trusted-identity.png)

## Beacon host

With **Auto Start Beacon Host** off, or for a world that becomes a listen server later, **Start Beacon Host** starts
the queue beacon; **Get Beacon Port** gives its port. **Stop Beacon Host** stops it. Before the server quits, **Shut
Down Queue** tells the connected players that the server is shutting down; **Is Hosting** and **Is Shutting Down**
keep it from running twice.

![Beacon host](/img/blueprints/bp-server-beacon-host.png)
