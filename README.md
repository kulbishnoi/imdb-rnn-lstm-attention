# IMDB Sentiment — RNN, LSTM, and Attention

Coursework Part B: recurrent neural networks for binary sentiment
classification on the
[IMDB Large Movie Review Dataset](https://ai.stanford.edu/~amaas/data/sentiment/).
We compare a vanilla RNN, an LSTM, and an attention-augmented LSTM, each with
three embedding strategies (one-hot / Word2Vec / GloVe).

## What's in this repo

| File | Purpose |
|---|---|
| `imdb_partB.ipynb` | Full Colab notebook (Q-B1 through Q-B6) |
| `report_template_B.tex` | Standalone LaTeX template (manual fill-in backup) |
| `README.md` | This file |
| `.gitignore` | Keeps caches / checkpoints / large binaries out of git |

The notebook itself **auto-generates** a fully-populated `report.tex` (with
the actual numbers from your run) into Google Drive — the `.tex` file in this
repo is just a manual-fill backup.

## Questions answered

| Q  | Task |
|----|---|
| B1 | Dataset portion + preprocessing (HTML strip, lowercase, regex tokenise) |
| B2 | Vocabulary construction + three embedding methods |
| B3 | Vanilla RNN (L=2, h=128) + analysis of vanishing gradients |
| B4 | Same RNN with one-hot / Word2Vec / GloVe — compared |
| B5 | LSTM with the same three embeddings — compared with RNN |
| B6 | Attention-augmented LSTM + visualisation + overhead analysis |

## How to run

1. Open `imdb_partB.ipynb` in [Google Colab](https://colab.research.google.com/).
2. **Runtime → Change runtime type → T4 GPU**.
3. **Runtime → Run all**.
4. The notebook mounts your Google Drive at
   `/content/drive/MyDrive/imdb_assignment/` and writes all checkpoints,
   embeddings, metrics, figures, and the LaTeX report there.

### Resuming after a Colab disconnection
Just re-run all cells. Tokenised arrays, the trained Word2Vec model, the
GloVe matrix, and per-experiment checkpoints are all cached on Drive — no
work is repeated.

## Time budget on a Colab T4

| Stage | Approx. wall time |
|---|---|
| Setup + IMDB download + tokenisation | 3–5 min |
| Word2Vec training on IMDB | 3–5 min |
| GloVe download + matrix construction | 2–3 min |
| B3 — RNN (one-hot / scratch) | 4–6 min |
| B4 — RNN × {Word2Vec, GloVe} | 8–12 min |
| B5 — LSTM × 3 embeddings | 15–25 min |
| B6 — Attention LSTM | 5–8 min |
| Plots + report | 2–3 min |
| **Total** | **~ 45 – 70 min** |

## Hyper-parameters (shared across all experiments)

| | Value |
|---|---|
| Vocabulary size | 20 000 |
| Embedding dim | 100 |
| Sequence length | 200 |
| Hidden dim (h) | 128 |
| Number of layers (L) | 2 |
| Batch size | 64 |
| Optimiser | Adam, lr 1e-3, weight decay 1e-5 |
| Schedule | Cosine annealing |
| Gradient clip (ℓ²) | 5.0 |
| Epochs | 8 |

Keeping every knob fixed across experiments isolates the effect of the
single change being studied (cell type, embedding choice, attention).

## Outputs (written to your Google Drive)

```
imdb_assignment/
├── checkpoints/        # one .pt per experiment, fully resumable
├── history/            # per-epoch loss & accuracy curves (JSON)
├── figures/            # PNGs used in the report
├── data/               # HuggingFace IMDB cache
├── processed/          # tokenised int arrays + vocab (cached once)
├── embeddings/         # Word2Vec & GloVe matrices (cached once)
├── results.json        # final scalar metrics
└── report/
    ├── report.tex      # auto-generated report
    └── *.png
```

## Compiling the report

```bash
cd "/content/drive/MyDrive/imdb_assignment/report"
pdflatex report.tex
```

Or upload that folder to [Overleaf](https://www.overleaf.com/) and compile
there.
