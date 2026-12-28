Mamba Architecture and harnessing the power for sentiment analysis

The maths behind Mamba (S4 → S6 → Mamba), its hardware-aware implementation, and a comparison with Transformer models on financial sentiment and long-document classification.

Contents
File	What it does
Mamba_Blog_pdf.pdf	The blog
MambaArch.ipynb	Mamba built from scratch, trained on a small dataset
Mamba_Pretrained.ipynb	Trains the models and compares them
For_user_to_verify.ipynb	Loads the trained weights and reproduces the results, with no training
Reproduce the results
Open For_user_to_verify.ipynb in Google Colab(or in your local machine)
Select a T4 GPU runtime.
Keep RETRAIN = False and click Run all.

The notebook installs its packages and downloads the weights (about 2 GB) from Mamba_pretrained_models.

## Results

**Short text** (accuracy / F1, %)

| Test | FinBERT | Mamba-130M |
|---|---|---|
| Financial PhraseBank (macro F1) | 96.7 / 96.2 | 96.2 / 94.9 |
| Financial tweets, not trained on (weighted F1) | 74.9 / 75.8 | 81.2 / 80.5 |

**Long documents** (arXiv classification, 200 test documents, accuracy %)

| Tokens | Mamba-130M | ModernBERT | Longformer |
|---|---|---|---|
| 1000 | 82.0 | 82.5 | 76.0 |
| 2000 | 82.0 | 81.0 | 75.5 |
| 4000 | 84.5 | 82.0 | 76.5 |
| 5000 | 86.0 | 81.0 | over limit |
| 6000 | 85.5 | 80.0 | over limit |
| 7000 | 86.0 | 81.5 | over limit |
Lengths are maximums; shorter documents are not padded up to them.

Accuracy and F1 should match on the same setup. Speed and memory figures will vary.
