# Reading List for Multi‑Agent & Agentic Systems (August 2025)
Curated, high‑signal sources for foundational theory, modern agentic design, frameworks & tooling, observability, and security. Each item includes a quick “Why read” for context.

## 1) Foundations of Multi‑Agent Systems (MAS)
An Introduction to MultiAgent Systems (2nd ed.) — Michael Wooldridge (Wiley)
[ https://www.wiley.com/en-us/An%2BIntroduction%2Bto%2BMultiAgent%2BSystems%2C%2B2nd%2BEdition-p-9780470519462](https://www.wiley.com/en-us/An%2BIntroduction%2Bto%2BMultiAgent%2BSystems%2C%2B2nd%2BEdition-p-9780470519462)
 Why read: Classic text for the core concepts (agents, communication, cooperation/competition, auctions, logic) that underpin today’s LLM‑agent work.
Downloadable PDF: https://uranos.ch/research/references/Wooldridge_2001/TLTK.pdf
Multiagent Systems: Algorithmic, Game‑Theoretic, and Logical Foundations — Shoham & Leyton‑Brown (free PDF)
[ https://www.masfoundations.org/download.html](https://www.masfoundations.org/download.html)
 Why read: Deep dive on mechanism design, equilibrium, and distributed decision‑making—useful for designing incentives and protocols in agent swarms.


Multiagent Systems: A Modern Approach to Distributed AI — ed. Gerhard Weiss (MIT Press)
[ https://mitpress.mit.edu/9780262731317/multiagent-systems/](https://mitpress.mit.edu/9780262731317/multiagent-systems/)
 Why read: Broad edited volume covering coordination, negotiation, and learning in MAS.


Survey: LLM‑based Autonomous Agents (2023)
[ https://arxiv.org/abs/2308.11432](https://arxiv.org/abs/2308.11432)
 Why read: Holistic overview of LLM agents—capabilities, tool use, memory, and benchmarks.


Survey: LLM‑based Multi‑Agent Systems (2024)
[ https://arxiv.org/abs/2412.17481](https://arxiv.org/abs/2412.17481)
 Why read: Catalog of recent multi‑agent applications and open challenges.


Survey: Evaluating LLM‑based Agents (2025)
[ https://arxiv.org/abs/2503.16416](https://arxiv.org/abs/2503.16416)
 Why read: The first comprehensive treatment of how to measure agent performance and traces.



## 2) Agentic System Design Patterns (Reasoning, Memory, Control)
ReAct: Synergizing Reasoning & Acting (ICLR’23)
[ https://arxiv.org/abs/2210.03629](https://arxiv.org/abs/2210.03629)
 Why read: The seminal prompting pattern for interleaving tool use with chain‑of‑thought.


Reflexion: Language Agents with Verbal Reinforcement (NeurIPS’23)
[ https://arxiv.org/abs/2303.11366](https://arxiv.org/abs/2303.11366)
 Why read: Teaches agents to self‑critique and improve over trials; pairs well with evaluators.


Memory in LLM Agents — Survey (2024)
[ https://arxiv.org/abs/2404.13501](https://arxiv.org/abs/2404.13501)
 Why read: Design choices for episodic vs. semantic memory, vector stores, and retrieval.


Common Architectures for Agentic Systems — LangChain docs
[ https://docs.langchain.com/oss/python/agentic-architectures](https://docs.langchain.com/oss/python/agentic-architectures)
 Why read: Canonical patterns (workflow vs agent, planner‑executor, router, supervisor).


Multi‑Agent Concepts — LangGraph
[ https://langchain-ai.github.io/langgraph/concepts/multi_agent/](https://langchain-ai.github.io/langgraph/concepts/multi_agent/)
 Why read: How to model supervisor/worker, hierarchical agents, and tool‑as‑agent patterns.


Building Effective Agents — Anthropic
[ https://www.anthropic.com/research/building-effective-agents](https://www.anthropic.com/research/building-effective-agents)
 Why read: Pragmatic guidance: start simple, make state explicit, minimize hidden magic.



## 3) Frameworks & Management Tools
### Agentic frameworks
LangGraph (open source docs)
[ https://langchain-ai.github.io/langgraph/](https://langchain-ai.github.io/langgraph/)
 Why: Low‑level, stateful orchestration for long‑running agents in Python/JS.


LangGraph Studio (Platform IDE)
[ https://docs.langchain.com/langgraph-platform/langgraph-studio](https://docs.langchain.com/langgraph-platform/langgraph-studio)
 Why: Visualize graphs, step‑through execution, integrate evals via LangSmith.


CrewAI (docs & GitHub)
 Docs:[ https://docs.crewai.com/](https://docs.crewai.com/) · GitHub:[ https://github.com/crewAIInc/crewAI](https://github.com/crewAIInc/crewAI)
 Why: Multi‑agent “crews” with roles/tasks, strong tool integration; Python‑native.


Microsoft AutoGen (docs & GitHub)
 Docs:[ https://microsoft.github.io/autogen/stable/](https://microsoft.github.io/autogen/stable/) · GitHub:[ https://github.com/microsoft/autogen](https://github.com/microsoft/autogen)
 Why: Mature agent‑to‑agent conversation patterns, human‑in‑the‑loop, tools.


LlamaIndex Agents (docs)
[ https://docs.llamaindex.ai/en/stable/use_cases/agents/](https://docs.llamaindex.ai/en/stable/use_cases/agents/)
 Why: Lightweight agents with retrieval and tool use; good for document workflows.


OpenAI Swarm (experimental)
[ https://github.com/openai/swarm](https://github.com/openai/swarm)
 Why: Minimal, highly controllable agent + handoff primitives; easy to reason about.


DurableSwarm
[ https://github.com/dbos-inc/durable-swarm](https://github.com/dbos-inc/durable-swarm)
 Why: Adds durable execution to Swarm—resume after failures by persisting state.


### Workflow/orchestration for durability & scale
Temporal —[ https://docs.temporal.io/workflows](https://docs.temporal.io/workflows)
 Why: Durable, replayable workflows; ideal backbone for long‑running agent jobs.


Prefect —[ https://docs.prefect.io/](https://docs.prefect.io/)
 Why: Pythonic orchestration with scheduling/resilience; simple to adopt.


Ray / Ray Serve —[ https://docs.ray.io/en/latest/serve/](https://docs.ray.io/en/latest/serve/)
 Why: Scale out Python services and model endpoints backing agent tools.


### Integration & tool discovery
Model Context Protocol (MCP) — Anthropic
 Intro:[ https://docs.anthropic.com/en/docs/mcp](https://docs.anthropic.com/en/docs/mcp) · Build a server:[ https://modelcontextprotocol.io/quickstart/server](https://modelcontextprotocol.io/quickstart/server)
 Why: Open standard to expose tools/data to agents securely and consistently.


n8n for “agentic workflows”
AI Agent node (docs) —[ https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.agent/](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.agent/)


AI Agent tools agent —[ https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.agent/tools-agent/](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.agent/tools-agent/)


Tutorial: build an AI workflow —[ https://docs.n8n.io/advanced-ai/intro-tutorial/](https://docs.n8n.io/advanced-ai/intro-tutorial/)


Guide: agentic workflows —[ https://blog.n8n.io/ai-agentic-workflows/](https://blog.n8n.io/ai-agentic-workflows/)
 Why: Low‑code multi‑agent orchestration, great for integrating SaaS + human steps.



## 4) Observability, Evaluation & Ops
LangSmith — Agent evaluation tutorials
[ https://docs.smith.langchain.com/evaluation/tutorials/agents](https://docs.smith.langchain.com/evaluation/tutorials/agents)
 Why: How to score agents (tool accuracy, trajectory), build eval datasets.


Arize Phoenix — Agent evaluation
 Overview:[ https://arize.com/docs/phoenix/evaluation/llm-evals/agent-evaluation](https://arize.com/docs/phoenix/evaluation/llm-evals/agent-evaluation) · GitHub:[ https://github.com/Arize-ai/phoenix](https://github.com/Arize-ai/phoenix)
 Why: Open‑source tracing + evals; integrates with LangChain/LlamaIndex/Bedrock.


Datasets/Research
 TRAIL (trace debugging):[ https://arxiv.org/abs/2505.08638](https://arxiv.org/abs/2505.08638)
 AgentSight (system‑level observability):[ https://arxiv.org/abs/2508.02736](https://arxiv.org/abs/2508.02736)



## 5) Security, Safety & Governance
OWASP Top 10 for LLM Applications
[ https://owasp.org/www-project-top-10-for-large-language-model-applications/](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
 Why: Concrete risks (prompt injection, data exfiltration) + mitigations.


NIST AI Risk Management Framework (AI RMF)
 Overview:[ https://www.nist.gov/itl/ai-risk-management-framework](https://www.nist.gov/itl/ai-risk-management-framework) · PDF:[ https://nvlpubs.nist.gov/nistpubs/ai/nist.ai.100-1.pdf](https://nvlpubs.nist.gov/nistpubs/ai/nist.ai.100-1.pdf)
 Why: Enterprise‑grade approach to risk, governance, and controls.


OpenAI Safety Best Practices
[ https://platform.openai.com/docs/guides/safety-best-practices](https://platform.openai.com/docs/guides/safety-best-practices)
 Why: Guardrails, human oversight, testing patterns for production agents.


Design patterns for securing agents
[ https://simonwillison.net/2025/Jun/13/prompt-injection-design-patterns/](https://simonwillison.net/2025/Jun/13/prompt-injection-design-patterns/)
 Why: Practical patterns to defend against prompt injection and tool abuse.



## 6) Case Studies & Tutorials
LangGraph Supervisor pattern tutorial
[ https://langchain-ai.github.io/langgraph/tutorials/multi_agent/agent_supervisor/](https://langchain-ai.github.io/langgraph/tutorials/multi_agent/agent_supervisor/)


LlamaIndex: Agentic document workflows
[ https://www.llamaindex.ai/blog/introducing-agentic-document-workflows](https://www.llamaindex.ai/blog/introducing-agentic-document-workflows)


OpenAI Swarm — step‑by‑step
[ https://www.launchfa.st/blog/using-openai-swarm](https://www.launchfa.st/blog/using-openai-swarm)


n8n: Agentic workflows guide
[ https://blog.n8n.io/ai-agentic-workflows/](https://blog.n8n.io/ai-agentic-workflows/)



## 7) Multi‑Agent RL
From LLMs to LLM‑based Agents for Software Engineering — Survey (2024)
[ https://arxiv.org/abs/2408.02479](https://arxiv.org/abs/2408.02479)
 Why: Useful perspective for engineering‑focused agent systems.