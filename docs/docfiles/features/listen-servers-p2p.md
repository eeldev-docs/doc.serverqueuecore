---
sidebar_position: 9
title: Listen servers and P2P
---

# Listen servers and P2P

## Listen servers

The queue runs on dedicated servers. To run it on listen servers too, turn on **Run On Listen Server**. The world
must start as a listen server (for example `open MyMap?listen`); if it becomes one later, call **Start Beacon Host**.

The host's own player never takes a queue slot, so **Total Slots** counts the other players. Priorities, reserved
slots and priority kick still need a [trusted identity](player-verification#trusted-identity).
[Server Queue Steam](steam) verification is for dedicated servers, so don't set it as the auth provider of a listen
server.

## Queueing over P2P

By default the queue beacon uses the engine's `BeaconNetDriver` (`IpNetDriver`), so players must reach **Beacon
Port** (UDP, 15000) directly. Hosts behind NAT need that port forwarded.

To queue over P2P instead, give the beacon the same P2P driver as the game. Either point `BeaconNetDriver` at it, or
add a definition of your own and set **Beacon Net Driver Definition** (or `-QueueBeaconDriver=` on the command line)
to its name. In `DefaultEngine.ini`:

```ini
[/Script/Engine.Engine]
!NetDriverDefinitions=ClearArray
+NetDriverDefinitions=(DefName="GameNetDriver",DriverClassName="/Script/SteamCoreSockets.SteamCoreSocketsNetDriver",DriverClassNameFallback="/Script/OnlineSubsystemUtils.IpNetDriver")
+NetDriverDefinitions=(DefName="BeaconNetDriver",DriverClassName="/Script/SteamCoreSockets.SteamCoreSocketsNetDriver",DriverClassNameFallback="/Script/OnlineSubsystemUtils.IpNetDriver")
+NetDriverDefinitions=(DefName="DemoNetDriver",DriverClassName="/Script/Engine.DemoNetDriver",DriverClassNameFallback="/Script/Engine.DemoNetDriver")
```

`ClearArray` removes the engine's definitions, so the example adds `DemoNetDriver` (replays) back. The socket driver
also needs its own setup: enable the plugin that provides it (SteamCore PRO, **SteamSockets** or
**SocketSubsystemEOS**), and for Steam turn on `bUseSteamNetworking` (see [Steam sockets](steam#steam-sockets)).

| Driver | Class | Queue address | Beacon Port |
|---|---|---|---|
| SteamCore PRO sockets | `/Script/SteamCoreSockets.SteamCoreSocketsNetDriver` | `steam.<SteamID64>:<port>` | Virtual P2P port next to the game's |
| Engine Steam sockets | `/Script/SteamSockets.SteamSocketsNetDriver` | `steam.<SteamID64>:<port>` | Virtual P2P port next to the game's |
| Engine EOS | `/Script/SocketSubsystemEOS.NetDriverEOS` | `EOS:<ProductUserId>` (5.5 and 5.6: `EOS:<ProductUserId>:<socket>`) | Not used; the definition name keeps queue and game apart |

Addresses work with or without brackets. For an EOS address with a socket name, the client travels to the game
socket instead of the queue socket.

**Get Session Queue Address** returns the right address for each of them from a session search result. The client
travels to the game on the same host, so queue and game must use the same kind of driver. Setup validation warns
when the two definitions use different driver classes, and reports a beacon net driver definition that does not exist.

The "Queue beacon listening" line in the server log shows the driver, its definition, its address and whether the
server is a listen server.

For Steam, see also [Steam sockets](steam#steam-sockets).
