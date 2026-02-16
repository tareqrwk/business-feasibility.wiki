# MVP Documentation

## 1. Overview

### 1.1 Purpose
This document defines the **Minimum Viable Product (MVP)** for the Business Feasibility App.

The MVP will allow users to input a business idea and receive a structured feasibility report that evaluates cost, competition, and profitability.

This document ensures:
- Clear scope for first release
- No feature creep
- Realistic build timeline
- Foundation for future expansion

---

## 2. MVP Goal

### 2.1 Primary Goal
Allow a user to:
> Enter a business idea → receive a basic feasibility report with cost + market insights.

### Success Criteria
The MVP is successful if the software generates a clear feasibility report for the user when prompted with a business idea. The software should estimate the costs and profitability that comes with starting and maintaining the business idea, along with a guide/sample timeline/tutorial for starting the business.

In short, the MVP is successful if:
- Users can input a business idea easily
- The system generates a clear feasibility report
- Costs and profitability estimates are understandable
- The app demonstrates real value for early users

### 2.2 Feasibility Report
Feasibility report should include the following:

* Startup cost estimation including needed equipment/assets/capital etc
* Competitor analysis
* Monthly operating costs
* Legal/Regulation analysis based on location
* Location analysis 
* Inventory analysis
* Skill based analysis (the type of labour required to get the job done and the correct people for the job)
* Profitability estimation 
* Break-even estimate 
* Expenses analysis (COGS) 
* Feasibility Score (A summary of the analysis above and the score)

---

## 3. Target Users (MVP)

- Aspiring entrepreneurs
- Students exploring business ideas
- Side-hustle founders
- Early-stage startup builders

---

## 4. Core MVP Features

### 4.1 Idea Input
Users must be able to:
- Enter a business idea in text form
- Example: *“A small coffee shop near a university”*

Optional structured inputs:
- Location
- Budget range
- Online vs physical business
- Team size (solo vs team)

---

### 4.2 Follow-Up Questions
System should dynamically ask:
- Location of business
- Target customer
- Budget/startup capital
- Business type (online, retail, service, etc.)
- Pricing assumptions (if known)

Purpose:
Collect enough info for accurate feasibility estimates, comparisons with similar businesses and assessing brand

---

### 4.3 Feasibility Report (Core Output)

Each user receives a structured report including:

#### A. Startup Cost Estimate
- Equipment
- Setup costs
- Initial inventory
- Licenses/permits
- Estimated total startup range

#### B. Monthly Operating Costs
- Rent (if physical)
- Labour
- Software/tools
- Utilities
- Misc overhead

#### C. Basic Competitor Analysis
- General competitor types
- Market saturation level
- Differentiation suggestions

#### D. Pricing + Profitability
- Estimated price range
- Estimated monthly revenue
- Break-even estimate
- Profitability potential

#### E. Feasibility Score
Simple rating (example):
- 🟢 Strong opportunity
- 🟡 Moderate risk
- 🔴 High risk

Includes short explanation.

---

## 5. Report Delivery Format

MVP Output:
- On-screen dashboard/report page

Optional (if time permits):
- Downloadable PDF report

Not required for MVP:
- Shareable links
- Investor export tools

---

## 6. Technical Scope (MVP)

### Platform
Web application (desktop-first, mobile responsive)

### Authentication
MVP decision:
- [ ] No login required
- [ ] Basic login (optional)

### Database
Needed if:
- Saving reports
- User accounts added

Not needed if:
- Reports generated temporarily only

### AI Usage
AI will:
- Interpret business idea
- Generate insights
- Assist with cost estimates
- Produce structured report text

Deterministic logic will handle:
- Cost calculations
- Profit formulas
- Feasibility scoring framework

---

## 7. Non-MVP Features (Future Versions)

These are **NOT included in MVP**:

### Advanced Data
- Real-time supplier pricing APIs
- Live market data integrations
- Automated competitor scraping

### Advanced Reports
- Investor-ready PDF exports
- Downloadable pitch decks
- Deep financial modeling

### Platform Features
- User accounts/dashboard
- Saved reports history
- Multi-business tracking
- Collaboration/team features

### Analytics
- Market trend dashboards
- AI strategy recommendations
- Growth projections

---

## 8. Constraints & Assumptions

### Constraints
- Cost estimates will be ranges (not exact)
- Competitor analysis will be general in MVP
- Data will rely on assumptions + AI reasoning

### Assumptions
- Users understand estimates are approximate
- App provides guidance, not financial guarantees
- MVP focuses on speed and clarity over precision

---

## 9. MVP Completion Criteria

The MVP is complete when:

- [ ] User can input business idea
- [ ] System asks follow-up questions
- [ ] Feasibility report generates successfully
- [ ] Costs + profitability displayed clearly
- [ ] Feasibility score included
- [ ] UI is clean and understandable
- [ ] Ready for early user testing

---

## 10. Next Phase After MVP

After MVP launch:
- Collect user feedback
- Improve cost accuracy
- Add competitor data sources
- Add accounts + saved reports
- Improve AI reasoning + scoring

---
