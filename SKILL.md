# Will of the Necropolis — agent brief

You call this spell by piping a declared stand to the binary `will_of_the_necropolis`. You never modify the spell.

## Call

```
will_of_the_necropolis < stand.txt     # first line: will: floor=<n>; then probe and fallback lines
```

## Output

`WILL health=<h> mode=<mode>`, then the FALLBACK and HOLD orders — or BREACH lines — closing with `THE WILL HOLDS` (exit 0) or `THE WILL BREAKS` (exit 1).

## Rules for the caller

- The spell renders a verdict from the probes you feed it. It does not probe, and it does not execute the orders it prints. Never present its verdict as a live system's state or its orders as carried out.
- A breach is the result. Report the breached name first, not last.
- Every fallen probe needs a declared fallback before the run. Declaring one after seeing the breach is a new run, and the first run's breach stays on the record.
