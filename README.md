# Seed germination: Bayesian data analysis assignment

Assignment for the course *Bayesian Data Analysis and Probabilistic Programming* (SUPSI, DTI.M-D5030E).
A farm tests how the temperature of its germination room affects the share of seeds that germinate.
We model the germination probability as a bell-shaped curve of temperature and infer its optimum μ
and width σ = e^λ from 5 batches of 25 seeds.

**Authors:** Petar Neykov, Mattia Loi, Artem Starodubtsev

## Contents

All the work is in [`germination.ipynb`](germination.ipynb):

| Section | Topic |
|---|---|
| 1.1 | Probabilistic model: priors, binomial likelihood, expectations from the data |
| 1.2 | Prior predictive check |
| 1.3 | Maximum likelihood estimation |
| 1.4 | Maximum a posteriori estimation |
| 1.5 | Brute-force (grid) posterior: marginals, means and standard deviations |
| 1.6 | Metropolis sampling: own implementation vs. an AI-generated one |

## Running it

Requires Python 3 with `numpy`, `scipy`, `matplotlib` and `pandas`:

```bash
pip install numpy scipy matplotlib pandas
jupyter notebook germination.ipynb
```

Run all cells top to bottom; the whole notebook takes about 10 seconds.

## Use of AI

AI tools were used in this assignment; see the AI-use statement at the top of the notebook.
