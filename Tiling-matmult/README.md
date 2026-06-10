# Tiling Matrix Multiplication — Logisim

![Logisim](https://img.shields.io/badge/Tool-Logisim-blue?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-Tiling-purple?style=flat-square)
![IBA](https://img.shields.io/badge/Institute-IBA%20Karachi-yellow?style=flat-square)

A tiling-based matrix multiplication circuit built in Logisim. Instead of multiplying the full matrix at once, this approach breaks large matrices into smaller tiles and multiplies each tile independently — then accumulates the results.

Tiling is what makes large matrix multiplication practical in real hardware. Building this after the systolic version showed me there's more than one smart way to solve the same problem.

---

## ⚙️ How It Works

Tiling splits the input matrices into sub-matrices (tiles), multiplies corresponding tiles, and sums the partial results using an accumulator.

```
Matrix A (4×4)          Matrix B (4×4)
┌────┬────┐             ┌────┬────┐
│ A00│ A01│             │ B00│ B01│
├────┼────┤      ×      ├────┼────┤
│ A10│ A11│             │ B10│ B11│
└────┴────┘             └────┴────┘
         ↓
   Tile multiply each pair
         ↓
   Accumulate partial results
         ↓
   Final output matrix
```

---

## 📁 Files

| File | Description |
|:-----|:------------|
| `Generalize_Tilling_MatMult.circ` | Generalized tiling multiplier — works for any matrix size |
| `Tilling_Matrix_4x4.circ` | Fixed 4×4 tiling matrix multiplier |
| `Tiling_processing_element_4x4.circ` | 4×4 processing element for tile computation |
| `Tilling_processing_element_2x2.circ` | 2×2 processing element for smaller tiles |
| `Accumulator.circ` | Accumulates partial products from each tile multiplication |

---

## 📸 Screenshots

> See `/screenshots` folder for circuit diagrams

---

## 🛠️ How to Open

1. Download and install [Logisim](http://www.cburch.com/logisim/)
2. Open `Tilling_Matrix_4x4.circ` for the basic implementation
3. Open `Generalize_Tilling_MatMult.circ` for the full generalized version

---

## 📌 Why I Built This

After building the systolic version, I wanted to see how tiling compared. They both solve the scalability problem but in different ways — systolic uses data flow, tiling uses decomposition. Building both back to back made the tradeoffs between them really clear.

---

## 👨‍💻 Developer

**Kartar Singh**
CS Student @ IBA Karachi
[github.com/kartar-singh-cs](https://github.com/kartar-singh-cs)
