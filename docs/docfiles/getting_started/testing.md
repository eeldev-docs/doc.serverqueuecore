---
sidebar_position: 6
title: Testing
---

# Testing

## Locally

Run the server with `-server` as in the [Demo](demo), and the clients as **Standalone** games from the editor or with
`-game`:

```bash
UnrealEditor.exe YourProject.uproject -game -windowed -log
```

Then run `ServerQueue.Join 127.0.0.1` in each client's console, or use your own menu. Use
`-QueueTotalSlots=1 -QueueGracePeriod=0` on the server so a second client has to queue, and `ServerQueue.Status` on the
server to print the beacon state, the slots and the queue.

Every client needs its own player id. A second connection with the same id, for example two games on one Steam
account, takes over the first one's place.

## Checking an installed copy

The automation tests are not shipped with the plugin. To check an installed copy, use the demo:

1. Start a server on the demo map with one slot (see [Demo](demo), step 1).
2. Start three clients and press **Join** in each. The first gets in; the others wait with their position shown.
3. Close the first client: the next one gets the slot. A client that connects straight to the game port while the
   server is full is refused.
4. Run `ServerQueue.Validate` on the server and check that it reports no errors.

If a step fails, see [Troubleshooting](../reference/troubleshooting). Before shipping, run the [production checklist](../reference/production-checklist).

For Steam verification, see [Steam](../features/steam#testing).

## Your own tests

The queue logic lives in `FServerQueueCore`, which has no networking and takes the current time on every call, so
your own tests can drive it directly. See [C++](../cpp/cpp-overview).
