# adaptive-memory-engine
Adaptive Memory Engine: Forget, Merge, Edit | An open-source AI memory layer that self-cleans, resolves identities, and puts humans in control.

Alright, let’s make this real and repo-ready. If you’re aiming to drop this on GitHub and point to it at PyCon / LinkedIn, here’s a crisp setup.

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

