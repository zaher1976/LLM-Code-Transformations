# Verification of research package 0.2.0

Verified on 26 November 2026 using the existing recorded data only.

- Historical remeasurement reproduced all 908 paired metric rows and both
  seven-metric structural summary tables at tolerance 1e-10 relative/1e-12 absolute.
- The offline M3/M6 replay reproduced every archived report CSV and the
  documentation-construct counts: 582 complete comparisons, 119 complete triplets.
- All 76 archived targeted-case observables were reproduced under
  PYTHONHASHSEED=20261102. These are snippet tests with controlled fixtures.
- M7 replay matched all 1,080 submitted labels, nine per-item agreement results
  and descriptive metric profiles. Sixteen synthetic software checks passed.
- The complete package contains its own SHA-256 manifest. The ZIP hash is in
  `release_packages/0.2.0/SHA256SUMS.txt` at repository root.

The nine M7 kappas are defined (each item has category variation) and equal
1.000. No pooled kappa, Gwet AC1, reliability bootstrap or reliability threshold
is reported. Numerical agreement cannot establish independent annotation.

Source audit concerns are retained separately: 11 pairs labelled no removal
lost explanatory text; four of seven layout-only labels accompanied changed
ASTs; 74 excerpts labelled consistent lacked explanatory documentation
(72 had no docstring/comment and two contained tool directives only).
Original labels are retained, not automatically corrected. Documentation
fidelity is not estimated from the consistency labels.

The manuscript and AI-use disclosure were not edited by this repository update.
The previous root reports retain their historical 910-pair scope.
