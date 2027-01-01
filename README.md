# Supervisor–Planner–Executor for Zed

A reusable agent skill for coordinating a supervisor, a read-only planner, and bounded executors. It aims to reserve the typically more expensive supervisor for hard reasoning, decisions, approvals, and integration, while using appropriate lower-cost models for planning and concrete implementation. It also seeks useful parallel work when safe, without splitting tasks merely to fill slots. These are efficiency goals, not guarantees of lower token use or cost. The assignment establishes the role; model selection does not.

## Install globally

```sh
mkdir -p ~/.agents/skills
git clone git@github.com:cflucasf/supervisor-planner-executor.git ~/.agents/skills/supervisor-planner-executor
cp ~/.agents/skills/supervisor-planner-executor/models.example.yaml ~/.agents/skills/supervisor-planner-executor/models.yaml
```

Edit `models.yaml` with the exact native model IDs available in Zed for each role and the total number of parallel inference slots on the local executor endpoint. This file is ignored by Git. Its role-to-model assignments are authoritative for this workflow; it does not change Zed's active model or inference-server settings, nor enforce concurrency. Configure Zed to use the assigned model for the top-level supervisor session. If a required model is unavailable, report the blocker rather than substituting another model.

Open a new Zed assistant conversation and select `supervisor-planner-executor` from the skills menu. To opt in from a project, add a short instruction to its `AGENTS.md`:

> For coordinated delegation, use the `supervisor-planner-executor` skill when installed. Delegated agents follow their assigned briefs; this instruction does not assign them the supervisor role or authorize further delegation.

Projects do not need to vendor the skill or declare your models or slot count. Project-specific contracts and validation gates still apply.
