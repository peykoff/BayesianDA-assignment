# AI-assisted changes to the code

This note lists the changes to the code of `germination.ipynb` that were prepared with the help of an AI assistant (Claude, by Anthropic) on 17 December 2026, during the final review of the notebook. It complements the AI-use statement in the first cell of the notebook and the declared AI implementation of section 1.6.b (generated with ChatGPT).

Only **code cells** were changed. No Markdown cell (text, comments, discussion) was modified: all the explanations and interpretations in the notebook are the group's own.

## Why

The code of sections 1.5 and 1.6.a worked and gave correct results, but it was written in a compact, vectorized style (broadcasting with `[..., None]`, matrix products with `@`, `zip` over generators, a second log-posterior function duplicating `log_post` of 1.4) that differs from the rest of the notebook and from the course labs, had almost no comments, and raised a `RuntimeWarning: divide by zero`. The changes rewrite it in the style of the course labs (explicit `for` loops, Riemann sums, log-domain acceptance), with comments, so that every step can be followed.

## Changes, cell by cell

Cell numbers start from 0.

| Cell | Section | Change |
|---|---|---|
| 2 | Setup | Added `import scipy` and `import pandas as pd` at the top (pandas was previously imported in 1.5). |
| 44 | 1.5.a | Removed the function `log_posterior`, which recomputed the log-posterior of 1.4 in a vectorized way (`np.log(abs(offset))`, the source of the divide-by-zero warning). Normalization of the grid posterior, marginals, means and standard deviations are now written as in the brute-force lab: subtract the maximum, normalize, Riemann sums with `np.sum(...) * dmu`. Comments added. |
| 46 | 1.5.b | The wide grid is evaluated with a double `for` loop over `log_post` of 1.4 (same as in 1.3 and 1.4) instead of the removed vectorized function. Same wide grid, same check. Comments added. |
| 49 | 1.5.c | Only builds the table; the means and standard deviations are now computed in cell 44. |
| 53 | 1.6.a | Own Metropolis rewritten with explicit loops, as in the Metropolis lab: it now uses `log_post` of 1.4 (as stated in the text of 1.6.a), counts accepted proposals with an explicit `if`, and runs the chains with a `for` loop. Same proposal, same log-domain acceptance rule, same seed, same tuning settings. Comments added. |
| 55 | 1.6.b | One line added before the ChatGPT code: `log_posterior = np.vectorize(log_post)`, so that the generated code, which evaluates the four chains at once, uses our log-posterior of 1.4. The generated code itself is unchanged. |
| 57, 59, 64 | 1.6.c | Label `'chatgpt 6.2'` renamed to `'ChatGPT'` in plots and tables. |

## How the changes were checked

The whole notebook was re-run from top to bottom (Restart & Run All) after the changes:

- no warnings or errors;
- every number in the outputs is identical to the previous version (ML and MAP estimates, density integral 1.0, mass outside the grid 1.8·10⁻¹⁴, grid posterior μ = 28.80 ± 2.16 °C, λ = 2.004 ± 0.167, σ = 7.53 ± 1.27 °C, acceptance rates, lag-10 autocorrelations, Metropolis means and standard deviations), so all the numbers quoted in the text remain valid.
