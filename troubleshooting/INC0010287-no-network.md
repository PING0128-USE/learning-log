# INC0010287: Desktop PC has no internet

**Level:** 1 · **Priority:** P3 · **Area:** Networking (physical layer) · **Date:** Dec 2026

## Issue
A warehouse supervisor's desktop PC had no network: no email, no stock system. The network icon showed a globe with a line through it. The colleague at the next desk was working normally.

## Troubleshooting
1. **Scope:** only one user affected, so the switch, router and internet connection are fine. Focus on this PC and its connection.
2. **Physical layer first:** asked the user to check the cable at the back of the PC → plugged in firmly, but **no link lights**.
3. Ran **Windows Network Diagnostics** → *"Ethernet: Network cable unplugged"*.
4. Ran `ping 8.8.8.8` → `PING: transmit failed. General failure.` (expected: layer 3 cannot work while layer 1 is down).
5. Asked the user to follow the cable to the wall plate (ports **W-114** and **W-115**) → the cable end was lying on the floor; the cleaners had knocked it out the night before.
6. Plugged into W-114 → still no link. Plugged into W-115 → link lights on, network connected.

**Root cause:** network cable knocked out of the wall port.

## Resolution
1. Reconnected the cable to wall port W-115 (W-114 is not patched).
2. User confirmed **email and the stock system** were both working.
3. Suggested labelling the cable so it is not unplugged again.

## Resolution notes (as written in the ticket)
> User had no internet on desktop PC.
> Cause: network cable knocked out of wall port by cleaners.
> Reconnected cable to W-115 (W-114 is dead/not patched). Cable labelled.
> User confirmed email and stock system working. Resolved.

## What I learned
- In an office, PCs connect to a **wall port** → patch panel → switch in the comms room, not straight to a router.
- Not every wall port is live. A port only works if it is **patched** to the switch. Wall port labels (e.g. W-114) match the patch panel, so it helps to record dead ports in the ticket.
- **Fix the lower layer before testing a higher one.** If there is no link light, `ping` will always fail.
- Check that **everything** the user needs works before closing, and think about how to stop it happening again.
