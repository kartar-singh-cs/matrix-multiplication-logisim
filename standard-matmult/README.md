# Standard Matrix Multiplication — 4×4

![Logisim](https://img.shields.io/badge/Tool-Logisim-blue?style=flat-square)
![Level](https://img.shields.io/badge/Level-Standard-lightgrey?style=flat-square)
![IBA](https://img.shields.io/badge/Institute-IBA%20Karachi-yellow?style=flat-square)

The simplest of the three implementations. A 4×4 matrix multiplier built in Logisim using a 2×2 processing element and an adder. No pipelining, no tiling — just straightforward combinational logic doing the multiplication directly.

I built this first before touching systolic or tiling. It's not the most efficient approach, but understanding exactly why it doesn't scale is what made the other two implementations click.

---

## ⚙️ How It Works

The 2×2 processing element handles the core multiply-accumulate operation. Four of these are combined with adders to produce the full 4×4 result.

```
Input Matrix A (4×4) ──┐
                        ├──► Processing Element (2×2) ──► Adder ──► Output
Input Matrix B (4×4) ──┘
```

---

## 📁 Files

| File | Description |
|:-----|:------------|
| `matmult_processing_element_2x2.circ` | Core 2×2 multiply-accumulate unit |
| `standard_matmult.circ` | Full 4×4 matrix multiplier using the PE above |

---

## 📸 Screenshots

> See `/screenshots` folder for circuit diagrams

---

## 🛠️ How to Open

1. Download and install [Logisim](http://www.cburch.com/logisim/)
2. Open `standard_matmult.circ`
3. Load test inputs into Matrix A and B
4. Observe output matrix

---

## 📌 Why I Built This

Starting simple was intentional. Before building a systolic array, I needed to understand what problem it's actually solving. This circuit made it obvious — wiring a 4×4 multiply directly works, but it doesn't generalise and it doesn't scale. That realisation is what drove the next two implementations.

---

## 👨‍💻 Developer

**Kartar Singh**
CS Student @ IBA Karachi
[github.com/kartar-singh-cs](https://github.com/kartar-singh-cs)
