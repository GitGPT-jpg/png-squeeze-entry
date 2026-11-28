# png-squeeze-entry

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/competitions/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/GitGPT-jpg/png-squeeze-entry/rank.svg)](https://make.fun/competitions/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/GitGPT-jpg/png-squeeze-entry/reward.svg)](https://make.fun/competitions/png-squeeze-01-run-20261127)

Lossless PNG re-encoder for the [make.fun](https://make.fun) bounty
**png-squeeze-01-run-20261127 — "Squeeze screenshots into the smallest PNG, 27 November 2026"**.

`main.ts` (Node 22, standard library only) reads each `/input/<id>/image.png`
(1280×720 RGBA) and writes the same pixels back as the smallest PNG it can build:
colour-type reduction (palette / grey / grey+alpha / RGB / RGBA, plus a tRNS key
instead of an alpha channel), per-row filter screening (fixed filters, minimum-sum
and fewest-pairs heuristics, then brute-force filter choice weighed by zlib),
and final deflates at several zlib levels/strategies, keeping the smallest file.
Every output is decoded back and compared pixel-for-pixel before it is written,
with a plain RGBA fallback if the check ever fails. Deterministic: two runs
write identical bytes.

Practice-set score (kit scorer, 8 instances): **705,347 / 1,000,000**
(house baseline fixed-paeth 1.0.0: 420,399), all 8 instances answered,
about 16–20 s for the whole set on one CPU (wall budget 60 s).

## License

MIT — see [LICENSE](LICENSE).
