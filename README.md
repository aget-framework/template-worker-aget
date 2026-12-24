# Template: Worker Agent

> Execute tasks reliably with progress tracking and deliverable production

**Version**: v3.40.2 | **Archetype**: Worker | **Skills**: 39 installed; 29 required universal

---

## Why Worker?

The Worker archetype is the **foundation of task execution** in AGET. While every agent can do work, worker agents excel at:

- **Structured execution** — Break tasks into steps, track progress, produce deliverables
- **Visibility** — Report completion status, blockers, and handoff context
- **Reliability** — Never claim completion without evidence, never skip steps silently

**For evaluators**: If you need an AI that executes defined work items with clear tracking and accountability, the Worker archetype provides the discipline of task management without heavyweight tooling.

**Domain knowledge that compounds**: Worker agents build persistent understanding of your task patterns — common blockers, resolution strategies, and handoff conventions. Unlike tools that start fresh each session, your agent accumulates execution context that makes each task more efficient and each handoff more complete.

---

## Skills

Worker includes **3 release-execution skills** in addition to its required universal baseline and other installed skills. The template contains **38 installed skills** in total.

### Archetype Skills

| Skill | Description |
|-------|-------------|
| **aget-release-build** | Builder role for an authorized release workflow. |
| **aget-release-audit-specs** | Specification-audit role for an authorized release workflow. |
| **aget-release-critique** | Critic role for an authorized release workflow. |

### Universal Skills

All AGET agents include session management, knowledge capture, and health monitoring:

- `aget-wake-up` / `aget-wind-down` — Session lifecycle
- `aget-create-project` / `aget-review-project` — Project management
- `aget-record-lesson` / `aget-record-observation` — Learning capture
- `aget-check-health` / `aget-check-kb` / `aget-check-evolution` — Health monitoring
- `aget-propose-skill` / `aget-create-skill` — Skill development
- `aget-save-state` / `aget-file-issue` — State and issue management

---

## Ontology

Worker agents use a **formal vocabulary** of 7 concepts organized into 2 clusters:

| Cluster | Concepts |
|---------|----------|
| **Task Management** | Task, Task_Status, Progress, Blocker |
| **Deliverable Production** | Deliverable, Handoff, Completion |

This vocabulary enables precise communication about work execution and progress.

See: [`ontology/ONTOLOGY_worker.yaml`](ontology/ONTOLOGY_worker.yaml)

---

## Quick Start

Once, a Python environment with the two packages the checks need:

```bash
python3 -m venv ~/.venvs/aget
source ~/.venvs/aget/bin/activate
python3 -m pip install pytest pyyaml
```

In every new terminal window, run the `source` line again first.

Fetch the template:

```bash
git clone https://github.com/aget-framework/template-worker-aget.git my-worker-agent
cd my-worker-agent
```

In `.aget/version.json`, change `"agent_name"` to `"my-worker-agent"` and keep every other line: the tests check them. Then test it:

```bash
python3 -m pytest tests/ -v
```

All tests should pass. Open your CLI agent from this same window and say "wake up".

### Try the Skills

In your CLI agent:

- `/aget-propose-actions`: Propose next actions
- `/aget-describe-session`: Describe current session work

---

## What Makes Worker Different

| Aspect | Generic AI Assistant | Worker Agent |
|--------|---------------------|--------------|
| **Task execution** | Ad-hoc completion | Step tracking with deliverables |
| **Progress reporting** | Manual updates | Structured reports with percentages |
| **Blockers** | Silent failures | Explicit escalation with impact |
| **Handoffs** | Context lost | Documented state for continuation |
| **Domain memory** | Starts fresh each session | Accumulates task execution expertise over time |

---

## .claude/ Directory

| Directory | Purpose | Owner |
|-----------|---------|-------|
| `.claude/skills/` | Slash command definitions | Framework + Agent |
| `.claude/agents/` | Subagent definitions | Agent |
| `.claude/rules/` | Path-scoped context rules | Agent |

Skills are provided by the template. Agents and rules directories are scaffolded for your customization.

---

## Framework Specification

| Attribute | Value |
|-----------|-------|
| **Framework** | [AGET v3.40.2](https://github.com/aget-framework/aget) |
| **Archetype** | Worker |
| **Skills** | 39 installed (29 required universal + 10 additional); see `.claude/skills/` |
| **Ontology** | 7 concepts, 2 clusters |
| **License** | Apache 2.0 |

---

## Learn More

- **[AGET Framework](https://github.com/aget-framework/aget)** — Core framework documentation
- **[Archetype Guide](https://github.com/aget-framework/aget/blob/main/docs/GETTING_STARTED.md)** — All 12 archetypes explained
- **[Getting Started](https://github.com/aget-framework/aget/blob/main/docs/GETTING_STARTED.md)** — Full onboarding guide

---

## Related Archetypes

| Archetype | Best For |
|-----------|----------|
| **[Developer](https://github.com/aget-framework/template-developer-aget)** | Code building, testing, review |
| **[Supervisor](https://github.com/aget-framework/template-supervisor-aget)** | Fleet coordination and oversight |
| **[Operator](https://github.com/aget-framework/template-operator-aget)** | Incident handling and playbooks |

---

**AGET Framework** | Apache 2.0 | [Issues](https://github.com/aget-framework/aget/issues)

AGET version: 3.40.2
