# Quickstart: Agentic RAG Evaluation System

## Prerequisites
- Node.js <= 22.0.0
- A Gemini API key configured in local `.env`
- Example document files for upload
- Optional evaluation dataset file

## 1) Install dependencies

```bash
npm install
```

## 2) Configure environment

Create a local `.env` file with required keys (do not commit it):

```bash
GEMINI_API_KEY=your_key_here
CHAT_MODEL=gemini-2.5-pro
EMBEDDING_MODEL=text-embedding-004
PORT=3000
```

## 3) Run the service

```bash
npm run dev
```

## 4) Upload sample documents

```bash
curl -X POST http://localhost:3000/documents/upload \
  -F "files=@./samples/doc1.txt" \
  -F "files=@./samples/doc2.txt"
```

Expected outcome:
- Upload accepted
- Background ingestion/chunking begins

## 5) Check document status

```bash
curl http://localhost:3000/documents/{documentId}/status
```

Expected outcome:
- Status transitions from `uploaded` -> `processed`

## 6) Run retrieval

```bash
curl -X POST http://localhost:3000/retrieval/query \
  -H "Content-Type: application/json" \
  -d '{
    "query": "What are the key design goals?",
    "threshold": 0.65,
    "topK": 5,
    "lexicalWeight": 0.4,
    "semanticWeight": 0.6
  }'
```

Expected outcome:
- Results include only chunks that pass threshold filtering

## 7) Run generation

```bash
curl -X POST http://localhost:3000/generation/respond \
  -H "Content-Type: application/json" \
  -d '{
    "query": "Summarize the design goals in 3 bullets.",
    "developerRole": "You are a precise technical assistant.",
    "context": []
  }'
```

Expected outcome:
- Grounded response with citations/metadata where available

## 8) Run DeepEval

```bash
curl -X POST http://localhost:3000/evaluation/run \
  -H "Content-Type: application/json" \
  -d '{
    "datasetPath": "./eval/sample-eval.json",
    "metrics": ["TestCase", "AnswerRelevancy", "ContextualRecall", "Hallucination", "Perception"]
  }'
```

Expected outcome:
- Metric-level evaluation report with pass/fail and score details

## Validation Checklist
- Upload and chunking complete successfully
- Hybrid retrieval threshold filters low confidence results
- Generation uses editable developer role prompt
- Evaluation metrics execute and return structured output
- Logs show timing/trace info without PII or secrets
