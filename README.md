Got you — here’s a tighter, clean README that still looks legit without overwhelming people:

---

# 📚 Transformer for Next-Token Prediction (Tiny Shakespeare)

**Selam Zeray (sz3406)**
**Model:** Tiny Transformer (PyTorch)
**Dataset:** Tiny Shakespeare
**GitHub:** *[Add link]*

---

## 🚀 Overview

This project implements a **Transformer from scratch in PyTorch** for **next-token prediction** on the Tiny Shakespeare dataset.

Built components:

* Multi-head self-attention (causal masking)
* Sinusoidal positional encoding
* Feed-forward network (FFN)
* RMSNorm + residual connections

An automated **hyperparameter search** was used to find the best model, which was then trained for 100 epochs.

---

## 📊 Data

* 1.1M characters → **BPE tokenized (vocab = 500)**
* Compression: **2.2×**
* Sequence length: 50 (stride 25)
* Split: 80% train / 20% validation

---

## 🧠 Model

* d_model = 128
* d_ff = 512
* heads = 2
* layers = 4
* ~**854K parameters**

> FFN accounts for ~62% of model capacity.

---

## ⚙️ Training

* Optimizer: Adam
* LR: 1e-3 + ReduceLROnPlateau
* Batch size: 32
* Epochs: 100
* Dropout: 0.1

---

## 🧪 Results

* **Val Loss:** 3.76
* **Perplexity:** **43.05**

➡️ 21% improvement over baseline
➡️ 11.6× better than random (PPL = 500)

---

## 🔍 Key Insights

* **d_ff (512)** was the most impactful hyperparameter
* Deeper models (4 layers) improved performance
* Attention heads specialize:

  * Early layers → local context
  * Deeper layers → long-range & structural patterns

---

## ▶️ Run

```bash
git clone <repo-link>
cd <repo>
pip install -r requirements.txt
python train.py
```

---

## 🤖 Note

AI tools were used for **learning, debugging, and analysis only**.
All implementation is original.

---

If you want a *slightly more impressive GitHub look*, I can add:

* badges (PyTorch, Colab, etc.)
* sample generated Shakespeare text (this one is 🔥 for recruiters)

