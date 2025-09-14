# adaptive-memory-engine
Adaptive Memory Engine: Forget, Merge, Edit | An open-source AI memory layer that self-cleans, resolves identities, and puts humans in control.

## 📜 Requirements Spec

### 1. Purpose

Provide a production-credible memory substrate for AI agents and chatbots that:

* **Forgets** irrelevant/old memories (decay & summarization).
* **Merges** related facts into coherent identities (update semantics).
* **Lets humans edit** memory directly (transparency + trust).

---

### 2. Core Features

1. **Forgetting / Decay**

   * Time-based half-life on memories.
   * Relevance scoring (frequency × recency).
   * Automatic summarization of decayed clusters into compressed facts.
   * Configurable rules: “keep forever,” “summarize,” or “expire.”

2. **Identity Resolution / Update Semantics**

   * Detects duplicate or conflicting identities (“Archit” vs. “Archit Singh”).
   * Canonical merge: preserves history while unifying references.
   * Schema-aware updates (if memory schema says `name` = identity field, enforce merge rules).
   * Conflict alerts if facts cannot be reconciled.

3. **Human-in-the-Loop Editing**

   * Memory dashboard (API + UI):

     * Approve/reject new memories.
     * Merge/split identities.
     * Lock certain facts from decay.
     * Manual CRUD (create, update, delete).
   * Real-time propagation: edits instantly affect agent responses.

---

### 3. Architecture

* **Backend:**

  * **Postgres** (base storage, versioned rows, identity keys).
  * **pgvector + BM25** (semantic + keyword retrieval).
  * **FastAPI** (memory CRUD API, agent hooks).

* **Memory Ops Layer:**

  * **Decay Service** (background job: score → summarize → prune).
  * **Identity Resolver** (entity linking via embeddings + rules).
  * **Editor API** (human CRUD endpoint, WebSocket for live sync).

* **Frontend (optional demo):**

  * React split-view: chat left, memory panel right.
  * Show fading/merging in real time for wow demo.

---

### 4. Interfaces

* **Insert Memory:**
  `POST /memories` → LLM-extracted facts (typed JSON).
* **Retrieve Memory:**
  `GET /memories?q=…` → hybrid BM25+vector search.
* **Edit Memory:**
  `PATCH /memories/:id` → user edits.
* **Decay Trigger:**
  cron or service worker compresses/summarizes.
* **Merge API:**
  `POST /memories/merge` → unify two IDs into one.

---

### 5. Non-Goals (v1)

* Multimodal memory (stick to text).
* Advanced reasoning (contradiction detection, anomaly finding).
* Enterprise governance (schemas, GDPR enforcement).

Focus on **demo-ready wow + useful substrate**.

---

### 6. Success Criteria

* Memory doesn’t infinitely bloat → pruning works.
* Identities stay coherent across sessions.
* Edits are transparent, instant, and reflected in agent answers.
* Demo shows *forgetting → merging → editing* in under 3 minutes.

---





# Adaptive Memory Engine — Design Spec

## 0) Objectives (non-fluffy)

* **Keep memory useful**: decay junk, compress old context.
* **Stay coherent**: resolve identities, merge facts, preserve history.
* **Be controllable**: human edits override the machine, instantly visible in responses.
* **Ship fast**: Postgres-first, hybrid retrieval (BM25 + vectors), small surface area.

---

## 1) High-Level Architecture

<img width="3840" height="3230" alt="Untitled diagram _ Mermaid Chart-2025-09-14-202234" src="https://github.com/user-attachments/assets/2be365d7-a989-47b9-ade8-5a2a7b580ef5" />

---

## 2) Data Model (Postgres)

### 2.1 Core tables

```sql
-- A “subject” can be a person, org, project, etc. (entity-level identity)
CREATE TABLE subjects (
  id              BIGSERIAL PRIMARY KEY,
  canonical_name  TEXT NOT NULL,              -- resolved label: "Archit Singh"
  kind            TEXT NOT NULL,              -- e.g., "person","org","topic"
  attributes      JSONB NOT NULL DEFAULT '{}',-- merged facts (current state)
  created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
  is_locked       BOOLEAN NOT NULL DEFAULT false -- prevents auto-edits/decay
);

-- Atomic “memory” facts, versioned & append-only
CREATE TABLE memories (
  id              BIGSERIAL PRIMARY KEY,
  subject_id      BIGINT REFERENCES subjects(id) ON DELETE CASCADE,
  schema_type     TEXT NOT NULL,              -- e.g., "identity","principle","signal"
  key             TEXT NOT NULL,              -- "location","weekend_area"
  value           TEXT NOT NULL,              -- "Bangalore","Koramangala"
  source          TEXT,                       -- "chat","event","import"
  confidence      REAL NOT NULL DEFAULT 0.8,
  recency_score   REAL NOT NULL DEFAULT 1.0,  -- updated by decay
  frequency       INTEGER NOT NULL DEFAULT 1, -- seen count
  summary_of      BIGINT REFERENCES memories(id), -- for compressed clusters
  embedding       VECTOR(1536),               -- pgvector (optional)
  metadata        JSONB NOT NULL DEFAULT '{}',
  created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
  is_deleted      BOOLEAN NOT NULL DEFAULT false
);

-- Merges & splits (auditability)
CREATE TABLE subject_events (
  id              BIGSERIAL PRIMARY KEY,
  event_type      TEXT NOT NULL,              -- "merge","split","lock","unlock","human_edit"
  payload         JSONB NOT NULL,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Proposed (pending) memories for human approval
CREATE TABLE memory_proposals (
  id              BIGSERIAL PRIMARY KEY,
  proposed_subject JSONB NOT NULL,            -- may suggest new or link to existing
  proposed_memories JSONB NOT NULL,           -- [{schema_type,key,value,...}]
  status          TEXT NOT NULL DEFAULT 'pending', -- "pending","approved","rejected","auto"
  rationale       TEXT,                       -- why LLM proposed this
  created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
  decided_at      TIMESTAMPTZ
);
```

### 2.2 Indexes (baseline)

```sql
CREATE INDEX idx_memories_subject ON memories(subject_id);
CREATE INDEX idx_memories_key ON memories(key);
CREATE INDEX idx_memories_recency ON memories(recency_score DESC, updated_at DESC);
-- For BM25: use pgroonga or RUM on (value, key) or use sidecar Tantivy/Meilisearch.
-- For pgvector:
CREATE INDEX idx_memories_embedding ON memories USING ivfflat (embedding vector_cosine_ops);
```

---

## 3) Retrieval: Hybrid (BM25 + Vector + Rules)

**Query pipeline**:

1. Parse query → extract candidate subject hints (names, aliases).
2. **BM25** top-K on `(value, key, metadata)` → fast lexical recall.
3. **Vector** re-rank (pgvector cosine) with query embedding → semantic match.
4. **Boost** results by `recency_score`, `frequency`, and subject proximity.
5. **Filter** by schema\_type if requested.

**Score formula (example)**:

```
final = 0.45 * bm25_norm
      + 0.35 * cosine_sim
      + 0.10 * log1p(frequency)
      + 0.10 * recency_score
```

---

## 4) Identity Resolution (Merge/Split)

**Goal:** unify “Archit”, “Archit Singh”, “A. Singh” → single subject.

**Heuristic (80/20)**

* **String similarity**: normalized Levenshtein/Jaro-Winkler on names.
* **Co-occurrence**: shared keys/values (email, phone, location).
* **Graph hint**: if two subjects keep appearing in same threads/sessions.
* **Embedding**: name embeddings cosine > threshold.

**Merge decision rule**:

* Compute match score `S` ∈ \[0,1].
* If `S ≥ T_auto` (e.g., 0.92) → auto-merge; log `subject_events`.
* If `T_review ≤ S < T_auto` → create `memory_proposals` (human approval).
* Else → no merge.

**Merge operation**:

* Choose **survivor subject** (higher confidence/frequency).
* Repoint `memories.subject_id` of the other to survivor.
* Consolidate `subjects.attributes` (prefer fresher/higher confidence; store conflicts in metadata).
* Insert `subject_events` = “merge”.

**Split**:

* Human picks a subset of memories → new subject; reassign; log event.

---

## 5) Forgetting & Decay

**Principles**

* Don’t delete blindly; **compress** first.
* Keep **frozen** facts (locked) intact.
* Age de-emphasizes retrieval unless repeatedly reinforced.

**Decay job (cron/worker)**

* For each subject:

  * Recompute `recency_score = exp(-λ * age_days)` (cap min at 0.1).
  * If low `recency_score` and low `frequency`, cluster by `(schema_type,key)` and **summarize**:

    * Summarizer LLM condenses N old memories into 1 summary memory:

      * `summary_of` points to a representative (or store cluster ids in metadata).
      * Set higher `confidence` for the summary; mark originals `is_deleted=true` or `archived=true`.
  * Prune **stale, low-confidence singletons** beyond retention window (if not locked).
* Maintain **budget** (e.g., target ≤ X memories per subject) → iterative compression.

**Human override**

* Mark fact as `is_locked=true` at subject-level or `metadata.pin=true` at memory-level → excluded from decay.

---

## 6) APIs (FastAPI)

### 6.1 Public endpoints (minimal)

* `POST /memories:ingest`

  * Body: `{subject_hint?, items: [{schema_type,key,value,confidence?,metadata?}] }`
  * Behavior: extract/embed, upsert subject (if hint), store memories (append-only), return ids.

* `GET /memories:search`

  * Query: `q, subject_id?, schema_type?, top_k?`
  * Returns: ranked memories with scores and dereferenced subject.

* `POST /subjects:merge`

  * Body: `{source_id, target_id, dry_run?}`
  * Returns: changeset preview (dry\_run) or applies merge + event.

* `POST /subjects:split`

  * Body: `{subject_id, memory_ids_for_new_subject: [...], new_canonical_name?}`

* `PATCH /memories/{id}`

  * Body: partial updates (value, confidence, metadata, is\_deleted, lock)

* `POST /proposals/approve | /proposals/reject`

  * Body: `{proposal_id, decisions: [{memory_id, action}]}`

* `POST /decay:run`

  * Trigger manual decay/summarization (admin-only).

### 6.2 Internal hooks

* `POST /hooks/chat-turn`

  * Upstream app registers each turn (text, entities) for auto-extraction → proposals.

---

## 7) LLM Components (thin, replaceable)

* **Extractor**: turn → candidate facts `{schema_type,key,value,confidence}`; simple prompt with few-shot examples; conservative defaults.
* **Summarizer**: compress N old facts → 1 concise memory; keep provenance in metadata.
* **Name normalizer**: canonicalize person/org names to improve identity match.

Design to be **pluggable**; run behind a simple adapter interface.

---

## 8) Consistency, Transactions, Concurrency

* Wrap **merge/split** in transactions; take a row-level lock on `subjects` to prevent race merges.
* Use **idempotency keys** for ingestion (dedupe retries).
* For search freshness: **read committed** is fine; eventual consistency acceptable for BM25 sidecar if used.

---

## 9) Observability

* **Metrics**:

  * `memories_total`, `memories_active`, `memories_summarized`, `memories_pruned`
  * `merge_auto_count`, `merge_review_count`, `split_count`
  * `retrieval_latency_ms_p50/p95`, `hit_rate@k`
* **Logs**:

  * Proposal rationales, decay actions, merge decisions with scores.
* **Traces**:

  * Ingest → extraction → store → retrieval (OpenTelemetry).

---

## 10) Security & Privacy (baseline)

* PII-aware keys (`email`, `phone`) flagged in `schema_type` or `metadata.pii=true`.
* Field-level **redaction** in logs and UI.
* Soft-delete by default; hard-delete endpoint for Right-to-Erasure.
* API keys/JWT; write endpoints rate-limited.

---

## 11) Testing & Evals

* **Unit**: merge heuristic, decay math, summarizer idempotence (same cluster → same summary).
* **Property tests**: merging preserves provenance; locked facts never decayed.
* **Retrieval evals**: synthetic corpus with labeled “should recall” vs “should ignore”; track `nDCG@k`, `MRR`.
* **Human-in-loop UX**: ensure edits reflect in retrieval within one request round.

---

## 12) Deployment

* **Single compose**: FastAPI, Postgres (with pgvector), optional BM25 sidecar (Meilisearch/Tantivy) or PG pgroonga/rum.
* **Workers**: Celery/Arq/RQ for `DEC`, `ER`, `SUM`.
* **Migrations**: Alembic.
* **Config**: `.env` for thresholds `T_auto`, `T_review`, decay `λ`, retention windows.

---

## 13) Roadmap (sane sequence)

**MVP (2–3 weeks)**

1. Ingest + Search (BM25-only) + basic UI memory panel.
2. Identity merge (manual + heuristic dry-run).
3. Decay v1: time-based recency + manual summarize trigger.
4. WebSocket live updates to agent.

**v0.2**

* pgvector hybrid ranking.
* Auto-summarize clusters; provenance chain.
* Proposal queue + approve/reject UI.

**v0.3**

* Auto-merge above `T_auto`; conflict surfacing.
* Lock/pin facts. Subject-level locks.

**v0.4**

* Evaluations dashboard, hit-rate goals, decay budgets.

---

## 14) “Definition of Done” (MVP)

* **Three-minute demo**:

  1. Messy inputs create fragmented identities.
  2. Hit **Merge** → single coherent subject; attributes updated.
  3. Run **Decay** → old facts compressed; retrieval prefers summaries.
  4. **Edit/Delete** one fact in UI → agent reply changes immediately.

* Docs: Quick Start, API examples, “how identity merge works,” “how decay works.”

---

## 15) Default Heuristic Constants (tune later)

* `T_auto = 0.92`, `T_review = 0.82`
* Decay half-life `t½ = 21 days` → `λ = ln(2)/21`
* Summary cluster size: min 5, max 20 by `(schema_type,key)`
* Retention window for low-confidence singletons: 45 days

---






# 0) Conventions

* Labels: `feat`, `infra`, `bug`, `perf`, `ops`, `ux`, `docs`, `test`
* All PRs: tests + docs + acceptance criteria ticked
* Branch naming: `feat/<area>-<short>` (e.g., `feat/api-ingest`)

---

# 1) Milestone M0 — Bootstrap (Day 0–1)

**Goal:** repo runs locally; CI is green.

1. **Repo Scaffold** (`infra`)

   * Tasks:

     * FastAPI skeleton (`/server`)
     * Alembic migrations
     * Docker Compose: Postgres (pgvector), app, Meilisearch (or pgroonga/rum)
     * Makefile/justfile: `make up`, `make db`, `make test`
   * DoD:

     * `make up` boots API + DB; healthcheck `GET /healthz` returns 200.

2. **CI/CD Setup** (`ops`)

   * Tasks:

     * GitHub Actions: lint (ruff), type (mypy), unit tests (pytest)
     * Pre-commit hooks (ruff, black, isort)
   * DoD:

     * PRs blocked unless CI passes.

---

# 2) Milestone M1 — Storage & Models (Day 2–3)

**Goal:** schema + migrations + minimal ORM/data layer.

3. **DB Schema v1** (`infra`)

   * Tasks:

     * Create tables: `subjects`, `memories`, `subject_events`, `memory_proposals`
     * Indexes: `memories(subject_id)`, `memories(key)`, `memories(embedding)`, full-text/BM25
   * DoD:

     * `alembic upgrade head` applies cleanly; rollback works.

4. **Data Access Layer** (`infra`)

   * Tasks:

     * Pydantic models for API I/O
     * Repositories (SQL): `SubjectsRepo`, `MemoriesRepo`, `ProposalsRepo`
     * Idempotency helper (ingest)
   * DoD:

     * Unit tests: CRUD passes; soft-delete flags honored.

---

# 3) Milestone M2 — Core APIs (Day 4–6)

**Goal:** ingest + search + basic edit endpoints.

5. **POST /memories\:ingest** (`feat`)

   * Body: `{subject_hint?, items:[{schema_type,key,value,confidence?,metadata?}] }`
   * Behavior: upsert subject (by hint), insert memories (append-only), embed if enabled
   * DoD:

     * 400 on invalid schema\_type/key
     * 201 returns inserted IDs
     * Tests: dedupe/idempotency safe

6. **GET /memories\:search** (`feat`)

   * Query: `q, subject_id?, schema_type?, top_k?`
   * Pipeline: BM25 first; vector rerank (toggleable); recency/frequency boosting
   * DoD:

     * Deterministic rankings on test corpus
     * Latency p95 < 120 ms locally (BM25-only)

7. **PATCH /memories/{id}** (`feat`)

   * Fields: `value, confidence, metadata, is_deleted`
   * Locks: if memory or subject locked, reject edit (409)
   * DoD:

     * Edits visible in subsequent search immediately

8. **POST /hooks/chat-turn** (`feat`)

   * Accepts raw turn text → queues extraction (stubbed)
   * DoD:

     * Stores turn + returns `proposal_id` placeholder

---

# 4) Milestone M3 — Identity Merge (Day 7–10)

**Goal:** manual merge now; auto-merge dry-run with scores.

9. **Entity Match Scorer** (`feat`)

   * Inputs: two subjects (+ recent memories)
   * Signals: name similarity, shared keys, embedding sim, co-occurrence
   * Output: score 0..1 and feature breakdown
   * DoD:

     * Unit tests with fixtures; stable results across runs

10. **POST /subjects\:merge** (`feat`)

* `dry_run?` to preview; real merge moves memories, consolidates attributes, logs `subject_events`
* Transaction + row-locks
* DoD:

  * Merge is atomic; provenance preserved; rollback safe

11. **POST /subjects\:split** (`feat`)

* Given `subject_id` and `memory_ids`, create new subject and reassign
* DoD:

  * Confirms new subject; original left consistent; events logged

12. **Auto-Merge Proposal Worker** (`feat`, `ops`)

* Batch job scans for likely duplicates → creates `memory_proposals` with rationale
* DoD:

  * Thresholds `T_auto`, `T_review` configurable; metrics exported

---

# 5) Milestone M4 — Decay & Summarization (Day 11–14)

**Goal:** decay math + summarize clusters + prune.

13. **Decay Scoring** (`feat`)

* `recency_score = exp(-λ * age_days)`; update daily
* Frequency bump on re-observation
* DoD:

  * Unit tests for λ, half-life; min cap honored

14. **Summarize Clusters** (`feat`)

* Cluster old low-score memories by `(schema_type, key)`; summarize N→1; link via `summary_of` or metadata.cluster\_ids
* Pluggable LLM adapter; stub summarizer in tests
* DoD:

  * Summary shorter than max len; includes provenance list; originals archived/soft-deleted

15. **Pruning Policy** (`feat`)

* Remove stale, low-confidence singletons beyond retention (unless locked)
* Budget target per subject (e.g., ≤ X memories) enforces extra summarization
* DoD:

  * Dry-run mode; metrics: summarized\_count, pruned\_count

16. **POST /decay\:run** (`ops`)

* Admin endpoint to trigger decay; returns actions summary
* DoD:

  * Idempotent; concurrent-safe

---

# 6) Milestone M5 — Human-in-the-Loop UI (Day 15–18)

**Goal:** split-pane demo UI; instant effect on agent replies.

17. **Memory Panel UI v1** (`ux`)

* React app: left chat stub, right memory table (search, filters)
* Actions: edit/delete, lock/pin, merge preview, split
* WebSocket for live updates
* DoD:

  * Edits reflect in search within 1 req; merge/split flows usable

18. **Proposals Inbox** (`ux`)

* List pending `memory_proposals`; approve/reject; bulk ops
* DoD:

  * Approval writes memories + possible subject changes; rejections logged

19. **Agent Demo Hook** (`feat`)

* Simple agent endpoint that calls `/memories:search` to condition replies
* DoD:

  * Editing memory visibly changes the next reply (screencast-ready)

---

# 7) Milestone M6 — Quality, Evals, and Hardening (Day 19–21)

**Goal:** make it credible: tests, metrics, docs.

20. **Retrieval Eval Harness** (`test`)

* Synthetic corpus: positives/negatives; metrics `nDCG@k, MRR`
* Regression gate in CI: fail if metric drops > epsilon
* DoD:

  * `make eval` prints report; stored artifacts per run

21. **Identity Merge Eval Set** (`test`)

* Pairs labeled: same/different; ROC curve, AUC, thresholds suggestion
* DoD:

  * Tune defaults for `T_auto`, `T_review`

22. **Observability** (`ops`)

* Metrics via Prometheus: counts, latencies, eval scores
* Structured logs for merges/decay decisions
* DoD:

  * Grafana dashboard json committed; key graphs render

23. **Docs & README** (`docs`)

* Quick Start, API reference, “How merge works,” “How decay works,” demo script
* Architecture diagram (Mermaid)
* DoD:

  * New user can run demo in <10 minutes

---

# 8) Stretch (post-MVP, optional)

* pgvector hybrid re-rank toggle + benchmarks (`perf`)
* pgroonga/rum vs Meilisearch comparison (`perf`)
* Right-to-erasure endpoint (`feat`, `security`)
* RBAC for admin vs editor (`security`)
* Backup/restore scripts (`ops`)

---

## Acceptance Criteria (Global)

* Three-minute demo path works end-to-end:

  1. Ingest messy facts for multiple “Archit” variants
  2. Auto-proposal surfaces likely merge
  3. Approve → one coherent subject
  4. Run decay → old facts summarized, retrieval prefers summary
  5. Edit/delete one fact → agent response changes instantly
* p95 search latency (BM25-only) < 120 ms locally; < 250 ms with vector rerank
* Eval gates pass in CI (retrieval + identity AUC)
* No destructive updates: all provenance kept or soft-deleted

---

## Risk Register (with mitigations)

* **Embedding drift / cost** → make vector rerank optional; default BM25 + boosts.
* **Bad merges** → thresholds + proposals inbox + split flow; store full audit trail.
* **Decay eating important facts** → lock/pin, retention windows, dry-run mode, metrics.
* **Schema churn** → Alembic migrations, versioned API; keep scope tight.

---

## Estimates (rough, parallelizable)

* M0–M2: 1 week
* M3–M4: 1 week
* M5–M6: 1 week
  Team of 2–3 can parallelize APIs, workers, and UI easily.

---

