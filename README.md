# Hi, I'm Gaurav 👋

Engineering leader and AI platform architect based in Gurugram, India. 19+ years building distributed systems, now focused on one question: how do you make AI agents safe to run in production?

I lead the engineering of a multimedia AI platform on Azure Kubernetes Service, turning 10,000+ hours of audio and video a year into structured intelligence with LLM, RAG and agentic workflows.

## Project highlights

**[agent-harness](https://github.com/mailpandeygaurav-arch/agent-harness)**
The model is one call. The harness is everything around it. A runnable agent harness, tested on real models via Groq.
- Model gateway: auth, rate limits, team budgets, prompt injection check, PII masking
- Action validator, per-user tool tokens, human approval (you can't approve your own request)
- Budgets, checkpoints and undo, so a runaway or crashed agent stops safely
- Agent memory: no source, no write; lower trust can't overwrite higher; "forget me" clears every store
- Model router with eval-approved fallback, offline and online evals

<a href="https://github.com/mailpandeygaurav-arch/agent-harness"><img src="https://raw.githubusercontent.com/mailpandeygaurav-arch/agent-harness/main/docs/architecture.png" width="520" alt="Agent harness architecture"></a>

**[agentic-system-design](https://github.com/mailpandeygaurav-arch/agentic-system-design)**
A runnable reference architecture for production agentic AI. The model decides, code commits.
- Policy engine with risk tiers and hard limits
- Action validator with idempotency keys and undo
- Fail-closed kill switch and human approval
- CI eval gate on quality, cost and latency
- Runs offline or on open models via Groq, with LangSmith / Langfuse tracing

## Currently working on

- Running the agent harness against more real models and turning live failures into eval cases
- Agent memory in production: consolidation, conflicts and what is allowed back into the context

## Stack

Python · LangGraph · LangChain · MCP · RAG · ChromaDB · FastAPI · Azure · AKS · Kafka

## Connect

[LinkedIn](https://www.linkedin.com/in/gaurav-pandey-0067a715), where I write about building AI systems that hold up in production.

Outside work: strength training and fitness.
