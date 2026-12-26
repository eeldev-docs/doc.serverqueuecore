---
sidebar_position: 2
title: Server
---

# Server

See [Server examples](server-examples) for Blueprint graphs.

## Server Queue Subsystem

Game Instance subsystem, active on the server. Functions that take a player expect the player's queue id, `IdType:Id`
(for example `STEAM:76561198000000001`). Get it with **Get Player Queue Id** from the player state's unique net id. Bare
ids only work in the [console commands](../reference/console-commands).

| Function / event | Description |
|---|---|
| **Is Active** | Whether the queue runs on this server |
| **Reload Settings** | Rereads the settings from the config files and recreates providers, like `ServerQueue.Reload`, then looks up the priority of every waiting and playing player again. When it turns verification on, unverified queue clients are disconnected and reconnect with a ticket |
| **Get Queue Length** | Places in the queue; a party counts once |
| **Get Num Waiting Players** | Waiting players, party members included |
| **Get Num Players In Game** | Players in the game |
| **Get Num Free Slots** | Free slots in the public or reserved pool |
| **Get Player Priority** | The priority the queue has for a player: the one from **Set Player Priority**, else the last one the permission providers gave. Regular for a player it does not know or does not trust. Use it to check that a player who asks for an admin action is an admin |
| **Remove Player** | Removes a waiting player or cancels their unused reservation. Removing a party leader takes the party out of the queue. The removed player gets **On Join Refused** with **Removed By Admin** |
| **Set Player Priority** | Sets a player's priority until the next reload and reorders the queue. An empty player id is ignored |
| **Mark Player Verified** | Trusts a player's identity, for example after your own backend checked them, so their priority applies. See [Trusted identity](../features/player-verification#trusted-identity) |
| **Clear Player Verified** | Takes the mark away again |
| **Is Player Trusted** | Whether the player's identity is trusted: verified, marked, or **Trust Player Identity** is on |
| **On Queue Status Changed** | The number of waiting or playing players changed (at most every 2 seconds). Gives the waiting players (party members included), the players in the game and **Total Slots** |

## Server Queue Beacon Host Subsystem

World subsystem on the server. With **Auto Start Beacon Host** on (the default) the beacon starts by itself when a
server world begins play, so you only need it to control the beacon yourself.

| Function | Description |
|---|---|
| **Start Beacon Host** | Starts listening on the beacon port and activates the queue, also when **Auto Start Beacon Host** is off |
| **Stop Beacon Host** | Stops the beacon. Waiting players lose the connection and try to reconnect for **Client Reconnect Duration**, so starting it again within that time keeps their places |
| **Shut Down Queue** | Tells every connected player that the server is shutting down (**On Rejected** with **Server Shutting Down**) and refuses new ones. Call it a few seconds before the server quits, so the players hear it before the connection closes |
| **Is Shutting Down** | Whether **Shut Down Queue** was called |
| **Is Hosting** | Whether the beacon is listening |
| **Get Beacon Port** | The port the beacon listens on, or 0 when it is not hosting |

## Create Server Queue Session

The engine's **Create Session** node needs a logged in player, so it does not work on a dedicated server. **Create
Server Queue Session** creates the online game session on a dedicated or listen server with the default online
subsystem, and calls **On Success** or **On Failure**.

| Input | Description |
|---|---|
| **Server Name** | Shown as the session's owner in search results |
| **Max Players** | The session's player count; 0 uses **Total Slots** |
| **Use LAN** | A LAN session |
| **Settings** | Advertised in the session, for example `MAPNAME`. Clients read them with **Get Session Setting** |

When the game session already exists, it succeeds without creating another. See the
[example](server-examples#create-the-session).

## Blueprint providers

Subclass these in Blueprint and add them in Project Settings (see [Provider and UI examples](provider-and-ui-examples)):

| Class | Override | See |
|---|---|---|
| **Blueprint Permission Provider** | **Get Priority** | [Priorities](../features/priorities) |
| **Blueprint Auth Provider** | **Is Player Valid** | [Player verification](../features/player-verification) |
