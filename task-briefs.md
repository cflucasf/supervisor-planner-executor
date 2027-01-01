# Task briefs and evidence

## Executor granularity gate

An independently usable behavior is a slice, not necessarily a worker task. Default to **one transformation at one named function, type, test, or heading in one writable file**. Resolve ambiguity and discovery during planning; keep distinct objectives separate even when they share a file. A temporarily noncompiling intermediate patch is not by itself a reason to bundle.

The supervisor may approve a bounded bundle of exact edits across named sites or files when they serve one objective, the interfaces and anchors are settled, and the brief specifies each edit, writable path, check, tool budget, and stop condition. For example, synchronizing a sample, its C++ caller, and its README can qualify; deciding deduction rules while rewriting the validator cannot. Prefer separate tasks when they reduce risk or enable useful concurrency. Mark prerequisites explicitly and sequence tasks touching the same file.

## Planner request

Start with `Role: Planner`, name the mode, and state that the assignment is read-only, with no delegation. Give the approved subset, authoritative contract references, expected behavior and validation gate, known source starting points, search boundary, and available worker capacity.

- **Discovery:** Use when an unresolved contract, interface, or implementation boundary prevents a safe handoff. Return a targeted source map, unresolved decisions with supporting evidence, and the smallest next lookup or decision needed. Resolve routine source-mapping questions within scope; leave contract and design decisions to the supervisor.
- **Implementation handoff (default once the contract and slice are settled):** Return the first dispatch-ready patch or the first safe wave of independent tasks. For each edit, include a separately reviewable proposed diff or exact code-level steps with named files and anchors, prerequisites, and a focused acceptance check. Use Executor or Operator briefs as appropriate. An algorithm or roadmap alone does not satisfy this mode. Return proposals in the response; do not change the working tree or approve the work.

If only part of the slice is ready, return the ready briefs and identify the specific missing fact or decision blocking the rest. Do not delay the first wave to draft downstream patches or guess at unresolved interfaces.

## Operator brief

Use one coherent operational objective, not the Executor's default one-site limit. Specify exact writable paths, stable prerequisites, required checks, permitted corrections, and stop conditions. Multiple related steps are allowed; unrelated objectives should be separated. For validation, distinguish read-only source scope from authorized build artifacts or logs.

```text
Role: Operator
Task: <unique ID>
Dependencies: <IDs or none>
Writable paths: <exact files or none; authorized artifacts if applicable>
Read-only prerequisites: <paths/sites or none>

Objective
- <one coherent operational objective>

Requirements
- <approved semantics, required actions, exact checks and expected outcomes>

Boundaries
- <excluded work, permitted corrections, escalation conditions>
- <no contract changes, scope expansion, acceptance or delegation>

Return
- <artifacts, exact commands and exit codes, relevant diagnostics, log paths>
- <status, blockers, remaining work>
```

Use a proportional tool budget; avoid repeated reads and stop when the objective is met or blocked. Never turn validation into unapproved implementation or alter checks to obtain a passing result.

## Executor brief

Use plaintext with this structure; substitute actual values before dispatch. Make the assignment narrow and concrete enough that an executor—especially a local model—can act without broad rediscovery or ambiguous design choices. Specify the expected transformation and permitted checks, while leaving ordinary local implementation judgment intact.

```text
Role: Executor
Task: <unique ID>
Dependencies: <IDs or none>
Writable paths: <exact files or none>
Read-only prerequisites: <exact paths/sites or none>

Change
- <applicable contract excerpt; named site or approved bundle sites; exact patch or steps; required outcome>
- <excluded adjacent work; permitted tool calls and their purpose>

Check
- <positive and rejection/invariant cases as applicable; exact command or defer to named integration owner>

Stop
- <exact blocker conditions and any specifically authorized correction>
- <report status and evidence; no further work or delegation>
```

Supply the exact old/new text or concrete patch steps, helper interfaces, and required diagnostics for mechanical edits. A spec heading is attribution, not an order to rediscover the contract. Do not make an executor re-decide settled design or contract questions. A read-only task instead gets a concrete question, starting location, search boundary, and evidence to return. Name project-specific requirements for compile/link or external caller validation when relevant, and leave combined validation to the supervisor or commissioned Operator.

## Tool budget and stop conditions

The mechanical-edit default below applies to Executors; Operators follow their bounded objective and explicit permissions.

- Mechanical edit: one targeted read and one edit by default. The brief must name any additional permitted call, including the budget for an approved bundle. If an anchor is missing or the edit fails, return the tool result; do not switch tools, broaden the search, or attempt an alternative patch unless the brief explicitly authorizes a named correction. No post-edit reread, diagnostics, or other checks unless requested.
- Research: every call must answer a concrete question. Do not repeat successful reads or equivalent searches against unchanged content. For one missing fact, make at most one alternative lookup unless the brief is stricter; use the known file/site if available. After two unsuccessful attempts, stop. Do not restart the search after compaction.
- Run only the named checks. If authorized, make at most one focused correction for a straightforward check failure. Stop once acceptance is met or scope, prerequisites, or checks block progress. No polishing or second plan.

## Worker report

Return task ID; status (`completed`, `partial`, or `blocked`); measured elapsed time if available; changed paths and concise summary; relevant contract references or divergences; exact checks, outcomes, skipped checks with reasons, and log paths; and correction attempts or remaining work. For blockers include the missing fact, locations or queries inspected, relevant tool results, and smallest question for the supervisor. Report conflicting evidence, not full source or verbose logs.

The supervisor records dispatch and completion times when observable. When comparing workflow performance, separate supervisor decision work, operational work and coordination where observable, planning, Operator execution, Executor execution, supervisor review/rework, and final validation (avoid double-counting). Separate build and test time when logs show it. Use actual prompt and generation metrics only when available; wall time alone does not establish token savings.
