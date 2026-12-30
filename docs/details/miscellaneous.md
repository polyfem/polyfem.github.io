## Understanding solver logs

The nonlinear solver will log a debug message per iteration with some useful information. Take the following example log:

```
[polyfem] [debug] [SparseNewton][RobustArmijo] iters=4 Δf=0.204298 ‖∇f‖=849.687 ‖∇f‖_rel=10.6602 ‖Δx‖=0.000118159 ‖Δx‖_rel=0.00148243 Δx⋅∇f(x)=-0.0303153 1/2Δx^THΔx=nan (stopping criteria: iters=500 Δf=0 ‖∇f‖=1e-06 ‖∇f‖_rel=1e-10 ‖Δx‖=3.31662e-05 ‖Δx‖_rel=0 Δx⋅∇f(x)=-0 1/2Δx^THΔx=0)
```

The terms in order they appear are:

* `[SparseNewton][RobustArmijo]`: the solver and the line search
* `iters`: the iteration number
* `Δf`: the change of the objective function `f`
* `‖∇f‖`: the norm of the gradient of `f`
* `‖∇f‖_rel`: the norm of the gradient relative to the first iteration
* `‖Δx‖`: the norm of the update direction to our optimization variables (e.g., displacements/positions for elasticity)
* `‖Δx‖_rel`: the norm of the update direction relative to the first iteration
* `Δx⋅∇f(x)`: the dot product between these values (this is a measure of how much progress we can expect the optimization can make)
* `1/2Δx^THΔx`: the Newton decrement (`nan` if it is not computed)
* `stopping criteria`: the tolerances of the values above; the optimization stops when the magnitude of one of the values is below its tolerance (`0` disables a criterion), and fails if it reaches the maximum number of iterations

The norm and the tolerances are options of the [nonlinear solver](solvers.md#nonlinear-solver).
