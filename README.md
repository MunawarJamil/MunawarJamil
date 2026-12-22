```
███╗   ███╗██╗   ██╗███╗   ██╗ █████╗ ██╗    ██╗ █████╗ ██████╗
████╗ ████║██║   ██║████╗  ██║██╔══██╗██║    ██║██╔══██╗██╔══██╗
██╔████╔██║██║   ██║██╔██╗ ██║███████║██║ █╗ ██║███████║██████╔╝
██║╚██╔╝██║██║   ██║██║╚██╗██║██╔══██║██║███╗██║██╔══██║██╔══██╗
██║ ╚═╝ ██║╚██████╔╝██║ ╚████║██║  ██║╚███╔███╔╝██║  ██║██║  ██║
╚═╝     ╚═╝ ╚═════╝ ╚═╝  ╚═══╝╚═╝  ╚═╝ ╚══╝╚══╝ ╚═╝  ╚═╝╚═╝  ╚═╝
```


<div align="center">

**`Full-Stack AI Engineer · Backend Systems & LLMs`**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/munawar-jamil)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](https://mail.google.com/mail/?view=cm&to=munawar.minhas777@gmail.com)
</div>

---

```js
const munawar = {
 role       : "Full-Stack & AI Engineer",
  location   : "Pakistan (Open to Remote / Relocation)",
  company    : "Aqar-port · Jordan (Remote)",
  experience : "3+ years",
  stack      : ["Python", "FastAPI", "PostgreSQL", "Node.js", "TypeScript","React"],
  focus      : ["AI Agents & RAG", "Backend Architecture", "Multi-Tenant SaaS"],
  currently  : "Building production LLM systems, RAG pipelines & scalable backends",
};
```

---

## ⚙️ Tech Stack

**AI & LLM**
```
LangGraph · LangChain · MCP (Model Context Protocol) · AI Agents · Tool Calling
Hybrid RAG (Dense + BM25/RRF) · Qdrant · pgvector · Human-in-the-Loop
LLM Evaluation (DeepEval) · LLM Guardrails · OpenAI · Gemini · OpenRouter
```

**Backend**
```
Python (FastAPI) · Node.js · TypeScript · REST APIs
PostgreSQL · Redis · SQLAlchemy · Prisma · Pydantic · Zod
ARQ · BullMQ · WebSockets (Socket.IO) · SSE Streaming · Webhooks
```

**Frontend**
```
React · Next.js · TypeScript · TanStack Query · Zustand
Tailwind CSS · shadcn/ui
```

**DevOps, Testing & Observability**
```
Docker · GitHub Actions (CI/CD) · AWS EC2 · DigitalOcean · Cloudflare Workers
Nginx · Caddy · PgBouncer · Prometheus · Grafana
Pytest · Vitest · Locust · OpenAPI/Swagger · Git
```
---

## 🚀 Featured Projects


### [`ServLytics`](https://github.com/MunawarJamil/servlytics) — AI Restaurant Operations & BI Platform
> Multi-location restaurant intelligence platform with POS analytics, anomaly detection, and an AI assistant for owners. **[Live Demo →](https://servlytics.dine-ops.workers.dev)**

```
✦ 5 bounded LangGraph workflows + MCP server with read-only tools & approval-gated actions
✦ Hybrid RAG (Qdrant dense + BM25/RRF) with strict per-restaurant data isolation
✦ Central LLM gateway: PII redaction, prompt-injection defense, atomic Redis token/cost budgets
✦ Deterministic KPI & anomaly engine — AI explains the numbers, never calculates them
✦ DeepEval suite (RAG, tool calling, OWASP LLM safety) with CI-gated automated deployment
```
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-FF6F00?style=flat-square&logo=python&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square)
![Qdrant](https://img.shields.io/badge/Qdrant-DC2626?style=flat-square&logo=qdrant&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

---

### [`PropChat`](https://github.com/MunawarJamil/realestate_ai) — Multi-Tenant Real Estate AI Platform
> Production-grade conversational AI platform for real estate agencies with grounded RAG, real-time broker handoff, and an embeddable website widget.

```
✦ Multi-tenant data isolation (PostgreSQL + Qdrant) with cryptographic keys & domain whitelisting
✦ Grounded RAG & LangGraph tool-calling agent (property search, mortgage calculation, viewings)
✦ Real-time broker takeover (HITL) via Socket.IO & Redis Pub/Sub with auto-return to AI
✦ High-concurrency SSE streaming with decoupled DB sessions (<5ms checkout) & ARQ lead scoring
✦ Containerized 3-replica FastAPI cluster behind Nginx with PgBouncer connection pooling
```
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-FF6F00?style=flat-square&logo=python&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC2626?style=flat-square&logo=qdrant&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

---

### [`model-gateway-api`](https://github.com/MunawarJamil/model-gateway-api) — AI API Gateway & Developer Console
> Production-ready AI gateway built with NestJS sitting between clients and multiple LLM providers (Gemini, Groq) with auto-fallback and React 19 console.

```
✦ 3 completion modes — sync · SSE streaming (AbortController) · async queue (BullMQ)
✦ Redis sliding-window rate limiting per API key and monthly token quota metering
✦ Dynamic prompt template manager with variable detection & HMAC-signed webhooks with DLQ
✦ React 19 & TanStack Query developer console with user-scoped storage & multi-tenant isolation
✦ Containerized multi-stage Docker deployment on AWS EC2 with Nginx & Let's Encrypt SSL
```
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

---

### [`social-pro`](https://github.com/MunawarJamil) — AI-Powered SaaS Platform
> Multi-user SaaS enabling teams to generate, design, and schedule social media content using a custom-trained AI model.

```
✦ Multi-tenant architecture with RBAC and JWT authentication
✦ End-to-end PostgreSQL schema design and RESTful APIs
✦ Redis caching for query optimization · Dockerized on AWS EC2
```
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![AWS](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square&logo=amazonaws&logoColor=white)

---

## 🔥 Streak

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com?user=MunawarJamil&theme=tokyonight&hide_border=true)](https://git.io/streak-stats)

</div>

---

<div align="center">

```
Currently open to Full-Stack AI Engineer & Backend roles · Remote or Relocate
```

[![LinkedIn](https://img.shields.io/badge/Let's_Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/munawar-jamil)

</div>
