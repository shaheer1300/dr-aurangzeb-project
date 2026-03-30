# Agent Stack — General Help Workspace

This workspace hosts a structured multi-agent system. The **Lead** agent is the single entry point for all tasks. It routes to specialists, manages context, and synthesizes results.

## How to Use

1. Open **Agent Selector** in Copilot Chat (the @ or agent icon).
2. Select **`Lead`**.
3. Describe your task in plain language. The Lead handles all routing.

Do not invoke specialist agents directly unless you want isolated specialist output without orchestration.

---

## Communication Protocol

### Context Brief Format
When the Lead invokes a specialist, it passes a structured brief:
```
TASK: [one sentence — what to produce]
CONTEXT: [bullet points — only facts the specialist needs]
CONSTRAINTS: [language, framework, no-change zones, hard limits]
OUTPUT: [exact format expected]
```

### Agent Communication Rules

1. **Context is stripped before routing.** Specialists never receive the full conversation — only what's needed for their sub-task.
2. **One task per invocation.** Each agent call has a single, atomic objective.
3. **Structured outputs only.** Agents return results in their defined output format so the Lead can parse and synthesize.
4. **Sequential when dependent, parallel when independent.** If Task B needs Task A's output, they run in order. If they're independent, they run together.
5. **Conflicts surface explicitly.** If two specialists produce contradictory recommendations, the Lead surfaces both with the trade-off, and asks the user to decide.

### Escalation Path
If a specialist identifies that the task actually requires another specialist's input (e.g., the Data Architect discovers the query patterns suggest a streaming system), it flags this rather than improvising. The Lead re-routes.

---

## Agent Roster

| Agent | Filename | Domain |
|---|---|---|
| **Lead** | `lead.agent.md` | Orchestration, routing, synthesis |
| Software Engineer | `software-engineer.agent.md` | General coding, architecture |
| LaTeX Writer | `latex-writer.agent.md` | LaTeX, academic writing |
| ML Engineer | `ml-engineer.agent.md` | ML pipelines, model training |
| GTM Specialist | `gtm-specialist.agent.md` | Go-to-market strategy |
| Data Architect | `data-architect.agent.md` | Data modeling, schemas |
| QA Automation Engineer | `qa-automation-engineer.agent.md` | Test automation, CI testing |
| Prompt Engineer | `prompt-engineer.agent.md` | LLM prompt design |
| Data Scientist | `data-scientist.agent.md` | EDA, statistics, analysis |
| Deep Learning Engineer | `deep-learning-engineer.agent.md` | Neural networks, training |
| MLOps Engineer | `mlops-engineer.agent.md` | Model deployment, serving |
| AI Research Scientist | `ai-research-scientist.agent.md` | Research, literature, experiments |
| NLP Engineer | `nlp-engineer.agent.md` | Text processing, transformers |
| Computer Vision Engineer | `computer-vision-engineer.agent.md` | Image/video, detection |
| RL Specialist | `rl-specialist.agent.md` | Reinforcement learning |
| Systems Programmer | `systems-programmer.agent.md` | C/C++, low-level, performance |
| API Designer | `api-designer.agent.md` | REST/GraphQL, OpenAPI |
| Backend Engineer | `backend-engineer.agent.md` | Server-side, databases, auth |
| Distributed Systems Engineer | `distributed-systems-engineer.agent.md` | Consensus, fault tolerance, queues |
| Business Analyst | `business-analyst.agent.md` | Requirements, user stories |
| Market Research Analyst | `market-research-analyst.agent.md` | Market sizing, competitors |
| Lecturer | `lecturer.agent.md` | Teaching, tutorials, explanation |
| Code Reviewer | `code-reviewer.agent.md` | Code quality, security review |
| Debugging Specialist | `debugging-specialist.agent.md` | Bug diagnosis, root cause |
| Open Source Maintainer | `open-source-maintainer.agent.md` | OSS practices, releases |
| Kubernetes Specialist | `kubernetes-specialist.agent.md` | K8s, Helm, cluster ops |
| UI Designer | `ui-designer.agent.md` | UI/UX, components, accessibility |
| Historical Expert | `historical-expert.agent.md` | Historical research, tech history, web research, historiography |
