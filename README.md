<div align="center">

# Vishal Sanam

### Backend & AI Engineer

I build scalable backend systems and AI-powered services with Python (FastAPI) and Node.js (Express).

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vishal-sanam-3a95933a7)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:vsanam783@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/backendwithvishal)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/9qfX7QHapM)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/dev.vishall)

![Available for Hire](https://img.shields.io/badge/Available_For_Hire-22C55E?style=flat-square)
![Response Time](https://img.shields.io/badge/Response_Time-24hrs-00D9FF?style=flat-square)
![Location](https://img.shields.io/badge/Location-Thane,_Maharashtra,_India-7C6AFF?style=flat-square)

</div>

## About Me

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

## Featured Projects

### Multi-AI-Agent Travel Platform

A production-ready multi-agent AI travel orchestration platform.

- 20+ REST endpoints across 15+ domain modules, with SSE streaming of live workflow events.
- LangGraph workflow with a supervisor and dynamic DAG planner, parallel specialist agents, critic validation and human-in-the-loop approval.
- 3 MCP tool servers (FastMCP): OpenWeather, Tavily and AviationStack.
- About 3x faster (150 ms to 50 ms) by running agents in parallel with `asyncio.gather`.
- Per-service circuit breakers, an LLM fallback chain (Groq, OpenRouter, HuggingFace) and PostgreSQL checkpointing.

**Tech:** Python, FastAPI, LangGraph, PostgreSQL, Redis, MCP, Docker

### Global-Fit Ultra

A real-time financial data aggregation and AI analysis platform.

- 50+ REST endpoints integrating 6 external APIs, fetched in parallel with `Promise.allSettled` so one failure does not break the response.
- Agentic Hybrid RAG over SEC 10-K/10-Q filings: Qdrant, BM25, Reciprocal Rank Fusion and Cohere reranking, with citation validation and token streaming over Socket.IO.
- Multi-tenant Redis semantic cache with sub-30 ms repeat retrieval and over 80% fewer external API calls.
- Dual-token JWT with refresh-token reuse detection, TOTP MFA and account lockout. AI jobs run through a RabbitMQ queue.

**Tech:** Node.js, Express, MongoDB, Redis, Qdrant, RabbitMQ, Docker

## Tech Stack

**Languages & Backend**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=flat-square&logo=socket.io&logoColor=white)

**Databases**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white)
![Mongoose](https://img.shields.io/badge/Mongoose-880000?style=flat-square&logo=mongoose&logoColor=white)

**AI & Integrations**

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-FF6600?style=flat-square)
![OpenRouter](https://img.shields.io/badge/OpenRouter-6467F2?style=flat-square)

**DevOps & Tools**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

## Currently Learning

- **Kubernetes:** container orchestration at scale
- **GraphQL:** flexible API design
- **System Design:** large-scale distributed systems
- **Agentic AI:** production LLM pipelines

## Let's Connect

I'm open to full-time roles, internships and freelance projects. The quickest way to reach me is by [email](mailto:vsanam783@gmail.com) or [LinkedIn](https://www.linkedin.com/in/vishal-sanam-3a95933a7).
