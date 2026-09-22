# Quantum Optimization using QAOA: Solving the Max-Cut Problem on Weighted Graphs

An implementation and empirical analysis of the **Quantum Approximate Optimization Algorithm (QAOA)** for the NP-hard Maximum Cut (Max-Cut) problem on weighted graphs, benchmarked against classical baselines.

## Authors

- **Varun Teja Chundru**
- **Tapasvini Adapala**

**Course:** CS 59300-05: Introduction to Quantum Computing
**Semester:** Fall 2025

## Overview

The **Maximum Cut (Max-Cut)** problem is a fundamental combinatorial optimization problem in graph theory. Given an undirected graph, the goal is to partition the vertices into two disjoint sets such that the total weight of edges between the two sets is maximized.

### Why Max-Cut Matters

- **VLSI Circuit Design:** Partitioning circuit components to minimize inter-partition wiring
- **Network Analysis:** Load balancing and network partitioning
- **Image Segmentation:** Separating foreground from background
- **Statistical Physics:** Equivalent to finding the ground state of the Ising model

### Computational Complexity

Max-Cut is **NP-hard**. The brute-force approach requires examining all 2^n possible partitions for n vertices, which becomes intractable beyond roughly 30–40 vertices.

## QAOA Approach

**QAOA** (Farhi et al., 2014) is a variational hybrid algorithm designed for near-term (NISQ) devices. A quantum circuit prepares a parameterized state; a classical optimizer tunes the parameters to maximize the expected cut value.

### Algorithm Structure

QAOA uses alternating layers of:
1. **Cost Unitary U_C(γ):** Encodes the Max-Cut objective via the Ising Hamiltonian
2. **Mixer Unitary U_M(β):** Enables exploration of the solution space via X-rotation gates

The cost Hamiltonian is

```
H_C = Σ_(i,j)∈E  (w_ij / 2) (I − Z_i Z_j)
```

Classical parameter optimization uses **COBYLA**.

## Features

- **QAOA Implementation:** Parameterized quantum circuits for weighted Max-Cut at configurable depth p
- **Classical Baselines:**
  - Brute-force exact solver (n ≤ 12)
  - Goemans-Williamson SDP relaxation (0.878 worst-case approximation guarantee)
- **Experiments:** Approximation ratio across graph sizes and QAOA depths
- **Visualizations:** Graph partitions, circuit diagrams, convergence traces, measurement distributions, parameter landscapes, and baseline comparisons
- **IBM Quantum:** A commented code template for hardware execution is included in the notebook (results reported here are from simulation only)

## Requirements

```bash
pip install qiskit qiskit-aer networkx cvxpy matplotlib numpy scipy qiskit-ibm-runtime
```

### Dependencies

- **Qiskit / Qiskit Aer:** Circuit construction and simulation
- **NetworkX:** Graph construction and manipulation
- **CVXPY:** Convex optimization for the Goemans-Williamson SDP relaxation
- **NumPy/SciPy:** Numerical computation
- **Matplotlib:** Visualization

## Project Structure

```
qaoamaxcut/
├── qaoa_maxcut_weighted.ipynb     # Main Jupyter notebook — full implementation
├── qaoa_maxcut_weighted.pdf       # PDF export of the notebook
├── qaoa_maxcut_weighted.html      # HTML export of the notebook
├── Quantum_Optimization_Max-Cut_using_QAOA.pdf  # Project report / slides
├── project_proposal_plan.pdf      # Initial project proposal
├── qaoa_circuit_diagram.png       # QAOA circuit visualization
├── parameter_landscape.png        # Expected cut over (γ, β) at p=1
├── parameter_landscape_with_optimization.png
├── qaoa_convergence.png           # Optimizer convergence trace
├── qaoa_probability_distribution.png
├── qaoa_measurement_distribution.png
├── performance_comparison.png     # QAOA vs GW across graph sizes
├── depth_comparison.png           # Effect of QAOA depth
└── README.md
```

All code lives in the single notebook; there is no separate module or test suite.

## Usage

1. Clone the repository:
```bash
git clone https://github.com/varunteja99/qaoamaxcut.git
cd qaoamaxcut
```

2. Install dependencies (see above).

3. Open and run the notebook:
```bash
jupyter notebook qaoa_maxcut_weighted.ipynb
```

## Experimental Setup

- **Graph instances:** random weighted graphs (Erdős–Rényi), 6, 8, 10, 12, 14, and 16 vertices, plus an 18-vertex instance for the depth study
- **Algorithms compared:** QAOA (p = 1, 2, 3, 4), Goemans-Williamson, brute-force exact solver (n ≤ 12)
- **Metric:** approximation ratio = (cut value of the best sampled bitstring) / (optimal cut value). A value of 1.0 means the exact optimum was recovered.

Note that the approximation ratio is computed from the **best measured bitstring**, not from the expectation value ⟨H_C⟩ that the optimizer maximizes. The two differ substantially — see the convergence discussion below.

## Results

### Effect of Circuit Depth

On an 18-vertex random weighted graph, the approximation ratio improves monotonically with depth:

| Depth p | Approximation ratio |
|---------|--------------------|
| 1       | 0.936              |
| 2       | 0.953              |
| 3       | 0.961              |
| 4       | 0.970              |

This trend is **not** universal. On a 6-vertex instance, performance peaked at p=2 and then declined:

| Depth p | Approximation ratio |
|---------|--------------------|
| 1       | 0.961              |
| 2       | 0.979              |
| 3       | 0.950              |
| 4       | 0.948              |

Deeper circuits enlarge the parameter space, which makes the classical optimization harder; with a fixed iteration budget, the extra expressivity does not always pay for itself.

### Comparison with Goemans-Williamson

Across 6–16 vertices, QAOA (p=1) and Goemans-Williamson perform comparably. Both recover the exact optimum on the 8-, 10-, and 12-vertex instances. At the larger sizes tested, GW holds a small edge (16 vertices: GW 0.978 vs QAOA 0.968). QAOA did not outperform GW on any instance tested here, and both stay far above GW's 0.878 worst-case guarantee.

### Optimizer Convergence and the Parameter Landscape

The convergence trace shows the expected cut value plateauing around 20.3 against an optimal of 28.34 — an expectation-value ratio near 0.72, well below the reported approximation ratios. This gap is expected: the QAOA state is a superposition over many partitions, so its mean cut value sits below the best partition it samples.

The p=1 parameter landscape is strongly non-convex, with multiple local maxima. In one run, COBYLA converged to a local optimum (expected cut ≈ 20.4) rather than the global maximum visible in the landscape sweep (≈ 22.95). This sensitivity to initialization is a known practical limitation of variational algorithms, and warm-starting or multi-restart strategies are the usual remedy.

## Limitations

- Results are from noiseless simulation; no hardware runs or noise models were executed.
- Single instance per graph size; error bars reflect measurement shot noise, not variation across graph instances or random seeds.
- Exact optima are only available for n ≤ 12 via brute force; ratios at 14, 16, and 18 vertices are computed against the best value found by any method tested.
- A single classical optimizer (COBYLA) was used; SPSA and gradient-based alternatives were proposed but not evaluated.

## Future Work

- Execution on real IBM Quantum hardware to characterize device noise
- Error mitigation (zero-noise extrapolation, readout error mitigation)
- Multi-seed and multi-instance benchmarking for proper variance estimates
- Warm-starting and multi-restart parameter initialization
- Scalability analysis on larger graphs

## References

1. Farhi, E., Goldstone, J., & Gutmann, S. (2014). *A Quantum Approximate Optimization Algorithm*. [arXiv:1411.4028](https://arxiv.org/abs/1411.4028)
2. Goemans, M. X., & Williamson, D. P. (1995). *Improved approximation algorithms for maximum cut and satisfiability problems using semidefinite programming*. JACM, 42(6), 1115-1145.
3. [IBM Quantum QAOA Tutorial](https://quantum.cloud.ibm.com/docs/tutorials/quantum-approximate-optimization-algorithm)

## License

No license is currently specified; all rights are reserved by the authors. Developed as part of academic coursework at Purdue University Fort Wayne.