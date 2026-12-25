<p align="center"><img src="assets/logo.png" alt="Will of the Necropolis" width="280"></p>

# Will of the Necropolis

**Status:** ✅ CAST — built and verified 2026-12-25 · **the fourteenth spell — the book is complete**
**Capabilities:** `std.sys.Stdio` only — it guards what it is handed.

The failsafe at the threshold, and the last spell in the book: the one that keeps all the others standing. A degraded-mode guard that reads probe results — which parts of a system still stand — and renders the verdict:

- **health 100** → `mode=full`: everything stands, no orders
- **floor < health < 100** → `mode=degraded`: fallback orders for the fallen only
- **health ≤ floor** → `mode=last_stand`: the will refuses the fall — fallbacks for the fallen *and* hold orders for everything still standing

Every fallen probe must have a declared fallback, or the will cannot hold it: a **BREACH** is named and the exit is 1. A guard that cannot name its fallback is a hope, not a will.

```
WILL health=33 mode=last_stand
HOLD api
FALLBACK db -> cached
THE WILL HOLDS
```

## Receipts (2026-12-25)

- `blood check` ok · `blood lint` 0 findings · `blood test` **4/4** (full, degraded, last stand, the breach)
- Cross-check: **50 randomized stands** — modes, orders, breaches, and exit codes match an independent Python implementation exactly

## The law

Blood is early pre-alpha: no backward compatibility before 1.0, an ownership checker with known gaps, unaudited cryptography/TLS. Everything in this org is **laboratory work** — no keys, no payments, no production, no real secrets. Claims are only what the receipts show.
