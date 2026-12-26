---
sidebar_position: 5
title: How it works
---

# How it works

<ol className="sq-flow" aria-label="Queue admission">
  <li><strong>1. Client</strong>Join the queue</li>
  <li><strong>2. Beacon</strong>Wait for a slot</li>
  <li><strong>3. Reservation</strong>Get a one-time token</li>
  <li><strong>4. Game server</strong>Check the token and admit the player</li>
</ol>

## Waiting at the beacon

Waiting players do not join the game. They hold a lightweight **Online Beacon** connection on a separate port
(15000 by default), and the server sends them position updates. When a slot is ready, the player gets a one-time
token and connects to the game with `?SQToken=<token>`. The server checks the token before letting them in.

A full game server therefore never has to accept and kick waiting players, and waiting costs it almost nothing.

## Slots

The server's capacity (**Total Slots**) is split into **public** and **reserved** slots. Every player has a
priority: **Regular**, **Supporter**, **VIP** or **Admin**. The queue serves higher priorities first, and join order
within a priority. See [Priorities](../features/priorities).

A player's slot goes through these states:

| State | Meaning | Ends when |
|---|---|---|
| Reserved | A slot is held for the player, who has not logged in yet | They start logging in, or **Reservation Timeout** passes |
| Logging in | The player is connecting to the game; the slot stays theirs | They are in the game, or the login fails, the connection closes or **Login Timeout** passes |
| In game | The player is playing | They leave |
| Grace | The player left and can come back without queueing | They return, or **Reconnect Grace Period** passes |

The public and reserved pools never hold more players together than **Total Slots**, also when the split changes at
run time.

## Estimated wait

The wait estimate is based on how often queued players have recently been let in. It is unknown (**Format Estimated
Wait** shows **Unknown**) until queued players or parties have been given slots at least twice.

## Map changes and reconnects

Map changes are handled:

- Players in the game return through their grace period, so keep **Reconnect Grace Period** above 0 if your server
  changes maps.
- Waiting players reconnect to the queue automatically and keep their position. The server keeps it for
  **Queue Reconnect Timeout**, and the client keeps trying for **Client Reconnect Duration**.
- A waiting player who gets a slot while disconnected keeps the reservation for the rest of their reconnect window.

## Versions

Clients and servers must run the same plugin version. The queue protocol version is checked when a
client connects, and a mismatch is rejected with **Protocol Mismatch**.
