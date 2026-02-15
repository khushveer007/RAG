flowchart TD
  %% ========== Upload ==========
  U[Founder] -->|1 Upload PDF/XLSX| FE[Web App]
  FE -->|2 POST /documents| API[API Server\n(FastAPI/Node)]

  %% ========== Storage ==========
  API -->|3 Save file| OBJ[(Object Store\nMinIO (OSS) OR DO/Linode/Azure credits)]
  API -->|4 Save metadata| PG[(Postgres + pgvector)]
  API -->|5 Enqueue job| Q[(Redis Queue\n+ Celery Workers)]

  %% ========== Parse ==========
  Q --> R[6 Router: detect file type\n(PDF text vs scanned vs XLSX)]
  R -->|XLSX| XLSX[7A Parse Excel\n(pandas/openpyxl)]
  R -->|PDF machine-generated| PDF1[7B Parse PDF\npdfplumber + Camelot/Tabula]
  R -->|PDF scanned/images| OCR[7C OCR + tables\nPaddleOCR/Tesseract + Table Transformer]

  XLSX --> CAN[(8 Canonical Extract JSON\nrows/cols/kv + evidence pointers)]
  PDF1 --> CAN
  OCR --> CAN

  %% ========== Map to schema (LLM) ==========
  CAN --> LLM[9 Schema mapping + cleanup\nOllama LLM + Structured Outputs\n(JSON schema via Pydantic)]
  LLM --> SNAP[(10 FinancialSnapshot JSON\nvalues + confidence + evidence)]

  %% ========== Validate ==========
  SNAP --> VAL[11 Validation engine\nGreat Expectations or Pandera\nmath + totals + period + currency]
  VAL -->|pass| READY[12 READY_FOR_REVIEW]
  VAL -->|fail/low confidence| NEEDS[12 NEEDS_REVIEW]

  %% ========== Review + Commit ==========
  READY --> UI[13 Review UI\nhighlight evidence]
  NEEDS --> UI
  UI -->|14 Approve/Edit| COMMIT[Commit Service]
  COMMIT -->|15 Write profile + provenance| PG

  %% ========== Optional RAG ==========
  OBJ --> CHUNK[Optional: Chunk docs\nUnstructured]
  CHUNK --> EMB[Optional: Embeddings\nsentence-transformers]
  EMB --> PG
  PG --> QA[Optional: Q&A + insights\nRAG over docs + snapshot]
  QA --> FE
