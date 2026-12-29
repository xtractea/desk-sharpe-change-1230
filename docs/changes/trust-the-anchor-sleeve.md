# Trust the anchor sleeve, and trade the repricing less

The head blends three readings of the same prefix — the anchor sleeve, the
primary drift sleeve and the challenger QP — and then re-decides the result in
the joint book against the whole-prefix forecast. Each layer dilutes the one
before it, and the execution layer pays venue fees following daily repricings
that are mostly estimate noise.

This change shifts weight toward the steadier readings and widens the
no-trade band, in four places:

- `strategy/index.js`: the anchor sleeve's share of the baseline blend goes
  from 0.35 to 0.65. Its drift estimate is Student-t weighted, depth-aware and
  scored by its own shadow book; the primary sleeve keeps a minority voice.
- `strategy/index.js`: the reference book handed to execution and the joint
  book is weighted 0.65 toward the baseline blend instead of 0.30, so the
  challenger tilts the baseline rather than replacing it.
- `strategy/joint-book.js`: `REFERENCE` rises from 55 to 90, keeping the joint
  book nearer the reference answer — the sleeves behind it already price their
  own trades — and letting the prefix forecast tilt it.
- `strategy/execution.js`: the no-trade band widens from 1.4 to 4.2 times a
  leg's one-way cost, so small daily repricings no longer pay the fee plus
  impact to follow estimate movement.

Public samples (`tools/backtest.mjs`, 32 paths, in-sample): Sharpe 6.97
against the head's 6.70, a gain of about +0.27 at a return correlation of
0.990, mean gross 0.563 against 0.547, turnover about 0.96x the head's, and
the gain grows to about +0.35 with every cost doubled. The same samples
mirrored (log prices reflected) give about +0.20, and started 72 hours late
about +0.05; both sample halves are positive. Peek signature about 0.007.
