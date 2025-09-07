# Autonomous SAC with LLM

A Retrieval-Augmented Generation (RAG) chatbot that answers frequently asked questions (FAQ) about an randomic application.  
It uses **MongoDB Atlas Vector Search** + **OpenAI embeddings** + **LLM completions** with a **Streamlit UI**.


## Project Goals
- Provide instant answers to users’ most common questions (self-service FAQ).
- Reduce load on human support agents.
- Ensure answers are grounded in curated FAQ data (no hallucinations).
- Support **Portuguese (PT)** and **English (EN)** automatically.
- Offer safe fallback → escalate to human support when confidence is low.

## Architecture

1. **MongoDB Atlas**
   - Collection: `faq_entries`
   - Fields: `question`, `answer`, `category`, `locale`, `tags`, `embedding`
   - Vector Search index: `faq_vector_idx`

2. **Embedding**
   - Model: `text-embedding-3-small` (1536 dims)
   - Stored in MongoDB under `embedding` field.

3. **Retriever**
   - `$vectorSearch` query in MongoDB Atlas.
   - Filters by `locale` / `category` if provided.

4. **LLM Answer Generator**
   - Model: `gpt-4o-mini` (fast & affordable).
   - Prompt:  
     - Answers **only from retrieved context**.  
     - Cites FAQ IDs.  
     - Refuses if unsure.

5. **Frontend**
   - Streamlit app:
     - User text input.
     - Displays answer + sources.
     - Shows escalation option if confidence is low.

## Roadmap

**MVP**

* MongoDB collection with FAQs
* Vector Search index
* Embeddings populated
* LLM answers with context
* Streamlit UI

## References

* [MongoDB Atlas Vector Search Docs](https://www.mongodb.com/docs/atlas/atlas-vector-search/)
* [OpenAI Embeddings Guide](https://platform.openai.com/docs/guides/embeddings)
* [Streamlit Docs](https://docs.streamlit.io)



--- 
---

# Development Planning

**Objective:** Ship a self-service FAQ/SAC bot that answers common questions about application with high precision, grounded in your knowledge base stored in **MongoDB Atlas** (Vector Search), with a simple UI for pilots and an API for app integration.

**In scope (MVP → V1):**

* Curated FAQ dataset (PT/EN).
* RAG retrieval on MongoDB Atlas Vector Search.
* LLM answering constrained to retrieved context.
* Streamlit pilot UI, then lightweight web widget.
* Human-in-the-loop escalation (open ticket + email/slack).
* Observability, evaluation suite, basic cost controls.

**Out of scope (for now):**

* Full help-centre migration, multilingual translation memory, advanced analytics, and CRM integration (post-V1).

## Success Metrics (minimum bar)

* **Answer accuracy (grounded):** ≥ 90% on curated eval set.
* **Hallucination rate:** ≤ 2% (answers without supporting FAQ).
* **Deflection rate:** ≥ 35% of support queries resolved without human.
* **First response time:** < 2s P50, < 5s P95.
* **CSAT (thumbs-up):** ≥ 80% on pilot.

## Assumptions & Constraints

* MongoDB Atlas available; Vector Search index allowed.
* Embedding model: OpenAI `text-embedding-3-small` (1536 dims).
* LLM: `gpt-4o-mini` (cost/speed balance).
* Languages: PT-BR and EN (auto detect; answer in user’s language).
* Legal guardrail: “informational, not legal advice.”

## Roles & RACI (lean team)

* **Product Owner (PO):** defines FAQs, acceptance (R/A).
* **Tech Lead (TL):** architecture, integration, security (R/A).
* **ML/RAG Engineer:** retrieval, prompts, evals (R).
* **Backend Engineer:** API, escalation flows (R).
* **Frontend Engineer:** pilot UI & web widget (R).
* **QA:** test plan & regression (R).
* **DevOps:** environments, CI, secrets, cost monitors (R).

## Milestones & Timeline (6 weeks)

**M0 – Inception (2–3 days)**

* Finalise scope, metrics, risks, and non-goals.
* Pick models, region, and budgets.
* Create project board (Kanban) + issue templates.

**M1 – Knowledge Base & Data Ops (Week 1)**

* Content audit: collect top 60–120 FAQs (PT/EN).
* Define schema & tagging (category, locale, product area).
* Data quality checklist (short answers, deep links, last updated).
* Acceptance: ≥ 80 FAQs curated; PO sign-off.

**M2 – Retrieval & Guardrails (Week 2)**

* Atlas Vector Search index (dimensions per embedding).
* Relevance tuning: k, filters (locale/category), similarity cut-off.
* Guardrails: “answer only from context”, refusal template, disclaimer.
* Acceptance: top-20 queries return relevant FAQs ≥ 90%@top-3.

**M3 – LLM Answering & Evaluation Harness (Week 3)**

* System/user prompting templates (PT/EN).
* Build **eval set** (50–80 real questions) with gold answers.
* Auto-eval: exactness, grounding, hallucination flags, latency.
* Gate in CI: fail build if grounding < 95% or hallucinations > 2%.
* Acceptance: pass gates on main.

**M4 – Pilot UI & Escalation (Week 4)**

* Pilot UI (Streamlit) for internal testers.
* Escalation flow: create a ticket (DB collection) + email/slack notify.
* Feedback widget (thumbs up/down + comment).
* Acceptance: internal UAT sign-off; telemetry flowing.

**M5 – Integration & Observability (Week 5)**

* Read-only REST endpoint `/support/faq/ask` (JWT pass-through).
* Lightweight web widget (embed script) for staging app.
* Logging: question, language, retrieved IDs, similarity, latency, outcome, thumbs.
* Dashboards (usage, accuracy, deflection, costs).
* Acceptance: staging demo; security review passed.

**M6 – Launch Readiness & Go-Live (Week 6)**

* Load/perf test (target P95 < 5s).
* Runbook + on-call + rollback plan.
* Legal copy & privacy notice reviewed.
* Training for support team (triage SOPs).
* Acceptance: Go/No-Go checklist green.

## Workstreams & Deliverables

### Knowledge & Content Ops

* **Deliverables:** `faq_entries` population (PT/EN), style guide (tone, length, links), update SOP, ownership matrix.
* **Acceptance:** every entry has `question`, `answer` (< 140 words), `category`, `locale`, `tags`, `updated_at`.

### Retrieval & Data Layer

* **Deliverables:** Vector index `faq_vector_idx`, retrieval params (k, filters), confidence policy (similarity threshold + LLM self-check).
* **Acceptance:** top-N relevance ≥ target; index dimension matches embedding model.

### LLM Prompting & Policies

* **Deliverables:** PT/EN system prompts; refusal templates; disclaimer; escalation copy; safety tests (legal advice, PII).
* **Acceptance:** zero unsafe answers on red-team prompts; all answers cite source IDs.

### Evaluation & QA

* **Deliverables:** Eval set, nightly eval job, report with trends; regression gate in CI.
* **Acceptance:** meets success metrics for two consecutive runs.

### Frontend & Integration

* **Deliverables:** Pilot UI (internal), embeddable widget (staging), REST API.
* **Acceptance:** widget loads in app; answers in user language; escalation creates ticket.

### Observability & Ops

* **Deliverables:** Structured logs, dashboards, rate limits, token/cost monitors, runbook, secrets management.
* **Acceptance:** dashboards show last 7/30 days; alarms for error rate, cost spikes.

## Acceptance Criteria (per feature)

* **Answering:** If ≥1 retrieved doc with similarity ≥ threshold, answer strictly from those docs; otherwise refuse + escalate option.
* **Citations:** Response footer lists IDs of used FAQs.
* **Language:** Detect input language; respond in the same language.
* **Escalation:** Creates a ticket with full context (question, retrieved IDs, answer attempt).
* **Telemetry:** Every request logs required fields (see §10).
* **Performance:** P95 latency < 5s on staging under 20 RPS burst.

## Test Plan (what QA will verify)

* **Functional:** PT and EN flows; filters by category; citations present; refusal when low confidence.
* **RAG quality:** Relevance\@3 ≥ 90% on seed queries; groundedness ≥ 95%.
* **Safety:** Red-team prompts (legal advice, PII) → refusal + escalation.
* **Resilience:** Index missing, rate-limit from LLM, network errors → graceful fallback + logging.
* **Accessibility:** Keyboard nav, readable contrast, aria labels (for widget).
* **Load:** 10–20 RPS sustained for 10 minutes, no error spikes.

## Security, Privacy, Compliance

* **PII:** Do not store raw user PII in logs; redact emails/phones in telemetry.
* **Legal guardrail:** Always display “informational, not legal advice.”
* **Secrets:** Store API keys in secrets manager; never commit to repo.
* **Data retention:** 90 days for chat logs by default; configurable.
* **Access control:** Admin endpoints gated by role; least-privilege on DB.

## Telemetry (log fields)

* `timestamp`, `user_id` (hashed), `locale`, `question`, `retrieved_ids`, `similarity_top1`, `latency_ms`, `llm_model`, `decision` (answered/refused/escalated), `feedback` (up/down), `cost_estimate`.

## Cost & Performance Management

* Choose small but capable models by default; cap tokens per turn.
* Cache embeddings for repeated questions.
* Daily cost report (OpenAI + Atlas) with alert thresholds.
* Batch re-embedding only for changed/new entries.

## Risks & Mitigations

* **Low content quality → poor answers.** Mitigate with content style guide + weekly curation.
* **Model drift/cost spikes.** Pin versions; alerts; fallback model.
* **Index mismatch (dims).** CI check comparing model dim vs index config.
* **Legal liability.** Prominent disclaimer; safe responses; escalation path.

## Go/No-Go Checklist (Week 6)

* [ ] Metrics at/above targets (accuracy, grounding, deflection).
* [ ] Load/perf targets hit on staging.
* [ ] Security review passed; secrets rotated.
* [ ] Dashboards green; alerts configured.
* [ ] Support team trained; runbook approved.
* [ ] Rollback plan tested.

## Post-Launch (30/60/90 days)

**30d:** Expand FAQs from support tickets; tune thresholds; publish dashboard to stakeholders.
**60d:** Embed widget to all logged-in pages; add CRM/Jira integration; start multilingual beyond PT/EN if needed.
**90d:** Help-centre ingestion (Markdown/HTML), analytics on deflection & CSAT, A/B prompt variants.

## Backlog (Epics → Examples of Stories)

* **Content Ops:** curate Billing, Account, Product, Legal topics; PT/EN parity; review workflow.
* **RAG Infra:** synonym expansion; category boosts; locale-first routing.
* **LLM & Safety:** refusal library; tone guard; answer length control.
* **UI/UX:** floating widget; “was this helpful?” micro-interactions; accessibility.
* **Ops:** nightly eval; alerts; cost guardrails; runbook automation.
* **Integrations:** ticketing/CRM; notification channel; admin dashboard.