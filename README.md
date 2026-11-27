# png-squeeze-01 — Squeeze screenshots into the smallest PNG

An entry for make.fun's `png-squeeze-01-run-20261127` bounty. `main.ts`
(Node 22, built-in modules only, nothing to install) reads every screenshot
in `/input/<id>/image.png` and writes the same image back to
`/output/<id>/image.png`, losslessly and as small as it can manage.

## How it works

1. **Decode** the stored input PNG by hand (chunk walk, `node:zlib`
   inflate, unfilter) into an RGBA buffer.
2. **Reduce the colour type** to the smallest one that still holds every
   pixel exactly — palette + tRNS for ≤ 256 colours, grey / grey+alpha for
   grey images, RGB + tRNS for one transparent colour over an opaque image,
   plain RGB when opaque, RGBA otherwise. The RGB of fully transparent
   pixels is preserved by the palette and tRNS encodings.
3. **Filter each row** by trying all five PNG filters and keeping the best
   under a byte-entropy estimate (and, for smaller images, also under the
   classic sum-of-absolute-residuals heuristic — both candidate streams are
   compressed and the smaller finished file wins).
4. **Compress** with a from-scratch DEFLATE: hash-chain LZ77 match search,
   a zopfli-style cost-based optimal parse (two rounds, the cost model
   re-estimated from the first parse), and length-limited Huffman codes
   built with package-merge. `node:zlib` level 9 on the same stream is kept
   as a safety candidate; the smallest result wins.

The program is fully deterministic — no clock, no randomness, every search
budgeted by operation counts — so the grader's two runs produce identical
bytes. If an instance surprises it, the stored input PNG is copied through
unchanged (valid and exact, just large).

## Running it locally

```sh
MAKEFUN_INPUT_DIR=<kit>/practice/input MAKEFUN_OUTPUT_DIR=out-test node main.ts
```

## Results on the practice set

Estimated total ≈ **640,922 of 1,000,000**, against the house baseline's
≈ 420,399 measured the same way — ahead on every instance (one exact
tie). Full per-instance table, method notes, and the runtime
(~27 s of the 60 s budget, byte-identical across runs) are in
METHODOLOGY.md.
