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
  role       : "Full-Stack AI Engineer",
  location   : "Pakistan (Open to Relocate / Remote)",
  company    : "Aqar-port · Jordan (Remote)",
  experience : "4+ years",
  focus      : ["AI Agents & RAG", "Backend Architecture", "Multi-Tenant SaaS"],
  currently  : "Engineering production LLM systems, RAG pipelines & scalable backends",
};
```

---

## ⚙️ Tech Stack

**AI & LLM**
```
LangGraph · LangChain · RAG Architectures · Qdrant Vector DB
Hybrid Search (Dense + Sparse/RRF) · Tool Calling · Human-in-the-Loop
OpenRouter · OpenAI · Anthropic · Prompt Engineering
```

**Backend**
```
Python (FastAPI) · Node.js (NestJS) · Express · TypeScript · REST APIs
PostgreSQL · PgBouncer · Redis · BullMQ · ARQ · WebSockets / Socket.IO
SSE Streaming · Webhooks · Prisma ORM · SQLAlchemy · Zod
```

**Frontend**
```
React · Next.js · TypeScript · TanStack Query · Tailwind CSS · Shadcn UI · Zustand
```

**DevOps & Observability**
```
Docker · Docker Compose · Nginx · AWS EC2 · Prometheus · Grafana
Locust · GitHub Actions (CI/CD) · Swagger/OpenAPI · Git
```

---

## 🚀 Featured Projects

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
