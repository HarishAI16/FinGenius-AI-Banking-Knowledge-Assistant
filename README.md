# FinGeniusAI
Sample Agentic AI project.

## Setup
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
ollama pull llama3.1
ollama pull nomic-embed-text
uvicorn app:app --reload
