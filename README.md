# ASAP DevOps Playbook

**ASAP DevOps** means **As AI as Possible Software DevOps**.

This playbook is a practical guide for using AI across the software delivery lifecycle: planning, specification, architecture, testing, review, implementation, and operational feedback.

The goal is not fully autonomous DevOps.

The goal is:

> As AI as possible, as human-governed as necessary.
> 

AI should help produce specs, designs, implementation plans, tests, code, reviews, and operational summaries. Humans still own scope, acceptance, risk, merge, deployment, and production decisions.

---

## Why this exists

My current AI usage is useful, but still mostly IDE-native and prompt-driven.

I use AI / Claude Code to help with:

- planning projects
- thinking through architecture and design options
- refactoring existing code
- explaining code
- writing and improving test code

I am beginning to experiment with:

- spec-driven development (early stages)

I have not yet used:

- long-running agentic execution
- autonomous multi-step coding workflows
- Claude Code Routines (scheduled/overnight agents)
- a harness that keeps agents working for hours or days
- a digital squad with separate planner, coder, tester, and reviewer agents

So this playbook is my bridge from:

```
IDE-native, prompt-by-prompt AI assistance
```

toward:

```
Spec-driven, gated, semi-autonomous engineering workflow
```

The bottleneck in software is no longer writing code. It is deciding what to build, reviewing what agents produce, and maintaining enough systems knowledge to catch what looks correct but is quietly wrong.

### The development shift

```mermaid
timeline
    title From typing to deciding — how the engineer's day compressed
    2014–2022 : Stack Overflow era
               : Single-threaded lookup workflow
               : Human writes, Stack Overflow unblocks
               : Bottleneck → finding answers
    Late 2022–2024 : Browser-tab era
                   : ChatGPT outside the IDE
                   : Prompt in browser, paste back into editor
                   : Bottleneck → context-switching
    2024–2025 : IDE-native era
              : Cursor / Claude Code inside the editor
              : Full repo context, senior-engineer escalation dissolves
              : Bottleneck → writing the right prompt
    2025–2026 : Spec-driven era
              : Large context windows replace sprints
              : 2-week features compressed to 2 days
              : Bottleneck → describing what correct looks like
    2026+ : Routines era
          : Scheduled and webhook-triggered agents
          : Spin up a swarm before bed, review PRs in the morning
          : Bottleneck → product thinking and review discipline
```

> **The structural shift:** Each era moved the bottleneck one step up the funnel — from finding answers, to switching context, to prompting, to speccing, to deciding what is worth building at all. Identify which era describes your current workflow, then use this playbook to move deliberately toward the next one.

---

## Core idea

The conventional flow is often:

```
Idea / requirement
→ human thinks through the problem
→ AI helps implement
```

The stronger ASAP DevOps flow is:

```
Idea / requirement
→ AI helps shape specs, design, tests, risks, and implementation plan
→ coding agents execute against approved guardrails
→ automated gates verify quality
→ humans review decisions
```

The most important shift is moving AI earlier in the lifecycle.

Instead of asking AI to “just code,” use AI to help define:

- the problem
- the intended behavior
- architecture and trade-offs
- test scenarios
- implementation plan
- quality gates
- review criteria

---

## What ASAP DevOps is

ASAP DevOps is a practical operating model for AI-assisted software delivery.

It combines:

- spec-driven development
- AI-assisted architecture and planning
- coding agents
- test-first or test-aware implementation
- QA/reviewer agents
- deterministic CI/CD quality gates
- human approval for important decisions

It is not about replacing engineering judgment. It is about reducing manual glue work while preserving accountability.

---

## What ASAP DevOps is not

ASAP DevOps is not:

- “let AI do everything”
- “replace all developers”
- “skip architecture”
- “skip testing”
- “merge whatever the agent writes”
- “deploy to production without review”
- “trust AI because it sounds confident”

AI may propose, draft, implement, review, and explain.

Humans still decide.

---

## Target workflow

A mature ASAP DevOps workflow looks like this:

```
High-level idea
→ Problem validation (who has it, why it matters, is it worth building)
→ AI asks clarifying questions
→ Spec is written (including "what does customer winning look like")
→ Design is drafted
→ Tasks are generated
→ Test cases are created
→ AI implements (may run overnight via Routines)
→ QA agent verifies
→ CI/CD gates enforce quality
→ Human reviews agent output and accepts or rejects
```

Or, more compactly:

```
Discover → Spec → Plan → Code → Test → Review → Decide → Ship → Observe
```

The most common failure mode at high AI velocity is building the wrong thing correctly. Problem validation before spec prevents that.

---

## Spec-driven development

The key upgrade is **spec-driven development**.

Spec-driven development works like TDD, but the first artifact is the specification, not the test.

Before coding, create a feature spec that defines:

- problem statement
- users and flows
- functional requirements
- non-functional requirements
- API design
- data model
- edge cases
- risks
- test scenarios
- implementation plan

This gives AI a behavioral contract to work against.

Without a spec, agents may code quickly but drift from intent. With a spec, agents can be checked against explicit expectations.

---

## Recommended repo structure

```
asap-devops-playbook/
  README.md
  CLAUDE.md
  docs/
    constitution.md
    feature-spec-template.md
    claude-code-playbook.md
    quality-gates.md
    agentic-workflow.md
    adoption-path.md
```

This repository can be referenced by other projects that want to evaluate or adopt ASAP DevOps.

---

## Core artifacts

### `README.md`

Human-facing introduction.

Explains:

- what ASAP DevOps is
- why it exists
- how to use the playbook
- when it applies
- how other projects should reference it

### `CLAUDE.md`

AI-facing operating guide.

Tells Claude Code or other coding agents how to behave when applying the playbook.

### `docs/constitution.md`

Engineering rules and AI boundaries.

### `docs/feature-spec-template.md`

Reusable template for feature specs.

### `docs/claude-code-playbook.md`

Operational guide for Claude Code usage.

### `docs/quality-gates.md`

Required checks before merge or release.

### `docs/agentic-workflow.md`

How to break large work into epics, features, tasks, tests, implementation, QA review, and evidence summaries.

### `docs/adoption-path.md`

Step-by-step maturity path from prompt-driven AI use to gated agentic execution.

---

## When to use ASAP DevOps in a project

Use ASAP DevOps when a project has:

- unclear requirements
- multiple implementation paths
- meaningful architecture trade-offs
- non-trivial testing needs
- security or reliability concerns
- enough complexity that “just prompt and code” feels risky
- value in creating durable specs and decision logs

ASAP DevOps is especially useful for:

- backend services
- DevOps/platform tooling
- AI/LLM applications
- workflow automation
- systems with integrations
- projects intended to demonstrate engineering maturity

---

## When not to overuse it

Do not over-apply ASAP DevOps to every small task.

For small edits, experiments, or throwaway scripts, a lightweight prompt-driven approach may be enough.

Use judgment. The process should reduce risk and improve clarity, not create bureaucracy.

---

## Adoption path

1. **Prompt-driven AI assistance**  
    
    Use AI for planning, architecture, refactoring, explanation, and test help.
    
2. **Better structured prompts**  
    
    Add context, constraints, architecture notes, expected output formats, and review criteria.
    
3. **Spec-driven development** ← current target  
    
    Validate the problem first. Then generate specs, designs, tasks, and tests before coding.
    
4. **Semi-autonomous local workflow**  
    
    Allow agents to inspect, edit within scope, run tests, and fix failures.
    
5. **PR-based autonomous workflow**  
    
    Let an agent work on a feature branch and open a PR.

6. **Routine-driven background execution**  
    
    Use Claude Code Routines to schedule agents overnight or on webhooks. Review a stack of PRs in the morning rather than babysitting each session.
    
7. **Multi-agent SDLC workflow**  
    
    Separate planner, coder, tester, reviewer, documentation, and DevOps roles.
    
8. **Continuous delivery with strict gates**  
    
    AI can prepare releases, but production changes still require explicit approval.
    

---

## Review discipline

At high AI velocity, review is the new writing.

Agents generate code faster than any team can read carefully. The team that ships fast and survives is the one that treats reviewing AI-generated output with at least the same rigor once reserved for writing it.

**Why this matters:**

AI output at volume accumulates hidden assumptions — about thread safety, memory ownership, transaction isolation, error handling — that look correct on the surface. The engineer who catches these is the engineer the team depends on. That skill is built on first-principles systems knowledge, not prompting skill.

**In practice:**

- Do not approve AI output because it looks plausible. Approve it because it has been checked.
- Read diffs as if a junior engineer wrote them: verify logic, not just syntax.
- Flag when the agent drifted from the approved spec, even if the output compiles and tests pass.
- Treat a passing test suite as necessary but not sufficient — agents can write tests that confirm their own wrong assumptions.

The 84% of developers using AI tools while 46% say they do not trust the output are in exactly the gap where review discipline matters most.

---

## Quality and safety principles

ASAP DevOps depends on layered controls:

- spec/test first
- small tasks
- QA/reviewer agent per task
- unit and integration tests
- lint/typecheck
- SAST
- DAST where relevant
- CI/CD enforcement
- human approval for merge, deploy, and risk acceptance

The safe model is:

```
AI writes
→ tests verify behavior
→ static/dynamic tools verify safety
→ AI reviewer explains issues
→ human decides acceptance
```

AI review is useful, but rule-based QA remains faster and more deterministic.

---

## How another project should reference this playbook

A project that wants to adopt ASAP DevOps can include this in its local `CLAUDE.md`:

```markdown
# Project AI Instructions

This project follows the ASAP DevOps Playbook.

Before planning or coding, read:
- ../asap-devops-playbook/CLAUDE.md
- ../asap-devops-playbook/docs/constitution.md
- ../asap-devops-playbook/docs/feature-spec-template.md
- ./docs/architecture.md

Rules:
- Do not start implementation before producing a plan.
- Keep changes inside approved scope.
- Add or update tests.
- Stop for human approval before risky changes.
```

---

## Bottom line

Do not abandon Claude Code.

Surround it with upstream and downstream AI-assisted engineering rituals:

```
Spec → Plan → Code → Test → Review → Decide → Ship → Observe
```

The mature version is:

> AI helps produce specs, designs, tests, code, reviews, and operational feedback. Humans still own scope, acceptance, risk, and production decisions.
> 

That is **ASAP DevOps**:

> As AI as possible, as human-governed as necessary.
>