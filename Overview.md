# Overview

KGSUM v1.0.0 is a scalable, modular, and extensible platform for profiling and classifying Knowledge Graphs using both traditional machine learning and large language models. It is designed for research and production environments, focusing on semantic analysis and categorization of RDF datasets with an emphasis on LOD Cloud categories.

## Main Features

- Profiling and classification of knowledge graphs via RDFLib, ML, and LLMs
- Ingestion via RDF file (up to 500MB) or SPARQL endpoint
- Automated data extraction, cleaning, and model training pipeline
- Extensible classifier set: SVM, NAIVE_BAYES, KNN, J48, MISTRAL, MLP, DEEP, BATCHNORM
- Dockerized deployment with local and remote endpoints; support for GraphDB
- Customizable via configuration and environment variables

---

Continue to [Architecture](Architecture)