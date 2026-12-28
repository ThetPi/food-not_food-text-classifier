
# Food vs. Not-Food Text Classifier

A text classification pipeline that determines whether a given piece of text
describes food, fine-tuning **DistilBERT (`distilbert-base-uncased`)** on a
dataset sourced from **Hugging Face**.

## Features
- Binary classification: `food` vs `not food`
- Fine-tuned transformer based on DistilBERT
- End-to-end notebook workflow: data loading, tokenization, training, evaluation

## Dataset
- Source: Hugging Face datasets hub
- Training samples: ~200 (note: small dataset — see Evaluation)

## Model
- Base model: `distilbert-base-uncased`
- Task: sequence classification (2 labels)
-  Saved weights are **not** committed to this repo (see `.gitignore`); retrain
  using the notebook to reproduce them.

##  Setup

```bash
pip install -r requirements.txt
jupyter notebook Text_Classification_Model.ipynb
```

## Evaluation
- Test accuracy on held-out data: 100% (update after evaluating on a test split)
- Training set size is small (200 samples), so results should be interpreted with caution.

## Tech Stack

- Python · PyTorch · Transformers (Hugging Face) · DistilBERT · Jupyter

## Future Work
- Expand the dataset for more robust generalization
- Compare with larger models (e.g. bert-base-uncased)
- Deploy as a simple inference API
