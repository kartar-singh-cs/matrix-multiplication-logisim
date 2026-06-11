# Matrix Multiplication Circuits — Logisim

![Logisim](https://img.shields.io/badge/Tool-Logisim-blue?style=flat-square)
![Digital Logic](https://img.shields.io/badge/Concepts-Digital%20Logic-green?style=flat-square)
![Architecture](https://img.shields.io/badge/Concepts-Computer%20Architecture-orange?style=flat-square)
![IBA](https://img.shields.io/badge/Institute-IBA%20Karachi-yellow?style=flat-square)

Three different hardware implementations of matrix multiplication, built in Logisim as part of my Introduction to Computing course at IBA Karachi.

I started with the simplest approach — a standard 4×4 multiplier — then worked my way up to a fully generalized systolic TPU that handles any matrix size automatically. Each implementation taught me something different about how hardware actually computes things.

---

## 📁 Implementations

| Folder | Description |
|:-------|:------------|
| [standard-matmult](./standard-matmult) | Basic 4×4 matrix multiplication — straightforward combinational circuit with a 2×2 processing element and adder |
| [Systolic-TPU](./Systolic-TPU) | Systolic array architecture — data flows through processing elements in a wave pattern, includes a generalized TPU that handles all matrix sizes automatically |
| [Tiling-matmult](./Tiling-matmult) | Tiling approach — breaks large matrices into smaller tiles and multiplies them independently, includes generalized and 4×4 variants |

---

## 🧠 Concepts Covered

| Concept | Where Applied |
|:--------|:-------------|
| **Combinational Logic** | Standard MatMult — adders and multipliers wired directly |
| **Systolic Arrays** | Systolic TPU — data flows rhythmically through PE grid |
| **Tiling / Blocking** | Tiling MatMult — matrix split into sub-matrices for parallel computation |
| **Processing Elements** | All three — custom 2×2 and 4×4 PEs built from scratch |
| **Accumulators** | Systolic & Tiling — running sum circuits for partial products |

---
## 📸 Circuit Screenshots

### Standard 4×4 Matrix Multiplication Circuit
![Standard Circuit](assets/standard-circuit.png)

### Generalized Tiling Circuit
![Tiling Circuit](assets/tiling-circuit.png)

### Generalized Systolic Array TPU
![Systolic TPU](assets/systolic-tpu-circuit.png)

## 🛠️ Tools

- **Logisim** — digital circuit simulator
- Built and tested entirely in hardware logic — no software, no code

---

## 📌 Why I Built This

I wanted to understand how matrix multiplication actually happens at the hardware level — not just the math, but the circuits. Building three different versions showed me why systolic arrays exist: the standard approach works but doesn't scale. The generalized TPU at the end felt like the payoff for all the iterations before it.

---

## 👨‍💻 Developer

**Kartar Singh**
CS Student @ IBA Karachi
[github.com/kartar-singh-cs](https://github.com/kartar-singh-cs)
