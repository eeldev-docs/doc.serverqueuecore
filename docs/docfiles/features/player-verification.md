---
sidebar_position: 2
title: Player verification
---

# Player verification

Without an auth provider, the queue lets players in with the player id the connection carries, like a normal login,
but that id is not trusted for privileges. With one, the queue beacon asks the client for a ticket and only verified
players get a slot through the queue.

| Provider | Check |
|---|---|
| HTTP | `POST` to **Auth Url** with the player id, id type and ticket |
| Blueprint | Subclass **Blueprint Auth Provider** and override **Is Player Valid** (without the override it refuses everyone), see the [example](../blueprint/provider-and-ui-examples#blueprint-auth-provider) |
| Steam | Steam session tickets through the Steam game server API, in the [Server Queue Steam](steam) add-on |
| Your own | Subclass `UServerQueueAuthProvider` in C++, see [Custom providers](../cpp/custom-providers) |

Set **Auth Provider** in Project Settings, or start the server with `-QueueAuthProvider=<class path>`. The class path
of the HTTP provider is `/Script/ServerQueueCore.ServerQueueHttpAuthProvider`; a Blueprint's looks like
`/Game/MyFolder/BP_MyAuth.BP_MyAuth_C`.

:::caution Turn off Allow Direct Join
While **Allow Direct Join** is on, players can still connect straight to the game while slots are free, without
being verified. Turn it off when verification matters, so every player comes through the verified queue. The setup
validation warns about this.
:::

## Trusted identity

Priorities, reserved slots and [priority kick](priority-kick) only apply to players whose identity is trusted.
Everybody else queues as Regular, whatever the permission providers say, and the server logs this once per player.

| Setup | Plain queue | Priorities, reserved slots, priority kick |
|---|---|---|
| No auth provider | Works | Off: everybody is Regular. Validation warns when a privilege source is set, and fails when priority kick is on |
| Auth provider | Verified players only | For verified players |
| **Trust Player Identity** on | Works | For every player. Only when your game already checks the id, for example a dedicated login server |
| **Mark Player Verified** | Works | For players you marked, for example after your own backend checked them |

**Trust Player Identity** can also be turned on with `-QueueTrustPlayerIdentity` on the server command line.
**Mark Player Verified**, **Clear Player Verified** and **Is Player Trusted** are on the
[Server Queue Subsystem](../blueprint/server), see the [example](../blueprint/server-examples#trusted-identity).

**Mark Player Verified** takes the player's queue id (`IdType:Id`, from **Get Player Queue Id**). Priority is read when
a player joins the queue, so mark them before that. For a player who is already waiting, call **Set Player Priority**
or **Reload Settings** afterwards.

A direct login carries no ticket, so it gets priorities only with **Trust Player Identity** or **Mark Player
Verified**.

## Fails closed

When an auth provider is set but cannot be created (a wrong class path, a missing plugin) or is not available, the
server logs `Auth provider: UNAVAILABLE (fail closed)`. Queue joins then fail verification, and direct logins are
refused with "ServerQueue: player verification is not available. Try again later."

## Reloading

`ServerQueue.Reload` (or **Reload Settings**) rereads the config files and updates whether the queue beacon asks for
a ticket. When it turns verification on, connected queue clients that were not verified are disconnected. They
reconnect by themselves and send a ticket before they can get a slot.

## The ticket

On the client, call **Set Auth Ticket** before **Join Queue** with the ticket your backend checks: an EOS id token,
your own session token, and so on. Without it, the online subsystem's access token is sent. The ticket is checked when
the client connects to the beacon, so **Connect To Server** (to ping a server) needs a valid one too.

Tickets that work only once, such as Steam session tickets, need a new one for every connection, reconnects
included. Bind `OnMakeAuthTicket()` on the client subsystem in C++ for that (Server Queue Steam does it for you).

Tickets are never written to the log. The engine's beacon login line, which carries the whole login URL, is replaced
by one that only says whether a ticket was sent.

## HTTP

The server sends a `POST` to **Auth Url**. The URL can hold `{id}`, `{type}` and `{key}`, like **Priority Url**:

```json
{ "playerId": "76561198000000001", "idType": "STEAM", "ticket": "..." }
```

The player is verified when the response is a 2xx with:

```json
{ "valid": true }
```

Anything else refuses the player, also no answer within **Http Timeout** (5 s).

### Headers and secret

Both HTTP providers send the **Http Headers** from the settings with every request, for example:

| Header | Value |
|---|---|
| `Authorization` | `Bearer {secret}` |

`{secret}` comes from `-QueueHttpSecret=` on the server command line, or from the environment variable named in
**Http Secret Environment Variable** (`SERVERQUEUE_HTTP_SECRET` by default), so the secret stays out of the config
files. A header that needs a missing secret is not sent.

The server warns about plain `http://` URLs to other hosts. Use `https://`.

## Logs

The server logs every result, for example `STEAM:7656... verified` or
`STEAM:7656... failed verification: <reason>`. A refused player's queue connection is closed, and the client gets
**On Connection Lost**.
