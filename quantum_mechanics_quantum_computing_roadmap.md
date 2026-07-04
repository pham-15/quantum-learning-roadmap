# Quantum Mechanics + Quantum Computing Roadmap

**Goal:** Build from beginner-friendly quantum mechanics foundations to a level where you can eventually read quantum computing, quantum information, and quantum software research papers.

**Your profile:** Computer science background, software engineer, planning OMSCS, math coursework completed but likely needs refreshing.

**Preferred study style:** Watch videos first, then do lots of practice problems and hands-on coding.

**Weekly pace:** 5–10 hours/week.

**Main direction:** Both quantum mechanics and quantum computing, but leaning toward quantum computing and quantum software engineering.

---

## How to Use This Roadmap

This roadmap is ordered by dependency, not by calendar date. Do not rush through the early math and quantum foundations. Quantum computing becomes much easier when the notation stops feeling foreign.

For each stage:

1. **Watch first** to get intuition.
2. **Read second** to make the concepts precise.
3. **Practice third** until the math and notation feel natural.
4. **Code fourth** when the topic connects to quantum computing.
5. **Write short explanations** in your own words. This is one of the best ways to check whether you truly understand it.

A good rule: before moving to the next stage, you should be able to explain the current topic to a smart CS student who has never studied quantum mechanics.

---

## Suggested Core Resource Stack

You do not need to use every resource listed. The roadmap gives options so you can choose based on what clicks.

### Main Beginner-Friendly Video Sources

- **MIT OpenCourseWare 8.04 Quantum Physics I**  
  Best structured university-style introduction to quantum mechanics. Covers wavefunctions, probability, Schrödinger equation, Hermitian operators, inner products, uncertainty, and one-dimensional potentials.  
  Website: https://ocw.mit.edu/courses/8-04-quantum-physics-i-spring-2016/pages/video-lectures/  
  YouTube playlist: https://www.youtube.com/playlist?list=PLUl4u3cNGP61-9PEhRognw5vryrSEVLPr

- **MIT OpenCourseWare Quantum Physics II / III**  
  Use after 8.04 if you want deeper physics maturity.

- **3Blue1Brown — Essence of Linear Algebra**  
  Best visual refresher for vectors, matrices, basis changes, eigenvectors, and transformations.  
  Website: https://www.3blue1brown.com/topics/linear-algebra

- **PBS Space Time quantum videos**  
  Good for intuition, but do not use this as your main rigorous source.

- **Looking Glass Universe**  
  Good for intuitive explanations of quantum mechanics and quantum field ideas.

- **The Coding School / Qubit by Qubit**  
  Beginner-friendly quantum computing explanations and programs.

### Main Books / Textbooks

Use these in layers.

#### Beginner / Bridge Texts

- **Leonard Susskind and Art Friedman — Quantum Mechanics: The Theoretical Minimum**  
  Friendly conceptual bridge. Good if Griffiths feels too formal at first.

- **Thomas Wong — Introduction to Classical and Quantum Computing**  
  Very good CS-friendly bridge from classical computation to quantum computation. Free online versions are often available from the author.

- **Phillip Kaye, Raymond Laflamme, Michele Mosca — An Introduction to Quantum Computing**  
  Good intermediate quantum computing book before Nielsen & Chuang.

#### Standard Quantum Mechanics Text

- **David J. Griffiths and Darrell F. Schroeter — Introduction to Quantum Mechanics**  
  Classic undergraduate quantum mechanics textbook. Use for formal QM foundations and problem practice.

#### Standard Quantum Computing / Quantum Information Text

- **Michael Nielsen and Isaac Chuang — Quantum Computation and Quantum Information**  
  The standard reference for quantum computing and quantum information. It is dense, but it is the book you eventually want to be comfortable opening.

#### Advanced / Research-Level Notes

- **John Preskill — Lecture Notes for Physics 219/229: Quantum Information and Computation**  
  Excellent bridge toward graduate-level quantum information, error correction, quantum algorithms, and fault tolerance.  
  Website: https://www.preskill.caltech.edu/ph229/

- **Scott Aaronson — Quantum Computing Since Democritus / Lecture Notes**  
  Excellent for theoretical CS, complexity, and the deeper “why quantum computing matters” perspective.  
  Website: https://www.scottaaronson.com/democritus/

- **John Watrous — The Theory of Quantum Information**  
  More mathematical and research-oriented. Use later.

---

## Stage 0 — Set Up Your Study System

### Goal

Build a repeatable system so you do not just watch videos passively.

### What to Set Up

- A GitHub repo called something like `quantum-learning-roadmap`.
- A notes folder with one Markdown file per topic.
- A Python environment for quantum coding.
- A problem log where you track problems you got wrong and why.

### Suggested Repo Structure

```text
quantum-learning-roadmap/
  notes/
    00_math_refresher.md
    01_qubits_and_gates.md
    02_measurement.md
    03_entanglement.md
  qiskit/
    bell_state/
    teleportation/
    grover_search/
    vqe_intro/
  problem_sets/
  paper_summaries/
  glossary.md
```

### Minimum Tools

- Python 3.11+
- Jupyter Lab or VS Code notebooks
- NumPy
- Matplotlib
- Qiskit
- Optional later: Cirq, PennyLane

### Practice Habit

For every topic, create:

1. A one-page explanation.
2. Three solved examples.
3. One small coding demo if applicable.
4. A list of questions you still have.

---

# Part I — Math Foundation

Quantum mechanics is mathematically built on linear algebra, complex numbers, probability, and differential equations. Because you already took these classes, your goal is not to relearn everything from scratch. Your goal is to refresh the parts that quantum uses constantly.

---

## Stage 1 — Linear Algebra Refresher

### Why This Matters

Quantum states are vectors. Quantum gates are matrices. Measurement uses inner products. Multi-qubit systems use tensor products. If linear algebra is shaky, quantum computing will feel mysterious.

### Topics to Learn Deeply

- Vectors and vector spaces
- Basis vectors
- Linear combinations
- Matrix-vector multiplication
- Matrix-matrix multiplication
- Identity matrices
- Inverses
- Transpose and conjugate transpose
- Complex vectors
- Inner products
- Norms
- Orthogonality
- Orthonormal bases
- Eigenvalues and eigenvectors
- Diagonalization
- Unitary matrices
- Hermitian matrices
- Projection matrices
- Tensor products

### Resources

#### Watch First

- 3Blue1Brown — Essence of Linear Algebra  
  https://www.3blue1brown.com/topics/linear-algebra

- MIT OCW Linear Algebra, Gilbert Strang  
  https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/

#### Read Second

- Gilbert Strang — Introduction to Linear Algebra
- Sheldon Axler — Linear Algebra Done Right, only if you want a more theoretical view later
- Nielsen & Chuang, Chapter 2, selected math sections

### Practice

You should be able to do these by hand:

- Multiply a 2x2 matrix by a 2D vector.
- Find eigenvalues/eigenvectors of simple 2x2 matrices.
- Compute an inner product of two complex vectors.
- Normalize a vector.
- Check if a matrix is unitary.
- Compute tensor products of two 2D vectors.
- Compute tensor products of two 2x2 matrices.

### Coding Practice

Using Python + NumPy:

- Represent `|0>` and `|1>` as vectors.
- Represent Pauli-X as a matrix.
- Apply Pauli-X to `|0>` and confirm it becomes `|1>`.
- Represent the Hadamard matrix.
- Apply Hadamard to `|0>` and `|1>`.
- Use tensor products to build `|00>`, `|01>`, `|10>`, and `|11>`.

### Checkpoint

You are ready to move on when you can explain why a quantum gate must be represented by a unitary matrix.

---

## Stage 2 — Complex Numbers and Probability

### Why This Matters

Quantum amplitudes are complex numbers. Measurement probabilities come from squared magnitudes of amplitudes.

### Topics to Learn Deeply

- Real vs complex numbers
- Imaginary unit `i`
- Complex conjugate
- Magnitude / modulus
- Euler’s formula
- Polar form of complex numbers
- Probability distributions
- Conditional probability
- Expected value
- Variance
- Independence
- Random variables

### Resources

#### Watch First

- 3Blue1Brown — e to the pi i  
  https://www.3blue1brown.com/lessons/eulers-formula

- Khan Academy — Complex numbers and probability refreshers  
  https://www.khanacademy.org/

#### Read Second

- Nielsen & Chuang, Chapter 2 math background
- Griffiths, early chapters where probability interpretation appears

### Practice

You should be able to:

- Compute the magnitude of a complex number.
- Compute squared magnitude.
- Convert a complex number between rectangular and polar form.
- Explain why quantum amplitudes can be negative or complex, but probabilities cannot.
- Given amplitudes α and β, verify whether `|α|² + |β|² = 1`.

### Coding Practice

Write Python code to:

- Store complex amplitudes.
- Compute measurement probabilities.
- Randomly sample measurement outcomes according to those probabilities.

### Checkpoint

You are ready when you can explain this statement:

> A quantum state stores amplitudes, not direct probabilities. Probabilities come from squared magnitudes of amplitudes.

---

## Stage 3 — Calculus and Differential Equations Refresher

### Why This Matters

Traditional quantum mechanics uses the Schrödinger equation, wavefunctions, operators, and differential equations. Quantum computing can often be learned with finite-dimensional linear algebra, but research papers may assume you understand the physics side too.

### Topics to Learn

- Derivatives
- Integrals
- Partial derivatives
- Ordinary differential equations
- Separation of variables
- Exponential solutions
- Sine and cosine solutions
- Fourier series basics
- Basic partial differential equations

### Resources

#### Watch First

- 3Blue1Brown — Essence of Calculus  
  https://www.3blue1brown.com/topics/calculus

- MIT OCW Single Variable Calculus  
  https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/

- MIT OCW Differential Equations  
  https://ocw.mit.edu/courses/18-03sc-differential-equations-fall-2011/

#### Read Second

- Paul’s Online Math Notes  
  https://tutorial.math.lamar.edu/

### Practice

Focus on being comfortable enough to follow quantum mechanics derivations. You do not need to become a differential equations master unless you want deeper physics.

### Checkpoint

You are ready when the time-dependent Schrödinger equation does not look completely foreign.

---

# Part II — Quantum Mechanics Foundation

This part builds the actual physics concepts. Even though your long-term goal leans toward quantum computing, these foundations will help you read more advanced material without feeling like you skipped the “why.”

---

## Stage 4 — What Quantum Mechanics Is Trying to Explain

### Goal

Understand why classical physics failed and why quantum mechanics was needed.

### Topics to Learn Deeply

- Blackbody radiation
- Photoelectric effect
- Double-slit experiment
- Wave-particle duality
- Quantization of energy
- Atomic spectra
- Stern-Gerlach experiment
- Why measurement is strange

### Resources

#### Watch First

- MIT OCW 8.04 Quantum Physics I, first lectures  
  https://ocw.mit.edu/courses/8-04-quantum-physics-i-spring-2016/pages/video-lectures/

- PBS Space Time quantum mechanics playlist  
  https://www.youtube.com/@pbsspacetime

#### Read Second

- Susskind — Quantum Mechanics: The Theoretical Minimum
- Griffiths — Introduction to Quantum Mechanics, Chapter 1

### Practice

Write short explanations for:

- Why the double-slit experiment is surprising.
- Why the photoelectric effect challenged classical wave theory.
- Why measurement changes what we can say about a system.

### Checkpoint

You should be able to explain why quantum mechanics is not just “classical mechanics but smaller.”

---

## Stage 5 — Wavefunctions and Measurement

### Goal

Understand the wavefunction as a probability-amplitude object and measurement as the bridge from quantum state to classical outcome.

### Topics to Learn Deeply

- Wavefunction ψ(x)
- Probability density
- Normalization
- Born rule
- Measurement outcomes
- Expectation values
- Operators
- Eigenstates and eigenvalues
- Observables
- Compatible and incompatible observables

### Resources

#### Watch First

- MIT OCW 8.04 lectures on wavefunction, expectation, momentum, uncertainty, and operators

#### Read Second

- Griffiths — Chapter 1 and Chapter 2
- Susskind — relevant chapters on states and observables

### Practice

You should be able to:

- Normalize a simple wavefunction.
- Compute probability over an interval.
- Compute expectation value for position.
- Explain what an eigenstate is.
- Explain why measurement outcomes are connected to eigenvalues.

### Coding Practice

Using Python:

- Plot simple wavefunctions.
- Plot probability density `|ψ(x)|²`.
- Numerically normalize a wavefunction.
- Numerically compute expectation values.

### Checkpoint

You are ready when you can explain the difference between a wavefunction and a probability distribution.

---

## Stage 6 — Operators, Observables, and Uncertainty

### Goal

Understand how physical quantities are represented mathematically.

### Topics to Learn Deeply

- Linear operators
- Hermitian operators
- Position operator
- Momentum operator
- Hamiltonian operator
- Commutators
- Uncertainty principle
- Compatible observables
- Complete sets of eigenstates

### Resources

#### Watch First

- MIT OCW 8.04 lectures on operators, Schrödinger equation, uncertainty

#### Read Second

- Griffiths — Chapters 2 and 3
- Susskind — observables and operators chapters

### Practice

You should be able to:

- Compute simple commutators.
- Explain why Hermitian operators represent observables.
- Explain the uncertainty principle without saying “the instrument is bad.”
- Connect eigenvectors/eigenvalues from linear algebra to measurement.

### Checkpoint

You are ready when you can explain why non-commuting operators matter physically.

---

## Stage 7 — Schrödinger Equation and Simple Systems

### Goal

Understand how quantum states evolve over time and how simple quantum systems are solved.

### Topics to Learn Deeply

- Time-dependent Schrödinger equation
- Time-independent Schrödinger equation
- Hamiltonian
- Energy eigenstates
- Stationary states
- Infinite square well
- Finite square well
- Harmonic oscillator
- Tunneling

### Resources

#### Watch First

- MIT OCW 8.04 lectures on Schrödinger equation and one-dimensional potentials

#### Read Second

- Griffiths — Chapters 2 and 3

### Practice

You should be able to:

- Solve the infinite square well at a basic level.
- Explain why energy levels are discrete.
- Explain quantum tunneling conceptually.
- Explain why the Hamiltonian is central to time evolution.

### Coding Practice

Using Python:

- Plot the first few infinite square well wavefunctions.
- Plot their probability densities.
- Simulate a simple superposition of energy eigenstates.

### Checkpoint

You are ready when you can explain how the Hamiltonian determines the future state of a quantum system.

---

## Stage 8 — Spin and Two-Level Systems

### Goal

Connect traditional quantum mechanics to qubits.

### Topics to Learn Deeply

- Spin-1/2 systems
- Stern-Gerlach experiment
- Basis states
- Pauli matrices
- Bloch sphere
- Measurement in different bases
- Superposition in finite-dimensional systems

### Resources

#### Watch First

- MIT OCW 8.04 spin-related lectures
- Qiskit learning modules on single-qubit states and gates

#### Read Second

- Susskind — spin chapters
- Nielsen & Chuang — sections on qubits and Pauli matrices

### Practice

You should be able to:

- Represent `|0>` and `|1>`.
- Represent `|+>` and `|->`.
- Convert between computational basis and Hadamard basis.
- Explain the Bloch sphere at a high level.
- Explain why a qubit is not just “0 and 1 at the same time.”

### Coding Practice

Using Qiskit:

- Create a single-qubit circuit.
- Apply X, Y, Z, H, S, and T gates.
- Measure in computational basis.
- Measure in X basis by applying H before measurement.
- Visualize simple states on the Bloch sphere if your tooling supports it.

### Checkpoint

You are ready when you can explain how a spin-1/2 system becomes the mathematical model for a qubit.

---

# Part III — Quantum Computing Foundations

Now you move from general quantum mechanics into quantum computing.

---

## Stage 9 — Qubits, Gates, and Circuits

### Goal

Understand quantum programs as circuits made of gates acting on qubits.

### Topics to Learn Deeply

- Qubits
- Computational basis
- State vectors
- Single-qubit gates
- Multi-qubit gates
- CNOT
- Controlled operations
- Circuit diagrams
- Measurement
- Reversibility
- Unitarity

### Resources

#### Watch First

- IBM Quantum Learning — Basics / Foundations courses  
  https://quantum.cloud.ibm.com/learning/en/courses

- Qiskit YouTube / IBM Quantum channel

#### Read Second

- Nielsen & Chuang — Chapter 1 and Chapter 4 basics
- Kaye, Laflamme, Mosca — early chapters
- Thomas Wong — Introduction to Classical and Quantum Computing

### Practice

Do by hand:

- Compute the result of applying X to `|0>`.
- Compute the result of applying H to `|0>`.
- Compute the result of applying CNOT to `|00>`, `|01>`, `|10>`, `|11>`.
- Draw small circuits and calculate final states.

### Coding Practice

Using Qiskit:

- Build circuits with 1–3 qubits.
- Simulate them.
- Measure outcomes.
- Compare theoretical probabilities to simulated counts.

### Mini Project

**Quantum Coin Flip**

Build a circuit that applies H to `|0>`, measures, and shows approximately 50/50 outcomes after many shots.

### Checkpoint

You are ready when you can look at a small circuit and predict the possible measurement outcomes.

---

## Stage 10 — Entanglement

### Goal

Understand one of the core resources that makes quantum information different from classical information.

### Topics to Learn Deeply

- Product states
- Entangled states
- Bell states
- Separability
- Measurement correlations
- No-cloning theorem
- Bell inequalities, conceptually

### Resources

#### Watch First

- IBM Quantum Learning modules on entanglement
- MIT quantum lectures on entanglement if available

#### Read Second

- Nielsen & Chuang — entanglement sections
- Preskill notes — Chapter 4 on quantum entanglement

### Practice

You should be able to:

- Create the Bell state by hand using H + CNOT.
- Explain why the Bell state is not just classical correlation.
- Explain why measuring one entangled qubit changes what you know about the pair.
- Explain why entanglement does not allow faster-than-light messaging.

### Coding Practice

Using Qiskit:

- Build all four Bell states.
- Measure them.
- Show correlated counts.
- Experiment with measuring in different bases.

### Mini Project

**Bell State Explorer**

Create a notebook that builds each Bell state, prints the circuit, simulates results, and explains the expected output.

### Checkpoint

You are ready when you can explain the difference between independent qubits and entangled qubits.

---

## Stage 11 — Quantum Information Concepts

### Goal

Understand the information-theoretic rules that make quantum computing different.

### Topics to Learn Deeply

- No-cloning theorem
- Quantum teleportation
- Superdense coding
- Density matrices
- Pure states vs mixed states
- Partial trace, at least conceptually
- Entropy, at least conceptually
- Quantum channels, at least conceptually

### Resources

#### Watch First

- IBM Quantum Learning — quantum information modules
- YouTube explanations of teleportation and superdense coding from reliable university/IBM-style sources

#### Read Second

- Nielsen & Chuang — Chapters 2 and selected parts of Chapter 12
- Preskill notes — Chapters 2–5

### Practice

You should be able to:

- Explain quantum teleportation step by step.
- Explain why teleportation still requires classical communication.
- Explain no-cloning in simple linear algebra terms.
- Explain the difference between a pure state and a mixed state.

### Coding Practice

Using Qiskit:

- Implement quantum teleportation.
- Implement superdense coding.
- Add comments explaining each gate.

### Mini Project

**Quantum Teleportation Notebook**

Build a notebook that prepares a qubit state, teleports it, and verifies the output state in simulation.

### Checkpoint

You are ready when you can explain why teleportation does not mean “moving matter instantly.”

---

# Part IV — Quantum Algorithms

This is where your CS background becomes extremely useful.

---

## Stage 12 — Classical Complexity and Why Speedup Matters

### Goal

Understand what it means for a quantum algorithm to be better than a classical one.

### Topics to Learn Deeply

- Big-O notation
- Polynomial vs exponential time
- P, NP, BPP, BQP at a high level
- Oracle problems
- Query complexity
- Reductions, at a high level
- Why not every hard problem becomes easy on a quantum computer

### Resources

#### Watch First

- Scott Aaronson lectures / blog posts on quantum computing and complexity  
  https://www.scottaaronson.com/democritus/

#### Read Second

- Nielsen & Chuang — complexity sections
- Aaronson — Quantum Computing Since Democritus

### Practice

You should be able to explain:

- Why quantum computers are not simply “faster computers.”
- Why BQP is not believed to contain all of NP.
- Why exponential speedup is different from quadratic speedup.

### Checkpoint

You are ready when you can explain why “hard for classical computers” does not automatically mean “easy for quantum computers.”

---

## Stage 13 — Foundational Quantum Algorithms

### Goal

Learn the classic algorithms that reveal quantum speedup patterns.

### Topics to Learn Deeply

- Deutsch algorithm
- Deutsch-Jozsa algorithm
- Bernstein-Vazirani algorithm
- Simon’s algorithm
- Grover’s algorithm
- Amplitude amplification
- Quantum Fourier Transform
- Phase estimation
- Shor’s algorithm, conceptually and then technically

### Resources

#### Watch First

- IBM Quantum Learning algorithm modules
- Qiskit tutorials
- University lecture playlists on quantum algorithms

#### Read Second

- Nielsen & Chuang — algorithms chapters
- Kaye, Laflamme, Mosca — quantum algorithms chapters
- Aaronson lecture notes

### Practice

For each algorithm, answer:

1. What problem does it solve?
2. What is the input?
3. What is the output?
4. What is the classical runtime?
5. What is the quantum runtime?
6. Does it require fault-tolerant hardware?
7. What is the key quantum trick?

### Coding Practice

Using Qiskit:

- Implement Deutsch-Jozsa.
- Implement Bernstein-Vazirani.
- Implement Grover search for a tiny search space.
- Implement QFT on 2–3 qubits.
- Use built-in examples only after you can explain the small version yourself.

### Mini Project

**Classical vs Quantum Algorithm Demos**

Create a repo with notebooks for Deutsch-Jozsa, Bernstein-Vazirani, Grover, and QFT. Each notebook should include:

- Problem statement
- Circuit
- Expected result
- Simulation output
- Explanation of the speedup

### Checkpoint

You are ready when you can explain Grover’s algorithm without just saying “it searches faster.”

---

## Stage 14 — Near-Term Quantum Algorithms

### Goal

Understand the algorithms people try on today’s noisy quantum computers.

### Topics to Learn Deeply

- NISQ devices
- Variational quantum algorithms
- Parameterized quantum circuits
- Hybrid classical-quantum loops
- VQE: Variational Quantum Eigensolver
- QAOA: Quantum Approximate Optimization Algorithm
- Quantum kernels
- Basic quantum machine learning
- Barren plateaus, at a high level
- Noise and error mitigation

### Resources

#### Watch First

- IBM Quantum Learning — practical quantum computing courses  
  https://quantum.cloud.ibm.com/learning/en/courses

- PennyLane Codebook  
  https://pennylane.ai/codebook/introduction-to-quantum-computing

- PennyLane Demos  
  https://pennylane.ai/demonstrations

#### Read Second

- Nielsen & Chuang for foundations
- PennyLane documentation for hybrid quantum-classical workflows
- Selected review papers later, after you have built simple examples

### Practice

You should be able to:

- Explain why VQE uses both a classical optimizer and a quantum circuit.
- Explain what a parameterized quantum circuit is.
- Explain why noise matters so much for NISQ algorithms.
- Explain why quantum machine learning is promising but not guaranteed to beat classical ML.

### Coding Practice

Using Qiskit or PennyLane:

- Implement a tiny VQE example.
- Implement a tiny QAOA example.
- Train a simple variational circuit.
- Compare results with a classical baseline when possible.

### Mini Project

**VQE From Scratch**

Build a small VQE notebook where you:

- Define a tiny Hamiltonian.
- Create an ansatz circuit.
- Use a classical optimizer.
- Plot convergence.
- Explain what the quantum part does and what the classical part does.

### Checkpoint

You are ready when you can explain why many near-term quantum algorithms are “hybrid.”

---

# Part V — Quantum Software Engineering

This is likely the most career-relevant section for you.

---

## Stage 15 — Quantum SDKs and Developer Tools

### Goal

Become comfortable building quantum programs using modern software frameworks.

### Primary SDK: Qiskit

IBM describes Qiskit as an open-source SDK for building, optimizing, and executing quantum workloads. It is one of the best starting points because it has strong learning resources and access to IBM Quantum systems.

Website: https://www.ibm.com/quantum/qiskit  
Learning: https://quantum.cloud.ibm.com/learning/en/courses

### Secondary SDKs

- **Cirq** — Google’s Python framework for quantum circuits and simulation.  
  https://quantumai.google/cirq

- **PennyLane** — Strong for quantum machine learning, differentiable programming, and hybrid quantum-classical workflows.  
  https://docs.pennylane.ai/

- **Microsoft Quantum Katas** — Self-paced programming exercises for learning quantum computing.  
  https://github.com/microsoft/QuantumKatas

### Topics to Learn Deeply

- Circuit construction
- Simulation
- Measurement shots
- Statevector simulation
- Noisy simulation
- Transpilation
- Backend selection
- Job execution
- Circuit visualization
- Result interpretation

### Practice

Build these in Qiskit:

- Single-qubit gate explorer
- Bell state generator
- Teleportation demo
- Grover search demo
- Noise comparison dashboard

### Checkpoint

You are ready when you can build a small quantum circuit without copying from a tutorial.

---

## Stage 16 — Quantum Compilers and Transpilation

### Goal

Understand how high-level quantum circuits are converted into operations that real hardware can run.

### Topics to Learn Deeply

- Gate sets
- Native gates
- Circuit depth
- Circuit width
- Qubit connectivity
- SWAP insertion
- Mapping logical qubits to physical qubits
- Circuit optimization
- Transpilation
- Scheduling
- Pulse-level control, only later

### Resources

#### Watch / Read

- Qiskit transpiler documentation
- IBM Quantum documentation on transpilation and optimization
- Research papers on quantum compilation after you understand the basics

### Practice

Using Qiskit:

- Create a circuit.
- Transpile it for different fake/noisy backends.
- Compare circuit depth before and after transpilation.
- Compare results under different optimization levels.

### Mini Project

**Quantum Transpiler Explorer**

Build a tool/notebook that lets you choose a circuit and backend, then shows:

- Original circuit
- Transpiled circuit
- Gate count before/after
- Circuit depth before/after
- Estimated noise impact

### Checkpoint

You are ready when you can explain why the same quantum algorithm may perform differently on different hardware topologies.

---

## Stage 17 — Quantum Simulation

### Goal

Understand how classical computers simulate quantum computers and why that becomes difficult.

### Topics to Learn Deeply

- Statevector simulation
- Density matrix simulation
- Stabilizer simulation
- Tensor network simulation, at a high level
- Exponential scaling of statevector size
- Shot-based simulation
- Noisy simulation

### Resources

#### Read / Explore

- Qiskit Aer documentation
- Cirq simulator documentation
- Nielsen & Chuang for state representation basics

### Practice

You should be able to:

- Calculate how many amplitudes are needed for n qubits.
- Explain why simulating 50+ arbitrary qubits is hard.
- Explain why some circuits are easier to simulate than others.

### Coding Practice

Build a simple statevector simulator from scratch for 1–3 qubits using NumPy.

### Mini Project

**Tiny Quantum Simulator**

Create your own small simulator that supports:

- X
- H
- Z
- CNOT
- Measurement probabilities
- Simple sampling

### Checkpoint

You are ready when you understand why quantum simulation is both useful and classically expensive.

---

# Part VI — Hardware, Noise, and Error Correction

This is where you start sounding serious instead of hype-driven.

---

## Stage 18 — Quantum Hardware Basics

### Goal

Understand the main physical approaches to building quantum computers.

### Topics to Learn

- Superconducting qubits
- Trapped ions
- Photonic quantum computing
- Neutral atoms
- Spin qubits
- Topological qubits, conceptually
- Coherence time
- Gate fidelity
- Readout error
- Connectivity

### Resources

#### Watch First

- IBM Quantum hardware explainers
- Microsoft/Azure Quantum explainers
- University lectures on quantum hardware basics

#### Read Second

- Preskill notes for high-level physical implementation context
- Review articles later

### Practice

For each hardware type, write:

- How the qubit is represented physically
- Strengths
- Weaknesses
- Main companies/labs working on it
- Why scaling is hard

### Checkpoint

You are ready when you can explain why “number of qubits” alone is not enough to judge a quantum computer.

---

## Stage 19 — Noise and Error Correction

### Goal

Understand the central engineering problem in quantum computing.

### Topics to Learn Deeply

- Noise
- Decoherence
- Bit-flip errors
- Phase-flip errors
- Depolarizing noise
- Error mitigation vs error correction
- Physical qubits vs logical qubits
- Repetition code
- Shor code, conceptually
- Stabilizer formalism, later
- Surface code, conceptually
- Fault tolerance
- Threshold theorem, conceptually

### Resources

#### Watch First

- IBM Quantum error correction explainers
- University lectures on quantum error correction

#### Read Second

- Nielsen & Chuang — quantum error correction chapters
- Preskill notes — Chapter 7 on Quantum Error Correction

### Practice

You should be able to:

- Explain why we cannot simply copy qubits to protect them.
- Explain the difference between error mitigation and error correction.
- Explain why logical qubits require many physical qubits.
- Explain the surface code at a conceptual level.

### Coding Practice

Using Qiskit:

- Simulate simple bit-flip noise.
- Build a repetition code demo.
- Compare unprotected vs protected results in a toy example.

### Mini Project

**Toy Quantum Error Correction Demo**

Create a notebook that shows:

- A simple encoded logical bit/qubit idea
- Introduced noise
- Syndrome-like detection, if possible at your level
- Recovery effect

### Checkpoint

You are ready when you can explain why fault tolerance is the gateway to large-scale useful quantum computing.

---

# Part VII — Security, Cryptography, and Post-Quantum Cryptography

This area may produce practical software jobs sooner than some pure quantum computing roles.

---

## Stage 20 — Cryptography Foundations

### Goal

Understand why quantum computing matters for security.

### Topics to Learn

- Symmetric encryption
- Public-key encryption
- RSA
- Diffie-Hellman
- Elliptic curve cryptography
- Hash functions
- Digital signatures
- Key exchange
- Why Shor’s algorithm threatens RSA/ECC
- Why Grover affects symmetric key search differently

### Resources

#### Watch First

- Computerphile cryptography videos
- Khan Academy cryptography basics

#### Read Second

- Serious Cryptography by Jean-Philippe Aumasson
- Applied Cryptography resources from OMSCS if you take that course

### Practice

You should be able to explain:

- Why RSA depends on factoring being hard classically.
- Why Shor’s algorithm matters.
- Why AES is not broken in the same way RSA is.

### Checkpoint

You are ready when you can explain the difference between quantum computing and post-quantum cryptography.

---

## Stage 21 — Post-Quantum Cryptography

### Goal

Understand how classical systems are being redesigned to resist future quantum attacks.

### Topics to Learn

- Lattice-based cryptography
- Code-based cryptography
- Hash-based signatures
- Multivariate cryptography, at a high level
- Key encapsulation mechanisms
- Digital signature schemes
- Crypto migration
- Crypto inventory
- Hybrid migration strategies

### Resources

- NIST Post-Quantum Cryptography project  
  https://csrc.nist.gov/projects/post-quantum-cryptography

- NIST finalized first post-quantum encryption standards in 2024  
  https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards

### Practice / Project

**Post-Quantum Migration Demo**

Build a small educational app or repo that:

- Explains RSA/ECC at a high level
- Explains why quantum threatens them
- Shows how post-quantum algorithms fit into modern systems
- Includes links to NIST standards

### Checkpoint

You are ready when you can discuss post-quantum crypto as a software migration problem, not just a math topic.

---

# Part VIII — Quantum Machine Learning and AI + Quantum

Do this after you understand ordinary quantum circuits and basic ML.

---

## Stage 22 — Quantum Machine Learning Foundations

### Goal

Understand the current promise and limitations of quantum machine learning.

### Topics to Learn

- Variational quantum circuits
- Data encoding
- Angle encoding
- Amplitude encoding
- Quantum kernels
- Quantum neural networks
- Hybrid optimization
- Parameter-shift rule
- Barren plateaus
- Expressibility
- Trainability
- Noise effects

### Resources

- PennyLane Quantum Machine Learning  
  https://pennylane.ai/quantum-machine-learning

- PennyLane Codebook  
  https://pennylane.ai/codebook/introduction-to-quantum-computing

- Qiskit Machine Learning documentation  
  https://qiskit-community.github.io/qiskit-machine-learning/

### Practice

You should be able to explain:

- Why quantum machine learning is not automatically faster than classical ML.
- What the quantum circuit does in a hybrid QML model.
- Why data loading can be a bottleneck.
- Why comparing to classical baselines is essential.

### Coding Practice

Using PennyLane:

- Train a one-qubit variational circuit.
- Build a simple quantum classifier on toy data.
- Compare it to logistic regression or a small neural network.

### Mini Project

**Quantum vs Classical Toy Classifier**

Create a notebook comparing:

- A simple classical model
- A simple variational quantum classifier
- Accuracy
- Training time
- Limitations

### Checkpoint

You are ready when you can discuss QML without overclaiming that it will automatically make AI training efficient.

---

# Part IX — Reading Research Papers

This is the “endgame” skill. You will not understand research papers by only reading textbooks. You need a process.

---

## Stage 23 — How to Read Quantum Research Papers

### Goal

Build the skill of extracting value from papers even when you do not understand every line.

### Paper Reading Process

For each paper, answer:

1. What problem is the paper trying to solve?
2. Why does the problem matter?
3. What previous approach does it improve on?
4. What is the main idea?
5. What assumptions does it rely on?
6. Is it theoretical, experimental, software, or hybrid?
7. Does it require fault-tolerant hardware or NISQ hardware?
8. What are the limitations?
9. What would I need to learn to fully understand it?
10. Can I reproduce a small version in code?

### Start With These Paper Types

Beginner-friendly:

- Tutorial papers
- Review papers
- Qiskit/PennyLane implementation papers
- Quantum algorithm surveys

Intermediate:

- VQE / QAOA papers
- Error mitigation papers
- Quantum compilation papers
- Quantum machine learning review papers

Advanced:

- Fault tolerance papers
- Surface code papers
- Quantum complexity theory papers
- Hamiltonian simulation papers

### Practice Habit

Create a `paper_summaries/` folder. For each paper, write:

```markdown
# Paper Title

## One-Sentence Summary

## Problem

## Main Idea

## Background I Needed

## What I Understood

## What I Did Not Understand

## Possible Coding Reproduction

## Questions for Later
```

### Checkpoint

You are succeeding when you can read a paper abstract and introduction and correctly identify whether it is relevant to quantum software engineering, quantum algorithms, QML, hardware, or error correction.

---

# Recommended Ordered Learning Path Summary

Here is the compressed order:

1. Linear algebra refresh
2. Complex numbers and probability
3. Calculus/differential equations refresh
4. Why quantum mechanics exists
5. Wavefunctions and measurement
6. Operators and observables
7. Schrödinger equation and simple systems
8. Spin and two-level systems
9. Qubits, gates, and circuits
10. Entanglement
11. Quantum information concepts
12. Complexity and speedup
13. Foundational quantum algorithms
14. Near-term quantum algorithms
15. Quantum SDKs and developer tools
16. Quantum compilers and transpilation
17. Quantum simulation
18. Quantum hardware basics
19. Noise and error correction
20. Cryptography foundations
21. Post-quantum cryptography
22. Quantum machine learning
23. Research paper reading

---

# Practice Problem Sources

Use these because your preferred style is video first, then practice.

## Math Practice

- MIT OCW problem sets for linear algebra, calculus, and differential equations
- Paul’s Online Math Notes
- Khan Academy exercises for refreshers

## Quantum Mechanics Practice

- Griffiths textbook problems
- MIT OCW 8.04 problem sets
- Susskind exercises where available

## Quantum Computing Practice

- IBM Quantum Learning exercises  
  https://quantum.cloud.ibm.com/learning/en/courses

- Microsoft Quantum Katas  
  https://github.com/microsoft/QuantumKatas

- PennyLane Codebook  
  https://pennylane.ai/codebook/introduction-to-quantum-computing

- Qiskit tutorials and documentation  
  https://www.ibm.com/quantum/qiskit

- Cirq tutorials  
  https://quantumai.google/cirq

---

# Portfolio Project Sequence

These projects are ordered from beginner to advanced.

## Project 1 — Quantum Coin Flip

Use a Hadamard gate and measurement to create a 50/50 random result.

Skills:

- Single qubit
- Measurement
- Qiskit basics

## Project 2 — Bell State Explorer

Generate all four Bell states and show measurement correlations.

Skills:

- Entanglement
- CNOT
- Multi-qubit circuits

## Project 3 — Quantum Teleportation Demo

Implement teleportation and explain why classical communication is still required.

Skills:

- Entanglement
- Measurement
- Conditional operations

## Project 4 — Algorithm Playground

Implement Deutsch-Jozsa, Bernstein-Vazirani, Grover, and QFT.

Skills:

- Quantum algorithms
- Circuit design
- Speedup explanation

## Project 5 — Tiny Quantum Simulator

Build your own simulator for 1–3 qubits using NumPy.

Skills:

- Statevectors
- Gates as matrices
- Tensor products
- Measurement probabilities

## Project 6 — Noise Dashboard

Show how noise affects quantum circuit results.

Skills:

- Noise models
- Simulation
- Error intuition

## Project 7 — Transpiler Explorer

Compare original and transpiled circuits across backends.

Skills:

- Compilation
- Hardware constraints
- Circuit depth
- Gate counts

## Project 8 — VQE From Scratch

Implement a small variational quantum eigensolver.

Skills:

- Hybrid algorithms
- Optimization
- Hamiltonians

## Project 9 — Post-Quantum Crypto Explainer

Build an educational app explaining RSA/ECC risk and PQC migration.

Skills:

- Security
- Quantum threat model
- Software communication

## Project 10 — Quantum ML Toy Classifier

Compare a simple classical classifier with a variational quantum classifier.

Skills:

- QML
- PennyLane
- Classical baselines

---

# What “Deep Understanding” Means at Each Level

## Beginner Deep Understanding

You can explain the concept in plain English and solve toy problems.

Example:

> I can explain what a qubit is, apply an H gate, and predict measurement probabilities.

## Intermediate Deep Understanding

You can do calculations, code examples, and connect concepts.

Example:

> I can derive the Bell state, simulate it, and explain why it is entangled.

## Advanced Deep Understanding

You can read research papers, identify assumptions, and reproduce simplified versions.

Example:

> I can read a paper about VQE, understand the ansatz/optimizer/Hamiltonian setup, and implement a toy version.

---

# Common Mistakes to Avoid

## Mistake 1 — Starting with Quantum Machine Learning Too Early

QML sounds exciting because of AI, but it depends on quantum circuits, measurement, variational algorithms, and optimization. Learn the fundamentals first.

## Mistake 2 — Only Watching Videos

Videos build intuition, but quantum requires practice. Always follow videos with problems and code.

## Mistake 3 — Ignoring Linear Algebra

Most quantum confusion is actually linear algebra confusion.

## Mistake 4 — Believing Quantum Computers Speed Up Everything

They do not. Quantum advantage is problem-specific.

## Mistake 5 — Judging Hardware Only by Qubit Count

Quality, connectivity, noise, error rates, and logical qubits matter.

## Mistake 6 — Skipping Error Correction

Error correction is essential for understanding what separates today’s devices from future fault-tolerant quantum computers.

---

# Suggested OMSCS Alignment

Since you are planning Georgia Tech OMSCS, choose classes that strengthen quantum-adjacent skills.

Useful areas:

- Graduate Algorithms
- Operating Systems
- High Performance Computing
- Compilers
- Machine Learning
- Deep Learning or Machine Learning Systems
- Applied Cryptography
- Secure Computer Systems
- Quantum Computing, if available
- Quantum Hardware, if available

Your best positioning is likely:

> Strong software engineer + systems/algorithms background + quantum computing projects + enough physics/math to understand the field seriously.

---

# Final Target Skill Profile

By the end of this roadmap, you should be able to:

- Understand the core postulates of quantum mechanics.
- Use linear algebra to represent quantum states and gates.
- Build circuits in Qiskit.
- Explain entanglement, teleportation, and measurement.
- Implement basic quantum algorithms.
- Understand NISQ limitations.
- Explain physical vs logical qubits.
- Understand why error correction matters.
- Build quantum software projects.
- Read beginner/intermediate quantum computing papers.
- Decide whether a quantum claim is realistic or hype.
- Discuss quantum computing intelligently as a software engineer.

---

# Best First Step

Start here:

1. Watch 3Blue1Brown Essence of Linear Algebra.
2. Set up Python + Qiskit.
3. Watch the first MIT 8.04 lectures.
4. Build the Quantum Coin Flip project.
5. Start a glossary of every quantum term you learn.

Your first goal is not to become an expert. Your first goal is to become comfortable with the language: vectors, states, amplitudes, measurement, gates, and circuits.

Once the language becomes familiar, the rest of the field becomes much less intimidating.

---

# Source Links Used in This Roadmap

- MIT OCW 8.04 Quantum Physics I: https://ocw.mit.edu/courses/8-04-quantum-physics-i-spring-2016/pages/video-lectures/
- MIT OCW 8.04 YouTube Playlist: https://www.youtube.com/playlist?list=PLUl4u3cNGP61-9PEhRognw5vryrSEVLPr
- IBM Quantum Learning: https://quantum.cloud.ibm.com/learning/en/courses
- IBM Qiskit: https://www.ibm.com/quantum/qiskit
- John Preskill Quantum Information Notes: https://www.preskill.caltech.edu/ph229/
- Scott Aaronson Quantum Computing Since Democritus: https://www.scottaaronson.com/democritus/
- Microsoft Quantum Katas: https://github.com/microsoft/QuantumKatas
- Microsoft Quantum Katas page: https://quantum.microsoft.com/en-us/tools/quantum-katas
- Google Cirq: https://quantumai.google/cirq
- PennyLane Documentation: https://docs.pennylane.ai/
- PennyLane Codebook: https://pennylane.ai/codebook/introduction-to-quantum-computing
- PennyLane Demos: https://pennylane.ai/demonstrations
- NIST Post-Quantum Cryptography Project: https://csrc.nist.gov/projects/post-quantum-cryptography
- NIST PQC Standards Announcement: https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards
