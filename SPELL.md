# Will of the Necropolis — the spell

**Status:** Cast — the fourteenth spell of the first writing; the book is complete.

## Purpose

The failsafe at the threshold: the one that keeps all the others standing. A degraded-mode guard that reads probe results — which parts of a system still stand — and renders the verdict:

- **health 100** → `mode=full`: everything stands, no orders
- **floor < health < 100** → `mode=degraded`: fallback orders for the fallen only
- **health ≤ floor** → `mode=last_stand`: the will refuses the fall — fallbacks for the fallen *and* hold orders for everything still standing

Every fallen probe must have a declared fallback, or the will cannot hold it: a **BREACH** is named and the exit is 1. A guard that cannot name its fallback is a hope, not a will.

## Protocol

The first line declares the floor: `will: floor=35`. Then the probes and the fallback declarations:

```
probe api ok
probe db down
fallback db cached
```

The verdict:

```
WILL health=50 mode=degraded
FALLBACK db -> cached
THE WILL HOLDS
```

Health is the standing share of the probes, as a percentage. In `last_stand`, every standing probe also earns a `HOLD <name>` order.

## Failure modes

- A fallen probe with no declared fallback: `BREACH <name> no fallback declared`, the run closes `THE WILL BREAKS`, exit 1. The breach is the headline, not a footnote.
- The guard renders orders from the probes it is fed. It does not probe anything itself and executes no order: it is the verdict, not the hand.

## Limits

The declared operating limit is 1,048,576 input bytes and 1,000 ms of execution. The host enforces the limits.
