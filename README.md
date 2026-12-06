<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=180&section=header&text=Vishal%20Sanam&fontSize=52&fontColor=fff&animation=twinkling&fontAlignY=36&desc=Backend%20%26%20AI%20Engineer%20%7C%20API%20Architect%20%7C%20Agentic%20RAG&descSize=18&descAlignY=58&descColor=a0a0c0" width="100%"/>
</div>

<div align="center">

[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&weight=600&size=22&duration=3000&pause=1000&color=00D9FF&center=true&vCenter=true&width=700&lines=Building+scalable+backend+systems+%F0%9F%9A%80;Designing+fault-tolerant+APIs+%F0%9F%8C%90;Building+Agentic+RAG+%26+multi-agent+AI+%F0%9F%A4%96;Event-driven+%26+real-time+architecture+%E2%9A%A1)](https://git.io/typing-svg)

</div>

<br/>

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vishal-sanam-3a95933a7)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:vsanam783@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/backendwithvishal)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/9qfX7QHapM)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/dev.vishall)

</div>

<div align="center">

![Available for Hire](https://img.shields.io/badge/Available_For_Hire-22C55E?style=flat-square&logoColor=white)
![Response Time](https://img.shields.io/badge/Response_Time-24hrs-00D9FF?style=flat-square)
![Location](https://img.shields.io/badge/📍_Thane,_Maharashtra-India-7C6AFF?style=flat-square)

</div>

<br/>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif"/>

## 👨‍💻 About Me

```typescript
const vishal = {
  role:      "Backend & AI Engineer",
  location:  "Thane, Maharashtra, India",
  education: "Bachelor of Computer Applications (BCA)",

  stack: {
    languages:  ["Python", "JavaScript (ES6+)"],
    backend:    ["FastAPI", "Node.js", "Express.js", "REST APIs", "WebSockets (Socket.IO)"],
    databases:  ["PostgreSQL", "MongoDB", "Redis", "Qdrant"],
    orm_odm:    ["Mongoose", "Prisma", "Alembic"],
    ai:         ["Agentic RAG", "LangChain", "LangGraph", "LangSmith", "MCP (FastMCP)", "OpenAI", "Groq", "OpenRouter"],
    messaging:  ["RabbitMQ"],
    security:   ["JWT", "PASETO", "RBAC", "TOTP/MFA", "Rate Limiting"],
    devOps:     ["Docker", "GitHub Actions", "Prometheus"],
  },

  currentFocus: [
    "Scalable microservices architecture",
    "Agentic AI & LLM integration in backend systems",
    "Real-time applications with WebSockets & SSE",
    "Message queues & event-driven design",
  ],

  learning: ["Kubernetes", "GraphQL", "System Design"],
  openTo:   ["Full-time", "Internships", "Freelance"],
};
```

<br/>

<table>
<tr>
<td width="50%">

### What I Do
I design and build **robust, scalable backend systems**: RESTful APIs, real-time WebSocket services, Agentic RAG pipelines and fault-tolerant microservices. I care about performance, clean architecture, and systems that handle failure gracefully (circuit breakers, fallback chains, caching).

</td>
<td width="50%">

### Currently Learning
- **Kubernetes** — Container orchestration at scale
- **GraphQL** — Modern, flexible API design
- **System Design** — Large-scale distributed systems
- **Agentic AI** — Production LLM pipelines

</td>
</tr>
</table>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif"/>

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🧳 Multi-AI-Agent Travel Platform
A production-ready multi-agent AI travel orchestration platform.

- 20+ REST endpoints across 15+ domain modules, with SSE streaming of live workflow events
- LangGraph workflow: supervisor + dynamic DAG planner, parallel specialist agents, critic validation, human-in-the-loop approval
- 3 MCP tool servers (FastMCP): OpenWeather, Tavily, AviationStack
- ~3× speedup (150 ms → 50 ms) via `asyncio.gather` parallel execution
- Per-service circuit breakers, LLM fallback chain (Groq → OpenRouter → HuggingFace), PostgreSQL checkpointing

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</td>
<td width="50%" valign="top">

### 📈 Global-Fit Ultra
A real-time financial data aggregation and AI analysis platform.

- 50+ REST endpoints integrating 6 external APIs with fault-tolerant parallel fetching (`Promise.allSettled`)
- Agentic Hybrid RAG over SEC 10-K/10-Q filings: Qdrant + BM25 + Reciprocal Rank Fusion + Cohere reranking, with citation validation and Socket.IO token streaming
- Multi-tenant Redis semantic cache: sub-30 ms repeat retrieval, 80%+ fewer external API calls
- Dual-token JWT with refresh-token reuse detection, TOTP MFA, account lockout; RabbitMQ for AI jobs

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)

</td>
</tr>
</table>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif"/>

## 🛠️ Tech Stack

<div align="center">

### Languages & Backend

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socket.io&logoColor=white)

### Databases & Caching

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white)
![Mongoose](https://img.shields.io/badge/Mongoose-880000?style=for-the-badge&logo=mongoose&logoColor=white)

### AI & Integrations

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-FF6600?style=for-the-badge&logoColor=white)
![OpenRouter](https://img.shields.io/badge/OpenRouter-6467F2?style=for-the-badge&logoColor=white)

### DevOps & Tools

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)

</div>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif"/>

## 📊 GitHub Stats

<div align="center">

<img src="https://github-readme-streak-stats.herokuapp.com/?user=backendwithvishal&theme=tokyonight&hide_border=true"/>

</div>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif"/>

## ⚡ Skills & Expertise

<div align="center">

<table>
<tr>
<td width="50%" valign="top">

**Backend Engineering**

![Python](https://img.shields.io/badge/Python-Proficient-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Proficient-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Proficient-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-Proficient-000000?style=flat-square&logo=express&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST_APIs-Proficient-009688?style=flat-square&logo=postman&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-Strong-010101?style=flat-square&logo=socket.io&logoColor=white)

**Databases**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Strong-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Strong-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Strong-DC382D?style=flat-square&logo=redis&logoColor=white)
![Mongoose](https://img.shields.io/badge/Mongoose-Strong-880000?style=flat-square)

</td>
<td width="50%" valign="top">

**AI & LLM Integration**

![OpenAI](https://img.shields.io/badge/OpenAI-Strong-412991?style=flat-square&logo=openai&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-Intermediate-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Intermediate-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-Intermediate-FF6600?style=flat-square)

**DevOps & Infrastructure**

![Docker](https://img.shields.io/badge/Docker-Intermediate-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-Intermediate-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-Intermediate-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)

</td>
</tr>
</table>

</div>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif"/>

## 🤝 Let's Connect

<div align="center">

[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&weight=500&size=18&duration=3000&pause=1000&color=00D9FF&center=true&vCenter=true&width=600&lines=Open+for+Full-time+Opportunities;Available+for+Internships;Ready+for+Freelance+Projects;Let%27s+Build+Something+Great!)](https://git.io/typing-svg)

<br/>

<table>
<tr>
<td align="center" width="25%">

[![Email](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:vsanam783@gmail.com)

**vsanam783@gmail.com**

</td>
<td align="center" width="25%">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vishal-sanam-3a95933a7)

**vishal-sanam**

</td>
<td align="center" width="25%">

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/backendwithvishal)

**@backendwithvishal**

</td>
<td align="center" width="25%">

[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/9qfX7QHapM)

**Join Server**

</td>
</tr>
</table>

</div>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif"/>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer" width="100%"/>

[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&weight=500&size=14&duration=3000&pause=1000&color=8B8B9E&center=true&vCenter=true&width=500&lines=Thanks+for+stopping+by.+Let%27s+build+together.)](https://git.io/typing-svg)

<sub>Crafted with precision by <a href="https://github.com/backendwithvishal">Vishal Sanam</a></sub>
</div>
