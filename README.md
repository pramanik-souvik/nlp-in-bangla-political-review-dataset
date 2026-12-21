# Bangla Political Comment Sentiment Classification

> This is a fork of [atikulmunna/nlp-in-bangla-political-review-dataset](https://github.com/atikulmunna/nlp-in-bangla-political-review-dataset) by **Atikul Islam Munna**, who created the project, the dataset file and the original ALBERT, DistilBERT and ELECTRA notebooks. My contribution, merged upstream, was the BERT, XLM-RoBERTa, DeBERTa and XLNet notebooks.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Transformers](https://img.shields.io/badge/Hugging%20Face-Transformers-FFD21E)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

Binary sentiment classification of Bangla comments on political posts, comparing seven pretrained transformer encoders fine-tuned with the Hugging Face `Trainer`.

## Dataset

`data/bangla_political_comments.csv` has 1,400 Bangla comments with columns `Comment`, `Label` and `Language`. Labels are imbalanced: 977 negative and 423 positive. Every notebook uses an 80/20 train/test split, giving 280 test comments.

## Results

Test-set numbers from the saved notebook outputs (best run per notebook):

| Model | Notebook | Accuracy | Macro F1 |
|---|---|---|---|
| XLM-RoBERTa base | `roberta.ipynb` | 0.914 | 0.90 |
| BERT base (uncased) | `bert.ipynb` | 0.900 | 0.88 |
| DistilBERT base (uncased) | `distil-bert.ipynb` | 0.825 | 0.78 |
| ALBERT base v2 | `albert.ipynb` | 0.693 | 0.41 |
| DeBERTa base | `deberta.ipynb` | 0.693 | 0.41 |
| XLNet base (cased) | `xlnet.ipynb` | 0.693 | 0.41 |
| ELECTRA base | `electra.ipynb` | 0.682 | 0.41 |

ALBERT, DeBERTa, XLNet and ELECTRA predict the majority (negative) class for every comment; a macro F1 of 0.41 and accuracy equal to the negative share of the test set give that away.

## Repository structure

```
.
├── data/
│   └── bangla_political_comments.csv
├── albert.ipynb
├── bert.ipynb
├── deberta.ipynb
├── distil-bert.ipynb
├── electra.ipynb
├── roberta.ipynb
├── xlnet.ipynb
└── LICENSE
```

## Getting started

```bash
git clone https://github.com/pramanik-souvik/nlp-in-bangla-political-review-dataset.git
cd nlp-in-bangla-political-review-dataset
pip install torch transformers datasets peft nlpaug scikit-learn pandas numpy matplotlib seaborn
jupyter notebook
```

## Credits

- Original repository, dataset file and initial notebooks: [Atikul Islam Munna](https://github.com/atikulmunna)
- Additional model notebooks: [Souvik Pramanik](https://github.com/pramanik-souvik)

## License

MIT License, copyright 2025 Atikul Islam Munna. See [LICENSE](LICENSE).
