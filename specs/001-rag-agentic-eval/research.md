# Research: Agentic RAG Evaluation System

## Decision 1: Backend framework
- Decision: Use Express.js for the backend service.
- Rationale: Aligns with constitution requirement and keeps API wiring simple for upload, query, and evaluation endpoints.
- Alternatives considered:
  - Fastify: Strong performance, but not required for demo scope and adds migration risk vs constitution language.
  - Koa: Minimal API, but fewer out-of-box patterns for this team context.

## Decision 2: LLM + embedding provider
- Decision: Use Gemini for both chat generation and embeddings.
- Rationale: Matches product direction, reduces multi-provider complexity, and keeps evaluation focused on pipeline quality.
- Alternatives considered:
  - OpenAI split stack: Not selected because provider-comparison is outside current scope.
  - Mixed providers (chat != embeddings): Deferred to future extensions; increases config complexity.

## Decision 3: Orchestration framework
- Decision: Use LangChain for ingestion orchestration, retriever composition, and generation pipeline composition where practical.
- Rationale: Reusable abstractions for chunking, retrieval, prompt templates, and chain-based invocation.
- Alternatives considered:
  - Fully custom orchestration: More control but slower delivery and higher maintenance for demo.

## Decision 4: Local vector store approach
- Decision: Use a local persistent vector index adapter with metadata support and Node compatibility.
- Rationale: Supports single-user local demo requirements and retrieval metadata filtering.
- Alternatives considered:
  - Hosted vector DB (Pinecone/Weaviate): Out of scope for local single-user demo.
  - In-memory only index: Poor persistence and weak reproducibility for eval runs.

## Decision 5: Chunking strategy
- Decision: Use recursive text chunking with overlap and document metadata preservation.
- Rationale: Balance context quality and retrieval granularity while enabling traceability back to source docs.
- Alternatives considered:
  - Fixed-size hard split only: Simpler but degrades semantic boundaries.
  - Semantic chunking only: Higher complexity not required for initial demo.

## Decision 6: Retrieval strategy
- Decision: Implement hybrid retrieval combining semantic similarity and lexical retrieval with threshold filtering.
- Rationale: Improves precision/recall balance and enforces confidence filtering before generation.
- Alternatives considered:
  - Semantic-only retrieval: Can miss exact-match critical terms.
  - Lexical-only retrieval: Weaker semantic matching for paraphrased questions.

## Decision 7: Generation pipeline boundaries
- Decision: Keep generation as a separate pipeline function that accepts retrieved context + editable developer role/query.
- Rationale: Preserves testability and allows prompt/role iteration without changing retriever implementation.
- Alternatives considered:
  - Monolithic retrieval+generation function: Faster initially but poor maintainability.

## Decision 8: Evaluation strategy
- Decision: Add an evaluation service that runs DeepEval metrics over supplied test cases and records per-test outputs.
- Rationale: Enables measurable quality checks and repeatability.
- Alternatives considered:
  - Manual spot checks only: Insufficient rigor and weak regression tracking.

## Decision 9: Observability and compliance
- Decision: Use structured logs with correlation IDs and response-time metrics while excluding PII and secrets.
- Rationale: Aligns with constitution observability/security requirements and supports debugging.
- Alternatives considered:
  - Unstructured console logs: Faster but poor traceability and governance risk.
