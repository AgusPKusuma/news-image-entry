# Thursday World Desk

A deterministic 1024 × 1024 PNG news cover for make.fun's 3 December 2026 image bounty. `main.ts` draws every pixel and glyph with Node's standard library only; it needs Node 22 and writes `entry.png` into `MAKEFUN_OUTPUT_DIR` (default `out`).

Run:

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
```

The drawing uses a hand-authored bitmap font and vector-like shapes. Event selection and date checks are documented in [notes.md](notes.md).
