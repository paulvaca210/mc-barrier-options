# Monte Carlo Pricing of Barrier Options under LMM

Implementation and numerical study of the random walk algorithm from
Krivko & Tretyakov (2013), *Application of simplest random walk algorithms
for pricing barrier options*, applied to three exotic interest rate
derivatives:

- **Barrier caplet** (single-asset, closed-form available)
- **Multi-asset trigger swap** (11 correlated LIBORs, no closed form)
- **Barrier swaption** (implicit non-linear barrier under LMM)

The algorithm achieves **weak order-1 convergence** in time step `h`,
compared to order 1/2 for naive Euler, and uniformly handles all three
products with the same scheme — an advantage over the Brownian Bridge,
which fails on the multi-asset cases.

## Repository structure

- `report/report.pdf` — full technical report (mathematical background,
  implementation details, numerical experiments).
- `notebooks/pricing_barrier_options.ipynb` — Jupyter notebook
  reproducing all numerical results.
- `paper/Krivko_Tretyakov_2013.pdf` — original paper.

## Key results

| Product | Reference | Our MC (best h) | Relative error |
|---------|-----------|-----------------|----------------|
| Barrier caplet (T=9) | 6.57e-2 (closed form 4.3) | 6.57e-2 ± 1.4e-4 | < 0.1 % |
| Trigger swap | 5.46e-2 (paper MC ref) | 5.53e-2 ± 6.2e-4 | 1.3 % (within IC) |
| Barrier swaption | 0.15556 (Rebonato) | 0.15484 ± 6.2e-4 | 0.5 % |

Variance reduction via antithetic sampling + Black 76 control variate on
the caplet reaches a **23x variance ratio**, equivalent to 4.6M paths for
200k simulated trajectories.

## Running the notebook

```bash
pip install -r requirements.txt
jupyter notebook notebooks/pricing_barrier_options.ipynb
```

Note: the notebook imports several Python modules (`models.py`,
`schemes.py`, etc.) that constitute the core architecture of the project.
These modules are not currently included in this release (lost during a
hardware incident), but the notebook output remains fully readable and
self-documented.

## References

Krivko, M., & Tretyakov, M. V. (2013). *Application of simplest random
walk algorithms for pricing barrier options*. arXiv:1211.5726.
