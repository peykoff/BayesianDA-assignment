# Fixes for sections 1.5 and 1.6

**What this is:** a check of `germination.ipynb` against the course material (brute-force and Metropolis solution notebooks, async non-conjugate and Metropolis solutions, solved PyMC notebook, MCMC slides). The theory and the results are correct. The changes below only make 1.5 and 1.6 use the same tools and conventions as the course.

**Current results, for reference** (they should not change after the fixes):

| | Grid | Our Metropolis | ChatGPT Metropolis |
|---|---|---|---|
| μ mean ± sd | 28.80 ± 2.16 | 28.86 ± 2.18 | 28.84 ± 2.19 |
| σ mean ± sd | 7.53 ± 1.27 | 7.57 ± 1.28 | 7.54 ± 1.28 |

All snippets below were tested on the current notebook. Run the whole notebook top to bottom after the changes (about 10 s).

---

## Priority fixes

### 1. Use the course diagnostics (ESS, R̂) instead of the lag-10 autocorrelation (1.6)

The course diagnoses chains with `az.summary` (ESS should be > 400, R̂ ≈ 1) and `az.plot_trace`, not with a home-made lag-10 autocorrelation. Replace the cell that starts with `rows = []` by:

```python
import arviz as az

def to_idata(draws):
    """Our draws have shape (steps, chains, 2); ArviZ wants (chains, steps) per parameter."""
    return az.from_dict({"posterior": {"mu": draws[:, :, 0].T, "lam": draws[:, :, 1].T}})

pd.concat({name: az.summary(to_idata(d))[["mean", "sd", "ess_bulk", "ess_tail", "r_hat"]]
           for name, (d, _) in runs.items()})
```

Keep the acceptance rates (`rates`); they are still asked for. Optionally add `az.plot_trace(to_idata(tuned[0]));` for the course-style trace + density plot of both parameters.

Expected ESS (bulk) for μ: **before tuning ≈ 2420, after tuning ≈ 1030, ChatGPT ≈ 5160**; R̂ = 1.00 everywhere.
So tuning to ~50% acceptance *halved* the ESS: smaller steps crawl along the diagonal ridge of the posterior (seen in 1.3). The ChatGPT proposal steps along the ridge and gets the highest ESS.

⚠️ **Update the text that mentions lag-10**: the markdown cell after this table and the **Conclusion** cell both quote lag-10 values (0.46 → 0.71, 0.19). Rewrite them with the ESS numbers above.

> ArviZ note: this uses ArviZ 1.x (`az.from_dict({"posterior": ...})`). On ArviZ 0.x the call is `az.from_dict(posterior={...})`.

### 2. Normalize the grid with `logsumexp` (1.5)

The brute-force notebook normalizes with `np.exp(g - logsumexp(g)) / dtheta`. Same result as ours, but use the course form. In the first 1.5 code cell, replace the `mass = ...` / `mass /= mass.sum()` / `density = ...` lines by:

```python
from scipy.special import logsumexp

density = np.exp(LP - logsumexp(LP)) / (dmu * dlam)   # integrates to 1
mass = density * dmu * dlam                            # probability of each grid cell
```

(`dmu, dlam` must be defined before these lines.) Tested: identical to the current `density`.

### 3. Fix the duplicate log-posterior and the divide-by-zero warning (1.5)

`log_posterior` re-implements `log_post` from 1.4 in a different form (`np.log(abs(offset))`, `y > 0` masking). That form causes the `RuntimeWarning: divide by zero` when μ equals a tested temperature. A vectorized version is still needed (the wide grid and the ChatGPT sampler call it with arrays), so keep the function but write it like `log_lik`:

```python
def log_posterior(mu, lam):
    """Vectorized version of log_post (1.4): works with arrays of mu and lam."""
    offset = x - np.asarray(mu)[..., None]
    log_p = np.log(c) - offset**2 / (2 * np.exp(2 * np.asarray(lam)[..., None]))
    return log_p @ y + np.log1p(-np.exp(log_p)) @ (n - y) + log_prior(mu, lam)
```

Tested: no warning, same values as the current function, and `log_posterior(25, np.log(8)) == log_post(25, np.log(8))`.

### 4. Plot the marginal posteriors in 1.5

The task asks for the marginals; right now they only appear in the 1.6 comparison plot. Add after the first 1.5 cell:

```python
fig, axes = plt.subplots(1, 2, figsize=(10, 3.5))
axes[0].plot(mu_grid, marginals[0])
axes[0].set(xlabel=r"$\mu$ (°C)", ylabel="posterior density", title=r"Marginal posterior of $\mu$")
axes[1].plot(lam_grid, marginals[1])
axes[1].set(xlabel=r"$\lambda = \log \sigma$", title=r"Marginal posterior of $\lambda$")
plt.tight_layout()
```

Add one sentence: μ is right-skewed (longer tail towards high temperatures, the ridge), λ is roughly symmetric.

### 5. Show histograms before *and* after tuning (1.6)

The assignment asks to "show how the sampling performs before and after the adjustment", and the course Metropolis notebook shows trace + histogram for each setting. The histogram cell (`fig, axes = plt.subplots(2, 2, ...)`) only covers the tuned run. Add the untuned run:

```python
fig, axes = plt.subplots(3, 2, figsize=(10, 9), layout='constrained')
for name, draws, row in zip(('manual before tuning', 'manual after tuning', 'chatgpt 6.2'),
                            (initial[0], tuned[0], correlated[0]), axes):
    ...  # rest of the loop unchanged
```

Then mention in the markdown below it whether the untuned histograms are rougher.

---

## Nice to have

6. **Trace of λ too (1.6):** the trace cell plots only μ (`draws[:800, :, 0]`). Either add a second row with `draws[:800, :, 1]`, or rely on `az.plot_trace` from fix 1.
7. **Credible intervals (1.5/1.6):** the course reports an interval next to the mean. Quick version from the tuned chains:
   ```python
   mu_all, lam_all = tuned[0].reshape(-1, 2).T
   np.quantile(mu_all, [0.025, 0.975]), np.quantile(np.exp(lam_all), [0.025, 0.975])
   ```
   Gives μ ∈ [25.3, 33.8] °C and σ ∈ [5.4, 10.4] °C (95%). `az.summary` from fix 1 also reports one (94% HDI by default in older ArviZ).
8. **Consistent headings/names:** sub-headings in 1.6 say "manual" and "chatgpt 6.2" in plots and tables; the markdown headings say "Own implementation" and "AI implementation (generated with ChatGPT)". Pick one naming.

## Do not change

- **The ChatGPT code cell (1.6.b):** the assignment asks to report the AI code as generated, including its comments.
- **`np.random.seed(0)`** in our Metropolis: the numbers in the text depend on it.
- **Acceptance test `np.log(u) < Δ`** and the acceptance rate counted after burn-in: equivalent to the course rule (and more robust), keep them.

## AI use

These fixes were prepared with AI assistance (Claude). Mention it in the AI-use statement at the top of the notebook.
