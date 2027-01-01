# Supervisor–Planner–Executor for Zed

A reusable agent skill for coordinating a supervisor, a read-only planner, an operator, and bounded executors. It aims to reserve the typically more expensive supervisor for hard reasoning, decisions, approvals, and integration, while using appropriate lower-cost models for planning, operational work, and concrete implementation. It also seeks useful parallel work when safe, without splitting tasks merely to fill slots. These are efficiency goals, not guarantees of lower token use or cost. The assignment establishes the role; model selection does not.

## Roles and routing

| Role | Responsibility |
| --- | --- |
| Supervisor | Decisions, authorization, integration judgment, final acceptance |
| Planner | Read-only discovery, mapping, and decomposition |
| Operator | Bounded documentation, mechanical integration, validation, and evidence gathering |
| Executor | Granular implementation and test changes |

All workers report to the supervisor and do not delegate further. Roles may share a model but retain distinct permissions. Delegate substantial routine work to conserve supervisor capacity; handle minimal tasks directly when handoff is disproportionate. Not every task requires every role. Prefer deterministic scripts for repeatable operations.

## Install globally

```sh
mkdir -p ~/.agents/skills
git clone git@github.com:cflucasf/supervisor-planner-executor.git ~/.agents/skills/supervisor-planner-executor
cp ~/.agents/skills/supervisor-planner-executor/models.example.yaml ~/.agents/skills/supervisor-planner-executor/models.yaml
```

Edit `models.yaml` with the exact native model IDs available in Zed for each role and the total number of local executor slots dedicated to this supervisor workflow. This file is ignored by Git. Existing installations must add an `operator.model` assignment before delegating with the updated skill; it may use the same model ID as the planner. Its role-to-model assignments and dedicated executor capacity are authoritative for this workflow; it does not change Zed's active model or inference-server settings, nor enforce concurrency. Configure Zed to use the assigned model for the top-level supervisor session. If a required model is unavailable, report the blocker rather than substituting another model.

Open a new Zed assistant conversation and select `supervisor-planner-executor` from the skills menu. To opt in from a project, add a short instruction to its `AGENTS.md`:

> For coordinated delegation, use the `supervisor-planner-executor` skill when installed. Delegated agents follow their assigned briefs; this instruction does not assign them the supervisor role or authorize further delegation.

Projects do not need to vendor the skill or declare your models or slot count. Project-specific contracts and validation gates still apply.
