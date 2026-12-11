# MarketPulse — Project Presentation & Interview Deck

> **Format:** 10-Minute Structured Presentation + Live Demo + Q&A  
> **Project:** MarketPulse (B2B Sales & Marketing Intelligence Platform)  
> **Stack:** MERN (MongoDB, Express.js, React, Node.js) + Tailwind CSS + Socket.IO + Recharts

---

## Pre-Presentation Checklist

- [ ] Backend server running (`server/`) and connected to MongoDB.
- [ ] Frontend running (`client/`) and verified on `http://localhost:5173`.
- [ ] Valid login credentials ready (e.g., Admin / Sales Manager account).
- [ ] Sample data seeded (Companies, Contacts, Leads, Campaigns, Visitor Events, Tasks).
- [ ] Postman / API collection or `git` repository open as backup.

---

## 10-Minute Presentation Flow

| Step | Section | Time | Focus |
| :--- | :--- | :--- | :--- |
| 1 | Introduction | 30s | Business purpose & one-line overview |
| 2 | Problem Statement | 45s | Why B2B teams struggle without unified intelligence |
| 3 | Target Users & Roles | 30s | Admin, Sales Manager, Sales Rep, Marketing Manager |
| 4 | Major Features (8 Modules) | 1m | Core modules & business value |
| 5 | Technology Stack | 45s | MERN + Tailwind + Socket.IO + Recharts |
| 6 | System Architecture | 1m | React → Express/Middleware → MongoDB flow |
| 7 | AI Usage (Dev vs. Product) | 1m | Honest breakdown of AI-assisted dev vs. rule-based scoring |
| 8 | Live Demonstration | 2.5m | End-to-end workflow walkthrough |
| 9 | Testing & Challenges | 1m | API/build verification & real technical challenges |
| 10 | Future Scope & Conclusion | 1m | Realistic next steps & closing |

---

## Step 1: Introduction (30 sec)

**Talking Points:**
> *"Good morning. Today I am presenting **MarketPulse**, a B2B sales and marketing intelligence platform inspired by platforms like Demandbase. Its objective is to help B2B businesses—specifically Jewellery ERP teams—centralize account information, track website engagement, score buying intent, and manage sales pipelines more effectively."*

---

## Step 2: Problem Statement (45 sec)

**The Problem:**
- B2B sales teams manage hundreds of potential accounts, contacts, and leads across disconnected spreadsheets and tools.
- Sales reps struggle to identify **which accounts are actively researching** and deserve immediate follow-up.
- Marketing campaigns and website visitor activity are often siloed from the CRM pipeline.

**Our Solution:**
> *"We built MarketPulse to unify company and contact management, track real-time website visitor signals, compute rule-based buying-intent scores, and surface actionable follow-ups in one command center."*

---

## Step 3: Target Users & Role-Based Access (30 sec)

| Role | Responsibilities in MarketPulse |
| :--- | :--- |
| **Admin** | Full platform access, user & team management, system-wide analytics. |
| **Sales Manager** | Team oversight, all accounts/leads, pipeline analytics, intent recalculation. |
| **Sales Rep** | Manage assigned accounts, contacts, leads, and follow-up tasks. |
| **Marketing Manager** | Manage campaigns, audience segments, and website visitor intelligence. |

*Permissions are enforced on both the backend (JWT + role middleware) and frontend (`RoleRoute` & conditional UI actions).*

---

## Step 4: Major Features — The 8 Core Modules (1 min)

1. **Authentication & RBAC:** JWT login/registration, bcrypt password hashing, profile & team management.
2. **Company & Account Management:** Full CRUD, industry/type filtering, search, sorting, pagination, and bulk selection.
3. **Contacts & Leads CRM:** Stakeholder directory, lead tracking, Table & Kanban pipeline views, and Recharts funnel.
4. **Website Visitor Intelligence:** Embedded tracking SDK on the JewelsERP demo site, capturing page views, pricing visits, and form submissions.
5. **Buying Intent Analytics:** Rule-based 0–100 intent scoring (`Low`, `Medium`, `High`) based on visitor engagement signals.
6. **Campaign Management:** Campaign creation, target audience segments, and performance tracking.
7. **Executive Analytics Dashboard:** Unified KPIs, lead generation trends, and pipeline stage breakdowns.
8. **Tasks & Notifications:** Task management, overdue tracking, and real-time Socket.IO notifications.

---

## Step 5: Technology Stack (45 sec)

- **Frontend:** React 18, Vite, Tailwind CSS, React Router v7, Axios, Lucide Icons, Recharts.
- **Backend:** Node.js, Express.js, RESTful APIs.
- **Database:** MongoDB with Mongoose ODM (schemas, references, aggregations).
- **Auth & Security:** JWT (JSON Web Tokens), bcryptjs, role-based middleware.
- **Real-Time:** Socket.IO for live notifications and intelligence updates.

*Why MERN?* Single language (JavaScript) across frontend and backend, flexible document modeling for varied B2B account/event data, and fast iteration.

---

## Step 6: System Architecture & Request Flow (1 min)

```text
React Frontend (Axios + JWT)
        │
        ▼
Express.js Router ──► Auth & Role Middleware ──► Controller (Business Logic)
                                                        │
                                                        ▼
                                                MongoDB (Mongoose)
```

**Example Trace — Creating a New Lead:**
1. User submits the lead form in React (`LeadFormPage`).
2. Axios sends `POST /api/leads` with the `Authorization: Bearer <token>` header.
3. Express middleware verifies the JWT and checks user role permissions.
4. The lead controller validates the payload and saves the document via Mongoose to MongoDB.
5. The backend returns `201 Created` with the saved lead; React updates the UI and shows a toast notification.

---

## Step 7: AI Usage — Development vs. Product (1 min)

- **AI-Assisted Development:** Used AI tools for requirement breakdown, scaffolding UI components, debugging CSS/build issues, and accelerating boilerplate. Every generated file was reviewed, tested, and verified.
- **Inside the Product:** Buying-intent scoring in MarketPulse is **rule-based** (deterministic scoring from visitor actions like pricing page visits and demo requests), **not** an LLM/ML prediction.

---

## Step 8: Live Demonstration Script (2.5 min)

1. **Login (`/login`):** Sign in and explain JWT + role-based routing.
2. **Executive Dashboard (`/dashboard`):** Highlight top KPIs, Lead Generation Trend, and Pipeline by Stage.
3. **Companies (`/companies`):** Show search, filters, intent score indicators, and open a Company Detail page.
4. **Leads & Pipeline (`/leads`):** Toggle between **Table View** and **Kanban View** to show deal stages.
5. **Visitor Intelligence & Intent (`/intelligence`, `/intent`):** Show tracked visitor activity and high-intent account rankings.
6. **Tasks & Notifications (`/tasks`, Topbar Bell):** Show real-time notification badge and task tracking.

---

## Step 9: Testing & Technical Challenges (1 min)

**Testing & Verification:**
- Verified API endpoints (success, validation errors, unauthorized access) and MongoDB persistence.
- Verified production frontend builds with `npm run build` (`vite build`) after UI/UX updates.

**Key Challenge Example:**
- **Problem:** Maintaining consistent UI/UX and RBAC across 8 separate modules without duplicating logic.
- **Solution:** Built a centralized design system (`tailwind.config.js`, `index.css`) and reusable UI primitives (`MetricCard`, `PageHeader`, `DataTable`, `StatusBadge`, `IntentScoreIndicator`) shared across all modules.

---

## Step 10: Future Scope & Conclusion (1 min)

**Future Enhancements:**
- ML/LLM-based predictive lead scoring and AI-generated account summaries.
- External CRM/email integrations (HubSpot, Salesforce, SendGrid).
- Automated CSV/PDF scheduled executive reports.

**Closing Statement:**
> *"To conclude, MarketPulse demonstrates how a full-stack MERN application can unify B2B CRM workflows, real-time visitor tracking, and buying-intent analytics into an enterprise-ready platform. Thank you—I am happy to answer your questions."*
