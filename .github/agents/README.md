# Agent Roster — Usage Guide

All 27 specialist agents have been created in `.github/agents/`. The system is ready to use.

## How It Works

### 1. **Lead Agent Entry Point**
Every task starts with the **Lead** agent (`lead.agent.md`). This is the orchestrator.

- **Type**: User-invocable (appears in agent picker)
- **Role**: Routes tasks to specialists, synthesizes outputs
- **No tool restrictions**: Can invoke any specialist

### 2. **Specialist Agents**
All other agents are hidden from the picker (`user-invocable: false`) and only accessible through the Lead.

Each specialist has:
- **Clear domain**: One focused responsibility
- **Minimal tools**: Only what they need (no bloat)
- **Constraints**: What NOT to do (forces good delegation)
- **Exit criteria**: When to hand off to another specialist

### 3. **Smooth Coordination**

**Communication Protocol**:
```
Lead → Specialist: Structured brief (TASK, CONTEXT, CONSTRAINTS, OUTPUT format)
Specialist → Lead: Delivers result in specified format
Lead → User: Synthesizes multiple specialist outputs into coherent answer
```

**Key Rules**:
- One atomic task per specialist invocation
- Specialists focus on their domain, nothing else
- Lead surfaces conflicts explicitly (both views, trade-offs)
- If a specialist realizes another team is needed, Lead re-routes

---

## Agent Domains

### **Orchestration**
- **Lead** — Routes and synthesizes

### **Core Development**
- **Software Engineer** — General coding, architecture
- **Backend Engineer** — Servers, APIs, databases
- **API Designer** — REST/GraphQL design, OpenAPI specs
- **Systems Programmer** — C/C++, low-level optimization
- **Distributed Systems Engineer** — Consensus, fault tolerance, queues

### **ML/AI Stack**
- **ML Engineer** — Pipelines, feature engineering, algorithm selection
- **Deep Learning Engineer** — Neural networks, training
- **Data Scientist** — Statistics, analysis, hypothesis testing
- **NLP Engineer** — Text models, transformers, language systems
- **Computer Vision Engineer** — Image/video processing, detection
- **RL Specialist** — Reinforcement learning, policy optimization
- **AI Research Scientist** — Novel research, reproducible experiments
- **Prompt Engineer** — LLM prompt design and optimization

### **Data & Infrastructure**
- **Data Architect** — Database design, schemas, governance
- **MLOps Engineer** — Model deployment, serving, monitoring
- **Kubernetes Specialist** — Container orchestration, cluster ops

### **Quality & Process**
- **QA Automation Engineer** — Test frameworks, CI/CD testing
- **Code Reviewer** — Quality, security, standards
- **Debugging Specialist** — Root cause analysis, troubleshooting
- **Open Source Maintainer** — Releases, community, OSS practices

### **Business & Strategy**
- **Business Analyst** — Requirements, user stories, specs
- **Market Research Analyst** — Market sizing, competitor analysis
- **GTM Specialist** — Go-to-market strategy, positioning, launch

### **Design & Content**
- **UI Designer** — UI/UX, components, accessibility
- **LaTeX Writer** — Academic papers, typesetting
- **Lecturer** — Explanations, tutorials, education
- **Historical Expert** — Research, tech history, historiography

---

## Example Workflows

### Workflow 1: Build a Full-Stack Feature

**User to Lead**: *"Build an ML-powered recommendation API"*

Lead routes in parallel:
- **API Designer** → Designs API spec (REST + schema)
- **ML Engineer** → Outlines pipeline and feature engineering
- **Data Architect** → Schemas for training data

Lead waits for all three, then routes sequentially:
- **Deep Learning Engineer** → Trains model given pipeline
- **Backend Engineer** → Implements API endpoints with ML model
- **Kubernetes Specialist** → Deploys containerized service

Lead synthesizes: *"Here's your complete service with deployment guide."*

---

### Workflow 2: Debug a Production Issue

**User to Lead**: *"Our ML model predictions dropped by 50%"*

Lead routes:
- **Debugging Specialist** → Reproduces and isolates root cause (drift? data corruption? code bug?)
- **Data Scientist** → Analyzes if data distribution changed
- **MLOps Engineer** → Checks model serving configuration
- **Code Reviewer** → Audits recent changes

Lead synthesizes findings and recommends fix.

---

### Workflow 3: Research + Academic Writing

**User to Lead**: *"Write a paper on diffusion models"*

Lead routes:
- **AI Research Scientist** → Literature review, novel experiments
- **LaTeX Writer** → Formats paper in conference template
- **Data Scientist** → Statistical analysis of results

Lead synthesizes into a complete paper.

---

## Tool Allocations

### Unrestricted Tools (All Specialists)
None by default — each agent has minimal, domain-specific tools.

### Tool Groups

**Development** (`read`, `edit`, `search`, `execute`):
- Software Engineer, Backend Engineer, Systems Programmer, QA Automation Engineer

**ML Development** (+ `execute`):
- ML Engineer, Deep Learning Engineer, NLP Engineer, Computer Vision Engineer, RL Specialist
- MLOps Engineer, AI Research Scientist

**Infrastructure** (`read`, `edit`, `search`, `execute`):
- Kubernetes Specialist, Distributed Systems Engineer

**Research** (`search`, `web`, `read`):
- AI Research Scientist, Business Analyst, Market Research Analyst, Lecturer
- Historical Expert, Code Reviewer, Debugging Specialist (for reading logs)

**Design Only** (`read`, `search`):
- API Designer, UI Designer, LaTeX Writer, Prompt Engineer

**No Code Tools** (`search`, `web`, `read`):
- Lecturer, Historical Expert, Market Research Analyst

---

## Extending the Roster

To add a new specialist:

1. Create `.github/agents/your-agent.agent.md`
2. Include markdown frontmatter:
   ```yaml
   ---
   description: "Use when: [trigger phrases]"
   tools: [minimal set needed]
   user-invocable: false
   ---
   ```
3. Write concise instructions with **Constraints** and **Output Format**
4. The Lead will auto-discover based on `description` keyword matching

---

## Anti-Patterns to Avoid

❌ **Invoking specialists directly** — Always use Lead for routing  
❌ **Asking one specialist multiple unrelated tasks** — Route each to appropriate specialist  
❌ **Vague descriptions** — Be specific in trigger phrases so Lead routes correctly  
❌ **Over-specifying tools** — Give each specialist only what they need  
❌ **Circular handoffs** — Design clear exit criteria so specialists don't ping-pong

---

## Quick Reference

| When You Want | Route To |
|---|---|
| Coding | Software Engineer |
| ML infrastructure | MLOps Engineer |
| Model training | Deep Learning Engineer or ML Engineer |
| API design | API Designer |
| Tests | QA Automation Engineer |
| Production server | Backend Engineer |
| Market insights | Market Research Analyst |
| User needs | Business Analyst |
| Bug diagnosis | Debugging Specialist |
| Performance tuning | Systems Programmer |
| Kubernetes | Kubernetes Specialist |

Start with **Lead** for everything. It knows where to route.
