# Techfest Agentic AI Workshop — My Learning Log

Two days of hands-on Agentic AI at **Techfest, IIT Bombay** (15–16 December 2026), building agents end to end with the **Microsoft Agent Framework** (Python) on Azure AI Foundry.

Building the agent is one part. Making it work as a complete product is the real engineering — that is what this workshop connected: tools, memory, orchestration, evaluation, observability, and hosting.

## What I built, module by module

| Module | What I built | Result |
| --- | --- | --- |
| **M1 · Your First Agent** | A chat agent with streaming responses | Agent answered live with token-by-token streaming |
| **M2 · Tools & Function Calling** | `@tool` functions, multi-tool loops, an MCP server connection, and a human approval gate | Travel agent called weather + currency tools in one turn (Tokyo rainy, 30°C; $100 ≈ ¥15,700); approval-gated bank transfer completed only after my confirmation |
| **M3 · Context Engineering** | Sessions, a custom memory provider, and loadable skills | Agent remembered my name and interests across turns; unit/volume converter skills loaded only when relevant (26.2 miles = 42.16 km) |
| **M4 · The Agent Harness** | `create_harness_agent` with todos, plan/execute modes, file memory, file access, approvals, skills, and background sub-agents | Data agent read `sales.csv`, planned its own todos, and computed revenue per region (AMER 409,000 / EMEA 258,000) |
| **M5 · Multi-Agent Orchestration** | Sequential writer→reviewer pipeline, fan-out specialist panel, typed executor graph, and triage-to-specialist handoff | Triage agent correctly routed a failed-payment complaint to the billing specialist |
| **M6 · Evaluating & Optimizing** | Golden dataset, custom checks, refusal testing, before/after improvement loop, LLM-as-judge | Golden set passed **6/6**; LLM judge marked both judged answers **GROUNDED**, including the refusal case |
| **M7 · Operationalizing** | Token-usage middleware, a secret-blocking guardrail, and custom tracing spans | Guardrail blocked a password-sharing request before it reached the model; usage tracked per call |
| **M8 · Capstone & Hosting** | A complete trip-planning assistant combining tools (M2), harness (M4), and observability (M7), plus a CI quality gate | Full 2-day Tokyo itinerary with weather and a ¥31,400 budget ($200 converted live) |

## Tech stack

- Python 3.12, JupyterLab, `uv`
- Microsoft Agent Framework (`agent-framework-core`, `agent-framework-openai`, `agent-framework-orchestrations`)
- Azure AI Foundry model endpoint
- Model Context Protocol (MCP)
- Phoenix / OpenTelemetry tracing

## Credits

- Workshop at **Techfest, IIT Bombay**
- Guided live by **Manoranjan Rajguru** ([@monuminu](https://github.com/monuminu)) and **Kasam Shaikh** sir
- Original lab material: [monuminu/Cypher-workshop26](https://github.com/monuminu/Cypher-workshop26) and [Osshaikh/agentic-ai-lab](https://github.com/Osshaikh/agentic-ai-lab) — all lab content belongs to its authors; this repo is my personal learning log of completing the workshop.

## About me

**Bhaumik Manish Bisht** — Computer Engineering student, AI Research Intern @ UptoSkills, building VIDHYRA CyberShield (AI scam detection).
GitHub: [@bhaumikbisht-lab](https://github.com/bhaumikbisht-lab)
