---
sidebar_position: 7
title: Server browser
---

# Server browser

The queue keeps the game session's **Max Players** at **Total Slots**. With **Publish Queue To Session** on, it also
writes the number of waiting players (party members included) into the online session, under **Session Queue Length
Key** (`SQ_QUEUE`). A server list can then show "64/64 (+12 waiting)".

Read it with **Get Session Queue Length** on a session search result. It returns -1 for a server that does not publish
it.

For other server lists, for example Steam server rules or your own master server, bind **On Queue Status Changed** on
the **Server Queue Subsystem** and publish the numbers yourself.

## Joining from the server list

**Get Session Queue Address** gives a search result's queue address ("host:port"). Pass it to **Join Queue** instead
of joining the session directly, so the player waits in the queue when the server is full. The server publishes its
beacon port in the session for this (`BEACONPORT`), together with the queue length, so keep **Publish Queue To
Session** on.

See the [server browser example](../blueprint/client-examples#server-browser).

## Creating the session on a dedicated server

The engine's **Create Session** node needs a logged in player, so it does not work on a dedicated server. Use
**Create Server Queue Session** instead, with a server name and the settings to advertise, for example `MAPNAME`.
Clients read them from a search result with **Get Session Setting**. See the
[example](../blueprint/server-examples#create-the-session).

:::note
The NULL online subsystem leaves full servers out of LAN search results, so on LAN a full server, the one with a queue,
does not show up. Steam and other online services list full servers.
:::
