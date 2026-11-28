# png-squeeze — a lossless PNG re-encoder for screenshots

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/drop9490-ship-it/png-squeeze-encoder/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/drop9490-ship-it/png-squeeze-encoder/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

Entry for make.fun's ["Squeeze screenshots into the smallest PNG, 27 November 2026"](https://make.fun/bounty/png-squeeze-01-run-20261127) bounty ($100 in USDC).

One program (`main.ts`, Node 22, no dependencies) re-encodes a set of
1280×720 RGBA screenshots losslessly into the smallest PNG it can: every
pixel's RGBA decodes exactly, including fully transparent pixels' colour.

## How it squeezes

- **Colour-type reduction** — palette (≤256 colours, tried in count,
  luminance and first-seen order), grey / grey+alpha, RGB / RGBA, and a
  tRNS key when a single transparent value covers all transparent pixels.
- **Per-row filter choice** — fixed filters, the minimum-sum heuristic, the
  fewest-distinct-pairs heuristic, and brute force (each row's five filters
  actually compressed with the preceding 32 KiB as dictionary, smallest kept).
- **Band re-optimisation** — the winning form's filter choice is re-decided
  in 120-row bands, scored with the real level-6 compressor and kept only
  when the whole-stream level-9 deflate is smaller.
- **Final deflate** — level 9 / memLevel 9, default and filtered strategies
  (plus the level-6 stream), smallest wins. Output is deterministic:
  two runs write byte-identical files.

Output is exactly what the scorer's decoder reads: bit depth 8, not
interlaced, colour type 0/2/3/4/6, chunks IHDR, PLTE (type 3 only), tRNS,
IDAT, IEND, correct CRCs, IDAT one zlib stream.

## Run it

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Reads `$MAKEFUN_INPUT_DIR/<id>/image.png` (default `/input`), writes
`$MAKEFUN_OUTPUT_DIR/<id>/image.png` (default `/output`). One run covers
the whole set of 8 in ~38 s on one CPU (limit 60 s).

## Practice-set results (kit scorer)

| instance | theme | bytes | scale bytes | points / 1000 |
|----------|-------|------:|------------:|--------------:|
| i001 | flat  | 12,496 | 13,547 | 718 |
| i002 | rich  | 48,771 | 55,063 | 743 |
| i003 | alpha | 105,679 | 107,892 | 680 |
| i004 | grey  | 105,518 | 110,521 | 697 |
| i005 | flat  | 16,552 | 18,669 | 742 |
| i006 | rich  | 177,798 | 185,295 | 694 |
| i007 | alpha | 60,324 | 64,285 | 708 |
| i008 | grey  | 24,897 | 26,807 | 714 |

**Total: 552,035 bytes, score 712,023** — beats the house baseline
(fixed-paeth 1.0.0, score 420,399, 708,151 bytes) and beats the kit's
scale compressor on all 8 instances.
