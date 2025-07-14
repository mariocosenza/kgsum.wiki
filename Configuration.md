# Configuration

Major workflow phases and ML/classifier parameters are set in `config.json`:

```json
{
  "labeling": { "search_zenodo": true, "search_github": true, "search_lod_cloud": true },
  "extraction": { "extract_sparql": true },
  "processing": { "use_ner": true, "use_filter": true },
  "training": { "classifier": "NAIVE_BAYES", "feature": ["CURI", "PURI"], "oversample": false, "max_token": 256, "use_tfidf_autoencoder": true },
  "profile": { "store_profile_after_training": false }
}
```

Available classifiers: SVM, NAIVE_BAYES, KNN, J48, MISTRAL, MLP, DEEP, BATCHNORM

---

Continue to [API Usage](API-Usage)