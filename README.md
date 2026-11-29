# AuroraStay RAG Q&A

Internal proof of concept for grounding AuroraStay hotel staff questions in
the supplied policy documents.

## Structure

- `backend/`: Flask API, RAG utilities, FAISS index location, dependencies, and Dockerfile
- `frontend/`: Streamlit interface, dependencies, and Dockerfile
- `Data/`: Policy PDFs and evaluation/test CSV files used by the notebook

## Local deployment

Set `OPENAI_API_KEY` and `OPENAI_API_BASE` in the deployment environment.
Do not commit credentials.

Build and run the backend:

```bash
cd backend
docker build -t aurora-backend .
docker run --name backend --network host \
  -e OPENAI_API_KEY="$OPENAI_API_KEY" \
  -e OPENAI_API_BASE="$OPENAI_API_BASE" \
  aurora-backend
```

Build and run the frontend in a second terminal:

```bash
cd frontend
docker build -t aurora-frontend .
docker run --name frontend --network host aurora-frontend
```
