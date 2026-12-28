## Set transformers for meta-learning
Lightweight set transformer to predict the class and parameters of 2-dimensional discrete linear dynamical systems from synthetic simulations. See the [original](https://proceedings.mlr.press/v97/lee19d.html) and [adapted](https://proceedings.mlr.press/v97/lee19d.html) work of set transformers.

- Input space of set transformer handles time series of different lengths as well as various numbers of neurons.
- Invariant to the order of neurons.
- Backbone predicts class, multiple output heads predict class parameters.

Neuronal observations are generated as

$$
\mathbf{Y} = \mathbf{C}\mathbf{X},
$$

where
$\mathbf{Y} \in \mathbb{R}^{N \times T}$,
$\mathbf{C} \in \mathbb{R}^{N \times D}$,
and $\mathbf{X} \in \mathbb{R}^{D \times T}$.

The latent state $\mathbf{X}$ follows the linear dynamical system

$$
\mathbf{x}_{t+1} = \mathbf{A}\mathbf{x}_t,
\qquad
\mathbf{A} \in \mathbb{R}^{D \times D}.
$$

4 (biologically plausible, i.e. non-diverging) 2-dimensional linear dynamical systems are the generators for neuronal observations:
- shear (eigenvalue $\lambda = 1$ with multiplicity 2, non-diagonalizable state matrix $\mathbf{A}$)
- decay to the origin (real eigenvalues $\in \[0,1\]$)
- spiral to the origin (complex eigenvalues $r\exp(\pm i\theta)$, $r<1$)
- marginally stable circle (complex eigenvalues $\exp(\pm i \theta)$)
