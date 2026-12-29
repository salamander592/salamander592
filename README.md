<p><img src="assets/header.svg" alt="Akshat Jain, AI Engineer" width="100%"></p>

I build LLM agents that have to show their sources. My current project is [GaadiGuru](https://gaadiguru-plum.vercel.app), a live research agent for buying a car in India. By day I'm an SDET at Matiks, where I build AI developer tooling and test infrastructure.

[LinkedIn](https://www.linkedin.com/in/akshatjain1706) · [Email](mailto:akshat17j@gmail.com)

## Projects

### GaadiGuru: AI car-buying research agent

**[Try it live](https://gaadiguru-plum.vercel.app)** · LangGraph, Gemini, Tavily, FastAPI, PostgreSQL, Langfuse

Ask which car to buy and get a straight answer, with a source for every fact. It covers 16 Kia and Maruti NEXA models.

```mermaid
flowchart LR
    Q([Your question]) --> R{LLM picks<br/>next step}
    R <--> C[Read a car]
    R <--> S[Search official sites]
    R -->|enough facts| W[Write answer]
    W --> V{Check against<br/>sources}
    V -->|retry once| W
    V -->|verified| A([Sourced answer])
```

- **Guardrails in code:** a quoted fact must appear on its source page, and numbers are checked against the sourced facts. Search is limited to official sites, and page content is treated as untrusted input.
- **Hard cost limits:** Postgres locks enforce caps of $0.25 per question and $1 a day, plus 15 messages per visitor.
- **Production setup:** async backend, Pydantic structured output, Langfuse tracing, 202 tests and gated CI deploys.
- **In progress:** a 25-question eval suite.

## Experience

**Matiks** · Software Development Engineer in Test · Aug 2026 – Present (intern from Apr 2026)

- Built a Claude-based testing toolkit of curated skills for the engineering team.
- Building programmatic solvers that play the app's games end to end.
- Moved a 50-flow mobile test suite to DeviceCloud with CI, cutting infra spend by about 75%.
- Built an account-seeding service and a reusable Go testkit with testcontainers.

**Delhi Metro Rail Corporation** · Software Development Intern · May – Jul 2024

- Rebuilt the DMRC public website in a six-person team.

## Tech stack

| Area | Tools |
| :-- | :-- |
| **AI / ML** | LangGraph, Pydantic, Gemini, Tavily, Langfuse, Claude, scikit-learn, Pandas |
| **Languages** | Python, TypeScript, JavaScript, Go, SQL |
| **Backend** | FastAPI, Node.js, GraphQL, REST, SQLAlchemy, Alembic |
| **Data** | PostgreSQL, MongoDB, Redis |
| **Frontend and mobile** | React, React Native, Expo |
| **Cloud and CI** | Docker, Vercel, Render, GitHub Actions |
| **Testing** | testcontainers, Maestro, BrowserStack, DeviceCloud, Postman |

## Education

**BTech, Computer Science and Engineering (AI/ML)** · Bennett University · 2022 – 2026

Certifications: Introduction to TensorFlow for AI, ML and Deep Learning (DeepLearning.AI), Exploratory Data Analysis for Machine Learning (IBM), Data Structures (UC San Diego)
