# Evidence — Will of the Necropolis

Original receipts recorded 2026-12-25 at the cast; retrofit receipts re-run fresh 2026-12-27 (Milestone 3). Toolchain: blood 0.0.23 (#304e45c1, store vintage #ce5d0f30).

- `blood check` — pass.
- `blood lint` — 0 findings.
- `blood test` — 4 of 4 pass: full, degraded, last stand, the breach.
- Binary: `will_of_the_necropolis`, 172,760 bytes, native ELF.
- Fixtures: `fixtures/stand.txt` (floor 35; api standing, db fallen with a declared fallback) → `WILL health=50 mode=degraded`, `FALLBACK db -> cached`, `THE WILL HOLDS`, exit 0. The same stand without the fallback line → `BREACH db no fallback declared`, `THE WILL BREAKS`, exit 1.
- Independent implementation: at the cast, 50 randomized stands — modes, orders, breaches, and exit codes matched an independent Python implementation exactly.
- Independent review: pending. The spell stands at Cast, not Verified.
