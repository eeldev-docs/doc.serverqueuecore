---
sidebar_position: 5
title: Production checklist
---

# Production checklist

Run these checks with the client and server builds you intend to ship. Use a staging server for disconnects and provider failures.

## Server setup

- [ ] Match plugin versions on client and server. Check each playable map’s Game Mode and Game Session Class, including map overrides.
- [ ] Run **Tools → Validate Server Queue Setup** and review the startup log. Confirm **Queue beacon listening** shows the expected driver and port.
- [ ] Check that no router or host maps the game or beacon port to another number: clients travel to the port the game server listens on, and the server browser publishes the beacon's own port.
- [ ] Check the server log for `Queue tokens are not checked`: it means your game session does not pass login options to the queue.
- [ ] Join from outside the host network. Check both queue entry and travel into the game. For [P2P](../features/listen-servers-p2p), verify the actual drivers on both sides.
- [ ] Check **Total Slots**, **Reserved Slots**, lending, party size and queue limit against your intended capacity. Test with both regular and privileged players.

## Identity and permissions

- [ ] Replace the example’s demo providers and ticket strings. Verify identity before granting priority, reserved slots or admin actions. Keep **Trust Player Identity** off unless your login system already verifies the ID.
- [ ] If all new players must be verified, configure an [auth provider](../features/player-verification) and disable **Allow Direct Join**. Try a direct connection with a free slot and confirm it is refused.
- [ ] For HTTP, use HTTPS and supply the secret through the server environment (default `SERVERQUEUE_HTTP_SECRET`). Keep secrets out of client builds, source control and shared logs.
- [ ] Test a valid ticket, an invalid ticket and an unavailable provider. Confirm failed verification cannot grant a slot. For [Steam verification](../features/steam), use your own app ID and separate client accounts.

## Admission and recovery

- [ ] Fill the server, queue another player and release a slot. Verify that only the eligible player travels after any grace period.
- [ ] Let a reservation expire. Confirm another waiting player receives the slot. Test reconnects both inside and outside the configured grace period.
- [ ] Change maps with players waiting. Check their positions after reconnecting and confirm active players can return (this needs a **Reconnect Grace Period** above 0).
- [ ] Call **Shut Down Queue** a few seconds before the server quits, so waiting players are told.
- [ ] Exercise the [server browser](../features/server-browser), queue UI and shutdown message on each target platform. Remove test overrides and repeat a normal join.

For unexpected results, use [Troubleshooting](troubleshooting) and the [settings reference](plugin-settings).
