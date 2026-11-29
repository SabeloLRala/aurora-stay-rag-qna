# AuroraStay RAG Q&A

Internal proof of concept for grounding AuroraStay hotel staff questions in
the supplied policy documents.

## Structure

- `backend/`: Flask API, RAG utilities, FAISS index location, dependencies, and Dockerfile
- `frontend/`: Streamlit interface, dependencies, and Dockerfile
- `Data/`: Policy PDFs and evaluation/test CSV files used by the notebook
- `compose.yaml`: Compose deployment for the API and interface

## Run the application

Set `OPENAI_API_KEY` and `OPENAI_API_BASE` in the environment used to run Docker Compose. Do not commit credentials.

```bash
export OPENAI_API_KEY="your-key"
export OPENAI_API_BASE="your-api-base"
docker compose up --build
```

In PowerShell, set the same values with `$env:OPENAI_API_KEY` and `$env:OPENAI_API_BASE` before running `docker compose up --build`.

Open forwarded port **8501** for the Streamlit staff interface. The API is available on port **7860**. The frontend connects to the backend using the Compose service name, not container-local `localhost`.

Stop the services with `docker compose down`.
