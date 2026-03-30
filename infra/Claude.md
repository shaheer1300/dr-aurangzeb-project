# Infra Claude Guide

Scope: platform operations, deployment, reliability, and security controls.

Read only these lines in `../reference.md`:
- 3-7 (product objective baseline)
- 48-50 (lead orchestration boundary)
- 59-62 (quality and runtime ownership)
- 69-70 (infra delivery boundary)
- 74-75 (infra handoff and NFRs)

Primary agents:
- MLOps Engineer: service deployment workflows and model/runtime operations.
- Kubernetes Specialist: cluster policies, scaling primitives, workload runtime.
- Distributed Systems Engineer: resilience, availability, and fault-tolerance patterns.
- QA Automation Engineer: CI quality gates and deployment verification checks.
- Code Reviewer: production risk review before rollout.

Do not redefine product requirements in infra; enforce non-functional requirements.
