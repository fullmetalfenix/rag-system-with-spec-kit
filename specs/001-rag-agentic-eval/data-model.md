# Data Model: Agentic RAG Evaluation System

## Entities

### User (Single User Scope)
- id: string
- role: string (`developer`)
- createdAt: datetime

Notes:
- Current scope assumes one local user; this entity exists mainly for traceability and future expansion.

### UploadedDocument
- id: string
- filename: string
- mimeType: string
- byteSize: number
- sourcePath: string
- uploadTimestamp: datetime
- checksum: string
- status: enum (`uploaded`, `processed`, `failed`)

### DocumentChunk
- id: string
- documentId: string (FK -> UploadedDocument.id)
- chunkIndex: number
- text: string
- tokenEstimate: number
- startOffset: number
- endOffset: number
- metadata: object

### EmbeddingRecord
- id: string
- chunkId: string (FK -> DocumentChunk.id)
- embeddingModel: string
- vector: array<number>
- dimensions: number
- embeddedAt: datetime

### VectorIndexEntry
- id: string
- chunkId: string (FK -> DocumentChunk.id)
- indexNamespace: string
- metadata: object
- createdAt: datetime

### RetrievalRequest
- id: string
- query: string
- lexicalWeight: number
- semanticWeight: number
- threshold: number
- createdAt: datetime

### RetrievalResult
- id: string
- requestId: string (FK -> RetrievalRequest.id)
- chunkId: string (FK -> DocumentChunk.id)
- semanticScore: number
- lexicalScore: number
- hybridScore: number
- passedThreshold: boolean
- rank: number

### GenerationRequest
- id: string
- retrievalRequestId: string (FK -> RetrievalRequest.id)
- developerRolePrompt: string
- userQuery: string
- modelName: string
- createdAt: datetime

### GenerationResponse
- id: string
- generationRequestId: string (FK -> GenerationRequest.id)
- answerText: string
- citations: array<object>
- responseLatencyMs: number
- createdAt: datetime

### EvalDataset
- id: string
- name: string
- version: string
- sourcePath: string
- createdAt: datetime

### EvalTestCase
- id: string
- datasetId: string (FK -> EvalDataset.id)
- inputQuery: string
- expectedAnswer: string
- expectedContextRefs: array<string>
- metadata: object

### EvalRun
- id: string
- datasetId: string (FK -> EvalDataset.id)
- runTimestamp: datetime
- modelConfigSnapshot: object
- retrievalConfigSnapshot: object

### EvalMetricResult
- id: string
- evalRunId: string (FK -> EvalRun.id)
- testCaseId: string (FK -> EvalTestCase.id)
- metricName: enum (`TestCase`, `AnswerRelevancy`, `ContextualRecall`, `Hallucination`, `Perception`)
- score: number
- passed: boolean
- details: object

## Relationships
- UploadedDocument 1 -> many DocumentChunk
- DocumentChunk 1 -> 1 EmbeddingRecord
- DocumentChunk 1 -> 1 VectorIndexEntry
- RetrievalRequest 1 -> many RetrievalResult
- RetrievalResult many -> 1 DocumentChunk
- GenerationRequest 1 -> 1 GenerationResponse
- EvalDataset 1 -> many EvalTestCase
- EvalDataset 1 -> many EvalRun
- EvalRun 1 -> many EvalMetricResult
- EvalMetricResult many -> 1 EvalTestCase

## Validation Rules
- Uploaded files must pass allowed MIME/type checks.
- Chunk text cannot be empty.
- Threshold must be in [0, 1] unless custom scorer states otherwise.
- Metric names are constrained to configured DeepEval metric set.
- Logs must exclude secrets and PII fields.
