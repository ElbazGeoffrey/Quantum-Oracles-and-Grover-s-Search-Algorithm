# Quantum Oracles and Grover's Search Algorithm

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Classiq](https://img.shields.io/badge/Classiq-SDK-purple)
![Quantum Computing](https://img.shields.io/badge/Quantum-Computing-blueviolet)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)

## Overview

This project explores the design, implementation, synthesis,
and simulation of quantum oracles using the Classiq SDK
and its high-level quantum modeling language, Qmod.

It demonstrates several fundamental quantum computing
techniques, including phase kickback, conditional phase
marking, quantum arithmetic, ancilla uncomputation,
and amplitude amplification through Grover's algorithm.

The project was developed as part of the Classiq Quantum
Oracles educational module.

## Objectives

- Design and implement quantum phase oracles.
- Manipulate relative phases of quantum states.
- Encode fractional numbers into quantum registers.
- Implement quantum arithmetic expressions.
- Manage auxiliary qubits through uncomputation.
- Solve a system of equations using Grover's algorithm.
- Analyze quantum state vectors and measurement statistics.
- Investigate the impact of Grover iteration counts on
  success probability.

## Technologies

| Technology | Purpose |
|---|---|
| Python 3.11 | Programming language |
| Classiq SDK 0.85.0 | Quantum modeling and synthesis |
| Qmod | High-level quantum programming |
| NumPy | Numerical and phase analysis |
| Jupyter Notebook | Implementation and experimentation |
| Classiq Simulator | Quantum circuit simulation |

## 1. Quantum Phase Oracles

A quantum phase oracle marks computational basis states
by modifying their relative phases according to a
Boolean function.

$$
O_f|x\rangle = (-1)^{f(x)}|x\rangle
$$

Unlike direct measurement, phase marking preserves
the quantum superposition and allows subsequent
interference-based operations.

### 1.1. Phase Kickback on Fractional Quantum States

The first implementation selectively flips the phases
of the states:

$$
|0.5\rangle,\quad |0.75\rangle
$$

A three-qubit unsigned fixed-point quantum register
with three fractional digits represents eight values:

$$
x \in \{0,0.125,0.25,0.375,0.5,0.625,0.75,0.875\}
$$

An auxiliary qubit is prepared in the minus state:

$$
|-\rangle = \frac{|0\rangle-|1\rangle}{\sqrt{2}}
$$

Since this state is an eigenstate of the Pauli-X operator,
a conditional bit flip induces a phase kickback on
the input register.

#### Implementation

```python
@qfunc
def prepare_minus(target: QBit):
    X(target)
    H(target)


@qfunc
def oracle_function(target: QBit, x: QNum):
    target ^= (x == 0.5) | (x == 0.75)


@qfunc
def oracle_phase_kickback(x: QNum):
    target = QBit("target")
    allocate(out=target, num_qubits=1)

    within_apply(
        within=lambda: prepare_minus(target),
        apply=lambda: oracle_function(target, x)
    )
```

The `within_apply` statement automatically reverses
the state preparation operation, allowing the auxiliary
qubit to return to its initial state.

#### Simulation Results

| Binary state | Value | Relative phase |
|---|---:|---:|
| 000 | 0.000 | 0 |
| 001 | 0.125 | 0 |
| 010 | 0.250 | 0 |
| 011 | 0.375 | 0 |
| 100 | 0.500 | π |
| 101 | 0.625 | 0 |
| 110 | 0.750 | π |
| 111 | 0.875 | 0 |

The simulator confirms that only the two target states
receive a relative phase shift of π.

The results are expressed relative to the global phase,
which has no observable physical effect.

[View synthesized quantum circuit](https://platform.classiq.io/circuit/2zVnZPJiff2w9zOmGyokHRpmcva)

### 1.2. Odd Integer Phase Oracle

The second implementation marks every odd integer
represented by a three-qubit quantum register.

$$
x \in \{0,1,2,3,4,5,6,7\}
$$

The oracle applies the transformation:

$$
|x\rangle \rightarrow e^{i\pi x}|x\rangle
$$

Since:

$$
e^{i\pi x}=(-1)^x
$$

even integers retain their original phase, while odd
integers receive a phase shift of π.

The core operation uses the Qmod phase statement:

```python
phase(x, pi)
```

#### Simulation Results

| Integer | Phase shift | Measurement shots |
|---:|---:|---:|
| 0 | 0 | 105 |
| 1 | π | 125 |
| 2 | 0 | 135 |
| 3 | π | 139 |
| 4 | 0 | 116 |
| 5 | π | 138 |
| 6 | 0 | 132 |
| 7 | π | 110 |

The state vector confirms correct phase marking for
all four odd integers.

Measurement probabilities remain theoretically uniform,
as phase marking alone does not modify amplitude
magnitudes.

[View synthesized quantum circuit](https://platform.classiq.io/circuit/2zVncB8r2CFooE1Cj5dtH7O7DMC)

### 1.3. Quantum Arithmetic Phase Oracle

The third implementation extends phase marking to
a nonlinear mathematical expression:

$$
f(x,y)=x^2y+y
$$

where:

$$
x,y \in \{0,1,2,3,4,5,6,7\}
$$

Two three-qubit quantum registers generate a
superposition of 64 possible input combinations.

The oracle marks every input pair for which the
function evaluates to an odd integer.

#### Implementation

```python
@qfunc
def oracle(
    x: QNum[3, False, 0],
    y: QNum[3, False, 0]
):
    f = x**2 * y + y
    phase(f, pi)
```

#### Mathematical Analysis

The function can be factorized as:

$$
f(x,y)=y(x^2+1)
$$

Consequently, the function is odd if and only if:

- x is even.
- y is odd.

This observation also provides a potential optimization:
the oracle could be implemented using parity checks
instead of evaluating the full arithmetic expression.

#### Simulation Results

| x | y | f(x,y) | Phase shift |
|---:|---:|---:|---:|
| 0 | 1 | 1 | π |
| 1 | 1 | 2 | 0 |
| 2 | 3 | 15 | π |
| 3 | 3 | 30 | 0 |
| 4 | 5 | 85 | π |
| 5 | 5 | 130 | 0 |
| 6 | 7 | 259 | π |
| 7 | 7 | 350 | 0 |

All 64 input combinations were represented in the
recorded simulation results.

- Total computational basis states: 64
- Marked states: 16
- Unmarked states: 48

[View synthesized quantum circuit](https://platform.classiq.io/circuit/2zVnhnljXSg3s6oDgLO6opVtpRo)

## 2. Solving a System of Equations with Grover's Algorithm

The final part of the project implements Grover's
quantum search algorithm to solve the following
system of linear equations:

$$
\begin{cases}
x+y=4\\
x-y=2
\end{cases}
$$

The expected solution is:

$$
\boxed{x=3,\quad y=1}
$$

### Quantum Encoding

Each variable is represented by a two-qubit unsigned
integer register.

```python
class Variables(QStruct):
    x: QNum[2, False, 0]
    y: QNum[2, False, 0]
```

The four logical qubits define a search space of:

$$
N=2^4=16
$$

possible solutions.

### Oracle Implementation

The quantum oracle evaluates both mathematical
constraints simultaneously.

```python
@qfunc
def quantum_oracle(vars: Variables, z: QNum):
    z ^= (
        (vars.x - vars.y == 2)
        & (vars.x + vars.y == 4)
    )
```

The oracle identifies the unique state satisfying
both equations.

### Grover Search Implementation

```python
@qfunc
def main(vars: Output[Variables]):
    allocate(vars.size, vars)

    grover_search(
        reps=3,
        oracle=lambda vars: phase_oracle(
            quantum_oracle, vars
        ),
        packed_vars=vars,
    )

qmod = create_model(main)
qprog = synthesize(qmod)
res = execute(qprog).result()
```

### Iteration Optimization

Different iteration counts between 1 and 10 were
experimentally investigated.

Three Grover iterations were selected for the final
implementation.

This is consistent with the theoretical iteration
count for a search space of 16 states containing
one valid solution.

$$
r_{\mathrm{opt}} \approx
\left\lfloor\frac{\pi}{4}\sqrt{\frac{N}{M}}\right\rfloor
$$

where:

- N = 16 possible states.
- M = 1 valid solution.

The theoretical success probability after r iterations is:

$$
P(r)=\sin^2((2r+1)\theta)
$$

with:

$$
\theta=\arcsin\left(\sqrt{\frac{M}{N}}\right)
$$

For three iterations, the theoretical success
probability is approximately 96.13%.

### Experimental Results

| Metric | Result |
|---|---:|
| Search space | 16 states |
| Valid solutions | 1 |
| Logical search qubits | 4 |
| Grover iterations | 3 |
| Total recorded measurements | 2,048 |
| Correct measurements | 1,968 |
| Incorrect measurements | 80 |
| Experimental success probability | 96.09% |
| Theoretical success probability | 96.13% |

The most frequently measured state was:

$$
(x,y)=(3,1)
$$

The remaining measurement outcomes are consistent
with the residual amplitudes of non-target states.

Grover's algorithm does not necessarily achieve
100% success probability because amplitude
amplification occurs through discrete rotations.

The experimental results closely match the
theoretical prediction.

[View synthesized Grover circuit](https://platform.classiq.io/circuit/2zVif6fPJxrnuvcUmL6lkH3J6Ec)

## 3. Results Summary

| Experiment | Search space | Marked states | Outcome |
|---|---:|---:|---|
| Fractional phase kickback | 8 | 2 | Correct phase marking |
| Odd integer oracle | 8 | 4 | Correct phase marking |
| Nonlinear arithmetic oracle | 64 | 16 | Correct phase marking |
| Grover search | 16 | 1 | 96.09% success |

## 4. Installation and Execution

### Prerequisites

- Python 3.11
- A Classiq account
- Jupyter Notebook or Google Colab

### Install dependencies

```bash
pip install classiq==0.85.0 numpy jupyter
```

### Authenticate with Classiq

```python
import classiq

classiq.authenticate()
```

### Launch the notebook

```bash
jupyter notebook
```

Open the project notebook and execute the cells
sequentially.

The notebook contains the complete implementation,
quantum circuit synthesis, simulator execution,
and experimental result analysis.

Access to the Classiq platform is required for
circuit synthesis and execution.

## 5. Skills Demonstrated

- Quantum algorithm design
- Quantum oracle construction
- Phase kickback
- Quantum state preparation
- Fixed-point quantum number representation
- Quantum arithmetic
- Ancilla management and uncomputation
- Amplitude amplification
- Grover's search algorithm
- Quantum circuit synthesis
- State vector analysis
- Experimental validation
- High-level quantum programming with Qmod

## 6. Future Improvements

- Optimize the arithmetic oracle using parity checks.
- Compare circuit depth and gate count across different
  oracle implementations.
- Investigate qubit allocation and synthesis constraints.
- Visualize state amplitudes and relative phases.
- Plot Grover success probability against iteration count.
- Compare ideal and noisy quantum simulations.
- Explore execution on physical quantum hardware.
- Extend the approach to larger constraint satisfaction
  problems.

## References

- [Classiq Documentation](https://docs.classiq.io/)
- [Classiq Phase Kickback](https://docs.classiq.io/latest/classiq_101/quantum_primitives_with_classiq/phase_kickback/)
- [Qmod Quantum Types](https://docs.classiq.io/latest/qmod-reference/language-reference/quantum-types/)
- [Qmod Phase Statement](https://docs.classiq.io/latest/qmod-reference/language-reference/statements/phase/)
- [Grover Search API](https://docs.classiq.io/latest/qmod-reference/api-reference/functions/open_library/grover/)

## Acknowledgments

This project was developed as part of the Classiq
Quantum Oracles educational module, exploring
fundamental quantum algorithms through high-level
quantum programming and simulation.