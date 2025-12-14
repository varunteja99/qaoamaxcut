# Quantum Optimization using QAOA: Solving the Max-Cut Problem on Weighted Graphs

A comprehensive implementation and analysis of the **Quantum Approximate Optimization Algorithm (QAOA)** for solving the NP-hard Maximum Cut (Max-Cut) problem on weighted graphs.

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

Max-Cut is **NP-hard**, meaning no known polynomial-time algorithm can solve it optimally for large instances. The brute-force approach requires examining all 2^n possible partitions for n vertices.

## QAOA Approach

The **Quantum Approximate Optimization Algorithm (QAOA)** offers a promising quantum approach:

- Leverages quantum superposition to evaluate multiple partitions simultaneously
- Uses quantum interference to amplify good solutions
- Designed for near-term quantum devices (NISQ era)
- Provides provable approximation guarantees

### Algorithm Structure

QAOA uses alternating layers of:
1. **Cost Unitary U_C(γ):** Encodes the Max-Cut objective via the Ising Hamiltonian
2. **Mixer Unitary U_M(β):** Enables exploration of the solution space via X-rotation gates

## Features

- **QAOA Implementation:** Custom parameterized quantum circuits for weighted Max-Cut
- **Classical Baselines:**
  - Brute-force solver for optimal solutions (small graphs)
  - Goemans-Williamson SDP relaxation (0.878 approximation guarantee)
- **Comprehensive Experiments:** Performance analysis across different graph sizes and QAOA depths
- **Visualizations:**
  - Graph partitioning visualization
  - QAOA circuit diagrams
  - Optimization convergence plots
  - Measurement distributions
  - Performance comparisons
- **IBM Quantum Ready:** Code template for running on real IBM Quantum hardware

## Requirements

```bash
pip install qiskit qiskit-aer networkx cvxpy matplotlib numpy scipy qiskit-ibm-runtime
```

### Dependencies

- **Qiskit:** Quantum circuit construction and simulation
- **Qiskit Aer:** High-performance quantum simulator
- **NetworkX:** Graph construction and manipulation
- **CVXPY:** Convex optimization for Goemans-Williamson SDP relaxation
- **NumPy/SciPy:** Numerical computations
- **Matplotlib:** Visualization

## Project Structure

```
qaoamaxcut/
├── qaoa_maxcut_weighted.ipynb     # Main Jupyter notebook with implementation
├── qaoa_maxcut_weighted.pdf       # PDF export of the notebook
├── qaoa_maxcut_weighted.html      # HTML export of the notebook
├── Quantum_Optimization_Max-Cut_using_QAOA.pdf  # Project report
├── project_proposal_plan.pdf      # Initial project proposal
├── qaoa_circuit_diagram.png       # QAOA circuit visualization
├── parameter_landscape.png        # Parameter optimization landscape
├── parameter_landscape_with_optimization.png
├── qaoa_convergence.png           # Optimization convergence plot
├── qaoa_probability_distribution.png
├── qaoa_measurement_distribution.png
├── performance_comparison.png     # QAOA vs GW comparison
├── depth_comparison.png           # Effect of QAOA depth
└── README.md
```

## Usage

1. Clone the repository:
```bash
git clone https://github.com/varunteja99/qaoamaxcut.git
cd qaoamaxcut
```

2. Install dependencies:
```bash
pip install qiskit qiskit-aer networkx cvxpy matplotlib numpy scipy
```

3. Open and run the Jupyter notebook:
```bash
jupyter notebook qaoa_maxcut_weighted.ipynb
```

## Key Results

### QAOA Performance

- QAOA consistently achieves high approximation ratios (typically > 0.85) even at low depth (p=1)
- Increasing QAOA depth improves solution quality but requires more optimization iterations
- For small graphs, QAOA often finds the optimal solution

### Comparison with Goemans-Williamson

- GW provides consistent results with theoretical guarantees (0.878 approximation ratio)
- QAOA can sometimes outperform GW on specific graph instances
- Both methods are effective for weighted Max-Cut problems

### Effect of Circuit Depth

Experiments on 18-vertex graphs show improvement with increased depth:
- p=1: ~85-90% approximation ratio
- p=2: ~90-95% approximation ratio
- p=3+: Approaches optimal solutions

## Running on IBM Quantum Hardware

The notebook includes commented code for running on real IBM Quantum hardware. To execute:

1. Create an account at [IBM Quantum](https://quantum.ibm.com/)
2. Get your API token from the IBM Quantum dashboard
3. Uncomment the hardware execution section in the notebook
4. Replace `'YOUR_API_TOKEN'` with your actual token
5. Run the cell

## References

1. Farhi, E., Goldstone, J., & Gutmann, S. (2014). *A Quantum Approximate Optimization Algorithm*. [arXiv:1411.4028](https://arxiv.org/abs/1411.4028)
2. Goemans, M. X., & Williamson, D. P. (1995). *Improved approximation algorithms for maximum cut and satisfiability problems using semidefinite programming*. JACM, 42(6), 1115-1145.
3. [IBM Quantum QAOA Tutorial](https://quantum.cloud.ibm.com/docs/tutorials/quantum-approximate-optimization-algorithm)

## License

This project was developed as part of academic coursework at Purdue University.
