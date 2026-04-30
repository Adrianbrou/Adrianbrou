# Salomon Adrian Brou

👋 Hi, I'm Adrian.

Backend-leaning full-stack engineer. I own production systems end-to-end (schema, data layer, API, infra, deploy) and ship the frontend on top. The engineering weight sits on the backend, data, and infrastructure side; the UI I build to make the system usable.

<p align="center">
  <a href="https://boot.dev/u/overcookedbath96">
    <img src="https://api.boot.dev/v1/users/public/078abe3b-90b3-41ab-a3fc-e9d6518a1746/thumbnail" alt="Boot.dev Profile" />
  </a>
</p>

**Currently shipping**
- **[TrainerOS](https://aftrainer.app)** (v2.0.0): full-stack PWA for personal trainers, gym owners, and self-tracking gym-goers. **77 users in production across all 5 role tiers**: 3 admins, 9 trainers, 23 self-tracking solo users, 41 clients invited via portal. Stripe LIVE mode, $7.99 to $149/mo plans. I own it end-to-end: schema, RLS, auth flows, billing, real-time, push, edge functions, gamification engine, AI Coach, deployment.
- **Streak Performance** (Juice Labz LLC, contract since Dec 2025): migrating a golf fitness web app to a cross-platform mobile app in **Go + React Native (Expo)**, working directly with the founder on architecture and feature scope.
- **Anytime Fitness**: Software Engineer & Data Analyst since 2022.

---

## Selected Engineering Work

### TrainerOS (aftrainer.app)
Solo-built production system. Pieces I'm proud of:
- **Multi-tenant RLS**: 5 role tiers serving real users in production (3 admins, 9 trainers, 23 solo, 41 clients = 77 total). Postgres row-level security on every table. SECURITY DEFINER RPCs to dodge PostgREST's 1000-row cap on cross-tenant aggregations.
- **Stripe LIVE billing**: checkout, customer portal, webhook-driven subscription state, gym-tier billing that flows access to N trainers under one owner, account-creation-after-payment flow.
- **Gamification engine**: XP, 9 leveling tiers, 33 badges across 6 rarities, daily quests, ascension/prestige multipliers, shared XP (trainers earn 20% of their clients' XP automatically via SECURITY DEFINER RPC).
- **AI Coach (Claude API)**: 7 AI actions through Supabase Edge Functions: workout suggestions, coaching tips, PR predictions, nutrition plans, weekly recaps, food macro estimation. Prompt caching, global cache table to avoid re-prompting, per-key cooldown to prevent retry loops.
- **Web Push from scratch (VAPID, RFC 8291)**: VAPID JWT in Deno edge function, AES-128-GCM payload encryption, generated `endpoint` column to make PostgREST upserts work on JSON paths.
- **PWA performance**: Real-user RES 90 (mobile P75). Sentry deferred via `requestIdleCallback`, manual chunk splitting, SW precache scoped to landing critical path, lazy routes for every authed page.
- **77+ SQL migrations** owning the entire schema evolution.

### SaaS Gym CRM Backend (AWS)
Multi-tenant CRM with **35+ REST endpoints**, JWT auth, role-based access control, Redis caching, **52 passing tests** (unit + integration). Containerized with Docker, deployed to **AWS ECS Fargate with RDS**. Full CI/CD via GitHub Actions, secrets in AWS Secrets Manager.

`FastAPI` · `PostgreSQL` · `Redis` · `Docker` · `AWS (ECS Fargate, RDS, ECR, S3, VPC, IAM, Secrets Manager)` · `GitHub Actions` · `pytest`

### Anytime Fitness: BI / Analytics Layer
Power BI semantic model processing **1,500+ member records**, 15+ KPIs (churn, MRR, LTV, engagement) used daily by management. **Random Forest churn-prediction model (82% accuracy)** flagging at-risk members 30 days early; insights drove retention programs that improved outcomes by **30%**. Automated monthly reporting that replaced 20+ hours of manual work.

`Power BI` · `DAX` · `pandas` · `scikit-learn` · `PostgreSQL`

### [Jarvis: AI Coding Agent](https://github.com/Adrianbrou/AI-AGENT)
Autonomous CLI agent that loops through file reads, writes, and code execution until a task is complete. Multi-provider (Gemini + OpenAI), five sandboxed tool functions, Strategy Pattern, path validation to prevent directory traversal.

`Python` · `Gemini API` · `OpenAI API` · `Strategy Pattern`

### FuelCast: Predictive Gas Price Mobile App
Predicts gas price trends and recommends the best time + station to fill up using real-time Google Places data. PostGIS proximity search and a statistical price-trend forecasting engine. CI/CD to Railway via GitHub Actions.

`FastAPI` · `React Native` · `PostgreSQL` · `PostGIS` · `Google Places API`

### Eshopp: E-Commerce BI Dashboard
Power BI semantic model unifying sales, demographics, geography, and web-session data. DAX measures and time intelligence calculations for executive KPI reporting.

`Power BI` · `DAX`

---

## Stack

| Area | Tools |
| --- | --- |
| **Languages** | Python (primary), Go, JavaScript / TypeScript, SQL, Bash, **C** (memory management focus, in progress) |
| **Backend** | FastAPI, Flask, REST APIs, JWT / RBAC Auth, Redis, WebSockets, Microservices, Supabase (Postgres + RLS + Auth + Realtime + Edge Functions / Deno) |
| **Frontend / Mobile** | React 19, Vite, Tailwind CSS, TanStack Query, React Native (Expo), Capacitor, PWA + Workbox |
| **Databases** | PostgreSQL, PostGIS, Row-Level Security, SQLAlchemy, Alembic, CTEs, window functions, query optimization, security-definer RPCs |
| **Cloud / DevOps** | **AWS** (ECS Fargate, RDS, EC2, S3, VPC, IAM, Secrets Manager, ECR), Docker, GitHub Actions CI/CD, Vercel, Cloudflare DNS + Email Routing, Linux |
| **Payments / Push** | Stripe LIVE (checkout, webhooks, customer portal), Web Push API (VAPID, RFC 8291) |
| **AI** | Claude API (with prompt caching), Gemini API, OpenAI API |
| **Observability** | Sentry (browser tracing + replay), structured logging |
| **Data & BI / ML** | Power BI (DAX, Power Query, semantic models), pandas, NumPy, scikit-learn (Random Forest), ETL, predictive modeling |
| **Practices** | Test-Driven Development (pytest), Agile, Code Review, Technical Documentation |

---

## Education

**Master's in Software Engineering**, Groupe École Supérieure de Commerce, Côte d'Ivoire (2020)

**Bachelor's in Software Engineering**, École Supérieure de Commerce, Côte d'Ivoire (2017)

**Associate in Arts (In Progress)**, Central Piedmont Community College, Charlotte, NC (Expected 2026)

**Backend Developer Career Path**, [Boot.dev](https://boot.dev) (Python completed, Go track in progress)

## Certifications

Microsoft Power BI Data Analyst · Oracle SQL Developer · Python Developer · Backend Developer Path Python · AWS Infrastructure & Cloud Computing · Linux Command Line · Git, GitHub & GitLab · Boot.dev (Go track in progress)

## Going Deeper Now

**C and memory management**: manual allocation, pointers, stack vs heap, undefined behavior. The goal is to reason about what's actually happening at the metal layer instead of abstracting over it. In parallel, deepening Go through production work at Streak Performance.

## Languages

English (Professional) · French (Native)

## Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/adrianbrou)
[![Boot.dev](https://img.shields.io/badge/Boot.dev-Profile-7C3AED?style=flat)](https://boot.dev/u/overcookedbath96)

adrian690@hotmail.fr · adrianbrou.com · Troutman, NC
