# Seed germination assignment — improvement suggestions

Review of `germination.ipynb` (state on 2026-12-14, last commit `045bbc1` "1.5 1.6").
All sections 1.1–1.6 are present and the numerical results agree with each other
(grid, manual Metropolis and AI Metropolis all give μ ≈ 28.8 °C, λ ≈ 2.00, σ ≈ 7.5 °C).

---

## A. Required by the assignment PDF (still missing)

| # | Item | Where | PDF reference |
|---|---|---|---|
| A1 | Fill in the **AI-use statement** (point out AI code, explain it in your own words, how you tested it, what could be improved) | cell 0 | p. 1, "Use AI responsibly" |
| A2 | Discuss **at least two differences** between the manual and the AI Metropolis (now only one sentence) | 1.6 | 1.6 |
| A3 | Answer in text: do the chains **overlap well**? Does the trace show **strong correlation**? Are the results **consistent** with each other and with the grid? | 1.6 | 1.6 |
| A4 | Add a **comment/discussion** to 1.5 and **comments in the code** of 1.5–1.6 | 1.5, 1.6 | p. 3, "clearly state all the steps of your reasoning with text, formulas, and comments in your code" |
| A5 | Answer "**Is there anything you can do to improve the AI code?**" | 1.6 | p. 1 |

## B. Bugs / cleanup

- [ ] **Bug:** cell 56 assigns `stats = {...}`, which overwrites `scipy.stats`. Re-running earlier cells without restarting the kernel will fail → rename the variable.
- [ ] Remove the leftover `# TODO` comments in `log_lik` (1.3.c).
- [ ] Manual Metropolis uses `np.random` without a seed → results are not reproducible. Use a seeded `np.random.default_rng(...)`.
- [ ] Two log-posterior functions do the same thing (`log_post` in 1.4, `log_posterior` in 1.5): keep one, or explain why the vectorized one is needed.
- [ ] Uniform writing style: 1.5–1.6 markdown is all lowercase and terser than 1.1–1.4.
- [ ] Final **Restart & Run All** before submission (cell 36 has output but no execution count).

---

## C. Improvements (optional, ordered by value)

### C1. Answer the farm's question
The problem statement says the farm must **choose the room temperature**, but the notebook never returns to it.
Add a short final "Conclusions" section:
- compute from the posterior samples P(μ > 20 °C | y) — how likely is it that the optimum lies above the current room's limit?
- give a practical recommendation (e.g. run a second trial at 24–32 °C before investing in a new room).

### C2. Check the expectations stated in 1.1.d
The PDF explicitly says *"You will check your answer in the following sections."* Add a paragraph that compares the 1.1.d predictions with the results:
- μ expected above the tested range → confirmed (posterior mean ≈ 28.8 °C);
- rising side of the curve well determined, μ and σ separately poorly determined → confirmed by the curved "banana" region. Quantify it with the posterior correlation between μ and λ from the samples.

### C3. Posterior germination curves
Counterpart of the 1.2 figure: draw θ from the Metropolis samples instead of the prior and plot p(x) on [0, 45] °C with a credible band.
Uncertainty should grow beyond 20 °C. Optional: posterior predictive at the untested temperatures (24–40 °C), compared with the prior predictive of 1.2.

### C4. Prior vs posterior
Overlay the prior densities on the marginal posteriors of μ and λ (1.5). Shows how much the data actually taught us.

### C5. Stronger MCMC diagnostics (tools from lessons 03–04)
- **Effective sample size (ESS)** for each run → turns the observation "50% acceptance but higher autocorrelation" into a number (after tuning, lag-10 autocorrelation goes from 0.46 to 0.70; the AI version drops to 0.19).
- **R-hat** across the 4 chains.
- **Scatter of the samples over the posterior contour** → shows the banana shape and why a correlated proposal explores it better. Best argument for the differences discussion (A2).
- **Autocorrelation vs lag** plot instead of the single lag-10 value.
- Show the trace of **λ** too, not only μ.

### C6. Ideas for "improve the AI code" (A5) — to develop yourselves
- The pilot run's early iterations (before convergence) are used to estimate the proposal covariance: is that a problem?
- Should the covariance be rescaled? Look up the "2.38²/d optimal scaling" rule for Metropolis.
- How was the AI code tested? (Agreement with the grid already does this — state it explicitly.)

---

**Priority if time is short:** A1–A5 and B first, then C1, C2 and C5 (ESS + scatter).
