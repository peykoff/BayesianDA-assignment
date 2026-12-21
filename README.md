# Seed germination: a Bayesian analysis

Assignment for the course *Bayesian Data Analysis and Probabilistic Programming* (SUPSI, DTI.M-D5030E).

A farm wants to germinate a new vegetable variety and must choose the temperature of its germination room. A first trial tested five temperatures in a room that cannot go above 20 °C. We model how germination depends on temperature, infer the optimal temperature with Bayesian methods, and recommend a temperature for the new room.

**Authors:** Petar Neykov, Mattia Loi, Artem Starodubtsev

## Data

25 seeds per temperature, counted after 7 days:

| Temperature (°C) | 4 | 8 | 12 | 16 | 20 |
|---|---|---|---|---|---|
| Germinated seeds | 0 | 1 | 2 | 5 | 10 |

Germination is still rising at 20 °C, so the optimum lies outside the tested range.

## Model

Each seed at temperature $x_i$ germinates independently with probability $p_i$, given by a bell-shaped curve:

$$
y_i \mid \theta \sim \text{Bin}(n_i, p_i), \qquad p_i = c \exp\left(-\frac{(x_i - \mu)^2}{2\sigma^2}\right), \qquad c = 0.9
$$

- $\mu$: optimal temperature
- $\sigma = e^{\lambda}$: temperature tolerance (width of the curve)
- $c$: maximum germination rate, known from the seed supplier

Priors: $\mu \sim \mathcal{N}(20, 5^2)$ and $\lambda \sim \mathcal{N}(\log 8, 0.5^2)$, independent. The model is not conjugate, so the posterior is approximated numerically.

Germination curves drawn from the prior, with the observed rates (black dots):

![Germination curves drawn from the prior](images/prior_curves.png)

## What the notebook does

| Section | Content |
|---|---|
| 1.1 | Probabilistic model, role of the parameters, expectations from the data |
| 1.2 | Prior predictive check: germination curves and simulated experiments drawn from the prior |
| 1.3 | Likelihood in 2D and maximum likelihood estimate |
| 1.4 | Unnormalized posterior and maximum a posteriori estimate |
| 1.5 | Grid approximation of the normalized posterior: marginals, means, standard deviations |
| 1.6 | Metropolis sampling: our implementation vs. an AI-generated one (ChatGPT), with ESS and R-hat diagnostics |

## Main results

Because all data lie on the rising side of the curve, the data pin down a combination of $\mu$ and $\sigma$ (a long diagonal ridge in the likelihood), not each one separately. The prior shortens the ridge and pulls the MAP (✕) below the ML estimate (★):

![Likelihood and unnormalized posterior with the ML and MAP estimates](images/likelihood_posterior.png)

| Estimate | $\mu$ (°C) | $\sigma$ (°C) |
|---|---|---|
| Maximum likelihood | 31.1 | 8.7 |
| Maximum a posteriori | 28.3 | 7.2 |
| Posterior mean ± sd (grid) | 28.8 ± 2.2 | 7.5 ± 1.3 |

The grid and both Metropolis samplers agree within about 0.1 °C for $\mu$. The AI sampler, which uses a correlated proposal along the ridge, mixes better: bulk ESS for $\mu$ is about 5,160, against about 1,030 for our tuned sampler. R-hat ≈ 1 for all runs.

Marginal posteriors from the four Metropolis chains (histograms) against the grid approximation (dashed line):

![Marginal posteriors: Metropolis chains vs. grid](images/marginals_metropolis_vs_grid.png)

Metropolis samples over the grid posterior (contours). The posterior is a tilted region along the ridge:

![Metropolis samples over the posterior contours](images/samples_over_posterior.png)

**Recommendation:** about 28 °C, with an expected germination of 87% (46% at the current 20 °C). This is an extrapolation beyond the tested range, so a second trial between 24 and 32 °C is advisable.

## Running the notebook

```bash
pip install numpy scipy matplotlib pandas "arviz>=1.3,<2"
jupyter notebook germination.ipynb
```

Run all cells from top to bottom; it takes about 10 seconds. The ArviZ diagnostics in 1.6 require ArviZ 1.x.

## Repository

| File | Content |
|---|---|
| `germination.ipynb` | The full analysis, with code, plots and comments |
| `images/` | Figures from the notebook used in this README |
| `AI_CODE_CHANGES.md` | AI-assisted changes to the code during the final review |
| `README.md` | This file |

## Use of AI

AI tools were used in this assignment. See the AI-use statement at the top of the notebook; section 1.6.b contains an implementation generated with ChatGPT, reported as such.
