## Linear Solver

PolyFEM offers several linear solver options based on compilation options. For more information, see [PolySolve](../polysolve.md) a stand-alone linear solver wrapper library used by PolyFEM.

Options: `AMGCL`, `Eigen::BiCGSTAB`, `Eigen::CholmodSupernodalLLT`, `Eigen::ConjugateGradient`, `Eigen::DGMRES`, `Eigen::GMRES`, `Eigen::LeastSquaresConjugateGradient`, `Eigen::MINRES`, `Eigen::PardisoLDLT`, `Eigen::PardisoLU`, `Eigen::SimplicialLDLT`, `Eigen::SparseLU`, `Eigen::UmfPackLU`, `Hypre`, `Pardiso` 


## Nonlinear Solver

To solve nonlinear formulations, PolyFEM mainly uses Newton's method (`Newton`, the default) or L-BFGS (`L-BFGS`). The [JSON specification](../json_defaults_and_spec.md) lists the other methods, such as gradient descent and ADAM. The method `BFGS` requires a dense linear solver: `Eigen::LLT`, `Eigen::LDLT`, or `Eigen::PartialPivLU`.

The settings for the solver are stored inside the field `"solver/nonlinear"`. General settings include:

* `"solver"`: the method
* `"grad_norm_tol"` (default: `1e-10`): convergence tolerance on the norm of the gradient
* `"x_delta_tol"` (default: `0`, not used): convergence tolerance on the norm of the update direction
* `"norm_type"` (default: `"L2"`): norm used by the convergence checks, `"L2"` ($L^2$), `"Linf"` ($L^\infty$), or `"Euclidean"` (of the vector of coefficients). For the $L^2$- and $L^\infty$-norm, the tolerances of elastic problems are relative to `"characteristic_length"` (default: the bounding box diagonal) and `"characteristic_force_density"` in `"solver/advanced"`.
* `"max_iterations"` (default: `500`): maximum number of iterations to spend solving
* `"allow_non_grad_convergence"` (default: `false`): whether to log convergence through a criterion other than the gradient norm as a success instead of an error

The solver stops at the first criterion that is satisfied.

When optimizing a function it is natural to check for a zero (up to tolerance) gradient as this signifies an extremum. However, it is also possible to use the convergence criterion of [Li et al. [2020]](https://ipc-sim.github.io/), where instead of the gradient's norm the update direction's $L^\infty$-norm is used: set `"x_delta_tol"` and `"norm_type": "Linf"`. This provides two benefits: (1) it expresses the convergence criteria in the units of the variable (e.g., distance for elasticity) which (2) avoids applying small updates that lead to a marginal change in the variables. Note: this criterion has been well tested for nonlinear elasticity, but your mileage may vary for other formulations.

### Newton's Method

A (projected) Newton's method with line search.

### L-BFGS

A quasi-Newton method, L-BFGS requires more iterations than the full Newton's method but avoids expensive linear solves.

Reference: https://en.wikipedia.org/wiki/Limited-memory_BFGS<br>
Acknowledgments: The L-BFGS solver is implemented using the [LBFGS++](https://github.com/yixuan/LBFGSpp) library.

## Line Search

The line search selects the step along the update direction. The method is set with `"line_search/method"` inside `"solver/nonlinear"`. All the methods start from the largest valid step (finite energy, no collisions) and reduce it until their criterion is satisfied.

### Robust Armijo

`RobustArmijo` (default): the same criterion as `Armijo`; when the change of the energy is too small to be computed accurately, it is estimated from the gradients.

### Armijo

`Armijo`: the energy has to decrease by at least a fraction (`"Armijo/c"`) of the decrease predicted by the gradient.

### Backtracking

`Backtracking`: the energy has to decrease, or the norm of the gradient if it is already small (`"use_grad_norm_tol"`).

### Residual Backtracking

`ResidualBacktracking`: the norm of the gradient has to decrease.

### None

`None`: the largest valid step is used without a search.
