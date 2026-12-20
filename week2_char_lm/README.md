# Week 2: Creating a Small Language Model

**Generative AI & LLM Internship — Skill Nexis**

This project implements both **Assignment 2 (Language Model Training)** and **Mini Project 2 (Character-Level Text Generator)** in a single reproducible Jupyter notebook (`char_language_model.ipynb`) using PyTorch (`torch.manual_seed(1337)`).

## Project Structure

```text
week2_char_lm/
├── char_language_model.ipynb   # Executed notebook with all outputs & plots
├── data/
│   ├── tinyshakespeare.txt     # Dataset A (auto-downloaded via urllib)
│   └── names.txt               # Dataset B (auto-downloaded via urllib)
├── outputs/
│   ├── loss_curve.png          # Assignment 2 train/val loss curve
│   ├── names_loss_curve.png    # Mini Project 2 train/val loss curve
│   ├── model.pt                # Saved BigramLanguageModel state_dict (names)
│   ├── vocab.json              # Saved vocabulary (stoi, itos) and config
│   └── results.md              # Loss tables, samples, and before/after text
├── requirements.txt
├── .gitignore
└── README.md
```

## Datasets

1. **Dataset A — Tiny Shakespeare (Assignment 2)**
   - **Source:** [karpathy/char-rnn `input.txt`](https://raw.githubusercontent.com/karpathy/char-rnn/master/data/tinyshakespeare/input.txt) (~1.1 MB of concatenated plays by William Shakespeare).
   - **Licence:** Public Domain (William Shakespeare's works are in the public domain; compiled dataset is openly available for research and education).

2. **Dataset B — First Names (Mini Project 2)**
   - **Source:** [karpathy/makemore `names.txt`](https://raw.githubusercontent.com/karpathy/makemore/master/names.txt) (first names list, originally compiled from US Social Security Administration baby names data).
   - **Licence:** MIT License (`karpathy/makemore` repository) / Public Domain (US SSA baby names data).

## How to Run

```bash
cd week2_char_lm
pip install -r requirements.txt
jupyter notebook
```

Then open `char_language_model.ipynb` and run all cells top-to-bottom. Both datasets are downloaded automatically into `data/` using `urllib` if not already present.

## Results Summary (From Real Run)

| Dataset | Model | Initial Train Loss | Initial Val Loss | Final Train Loss | Final Val Loss |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Tiny Shakespeare (5,000 steps) | `BigramLanguageModel` | 4.7783 | 4.7677 | 2.4632 | 2.4832 |
| Names (`names.txt`, 3,000 steps) | `BigramLanguageModel` | 3.7171 | 3.7133 | 2.4649 | 2.4700 |

### 10 Generated Name Samples (Mini Project 2)

Duplicates of real names in `names.txt`: **1 / 10** (`ren`).

| # | Starter | Generated Name | In Dataset? |
| :---: | :---: | :--- | :--- |
| 1 | `a` | `aenanan` | No (novel) |
| 2 | `k` | `kellerrayneelaiginnn` | No (novel) |
| 3 | `m` | `m` | No (novel) |
| 4 | `s` | `si` | No (novel) |
| 5 | `r` | `ren` | Yes (duplicate) |
| 6 | (none) | `lisioweniholavaidaiz` | No (novel) |
| 7 | (none) | `ariricammanysma` | No (novel) |
| 8 | (none) | `tcquiteiarlylyaruda` | No (novel) |
| 9 | (none) | `hiqusinodikfinnechie` | No (novel) |
| 10 | (none) | `mitade` | No (novel) |

## Limitations and Next Steps

- **Limitation:** A bigram language model only sees **one previous character** when predicting the next character. Because it has no memory of earlier characters in the word or sentence, it learns plausible local letter pairs and spacing, but cannot form coherent grammar, full words consistently, or long-range structure.
- **Next steps:**
  1. Expand the context window so the model can condition on multiple previous characters at once.
  2. Introduce **self-attention** (Queries, Keys, and Values with a causal mask) so each position can look back at relevant earlier positions.
  3. Stack attention and feed-forward blocks into a small **Transformer** language model.
