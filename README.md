# predict_2D_LDS
Predict class and parameters of 2-dimensional discrete linear dynamical systems from synthetic simulations with set transformers.
<br>
- Input space of set transformer handles time series of different length as well as various amounts of neurons.
- Invariant to order of (neuronal) observarions.
<br>
Neuronal observations generated as $\mathbf{Y} = \mathbf{C}\mathbf{X}$, with  $\mathbf{Y} \in \mathbb{R}^{N \times T}$, $\mathbf{C} \in \mathbb{R}^{N \times L}$ and $\mathbf{X} \in \mathbf{R}^{L \times T}$. $\mathbf{C}$ is the loading matrix. $\mathbf{X}$ from linear dynamical system:
\begin{equation}
\mathbf{x}_{t+1}=\mathbf{A}\mathbf{x}_t
\end{equation}
