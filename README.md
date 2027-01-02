# Sharp Regret for Polynomial and Squared Exponential Bandits

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/sharp-regret-for-polynomial-and-squared-exponential-bandits.html) | [DOI](https://doi.org/10.5281/zenodo.25673919) | [alphaXiv](https://www.alphaxiv.org/abs/2701.polynomial-squared-exponential-bandits)

We determine the minimax expected cumulative regret of stochastic bandits with squared exponential kernels on the cube. For fixed dimension $d$, the rate is $\sqrt{T}(\log T/\log\log T)^{d/2}$, matching the known lower bound without logarithmic slack. The previous upper bound was larger by a factor $\sqrt{\log T}$. The same rate holds on the sphere and an upper bound of this order holds on compact subsets of any real algebraic set whose complexification is smooth of dimension $d$. For Matérn kernels of every fixed smoothness $\nu>0$ we obtain the sharp rate $T^{(\nu+d)/(2\nu+d)}$, which was open for $\nu\ge2$, by charging approximation error only within each local regression. The underlying polynomial bandit bound is $O_d(\sqrt{DT})$ for $D$ monomials, uniformly in degree and without restrictions on the coefficients beyond bounded rewards. We obtain it from a geometric criterion for linear bandits. The criterion counts regions of bounded local complexity after every change of metric. A penalized design controls the number of samples in each previous region. Reserving independent observations preserves this geometry across elimination phases, and a tournament estimates the elimination threshold without paying for the maximum estimation error over regions.

Research question: What is the minimax cumulative regret in kernelized bandits with the Gaussian radial basis function (RBF) kernel? The sharp bound removes the extra square root of a logarithm in the previous upper bound.

Keywords: polynomial bandits, kernel bandits, squared exponential kernel, Matérn kernel, Gaussian process optimization, cumulative regret, linear bandits

The [first release](main_old_20261224.pdf) remains available.
