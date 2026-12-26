---
sidebar_position: 3
title: FAQ
---

# Frequently asked questions

## Do I need SteamCore PRO?

Core works with Null, Steam, EOS and custom backends. The [example project](../getting_started/example-project) uses Unreal’s built-in Steam plugins for discovery and P2P. The optional [Server Queue Steam](../features/steam) add-on uses SteamCore PRO to check session tickets. Core also supports [HTTP and Blueprint verification](../features/player-verification).

## Which address should players use?

Give **Join Queue** the beacon address. For IP connections, allow inbound UDP on the beacon port (default 15000) and your game port (often 7777). For a second server on the same host, assign a different pair, for example `-port=7778 -BeaconPort=15001`. Players then queue at `host:15001`. The client travels to the game on the same host and on the port the server listens on, so don't map the game port to another number. For [P2P](../features/listen-servers-p2p), use the address from the host log.

## Can I keep my own Game Session class?

Yes. In C++, call `CaptureLoginOptions(Options)` on the server queue subsystem from `ApproveLogin` before the normal login checks. Return `false` from `AtCapacity` while the queue is active so the queue can decide who gets a slot. Preserve your usual capacity checks when it is inactive. Use `AServerQueueGameSession` as a reference, see the [C++ example](../cpp/cpp-overview#your-own-game-session) and test the [login rules](../features/login-rules).

## Can a player bypass the queue?

**Allow Direct Join** defaults to on. Players can then enter directly when an eligible slot is free and nobody with the same or a higher priority is waiting. Turn it off to require queue admission for new players. Returning players can still use their grace period. Set **Reconnect Grace Period** to zero if every departure should release the slot immediately.

## Does the listen server host use a slot?

No. Enable **Run On Listen Server** and set **Total Slots** to the number of remote players. See [Listen servers and P2P](../features/listen-servers-p2p).

## Why can I use Core on UE 5.5 but not open the example?

The separate project contains assets saved in UE 5.8. For UE 5.5–5.7, start with the [demo included in Core](../getting_started/demo) and the [Blueprint examples](../blueprint/client-examples).

## Why does the estimated wait say Unknown?

The estimate comes from how often queued players have recently been let in. It is unknown until queued players or
parties have been given slots at least twice. See [How it works](../getting_started/how-it-works#estimated-wait).

## Which platforms are supported?

Win64 and Linux, for both servers and clients, on Unreal Engine 5.5 to 5.9.
