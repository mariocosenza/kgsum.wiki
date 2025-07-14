# Data Extraction and Preprocessing

The pipeline is fully scriptable and modular. Extraction scripts in `src/data_extraction` handle downloading and preparing Zenodo, GitHub, and LOD Cloud datasets. Supports RDF file uploads (up to 500MB) and remote SPARQL endpoints.

## Preprocessing

- Automated merging, cleaning, and feature extraction
- spaCy pipelines for multi-language NER (Named Entity Recognition)
- Filtering and validation for dataset integrity
- Combines main datasets, void descriptions, and LOV (Linked Open Vocabularies)

### Usage

```sh
python src/preprocessing.py --gpu --no-ner --no-filter
```
- `--gpu` enables GPU for spaCy
- `--no-ner` disables NER
- `--no-filter` disables filter checks

Example code:
```python
def main(use_ner: bool = True, use_gpu: bool = False, enable_filter: bool = True) -> None:
    logger.info("Starting preprocessing workflow. NER enabled: %s, GPU enabled: %s, filter enabled: %s", use_ner, use_gpu, enable_filter)
    df = merge_dataset()
    combined_df = preprocess_combined(df, pipeline_dict, fallback_pipeline, use_ner=use_ner, enable_filter=enable_filter)
    final_df.to_json(output_path, orient="records", lines=False)
```

---

Continue to [Machine Learning Pipeline](Machine-Learning-Pipeline)