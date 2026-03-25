Quantum Computing Assignments

This repository includes Jupyter notebooks for quantum computing assignments implemented using Qiskit.

Files
Quantum_assignment_2A.ipynb

Description: Implements Simon’s algorithm for a 3-bit secret string (s = 011).

Tasks:

Run the notebook and confirm that the circuit executes successfully.

Describe the roles of the Hadamard gates, the oracle, and the second layer of Hadamard gates.

Requirements: Qiskit, Qiskit Aer, Matplotlib.
Quantum_assignment_2B.ipynb

Description: Extends Simon’s algorithm to determine a 5-bit secret string (s = 10110).

Part B:

Implement the Simon oracle.

Build the quantum circuit.

Execute the circuit with 2000 shots and collect the outcomes.

Part C:

Use the measurement results to construct and solve the linear system Us = 0 (mod 2) in order to identify the secret string s.

Requirements: Qiskit, Qiskit Aer, Matplotlib, NumPy, SymPy.

Installation

Install the required libraries using:

pip install qiskit qiskit-aer matplotlib numpy sympy
Usage

Open the notebooks in Jupyter Notebook or VS Code and run the cells in order. Ensure that the Qiskit simulator is properly installed and available for running the circuits.