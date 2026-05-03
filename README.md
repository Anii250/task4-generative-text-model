# 📝 Task 4 — Generative Text Model

> Build a text generation system using **GPT-2 (Transformer)** and a custom **LSTM** to generate coherent paragraphs on specific topics based on user prompts.

---

## 📋 Contents

| File | Description |
|---|---|
| `Task4_Generative_Text_Model.ipynb` | Main notebook — full implementation & demo |
| `lstm_training_curves.png` | Generated after running — LSTM loss/perplexity plots |
| `README.md` | This file |

---

## 🚀 Quick Start

### Option A — Google Colab (Recommended, no setup needed)

1. Open [Google Colab](https://colab.research.google.com/)
2. Click **File → Upload notebook** and upload `Task4_Generative_Text_Model.ipynb`
3. Click **Runtime → Run all**

### Option B — Local Jupyter

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/task4-generative-text-model.git
cd task4-generative-text-model

# 2. Create virtual environment (optional but recommended)
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install torch transformers ipywidgets matplotlib jupyter

# 4. Launch Jupyter
jupyter notebook Task4_Generative_Text_Model.ipynb
```

---

## 🧠 Models

### GPT-2 (Transformer)
- Pre-trained by OpenAI on 40 GB of web text
- ~117M parameters
- Uses **BPE tokenisation** + multi-head self-attention
- Controlled via `temperature`, `top_k`, `top_p`, `repetition_penalty`

### CharLSTM (Custom)
- Built and trained from scratch with PyTorch
- ~380K parameters
- **Character-level** language model
- 2-layer LSTM with embedding + dropout + linear head

---

## ⚙️ Key Hyperparameters

| Parameter | GPT-2 | CharLSTM |
|---|---|---|
| Temperature | 0.85 | 0.7 |
| top-k | 50 | — |
| top-p (nucleus) | 0.92 | — |
| Repetition penalty | 1.2 | — |
| Max tokens / chars | 200 | 400 |

---

## 📊 Results

| Feature | GPT-2 | CharLSTM |
|---|---|---|
| Coherence | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| Parameters | 117M | 380K |
| Training time | Pre-trained | ~1 min |
| Best for | Production | Learning |

---

## 🖥️ Interactive Widget

The notebook includes an **ipywidgets UI** to:
- Select between GPT-2 and CharLSTM
- Choose from preset topics or type a custom prompt
- Adjust temperature and output length with sliders
- Generate and display results inline

---

## 📦 Dependencies

```
torch>=2.0
transformers>=4.35
ipywidgets>=8.0
matplotlib>=3.7
jupyter
```

---

## 👤 Author

Built as part of an AI/ML internship task series.
