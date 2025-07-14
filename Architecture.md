# Architecture

## Backend

- Python 3.12, Flask (async), Gunicorn for serving
- ML/data pipeline: PyTorch, Scikit-Learn, Hugging Face Transformers, spaCy, RDFLib, pandas
- API endpoints for file and SPARQL ingestion
- Modular scripts for data extraction, preprocessing, training, and profiling
- Extensible architecture via config and Python scripts

## Frontend

- Built with Next.js, React, Shadcn, TailwindCSS, Typescript
- Features: data upload, profile visualization, documentation, authentication (Clerk)
- Markdown documentation viewer for changelogs and guides

---

Continue to [Docker Deployment](Docker-Deployment)