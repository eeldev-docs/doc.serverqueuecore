---
title: Changelog
---

# Changelog

## ServerQueueCore 1.0.0

First release on Fab. ServerQueueCore is no longer in beta.

### New

- **Beacon Net Driver Definition** setting (`-QueueBeaconDriver=`): the queue beacon can use any net driver
  definition, so it can run over a P2P driver such as SteamSockets, SteamCoreSockets or NetDriverEOS without an open
  UDP port. See [Listen servers and P2P](docfiles/features/listen-servers-p2p).
- Queue addresses from P2P drivers: `steam.<SteamID64>:<port>` and `EOS:<ProductUserId>`, with or without brackets.
  For EOS addresses with a socket name, the client travels to the game socket instead of the queue socket.
- Setup validation warns when only one of the game and the queue beacon uses a P2P driver, and reports a missing
  beacon net driver definition by name.
- The "Queue beacon listening" log line shows the driver, its definition, its address and whether the server is a
  listen server.

## ServerQueueCore 0.7.0

### Security

- **Player verification fails closed.** When an auth provider is set but cannot be created (a wrong class path, a
  missing plugin) or is not available, queue joins fail verification and direct logins are refused, instead of being
  let in unverified. See [Player verification](docfiles/features/player-verification#fails-closed).
- **Trusted identity.** VIP, Admin and Supporter priority, reserved slots and priority kick only apply to a player
  whose identity is trusted: verified by the auth provider, marked with **Mark Player Verified**, or every player when
  **Trust Player Identity** is on. Everybody else queues as Regular. Setup validation reports privilege sources and
  priority kick without verification. See [Trusted identity](docfiles/features/player-verification#trusted-identity).
- `ServerQueue.Reload` rereads the settings from the config files and updates whether the queue beacon asks for a
  ticket. When it turns verification on, connected queue clients that were not verified are disconnected; they
  reconnect by themselves with a ticket before they can get a slot.
- **Tickets stay out of the log.** The engine's beacon login line, which carries the whole login URL, is replaced by
  one that only says whether a ticket was sent.
- **HTTP Headers** for the HTTP providers, with a `{secret}` placeholder filled from `-QueueHttpSecret=` or an
  environment variable, so the secret stays out of the config files. Plain `http://` URLs to other hosts are
  reported.

### Slots

- A slot stays held from the start of the login until the player is in the game, and is released when the login
  fails, the connection closes or **Login Timeout** passes.
- The public and reserved pools never hold more players together than **Total Slots**, also when the split changes
  at run time.
- Priority kick keeps the kicked player's slot until they have actually left.
- A waiting player who gets a slot while disconnected keeps the reservation for the rest of their reconnect window.

### Queue

- The [queue panel](docfiles/features/queue-panel) shows why the player is not queued: queue full, party disbanded,
  removed by an admin, version mismatch, server shutting down or reservation expired. **Get Problem Text** returns the
  same text.
- **Get Join Result Text**, **Get Reject Reason Text** and **Get Reservation Expired Text** on the Blueprint library.
- **Start Beacon Host** activates the queue even when **Auto Start Beacon Host** is off.
- A priority answer that arrives after the player left the queue no longer reserves a slot or kicks anyone.
- A client that the server rejects goes to Idle at once, before **On Rejected**.

### Providers

- A failed priority lookup is no longer taken as Regular: the player keeps the last known priority, and the failure
  is not cached. C++ providers that can fail override `LookUpPriority`, see
  [Custom providers](docfiles/cpp/custom-providers).
- The File provider keeps the last valid file when the file cannot be read or parsed.
- Players who are no longer connected are pruned from the priority and verification caches.
- **Reload Settings** and `ServerQueue.Reload` look up the priority of every waiting and playing player again, so a
  changed priority file or provider reorders the queue at once.

### Admin

- `ServerQueue.Priority` takes a full player key (`STEAM:7656...`) for a player who is not connected.
- A bare id that matches more than one player is refused by `ServerQueue.Priority` and `ServerQueue.Remove`, which
  list the matching keys and ask for the full key.
- **Get Player Priority**, **Mark Player Verified**, **Clear Player Verified** and **Is Player Trusted** on the Server
  Queue Subsystem.
- **Remove Player** tells the removed player: they get **On Join Refused** with the new result **Removed By Admin**.
- **Set Player Priority** with an empty player id is ignored.
- **Shut Down Queue** and **Is Shutting Down** on the Server Queue Beacon Host Subsystem tell the waiting players
  that the server is shutting down (**Server Shutting Down**) before it quits.

### Other

- **A new ticket for every connection.** `UServerQueueClientSubsystem::OnMakeAuthTicket()` makes a ticket each time
  the client connects to a queue, reconnects included. It wins over **Set Auth Ticket**.
- **Get Session Queue Address** gives the queue address of a session search result. The server publishes its beacon
  port in the online session (`BEACONPORT`). See [Server browser](docfiles/features/server-browser).
- A session created after the map loaded gets the queue length and beacon port at once.
- Command line `-QueueLendReservedSlots` turns on **Lend Reserved Slots**.
- `ServerQueue.Validate` warns when GameNetDriver and BeaconNetDriver use different driver classes.
- Builds on Unreal Engine 5.5 to 5.9, Win64 and Linux.
- Tooltips for every Project Setting and Blueprint node.
- The automation tests are no longer shipped with the plugin. See [Testing](docfiles/getting_started/testing).
- License: the Fab End User License Agreement and the Standard License for the listing.

## Server Queue Steam 0.1.0

First release of the [Steam](docfiles/features/steam) add-on. Needs ServerQueueCore 1.0.0 or later.

- Steam session ticket verification through SteamCore PRO, on SteamCore's or the engine's Steam online subsystem.
- Players verified by Steam count as trusted, so their priorities and reserved slots apply.
- **Allow Family Sharing** can refuse players who borrowed the game.
- Tooltips for Project Settings and Blueprint nodes.
- The automation tests are no longer shipped with the plugin.

## ServerQueueCore 0.6.0

### New

- **Party queues.** Friends can queue together. The leader queues with the other members' ids, each member joins the
  leader's party, and the party holds one place in the queue and gets all its slots at once. See
  [Parties](docfiles/features/parties).
- **Join Queue With Party**, **Join Queue As Party Member** and **On Party Updated** on the client subsystem. Members
  keep asking while the leader's party is not in the queue yet.
- New settings **Max Party Size** and **Party Form Timeout**, with setup validation.
- New join results **Party Too Large**, **Party Not Found**, **Not In Party** and **Party Disbanded**.
- Console commands `ServerQueue.JoinWithParty` and `ServerQueue.JoinParty`.
- The queue panel shows the party status: "Waiting for your party (2 of 4 here)".
- **Get Player Queue Id** on the Blueprint library.

### Changed

- The queue protocol is now version 3. Clients and servers must run the same plugin version.
- `SQ_QUEUE` and **On Queue Status Changed** count waiting players, party members included.

## ServerQueueCore 0.5.0

First release: queue beacon with token-gated logins, priorities from permission providers, player verification,
priority kick, queue panel, demo map, setup validation and server browser integration.
