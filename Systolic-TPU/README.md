# Systolic TPU — Matrix Multiplication

![Logisim](https://img.shields.io/badge/Tool-Logisim-blue?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-Systolic%20Array-orange?style=flat-square)
![IBA](https://img.shields.io/badge/Institute-IBA%20Karachi-yellow?style=flat-square)

A systolic array implementation of matrix multiplication in Logisim. Data flows rhythmically through a grid of processing elements — each PE receives values from its neighbors, computes a partial product, and passes results along.

This started as a basic 4×4 systolic circuit, then went through several iterations to become a fully generalized TPU that handles any matrix size automatically using just four instructions.

---

## ⚙️ How It Works

In a systolic array, data flows through the circuit like a wave. Each processing element does a small multiply-accumulate and passes the result to the next PE — no central controller needed.

```
A values flow →  [PE] → [PE] → [PE] → [PE]
                  ↓       ↓      ↓      ↓
B values flow ↓  [PE] → [PE] → [PE] → [PE]
                  ↓       ↓      ↓      ↓
                 [PE] → [PE] → [PE] → [PE]
                  ↓       ↓      ↓      ↓
                 out     out    out    out
```

The generalized TPU takes this further — it selects the correct 2×2 sub-matrices from A and B automatically, multiplies them, and accumulates the results. Fully automatic with 4 instructions.

---

## 📁 Files

| File | Description |
|:-----|:------------|
| `generalized_systolic_TPU.circ` | Fully generalized TPU — handles all matrix sizes automatically |
| `systolic_matmult_4x4.circ` | First systolic implementation — fixed 4×4 multiplier |
| `systolic_processing_element_2x2.circ` | 2×2 processing element for systolic computation |
| `systolic_tiling_processing_element_4x4.circ` | 4×4 processing element for larger systolic operations |
| `Accumulator.circ` | Running sum circuit — accumulates partial products across cycles |

---

## 📸 Screenshots

> See `/screenshots` folder for circuit diagrams

---

## 🛠️ How to Open

1. Download and install [Logisim](http://www.cburch.com/logisim/)
2. Start with `systolic_matmult_4x4.circ` to understand the basic flow
3. Then open `generalized_systolic_TPU.circ` to see the full implementation

---

## 📌 Development Process

Started with `systolic_matmult_4x4.circ` as a fixed circuit, then went through multiple iterations to build the generalized version. The accumulator was added separately to handle partial product summation cleanly.

---

## 👨‍💻 Developer

**Kartar Singh**
CS Student @ IBA Karachi
[github.com/kartar-singh-cs](https://github.com/kartar-singh-cs)
