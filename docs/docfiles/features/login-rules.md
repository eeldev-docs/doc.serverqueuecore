---
sidebar_position: 6
title: Login rules
---

# Login rules

With `ServerQueueGameSession` (or your own game session calling `CaptureLoginOptions`), the game server checks every
login:

| Player | Result |
|---|---|
| Holds a reservation and presents its token | Let in; the slot is held until the login finishes |
| Holds a reservation, wrong or missing token | Refused |
| In their grace period (with or without token) | Let in |
| No slot, a slot is free for them and **Allow Direct Join** is on | Let in |
| No slot otherwise | Refused: "ServerQueue: the server is full. Join through the queue." |
| An auth provider is set but not available | Refused: "ServerQueue: player verification is not available. Try again later." |

A reservation lasts **Reservation Timeout** (30 s). From the start of the login until the player is in the game, the
slot stays theirs; it is released when the login fails, the connection closes or **Login Timeout** (120 s) passes.
A player who leaves the game keeps their slot for **Reconnect Grace Period** (120 s, 0 turns it off), so they can
come back without queueing.
