# Supervisor–Planner–Executor for Zed

A reusable agent skill for coordinating a supervisor, a read-only planner, and bounded executors. The assignment establishes the role; model selection does not.

## Install globally

```sh
mkdir -p ~/.agents/skills
git clone git@github.com:cflucasf/supervisor-planner-executor.git ~/.agents/skills/supervisor-planner-executor
cp ~/.agents/skills/supervisor-planner-executor/models.example.yaml ~/.agents/skills/supervisor-planner-executor/models.yaml
```

Edit `models.yaml` with exact native model IDs available in Zed and the total number of parallel inference slots on the local executor endpoint. This file is ignored by Git. It guides the assistant's selection and scheduling; it does not change Zed or inference-server settings.

Open a new Zed assistant conversation and select `supervisor-planner-executor` from the skills menu. To opt in from a project, add a short instruction to its `AGENTS.md`:

> For coordinated delegation, use the `supervisor-planner-executor` skill when installed. Delegated agents follow their assigned briefs; this instruction does not assign them the supervisor role or authorize further delegation.

Projects do not need to vendor the skill or declare your models or slot count. Project-specific contracts and validation gates still apply.
