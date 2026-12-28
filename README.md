## Set transformers for meta-learning
### Intro
Lightweight set transformer to predict the class and parameters of 2-dimensional discrete linear dynamical systems from synthetic simulations. See the [original](https://proceedings.mlr.press/v97/lee19d.html) and [adapted](https://proceedings.mlr.press/v97/lee19d.html) work of set transformers.

- Input space of set transformer handles time series of different lengths as well as various numbers of neurons.
- Invariant to the order of neurons.
- Backbone predicts class, multiple output heads predict class parameters.

### Dynamical system and generation of observations
Neuronal observations are generated as

$$
\mathbf{Y} = \mathbf{C}\mathbf{X},
$$

where
$\mathbf{Y} \in \mathbb{R}^{N \times T}$,
$\mathbf{C} \in \mathbb{R}^{N \times L}$,
and $\mathbf{X} \in \mathbb{R}^{L \times T}$. <br>
$N$: amount of neurons. $T$: time. $L=2$: dimensionality of latent dynamical system.

The latent state $\mathbf{X}$ follows the 2-dim ($L=2$) linear dynamical system:

$$
\mathbf{x}_{t+1} = \mathbf{A}\mathbf{x}_t,
\qquad
\mathbf{A} \in \mathbb{R}^{L \times L}.
$$

4 (biologically plausible, i.e. non-diverging) 2-dimensional linear dynamical systems are the generators for neuronal observations:
- shear (eigenvalue $\lambda = 1$ with multiplicity 2, non-diagonalizable state matrix $\mathbf{A}$)
- decay to the origin (real eigenvalues $\labmda_{1,2} \in \[0,1\]$)
- spiral to the origin (complex eigenvalues $\lambda_{1,2} = r\exp(\pm i\theta)$, $r<1$)
- marginally stable circle (complex eigenvalues $\lambda_{1,2} = \exp(\pm i\theta)$)
