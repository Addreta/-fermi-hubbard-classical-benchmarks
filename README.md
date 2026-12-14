
# 1D Fermi-Hubbard Model: Classical Simulation Benchmarks
### Trotter | MPS-TDVP | Pauli Path

A systematic benchmarking study of three classical simulation 
methods for real-time Néel dynamics in the 1D Fermi-Hubbard model.

## Motivation

This work is motivated by two recent papers:

- **Chowdhury et al.** (Applied Physics Reviews, 2026): quantum 
  simulation of 1D FHM real-time dynamics on IBM hardware using 
  Trotterization, benchmarked classically with MPS-TDVP

- **Lin, Gharibyan & Su** (2025): Pauli path simulation for 
  utility-scale quantum state preparation at 100+ qubits

This study applies all three classical methods to the same 
observable (Néel order parameter) on the same Hamiltonian (1D FHM, 
L=4, half-filling), enabling direct comparison.

## Methods

| Method | Tool | Control parameter |
|--------|------|------------------|
| Exact diagonalization | QuSpin | — |
| 1st & 2nd order Trotterization | Qiskit | step size δt |
| MPS-TDVP | TeNPy | bond dimension χ |
| Pauli path | from scratch | truncation threshold ε |


  ## Key Results
L=4, U/t=2, δt=0.1:
- 2nd-order Trotter stays within 3.4×10⁻³ of the exact Néel value for t ≤ 6.
- MPS-TDVP reaches about 10⁻⁵ error at t=4 with χ=16, the full bond dimension for L=4.
- Pauli path (ε=10⁻⁵) is within 10⁻³ of the exact value at t=3. Its circuit is not a true 2nd-order Trotter, since both hopping half-steps use the same gate order.
## Key Results
L=4, U/t=2:
- 2nd-order Trotter (δt=0.1) stays within 3.4×10⁻³ of the exact Néel value for t ≤ 6.
- MPS-TDVP (δt=0.05) reaches about 10⁻⁵ error at t=4 with χ=16, the full bond dimension for L=4.
- Pauli path (δt=0.1, ε=10⁻⁵) is within 10⁻³ of the exact value at t=3. Its circuit is not a true 2nd-order Trotter, since both hopping half-steps use the same gate order.
## Notebooks

- `mps_tdvp.ipynb` — Trotter vs TDVP vs exact
- `pauli_path_test.ipynb` — Pauli path implementation and benchmarking

## Requirements
pip install quspin openfermion qiskit qiskit-aer physics-tenpy
## References

1. Chowdhury et al., Applied Physics Reviews (2026)
2. Lin, Gharibyan & Su (2025)
3. Alam et al., Phasecraft (2025)
