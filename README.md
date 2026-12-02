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

The engine lives in `engine.ts` as a formula→JS-thunk transpiler:
every cell formula is compiled ahead of time into a JavaScript
expression whose cell references become calls to thunked getters, so
evaluation order, lazy error propagation, and cycle detection all
fall out of ordinary JS evaluation instead of a hand-rolled
interpreter loop. The transpiler targets the kit's SPEC.md semantics
exactly — coercions, first-error ordering, lookup functions, date
serials, and `#CIRC!` detection included.

`pack.mjs` then Brotli-packs that readable source into the committed
`main.ts`, which is the artifact the grader actually runs. Correctness
was verified cell-for-cell against make.fun's own evaluator on the
full practice set: 801/801 cells matching.

Size figures for the packed artifact: the Brotli payload is 3,543 B
and the committed `main.ts` file is 4,972 B in total. A perfect score
is expected on the sealed set, since the practice set already matches
801/801 — but the ranking tie-break is broken on entry size, and the
current #50 line sits at 1,484 B, well under this build. So a top-50
finish also depends on how many smaller perfect-scoring entries the
sealed set attracts; this entry's bytes are deliberately left exactly
as packed rather than traded against correctness for size.
