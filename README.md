# Recovering maxima from calibration risk curves near a moving minimum

Atsuo Sadahiro · [ORCID](https://orcid.org/0009-0007-0245-0426) · Version 1.0.0

[Hexagon preprint](https://hexagonmath.org/2612.06997v1). The source files match the submitted archive (SHA-256 `587488bfc9289ea4fb3213910e2843b849a4a4be354417bd19e4b8ec365feb62`). Build with two passes of `pdflatex -no-shell-escape -halt-on-error main.tex`.

## Reproduction

Run `sha256sum -c SHA256SUMS` in the extracted companion directory. The numerical checks use the Python standard library and were tested with CPython 3.12.16.

Run `python3 replay.py` from this directory with assertions enabled. The script runs eleven checks in a temporary directory, compares their output after stripping surrounding whitespace and compares twelve CSV tables byte for byte. See replay20.log for the expected summary. Floating-point formatting can vary by platform.

The submitted figure is included. To redraw it separately with ReportLab 4.4.10, run `mkdir -p plot && (cd plot && python3 ../figure.py)`. Compare rendered pages because PDF timestamps may vary.

## Guide to the checks

- 04 checks the height-game constructions.
- 06 checks prescribed radii, phase weights and selected optimization examples.
- 07 checks finite subsets and weight thresholds.
- 08 checks the peak sets, counterexample and two-location ratios.
- 09 checks the critical separation and margin examples.
- 10 checks finite-radius budgets.
- 12 checks the two response charts, initial reply equation, opposite anchors and tail equations. The failed 8r bracket is an intentional negative control.
- 14 checks Lemma 3 directly on physical bands using rational arithmetic. The CSV displays rounded values. Its frozen_tail column is the asymptotic tail expression, not a measured risk.
- 18 checks the RC1 weights, margins, domination, rounding near the midpoint, the old sufficient condition (S), and the single-curve lower witness at z=1. S_slack_power equals c0 times (a-(4-T)/2)^q minus Delta/4. The legacy 08 and 09 examples are retained for regression. The analytic proofs in Sections 4 and 5 cover the continuum of conditions and real powers. The finite checks do not certify those proofs.
- 19 checks RC2 Section 5. It brackets the optimizer and loss with fractions for integer powers, checks near-peak terms, tests the central interval estimate in the m=3 gap and checks positivity for one common remainder bound. separation19.csv gives exact fractions. Delta is the width loss, Phi the margin loss, and Lambda the smaller loss. RC1 used the symbol (S) for a stronger condition than RC2. The historical hashes are not part of the current replay.
- 20 compares both differentiated terms and the moving root against independent centered differences of the original expressions on 1,950 second-branch cases. The CSV contains a 30-row sample. RC2 had a sign error in the second derivative expression along the path, corrected in v1. These are numerical regression tests.

## Scope and attribution

These finite checks do not independently establish the general proofs. ChatGPT contributed extensively to the manuscript, mathematical arguments and verification code. The manuscript contains the disclosure.

© 2026 Atsuo Sadahiro. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit the author, link the license and indicate changes.
