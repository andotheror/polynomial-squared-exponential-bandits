# Sharp Regret for Polynomial and Squared Exponential Bandits

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/sharp-regret-for-polynomial-and-squared-exponential-bandits.html) | [DOI](https://doi.org/10.5281/zenodo.25673919)

What cumulative regret is optimal in stochastic bandits with polynomial, squared exponential or Matérn kernel rewards?

For squared exponential kernels on a cube of fixed dimension d, the minimax expected regret over T rounds is √T (log T / log log T)^(d/2). This matches the known lower bound and removes a factor √(log T) from the previous upper bound. The same rate holds on the sphere. For Matérn kernels of every fixed smoothness ν > 0 we obtain the sharp rate T^((ν+d)/(2ν+d)), which was open for ν ≥ 2.

Keywords: polynomial bandits, kernel bandits, squared exponential kernel, Matérn kernel, Gaussian process optimization, cumulative regret, linear bandits

The [first release](main_old_20261224.pdf) remains available.
