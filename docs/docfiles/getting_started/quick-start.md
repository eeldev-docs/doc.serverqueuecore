---
sidebar_position: 2
title: Quick Start
---

# Quick Start

## 1. Use the queue's game session

Set your game mode's **Game Session Class** to `ServerQueueGameSession` (in a Blueprint game mode: **Class Defaults →
Game Session Class**).

Already have your own game session class? In C++, call `UServerQueueSubsystem::CaptureLoginOptions(Options)` from its
`ApproveLogin`, and return `false` from `AtCapacity` while the queue is active. See the
[example](../cpp/cpp-overview#your-own-game-session).

:::caution
Without this step the queue still tracks slots, but it cannot check the tokens players log in with, and it writes a
warning to the log.
:::

## 2. Check the connection

Waiting players connect to the queue beacon, which listens on its own port next to the game port:
**UDP 15000** by default. Open both ports in your firewall and on your hosting provider. Change the beacon port with
**Beacon Port**, or with `-BeaconPort=` on the server command line. The command line only changes the server, so
players who type an address then add the port (`host:port`). Server browser addresses already include it.

The client travels to the game on the same host, on the port the game server listens on. A router or host that maps
that port to another number breaks the travel, so start the server on the port players use (`-port=`).

For Steam or EOS P2P, follow [Listen servers and P2P](../features/listen-servers-p2p) instead.

`BeaconNetDriver` is defined in the engine's `BaseEngine.ini`, so no extra net driver setup is needed unless your
project removed it.

## 3. Set the slots

**Project Settings → Plugins → Server Queue**: set **Total Slots** (the server's capacity) and, if you want them,
**Reserved Slots** for higher priorities. See [Plugin Settings](../reference/plugin-settings) for everything else.

**Allow Direct Join** is on by default. Turn it off if new players must always use the queue.

## 4. Decide who gets priority (optional)

Priorities, reserved slots and priority kick only apply to players whose identity is trusted. Without that, everybody
queues as **Regular**, and reserved slots stay empty unless **Lend Reserved Slots** is on.

1. Set an [auth provider](../features/player-verification), or turn on **Trust Player Identity** if your game already
   checks player ids.
2. Give players a priority, for example in **Priority List**. See [Priorities](../features/priorities).

## 5. Join through the queue

On the client, call **Join Queue** on the **Server Queue Client Subsystem** with the server address, instead of
opening the server directly:

```text
Join Queue  Address: 203.0.113.10        (beacon port 15000)
Join Queue  Address: 203.0.113.10:15001  (another beacon port)
```

The client connects to the queue. When a slot is ready, it travels to the server by itself (turn off **Auto Travel
On Slot Ready** to do that yourself with **Travel To Server**). Show the progress with the
[queue panel](../features/queue-panel), or bind **On Queue Updated** and **On Slot Ready** in your own UI.

The player needs a player id. With an online service such as EOS, log the player in before **Join Queue**.

From the console: `ServerQueue.Join 203.0.113.10`.

## Validate the setup

Run **Tools → Validate Server Queue Setup** in the editor, or `ServerQueue.Validate` in the console. It checks the
beacon net driver and port, your game mode's game session, the slot settings and the providers. In the editor it checks
the project's default game mode and the open level's game mode override.

A server runs the same checks when the queue starts and writes any problems to the log.

Next, [test a full server](testing). If a check fails, see [Troubleshooting](../reference/troubleshooting). Before deployment, run the [production checklist](../reference/production-checklist).
