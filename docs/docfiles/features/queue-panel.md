---
sidebar_position: 8
title: Queue panel
---

# Queue panel

`ServerQueueWidget` is a ready-made panel with an address box, **Join** and **Leave** buttons, the state, the queue
position and the wait estimate.

Create it from the class as it is, or make a Widget Blueprint with it as parent to style it. Add any of these
widgets, with exactly these names, and the panel drives them:

| Name | Type |
|---|---|
| `AddressBox` | Editable Text Box |
| `JoinButton` | Button |
| `LeaveButton` | Button |
| `StatusText` | Text Block |
| `PositionText` | Text Block |
| `WaitText` | Text Block |

**On Display Updated** fires after every update, for anything else you want to show. See the
[queue panel example](../blueprint/provider-and-ui-examples#queue-panel).

## Why the player is not queued

When the player is not queued, the status line says why: queue full, party disbanded, removed by an admin, version
mismatch, server shutting down or reservation expired. **Get Problem Text** returns the same text.

## Your own UI

For a UI of your own, use these from the Blueprint library:

| Function | Use |
|---|---|
| **Get Client State Text** | Text for the client state |
| **Format Estimated Wait** | Text for the wait estimate |
| **Get Join Result Text** | Text for the result in **On Join Refused** |
| **Get Reject Reason Text** | Text for the reason in **On Rejected** |
| **Get Reservation Expired Text** | Text for **On Reservation Expired** |

See [Client Blueprint](../blueprint/client).
