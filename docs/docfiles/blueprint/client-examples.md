---
sidebar_position: 3
title: Client examples
---

# Client examples

Blueprint examples for the **Server Queue Client Subsystem** and the Blueprint library. They work in any Blueprint
that has a world, for example a player controller, a widget or a game instance. The functions are described in
[Client](client).

## Join the queue

Get the **Server Queue Client Subsystem** and call **Join Queue** with the server's queue address (`host` or
`host:port`). **Set Auth Ticket** is only needed with an [auth provider](../features/player-verification). **Join
Queue** returns false when the address cannot be used.

![Join the queue](/img/blueprints/bp-client-join-queue.png)

## Follow the queue

Bind the events once, for example on Begin Play. **Get Client State Text** and **Format Estimated Wait** turn the
state and the wait estimate into display text. With **Auto Travel On Slot Ready** on (the default), the client travels
to the server by itself after **On Slot Ready**.

![Follow the queue](/img/blueprints/bp-client-queue-status.png)

## Tell the player why they are not queued

**On Join Refused**, **On Rejected**, **On Reservation Expired** and **On Connection Lost** mean the player is no
longer queued. **Get Join Result Text**, **Get Reject Reason Text** and **Get Reservation Expired Text** give the
text to show.

![Tell the player why they are not queued](/img/blueprints/bp-client-queue-problems.png)

## Leave the queue, or travel yourself

**Leave Queue** takes the player out of the queue, for example from a Cancel button. With **Auto Travel On Slot
Ready** off, call **Travel To Server** after **On Slot Ready**, before the reservation expires: for example after a
ready check.

![Leave the queue, or travel yourself](/img/blueprints/bp-client-leave-and-travel.png)

## Ping a server

**Connect To Server** connects to a server's queue beacon without queueing. **On Welcome** tells you it is connected,
**Ping** asks for the round trip, and **On Pong** answers with it and the server's info (players, max players, map).
**Disconnect** closes the connection.

![Ping a server](/img/blueprints/bp-client-ping-server.png)

## Read the queue state

The getters work at any time, for example from a widget or a timer: **Is Connected**, **Get State**, **Get Queue
Position**, **Get Queue Length**, **Get Estimated Wait** and **Get Last Server Info**, and for parties **Is In Party**,
**Get Party Num Joined** and **Get Party Size**.

![Read the queue state](/img/blueprints/bp-client-queue-info.png)

## Queue as a party

The leader calls **Join Queue With Party** with the other members' ids, and each member calls **Join Queue As Party
Member** with the leader's id. **Get Player Queue Id** gives a player's id from their player state's unique net id,
to send to the leader through your party or lobby system. **On Party Updated** tells how many members are in the
queue. See [Parties](../features/parties).

![Queue as a party](/img/blueprints/bp-client-party.png)

## Server browser

Find servers with the engine's **Find Sessions**. On each result, **Get Session Queue Length** gives the number of
waiting players, **Get Session Setting** reads a setting the server advertises (here `MAPNAME`, see
[Create Server Queue Session](server-examples#create-the-session)), and **Get Session Queue Address** gives the
address for **Join Queue**. See [Server browser](../features/server-browser).

![Server browser](/img/blueprints/bp-client-server-browser.png)
