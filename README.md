<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=200&section=header&text=Vishal%20Sanam&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Backend%20%26%20AI%20Engineer&descSize=20&descAlignY=58" alt="Vishal Sanam - Backend and AI Engineer" width="100%" />

<a href="https://github.com/backendwithvishal">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=7C6AFF&center=true&vCenter=true&width=700&lines=Backend+%26+AI+Engineer;FastAPI+%7C+Node.js+%7C+Express;Agentic+RAG+%7C+LangGraph+%7C+MCP;Scalable+microservices+that+handle+failure+gracefully" alt="Typing animation" />
</a>

<p>
I build scalable backend systems and AI-powered services with <b>Python (FastAPI)</b> and <b>Node.js (Express)</b>.
</p>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vishal-sanam-3a95933a7)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:vsanam783@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/backendwithvishal)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/9qfX7QHapM)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/dev.vishall)

![Available for Hire](https://img.shields.io/badge/Available_For_Hire-22C55E?style=flat-square)
![Response Time](https://img.shields.io/badge/Response_Time-24hrs-00D9FF?style=flat-square)
![Location](https://img.shields.io/badge/Location-Thane,_Maharashtra,_India-7C6AFF?style=flat-square)
![Profile Views](https://komarev.com/ghpvc/?username=backendwithvishal&label=Profile+Views&color=7C6AFF&style=flat-square)

</div>

---

## 👨‍💻 About Me

```typescript
const vishal = {
  role:      "Backend & AI Engineer",
  location:  "Thane, Maharashtra, India",
  education: "Bachelor of Computer Applications (BCA)",

  stack: {
    languages: ["Python", "JavaScript (ES6+)"],
    backend:   ["FastAPI", "Node.js", "Express.js", "REST APIs", "WebSockets (Socket.IO)"],
    databases: ["PostgreSQL", "MongoDB", "Redis", "Qdrant"],
    orm_odm:   ["Mongoose", "Prisma", "Alembic"],
    ai:        ["Agentic RAG", "LangChain", "LangGraph", "LangSmith", "MCP (FastMCP)", "OpenAI", "Groq", "OpenRouter"],
    messaging: ["RabbitMQ"],
    security:  ["JWT", "PASETO", "RBAC", "TOTP/MFA", "Rate Limiting"],
    devOps:    ["Docker", "GitHub Actions", "Prometheus"],
  },

  currentFocus: [
    "Scalable microservices architecture",
    "Agentic AI and LLM integration in backend systems",
    "Real-time applications with WebSockets and SSE",
    "Message queues and event-driven design",
  ],

  learning: ["Kubernetes", "GraphQL", "System Design"],
  openTo:   ["Full-time", "Internships", "Freelance"],
};
```

I design and build robust backend systems: REST APIs, real-time WebSocket services, Agentic RAG pipelines and fault-tolerant microservices. I care about performance, clean architecture and systems that handle failure gracefully, using circuit breakers, fallback chains and caching.

---

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🧳 Multi-AI-Agent Travel Platform

A production-ready multi-agent AI travel orchestration platform.

- 20+ REST endpoints across 15+ domain modules, with SSE streaming of live workflow events.
- LangGraph workflow with a supervisor and dynamic DAG planner, parallel specialist agents, critic validation and human-in-the-loop approval.
- 3 MCP tool servers (FastMCP): OpenWeather, Tavily and AviationStack.
- About 3x faster (150 ms to 50 ms) by running agents in parallel with `asyncio.gather`.
- Per-service circuit breakers, an LLM fallback chain (Groq, OpenRouter, HuggingFace) and PostgreSQL checkpointing.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-7C6AFF?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</td>
<td width="50%" valign="top">

### 📈 Global-Fit Ultra

A real-time financial data aggregation and AI analysis platform.

- 50+ REST endpoints integrating 6 external APIs, fetched in parallel with `Promise.allSettled` so one failure does not break the response.
- Agentic Hybrid RAG over SEC 10-K/10-Q filings: Qdrant, BM25, Reciprocal Rank Fusion and Cohere reranking, with citation validation and token streaming over Socket.IO.
- Multi-tenant Redis semantic cache with sub-30 ms repeat retrieval and over 80% fewer external API calls.
- Dual-token JWT with refresh-token reuse detection, TOTP MFA and account lockout. AI jobs run through a RabbitMQ queue.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</td>
</tr>
</table>

<div align="center">

[![View all repositories](https://img.shields.io/badge/View_All_Repositories-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/backendwithvishal?tab=repositories)

</div>

### 🧭 Architecture at a Glance

<details>
<summary><b>Multi-AI-Agent Travel Platform: workflow</b></summary>

```mermaid
flowchart LR
    U[Client] -->|REST| API[FastAPI]
    API --> SUP[Supervisor]
    SUP --> PLAN[Dynamic DAG Planner]
    PLAN --> A1[Specialist Agent]
    PLAN --> A2[Specialist Agent]
    PLAN --> A3[Specialist Agent]
    A1 & A2 & A3 --> CRIT[Critic Validation]
    CRIT --> HITL[Human-in-the-loop Approval]
    HITL --> OUT[Final Plan]
    A1 -.-> MCP[MCP Servers: OpenWeather, Tavily, AviationStack]
    A2 -.-> MCP
    A3 -.-> MCP
    API -. SSE live events .-> U
    SUP -. checkpoints .-> PG[(PostgreSQL)]
```

</details>

<details>
<summary><b>Global-Fit Ultra: request and RAG flow</b></summary>

```mermaid
flowchart LR
    C[Client] -->|REST / Socket.IO| EX[Express API]
    EX --> CACHE{Redis Semantic Cache}
    CACHE -->|hit| C
    CACHE -->|miss| Q[RabbitMQ Queue]
    Q --> W[AI Worker]
    W --> RET[Hybrid Retrieval]
    RET --> QD[(Qdrant)]
    RET --> BM[BM25]
    QD & BM --> RRF[Reciprocal Rank Fusion]
    RRF --> RR[Cohere Rerank]
    RR --> LLM[LLM Answer + Citation Validation]
    LLM -->|token stream| C
    EX --> EXT[6 External APIs via Promise.allSettled]
```

</details>

---

## 🛠️ Tech Stack

**Languages & Backend**

<p>
  <img src="https://skillicons.dev/icons?i=py,js,fastapi,nodejs,express&perline=10" alt="Languages and backend" />
  <img src="https://img.shields.io/badge/Socket.io-010101?style=flat-square&logo=socket.io&logoColor=white" alt="Socket.io" />
</p>

**Databases & ORM / ODM**

<p>
  <img src="https://skillicons.dev/icons?i=postgres,mongodb,redis,prisma&perline=10" alt="Databases" />
</p>

![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white)
![Mongoose](https://img.shields.io/badge/Mongoose-880000?style=flat-square&logo=mongoose&logoColor=white)
![Alembic](https://img.shields.io/badge/Alembic-6BA81E?style=flat-square)

**AI & Integrations**

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangSmith](https://img.shields.io/badge/LangSmith-1C3C3C?style=flat-square)
![MCP FastMCP](https://img.shields.io/badge/MCP_(FastMCP)-7C6AFF?style=flat-square)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-FF6600?style=flat-square)
![OpenRouter](https://img.shields.io/badge/OpenRouter-6467F2?style=flat-square)

**Messaging & Security**

![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![PASETO](https://img.shields.io/badge/PASETO-0A66C2?style=flat-square)
![RBAC](https://img.shields.io/badge/RBAC-22C55E?style=flat-square)
![TOTP/MFA](https://img.shields.io/badge/TOTP_/_MFA-EA4335?style=flat-square)
![Rate Limiting](https://img.shields.io/badge/Rate_Limiting-7C6AFF?style=flat-square)

**DevOps & Tools**

<p>
  <img src="https://skillicons.dev/icons?i=docker,githubactions,prometheus,git,linux,postman&perline=10" alt="DevOps and tools" />
</p>

---

## 📊 GitHub Stats

<div align="center">

<img height="180" src="https://github-readme-stats.vercel.app/api?username=backendwithvishal&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub stats" />
<img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=backendwithvishal&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" />

<img src="https://streak-stats.demolab.com/?user=backendwithvishal&theme=tokyonight&hide_border=true" alt="GitHub streak" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=backendwithvishal&theme=tokyo-night&hide_border=true&area=true" alt="Contribution activity graph" width="100%" />

</div>

---

## 🌱 Currently Learning

| | Topic | Focus |
|---|---|---|
| ☸️ | **Kubernetes** | Container orchestration at scale |
| 🔗 | **GraphQL** | Flexible API design |
| 🏗️ | **System Design** | Large-scale distributed systems |
| 🤖 | **Agentic AI** | Production LLM pipelines |

---

## 🤝 Let's Connect

I'm open to **full-time roles, internships and freelance projects**. The quickest way to reach me is by [email](mailto:vsanam783@gmail.com) or [LinkedIn](https://www.linkedin.com/in/vishal-sanam-3a95933a7).

<div align="center">

[![Email me](https://img.shields.io/badge/Email_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:vsanam783@gmail.com)
[![Connect on LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vishal-sanam-3a95933a7)
[![Join my Discord](https://img.shields.io/badge/Join_my_Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/9qfX7QHapM)

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=120&section=footer" alt="Footer" width="100%" />

</div>
