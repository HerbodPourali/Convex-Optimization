# Convex Optimization via Semidefinite Relaxations

This repository contains a compact project on **semidefinite relaxation (SDR)** methods for non-convex optimization problems.

## Project Summary

Implemented semidefinite relaxations for MIMO detection, Max-Cut, and graph coloring, including hyperplane rounding and Lovász-inspired SDP formulations. Reproduced and analyzed accuracy–runtime trade-offs, demonstrating the effectiveness of convex relaxations compared to classical heuristics.

The project combines a written report with two executable notebooks. The report presents the mathematical derivations and optimization formulations, while the notebooks reproduce the main simulations and visualizations.

## Topics Covered

- **MIMO detection**  
  QCQP formulation, SDR approximation, and comparison with classical detectors such as Zero Forcing (ZF) and MMSE.

- **Max-Cut**  
  Binary quadratic formulation, SDP relaxation, and Goemans–Williamson-style hyperplane rounding.

- **Graph coloring**  
  Partition-matrix formulation, Lovász-inspired SDP relaxation, Wigderson-style ideas, and KMS-style randomized rounding.

- **Accuracy–runtime trade-offs**  
  Comparison between computational complexity and approximation quality across SDR-based and classical approaches.

## Reproducibility Notes

- The notebooks use fixed random seeds for reproducible experiments.
- The experiments are intentionally small enough to run on a standard laptop.
- Runtime measurements are illustrative and depend on hardware, solver choice, and CVXPY backend.
- Larger Monte Carlo simulations would produce smoother error curves at the cost of increased runtime, particularly for SDR-based methods.

## Dependencies

The notebooks mainly use:

- `numpy`
- `scipy`
- `cvxpy`
- `matplotlib`
- `networkx`
- `jupyter`
