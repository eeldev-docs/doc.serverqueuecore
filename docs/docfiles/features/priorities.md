---
sidebar_position: 1
title: Priorities and reserved slots
---

# Priorities and reserved slots

Every player has a priority: **Regular**, **Supporter**, **VIP** or **Admin**. The queue serves higher priorities
first, and join order within a priority.

:::info Trusted players only
Priorities and reserved slots only apply to players whose identity is trusted: verified by an auth provider, marked
with **Mark Player Verified**, or every player when **Trust Player Identity** is on. Everybody else queues as
Regular, whatever the providers say. See [Trusted identity](player-verification#trusted-identity).
:::

## Permission providers

Permission providers decide each player's priority. A player gets the highest priority any active provider returns.
Results are cached for **Priority Cache Duration** (5 minutes by default).

| Provider | Source |
|---|---|
| Config (on by default) | **Priority List** in Project Settings |
| File | A JSON file on the server, reread when it changes |
| HTTP | `GET` **Priority Url**, with `{id}`, `{type}` and `{key}` replaced |
| Blueprint | Subclass **Blueprint Permission Provider** and override **Get Priority**, see the [example](../blueprint/provider-and-ui-examples#blueprint-permission-provider) |

Add providers to **Permission Providers** in Project Settings, or pass one on the server command line with
`-QueuePermissionProvider=<class path>`. The built-in classes are
`/Script/ServerQueueCore.ServerQueueFilePermissionProvider` and
`/Script/ServerQueueCore.ServerQueueHttpPermissionProvider`.

A Blueprint provider has to answer at once. For a web lookup, use the HTTP provider or a
[C++ provider](../cpp/custom-providers).

### Player ids

Ids can be the bare id (`76561198000000001`) or the full key with the online subsystem's id type
(`STEAM:76561198000000001`).

### File

**Priority File** defaults to `Saved/ServerQueue/Priorities.json` (`-QueuePriorityFile=` overrides it). Relative
paths start at the project directory.

```json
{
  "players": [
    { "id": "76561198000000001", "priority": "VIP" },
    { "id": "STEAM:76561198000000002", "priority": "Admin" }
  ]
}
```

Players already looked up keep their cached priority until **Priority Cache Duration** passes or you reload. Deleting
the file removes all file priorities.

### HTTP

The server sends `GET` to **Priority Url**, for example `https://api.example.com/priority?id={id}&type={type}`, and
expects:

```json
{ "priority": "VIP" }
```

Answer `{ "priority": "Regular" }` for players you don't know: an error status or any other body counts as a
[failed lookup](#failed-lookups).

**Http Timeout** (5 s) limits how long it waits. The request carries the **Http Headers** from the settings, see
[Headers and secret](player-verification#headers-and-secret).

### Failed lookups

A failed lookup (the web service is down, the answer is not valid JSON, the timeout passed) is not taken as Regular.
The player keeps the last priority known for them, and the failure is not cached, so the next join asks again.

The File provider keeps the last valid file when the file cannot be read or parsed (for example a missing closing
brace), and logs the problem.

A priority answer that arrives after the player left the queue is ignored: it does not reserve a slot or kick anyone.

### Direct logins

Players joining through the queue always get their looked-up priority. A direct login (no queue) cannot wait for a
lookup, so it uses the cached priority, or Regular on a first visit. It gets that priority only with **Trust Player Identity**
or **Mark Player Verified**.

### Changing priorities on a running server

- `ServerQueue.Priority <key or id> <priority>` (`Regular`, `Supporter`, `VIP` or `Admin`) sets a player's priority
  until the next reload and reorders the queue. Like other priorities, it counts only for trusted players.
  It takes a full key (`STEAM:7656...`) for a player who is not connected yet. A bare id that matches more than one
  player is refused, and the matching keys are listed.
- `ServerQueue.Reload` (or **Reload Settings**) rereads the settings from the config files, recreates the providers
  and forgets cached and admin-set priorities. Then it looks up the priority of every waiting and playing player
  again, so a change in the priority file moves waiting players at once.

Players who are no longer connected are pruned from the priority cache.

## Reserved slots

**Reserved Slots** is the part of **Total Slots** kept for higher priorities. Players with at least **Reserved Slot
Min Priority** (Supporter by default) use reserved slots first and public slots after that. Regular players only use
public slots.

The public and reserved pools never hold more players together than **Total Slots**, also when the split changes at
run time.

With **Lend Reserved Slots** on, Regular players may also use free reserved slots. A lent slot returns to the
reserved pool when its player leaves.
