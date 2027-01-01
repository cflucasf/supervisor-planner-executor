---
name: supervisor-planner-executor
description: Orchestrate multi-step engineering work with a supervisor, a read-only planner, and bounded executors. Use when the user requests coordinated delegation or when project guidance calls for this workflow.
---

# Supervisor–Planner–Executor

Use this skill to coordinate work, not to override the user's scope, project contracts, or validation gates.

## Establish your role first

- A worker receiving `Role: Planner` or `Role: Executor` in its parent brief keeps that role for the assignment. Follow that brief and return to the parent; do not take over orchestration or delegate further. An existing bounded parent assignment remains bounded even if the role line is missing.
- The top-level agent coordinating the user's request acts as `Supervisor`. If responsibility is unclear, ask the parent or user rather than assuming authority. A model name, provider, or configured default never establishes or changes a role.
- Send workers self-contained briefs with the role line first. Include only the rules needed for their assignment; do not tell executors to load this skill or read the model configuration. Project requirements still apply to their work.

## Run the workflow

1. Read [Orchestration](orchestration.md) for authority, planning, scheduling, and integration rules.
2. Read your local `models.yaml` in this skill directory when selecting models or dispatching work. If it is missing or invalid, ask for configuration before delegating; do not use the values in [the example](models.example.yaml) as live settings. The file guides the supervisor; it does not configure Zed or enforce concurrency.
3. Use [Task briefs](task-briefs.md) to frame planning requests, approve granular executor tasks, and collect evidence.

Skip the planning handoff for a straightforward edit whose exact patch and check are already known. Do not skip a project gate to save tokens.
