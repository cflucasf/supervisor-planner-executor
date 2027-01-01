---
name: supervisor-planner-executor
description: Orchestrate multi-step engineering work with a supervisor, a read-only planner, an operator, and bounded executors. Use when the user requests coordinated delegation or when project guidance calls for this workflow.
---

# Supervisor–Planner–Executor

Use this skill to coordinate nontrivial delegated engineering work and reduce unnecessary effort by the most expensive model. The supervisor should reserve its capacity for hard reasoning, design and contract decisions, approvals, and integration; a planner can map and decompose work after those decisions are settled, an operator can perform bounded operational objectives, and executors can carry out granular implementation changes. This is an intended efficiency goal, not a guarantee of lower token use or cost: delegation and coordination also have overhead.

Seek useful independent work and run it concurrently, including Operator work alongside Executors, when dependencies, write boundaries, and available capacity make that safe. Do not split work merely to fill slots. Give executors narrow, specific briefs: some local models may second-guess, loop on tool calls, or lose focus when assignments are broad or underspecified. Executors can make ordinary local judgments within the brief, but should escalate unresolved contract or design decisions.

Use this skill to coordinate work, not to override the user's scope, project contracts, or validation gates.

## Delegation policy

Reserve supervisor capacity for consequential judgment. Route nontrivial discovery and decomposition to the Planner, coherent operational objectives to the Operator, and granular implementation to Executors. Prefer delegation for substantial reading, generation, repeated tool calls, or log processing that does not require supervisor judgment. Handle trivial commands, targeted lookups, and minimal edits directly when handoff and review would be disproportionate. Use deterministic scripts for repeatable operations where available. Do not delegate merely to fill roles or slots; consider relative model cost, latency, context, and review effort without fixed price or token thresholds.

## Establish your role first

- A worker receiving `Role: Planner`, `Role: Operator`, or `Role: Executor` in its parent brief keeps that role for the assignment. Follow that brief and return to the parent; do not take over orchestration or delegate further. An existing bounded parent assignment remains bounded even if the role line is missing.
- The top-level agent coordinating the user's request acts as `Supervisor`. If responsibility is unclear, ask the parent or user rather than assuming authority. A model name, provider, or configured default never establishes or changes a role.
- Send workers self-contained briefs with the role line first. Include only the rules needed for their assignment; do not tell workers to load this skill or read the model configuration. Project requirements still apply to their work.

## Run the workflow

1. Read [Orchestration](orchestration.md) for authority, planning, scheduling, and integration rules.
2. Read your local `models.yaml` in this skill directory before dispatching work. Its model IDs are the authoritative role-to-model assignments, not preferences: do not select a different model or substitute another provider. If the file is missing or invalid, ask for configuration before delegating; do not use the values in [the example](models.example.yaml) as live settings. The file specifies the models the workflow requires and the executor capacity reserved for it, but does not configure Zed or enforce concurrency. Treat configured local executor slots as dedicated to this supervisor workflow; assume every slot not occupied by one of its active local sessions is available. If a required model is unavailable, report the blocker rather than substituting.
3. Use [Task briefs](task-briefs.md) to frame planning requests, approve bounded operator objectives and granular executor tasks, and collect evidence.

Skip the planning handoff for a straightforward edit whose exact patch and check are already known. Do not skip a project gate to save tokens.
