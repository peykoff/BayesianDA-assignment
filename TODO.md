# TODO before submission

Open items for `germination.ipynb`, checked on 2026-12-16 at commit `a7a5de4`.
Deadline: **Friday 18 December 2026** according to Mattia's calendar. Confirm date and time on iCorsi.

The notebook runs top to bottom and the results are correct (grid, own Metropolis and AI Metropolis agree:
μ ≈ 28.8 ± 2.2 °C, σ ≈ 7.5 ± 1.3 °C). Nothing below should change these numbers.

Cell numbers are 0-based (the first cell is 0). "Fix N" refers to `FIXES_1.5_1.6.md`, which has the code snippets.

---

## 1. Must do

- [ ] **AI-use statement (cell 0).** It only mentions formatting and 1.6.b. List all the AI use that really happened,
      including the fixes and reviews prepared with Claude (`FIXES_1.5_1.6.md`, this file). Each author checks their own part.
- [ ] **Typo (cell 0):** "impagination of the matematical formulas".
- [ ] **Wrong statement in 1.2 (cell 18):** "the prior predicts a peak around 20–24 °C". The prior predictive is centred
      on 20 °C: the medians are 19 / 21 / 19 seeds at 16 / 20 / 24 °C.
- [ ] **Comments in our own code (cells 44, 46, 53).** The assignment asks for comments in the code; these cells have almost none.
- [ ] **`RuntimeWarning: divide by zero` in 1.5 (cells 44 and 46).** Caused by `np.log(abs(offset))` in `log_posterior`,
      which also duplicates `log_post` from 1.4 (fix 3).

## 2. Should do

- [ ] **Second region in the log-likelihood plot (cells 26–27).** There is a small local maximum at μ ≈ 18, σ ≈ 2.2,
      about 17 log units below the main one. Negligible, but not commented. Hint: what happens at 16 and 20 °C if the peak is between them?
- [ ] **Answer the farm's question (new final section).** The text asks which room temperature to choose.
      Model-based numbers: expected germination ≈ 46% at 20 °C vs ≈ 87% at 28 °C; 95% interval for μ ≈ [25.3, 33.8] °C.
      State that this extrapolates beyond the tested range and relies on the bell shape and c = 0.9.
- [ ] **Check the expectations of 1.1.d.** 1.3 does it in words. Add the posterior correlation between μ and λ (≈ 0.90).
- [ ] **Plot the marginal posteriors in 1.5.** They are computed there but only shown in 1.6 (fix 4).

## 3. Nice to have

- [ ] **Prior sensitivity:** with prior sd of μ = 10 instead of 5, the posterior mean goes from 28.8 ± 2.2 to 30.9 ± 3.2 °C.
      "Above 20 °C" is robust, the exact value is not.
- [ ] **ESS and R-hat in 1.6** instead of, or next to, the lag-10 autocorrelation (fix 1). If it is replaced, also update
      the texts that quote lag-10 (cells 61 and 63).
- [ ] **Histograms before tuning too (cell 59)** (fix 5). Traces, acceptance rates and autocorrelation already show before/after.
- [ ] **Normalize the grid with `logsumexp`**, as in the course (fix 2). Same result.
- [ ] **Trace of λ**, not only μ (cell 57) (fix 6).
- [ ] **Credible intervals** next to means and sds (fix 7).
- [ ] **One name per implementation:** "manual" / "chatgpt 6.2" in plots vs "Own" / "AI implementation" in the headings (fix 8).

## 4. Last steps

- [ ] **Restart & Run All**, then save: the saved execution counts are out of order (cells 17, 40, 57, 59).
- [ ] Re-read every number quoted in the text against the new output.
- [ ] Check on iCorsi which file format is required, and submit.

---

*Prepared with AI assistance (Claude).*
