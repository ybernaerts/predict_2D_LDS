# predict_2D_LDS
Predict class and parameters of 2-dimensional discrete linear dynamical systems from synthetic simulations with lightweight set transformers. See the [original](https://proceedings.mlr.press/v97/lee19d.html) and [adapted](https://proceedings.mlr.press/v97/lee19d.html) work.

- Input space of set transformer handles time series of different lengths as well as various numbers of neurons.
- Invariant to the order of neuronal observations.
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
