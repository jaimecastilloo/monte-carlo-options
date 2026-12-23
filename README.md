# Pricing options with Monte Carlo

A Monte Carlo option pricer in Python, checked against Black-Scholes, that compares two ways of getting an accurate price with fewer simulations.

**For an at-the-money Asian call, Latin Hypercube Sampling (LHS) cuts the variance about 4.5 times. A control variate cuts it more than 1,000 times**, so 1,000 corrected paths are worth more than a million plain ones.

![Variance reduction by strike for LHS and the control variate](figures/control_variate.png)

## What is inside

[`monte_carlo_options.ipynb`](monte_carlo_options.ipynb) prices options from scratch in Python and tests each step against an exact result where one exists.

| Step | Checked against |
|---|---|
| European call | Black-Scholes price |
| Asian call | Exact formula for its geometric-average version |
| Latin Hypercube Sampling | One sample per interval in every input; error measured by replication |
| Control variate | Prices from the uncorrected simulation; gain predicted by the correlation |
| Delta, gamma and vega | Black-Scholes Greeks |

## Main results

| Case | Variance reduction from LHS |
|---|---|
| European call, one step | over 1,000× at 1,024 paths, growing with the number of paths |
| Same European call, 12 steps | about 4× |
| Asian call, 12 dates, at the money | about 4.5× |

| Asian call, 12 dates | LHS | Control variate | Both |
|---|---|---|---|
| Deep in the money (strike 70) | about 100× | about 1,500× | about 2,000× |
| At the money (strike 100) | about 4.5× | about 1,300× | about 1,900× |
| Far out of the money (strike 130) | about 1× | about 75× | about 90× |

- LHS removes the error from the separate effect of each random input, but not from their combinations. That is why the same option gains so much less when it is simulated in 12 steps.
- The usual standard error formula is wrong for LHS, because its samples are not independent. I measure the error by repeating each experiment.
- The control variate prices a geometric-average Asian call on the same paths. Its exact price is known, so its error reveals the error of the arithmetic one. LHS needs no such knowledge, which makes it more general.
- Reusing the same random numbers makes simulated Greeks usable. With fresh numbers each time, the gamma error is many times larger than gamma itself.

![Convergence of plain Monte Carlo and LHS](figures/convergence.png)

## Run it

```bash
pip install -r requirements.txt
jupyter notebook monte_carlo_options.ipynb
```

It takes about a minute and needs no data or accounts. The random seed is fixed, so the numbers are reproducible.

## Background

The comparison between plain sampling and LHS extends my bachelor's thesis at Universidad Politécnica de Madrid, where I applied it to brain-imaging simulations.

**Assumptions:** constant volatility, no jumps, no dividends or trading costs. Accuracy is compared for the same number of paths, not the same computing time.

Jaime Castillo Píriz
