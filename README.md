# Optimizer Comparison: GD, SGD, Momentum & Adam

Implements all four optimizers from scratch — without any ML library — and benchmarks them on the convex bowl `f(x, y) = x² + y²` with global minimum at (0, 0). Plots convergence curves for all four simultaneously.

## Optimizers implemented (from scratch)
- **Gradient Descent** — standard batch update
- **SGD** — gradient descent with added stochastic noise
- **Momentum** — accumulates gradient history with decay `β = 0.9`
- **Adam** — adaptive learning rates with bias correction (`β₁=0.9`, `β₂=0.999`)

## Key observations
- SGD converges fastest early due to noise-driven exploration
- Momentum overshoots slightly before settling
- GD is smooth but slower
- Adam is consistent and robust — best overall for complex problems

## Tech
Python, NumPy, Matplotlib

## Run
```bash
jupyter notebook optimizer_comparison_gd_sgd_momentum_adam.ipynb
```
