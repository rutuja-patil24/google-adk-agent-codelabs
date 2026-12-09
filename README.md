# Google ADK Agent Codelabs

Nine AI agents built by working through Google's official **Agent Development Kit (ADK)** codelabs and blog tutorials. Together they cover the main building blocks of modern agent systems: **multimodal RAG, MCP (Model Context Protocol) tools, A2A (Agent-to-Agent) protocol, multi-agent orchestration**, and deployment to **Cloud Run** and **Vertex AI Agent Engine**.

Each folder has its own README with setup steps, and most have a demo video.

**Tech:** Python · Google ADK · Gemini · Vertex AI Agent Engine · MCP Toolbox · A2A protocol · Firestore · Cloud SQL (PostgreSQL) · AlloyDB · Cloud Run · Docker

---

## Agents

| # | Agent | What it does | Key concepts | Demo |
|---|---|---|---|---|
| 1 | [Personal Expense Assistant](01-personal-expense-assistant-rag) | Reads receipt images, stores the data in Firestore, and answers questions about your spending | Multimodal Gemini, agentic RAG, vector search, full-stack app, Cloud Run | [▶](https://youtu.be/-7UO6zZYVWM) |
| 2 | [Deep Research: Lead Generation](02-deep-research-lead-generation) | Researches companies and finds sales leads interactively | Multi-step research agent, Vertex AI | [▶](https://youtu.be/pBN0FHsu1qM) |
| 3 | [Gemini CLI Tool Agent](03-gemini-cli-tool-agent) | Uses Gemini CLI as a tool inside an ADK agent to automate development tasks | Tool use, Cloud Run | [▶](https://youtu.be/IK9lCYdF8dQ) |
| 4 | [Software Bug Assistant](04-mcp-software-bug-assistant) | Helps triage and track software bugs stored in a database | MCP Toolbox, Cloud SQL (PostgreSQL) | [▶](https://youtu.be/hHN-l7o4r7o) |
| 5 | [Code Review Assistant](05-code-review-assistant) | Reviews code and suggests fixes | Multi-agent pipeline, production patterns | [▶](https://youtu.be/9emf7KD0wNk) |
| 6 | [Sports Shop Agent "Finn"](06-sports-shop-agent-alloydb) | E-commerce shopping assistant for a sports store, with a web frontend | MCP Toolbox, AlloyDB, full-stack app | |
| 7 | [Multi-Agent Image Scoring](07-multi-agent-a2a-image-scoring) | Agents that generate images and score them against a prompt | Multi-agent system, Agent Engine, A2A | [▶](https://youtu.be/_ChNITXDPeg) |
| 8 | [Currency Agent](08-currency-agent-mcp-a2a) | Converts currencies using live exchange rates | MCP server, A2A protocol | [▶](https://youtu.be/rieasZEzFPM) |
| 9 | [Purchasing Concierge](09-a2a-purchasing-concierge) | Orders food from separate burger and pizza seller agents | A2A protocol, Agent Engine + Cloud Run | [▶](https://youtu.be/Resq17HiziE) |

---

## Source tutorials

| # | Based on |
|---|---|
| 1 | Google codelab: Build a full-stack agentic multimodal application with agentic RAG |
| 2 | [Google Cloud blog: Build a deep research agent with Google ADK](https://cloud.google.com/blog/products/ai-machine-learning/build-a-deep-research-agent-with-google-adk) |
| 3 | [Combine ADK, Gemini CLI and Cloud Run](https://medium.com/@derrickchwong/combine-adk-gemini-cli-and-cloud-run-c5dea5118853) |
| 4 | [Google Cloud blog: Tools make an agent, from zero to assistant with ADK](https://cloud.google.com/blog/topics/developers-practitioners/tools-make-an-agent-from-zero-to-assistant-with-adk) |
| 5 | [Google codelab: ADK code reviewer assistant](https://codelabs.developers.google.com/adk-code-reviewer-assistant) |
| 6 | [Google codelab: Sports agent with ADK, MCP and AlloyDB](https://codelabs.developers.google.com/codelabs/sports-agent-adk-mcp-alloydb) |
| 7 | [Google codelab: Create a multi-agent system with ADK and A2A](https://codelabs.developers.google.com/codelabs/create-multi-agents-adk-a2a) |
| 8 | [Google codelab: Currency agent](https://codelabs.developers.google.com/codelabs/currency-agent) |
| 9 | [Google codelab: Intro to A2A, purchasing concierge](https://codelabs.developers.google.com/intro-a2a-purchasing-concierge) |

Completed as part of MS Software Engineering coursework at San José State University.
