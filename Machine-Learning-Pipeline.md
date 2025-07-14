# Machine Learning Pipeline

## Training

- Full pipeline:  
  ```sh
  python train.py
  ```
- Stepwise:  
  Run scripts in `/src` (e.g., `predict_category.py`, `predict_autoencoder.py`)

## Oversampling

- Enable with `"oversample": true` in `config.json`
- Balances class distribution during training

## TF-IDF Autoencoder

- Enable with `"use_tfidf_autoencoder": true` in `config.json`
- Uses TF-IDF vectors with neural autoencoder for feature learning

```json
{
  "training": {
    "oversample": true,
    "use_tfidf_autoencoder": true
  }
}
```

---

Continue to [Configuration](Configuration)