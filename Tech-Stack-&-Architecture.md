# Tech Stack & Architecture

## 1. Overview

This document defines the **technical stack and system architecture** for the MVP of the Business Feasibility App.

The goal is to ensure:
- Consistent development  
- Scalable structure  
- Secure user data handling  
- Clear separation of frontend, backend, AI, and database  

This architecture is optimized for:
> Small initial user base (≤50 users), low cost, fast iteration, startup scalability

---

# 2. Platform Decision

### Platform: **Web Application**
The MVP will be built as a modern web application.

**Reasons:**
- Fastest to build and iterate  
- Accessible on all devices  
- Easy deployment  
- No app store friction  
- Ideal for early testing and validation  

### Responsiveness
The app will be:
> Desktop-first but fully mobile responsive

Users must be able to run feasibility reports from both phone and laptop.

---

# 3. Frontend Stack

### Framework
**React.js with TypeScript**

**Why:**
- Professional production-grade stack  
- Strong ecosystem  
- Scalable for startup growth  
- Flexible frontend architecture  
- Clean component-based structure  

### Language
**TypeScript**

**Why:**
- Type safety  
- Fewer runtime bugs  
- Scales well as project grows  
- Industry standard for serious applications  

### UI Framework
**Tailwind CSS + Shadcn/UI**

**Why:**
- Modern startup-grade UI  
- Clean and professional look  
- Fast styling and customization  
- Excellent for dashboards and reports  
- Matches high-end SaaS design standards  

### UI Goal
> Modern, minimal, “investment-grade” interface  
Inspired by Stripe, Notion, Linear, modern SaaS tools.

---

# 4. Backend Architecture

### Backend Language: **Python**

Python will handle:
- AI orchestration  
- Cost calculations  
- Feasibility scoring  
- Report generation logic  
- API endpoints for frontend  

### Backend Framework: **FastAPI**

**Why:**
- High performance  
- Async support  
- Clean API structure  
- Perfect for AI-powered apps  
- Easy integration with React frontend  

---

# 5. Database & Authentication

### Database: **Supabase (PostgreSQL)**

Used for:
- User accounts  
- Authentication  
- Saved reports  
- Business inputs  
- Generated feasibility reports  

**Why Supabase:**
- Built-in secure authentication  
- Encrypted password storage  
- Scalable Postgres database  
- Easy integration with React  
- Low cost for MVP  

### Authentication (MVP)
- Email + password login  
- Secure Supabase authentication  
- Users can save and revisit reports  

**Security Rule:**
> Passwords will never be stored manually.  
> Supabase authentication will handle all user credential security.

---

# 6. AI & Report Generation Logic

AI will be used for:
- Interpreting business ideas  
- Generating insights  
- Competitor summaries  
- Risk analysis  
- Structured feasibility reports  

### Output Format
AI must return:
> Structured JSON outputs

This ensures:
- Consistent UI rendering  
- Reliable calculations  
- Predictable report structure  

### Financial Calculation Rule
Financial calculations will **not rely purely on AI**.

Instead:
- Backend calculates all numbers (costs, profit, margins)
- AI explains and interprets those numbers

This mirrors:
> How investment banks evaluate IPOs (math first, narrative second)

---

# 7. Cost Calculation Engine

All financial logic will live in the backend (Python).

Includes:
- Startup cost estimates  
- Monthly operating costs  
- Pricing and margin estimates  
- Break-even analysis  
- Feasibility scoring model  

AI responsibilities:
- Interpret  
- Explain  
- Provide insights  

Backend responsibilities:
- Perform deterministic calculations  
- Ensure consistent outputs  

---

# 8. Hosting & Deployment

### Frontend Hosting
**Vercel**
- Fast deployment  
- Free tier sufficient for MVP  
- Easy GitHub integration  
- Ideal for React frontend  

### Backend Hosting (Python)
Recommended options:
- Render  
- Railway  
- Fly.io  

These provide:
- Low-cost hosting  
- Easy deployment  
- Scalability later  

### Database & Auth Hosting
**Supabase Cloud**
- Secure authentication  
- Encrypted user data  
- Managed PostgreSQL  
- Reliable and scalable  

---

# 9. Environments

For MVP:
> Single production environment only (simple setup)

Later:
- Development environment
- Production environment
- Staging (optional)

---

# 10. Budget Constraints

API usage budget: **Low**

Therefore:
- Efficient AI prompts  
- Structured outputs only  
- Avoid unnecessary AI calls  
- Cache results when possible  

---

# 11. Expected Initial Scale

Expected users: ~50 (friends/testing)

Architecture designed to scale to:
> 1,000+ users without needing rebuild

---

# 12. Final Stack Summary (MVP)

**Frontend:**  
React.js + TypeScript + Tailwind + Shadcn/UI  

**Backend:**  
Python + FastAPI  

**Database/Auth:**  
Supabase (Postgres + Auth)  

**AI:**  
OpenAI API (That's a maybe, still undecided)  

**Hosting:**  
Vercel (frontend)  
Render/Railway (backend)  
Supabase (database/auth)  

