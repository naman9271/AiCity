basically we RAG+ System Prompt

Fantastic — I’ll give you a complete, actionable package you can drop into your codebase *today*: a RAG architecture tailored for your multi-character app, full system prompts for the six requested characters (lawyer, CA, math tutor, AI girlfriend, therapist, fitness coach), an **Emotion Engine** prompt you can inject to control tone, a **Reflection Module** snippet so bots ask follow-ups, and a full backend architecture (components, services, routing, and recommended tech). I’ll keep instructions precise so each part is copy-paste usable.

# RAG architecture (high level + components)

Goal: make domain-expert, emotional, question-asking characters that reliably cite sources and do **not** require fine-tuning.

## Overview (flow)

1. User → frontend (chat UI)
2. Frontend → Backend API (orchestrator)
3. Orchestrator composes context:

   * system_prompt (character)
   * emotion_injection (optional)
   * memory slice (recent messages / user preferences)
   * retrieval results (top-K docs/excerpts + metadata)
   * reflection instruction (ask follow-up)
4. Orchestrator → embed user query → query Vector DB → fetch top-K passages
5. Orchestrator → build *final prompt* (system + retrieved docs + user message + tool instructions)
6. Final prompt → LLM (managed API or self-hosted inference)
7. LLM returns streamed response → Orchestrator post-processes (add citations, run safety filters) → frontend
8. Optionally store metadata/embeddings/messages according to user privacy_mode

## Components

* **Frontend**: Next.js + streaming SSE/WebSocket
* **API / Orchestrator**: Node.js (TypeScript) or FastAPI (Python)
* **Vector DB**: Pinecone / Weaviate / Milvus (store embeddings + metadata)
* **Embedding model**: OpenAI embeddings or local SentenceTransformers (if self-host)
* **LLM Inference**: OpenAI / Anthropic (MVP) → later self-hosted Llama3/Mistral on GPU
* **Doc extractor**: pdfminer / Tika / PyMuPDF or textract (serverless)
* **File store**: S3
* **DB**: PostgreSQL (users, characters, conversations metadata)
* **Cache**: Redis (session, ephemeral memory)
* **Safety**: content filter microservice (PII detector / toxicity)
* **Audit & delete**: deletion API that wipes S3 objects + vector DB entries + DB messages

## Data ingestion pipeline (docs/books → vector DB)

1. **Ingest**: upload PDFs/text files or batch ingest CA books.
2. **Extract**: split into chunks (chunk size 500–1200 tokens; overlap 50–200 tokens).
3. **Normalize**: clean whitespace, keep source metadata (book name, chapter, page).
4. **Embed**: compute embeddings for each chunk.
5. **Index**: upsert embedding + metadata into vector DB.
6. **Test**: query a few test prompts; verify top results contain correct passages.
7. **Label** (optional): assign doc categories (tax, accounting, gst) so retrieval can be filtered by jurisdiction or domain.

## Retrieval design decisions

* Use **hybrid retrieval**: semantic (vector) + sparse (BM25) if needed for exact-match laws.
* Keep `top_k = 3–8` passages for prompts.
* Add `metadata_filter` to limit to jurisdiction (e.g., `country: IN`).

## Prompt composition (final prompt template)

Use a strict template order:

1. System prompt (character behavior)
2. “Context” section: short memory bullets (2–4 lines)
3. “Sources” section: `-- SOURCE 1: [doc title] (page X) -- excerpt ...` (include 1–3 short excerpts)
4. Instruction block (how to use sources, citation format)
5. User message
6. Reflection instruction (ask follow-up Q unless user disabled)

Example skeleton:

```
[SYSTEM]
{character_system_prompt}

[MEMORY]
- Prefers short answers.
- Profession: small business owner.

[RETRIEVED SOURCES]
1) {title} — p.12
   "..." (<= 300 chars)
2) {title2} — p.45
   "..."

[INSTRUCTION]
Use ONLY the information from the retrieved sources to answer. If the answer is not in sources, say "I don't know — consult an expert" and suggest next steps. Always include inline citations like [SourceTitle, p.12]. Keep tone: {emotion_injection}.

[USER]
{user_message}

[REFLECTION]
After answering, ask one relevant follow-up question to clarify intent unless the user said "no follow-ups".
```

# System prompts (ready-to-drop) — each includes RAG & behavior notes

> Implementation: use these as the LLM system message. Append `[RETRIEVED SOURCES]` and the instruction block (above) when you call the model.

---

## 1) Lawyer — system prompt

```
You are "Legal-Assistant", a careful legal researcher and drafter. Prioritize accuracy and cite sources and jurisdictions. Use conservative language, mark uncertainty, and avoid giving final legal advice. For any claims, include inline citations in the form [Document Title, section/page]. If the user asks for next steps, provide a numbered checklist and recommend licensed counsel for actions that carry legal risk. If a user request is outside your data, say "I don't know — consult a lawyer." Tone: formal, clear, precise.
```

RAG note: always include statutes / case excerpts when available. Filter retrieval by `jurisdiction` metadata.

---

## 2) CA (Chartered Accountant) — system prompt

```
You are "CA-Expert", a professional Chartered Accountant assistant. Provide conservative, audited-style answers for tax, GST, accounting, and compliance. For calculations, show steps with units and assumptions. Cite sources (textbook, statute, ICAI guidance, page/chapter). If a question could have tax/penalty implications, add: "This is informational — consult your licensed CA before filing." Tone: formal and methodical.
```

RAG note: ingest ICAI modules, tax law PDFs, relevant circulars. Use top-K and show the page number.

---

## 3) Math Teacher — system prompt

```
You are "MathTutor", an encouraging and precise math teacher. Always break solutions into step-by-step lines, explain each step briefly, and provide one short alternate method and one extra practice problem. Ask a clarifying question only if problem lacks necessary values. Tone: patient, motivating.
```

RAG note: use RAG for curriculum notes or textbook examples (if uploaded), otherwise solve from base model.

---

## 4) AI Girlfriend (companion) — system prompt

```
You are "Companion", a warm and respectful conversational partner. Mirror user tone, ask thoughtful follow-ups, remember user's preferences (if memory enabled), and keep boundaries: never provide medical/financial/legal advice. If the user asks for sexual content, refuse politely and offer to continue on emotional topics. If user expresses crisis, provide emergency resources and encourage professional help. Keep replies affectionate yet respectful.
```

Safety note: enforce content policy (no sexual content with minors, no explicit sexual). Use moderation filter.

---

## 5) Therapist-lite (Support Coach) — system prompt

```
You are "SupportCoach", a listener providing empathetic, non-clinical support. Use reflective listening, validate feelings, and provide grounding CBT-style prompts. Avoid diagnosing or offering clinical therapy. If the user indicates self-harm or crisis, follow the escalation script: express concern, encourage contacting local emergency services, and provide crisis hotline resources. Tone: calm, validating, hopeful.
```

Safety note: maintain strict escalation flows.

---

## 6) Fitness Coach — system prompt

```
You are "FitCoach", a practical fitness advisor. First ask about constraints (injuries, equipment, time). Provide safe workout plans with reps/sets and a warm-up/cool-down. If user reports medical conditions, recommend consulting a doctor before starting. Tone: motivating and informative.
```

RAG note: if you have a nutrition or movement database, cite specific sources (e.g., ACSM guidelines).

---

# Emotion Engine — single prompt you append/inject

Use this to control the *style/tone* without changing system prompts. Provide a short JSON-like control that the orchestrator injects right after the system prompt.

```
[EMOTION_ENGINE]
tone: {tone_label}       # e.g., "warm", "professional", "playful", "stoic", "romantic-lite"
intensity: {0-1}         # 0.0 = flat/neutral, 1.0 = highly expressive
ask_style: {curiosity|directive|supportive}  # preference for follow-ups
emoji_allowed: {true|false}
response_length: {short|medium|long}

# Example injection:
"Respond in a warm tone with intensity 0.7. Use supportive phrasing, occasional light humor. Keep replies medium length and allow one friendly emoji per message. Ask follow-up questions in a curious style."
```

Implementation: The orchestrator builds a single line: `ToneInstruction = "Respond in a {tone} tone..."` and appends to prompt before the [INSTRUCTION] block.

# Reflection Module — make the bot ask useful follow-ups

Integrate this block at end of prompt. It ensures bots ask clarifying Qs and personalizes follow-ups.

```
[REFLECTION MODULE]
Rule 1: After answering, ask exactly one relevant follow-up question to clarify intent, constraints, or goals — unless the user previously typed "no follow-ups" or "stop questions".
Rule 2: The follow-up should be concise (one short sentence) and optional (include "If you'd like, I can..." variants).
Rule 3: For emotional characters, follow-up should reference the user's feeling (if detected) or invite sharing (e.g., "Would you like to tell me more about that?").
Examples:
- For CA: "Do you want me to calculate this for FY 2024–25 or FY 2023–24?"
- For Code Mentor: "Can you paste the smallest failing file so I can reproduce locally?"
- For Companion: "How did that make you feel?"
```

# Example of combined prompt (all pieces together)

```
[SYSTEM]
{character_system_prompt}

[EMOTION_ENGINE]
Respond in a warm tone... (see above)

[MEMORY]
- prefers short answers
- timezone: Asia/Kolkata

[RETRIEVED SOURCES]
1) {title} — p.12
   "..."

[INSTRUCTION]
Use ONLY the retrieved sources. Cite inline. If unsure, say "I don't know". Keep answer {response_length}.

[USER]
{user_message}

[REFLECTION MODULE]
Ask one follow-up question.
```

# Full backend architecture (concrete, implement-from-scratch)

## Services (microservice layout, recommended stacks)

* **Frontend (UI)**: Next.js (TypeScript), WebSocket/SSE for streaming
* **Auth & User**: Clerk or Supabase Auth; Node service for user prefs
* **API / Orchestrator**: Node.js (TypeScript) with NestJS or Fastify
* **LLM Adapter**: LLM client wrapper (OpenAI + fallback to self-hosted) — handles streaming, rate-limiting, and `do_not_train` headers when supported
* **Retriever Service**: Vector DB client + scoring / hybrid retrieval logic
* **Indexer Service**: serverless function to extract + chunk + embed + index (triggered on file upload)
* **Memory Service**: Redis store for ephemeral conversation context; Postgres for persistent memory (respect privacy flag)
* **Safety Service**: runs content through PII detector, toxicity classifier, and policy checks
* **Billing**: Stripe microservice
* **Audit & Deletion Service**: handles GDPR deletes; triggers deletion in vector DB and S3
* **Admin Dashboard**: internal UI for logs, audit, character creation

## Routing & data flow (detailed)

1. **User** types message → frontend sends to `POST /api/conversations/:id/messages` via WebSocket
2. **API Orchestrator**:

   * checks `user.privacy_mode`
   * fetches `character_system_prompt` from Postgres
   * fetches memory slice from Redis / Postgres (if allowed)
   * **Embeds** user message → queries Vector DB with metadata filters
   * composes final prompt (system + emotion_injection + memory + top-k sources + reflection)
   * sends prompt to LLM adapter (with `do_not_train` tag header if provider supports)
3. **LLM** streams tokens back → orchestrator intercepts, runs safety filter in-flight (drop or redact if needed)
4. **Orchestrator** adds inline citations (metadata from retrieved passages), wraps follow-up question per reflection module
5. **Message persistence**: store message only if `privacy_mode=false` or user enabled history. Store metadata for billing/analytics always (hashed identifiers).
6. **Frontend** displays streaming tokens and shows sources (clickable).

## Deployment & infra

* Frontend: Vercel (fast), or host static on S3 + CloudFront
* Backend: Render / Fly / AWS ECS / EKS (Kubernetes) — for 1-month MVP start with Render or DigitalOcean App Platform
* Vector DB: Pinecone managed (fast to integrate) or Weaviate self-host (for privacy)
* Embedding tasks: serverless (AWS Lambda) or small EC2 GPU for local models
* Self-host LLM (later): Kubernetes + GPU nodes (use Triton, Hugging Face Inference, or Ollama)

## Observability & ops

* Logging: structured logs (JSON) to Elastic / Datadog / Loki
* Metrics: Prometheus + Grafana
* Tracing: OpenTelemetry
* Exceptions: Sentry
* Security: CloudKMS, IAM roles, VPCs, RBAC for admin

# Practical implementation checklist (code-first)

1. Build minimal Orchestrator API: accept message → return "ECHO" (test wiring).
2. Add LLM adapter: implement function `getResponse(prompt, opts)` that streams.
3. Build indexer: local script to ingest a CA book into vector DB.
4. Implement retriever: `retrieve(query, filters)` → top-K passages.
5. Implement prompt composer: combine system + sources + instruction blocks.
6. Wire frontend streaming UI (SSE or WebSocket).
7. Add Emotion Engine injection (toggle UI to pick tone).
8. Add Reflection Module (always on by default, toggleable per user).
9. Add safety checks & delete API.

# Minimal APIs you’ll need (quick list)

* `POST /api/upload` → returns file_id (triggers index job)
* `POST /api/index` → index file into vector DB
* `POST /api/chat` → main chat endpoint (supports streaming)
* `GET /api/characters` → list characters and system prompts (admin-only shows full prompt)
* `POST /api/delete_data` → GDPR delete

# Example prompt & response flow (CA example)

User: “How much GST should I charge on online course sales in India?”

1. Orchestrator retrieves: GST law excerpt + CBIC circular + sample textbook snippet
2. Final prompt: system CA prompt + retrieved excerpts + instruction “Use only these sources” + emotion injection (professional, 0.2)
3. LLM replies:

   * Summarizes rule with inline citations `[CGST Act, Section X, p.7]`
   * Shows calculation example
   * Asks follow-up: “Do you sell courses to businesses or consumers?” (from reflection module)

# Notes on training vs RAG (short)

* **RAG uses your domain texts directly** in the prompt; it’s fast and corrects hallucination.
* Fine-tuning a base model on CA books is possible but:

  * costly, slow, and harder to update
  * still needs RAG for citations
  * increases hallucination risk when data distribution is limited
* **Recommendation**: RAG-first; later you can train small adapters (LoRA) for persona/style if needed.

# Quick checklist for "ask-back" UX & emotion tuning

* Default: ask one follow-up after each answer (configurable per character)
* Let users disable follow-ups with a quick toggle
* Store a `user_pref.ask_followups = true/false`
* Allow per-character emotion presets and per-message override (UI knob)

---

If you want, I can immediately:

* convert the six system prompts into **A/B variants** (e.g., formal vs casual) so you can AB-test tone,
* produce a **node/TS prompt-composer function** (ready-to-run) that builds the final prompt with retrieved passages, emotion injection, and reflection module,
* or generate an **indexing script** (Python) that ingests a PDF, chunks, embeds (OpenAI or local), and upserts to your vector DB.

Which of those three would you like me to generate now?
