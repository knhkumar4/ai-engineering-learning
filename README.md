# AI Engineering Learning Knowledge Base

A practical knowledge base for learning Generative AI, LLMs, Retrieval-Augmented Generation (RAG), AI agents, Model Context Protocol (MCP), agentic AI, AI security, evaluation, and production AI engineering.

This repository is designed as a long-term technical notebook, interview preparation resource, and project portfolio for an experienced software architect transitioning into AI engineering.

## Learning Objectives

- Understand the foundations of modern language models and generation controls.
- Design reliable RAG systems with secure retrieval and grounded answers.
- Build tool-using agents and inspect agent failure modes.
- Evaluate AI systems with traceable datasets and quality signals.
- Apply security, access control, cost, and observability controls in production.
- Prepare architecture and scenario responses for AI engineering interviews.

## Learning Roadmap

```mermaid
flowchart LR
    Python[Python Fundamentals] --> LLM[LLM Foundations]
    LLM --> RAG[RAG]
    LLM --> Agents[Agents and MCP]
    RAG --> Production[Production AI]
    Agents --> Agentic[Agentic AI]
    Agentic --> Evaluation[Evaluation and Security]
    RAG --> Evaluation
    Evaluation --> Production
    Production --> Projects[Practical Projects]
    Projects --> Interview[Interview Preparation]
```

Six learning phases are documented in the [two-day learning plan](00-learning-roadmap/two-day-learning-plan.md): foundations, RAG, agents and MCP, agentic AI, evaluation and security, and production AI engineering.

## Technology Stack

- **Language:** Python
- **LLM access:** Official provider SDKs and OpenAI-compatible APIs
- **AI patterns:** RAG, tool calling, ReAct, MCP, reflection, and multi-agent workflows
- **Vector search:** Provider-neutral examples; adapters may be added for different vector databases
- **Service layer:** FastAPI, streaming responses, caching, and observability
- **Diagram format:** Mermaid embedded in Markdown
- **Source control:** Git and GitHub

## Folder Structure

| Area | Purpose |
|---|---|
| [00-learning-roadmap](00-learning-roadmap/) | Two-day plan, progress tracking, and resources |
| [01-llm-foundations](01-llm-foundations/) | Language model and Python fundamentals |
| [02-rag](02-rag/) | Retrieval, grounding, citations, and RAG evaluation |
| [03-agents-and-mcp](03-agents-and-mcp/) | Agent loops, tools, memory, and MCP |
| [04-agentic-ai](04-agentic-ai/) | Multi-agent, reflection, and long-running workflows |
| [05-evaluation-and-security](05-evaluation-and-security/) | Evaluation, tracing, guardrails, and security |
| [06-production-ai](06-production-ai/) | Deployment, performance, and operations |
| [07-projects](07-projects/) | Portfolio project briefs |
| [08-interview-preparation](08-interview-preparation/) | Technical and scenario-based interview practice |
| [09-architecture-and-diagrams](09-architecture-and-diagrams/) | Editable Mermaid architecture diagrams |

## How to Navigate

Start with the [learning roadmap](00-learning-roadmap/two-day-learning-plan.md), use the [progress tracker](00-learning-roadmap/progress-tracker.md) to mark topics complete, and add project evidence under [07-projects](07-projects/). Each theory topic uses a consistent study template so concepts, implementation, trade-offs, and interview notes remain easy to compare.

## Practical Projects

- [LLM chatbot](07-projects/01-llm-chatbot/README.md)
- [PDF chatbot](07-projects/02-pdf-chatbot/README.md)
- [MCP research agent](07-projects/03-mcp-research-agent/README.md)
- [Multi-agent researcher](07-projects/04-multi-agent-researcher/README.md)
- [Enterprise AI assistant](07-projects/05-enterprise-ai-assistant/README.md)

## Progress Tracking

Use the [progress tracker](00-learning-roadmap/progress-tracker.md) to record completed concepts, exercises, and remaining work. Links to each topic are included so study status and interview preparation remain synchronized.

## References and Learning Resources

See [learning resources](00-learning-roadmap/learning-resources.md) for official documentation, standards, and further reading. Prefer official SDK, framework, and provider documentation because APIs and model capabilities evolve quickly.
