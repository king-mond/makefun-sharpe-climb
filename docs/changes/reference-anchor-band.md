# Trust the reference sleeves more, trade the repricing less

Three constant changes, no structural change:

- `strategy/index.js`: `ANCHOR_W` 0.35 -> 0.8. Inside the baseline, the
  anchor sleeve (secondary drift/persistence estimator) carries most of
  the book and the primary drift sleeve the rest, instead of the reverse.
- `strategy/joint-book.js`: `REFERENCE` 55 -> 85. The final joint book
  weighs the reference book (the other sleeves read as implied returns)
  more heavily against the whole-prefix forecast.
- `strategy/execution.js`: `BAND` 1.4 -> 3.5. The execution layer's
  no-trade band around the daily reference widens, so small repricings
  are left untraded and turnover falls slightly.

## Why

Each axis was swept on its own against the head and moved monotonically
over a range, with the same sign on both 16-path halves of the public
samples and on mirrored copies of the samples (log prices negated, which
flips every drift's sign; the head scores Sharpe 6.81 there against 6.70
on the samples as published, so the mirror is a fair second draw for
sign-symmetric changes). The earlier cost-band candidate
(`COST_MULT` 0.11 -> 0.16, `INIT_COST_MULT` 0.018 -> 0.03) was measured
first and rejected: delta -0.029 on the samples, -0.043 mirrored.

## Public-sample backtest (tools/backtest.mjs, 32 paths, in-sample)

Candidate Sharpe 6.97 against head 6.70, delta +0.271, SE 0.103,
rho 0.992, margin 0.335, t -0.63 against the check's 4.25; mean gross
0.562, invested 99.4%, turnover 0.98x the head's, delta at doubled costs
+0.335, peek ic_hour 0.007, deterministic. On the mirrored samples the
delta is +0.289. This is below the margin implied by the head's sample
Sharpe, so on these numbers alone it would not clear the desk check if
the head scores as high on the hidden paths; it is submitted as the best
measured candidate, not as a proven gain.
