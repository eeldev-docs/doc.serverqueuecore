---
sidebar_position: 6
title: Login rules
---

# Login rules

With `ServerQueueGameSession` (or your own game session calling `CaptureLoginOptions`), the game server checks every
login:

| Player | Result |
|---|---|
| Has no player id | Refused: "ServerQueue: the server requires a player id." |
| Is already in the game | Refused: "ServerQueue: this player is already logged in." |
| Holds a reservation and presents its token | Let in; the slot is held until the login finishes |
| Holds a reservation, wrong or missing token | Refused: "ServerQueue: invalid queue token." |
| In their grace period, with their token or without one | Let in |
| In their grace period, wrong token | Refused: "ServerQueue: invalid queue token." |
| No slot, and an auth provider is set but not available | Refused: "ServerQueue: player verification is not available. Try again later." |
| No slot, and all of the direct join conditions below hold | Let in |
| No slot otherwise | Refused: "ServerQueue: the server is full. Join through the queue." |

A player without a slot can join directly only when **Allow Direct Join** is on, a slot is free for their priority,
nobody with the same or a higher priority is waiting, and they are not in the queue themselves. The "server is full"
message is also used when **Allow Direct Join** is off.

A reservation lasts **Reservation Timeout** (30 s). From the start of the login until the player is in the game, the
slot stays theirs; it is released when the login fails, the connection closes or **Login Timeout** (120 s) passes.
A player who leaves the game keeps their slot for **Reconnect Grace Period** (120 s, 0 turns it off), so they can
come back without queueing. This includes players your game kicks itself; only a [priority kick](priority-kick) frees
the slot at once. Refuse a kicked player in your own login check if they must not come back.
