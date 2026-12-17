---
sidebar_position: 4
title: Troubleshooting
---

# Troubleshooting

Run `ServerQueue.Validate` and `ServerQueue.Status` on the server in a development build. Find **Queue beacon listening** in the server log and compare the driver, address and port with the client settings. [Console commands](console-commands) lists the available diagnostics.

## The client cannot connect

1. If the startup line is missing, check **Auto Start Beacon Host** or call **Start Beacon Host**. On a listen server also enable **Run On Listen Server**.
2. On IP, try `ServerQueue.Join 127.0.0.1:15000` from a client on the same computer, using the configured beacon port. If this works locally, check the host firewall, port forwarding and hosting provider’s UDP rules.
3. On P2P, compare the driver in the log with the [driver table](../features/listen-servers-p2p). Check both game and beacon definitions on the host and client. Use the advertised Steam or EOS address.
4. For **Protocol Mismatch**, install the same Core version on both sides and rebuild the client and server.

## The queue works but the player cannot enter the game

- If **On Slot Ready** fires and nothing happens, check **Auto Travel On Slot Ready**. With it off, call **Travel To Server** before **Reservation Timeout** (default 30 seconds).
- If travel starts but times out, check the game port separately from the beacon port.
- If login is refused, check the active map’s Game Mode and **Game Session Class**. Use **ServerQueueGameSession** or [integrate your own class](faq#can-i-keep-my-own-game-session-class). Opening the level manually can omit the reservation token.

## A player left but the next player is still waiting

Check the slot counts with `ServerQueue.Status`. A departing player normally keeps their slot for 120 seconds. Retry the [one-slot demo](../getting_started/demo) with `-QueueGracePeriod=0`. Also check [reserved slots](../features/priorities#reserved-slots) and whether a [party](../features/parties) needs several slots together.

## VIP or Admin is treated as Regular

Check the player ID and its platform, then confirm the server trusts that identity. A priority entry alone cannot verify a player. See [Trusted identity](../features/player-verification#trusted-identity). After editing a priority file, use `ServerQueue.Reload` to refresh waiting players. Reload also clears temporary admin priority overrides.

## Player verification is not available

Check that the configured provider class is included in the server build. For HTTP, verify the endpoint and secret configuration. For [Steam](../features/steam), confirm the dedicated server has logged on and the client sends a fresh ticket. Keep verification enabled while diagnosing the failure.

## Find Sessions does not list the server

Confirm that the server created a session and that the client’s LAN setting matches it. Null omits full LAN servers. Search before filling the server or enter its beacon address directly. See [Server browser](../features/server-browser).

## Still stuck?

Share the engine and plugin versions, platform, online subsystem, steps to reproduce and relevant client and server log lines on [eelDev Discord](https://discord.gg/3Yu7pEy). Remove tickets, tokens, secrets and player identifiers first.
