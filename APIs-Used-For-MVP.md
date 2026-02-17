# LaunchLens API Documentation

LaunchLens is a **business analysis web app** that turns real-world web signals into structured insights (market, competitors, pricing, positioning, risks).  
For v1 (first release) we will integrate:

- **Web Search API** (fresh sources + citations)
- **LLM API** (reasoning + report generation)
- **DB + Auth API** (accounts, projects, persistence, access control)

After v1, we’ll add **Maps/Geocoding APIs** for location-aware analysis.

---

## 1) Web Search API

### Recommended: **Brave Search API**
**Why this is the best fit for LaunchLens (v1):**
- Strong “general web” coverage with a simple developer experience and predictable pricing. :contentReference[oaicite:0]{index=0}
- Provides monthly free credit (useful for MVP testing and early users). :contentReference[oaicite:1]{index=1}

**How LaunchLens will use it**
- **Query expansion:** Convert the user’s business question into search queries (industry terms, local competitors, “pricing”, “reviews”, “case study”, etc.).
- **Multi-pass retrieval:**  
  1) broad results → 2) targeted follow-up queries → 3) “source diversification” (avoid 10 results from one domain)
- **Citation-friendly capture:** Store result metadata (title, snippet, url, publish date if available) so every generated claim can be traced.

**What we store in DB**
- `search_runs` (query, locale, timestamp, user_id, project_id)
- `search_results` (url, title, snippet, rank, domain, retrieved_at)

**Notes**
- Add caching to reduce repeat searches for identical queries (cost + speed).
- Rate limit per user/project to prevent abuse.

### Fallback Option: **Bing Web Search (Azure)**
If Brave coverage is insufficient for a niche market, we can add Bing as a fallback provider.
- Azure Bing Search is widely used and offers multiple search plans and tiers. :contentReference[oaicite:2]{index=2}

---

## 2) LLM API

### Recommended: **OpenAI Responses API (GPT-5 / GPT-5.2)**
**Why this is the best fit for LaunchLens (v1):**
- Responses API is designed for “agent-like” apps and supports built-in tools (including web search and file search if we want a unified stack later). :contentReference[oaicite:3]{index=3}
- Clear pricing + model lineup for scaling from MVP to production. :contentReference[oaicite:4]{index=4}

**How LaunchLens will use it**
- **Core pipeline (Search → Synthesize → Structure):**
  1) Take user input (business idea, target customer, location, budget, constraints)
  2) Run web search and collect sources
  3) LLM produces structured outputs:
     - market overview
     - competitor set + comparison table
     - pricing patterns
     - SWOT + risks
     - go-to-market steps
     - confidence notes + citations

- **Strict structured output**
  - Every report section returns as JSON (or a schema-validated structure) so the UI can render cards, tables, and “evidence chips” cleanly.

- **Model choice**
  - Use **GPT-5.2** when we need deeper reasoning (full reports, long analysis). :contentReference[oaicite:5]{index=5}
  - Use **GPT-5 / GPT-5 mini** for fast UX steps (query suggestions, small rewrites, quick summaries). :contentReference[oaicite:6]{index=6}

**Optional (later): OpenAI web_search tool instead of a separate search API**
- If we want one vendor + simpler orchestration, the Responses API can enable web search via tools. :contentReference[oaicite:7]{index=7}  
(For v1, we’re keeping search separate as you planned.)

---

## 3) Database + Auth API

### Recommended: **Supabase (Postgres + Auth + RLS)**
**Why this is the best fit for LaunchLens (v1):**
- One platform for **Postgres**, **Auth**, **Row Level Security**, file storage, and serverless functions—great for a startup MVP.
- Clear product pricing and a generous starting point for new apps. :contentReference[oaicite:8]{index=8}
- Auth supports common flows like magic links + standard auth email templates. :contentReference[oaicite:9]{index=9}

**How LaunchLens will use it**
- **Auth**
  - Email/password + magic link
  - OAuth providers later (Google, GitHub) if needed
- **Security model**
  - **Row Level Security (RLS)** ensures users can only access their own data.
  - JWT-based sessions used by frontend and backend routes.

**Core DB entities**
- `users`
- `projects` (each analysis workspace)
- `inputs` (business idea drafts, questionnaire answers)
- `reports` (generated output + structured JSON + version history)
- `search_runs`, `search_results` (evidence + traceability)
- `billing` (plan, credits, usage counters)
- `audit_logs` (important user actions + admin debugging)

**Storage**
- Store generated exports (PDFs), charts, and user-uploaded docs (if you add “upload your notes / competitor list” later).

### Auth Alternative (if you want best-in-class auth UX): **Clerk**
If you ever want to offload auth complexity and get polished UI + enterprise options:
- Clerk pricing and plan details are straightforward. :contentReference[oaicite:10]{index=10}  
You can still keep **Supabase Postgres** as the DB and let Clerk handle auth.

---

## 4) Post-Launch APIs (After v1)

### Maps / Geocoding
You’d add this once location becomes a real differentiator (local competitors, foot-traffic proxies, neighborhood targeting, route-based service areas).

**Option A: Google Maps Platform (Geocoding + Places)**
- Official usage & billing guidance is well-documented. :contentReference[oaicite:11]{index=11}

**Option B: Mapbox**
- Flexible pay-as-you-go model with pricing tools and strong mapping customization. :contentReference[oaicite:12]{index=12}

---

## 5) How This All Connects (MVP Architecture)

**Frontend (Next.js / React)**
- Auth session handling (Supabase Auth)
- Analysis UI: inputs → run analysis → show report sections + citations
- “Evidence drawer” to inspect sources per claim

**Backend (API routes / server)**
- Orchestrates:
  1) validate auth + rate limits
  2) call Web Search API
  3) call LLM to synthesize structured report
  4) write outputs to DB
  5) return report id + streamed progress updates

---

## 6) Environment Variables (Suggested)

- `OPENAI_API_KEY`
- `BRAVE_SEARCH_API_KEY` (or `AZURE_BING_KEY` if using Bing)
- `SUPABASE_URL`
- `SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY` (server-only)
- `APP_BASE_URL`

---

## 7) MVP Quality Rules (Important for Trust)

- Always show **citations** for market claims, pricing numbers, and competitor info.
- Store the “evidence set” used for every report version (reproducibility).
- Make freshness visible (e.g., “Sources retrieved: Feb 16, 2026”).

---

### Summary of “Best APIs” for v1
- **Web Search:** Brave Search API :contentReference[oaicite:13]{index=13}  
- **LLM:** OpenAI Responses API (GPT-5 / GPT-5.2) :contentReference[oaicite:14]{index=14}  
- **DB + Auth:** Supabase (Postgres + Auth + RLS) :contentReference[oaicite:15]{index=15}
