# Forget drift faster, charge trades honestly, trade less

One theme in three parts: the book believes its own forecasts too
much for too long, and pays too often to act on them.

Drift memory. The drift posterior remembers old hours too long, so
stale evidence anchors today's estimate:

- `strategy/drift-phases.js`: `FADING` 0.0005 -> 0.003, so an old
  hour's say about today's drift decays six times as fast.
- `strategy/trend-level.js`: `TRUST` 0.025 -> 0.06, so each hour's
  phase evidence is handed on to the drift phases more fully.

Cost honesty. Two places undercharge trading, and one rebalances
too eagerly:

- `strategy/challenger.js`: `CM_BASE` 0.08 -> 0.14 and
  `CM_ADAP` 0.15 -> 0, so the challenger QP charges more for its
  trades and no longer relaxes that charge adaptively.
- `strategy/execution.js`: `BAND` 1.4 -> 2.1, a wider deadband so
  small rebalances are skipped instead of paying to chase them.

The joint book and the sleeves. The book leans a little less on its
own forecast and more on the reference book, by an amount that
depends on how strong the forecast is:

- `strategy/joint-book.js`: `AVERSION` 38 -> 37, `REFERENCE`
  55 -> 65 with the effective reference weight conditioned on the
  forecast's information-ratio norm (strong forecast, trust it;
  weak forecast, lean on the reference), clamped to 0.8-1.25x the
  base. `GROSS_BONUS` 4.1e-5 -> 5.0e-5 and `LONG_RUN` 0.75 -> 0.9.
- `strategy/index.js`: anchor sleeve share up (`ANCHOR_W`
  0.35 -> 0.5, `ANCHOR_MOM` 0.2 -> 0.1), `PRIM_GAMMA` 11.6 -> 17,
  `OUTER_HEAD_W` 0.3 -> 0.5.
- `strategy/volatility.js`: `MARKET.square` 1 -> 1.1 in the GARCH
  refit, shifting variance attribution from the market factor to
  each symbol's own shocks (the own-square axis agrees in sign).

Evidence, honestly labelled. On the 32 public samples against the
head (official backtester) the paired gain is +0.44 annualised
Sharpe (SE 0.10, shrunk estimate 0.38, rho 0.990), mean gross
0.529 against the head's 0.547, turnover 0.89x the head's, and
+0.47 with trading costs doubled; peek hourly IC 0.011,
deterministic, both floors pass. These samples are public and
in-sample, so that number is an upper bound, not a promise: an
earlier, weaker version of this same change measured +0.27 on
these samples and about zero on fresh paths, which is exactly the
gap to expect here too. What argues for this version anyway: each
piece was kept only where it helped on both sample halves and
under the mirrored transform (the last layer alone: halves
+0.23/+0.09, mirrored +0.19, clock-shifted +0.14/+0.14), stronger
sample-only versions (faster fading still, a larger gross bonus, a
much larger reference weight) were turned down, and on fresh paths
from a generator of our own the last layer adds about +0.32/+0.02
with the learnable patterns on and about 0.00 with them off. The
mechanisms are also the kind that should transfer: shorter drift
memory, honest cost charges and a wider deadband do not depend on
any particular path.
