# Docker Deployment

KGSUM provides three main Docker services for full-stack deployment: backend, frontend, and GraphDB.

## Backend Dockerfile

- Miniconda base image
- Copies backend code, config, models
- Installs dependencies from `environment.yml`
- Installs spaCy models for multi-language NER (English, German, Italian, Spanish, Dutch, Portuguese, Russian, French, Chinese, Japanese, Universal Dependencies)
- Exposes port 5000

## Frontend Dockerfile

- Node.js base image
- Installs npm dependencies and builds Next.js frontend
- Accepts environment variables for Clerk authentication

## GraphDB Dockerfile

- Ontotext GraphDB base image
- Custom security config
- Exposes port 7200

## Compose and Startup

```sh
cd docker
docker-compose up
```

Configure the `.env` file for all necessary environment variables.

---

Continue to [Data Extraction & Preprocessing](Data-Extraction-and-Preprocessing)