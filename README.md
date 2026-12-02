# Tiny Spreadsheet (20261201) — a make.fun entry by @kreutzx

[![bounty](https://make.fun/badge/tiny-spreadsheet-01-run-20261201.svg)](https://make.fun/bounty/tiny-spreadsheet-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-spreadsheet-01-run-20261201)
[![rank](https://make.fun/badge/tiny-spreadsheet-01-run-20261201/kreutzx/tiny-spreadsheet/rank.svg)](https://make.fun/bounty/tiny-spreadsheet-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-spreadsheet-01-run-20261201)
[![reward](https://make.fun/badge/tiny-spreadsheet-01-run-20261201/kreutzx/tiny-spreadsheet/reward.svg)](https://make.fun/bounty/tiny-spreadsheet-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-spreadsheet-01-run-20261201)

Entry for the make.fun bounty linked above, by @kreutzx.

A formula-to-JS spreadsheet engine: each formula is transpiled to a
JavaScript expression over thunked cell getters, implementing the
kit's SPEC.md exactly — coercions, first-error order, lookups, date
serials and #CIRC! cycle detection. Verified cell-for-cell against
make.fun's own evaluator on the practice set (801/801). The readable
source (engine.ts) is Brotli-packed into the committed main.ts by
pack.mjs.

## Build notes

Formulas compile ahead of time to JS over thunked getters; order,
lazy errors, and cycles fall out of JS evaluation. `pack.mjs`
Brotli-packs `engine.ts` into `main.ts`.

Size: payload 3,543 B; `main.ts` 4,972 B. Ties break on size and
the #50 line is 1,484 B — top-50 hinges on the sealed set's smaller
perfect entries. Bytes stay as packed.
